# Castor

**Keep your frontier model. Stop paying it to read files.**

Castor is a local-first AI agent microkernel written in Rust that pairs your frontier cloud model (Claude, Gemini, GPT) with an open-weight local peer (`Qwen3.8-27B`, `Ternary-Bonsai`, or any OpenAI-compatible engine) running on your own GPU inside a 5-layer zero-trust sandbox.

### Quickstart

```bash
npx -y mcp-castor install --client all
```

### Repositories

| Repository | Purpose | License |
|---|---|---|
| [`usecastor/castor`](https://github.com/usecastor/castor) | Core Rust MCP microkernel, sandbox, AST syntax gate, semaphore, and npm shim (`mcp-castor`) | AGPL-3.0-only (Commercial Dual-License available) |
| [`usecastor/usecastor.github.io`](https://github.com/usecastor/usecastor.github.io) | Official website & benchmark reports (`https://usecastor.github.io`) | AGPL-3.0-only |

### Commercial & Security Contact

- **Website:** https://usecastor.github.io
- **npm:** https://www.npmjs.com/package/mcp-castor
- **Commercial Dual-Licensing, Turnkey Sprints & Air-Gap Pilots:** `m.abdullah.ali.2523@gmail.com`
- **Security Advisories:** Report privately via GitHub Security Advisories or `m.abdullah.ali.2523@gmail.com`
