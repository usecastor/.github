<p align="center">
  <a href="https://usecastor.github.io">
    <picture>
      <source srcset="assets/logo-dark.svg" media="(prefers-color-scheme: dark)">
      <source srcset="assets/logo-light.svg" media="(prefers-color-scheme: light)">
      <img src="assets/logo-light.svg" alt="Castor" width="240">
    </picture>
  </a>
</p>

<p align="center">
  <strong>Private LLM infrastructure without the cloud tax.</strong><br>
  Keep your frontier model for planning. Run file reads, greps, edits, and tests on your own GPU inside a zero-trust Rust sandbox.
</p>

<p align="center">
  <a href="https://www.npmjs.com/package/mcp-castor"><img alt="npm" src="https://img.shields.io/npm/v/mcp-castor?style=flat-square&color=0F52EE"></a>
  <a href="https://github.com/usecastor/castor/actions/workflows/ci.yml"><img alt="CI" src="https://img.shields.io/github/actions/workflow/status/usecastor/castor/ci.yml?style=flat-square&label=CI"></a>
  <a href="https://www.rust-lang.org/"><img alt="Rust 2024" src="https://img.shields.io/badge/Rust-2024-0B1324?style=flat-square&logo=rust&logoColor=white"></a>
  <a href="https://github.com/usecastor/castor/blob/main/LICENSE"><img alt="License AGPL-3.0" src="https://img.shields.io/badge/License-AGPL--3.0-0B1324?style=flat-square"></a>
</p>

<p align="center">
  <a href="https://usecastor.github.io">Website</a> ·
  <a href="https://usecastor.github.io/proof/">Proof Ledger</a> ·
  <a href="https://usecastor.github.io/benchmarks/qwen3-8-27b-rtx-3090/">Benchmarks</a> ·
  <a href="https://usecastor.github.io/deployments/">Deployment Atlas</a> ·
  <a href="https://usecastor.github.io/security/">Security</a> ·
  <a href="https://usecastor.github.io/notes/">Field Notes</a>
</p>

<p align="center">
  <a href="https://usecastor.github.io">
    <img src="assets/alpine-banner.webp" alt="Castor — Alpine Mineral & Glacial Cobalt" width="100%">
  </a>
</p>

---

### Quickstart

```bash
npx -y mcp-castor install --client all
```

- **In-process Rust runtime (`< 0.1 ms` tool dispatch):** Exposes `castor_coworker`, `castor_task`, and `castor_server` over stdio MCP so Claude Code, Antigravity, and Cursor can offload workspace execution to local or VPC OpenAI-compatible engines (`vLLM`, `llama.cpp`, `SGLang`).
- **DGI firewall & token-budget semaphore:** Rejects overloaded mega-prompts before they burn GPU compute, bounds concurrent KV cache allocation, and keeps cloud orchestrator contexts clean.
- **Zero-trust containment:** Five-layer canonical path validation, lexical shell scanning, Linux 5.13+ Landlock confinement, and a 27-grammar tree-sitter AST syntax gate with atomic rollback.

### Public Repositories

| Repository | Purpose | License |
|---|---|---|
| [`usecastor/castor`](https://github.com/usecastor/castor) | Core Rust MCP microkernel, 5-layer sandbox, AST syntax gate, token-budget semaphore, telemetry ledger, and `mcp-castor` npm shim | AGPL-3.0-only *(dual-license available)* |
| [`usecastor/usecastor.github.io`](https://github.com/usecastor/usecastor.github.io) | Public site, 90-day telemetry ledger, benchmark proof, field notes, and GPU deployment atlas | AGPL-3.0-only |
| [`usecastor/.github`](https://github.com/usecastor/.github) | Organization profile, Contributor License Agreement ([`CLA.md`](../CLA.md)), and security policy | — |

### Services & Security

- **Inference tuning, hybrid rollouts, sovereign air-gapped pilots & commercial licensing:** [usecastor.github.io/pricing](https://usecastor.github.io/pricing/) or [`m.abdullah.ali.2523@gmail.com`](mailto:m.abdullah.ali.2523@gmail.com)
- **Security advisories:** Report privately via GitHub Security Advisories or [`m.abdullah.ali.2523@gmail.com`](mailto:m.abdullah.ali.2523@gmail.com)
