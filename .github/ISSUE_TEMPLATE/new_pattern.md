---
name: New Pattern Proposal
about: Propose a new multi-agent pattern, orchestration strategy, or architectural approach
title: "feat(pattern): [pattern name]"
labels: ["type:feature", "scope:patterns", "priority:medium"]
assignees: []
---

## Pattern Name

<!-- Short, descriptive name for the pattern (e.g., "Circuit Breaker Agent",
     "Consensus Voting", "Hierarchical Planner-Executor") -->

## Pattern Category

- [ ] Orchestration (how agents are coordinated)
- [ ] Communication (how agents exchange information)
- [ ] Error handling (how agents recover from failures)
- [ ] Memory (how agents share or access knowledge)
- [ ] Optimization (how to make existing patterns faster or cheaper)
- [ ] Other: ___

## Problem Statement

<!-- What problem does this pattern solve?
     Describe the scenario where this pattern is needed.
     Include the pain point with current approaches. -->

## Solution Overview

<!-- High-level description of the pattern.
     Describe the participants, their roles, and the flow of information. -->

## ASCII Diagram

```
<!-- Draw a diagram showing the agents and their relationships.
     Use → for data flow, ← for responses. Example:

User → Planner Agent
       Planner Agent → Worker Agent A
       Planner Agent → Worker Agent B
       Worker Agent A → Aggregator Agent ←  Worker Agent B
       Aggregator Agent → User
-->
```

## Code Example

```python
# Complete, runnable example demonstrating the pattern.
# Use realistic task names and data structures.
# This will become the reference implementation in the skill file.

import hermes
import asyncio

async def pattern_example(input_data: str) -> dict:
    # Step 1: ...
    # Step 2: ...
    # Step 3: ...
    pass
```

## When to Use This Pattern

<!-- Explicit criteria for when this pattern is appropriate.
     Use a checklist or decision tree format. -->

- Use when:
  - [ ] 
  - [ ] 
- Do NOT use when:
  - [ ] 
  - [ ] 

## Trade-offs

| Benefit | Cost |
|---------|------|
|         |      |
|         |      |

## Performance Characteristics

| Metric        | Value |
|---------------|-------|
| Typical latency |       |
| Agent count   |       |
| Token overhead (vs. single agent) |  |
| Recommended model tier |  |

## Related Patterns

<!-- List any existing patterns this one builds on, competes with, or complements. -->

## References

<!-- Papers, blog posts, or other toolkits that influenced this pattern. -->

## Checklist

- [ ] I verified no existing pattern in this toolkit already covers this use case
- [ ] I included a complete, runnable code example
- [ ] I described clear criteria for when to use and when not to use the pattern
- [ ] I included the trade-offs honestly (there should be at least one cost)
