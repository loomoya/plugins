# Loomoya Plugins

**English** | [中文](./README.zh-CN.md)

> Editor extensions and LSP integration.

Public home for the editor side of Loomoya. The rules engine lives in exactly one place — the CLI and
its LSP server. Editor integrations are thin clients: they do not copy the engine, they connect to
`loomoya lsp` for diagnostics and forward commands to the CLI.

## Components

| Surface | Form | Notes |
| --- | --- | --- |
| VS Code extension | Thin client | Runs active guardrails on open / change / save and publishes diagnostics |
| JetBrains extension | Thin client | Same behaviour via the IntelliJ platform LSP API (commercial IDEs) |
| LSP | stdio JSON-RPC | Any LSP-capable editor can connect |

## Prerequisites

```bash
npm i -g loomoya-cli    # the editor side expects loomoya on PATH
loomoya --version
```

If `loomoya` is not on PATH, point the extension at it with `loomoya.binary` and `loomoya.binaryArgs`.

## Known limits

- The JetBrains plugin uses the IntelliJ platform LSP API, which ships only with commercial IDEs.
  It cannot be installed in Community editions.
- The extension marketplace is Open VSX by default. Extensions that depend on Microsoft's private
  services and account system (for example Copilot) are not supported.
- `didChange` does not re-ingest the whole repository (to keep typing responsive). Trigger a refresh
  when you need updated diagnostics.

## Related

| | |
| --- | --- |
| CLI | https://github.com/loomoya/cli |
| Desktop | https://github.com/loomoya/desk |
| Cloud | https://cloud.loomoya.com |

## Feedback

- Questions and bug reports: open an issue here
- Security issues: **do not open a public issue**, see [SECURITY.md](./SECURITY.md)
