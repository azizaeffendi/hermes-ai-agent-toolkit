# Performance Optimization Reference

**Author:** azizaeffendi  
**Last updated:** 2026-06-05

---

## Quick Reference

```bash
# Check current Hermes config affecting performance
hermes config get model
hermes config get memory.context.compaction_threshold
hermes config get compression

# Count tokens in a file before injecting it as context
hermes tokens count --file src/auth/handler.js

# Count tokens for a full skill
hermes tokens count --skill toolkit

# Run with token usage reporting
hermes run --report-tokens "Summarize the README"

# Benchmark a workflow
hermes benchmark --workflow ./workflows/audit.yaml --runs 3

# View cost estimate for last session
hermes cost last-session
```

---

## Model Selection by Task

Choosing the right model is the highest-leverage performance decision. Using
an unnecessarily large model for a simple task wastes cost and adds latency.

### Model Tiers and Use Cases

| Model tier         | Examples                              | When to use                                           | Approximate cost |
|--------------------|---------------------------------------|-------------------------------------------------------|------------------|
| Small / fast       | Claude Haiku, GPT-4o-mini, Gemini Flash | Classification, routing, summarization, simple Q&A  | ~10x cheaper     |
| Medium / balanced  | Claude Sonnet, GPT-4o                 | Most coding tasks, analysis, multi-step reasoning     | Baseline         |
| Large / capable    | Claude Opus, GPT-4, Gemini Ultra      | Complex architecture decisions, deep security audit, long-form writing | ~5x more expensive |

### Task-to-Model Mapping

```yaml
# In config.yaml or spawn() calls
model_routing:
  # Classification and routing
  classify_task:        haiku
  extract_category:     haiku
  format_output:        haiku

  # Standard coding and analysis
  write_code:           sonnet
  code_review:          sonnet
  explain_code:         sonnet
  debug:                sonnet
  write_tests:          sonnet

  # Complex or high-stakes work
  security_audit_deep:  opus
  architecture_design:  opus
  novel_algorithm:      opus
  critical_decision:    opus
```

### In Practice

```python
# Routing/classification step — always use small model
category = await hermes.spawn(
    task="Classify this request as: bug, feature, question, or chore.",
    model="haiku",  # fast + cheap
    context=user_message
)

# Main work — use medium model
result = await hermes.spawn(
    task="Implement the requested feature following the existing patterns.",
    model="sonnet",  # balanced
    context="@src/"
)

# Only use large model for genuinely complex work
architecture = await hermes.spawn(
    task="Design a distributed event-sourcing architecture for 10M events/day.",
    model="opus",   # worth the cost for this decision
    context="@docs/architecture/"
)
```

---

## Context Window Budget Management

The context window is a finite resource. Every token used for context is a
token not available for the response.

### Typical Context Budget Allocation

```
Total context window: 200,000 tokens (Claude Sonnet/Opus)

├── SOUL.md + system prompt:    ~   600 tokens  (0.3%)
├── Skill/skill sections:       ~ 2,000 tokens  (1.0%)
├── Memory injections:          ~ 1,000 tokens  (0.5%)
├── File context (code, docs):  ~ 50,000 tokens (25%)
├── Conversation history:       ~100,000 tokens (50%)
└── Reserved for response:      ~ 46,400 tokens (23%)
```

### Measuring Context Usage

```bash
# Count tokens before injecting a directory
hermes tokens count --directory src/auth/

# Estimate cost before a large operation
hermes cost estimate --context "@src/" --task "Full security audit"

# Check context headroom during a session
hermes session context-usage
```

### Reducing Context Footprint

```python
# Instead of injecting an entire directory, search first
relevant_files = await hermes.tools.search(
    pattern="authentication|session|token",
    directory="src/",
    limit=10
)
# Then inject only the relevant files
context_files = [f.path for f in relevant_files]

# Instead of full file content, use a summary
summary = await hermes.run_inline(
    task="Summarize this file's purpose and key exports in 5 bullet points.",
    context="@src/utils/helpers.js",
    model="haiku"
)
# Inject the summary, not the file
```

---

## Compression Configuration

Compression reduces the context window footprint of long conversations by
replacing old turns with a compact summary.

```yaml
# config.yaml
compression:
  enabled: true
  strategy: sliding_window     # options: sliding_window, importance_weighted, none

  sliding_window:
    trigger_at_fraction: 0.75  # compress when context is 75% full
    keep_last_n_turns: 10      # always keep the 10 most recent turns verbatim
    summary_model: haiku       # use fast model for summarization
    summary_max_tokens: 1000   # max tokens for the compressed summary

  importance_weighted:
    # Keep turns whose importance score exceeds threshold
    importance_threshold: 0.6
    # Always keep turns that contain tool results
    always_keep_tool_results: true
```

### When to Adjust Compression

| Scenario | Setting to change | Recommended value |
|----------|-------------------|-------------------|
| Long debugging sessions | `keep_last_n_turns` | Increase to 20 |
| Cost-sensitive deployments | `trigger_at_fraction` | Decrease to 0.6 |
| High-accuracy requirements | `trigger_at_fraction` | Increase to 0.85 |
| Very fast responses needed | `summary_model` | Always `haiku` |

---

## Batching Tool Calls

Each round trip between the model and a tool adds latency. Reduce round
trips by batching multiple reads into a single turn.

### Before (unbatched — 3 round trips)

```python
# Turn 1: read file 1
file1 = await hermes.tools.read_file("src/auth/handler.js")

# Turn 2: read file 2
file2 = await hermes.tools.read_file("src/auth/middleware.js")

# Turn 3: read file 3
file3 = await hermes.tools.read_file("src/auth/tokens.js")
```

### After (batched — 1 round trip)

```python
# All three reads in a single tool call batch
files = await hermes.tools.read_files([
    "src/auth/handler.js",
    "src/auth/middleware.js",
    "src/auth/tokens.js"
])
```

### Batching Terminal Commands

```bash
# Before (3 separate terminal calls)
hermes.tools.terminal("npm run lint")
hermes.tools.terminal("npm test")
hermes.tools.terminal("npm run build")

# After (1 terminal call with chaining)
hermes.tools.terminal("npm run lint && npm test && npm run build")
```

---

## Reducing Round Trips

Every model call is a round trip to the API. Minimize calls by completing
as much work as possible in each turn.

### Principles

1. **Gather before acting.** Read all files you will need before making
   any changes. One read-everything turn, one write-changes turn.

2. **Combine related analysis.** Instead of asking "find bugs", then
   "find security issues", then "find performance issues" as three
   separate prompts — ask for all three in one structured request.

3. **Pre-compute what you can.** If you know you will need the file list,
   git history, and package versions — fetch all three before the first
   analysis call.

4. **Use structured output.** Asking the model to return JSON with multiple
   fields in a single call is faster than asking for each field separately.

### Before (4 round trips)

```
Turn 1: "What files are in src/auth?"
Turn 2: "Read handler.js"
Turn 3: "What are the security vulnerabilities?"
Turn 4: "Write the fixed version"
```

### After (2 round trips)

```
Turn 1: "Read all files in src/auth/ and identify security vulnerabilities.
         Return a JSON array of findings."
Turn 2: "Apply all the HIGH and CRITICAL fixes you identified."
```

---

## Cost Optimization

### Token Counting Before Large Operations

```bash
# Estimate tokens before an expensive operation
hermes tokens count --directory src/ --recursive
hermes cost estimate --model sonnet --context "@src/" --task "Full audit"
```

### Model Routing in config.yaml

```yaml
# Set a default model for interactive sessions
model: sonnet

# Override model for specific skill categories
model_overrides:
  classification: haiku     # all classify_ tasks use haiku
  summarization: haiku      # summary tasks use haiku
  translation: haiku        # format conversion uses haiku
  deep_analysis: opus       # only deep analysis uses opus
```

### Track Cost Per Session

```bash
# After a session
hermes cost last-session

# Cost breakdown by model
hermes cost last-session --breakdown

# Monthly cost summary
hermes cost month
```

### Cost Per Operation (rough guide, mid-2026 pricing)

| Operation                              | Approx. input tokens | Recommended model | Approx. cost |
|----------------------------------------|----------------------|-------------------|--------------|
| Classify a task (route to skill)       | 200                  | haiku             | < $0.001     |
| Summarize a 500-line file              | 2,000                | haiku             | $0.001       |
| Code review of a 200-line PR           | 5,000                | sonnet            | $0.015       |
| Security audit of a 10-file module     | 30,000               | sonnet            | $0.09        |
| Full architecture review of a service  | 80,000               | opus              | $1.20        |

---

## Pitfalls

1. **Using opus for every task.** Opus is 5–10x more expensive than sonnet
   and 20–50x more than haiku. Reserve it for genuinely complex, high-stakes
   tasks. Using opus for "what is the syntax for a for loop" is waste.

2. **Injecting entire repositories as context.** Injecting `@./` (entire
   project) at the start of every task bloats cost and often provides
   more context than the model can effectively attend to. Search first,
   inject targeted files second.

3. **No compaction configured for long sessions.** A long debugging session
   without compaction will eventually hit the context window limit and fail.
   Always configure compression with `trigger_at_fraction: 0.75`.

4. **Separate tool calls for things that can be batched.** Reading 10 files
   one at a time instead of as a batch adds 9 unnecessary round trips.
   For any read-multiple-files workflow, check if `read_files()` (plural)
   is available.

5. **Not measuring before optimizing.** Do not guess which part of a workflow
   is expensive. Use `hermes run --report-tokens` and `hermes cost` to see
   actual numbers before making changes.

6. **Spawning subagents for cost savings, then passing giant context.**
   Spawning a cheap haiku agent with a 50K-token context block to "save money"
   is more expensive than using sonnet with a 5K-token focused context.
   Model cost savings are only realized when context is also reduced.

---

## Verification

```bash
# Confirm model routing config is applied
hermes config get model
hermes config get model_overrides

# Count tokens in SOUL.md (should be < 600)
hermes tokens count --file SOUL.md

# Measure cost of a representative workflow
hermes run --report-tokens "Summarize the authentication module" --context "@src/auth/"
# Look for: total_tokens, model_used, estimated_cost

# Check compression is active
hermes config get compression.enabled
hermes config get compression.sliding_window.trigger_at_fraction

# Verify session cost tracking works
hermes cost last-session
```
