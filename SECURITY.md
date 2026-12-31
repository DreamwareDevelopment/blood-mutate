# Security Policy

## Scope & Threat Model

`blood-mutate` is a local, 100% offline CLI tool and confined stdio MCP server written in pure Blood (`0.0.28`) with zero `unsafe` blocks and zero C FFI.

### Built-In Security Controls
- **Zero live-tree mutation:** Target repository files and default Blood stores are never modified. Scratch directories are created outside the target root and verified via canonical path containment (`!is_under_in(scratch, target)`).
- **Zero shell wrappers:** External commands (`blood`, `git`) are invoked exclusively via `std.sys.Process` direct argv arrays, never via `sh -c`.
- **Confined MCP server:** `blood-mutate mcp --mcp-root DIR` rejects control characters, traversal (`..`), and symlinks resolving outside `--mcp-root` for both input directories and report outputs, and enforces `--max-jobs` caps.
- **Zero network access:** `blood-mutate` declares no `Net`, `Dns`, or `Tls` capabilities.

> **Important:** Running mutation tests executes the target Blood repository's test suite via `blood test`. Only run `blood-mutate` against repositories whose test code you trust to execute locally.

## Reporting a Vulnerability

Please report security issues privately via GitHub Security Advisories on `DreamwareDevelopment/blood-mutate` rather than opening a public issue. Include reproduction steps, Blood toolchain version, and OS/architecture details.
