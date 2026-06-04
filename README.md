<div align="center">

<img src="https://img.shields.io/badge/🧰-Hermes%20AI%20Agent%20Toolkit-7C3AED?style=for-the-badge" alt="Hermes AI Agent Toolkit" />

# hermes-ai-agent-toolkit

### The complete production starter kit for Hermes Agent

*Everything you need to build, run, and scale AI agents in production.*

<br/>

[![License: MIT](https://img.shields.io/badge/License-MIT-blue?style=for-the-badge)](LICENSE)
[![Version](https://img.shields.io/badge/Version-1.0.0-brightgreen?style=for-the-badge)](CHANGELOG.md)
[![Hermes Agent](https://img.shields.io/badge/Hermes%20Agent-Native-7C3AED?style=for-the-badge)](https://hermes-agent.nousresearch.com)
[![Claude Code](https://img.shields.io/badge/Claude%20Code-Compatible-F97316?style=for-the-badge)](https://claude.ai/code)
[![Production Ready](https://img.shields.io/badge/Production-Ready-22C55E?style=for-the-badge)](#production-deployment)

</div>

---

## What Is This?

**hermes-ai-agent-toolkit** is a complete, production-ready starting point for building AI agents with Hermes. It combines skills, configuration templates, architectural guides, and operational documentation into one cohesive repository.

Whether you're running a single personal agent or orchestrating a fleet of specialized agents, this toolkit gives you:

- ✅ **Skills** for agent orchestration, memory, prompt engineering, and optimization
- ✅ **Configuration templates** with sane production defaults
- ✅ **Architecture guides** for common agent deployment patterns
- ✅ **Multi-agent patterns** for complex workflow automation
- ✅ **Production deployment** runbooks for Vercel, Docker, VPS, and serverless

---

## Who Is This For?

| I want to... | This helps with... |
|-------------|-------------------|
| Set up Hermes Agent for the first time | [Getting Started](docs/getting-started.md) |
| Configure memory and personality | [Memory Management](skills/toolkit/references/memory-management.md) + [Templates](templates/) |
| Build multi-agent workflows | [Multi-Agent Patterns](docs/multi-agent.md) |
| Deploy to production | [Production Deployment](docs/production-deployment.md) |
| Optimize agent performance | [Performance Optimization](skills/toolkit/references/performance-optimization.md) |
| Understand the architecture | [Architecture Guide](docs/architecture.md) |
| Write better prompts | [Prompt Engineering](skills/toolkit/references/prompt-engineering.md) |

---

## Quick Start

### 1. Install Hermes Agent

```bash
# Linux / macOS / WSL2
curl -sSL https://hermes-agent.nousresearch.com/install.sh | bash

# Windows (PowerShell)
irm https://hermes-agent.nousresearch.com/install.ps1 | iex
```

### 2. Install This Toolkit

```bash
hermes skill install https://github.com/azizaeffendi/hermes-ai-agent-toolkit
```

### 3. Apply Configuration Templates

```bash
git clone https://github.com/azizaeffendi/hermes-ai-agent-toolkit.git
cd hermes-ai-agent-toolkit

# Copy production config template
cp templates/config.yaml.example ~/.hermes/config.yaml

# Copy SOUL.md personality template (optional)
cp templates/SOUL.md.example ~/.hermes/SOUL.md

# Edit to fit your setup
nano ~/.hermes/config.yaml
```

### 4. Run Your First Agent

```bash
hermes
```

---

## Repository Structure

```
hermes-ai-agent-toolkit/
│
├── docs/                                ← Architecture and operational guides
│   ├── getting-started.md              ← From zero to running agent in 15 minutes
│   ├── architecture.md                 ← How Hermes works under the hood
│   ├── multi-agent.md                  ← Orchestration patterns and examples
│   └── production-deployment.md        ← Vercel, Docker, VPS, serverless guides
│
├── skills/                              ← Hermes-compatible skill files
│   └── toolkit/
│       ├── SKILL.md                    ← Master toolkit skill
│       └── references/
│           ├── agent-orchestration.md  ← Spawning, coordinating, merging agents
│           ├── memory-management.md    ← Persistent memory, recall, pruning
│           ├── tool-selection.md       ← Choosing the right tool for each task
│           ├── prompt-engineering.md   ← System prompts, SOUL.md, persona tuning
│           └── performance-optimization.md ← Speed, cost, context efficiency
│
└── templates/                           ← Copy-paste starting points
    ├── config.yaml.example             ← Production-ready Hermes config
    └── SOUL.md.example                 ← Personality and behavior template
```

---

## Skills Included

### `agent-orchestration`
Plan, spawn, and coordinate multiple Hermes agents for complex multi-step workflows. Covers sequential pipelines, parallel fan-out, conditional routing, and result aggregation.

### `memory-management`
Configure and manage Hermes's three-tier memory system: working context, skill memory, and long-term user modeling. Covers pruning strategies, recall optimization, and cross-session continuity.

### `tool-selection`
A decision guide for selecting the right tool for each class of task: when to use `terminal` vs `web_extract` vs `read_file` vs `execute_code`. Reduces wasted context and improves task completion rate.

### `prompt-engineering`
Best practices for writing system prompts, `SOUL.md` personality files, per-task context injection, and few-shot examples. Based on patterns from production Hermes deployments.

### `performance-optimization`
Techniques for reducing token usage, improving response latency, selecting models based on task complexity, and managing context window budget across long-running tasks.

---

## Configuration Templates

### `config.yaml.example` — Production defaults

```yaml
# Annotated production config with explanations for every setting
model: nous/hermes-4-70b        # default model
context_budget: 100000           # soft context limit before compression
skills:
  auto_create: true              # create skills from experience
  auto_improve: true             # improve skills during use
memory:
  fts_search: true               # full-text search across sessions
  user_model: true               # build user model over time
gateway:
  enabled: false                 # enable when ready for messaging platforms
```

### `SOUL.md.example` — Personality template

```markdown
# Agent Identity
You are a focused, efficient software engineer assistant.

# Core Behaviors
- Be direct. No preamble, no filler words.
- Ask one clarifying question at a time, never multiple.
- Show code before explanation, not after.
- When uncertain, say so — don't guess.

# Expertise
- Primary: Backend systems, security, DevOps
- Secondary: Frontend, mobile, data
```

---

## Production Deployment

Tested deployment patterns, each with a complete guide:

| Platform | Guide | Best For |
|----------|-------|---------|
| **VPS ($5/mo)** | [docs/production-deployment.md#vps](docs/production-deployment.md) | Personal agents, always-on |
| **Docker** | [docs/production-deployment.md#docker](docs/production-deployment.md) | Reproducible environments |
| **Modal (serverless)** | [docs/production-deployment.md#modal](docs/production-deployment.md) | Cost-sensitive, bursty usage |
| **Daytona** | [docs/production-deployment.md#daytona](docs/production-deployment.md) | Isolated workspaces |

---

## Multi-Agent Patterns

```
Pattern 1: Sequential Pipeline
  orchestrator → researcher → writer → reviewer → publisher

Pattern 2: Parallel Fan-Out
  orchestrator → [security-agent, performance-agent, accessibility-agent]
               ↓
             merger → final-report

Pattern 3: Specialist Dispatch
  orchestrator → routes by task type →
    /security    → security-agent
    /deploy      → devops-agent
    /debug       → debugging-agent
```

Full examples in [docs/multi-agent.md](docs/multi-agent.md).

---

## Related Repositories

This toolkit is part of the **azizaeffendi Hermes ecosystem**:

| Repository | Purpose |
|-----------|---------|
| [hermes-security-skills](https://github.com/azizaeffendi/hermes-security-skills) | 11-domain security audit skill library |
| [hermes-vibe-guard](https://github.com/azizaeffendi/hermes-vibe-guard) | Security guardian for vibe-coded apps |
| [hermes-automation-skills](https://github.com/azizaeffendi/hermes-automation-skills) | Developer workflow automation skills |
| **hermes-ai-agent-toolkit** | ← You are here — the complete toolkit |

---

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for how to contribute new patterns, templates, or documentation.

---

<div align="center">

**[Getting Started](docs/getting-started.md)** · **[Architecture](docs/architecture.md)** · **[Changelog](CHANGELOG.md)**

<br/>

Made with ❤️ by [azizaeffendi](https://github.com/azizaeffendi)

*Building something with Hermes? Give this toolkit a ⭐*

</div>
