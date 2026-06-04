# Hermes Architecture Overview

**Author:** azizaeffendi  
**Last updated:** 2026-06-05

---

## How Hermes Works

Hermes implements an **agent loop**: a continuous cycle of perceiving input,
selecting and executing tools, observing results, and generating the next
action until the task is complete.

```
┌─────────────────────────────────────────────────────────────────────────┐
│                         HERMES AGENT LOOP                               │
│                                                                         │
│   ┌──────────┐    ┌──────────────┐    ┌─────────────────────────────┐  │
│   │  Input   │───▶│   Context    │───▶│        LLM (Claude/         │  │
│   │ (user /  │    │  Assembly    │    │        GPT-4 / etc.)         │  │
│   │  hook /  │    │              │    │                             │  │
│   │  timer)  │    │ • SOUL.md    │    │  Reasoning + tool selection │  │
│   └──────────┘    │ • Skills     │    └──────────┬──────────────────┘  │
│                   │ • Memory     │               │                      │
│                   │ • History    │    ┌──────────▼──────────────────┐  │
│                   └──────────────┘    │      Tool Dispatcher        │  │
│                                       │                             │  │
│                                       │  terminal / read_file /     │  │
│                                       │  web_extract / spawn /      │  │
│                                       │  search / execute_code      │  │
│                                       └──────────┬──────────────────┘  │
│                                                  │                      │
│                   ┌──────────────┐    ┌──────────▼──────────────────┐  │
│                   │   Memory     │◀───│      Tool Result            │  │
│                   │   Manager    │    │                             │  │
│                   │              │    │  stdout / file content /    │  │
│                   │  • Working   │    │  JSON / error               │  │
│                   │  • Session   │    └─────────────────────────────┘  │
│                   │  • Long-term │               │                      │
│                   └──────────────┘               │                      │
│                          │                       │                      │
│                          ▼                       ▼                      │
│                   ┌─────────────────────────────────────────────────┐  │
│                   │              Loop Controller                     │  │
│                   │                                                  │  │
│                   │  • Is the task complete? → Output + exit         │  │
│                   │  • Needs another step?   → Return to top         │  │
│                   │  • Context > threshold?  → Compress + continue   │  │
│                   │  • Error / timeout?      → Handle + maybe retry  │  │
│                   └─────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## Core Components

### run_agent.py

The entry point for the agent loop. Responsible for:

- Initializing the context window with SOUL.md, active skills, and
  relevant memories
- Calling the LLM with the assembled context
- Parsing the LLM response for tool calls
- Dispatching tool calls to the tool layer
- Observing tool results and deciding whether to continue or terminate
- Triggering context compaction when the threshold is reached

### cli.py

The command-line interface layer. Handles:

- Argument parsing (`hermes run`, `hermes spawn`, `hermes config`, etc.)
- Session lifecycle (start, resume, export)
- Interactive REPL mode
- Output formatting (plain text, JSON, markdown)
- Streaming output to the terminal

### Skills System

Skills are Markdown files with structured sections that teach the agent
domain knowledge, patterns, and reference material. They are loaded into
the context window on demand using progressive disclosure.

```
~/.hermes/
├── skills/                    # bundled skills (shipped with Hermes)
│   ├── core/                  # core behavior skills
│   │   ├── tools.md
│   │   ├── error-handling.md
│   │   └── memory.md
│   └── engineering/           # built-in engineering skills
│       ├── git.md
│       └── docker.md
└── toolkits/                  # user-installed toolkits
    └── hermes-ai-agent-toolkit/
        └── skills/
            └── toolkit/
                ├── SKILL.md           # skill index
                └── references/        # reference sections
```

### Plugins

Plugins extend Hermes with new tools, hooks, and dashboard integrations.

```
~/.hermes/plugins/
├── honcho/               # long-term memory sync (optional)
│   ├── __init__.py
│   └── plugin.yaml
├── modal/                # serverless execution backend
│   ├── __init__.py
│   └── plugin.yaml
└── dashboard/            # web dashboard for session review
    ├── server.py
    └── plugin.yaml
```

A plugin registers tools, hooks, or backends via `plugin.yaml`:

```yaml
# plugin.yaml
name: my-plugin
version: 1.0.0
tools:
  - name: my_custom_tool
    entrypoint: my_plugin.tools.run
hooks:
  - event: session_end
    entrypoint: my_plugin.hooks.on_session_end
```

### Gateway

The gateway is the HTTP adapter between Hermes and model provider APIs.
It handles:

- Provider-specific request/response format translation
- Rate limiting and retry with exponential backoff
- API key rotation (if multiple keys are configured)
- Cost tracking and token counting per request
- Response streaming

```
hermes → gateway → Anthropic API   (Claude)
                → OpenAI API       (GPT-4o)
                → Google AI API    (Gemini)
                → local Ollama     (local models)
```

---

## Skills System

### Bundled vs. Optional Skills

**Bundled skills** ship with Hermes and are always available:
- `core/tools` — how to use each built-in tool
- `core/memory` — memory commands and patterns
- `engineering/git` — git workflow guidance
- `engineering/docker` — Docker patterns

**Optional skills** are installed via toolkits (like this one):
- `toolkit/references/agent-orchestration`
- `toolkit/references/memory-management`
- `toolkit/references/tool-selection`
- etc.

### Skill Discovery

When the agent receives a task, Hermes scores all available skills for
relevance using FTS5 search on skill descriptions and section headings.
The top-K most relevant skills are loaded into the context window.

```
User: "Set up a parallel security audit workflow"

Skill scoring:
  toolkit/references/agent-orchestration    0.92  ← loaded
  skills/security/audit                     0.87  ← loaded
  toolkit/references/tool-selection         0.71  ← loaded
  skills/engineering/docker                 0.12  ← not loaded
```

### Progressive Disclosure

Skills are loaded section by section, not all at once. When the agent needs
a specific pattern, it calls `skill_view` to load that section on demand,
keeping context usage low.

```python
# Agent internally does this:
section = await hermes.tools.skill_view(
    skill="toolkit/references/agent-orchestration",
    section="Parallel Fan-Out Pattern"
)
# Only the requested section (~500 tokens) is loaded,
# not the full 8,000-token skill file
```

---

## Memory Architecture

```
                   ┌─────────────────────────────────┐
                   │         SQLite (hermes.db)       │
                   │                                 │
                   │  ┌─────────────────────────┐   │
                   │  │  session_memories        │   │  TTL: 7 days
                   │  │  (FTS5 indexed)          │   │
                   │  └─────────────────────────┘   │
                   │                                 │
                   │  ┌─────────────────────────┐   │
                   │  │  long_term_memories      │   │  Persistent
                   │  │  (FTS5 indexed)          │   │  (until pruned)
                   │  └─────────────────────────┘   │
                   │                                 │
                   │  ┌─────────────────────────┐   │
                   │  │  conversation_history    │   │  Rolling window
                   │  └─────────────────────────┘   │
                   └─────────────────────────────────┘
                              │ optional sync
                   ┌─────────────────────────────────┐
                   │         Honcho Cloud            │
                   │  (cross-device user model)      │
                   └─────────────────────────────────┘
```

See `skills/toolkit/references/memory-management.md` for full details.

---

## Plugin System

### Tool Plugins

A tool plugin adds a new callable tool to the agent's tool set:

```python
# my_plugin/tools.py
from hermes.plugins import tool

@tool(
    name="send_slack_message",
    description="Send a message to a Slack channel via webhook",
    parameters={
        "channel": {"type": "string", "description": "Channel name, e.g. #general"},
        "message": {"type": "string", "description": "Message text"}
    }
)
async def send_slack_message(channel: str, message: str) -> str:
    webhook_url = os.environ["SLACK_WEBHOOK_URL"]
    async with httpx.AsyncClient() as client:
        response = await client.post(webhook_url, json={"text": f"{channel}: {message}"})
    return f"Message sent to {channel}"
```

### Hook Plugins

Hook plugins run at lifecycle events without being explicitly called:

```python
# my_plugin/hooks.py
from hermes.plugins import hook

@hook(event="session_end")
async def save_handoff_note(session: Session) -> None:
    summary = await session.summarize()
    await session.memory.add(
        content=f"HANDOFF: {summary}",
        tags=["handoff"],
        importance=1.0
    )
```

Available hook events: `session_start`, `session_end`, `tool_before`,
`tool_after`, `compaction`, `memory_recall`, `spawn_before`, `spawn_after`.

---

## Terminal Backends

Hermes can execute terminal commands through different backends depending
on the deployment environment.

| Backend  | How it works                                   | Use case                               |
|----------|------------------------------------------------|----------------------------------------|
| `local`  | Runs commands directly on the host system      | Development, personal use              |
| `docker` | Runs commands in an isolated Docker container  | CI/CD, sandboxed automation            |
| `ssh`    | SSH to a remote server and runs commands there | Remote server management               |
| `modal`  | Serverless execution on Modal.com              | Scalable, pay-per-use cloud automation |
| `daytona`| Development environment managed by Daytona    | Team environments, ephemeral sandboxes |

Configure the backend in `config.yaml`:

```yaml
terminal:
  backend: local        # default
  # backend: docker
  # docker:
  #   image: hermes-sandbox:latest
  #   memory_limit: 512m
  # backend: ssh
  # ssh:
  #   host: dev.example.com
  #   user: deploy
  #   key: ~/.ssh/id_ed25519
```
