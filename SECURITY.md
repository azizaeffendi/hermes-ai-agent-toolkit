# Security Policy

## Supported Versions

This repository contains templates, documentation, and deployment guides for AI agent systems. The content is actively maintained and updated.

| Version | Supported |
| ------- | --------- |
| latest (main) | Yes |

---

## Reporting a Vulnerability

If templates or documentation here contain **security vulnerabilities**, report them immediately.

Templates are copied into real production systems. A vulnerability in a template propagates to every project that uses it. We treat template security with the same seriousness as application security.

### How to Report

Open a [GitHub Issue](../../issues/new) with the label `security-content-issue` and include:

1. **Which file** contains the vulnerability (full path or link)
2. **What the issue is** (quote the relevant section)
3. **Why it is a security risk** (explanation with references if possible)
4. **What the correct content should be** (your suggested fix or direction)

> For disclosures involving a real security incident in a production system caused by following this toolkit's templates or guidance, you may also contact the author directly via GitHub.

---

## What to Expect

| Timeline | Action |
| -------- | ------ |
| Within 48 hours | Acknowledgement of your report |
| Within 7 days | Assessment and initial response |
| Within 14 days | Fix published or explanation provided |

You will be credited in the changelog for valid reports unless you prefer to remain anonymous.

---

## Scope

### In Scope

- Template configurations with insecure defaults (e.g., disabled auth, exposed debug endpoints, world-readable secrets)
- Deployment guides that skip TLS, expose management ports, or use plaintext credentials
- Agent orchestration patterns vulnerable to prompt injection or tool misuse
- Memory management patterns that leak sensitive conversation data
- Docker or infrastructure configurations with dangerous defaults
- Documentation that incorrectly describes security properties, leading to false confidence

### Out of Scope

- Theoretical vulnerabilities with no practical exploitation path in the described use case
- Stylistic disagreements about architecture choices
- Requests for new templates or guides (use a standard feature request issue instead)
- Vulnerabilities in third-party platforms or runtimes referenced (report those upstream)

---

## Philosophy

AI agent systems operate with significant autonomy and often have access to sensitive tools, data, and APIs. The templates and patterns in this toolkit shape how those systems are built. We believe secure defaults are not optional — every template should be safe to deploy as-is, and every guide should lead to a secure outcome.

---

*Maintained by [azizaeffendi](https://github.com/azizaeffendi)*
