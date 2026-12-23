# Shrimpl 2.0 for Visual Studio Code

[![License: MITNC-1.0](https://img.shields.io/badge/License-MITNC--1.0-red.svg)](LICENSE)

Official VS Code language support, **sovereign pure-C11 Language Server (`shrimpl-lsp`)**, and **built-in DAP Debugger (`shrimpl dap`)** for **Shrimpl 2.0** (`.shr`).

## Features

- **Full Shrimpl 2.0 Syntax Highlighting**: Covers `func`, `model`, `class`, `enum`, `match`/`case`, `repeat`, `server`/`endpoint`/`websocket`, MCP (`tool`, `resource`, `prompt`, `plugin`, `capability`, `on`), smart contracts (`contract`, `state`, `event`, `action`, `view`, `emit`, `require`), decorators (`@auth`, `@rate_limit`), `{expr}` string interpolation, and all 24 stdlib namespaces including native AI/LLM/JEPA (`tensor`, `nn`, `optim`, `jepa`, `tokenizer`).
- **Zero-Dependency C11 LSP (`shrimpl-lsp`)**:
  - Live diagnostics with UTF-16 ranges and contract purity/determinism checks (`E220`/`E221`/`E222`)
  - Quick-fix code actions (`null` → `none`, undeclared var → `let `, unused param → `_param`)
  - Context-aware dot-member & keyword completions (including `tensor.*`, `nn.*`, `optim.*`, `jepa.*`, `tokenizer.*`, `crypto.keccak256`) + rich Markdown hover docs
  - Cross-file Go-to-Definition, Find References, and Scope-Aware Rename
  - Signature Help, nested Document Symbols, Semantic Tokens, and canonical 2-space Formatting
- **Native C11 DAP Debugger (`shrimpl dap`)**:
  - Breakpoints, `stopOnEntry`, step-over (`next`), step-in (`stepIn`), step-out (`stepOut`), call stack inspection, live Locals & Globals scopes, hover/watch `evaluate`, and captured Debug Console output.
  - Configure the runtime path via `shrimpl.runtime.path` (defaults to `shrimpl` on `PATH`).

## Bundled Binaries & Fallback

macOS Apple Silicon (`darwin-arm64`) and Intel (`darwin-x64`) pure-libc binaries are bundled under `server/`. On Linux and Windows (or when `shrimpl.lsp.path` is configured), the extension falls back cleanly to `shrimpl-lsp` on `PATH`.

## License

Licensed under the **MIT + NO CLAUDE License (`MITNC-1.0`, `SPDX-License-Identifier: LicenseRef-MITNC-1.0`)**. See [LICENSE](LICENSE).
