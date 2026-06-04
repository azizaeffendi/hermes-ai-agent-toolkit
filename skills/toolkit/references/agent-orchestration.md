# Agent Orchestration Reference

**Author:** azizaeffendi  
**Last updated:** 2026-06-05

---

## Quick Reference

```bash
# Spawn a subagent with a task
hermes spawn --task "Audit the authentication module for SQL injection" \
             --context @src/auth/

# Spawn with model selection
hermes spawn --model haiku --task "Summarize this file" --context @README.md

# Spawn multiple agents in parallel (fan-out)
hermes spawn-parallel \
  --task-file tasks.yaml \
  --collect-results

# View running agents
hermes agents list

# Wait for a specific agent
hermes agents wait <agent-id>

# Inspect agent output
hermes agents output <agent-id>
```

---

## When to Spawn vs. Handle Inline

Use this decision tree before spawning a subagent.

```
Is the task independent of what I'm currently doing?
├── No  → Handle inline (keep context, less overhead)
└── Yes ↓

Can it be done in a single tool call or a few lines of code?
├── Yes → Handle inline (spawning adds latency and cost)
└── No  ↓

Does it require a different skill or area of expertise?
├── No  → Handle inline unless the task is very large
└── Yes ↓

Will the output need to be merged with other parallel outputs?
├── No  → Handle inline sequentially
└── Yes → SPAWN (parallel fan-out is the main win)

Is there a high risk of the subtask failing?
└── Yes → Spawn with error isolation so failure doesn't kill the parent
```

**Rule of thumb:** Spawn when the subtask is (a) independent, (b) large
enough that it would consume > 30% of the parent's context window, or
(c) one of several parallel subtasks that can run concurrently.

---

## Sequential Pipeline Pattern

Use when each step depends on the output of the previous step.

```python
# sequential_pipeline.py
import hermes

async def run_pipeline(repo_path: str) -> dict:
    """
    Pipeline: lint → test → build → deploy
    Each step receives the output of the previous step.
    """

    # Step 1: Lint
    lint_result = await hermes.spawn(
        task=f"Run ESLint on all JS/TS files in {repo_path} and return a JSON report",
        context=repo_path,
        model="haiku",  # fast model for simple analysis
        timeout_seconds=120
    )

    if lint_result.exit_code != 0:
        return {"status": "failed", "step": "lint", "detail": lint_result.output}

    # Step 2: Test (receives lint result as context)
    test_result = await hermes.spawn(
        task="Run the test suite and summarize failures. Lint already passed.",
        context=repo_path,
        prior_context=lint_result.output,
        model="sonnet",
        timeout_seconds=300
    )

    if not test_result.success:
        return {"status": "failed", "step": "test", "detail": test_result.output}

    # Step 3: Build
    build_result = await hermes.spawn(
        task="Build the production Docker image and return the image digest",
        context=repo_path,
        model="haiku",
        timeout_seconds=600
    )

    return {
        "status": "success",
        "lint": lint_result.summary,
        "test": test_result.summary,
        "image": build_result.output.strip()
    }
```

---

## Parallel Fan-Out Pattern

Use when multiple independent tasks can run simultaneously and their results
need to be aggregated.

```python
# parallel_fanout.py
import hermes
import asyncio

SECURITY_DOMAINS = [
    ("SQL injection",     "Check all database queries for parameterization"),
    ("XSS",               "Check all output rendering for proper escaping"),
    ("Authentication",    "Review auth middleware and session handling"),
    ("Authorization",     "Review all endpoints for missing access control"),
    ("Dependency CVEs",   "Run npm audit and list HIGH/CRITICAL findings"),
]

async def parallel_security_audit(repo_path: str) -> list[dict]:
    """
    Spawn one specialist agent per security domain simultaneously.
    Collect and return all results.
    """

    # Spawn all agents at once
    tasks = [
        hermes.spawn(
            task=f"Security audit — {domain}: {instruction}. "
                 f"Return findings as JSON array with {{file, line, severity, description}}.",
            context=repo_path,
            model="sonnet",
            label=domain,
            timeout_seconds=300
        )
        for domain, instruction in SECURITY_DOMAINS
    ]

    # Wait for all to complete
    results = await asyncio.gather(*tasks, return_exceptions=True)

    # Process results
    findings = []
    for (domain, _), result in zip(SECURITY_DOMAINS, results):
        if isinstance(result, Exception):
            findings.append({
                "domain": domain,
                "status": "error",
                "error": str(result),
                "findings": []
            })
        else:
            findings.append({
                "domain": domain,
                "status": "success",
                "findings": result.json_output or []
            })

    return findings
```

---

## Specialist Router Pattern

Use when a general task needs to be classified and dispatched to the most
appropriate specialist agent.

```python
# specialist_router.py
import hermes

SPECIALISTS = {
    "database":     "You are a PostgreSQL expert. Focus on schema, query performance, and integrity.",
    "security":     "You are an OWASP-certified security auditor. Focus on vulnerabilities.",
    "performance":  "You are a Node.js performance engineer. Focus on latency and throughput.",
    "architecture": "You are a software architect. Focus on coupling, cohesion, and SOLID principles.",
}

async def route_to_specialist(question: str, codebase_path: str) -> str:
    """
    Classify the question, then dispatch to the right specialist.
    """

    # Step 1: Classify
    classification = await hermes.run_inline(
        task=f"""Classify this question into exactly one category:
        {', '.join(SPECIALISTS.keys())}

        Question: {question}

        Reply with only the category name, nothing else.""",
        model="haiku"  # fast model for classification
    )

    category = classification.output.strip().lower()
    if category not in SPECIALISTS:
        category = "architecture"  # default

    # Step 2: Dispatch to specialist
    specialist_prompt = SPECIALISTS[category]

    result = await hermes.spawn(
        task=f"{specialist_prompt}\n\nAnswer this question: {question}",
        context=codebase_path,
        model="opus",  # capable model for deep analysis
        timeout_seconds=600
    )

    return f"[Specialist: {category}]\n\n{result.output}"
```

---

## Result Aggregation

When collecting parallel outputs, normalize and merge them before returning
to the user.

```python
# aggregation.py
import hermes
from typing import Any

async def aggregate_findings(raw_results: list[dict]) -> dict:
    """
    Merge parallel security audit findings into a unified report.
    """

    all_findings = []
    errors = []

    for result in raw_results:
        if result["status"] == "error":
            errors.append({"domain": result["domain"], "error": result["error"]})
        else:
            for finding in result.get("findings", []):
                finding["domain"] = result["domain"]
                all_findings.append(finding)

    # Sort by severity: CRITICAL > HIGH > MEDIUM > LOW
    severity_order = {"critical": 0, "high": 1, "medium": 2, "low": 3}
    all_findings.sort(key=lambda f: severity_order.get(f.get("severity", "low").lower(), 4))

    # Ask a final agent to write an executive summary
    summary_agent = await hermes.run_inline(
        task=f"""Write a 3-paragraph executive summary of these security findings.
        Findings: {all_findings[:20]}  (showing top 20 by severity)
        Be concrete: mention specific file names and vulnerability types.""",
        model="sonnet"
    )

    return {
        "summary": summary_agent.output,
        "total_findings": len(all_findings),
        "by_severity": {
            sev: [f for f in all_findings if f.get("severity", "").lower() == sev]
            for sev in ["critical", "high", "medium", "low"]
        },
        "errors": errors
    }
```

---

## Error Handling in Multi-Agent Workflows

### What to Do When a Subagent Fails

1. **Catch the error at the parent level** — do not let a subagent failure
   propagate as an unhandled exception.
2. **Decide: retry, skip, or abort** based on whether the failed step is
   blocking or optional.
3. **Preserve partial results** — if 4 of 5 parallel agents succeeded,
   return the 4 successful results with a note about the failure.
4. **Log the full error** — include the agent's task, model, context, and
   the error message for debugging.

```python
async def resilient_fanout(tasks: list[str], context: str) -> dict:
    results = []
    for task in tasks:
        try:
            result = await hermes.spawn(
                task=task,
                context=context,
                model="sonnet",
                timeout_seconds=300
            )
            results.append({"task": task, "status": "ok", "output": result.output})

        except hermes.TimeoutError:
            results.append({"task": task, "status": "timeout", "output": None})

        except hermes.AgentError as e:
            results.append({"task": task, "status": "error", "error": str(e), "output": None})

    successes = [r for r in results if r["status"] == "ok"]
    failures  = [r for r in results if r["status"] != "ok"]

    return {
        "success_rate": f"{len(successes)}/{len(tasks)}",
        "results": successes,
        "failures": failures
    }
```

---

## Context Passing

Subagents start with a fresh context window. Passing the right context is
critical for quality output.

### File Context (most common)

```python
# Pass a single file
hermes.spawn(task="...", context="@src/auth/handler.js")

# Pass a directory (Hermes will index and make relevant files available)
hermes.spawn(task="...", context="@src/auth/")

# Pass multiple specific files
hermes.spawn(task="...", context=["@src/auth/handler.js", "@src/auth/middleware.js"])
```

### Summary Context (for sequential pipelines)

```python
# Pass a compact summary from the previous step, not the full output
hermes.spawn(
    task="Given this test failure summary, identify the root cause in the codebase.",
    context="@src/",
    prior_context=f"TEST SUMMARY:\n{previous_result.summary}"  # keep it short
)
```

### Structured Context

```python
context_block = f"""
## Task background
PR #142 adds OAuth2 PKCE. The reviewer flagged potential security issues.

## Files changed in this PR
{changed_files_list}

## Review comments to address
{review_comments}
"""

hermes.spawn(
    task="Address the security review comments on the OAuth2 PKCE implementation.",
    context="@src/auth/",
    prior_context=context_block
)
```

---

## Pitfalls

1. **Spawning agents for trivial tasks.** Spawning a subagent to read a
   single file or run one shell command adds 3–10 seconds of overhead and
   wastes tokens. Use `hermes.run_inline()` or direct tool calls for small
   tasks.

2. **Passing the full parent context to every subagent.** Subagents work
   best with focused, relevant context. Passing a 50,000-token conversation
   history bloats cost and distracts the agent. Pass only what it needs.

3. **No timeout on subagents.** A subagent stuck in a loop will block the
   parent indefinitely. Always set `timeout_seconds` on spawned agents.

4. **Ignoring partial results from parallel fan-out.** If one of five
   parallel agents fails, discarding all results wastes the work of the
   four that succeeded. Always handle failures gracefully and return partial
   results with a failure notice.

5. **Using a powerful model for classification or routing steps.** A
   classification task ("which category is this?") should use `haiku` or
   a similarly small model. Using `opus` for routing adds unnecessary cost
   and latency.

6. **Sequential pipeline where steps could run in parallel.** Linting and
   dependency auditing are independent — they do not need to be sequential.
   Profile your pipeline and identify independent steps that can fan-out.

---

## Verification

```bash
# Confirm spawn is available in your Hermes version
hermes --version
hermes spawn --help

# Test a minimal spawn
hermes spawn --model haiku --task "Reply with the word: pong" --no-context

# Test parallel fan-out
hermes spawn-parallel --help

# Inspect agent logs for a completed run
hermes agents list --status completed --limit 5
hermes agents output <agent-id>
```
