# Getting Started with Hermes AI Agent Toolkit

**Author:** azizaeffendi  
**Last updated:** 2026-06-05

---

## Prerequisites

### Operating System

| Platform          | Support level | Notes                                          |
|-------------------|---------------|------------------------------------------------|
| Ubuntu 22.04+     | Full          | Primary development platform                   |
| Debian 12+        | Full          |                                                |
| macOS 13+         | Full          | Apple Silicon (M1/M2/M3) and Intel both work   |
| Windows 11 + WSL2 | Full          | Run all commands inside WSL2 (Ubuntu 22.04)    |
| Windows 11 (native) | Partial     | PowerShell supported; some tools may differ    |

### Hardware

| Component | Minimum          | Recommended                                |
|-----------|------------------|--------------------------------------------|
| CPU       | 2 cores          | 4+ cores (for parallel agent workflows)    |
| RAM       | 4 GB             | 8 GB+ (SQLite memory cache, model context) |
| Disk      | 2 GB free        | 10 GB+ (model cache, conversation history) |
| Network   | Broadband        | Required for API calls to Claude/OpenAI    |

### Software Prerequisites

- **Python 3.11+** (check: `python3 --version`)
- **Node.js 18+** (check: `node --version`) — required for some toolkit skills
- **Git 2.30+** (check: `git --version`)
- An API key for at least one supported model provider:
  - Anthropic (Claude): https://console.anthropic.com
  - OpenAI: https://platform.openai.com
  - Google AI: https://aistudio.google.com

---

## Installation

### Linux / macOS / WSL2 (one-liner)

```bash
curl -fsSL https://get.hermes.sh | bash
```

This script:
1. Detects your OS and architecture
2. Downloads the latest Hermes release binary
3. Installs to `/usr/local/bin/hermes`
4. Creates the config directory at `~/.hermes/`
5. Runs `hermes setup` to guide initial configuration

To install a specific version:

```bash
curl -fsSL https://get.hermes.sh | bash -s -- --version 2.1.0
```

To install without running setup immediately:

```bash
curl -fsSL https://get.hermes.sh | bash -s -- --no-setup
```

### Windows (PowerShell, native)

```powershell
# Run in PowerShell as Administrator
irm https://get.hermes.sh/windows | iex
```

Or download the `.msi` installer from https://github.com/hermesai/hermes/releases
and run it. The installer adds `hermes` to your PATH automatically.

### Manual install from source

```bash
git clone https://github.com/hermesai/hermes.git
cd hermes
pip install -e ".[all]"
hermes setup
```

### Verify installation

```bash
hermes --version
# Expected: hermes 2.x.x (or later)
```

---

## First Run

### Start Hermes

```bash
hermes
```

Hermes opens an interactive conversation. You will be prompted for your API
key on the first run if it was not set during `hermes setup`.

### Set your API key permanently

```bash
# Anthropic (Claude)
hermes config set api_key.anthropic "sk-ant-..."

# Or use environment variable (add to ~/.bashrc or ~/.zshrc)
export ANTHROPIC_API_KEY="sk-ant-..."

# OpenAI
export OPENAI_API_KEY="sk-..."
```

### First conversation

```
You: Hello! What can you help me with?

Hermes: Hello! I'm Hermes, your AI automation engineer. I can help you:
  - Design and build CI/CD pipelines (GitHub Actions, GitLab CI)
  - Create Docker configurations and compose files
  - Set up monitoring, alerting, and runbooks
  - Write automation scripts in Python or Bash
  - Orchestrate multi-agent workflows for complex tasks

What would you like to work on?
```

---

## Installing This Toolkit

The hermes-ai-agent-toolkit adds specialized skills for agent orchestration,
memory management, prompt engineering, and performance optimization.

```bash
# Install from GitHub
hermes toolkit install azizaeffendi/hermes-ai-agent-toolkit

# Or install from a local clone
git clone https://github.com/azizaeffendi/hermes-ai-agent-toolkit.git ~/.hermes/toolkits/hermes-ai-agent-toolkit
hermes toolkit enable hermes-ai-agent-toolkit

# Verify installation
hermes toolkit list
hermes skills list | grep toolkit
```

---

## Applying Config Templates

The toolkit provides a production-ready `config.yaml` template.

```bash
# View the template
hermes toolkit template config

# Apply the template to your Hermes config
hermes toolkit template config --apply

# Or copy manually and edit
cp ~/.hermes/toolkits/hermes-ai-agent-toolkit/templates/config.yaml.example ~/.hermes/config.yaml
# Edit the file to set your preferences, then:
hermes config validate
```

Key settings to review after applying:

```yaml
# ~/.hermes/config.yaml
model: sonnet                          # your default model
memory.long_term.enabled: true         # enable persistent memory
memory.context.compaction_threshold: 0.75
compression.enabled: true
```

---

## Setting Up SOUL.md

`SOUL.md` defines your agent's personality and behavioral defaults. The
toolkit provides a ready-to-use template.

```bash
# Copy the example SOUL.md to your Hermes config directory
cp ~/.hermes/toolkits/hermes-ai-agent-toolkit/templates/SOUL.md.example ~/.hermes/SOUL.md

# Edit it to match your domain and preferences
$EDITOR ~/.hermes/SOUL.md

# Validate the file
hermes soul validate ~/.hermes/SOUL.md

# Test the effect
hermes run --soul ~/.hermes/SOUL.md "Who are you and what do you specialize in?"
```

Keep SOUL.md under 600 tokens. Run `hermes tokens count --file ~/.hermes/SOUL.md`
after editing to confirm.

---

## Your First Multi-Agent Workflow

This example runs a parallel security audit of a codebase using multiple
specialist agents.

```bash
# 1. Navigate to your project
cd ~/projects/myapp

# 2. Run the built-in parallel security audit workflow
hermes run "Run a parallel security audit of this project using multiple specialist agents" \
  --context "@src/" \
  --skill toolkit/references/agent-orchestration

# 3. Or run it programmatically
hermes run --script ~/.hermes/toolkits/hermes-ai-agent-toolkit/examples/parallel_security_audit.py \
  --context "@src/"
```

Expected output:

```
Spawning 5 specialist agents in parallel:
  [1/5] SQL injection specialist ... done (3.2s)
  [2/5] XSS specialist ... done (2.8s)
  [3/5] Authentication specialist ... done (4.1s)
  [4/5] Authorization specialist ... done (3.5s)
  [5/5] Dependency CVE specialist ... done (6.2s)

Aggregating results...

Security Audit Report
=====================
Total findings: 12
  CRITICAL: 1  |  HIGH: 3  |  MEDIUM: 5  |  LOW: 3

[Full report follows...]
```

---

## Next Steps

- **Agent Orchestration:** Learn all four patterns →
  `skills/toolkit/references/agent-orchestration.md`

- **Memory Management:** Configure persistent memory →
  `skills/toolkit/references/memory-management.md`

- **Tool Selection:** Know which tool to use when →
  `skills/toolkit/references/tool-selection.md`

- **Prompt Engineering:** Write effective prompts and SOUL.md →
  `skills/toolkit/references/prompt-engineering.md`

- **Performance Optimization:** Reduce cost and latency →
  `skills/toolkit/references/performance-optimization.md`

- **Multi-Agent Guide:** Full guide with real-world examples →
  `docs/multi-agent.md`

- **Production Deployment:** Run Hermes on a VPS or serverless →
  `docs/production-deployment.md`

- **Architecture Overview:** Understand how Hermes works →
  `docs/architecture.md`
