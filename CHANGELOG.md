# Changelog

All notable changes to `blood-mutate` are documented in this file.

## [0.1.0] - 2026-12-31

### Added
- Pure-Blood (`0.0.28`) lexical scanner supporting line/doc comments, escaped & `${...}` interpolated strings, raw strings (`r"..."`, `r#"..."#`), triple-quoted block strings, char literals, raw identifiers (`r#test`), and `// blood-mutate: skip` pragmas.
- Six high-signal mutation operator families (`rel`, `bool`, `neg`, `arith`, `lit`, `ret`) with generic `<...>` disambiguation and exclusion of `test` blocks, `match` arm patterns, attributes, tuple indices, and fixed-array length counts.
- Isolated scratch-copy execution engine with green control gate, per-worker seeded `--db` directories, wave-parallel execution (`--jobs N`), `BLOOD_JOBS=1` + `BLOOD_NO_VERDICT_CACHE=1`, single-file atomic restore, and VM-first `--engine auto` with automatic single-mutant native fallback.
- Strict 8-step Blood `0.0.28` outcome precedence distinguishing `killed`, `survived` (plus `untested` flag), `unviable`, and `timeout` (handling both native `Timeout` and VM `step_budget_exceeded`).
- `--diff [BASE]` git hunk scoping, deterministic `--sample`/`--seed`/`--shard I/N`, and `--min-kill-rate` CI gate.
- Output formatters: terminal summary with unified diffs, JSON v1 (`schema_version: 1`), SARIF 2.1.0, and Markdown PR summary.
- Confined 4-tool stdio MCP server (`blood_mutate_plan`, `blood_mutate_run`, `blood_mutate_diff`, `blood_mutate_report`) built on pure `pkg/mcp` + `pkg/mcp/stdio`.
- SHA-pinned CI, HOL Blood Scanner, HOL reporting, and multi-platform SLSA-attested release workflows.
