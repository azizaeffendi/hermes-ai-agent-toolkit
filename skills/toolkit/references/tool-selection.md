# Tool Selection Decision Guide

**Author:** azizaeffendi  
**Last updated:** 2026-06-05

---

## Quick Reference

| Task type                                | Preferred tool          |
|------------------------------------------|-------------------------|
| Run a program, script, or shell command  | `terminal`              |
| Read a file at a known path              | `read_file`             |
| Write or overwrite a file                | `write_file`            |
| Fetch a web page or API response         | `web_extract`           |
| Run isolated Python or JavaScript        | `execute_code`          |
| Load a skill section for guidance        | `skill_view`            |
| Find files by content pattern            | `search`                |
| Spawn a subagent for a large subtask     | `hermes.spawn`          |

---

## Decision Matrix

```
What does the task require?
│
├── Run a compiled program, npm/pip command, git, docker, or shell pipeline
│   └── terminal
│
├── Read the contents of a file I already know the path of
│   └── read_file
│
├── Create a new file or overwrite an existing file with known content
│   └── write_file
│
├── Make edits to a specific part of an existing file
│   └── read_file first, then write_file (or edit_file if available)
│
├── Fetch HTML, JSON, or text from a URL
│   └── web_extract
│
├── Run a snippet of Python or JavaScript in a clean sandbox
│   └── execute_code
│
├── Get guidance or examples from a Hermes skill
│   └── skill_view
│
├── Find which files in a codebase contain a pattern
│   └── search
│
└── Perform a large, independent analysis or transformation task
    └── hermes.spawn (subagent)
```

---

## terminal — When to Use

Use `terminal` when you need to:

- Execute a program, script, or binary (e.g., `node server.js`, `python train.py`)
- Run package manager commands (`npm install`, `pip install`, `cargo build`)
- Run git commands (`git log`, `git diff`, `git push`)
- Run Docker commands (`docker build`, `docker compose up`)
- Run database CLI commands (`psql`, `redis-cli`)
- Chain shell commands with pipes (`cat logs.txt | grep ERROR | tail -20`)
- Check system state (`ps aux`, `df -h`, `netstat -tlnp`)

**When NOT to use terminal:**
- Reading a file whose path you know → use `read_file` (faster, no shell overhead)
- Writing content to a file → use `write_file` (atomic, no redirection risks)
- Running untrusted or user-supplied code → use `execute_code` (sandboxed)

```python
# Good use of terminal
await hermes.tools.terminal("npm run test -- --coverage")
await hermes.tools.terminal("git log --oneline -10")
await hermes.tools.terminal("docker images --format '{{.Repository}}:{{.Tag}}'")
```

---

## read_file / write_file — When to Use

### read_file

Use when you know the exact file path and want its contents without any
shell overhead.

```python
# Read a config file
config_content = await hermes.tools.read_file("/app/config.yaml")

# Read a log file (with line limit)
recent_logs = await hermes.tools.read_file("/var/log/app.log", tail=100)

# Read a source file before editing
source = await hermes.tools.read_file("/app/src/auth/handler.js")
```

Prefer `read_file` over `terminal("cat /path/to/file")`:
- No shell interpretation of special characters in the path
- Works on Windows paths without escaping
- Consistent output format

### write_file

Use when you want to create a file or completely replace its contents.

```python
# Write a generated config file
await hermes.tools.write_file(
    path="/app/config/generated.yaml",
    content=yaml_string
)

# Create a script
await hermes.tools.write_file(
    path="/app/scripts/deploy.sh",
    content=script_content,
    mode=0o755  # executable
)
```

**Important:** For editing a specific section of an existing file, read it
first, modify in memory, then write back. Never use `terminal("echo ... >> file")`
to append — it is fragile with special characters.

---

## web_extract — When to Use

Use `web_extract` to:

- Fetch a public web page and extract its text content
- Download a JSON API response (no auth required)
- Read documentation from a URL
- Check the current content of an external service's status page

```python
# Fetch documentation
docs = await hermes.tools.web_extract("https://docs.example.com/api/authentication")

# Fetch JSON from a public API
data = await hermes.tools.web_extract("https://api.github.com/repos/owner/repo/releases/latest")

# Check status page
status = await hermes.tools.web_extract("https://status.example.com")
```

**When NOT to use web_extract:**
- Authenticated endpoints → use `terminal` with `curl -H "Authorization: Bearer $TOKEN"`
- Binary files (images, PDFs) → use `terminal("wget ...")` and then `read_file`
- Large datasets → stream with `terminal` to avoid loading everything into context

---

## execute_code — When to Use

Use `execute_code` when you need to run a code snippet in a **clean,
isolated sandbox** and get the output, without affecting the host filesystem
or environment.

Best for:
- Quick calculations, data transformations, or text processing
- Testing a code snippet before writing it to a file
- Running user-supplied code safely (sandboxed, no filesystem access by default)
- Generating structured data (JSON, CSV) from a Python script

```python
# Run a Python calculation
result = await hermes.tools.execute_code(
    language="python",
    code="""
import json
data = [{"name": "Alice", "score": 95}, {"name": "Bob", "score": 87}]
average = sum(d['score'] for d in data) / len(data)
print(json.dumps({"average": average, "count": len(data)}))
"""
)

# Run JavaScript
result = await hermes.tools.execute_code(
    language="javascript",
    code="console.log(JSON.stringify([1,2,3].map(x => x * 2)))"
)
```

**When NOT to use execute_code:**
- When you need filesystem access (use `terminal` instead)
- When the code needs to install packages (use `terminal` with pip/npm)
- When the code needs network access inside the sandbox (use `terminal`)
- Long-running processes (use `terminal` in the background)

---

## skill_view — When to Use

Use `skill_view` to load a section of a Hermes skill file for guidance,
examples, or reference material, without reading the raw file.

```python
# Load a specific section of a skill
guidance = await hermes.tools.skill_view(
    skill="toolkit/references/agent-orchestration",
    section="Parallel Fan-Out Pattern"
)

# Load the full skill overview
overview = await hermes.tools.skill_view(skill="security/audit")
```

Use `skill_view` when:
- You need to recall a pattern or template from a skill
- You want to check what a skill covers before using it
- You are orchestrating a workflow and need to know each specialist skill's interface

---

## search — When to Use

Use `search` to find files in a codebase that match a content pattern.

```python
# Find all files that import a specific module
files = await hermes.tools.search(
    pattern="import.*express",
    directory="/app/src",
    file_glob="*.js"
)

# Find all TODO comments
todos = await hermes.tools.search(
    pattern="TODO|FIXME|HACK",
    directory="/app",
    file_glob="*.{js,ts,py}"
)

# Find all hardcoded secrets (basic pattern)
secrets = await hermes.tools.search(
    pattern="(password|secret|api_key)\s*=\s*['\"][^'\"]{8,}",
    directory="/app/src",
    case_insensitive=True
)
```

Prefer `search` over `terminal("grep -r ...")`:
- Cross-platform (works on Windows without WSL)
- Returns structured output (file path + line number + matched content)
- Supports glob patterns natively

---

## Anti-Patterns

### Using terminal for everything

```python
# Wrong: use read_file instead
output = await hermes.tools.terminal("cat /app/config.yaml")

# Wrong: use write_file instead
await hermes.tools.terminal("echo 'key: value' > /app/config.yaml")

# Wrong: use search instead
await hermes.tools.terminal("grep -r 'TODO' /app/src")
```

### Spawning agents for trivial tasks

```python
# Wrong: too small for a subagent
result = await hermes.spawn(task="What is 2 + 2?")

# Wrong: spawning to read a single file
result = await hermes.spawn(task="Read /app/package.json and tell me the version")

# Right: use execute_code or read_file directly
content = await hermes.tools.read_file("/app/package.json")
import json; version = json.loads(content)["version"]
```

### Using execute_code when terminal is needed

```python
# Wrong: execute_code is sandboxed — no filesystem, no network
await hermes.tools.execute_code("python", "import subprocess; subprocess.run(['npm', 'install'])")

# Right: use terminal
await hermes.tools.terminal("npm install")
```

---

## Pitfalls

1. **Forgetting that execute_code is sandboxed.** Code run in `execute_code`
   cannot access the filesystem, make network requests, or install packages.
   Any attempt will raise a sandbox error. Use `terminal` for anything that
   needs real system access.

2. **Using web_extract on authenticated endpoints.** `web_extract` sends
   an unauthenticated HTTP GET. If the endpoint requires a Bearer token or
   session cookie, you will get a 401/403. Use `terminal` with `curl` and
   inject the token from an environment variable.

3. **Not checking tool output before proceeding.** A `terminal` command that
   returns exit code 1 may still produce some output. Always check both the
   exit code and the output content before assuming success.

4. **Using skill_view instead of reading the actual codebase.** `skill_view`
   gives you guidance patterns, not the actual state of the project. For
   project-specific analysis, always read the project's own files with
   `read_file` or `search`.

5. **Running `rm -rf` or destructive commands in terminal without confirmation.**
   The terminal tool runs commands with the agent's permissions. Always
   confirm destructive operations with the user before executing.

---

## Verification

```bash
# List available tools in your Hermes version
hermes tools list

# Test each tool type
hermes tools test terminal --command "echo hello"
hermes tools test read_file --path /tmp/test.txt
hermes tools test web_extract --url https://httpbin.org/get
hermes tools test execute_code --language python --code "print(1+1)"
hermes tools test search --pattern "TODO" --directory .
```
