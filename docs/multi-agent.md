# Multi-Agent Guide

**Author:** azizaeffendi  
**Last updated:** 2026-06-05

---

## When to Use Multi-Agent

Multi-agent architecture is the right choice when:

1. **Tasks are independent and can run in parallel** — security audit with
   5 domain specialists running simultaneously finishes in 1/5 the time.

2. **A task would exceed the single-agent context window** — auditing 50
   microservices in one conversation is impossible; spawning one agent per
   service is tractable.

3. **Specialist expertise is needed** — a database expert, a security expert,
   and a performance expert give better results than a generalist asked to
   do all three.

4. **Error isolation is required** — if one subagent fails, it should not
   crash the entire pipeline. Parent agents can handle subagent failures
   gracefully.

**When NOT to use multi-agent:**
- The task takes < 30 seconds and fits comfortably in one context window
- The subtasks are tightly sequential and each depends on the previous
  result in a way that cannot be summarized
- You are cost-sensitive and the overhead of spawning does not justify the
  speed benefit

---

## Pattern 1: Sequential Pipeline

Each stage receives the output of the previous stage. Use when work must
happen in order.

```python
# sequential_pipeline.py
import hermes
import asyncio

async def code_review_pipeline(pr_number: int, repo_path: str) -> dict:
    """
    Pipeline: fetch PR → static analysis → security review → summarize
    """

    print(f"Starting review pipeline for PR #{pr_number}")

    # Stage 1: Fetch PR context (fast, use haiku)
    pr_context = await hermes.spawn(
        task=f"""Fetch PR #{pr_number} using the GitHub CLI.
        Return: title, description, list of changed files, and the full diff.
        Format as structured JSON.""",
        model="haiku",
        timeout_seconds=60
    )

    if not pr_context.success:
        return {"status": "error", "stage": "fetch", "error": pr_context.error}

    # Stage 2: Static analysis — reads actual files (uses medium model)
    analysis = await hermes.spawn(
        task=f"""Perform static analysis of the code changes in this PR.
        Check for:
        - Logic errors and edge cases
        - Missing error handling
        - Code duplication
        - Overly complex functions (cyclomatic complexity > 10)

        Return findings as a JSON array: [{{file, line, severity, issue, suggestion}}]""",
        context=repo_path,
        prior_context=f"PR CONTEXT:\n{pr_context.output}",
        model="sonnet",
        timeout_seconds=300
    )

    # Stage 3: Security review — informed by previous analysis
    security = await hermes.spawn(
        task=f"""Perform a security review of the PR changes.
        Focus on OWASP Top 10 and any patterns flagged by static analysis.
        Return findings as JSON: [{{file, line, severity, vulnerability, recommendation}}]""",
        context=repo_path,
        prior_context=f"STATIC ANALYSIS RESULTS:\n{analysis.output}",
        model="sonnet",
        timeout_seconds=300
    )

    # Stage 4: Summarize (fast, use haiku)
    summary = await hermes.run_inline(
        task=f"""Write a concise PR review comment combining these findings.
        Static analysis: {analysis.output}
        Security review: {security.output}

        Format as GitHub markdown with sections: Summary, Issues (by severity), Recommendations.""",
        model="haiku",
        timeout_seconds=60
    )

    return {
        "status": "complete",
        "pr_number": pr_number,
        "review_comment": summary.output,
        "static_findings": analysis.json_output or [],
        "security_findings": security.json_output or []
    }

# Run
result = asyncio.run(code_review_pipeline(pr_number=142, repo_path="./src"))
print(result["review_comment"])
```

---

## Pattern 2: Parallel Fan-Out

Spawn multiple agents simultaneously on independent tasks. Collect results
when all are done.

```python
# parallel_fanout.py
import hermes
import asyncio
from dataclasses import dataclass

@dataclass
class AuditDomain:
    name: str
    task: str
    model: str = "sonnet"

AUDIT_DOMAINS = [
    AuditDomain(
        name="SQL Injection",
        task="Check all database queries for parameterization. Return findings as JSON.",
        model="sonnet"
    ),
    AuditDomain(
        name="XSS",
        task="Check all output rendering for escaping. Focus on React dangerouslySetInnerHTML and template literals.",
        model="sonnet"
    ),
    AuditDomain(
        name="Authentication",
        task="Review all authentication flows: JWT validation, session management, password hashing.",
        model="sonnet"
    ),
    AuditDomain(
        name="Authorization",
        task="Check every API endpoint for authorization middleware. List any endpoints with no auth check.",
        model="haiku"   # simpler task — haiku is sufficient
    ),
    AuditDomain(
        name="Dependencies",
        task="Run npm audit and list all HIGH and CRITICAL CVEs with the affected package version.",
        model="haiku"
    ),
]

async def parallel_security_audit(repo_path: str) -> dict:
    print(f"Spawning {len(AUDIT_DOMAINS)} specialist agents in parallel...")

    # Spawn all agents simultaneously
    agent_tasks = [
        hermes.spawn(
            task=f"Security audit — {domain.name}: {domain.task}",
            context=repo_path,
            model=domain.model,
            label=domain.name,
            timeout_seconds=300
        )
        for domain in AUDIT_DOMAINS
    ]

    # Wait for all to complete (gather handles exceptions)
    raw_results = await asyncio.gather(*agent_tasks, return_exceptions=True)

    # Process results
    findings = []
    errors = []

    for domain, result in zip(AUDIT_DOMAINS, raw_results):
        if isinstance(result, Exception):
            errors.append({"domain": domain.name, "error": str(result)})
        elif result.success:
            for finding in (result.json_output or []):
                finding["domain"] = domain.name
                findings.append(finding)
        else:
            errors.append({"domain": domain.name, "error": result.error})

    # Sort findings by severity
    severity_rank = {"critical": 0, "high": 1, "medium": 2, "low": 3}
    findings.sort(key=lambda f: severity_rank.get(f.get("severity", "low").lower(), 4))

    return {
        "total": len(findings),
        "critical": sum(1 for f in findings if f.get("severity","").lower() == "critical"),
        "high":     sum(1 for f in findings if f.get("severity","").lower() == "high"),
        "findings": findings,
        "errors": errors
    }
```

---

## Pattern 3: Specialist Router

Classify incoming requests and dispatch to the appropriate specialist agent.
Use when you have a diverse set of task types that each benefit from a
focused expert.

```python
# specialist_router.py
import hermes

SPECIALIST_SYSTEM_PROMPTS = {
    "database": """You are a PostgreSQL database expert. Focus on:
    - Query optimization and EXPLAIN ANALYZE
    - Index strategy
    - Schema design and normalization
    - Connection pooling and pg configuration""",

    "security": """You are an application security expert certified in OWASP.
    Focus on:
    - OWASP Top 10 vulnerabilities
    - Secure coding patterns
    - Authentication and authorization flaws
    - CVE impact assessment""",

    "performance": """You are a Node.js performance engineer. Focus on:
    - Event loop blocking
    - Memory profiling and leak detection
    - CPU profiling
    - Network and I/O optimization""",

    "devops": """You are a DevOps and infrastructure engineer. Focus on:
    - Docker and Kubernetes
    - CI/CD pipeline design
    - Infrastructure as code
    - Monitoring and observability"""
}

async def route_and_dispatch(user_request: str, context_path: str) -> str:
    # Step 1: Classify (fast, cheap)
    classification = await hermes.run_inline(
        task=f"""Classify this request into exactly one of: {', '.join(SPECIALIST_SYSTEM_PROMPTS.keys())}

        Request: {user_request}

        Reply with only the category name, lowercase, no punctuation.""",
        model="haiku"
    )

    category = classification.output.strip().lower()
    if category not in SPECIALIST_SYSTEM_PROMPTS:
        category = "devops"  # safe default

    print(f"Routing to specialist: {category}")

    # Step 2: Dispatch to specialist (with appropriate system prompt)
    result = await hermes.spawn(
        task=user_request,
        context=context_path,
        system_prompt=SPECIALIST_SYSTEM_PROMPTS[category],
        model="opus" if category == "security" else "sonnet",
        timeout_seconds=600
    )

    return f"[{category.upper()} SPECIALIST]\n\n{result.output}"
```

---

## Pattern 4: Map-Reduce

Divide a large body of work into equal chunks, process in parallel, then
reduce all outputs into a final result.

```python
# map_reduce.py
import hermes
import asyncio
import os
import glob

async def map_reduce_audit(repo_path: str) -> dict:
    """
    Map: spawn one agent per service directory
    Reduce: aggregate all service audits into a portfolio report
    """

    # Discover services
    services = [
        d for d in os.listdir(repo_path)
        if os.path.isdir(os.path.join(repo_path, d))
        and not d.startswith('.')
    ]

    print(f"Mapping audit across {len(services)} services...")

    # Map phase: one agent per service
    map_tasks = [
        hermes.spawn(
            task=f"""Audit the {service} service.
            Return JSON: {{
              "service": "{service}",
              "health_score": 0-100,
              "critical_issues": [],
              "recommendations": []
            }}""",
            context=os.path.join(repo_path, service),
            model="sonnet",
            label=f"audit-{service}",
            timeout_seconds=300
        )
        for service in services
    ]

    map_results = await asyncio.gather(*map_tasks, return_exceptions=True)

    # Collect map outputs
    service_reports = []
    for service, result in zip(services, map_results):
        if isinstance(result, Exception):
            service_reports.append({"service": service, "error": str(result)})
        else:
            service_reports.append(result.json_output or {"service": service, "raw": result.output})

    # Reduce phase: synthesize all service reports
    reduction = await hermes.run_inline(
        task=f"""You have {len(service_reports)} microservice audit reports.
        Create an executive portfolio summary:
        1. Overall portfolio health score (weighted average)
        2. Top 5 critical issues across all services
        3. Services requiring immediate attention (health_score < 60)
        4. Common patterns and systemic recommendations

        Reports: {service_reports}""",
        model="opus",  # complex aggregation — worth using a capable model
        timeout_seconds=300
    )

    return {
        "service_count": len(services),
        "service_reports": service_reports,
        "portfolio_summary": reduction.output
    }
```

---

## How to Pass Context Between Agents

### Rule: Pass the minimum context needed

Each subagent starts with a fresh context. More context = more cost + more
noise. Be surgical about what you pass.

### Three context types

```python
# 1. File context (most common — let Hermes handle loading)
hermes.spawn(task="...", context="@src/auth/")

# 2. Summary context (pass a compact summary from a previous step)
hermes.spawn(
    task="Fix the issues identified in the code review",
    context="@src/",
    prior_context=f"REVIEW FINDINGS:\n{review_result.summary}"  # not the full output
)

# 3. Structured context block (explicit, predictable)
context_block = f"""
## Project
Name: myapp | Stack: Node.js 20 + PostgreSQL 16 | ENV: production

## Task Context
PR #{pr_number} changed the authentication flow.
Changed files: {changed_files}
Reviewer comment: {comment}
"""
hermes.spawn(task="...", prior_context=context_block)
```

---

## How to Aggregate Results

```python
async def aggregate_parallel_results(results: list) -> str:
    """
    Merge findings from parallel agents into a single structured output.
    """
    # 1. Filter out errors
    successful = [r for r in results if not isinstance(r, Exception) and r.success]
    failed     = [r for r in results if isinstance(r, Exception) or not r.success]

    # 2. Combine all JSON outputs
    combined = []
    for r in successful:
        if r.json_output:
            combined.extend(r.json_output if isinstance(r.json_output, list) else [r.json_output])

    # 3. De-duplicate (findings from different agents may overlap)
    seen = set()
    deduplicated = []
    for item in combined:
        key = f"{item.get('file','')}-{item.get('line','')}-{item.get('issue','')[:50]}"
        if key not in seen:
            seen.add(key)
            deduplicated.append(item)

    # 4. Final synthesis (optional — use a model to write prose summary)
    if len(deduplicated) > 0:
        summary_agent = await hermes.run_inline(
            task=f"Write a 2-paragraph executive summary of these {len(deduplicated)} findings: {deduplicated[:15]}",
            model="haiku"
        )
        summary = summary_agent.output
    else:
        summary = "No issues found."

    return {
        "total": len(deduplicated),
        "findings": deduplicated,
        "summary": summary,
        "agent_errors": [str(e) for e in failed]
    }
```

---

## Error Handling

```python
# Always use return_exceptions=True with asyncio.gather
results = await asyncio.gather(*tasks, return_exceptions=True)

for result in results:
    if isinstance(result, hermes.TimeoutError):
        # The subagent timed out — log and skip
        logger.warning(f"Agent timed out after {timeout_seconds}s")

    elif isinstance(result, hermes.AgentError):
        # The subagent encountered an error — inspect and decide
        if result.is_retryable:
            # Retry once with a longer timeout
            retry = await hermes.spawn(..., timeout_seconds=timeout_seconds * 2)
        else:
            logger.error(f"Non-retryable agent error: {result.message}")

    elif isinstance(result, Exception):
        # Unexpected error — log and continue
        logger.exception(f"Unexpected error in subagent: {result}")

    else:
        # Success
        process(result)
```

---

## Cost Considerations

| Pattern              | Relative cost | Why                                               |
|----------------------|---------------|---------------------------------------------------|
| Sequential pipeline  | Low           | Each step is targeted; total tokens stays bounded |
| Parallel fan-out (5) | Medium–High   | 5x the API calls; context is duplicated per agent |
| Specialist router    | Low           | Classification is cheap; one specialist call     |
| Map-reduce (10 svcs) | High          | 10 map agents + 1 reduce agent                   |

### Cost-Saving Rules

1. Use `haiku` for classification and routing steps.
2. Pass summaries, not full outputs, as inter-agent context.
3. Set `timeout_seconds` to prevent runaway agents.
4. For fan-out, limit parallelism to what genuinely improves wall-clock time.
5. Use `execute_code` or `search` instead of spawning an agent for tasks
   that are just tool calls.

---

## Real-World Example: Security Audit with Parallel Domain Checks

```bash
# Run from the command line using the built-in workflow
hermes run \
  "Perform a comprehensive security audit of this codebase using parallel specialist agents.
   Spawn one agent each for: SQL injection, XSS, authentication, authorization,
   and dependency CVEs. Aggregate findings into a report sorted by severity.
   For any CRITICAL finding, include a code fix." \
  --context "@src/" \
  --skill toolkit/references/agent-orchestration \
  --model sonnet \
  --report-tokens
```

This will:
1. Spawn 5 agents in parallel (~3–6 seconds each)
2. Each agent scans a specific domain
3. Results are aggregated and sorted by severity
4. CRITICAL findings include suggested code fixes
5. Total wall time: ~6–10 seconds instead of ~30 sequential
