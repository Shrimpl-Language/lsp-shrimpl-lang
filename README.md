# Shrimpl 2.0 for Visual Studio Code

[![License: MITNC-1.0](https://img.shields.io/badge/License-MITNC--1.0-red.svg)](LICENSE)

Official VS Code language support and **sovereign pure-C11 Language Server (`shrimpl-lsp`)** for **Shrimpl 2.0** (`.shr`).

## Features

- **Full Shrimpl 2.0 Syntax Highlighting**: Covers `func`, `model`, `class`, `enum`, `match`/`case`, `repeat`, `server`/`endpoint`/`websocket`, MCP (`tool`, `resource`, `prompt`, `plugin`, `capability`, `on`), smart contracts (`contract`, `state`, `event`, `action`, `view`, `emit`, `require`), decorators (`@auth`, `@rate_limit`), `{expr}` string interpolation, and all 19 stdlib namespaces.
- **Zero-Dependency C11 LSP (`shrimpl-lsp`)**:
  - Live diagnostics with UTF-16 ranges and contract purity/determinism checks (`E220`/`E221`/`E222`)
  - Quick-fix code actions (`null` → `none`, undeclared var → `let `, unused param → `_param`)
  - Context-aware dot-member & keyword completions + rich Markdown hover docs
  - Cross-file Go-to-Definition, Find References, and Scope-Aware Rename
  - Signature Help, nested Document Symbols, Semantic Tokens, and canonical 2-space Formatting

## Bundled Binaries & Fallback

macOS Apple Silicon (`darwin-arm64`) and Intel (`darwin-x64`) pure-libc binaries are bundled under `server/`. On other platforms (or when `shrimpl.lsp.path` is configured), the extension falls back cleanly to `shrimpl-lsp` on `PATH`.

## License

Licensed under the **MIT + NO CLAUDE License (`MITNC-1.0`, `SPDX-License-Identifier: LicenseRef-MITNC-1.0`)**. See [LICENSE](LICENSE).
