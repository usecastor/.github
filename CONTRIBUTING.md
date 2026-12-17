# Contributing to Castor

Thank you for your interest in contributing to **Castor** (`usecastor`) — a
local-first, zero-trust MCP coding harness.

## Before you contribute

1. **Read the project docs.** Start with
   [`AGENTS.md`](https://github.com/usecastor/castor/blob/main/AGENTS.md) in
   [`usecastor/castor`](https://github.com/usecastor/castor) for architecture
   invariants, line-ending rules (LF everywhere except `.bat`/`.cmd`), and the
   verification gates (`cargo test --all-features`,
   `cargo clippy --all-targets --all-features -- -D warnings`,
   `cargo fmt -- --check`).
2. **Sign the CLA.** All pull requests are governed by our
   [Contributor License Agreement](./CLA.md). You keep your copyright; the CLA
   grants `usecastor` the rights needed to keep the core AGPL-3.0-only while
   offering commercial dual licensing. To sign, reply on your PR with the exact
   phrase: `I have read the CLA Document and I hereby sign the CLA`.
3. **Follow Conventional Commits** (`feat:`, `fix:`, `refactor:`, `test:`,
   `docs:`, `perf:`, `ci:`, `chore:`, `build:`).

## Security issues

Do **not** open public issues for vulnerabilities. Report privately per our
[Security Policy](./SECURITY.md).