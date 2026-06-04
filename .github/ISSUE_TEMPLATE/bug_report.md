---
name: Bug Report
about: Report broken or unexpected agent behavior, tool errors, or memory issues
title: "fix: [short description of the bug]"
labels: ["type:bug", "status:needs-info"]
assignees: []
---

## Summary

<!-- One or two sentences describing what is broken. Be specific about which
     component is affected: agent loop, memory, tool, skill, config, etc. -->

## Steps to Reproduce

1. 
2. 
3. 

## Expected Behavior

<!-- What the agent should have done. -->

## Actual Behavior

<!-- What it actually did. Include the full error message and stack trace. -->

## Agent Configuration

| Field               | Value |
|---------------------|-------|
| Hermes version      |       |
| Model               |       |
| Backend             |       |
| Terminal backend    |       |
| OS / platform       |       |
| Python version      |       |
| Toolkit version     |       |

## Relevant Config

```yaml
# Paste the relevant sections of your config.yaml here
# (REMOVE any API keys before pasting)
```

## Session Transcript

```
# Paste the relevant portion of the conversation that triggered the bug
# Use `hermes session export --last` to get the transcript
```

## Logs

```
# Paste relevant log lines from ~/.hermes/hermes.log
# or run with HERMES_LOG_LEVEL=DEBUG and paste the debug output
```

## Additional Context

<!-- Is this a regression? Did it work in a previous version?
     Any related issues or PRs? -->

## Checklist

- [ ] I searched for existing issues before creating this one
- [ ] I removed API keys and secrets from the config and logs above
- [ ] I included the exact steps to reproduce
- [ ] I included the full error message and stack trace
