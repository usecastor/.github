# Security Policy

Castor is a local-first, zero-trust MCP coding harness: a cloud peer plans and
reviews while a sandboxed local coworker executes the work. Every repository in
`usecastor` follows the security defaults below.

Castor enforces multi-layer containment: a canonical path normalizer and
realpath workspace anchor, lexical shell-command scanning, structural AST
syntax gating on file writes, and per-OS sandboxing (Linux Landlock +
seccomp, Windows restricted-token + Job Object, macOS Seatbelt).

## Reporting a Vulnerability

**Do NOT open a public GitHub issue for a security vulnerability.**

Instead, report privately via either:

1. **GitHub Private Vulnerability Reporting** under the Security tab of the
   relevant repository, or
2. Email **[`security@usecastor.dev`](mailto:security@usecastor.dev)** with the
   subject line **`[Security] <short description>`**, including reproduction
   steps, the affected component, and the version/commit you tested against.

We acknowledge reports within **3 business days**, triage within **7 calendar
days**, and coordinate a fix before any public disclosure.

## What is in scope

- Sandbox escape (path traversal, symlink/junction escape, out-of-workspace writes)
- Shell / command injection in the command validator or executor
- Credential or secret exposure (tokens, keys written to logs or committed files)
- MCP server attack surface (unauthenticated endpoints, stdio-purity violations)
- Supply-chain issues in dependencies

Out of scope: behavior explicitly documented and intended, issues requiring
physical access or a compromised/root account, theoretical issues with no
realistic attack path, and vulnerabilities in upstream projects (report those
to their maintainers; we will coordinate if it affects Castor).

## Safe Harbor

We consider security research conducted in good faith to be authorized. If you
follow this disclosure policy — private reporting, no privacy violations, no
data destruction, no social engineering, no extortion, and no public
disclosure before a fix ships — we will not pursue legal action against you
for your research, and we will not initiate or support legal action against
anyone who does the same.

## Autonomous Execution & No-Warranty Disclaimer

Castor is an autonomous coding agent: it executes shell commands, reads and
writes files, and makes network requests on the operator's behalf, bounded by
the sandbox configuration it enforces. **The operator is responsible for** the
sandbox boundaries they choose, the credentials available in their environment,
and the review of outputs produced by the agent and its underlying models.
Castor is provided "AS IS", without warranty of any kind, under
AGPL-3.0-only §§ 15–16 (no warranty; no liability).