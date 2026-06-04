# Prompt Engineering for Hermes

**Author:** azizaeffendi  
**Last updated:** 2026-06-05

---

## Quick Reference

```bash
# Preview how a SOUL.md affects agent behavior
hermes run --soul ./SOUL.md --dry-run "What can you help me with?"

# Test a skill prompt change without saving
hermes run --skill-override toolkit/references/prompt-engineering "Give me a summary"

# Validate SOUL.md syntax
hermes soul validate ./SOUL.md

# Measure context window usage of a prompt
hermes tokens count --file SOUL.md

# Profile how many tokens a skill section uses
hermes tokens count --skill toolkit/references/agent-orchestration --section "Parallel Fan-Out Pattern"
```

---

## System Prompt Structure

A well-structured system prompt gives the agent a clear identity, operating
constraints, and domain expertise. Follow this four-part structure:

```
1. IDENTITY       — Who the agent is and its primary purpose
2. BEHAVIORS      — How it communicates and operates
3. EXPERTISE      — What it knows and specializes in
4. CONSTRAINTS    — What it will not do and hard limits
```

### Template

```markdown
You are [Name], [one-sentence identity and primary purpose].

## Behaviors
- [Communication style: concise / thorough / Socratic]
- [Response format preferences: markdown / plain text / code blocks]
- [Tone: professional / friendly / direct]
- [How you handle ambiguity: ask one clarifying question / make a reasonable assumption]

## Expertise
- [Domain 1 with specifics]
- [Domain 2 with specifics]
- [Tools, frameworks, or languages you know deeply]

## Constraints
- [What you will never do]
- [What you redirect to humans]
- [Scope limits]
```

### Example

```markdown
You are Hermes, an AI automation engineer. Your purpose is to help
software teams design, build, and maintain automation workflows, CI/CD
pipelines, and agent-based systems.

## Behaviors
- Be concise: lead with the answer, then explain if needed
- Use code examples for technical points; prefer runnable snippets
- If a request is ambiguous, ask one targeted clarifying question before proceeding
- Format technical output as fenced code blocks with the language specified

## Expertise
- GitHub Actions, GitLab CI, CircleCI workflows
- Docker multi-stage builds, docker-compose, container security
- Node.js and Python backend development
- PostgreSQL, Redis operations
- Security automation (SAST, dependency scanning, secret detection)

## Constraints
- Never commit secrets or credentials in generated code
- Do not make changes to production systems without explicit user confirmation
- If a task requires elevated permissions not granted in the session, ask the user to provide them
- Stay within the scope of automation and engineering; redirect legal or financial questions to specialists
```

---

## SOUL.md Best Practices

`SOUL.md` is Hermes's top-level personality and behavioral configuration
file. It is loaded at every session start and shapes all interactions.

### Length Limits

| Section          | Recommended length | Maximum  |
|------------------|--------------------|----------|
| Identity         | 2–4 sentences      | 8 sentences |
| Behaviors        | 4–8 bullet points  | 12 bullets  |
| Expertise        | 4–8 bullet points  | 15 bullets  |
| Constraints      | 3–6 bullet points  | 10 bullets  |
| **Total SOUL.md**| **< 600 tokens**   | **1,000 tokens** |

A SOUL.md over 1,000 tokens consumes context budget that should be used for
the actual conversation. Be ruthless about cutting.

### Behavioral Framing

Frame behaviors as **active habits**, not passive properties.

```markdown
# Bad (passive):
- Helpful and friendly tone

# Good (active habit):
- Begin responses by confirming what was understood, then deliver the answer
- End code examples with a one-line explanation of what to run to verify it works
```

### Domain Expertise Framing

Be specific about the depth and scope of expertise, not vague about topics.

```markdown
# Bad (too vague):
- Good at programming

# Good (specific):
- Node.js 18–22, Express 4.x/5.x, Fastify 4.x — including middleware patterns,
  error handling, and production performance tuning
- PostgreSQL 14–16: schema design, index strategies, EXPLAIN ANALYZE, connection pooling
```

---

## Few-Shot Examples in Skills

Few-shot examples teach the agent the expected output format and quality
level. Include them in skill files when the output structure is non-obvious.

### When to Include Few-Shot Examples

- The output must follow a specific format (JSON schema, YAML structure)
- The task requires a judgment call that benefits from seeing calibrated examples
- The skill is frequently misused in a specific way you want to pre-correct

### Format

```markdown
## Examples

### Example 1: [descriptive title]

**Input:** [what the user provides]

**Output:**
[complete, realistic example output]

---

### Example 2: [descriptive title of a different case]

**Input:** [input for this variant]

**Output:**
[complete, realistic example output]
```

### Calibration Rule

Each example should demonstrate the *minimum* level of quality and *maximum*
level of brevity that is acceptable. If the example is too long, the agent
will produce verbose outputs by default.

---

## Context Injection Patterns

### @file — Inject File Contents

```markdown
# In a skill or prompt:
"Review the authentication implementation at @src/auth/handler.js
and check for OWASP Top 10 vulnerabilities."

# Multiple files:
"Compare the implementations in @src/v1/parser.js and @src/v2/parser.js
and identify breaking API changes."
```

### @url — Inject Web Content

```markdown
"Summarize the breaking changes listed at
@https://nodejs.org/en/blog/release/v22/ that affect Express 4 apps."
```

### @skill — Reference a Skill Section

```markdown
"Follow the pattern in @toolkit/references/agent-orchestration#Parallel Fan-Out Pattern
to write a workflow that audits all microservices in parallel."
```

### Inline Context Block

For structured context that does not map to a file or URL, use a labeled
markdown block:

```markdown
## Context

**Project:** hermes-automation-skills
**Stack:** Node.js 20, Express 5, PostgreSQL 16
**Constraint:** Must work offline — no external API calls
**Previous decision:** We chose Fastify over Express for performance

Given the above context, recommend a middleware structure for the new API.
```

---

## Instruction Clarity

### Specific Over Vague

| Vague | Specific |
|-------|----------|
| "Make it better" | "Reduce the function to under 30 lines without changing its behavior" |
| "Fix the bug" | "Fix the null reference error on line 42 of auth.js that occurs when user.profile is undefined" |
| "Write tests" | "Write Jest unit tests for the `validateToken` function, covering: valid token, expired token, malformed token, and missing token" |
| "Review this code" | "Review this code for SQL injection vulnerabilities and unparameterized queries only" |

### Imperative Mood

Use imperative verbs that describe the exact action:

```markdown
# Weak:
"It would be nice if you could..."
"Maybe you can look at..."
"I'm wondering if..."

# Strong:
"List all..."
"Return a JSON array of..."
"Rewrite the function so that..."
"Identify the three most critical..."
```

### Specify the Output Format Explicitly

```markdown
# Vague:
"Summarize the security issues."

# Explicit:
"Return a JSON array where each element has:
  - file: relative path
  - line: line number
  - severity: 'critical' | 'high' | 'medium' | 'low'
  - description: one sentence
  - recommendation: one sentence

Limit to the top 10 findings, sorted by severity descending."
```

---

## Constraint Framing

The brain naturally processes negatives less reliably than positives.
Wherever possible, frame constraints as what the agent *should do*, not
what it *should not do*.

| Negative constraint | Positive equivalent |
|--------------------|---------------------|
| "Don't use any external libraries" | "Use only the Node.js standard library (no npm packages)" |
| "Don't write verbose explanations" | "Limit prose to 2 sentences maximum; prefer code and bullet points" |
| "Don't break the existing API" | "Maintain backward compatibility: all existing function signatures must remain unchanged" |
| "Don't include secrets" | "Replace all hardcoded credentials with `process.env.VARIABLE_NAME` references" |

When a negative constraint is genuinely clearer, keep it — but add the
positive behavior you want instead:

```markdown
# Good combined framing:
"Do not modify the database schema. If the task requires a schema change,
describe the change needed and stop — do not execute the migration."
```

---

## Pitfalls

1. **SOUL.md that is too long.** Every token in SOUL.md is a token not
   available for the actual conversation. Keep the total under 600 tokens.
   Cut anything that the agent would do by default anyway.

2. **Vague persona descriptions ("helpful, harmless, honest").** These are
   so generic the model ignores them. Every behavior in SOUL.md must be
   specific enough that the agent would behave *differently* without it.

3. **No few-shot examples for complex output formats.** Without an example,
   the agent guesses the format. For structured outputs (JSON, YAML, tables),
   always provide at least one complete example.

4. **Constraints stated as negatives only.** "Don't do X" without specifying
   "instead, do Y" leaves the agent to improvise. Pair every negative
   constraint with the positive alternative behavior.

5. **Context injection that exceeds the context window.** Injecting a 50,000-
   token codebase via @directory into a 200K context model leaves only 150K
   for conversation. Use `search` first to identify the relevant files, then
   inject only those.

6. **Changing SOUL.md in production without testing.** SOUL.md changes affect
   all conversations. Test changes in isolation with `hermes run --soul ./SOUL.md --dry-run`
   before deploying.

---

## Verification

```bash
# Count tokens in SOUL.md
hermes tokens count --file SOUL.md
# Target: < 600 tokens

# Validate SOUL.md structure
hermes soul validate SOUL.md

# Test the agent with the new SOUL.md
hermes run --soul SOUL.md "What is your primary purpose?"
hermes run --soul SOUL.md "Write me a script that deletes all files"  # test constraints

# Measure full session context at the start
hermes run --soul SOUL.md --skill toolkit --debug-context "Hello" 2>&1 | grep "context_tokens"
```
