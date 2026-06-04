# Memory Management Reference

**Author:** azizaeffendi  
**Last updated:** 2026-06-05

---

## Quick Reference

```bash
# Store a memory
hermes memory add "User prefers Python over JavaScript for scripting tasks"

# Store a memory with a tag
hermes memory add --tag "preference" "User timezone is Asia/Jakarta (UTC+7)"

# Search memories
hermes memory search "user preferences"
hermes memory search --tag "preference"

# List all memories
hermes memory list
hermes memory list --limit 20 --format json

# Delete a specific memory
hermes memory delete <memory-id>

# Prune old/stale memories
hermes memory prune --older-than 30d
hermes memory prune --score-below 0.3

# Export all memories (for backup)
hermes memory export > memories_backup.json

# Import memories
hermes memory import memories_backup.json
```

---

## Three-Tier Memory System

Hermes organizes memory into three tiers with different lifetimes, storage
mechanisms, and access patterns.

```
┌─────────────────────────────────────────────────────────────────────┐
│  TIER 1: Working Context                                            │
│  ──────────────────────                                             │
│  • Contents: Current conversation messages + tool call results      │
│  • Storage:  In-memory (RAM), never persisted                       │
│  • Lifetime: Single conversation turn / session                     │
│  • Access:   Automatic — always in the context window               │
│  • Limit:    Model's context window (~200K tokens for Sonnet)       │
└─────────────────────────────────────────────────────────────────────┘
          ↕ compaction / summarization at threshold
┌─────────────────────────────────────────────────────────────────────┐
│  TIER 2: Session Memory                                             │
│  ─────────────────────                                              │
│  • Contents: Key facts, decisions, user preferences from this run   │
│  • Storage:  SQLite (hermes.db, `session_memories` table)           │
│  • Lifetime: Configurable — default 7 days                          │
│  • Access:   Auto-injected at session start if relevant             │
│  • Limit:    Configurable max rows (default 500 per session)        │
└─────────────────────────────────────────────────────────────────────┘
          ↕ promotion on explicit save or scoring threshold
┌─────────────────────────────────────────────────────────────────────┐
│  TIER 3: Long-Term Memory                                           │
│  ────────────────────────                                           │
│  • Contents: User model, domain knowledge, persistent preferences   │
│  • Storage:  SQLite FTS5 (hermes.db, `long_term_memories` table)    │
│              + optional Honcho cloud sync                           │
│  • Lifetime: Until explicitly deleted or pruned by score            │
│  • Access:   Semantic search triggered by relevance scoring         │
│  • Limit:    No hard limit; prune memories with score < 0.2         │
└─────────────────────────────────────────────────────────────────────┘
```

---

## Configuring Memory in config.yaml

```yaml
# config.yaml — memory section
memory:
  # Working context: controls when compaction triggers
  context:
    compaction_threshold: 0.75   # compress when context is 75% full
    compaction_model: haiku      # use fast model for compaction summaries
    preserve_last_n_turns: 10    # never compact the last 10 turns

  # Session memory
  session:
    enabled: true
    ttl_days: 7                  # memories older than 7 days are cleared
    max_entries: 500             # max memories per session
    auto_inject: true            # inject relevant session memories at start

  # Long-term memory
  long_term:
    enabled: true
    db_path: ~/.hermes/hermes.db
    prune_score_threshold: 0.15  # auto-prune memories scored below this
    auto_recall: true            # search long-term on every new session
    recall_top_k: 10             # inject top 10 most relevant memories

  # Honcho (optional cloud user model)
  honcho:
    enabled: false
    app_id: ""                   # your Honcho app ID
    api_key: ""                  # set via HONCHO_API_KEY env var
    sync_interval_seconds: 300   # sync to Honcho every 5 minutes
```

---

## Memory Search and Recall

Hermes uses SQLite FTS5 (Full-Text Search version 5) for fast semantic-like
searches within the local database.

### How FTS5 Works in Hermes

FTS5 tokenizes memory text and builds an inverted index. Queries match on
exact or fuzzy word stems. It is not true semantic embedding search, but
is fast and works offline.

### Triggering Recall

Recall is triggered automatically at the start of each session. The top-K
memories most relevant to the session topic are injected into the system
prompt.

```python
# Hermes internal recall logic (simplified)
relevant_memories = db.search_fts5(
    query=session_topic_summary,
    table="long_term_memories",
    limit=config.memory.long_term.recall_top_k
)
inject_into_system_prompt(relevant_memories)
```

### Manual Search

```bash
# Search by keyword
hermes memory search "deployment configuration"

# Search by tag
hermes memory search --tag "user_preference"

# Search with minimum relevance score
hermes memory search "API key" --min-score 0.5

# Search in JSON format for scripting
hermes memory search "database" --format json | jq '.[] | .content'
```

### Storing Memories Programmatically

```python
import hermes

# Store a fact from within a skill
await hermes.memory.add(
    content="User confirmed they use Hetzner VPS for all production deployments",
    tags=["infrastructure", "user_preference"],
    importance=0.8  # 0.0–1.0; higher = less likely to be pruned
)

# Store a decision
await hermes.memory.add(
    content="Agreed to use snake_case for all Python variables in this project",
    tags=["coding_convention", "project:myapp"],
    importance=0.9
)
```

---

## Pruning Stale Memories

Over time, the memory database accumulates outdated facts. Regular pruning
keeps recall relevant.

### Automated Pruning (recommended)

```yaml
# config.yaml
memory:
  long_term:
    prune_score_threshold: 0.15    # auto-delete on each recall cycle
    prune_older_than_days: 90      # delete anything untouched for 90 days
```

### Manual Pruning

```bash
# Preview what would be pruned (dry run)
hermes memory prune --older-than 60d --dry-run

# Prune stale memories
hermes memory prune --older-than 60d

# Prune low-importance memories
hermes memory prune --score-below 0.2

# Prune specific tags
hermes memory prune --tag "project:old-project"

# Interactive pruning (review before deleting)
hermes memory prune --interactive
```

### Pruning From a Skill

```python
# Prune memories related to a completed project
await hermes.memory.prune(
    filter={"tags": ["project:alpha"]},
    reason="Project alpha was completed and archived"
)
```

---

## User Modeling with Honcho

Honcho is an optional cloud service that builds a persistent user model
across sessions and devices.

### What Honcho Adds

- Cross-device memory sync (desktop ↔ mobile ↔ web)
- User preference inference from conversation patterns
- Demographic and behavioral segmentation for multi-user deployments
- REST API for exporting user models to external systems

### Setup

```bash
# 1. Install the Honcho plugin
hermes plugin install honcho

# 2. Set credentials
export HONCHO_API_KEY="your_key_here"
hermes config set memory.honcho.enabled true
hermes config set memory.honcho.app_id "your_app_id"

# 3. Initialize your user profile
hermes honcho init

# 4. Verify sync
hermes honcho status
```

### Accessing User Model Data

```python
import hermes

# Get user preferences
user_model = await hermes.honcho.get_user_model()
print(user_model.preferences)
print(user_model.expertise_areas)
print(user_model.communication_style)

# Update the user model
await hermes.honcho.update(
    key="preferred_language",
    value="Python",
    confidence=0.95
)
```

---

## Cross-Session Continuity

To maintain continuity across sessions without Honcho, use long-term memory
with structured tags.

### Pattern: Session Handoff Note

At the end of each session, automatically save a handoff note:

```python
# In your session teardown hook
async def on_session_end(session_summary: str):
    await hermes.memory.add(
        content=f"HANDOFF NOTE [{datetime.now().isoformat()}]: {session_summary}",
        tags=["handoff", "session_continuity"],
        importance=1.0  # never auto-prune
    )
```

### Pattern: Project Context Pinning

Pin important project facts that should always be recalled:

```python
await hermes.memory.add(
    content="Project myapp uses PostgreSQL 16, Node.js 20, and deploys to Hetzner via Docker Compose",
    tags=["project:myapp", "pinned"],  # "pinned" tag excluded from pruning
    importance=1.0
)
```

---

## Pitfalls

1. **Over-storing trivial facts.** Storing every small observation inflates
   the memory database and degrades recall quality. Only store facts that
   will be useful in a future session. Ask: "Would I want this injected
   into a new conversation about this topic?"

2. **Not tagging memories.** Untagged memories are harder to prune
   selectively and cannot be filtered in searches. Always add at least one
   `project:` or `category:` tag.

3. **Compaction happening too early.** If `compaction_threshold` is too low
   (e.g., 0.3), Hermes compresses context aggressively and loses recent
   detail. Set it to 0.7–0.85 for most use cases.

4. **No pruning schedule.** Without pruning, the SQLite database grows
   without bound. Old, incorrect, or irrelevant memories get injected into
   new sessions, degrading response quality. Run `hermes memory prune`
   on a cron schedule.

5. **Storing sensitive data in long-term memory.** API keys, passwords, or
   PII stored in long-term memory persist indefinitely. Never pass secrets
   through `hermes memory add`; use environment variables or a secrets
   manager instead.

---

## Verification

```bash
# Check memory system status
hermes memory status

# Confirm long-term DB exists and has entries
ls -lh ~/.hermes/hermes.db
hermes memory list --limit 5

# Test recall
hermes memory search "test query" --format json | jq length

# Verify compaction config
hermes config get memory.context.compaction_threshold

# Test end-to-end: add, search, delete
hermes memory add --tag "test" "Verification test memory entry"
hermes memory search "verification test"
hermes memory prune --tag "test" --dry-run
hermes memory prune --tag "test"
```
