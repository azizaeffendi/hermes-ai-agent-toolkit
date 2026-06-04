# Contributing to Hermes AI Agent Toolkit

Thank you for helping improve this toolkit. The templates, documentation, and deployment guides here shape how AI agent systems get built and deployed — quality contributions have a multiplying effect across every project that uses them.

---

## 1. How to Contribute

1. **Fork** this repository
2. **Create a branch** with a descriptive name:
   - `add/redis-memory-backend-template`
   - `fix/docker-compose-network-config`
   - `improve/multi-agent-orchestration-docs`
3. **Make your changes** (see What to Contribute below)
4. **Test your changes** by running the skill with an AI agent and confirming the output is correct and usable
5. **Open a Pull Request** against `main` with a clear title and description

---

## 2. What to Contribute

### Adding Templates

- New templates should be immediately usable — a developer should be able to copy the template, fill in the marked placeholders, and have a working system
- Mark all required placeholders clearly (e.g., `YOUR_API_KEY_HERE`, `# TODO: set your database URL`)
- Include a comment block at the top of every template explaining what it configures and what prerequisites are required
- Templates must use secure defaults: no debug flags enabled, no wildcard CORS, no plaintext secrets, appropriate permission scopes
- If a template has a paired example file (e.g., `config.yaml` + `config.yaml.example`), keep them in sync

### Improving Documentation

- Documentation changes should improve clarity, accuracy, or completeness — not just rephrase existing content
- If a guide describes a setup step that no longer works (due to API changes, version bumps, or platform updates), submit a correction with the updated procedure
- Add version numbers and dates to any guidance that is likely to become stale
- Use concrete examples — prefer `agent.run("summarize this document")` over abstract descriptions

### Adding New Deployment Patterns

- New deployment guides should cover a platform or runtime not already documented
- Each guide should include: prerequisites, step-by-step setup, environment variable configuration, verification steps, and common troubleshooting
- If the deployment has cost implications (e.g., per-invocation pricing, minimum instance requirements), document them
- Security hardening steps should be included, not treated as optional

### Improving Skills

- Skill improvements should be tested with a compatible agent (Hermes Agent or Claude Code) and produce measurably better output
- When improving an existing skill, explain in the PR what the before/after behavior difference is

---

## 3. Guidelines

- **Secure defaults are non-negotiable.** Every template must be safe to deploy as-is. Insecure defaults in templates spread to every project that copies them. When in doubt, default to more restrictive settings.
- **Explain the why.** Comments in templates and prose in documentation that explain the reasoning behind a choice help developers make informed decisions when they need to deviate from the default.
- **Test your changes with an AI agent.** Run the updated skill or documentation with Claude Code or Hermes Agent. Confirm the agent uses the content correctly and that the output it produces is accurate.
- **One topic per file.** A deployment guide for VPS should not contain Docker-specific steps. Keep scope tight and use cross-references.
- **Keep examples runnable.** Code in documentation should be copy-paste executable. If an example requires context that isn't shown, add it or use a clear placeholder.

---

## 4. Pull Request Checklist

Before submitting, confirm:

- [ ] Templates use secure defaults and all placeholders are clearly marked
- [ ] Documentation changes are accurate and tested
- [ ] New deployment guides include prerequisites, setup steps, and verification
- [ ] No secrets, API keys, or real credentials are included in any file
- [ ] Existing formatting conventions are followed
- [ ] The PR description explains what changed and why
- [ ] If a template was changed, the corresponding example file is updated too

---

## 5. Code of Conduct

Be kind. AI agent development is a fast-moving field and people are learning as they go. Disagreements about architecture, tooling, or approach are normal and healthy — keep them focused on the technical question. Condescension, gatekeeping, or personal criticism are not welcome here.

---

## 6. License

By contributing to this repository, you agree that your contributions will be licensed under the [MIT License](./LICENSE) that covers this project. You retain the copyright to your contributions.

---

*Questions? Open an issue and we'll help you get started.*
