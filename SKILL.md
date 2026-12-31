---
name: blood-mutate
description: Run Blood 0.0.28 mutation testing via CLI or confined stdio MCP server to prove test suites catch real logic bugs without ever mutating live working trees.
---

# blood-mutate Agent Skill

Use `blood-mutate` to verify that a Blood test suite genuinely fails when production code breaks. Every mutant executes inside an isolated disposable scratch directory outside the target repository, with a green control gate first and strict outcome classification so compile errors and timeouts never inflate kill rates.

## Safety Guarantees

1. **Zero live-tree mutation:** Target files and the repo's default Blood store are never modified.
2. **Strict outcome taxonomy:**
   - `killed`: Compiled cleanly and failed an assertion or runtime check (`observation.stop == "Failed"`).
   - `survived`: Compiled cleanly and all reaching tests passed (or `untested: true` when zero tests reach the file). Real test gap.
   - `unviable`: Failed load/check/lower/emit before execution. Excluded from kill-rate denominator.
   - `timeout`: Exceeded wall timeout, native per-test `Timeout`, or VM `step_budget_exceeded`. Excluded from kill-rate denominator by default.
3. **Confined MCP access:** `blood-mutate mcp --mcp-root DIR` canonicalizes and symlink-checks every input and output path against `--mcp-root`, and caps worker concurrency to `--max-jobs`.

## CLI Quick Reference

```sh
# 1. Inspect candidate mutants without running tests
blood-mutate plan . --json
blood-mutate plan . --diff origin/main --op rel,bool,neg

# 2. Run isolated mutation testing (VM-first auto engine, 2 parallel workers)
blood-mutate run . --jobs 2 --min-kill-rate 80

# 3. PR diff gate with SARIF 2.1.0 + Markdown + JSON outputs
blood-mutate run . \
  --diff origin/main \
  --jobs 2 \
  --json reports/mutation.json \
  --sarif reports/mutation.sarif \
  --markdown reports/mutation.md \
  --min-kill-rate 80

# 4. Re-render a saved JSON report
blood-mutate report reports/mutation.json --format markdown
blood-mutate report reports/mutation.json --format sarif

# 5. Start the confined 4-tool stdio MCP server
blood-mutate mcp --mcp-root /path/to/workspace --max-jobs 2
```

## Operator Families (`--op`)

| Code | Mutations | Noise Guards |
|---|---|---|
| `rel` | `<` -> `<=`, `<=` -> `<`, `>` -> `>=`, `>=` -> `>`, `==` -> `!=`, `!=` -> `==` | Skips generic `<...>` type arguments, comments, strings |
| `bool` | `&&` <-> `\|\|`, `true` <-> `false` | Skips `match` patterns and attributes |
| `neg` | Prefix `!expr` -> `expr` | Prefix position only (never `!=`) |
| `arith` | `+` <-> `-`, `*` <-> `/`, `%` -> `*`, `+=` <-> `-=` | Skips unary `-x` and `->` arrows |
| `lit` | Standalone `0` <-> `1` | Skips `.0`/`.1` tuple indices, `[T; 1]` array lengths, `match` patterns, suffixed/hex/float literals |
| `ret` | Type-guided `return` or body swap (`.None`, `false`/`true`, `0`/`1`, `""`) | Bounded to 1 swap per return statement or returnless function |

Add `// blood-mutate: skip` on a line (or the line directly above it) to suppress intentional equivalent mutants.

## MCP Tools

Configure your MCP client with:

```json
{
  "command": "blood-mutate",
  "args": ["mcp", "--mcp-root", "/abs/path/to/workspace", "--max-jobs", "2"]
}
```

- `blood_mutate_plan` (read-only): Discover candidate mutation sites with optional `diff_base`, `files`, `excludes`, `operators`, `sample`, `seed`, `shard`.
- `blood_mutate_run` (isolated scratch only): Execute control + selected mutants in scratch copies outside the target repo; optionally write JSON/SARIF/Markdown outputs inside `--mcp-root`.
- `blood_mutate_diff` (read-only): Return exact unified diff and metadata for one `mutant_id`.
- `blood_mutate_report` (read-only): Re-render or status-filter (`killed`, `survived`, `unviable`, `timeout`, `all`) a saved JSON report.
