# blood-mutate

**Mutation testing CLI and confined stdio MCP server for Blood `0.0.28` and AI coding agents.**

100% green tests can still pass when production logic breaks. `blood-mutate` introduces small, Blood-aware single-site mutations into **disposable scratch copies** outside your repository, runs your tests against each mutant with Blood's VM-first engine, and reports every surviving mutant with exact unified diffs, JSON, SARIF 2.1.0, and Markdown PR summaries.

- **Pure Blood `0.0.28`:** zero `unsafe`, zero C FFI, zero network capabilities, MIT licensed.
- **Zero live-tree mutation:** runs a green control baseline first, mutates only isolated scratch copies with per-worker `--db` directories, and restores single files atomically between mutants.
- **Strict outcome taxonomy:** compile/typecheck failures (`unviable`) and hangs (`timeout`, including native `Timeout` and VM `step_budget_exceeded`) never inflate kill rates.
- **Fast local & PR workflows:** VM-first `--engine auto` with automatic native fallback on host-effectful tests, `--diff [BASE]` changed-line scoping, `--jobs N` wave parallelism, `--all-reaching` test targeting, `-x` fail-fast, and deterministic `--sample`/`--seed`/`--shard`.
- **AI-agent native:** built-in 4-tool confined stdio MCP server (`blood-mutate mcp --mcp-root DIR`) + [SKILL.md](SKILL.md).

## Install

### Homebrew (macOS arm64 & Linux)

```sh
brew install DreamwareDevelopment/tap/blood-mutate
```

### Verified release installer or source build

```sh
# From a local checkout (requires Blood 0.0.28+)
./install.sh --from-source

# Or build directly with Blood 0.0.28
blood build --release blood_mutate.main -o blood-mutate
```

## Quick Start

```sh
# Inspect candidate mutation sites without running tests
blood-mutate plan .

# Run mutation testing across the package (VM-first auto engine, 2 workers)
blood-mutate run . --jobs 2

# Fast PR diff gate with SARIF 2.1.0 + Markdown summary
blood-mutate run . \
  --diff origin/main \
  --jobs 2 \
  --min-kill-rate 80 \
  --json mutation-report.json \
  --sarif mutation-report.sarif \
  --markdown mutation-summary.md

# Re-render an existing JSON report
blood-mutate report mutation-report.json --format markdown
```

## Mutation Operators (`--op`)

| Code | Replacements | Built-in Noise Guards |
|---|---|---|
| `rel` | `<` -> `<=`, `<=` -> `<`, `>` -> `>=`, `>=` -> `>`, `==` -> `!=`, `!=` -> `==` | Disambiguates generic `<...>` type arguments (`Vec<Option<T>>`, `decode<T>()`) |
| `bool` | `&&` <-> `\|\|`, `true` <-> `false` | Skips `match` patterns, comments, strings, attributes |
| `neg` | Prefix `!expr` -> `expr` | Prefix position only |
| `arith` | `+` <-> `-`, `*` <-> `/`, `%` -> `*`, `+=` <-> `-=` | Skips unary `-x` and `->` return arrows |
| `lit` | Standalone `0` <-> `1` | Skips `.0`/`.1` tuple indices, `[T; 1]` array lengths, `match` patterns, suffixed/hex/float literals |
| `ret` | Type-guided `return` or body swap (`.None`, `false`/`true`, `0`/`1`, `""`) | Bounded to 1 swap per return statement or returnless function |

Suppress intentional equivalent mutants inline or on the line above with `// blood-mutate: skip`.

## Strict Outcome Taxonomy

`blood-mutate` evaluates `blood test --json` output in strict precedence order:

1. **Process wall timeout** -> `timeout`
2. **Native per-test `Timeout`** (`exit_code: 1`, `observation.stop: "Timeout"`) -> `timeout`
3. **VM infinite-loop step budget** (`exit_code: 2`, `stop: "Gap"`, `step_budget_exceeded`) -> `timeout`
4. **Runtime assertion/trap failure** (`observation.stop: "Failed"`) -> `killed`
5. **Non-budget VM `Gap` under `--engine auto`** -> automatic single-mutant re-run on `--engine native`
6. **Load/check/lower/emit refusal** (`refused > 0`) -> `unviable` (never counts as killed)
7. **Zero matching tests** -> `survived` with `untested: true`
8. **All reaching tests passed** -> `survived`

Kill rate formula: `killed / (killed + survived)` (`timeout` excluded by default; opt in with `--timeout-as-killed`).

## Confined Stdio MCP Server

```sh
blood-mutate mcp --mcp-root /path/to/workspace --max-jobs 2
```

Exposes 4 tools over newline-delimited JSON-RPC stdio (`pkg/mcp` + `pkg/mcp/stdio`):
- `blood_mutate_plan`: discover and filter candidate mutation sites
- `blood_mutate_run`: run isolated scratch-copy mutation testing (never edits live files)
- `blood_mutate_diff`: inspect unified diff & metadata for a single `mutant_id`
- `blood_mutate_report`: re-render or status-filter a saved JSON report

Every input and output path is normalized and symlink-resolved against `--mcp-root`. See [SKILL.md](SKILL.md) and [SECURITY.md](SECURITY.md).

## Proving Ground: Dogfooding on `bloodcrawler`

On [`DreamwareDevelopment/bloodcrawler`](https://github.com/DreamwareDevelopment/bloodcrawler) (82 passing Blood `0.0.28` tests across 36 source files, 5,473 discovered mutation sites), a 24-mutant sample across `parse/url.blood`, `parse/robots.blood`, and `parse/simhash.blood` ran with **0 unviable mutants** (100% clean compilation via hybrid `BLOOD_TEST_VM=1`) and immediately surfaced **11 genuine surviving mutants** (54.2% kill rate), including:

- `parse/url.blood:182` (`host_in_scope`): flipping `if s.is_empty() || c.is_empty() { return false }` to `return true` survived all 82 tests.
- `parse/url.blood:150` (`url_origin`): inverting `u.scheme == "https" && p == 443u16` to `p != 443u16` survived.
- `parse/url.blood:222` (`is_hex_or_uuid`): changing `b <= 'F'` to `b < 'F'` survived (uppercase `'F'` never exercised).
- `parse/robots.blood:68` (`parse_delay_ms`): changing `f < 0.0 || f > 600.0` to `&&` survived (negative and >600s crawl delays untested).
- `parse/robots.blood:160` (`robots_pattern_matches`): slicing `pattern[1..(plen - 1)]` instead of `pattern[0..(plen - 1)]` on `$`-anchored rules survived.
- `parse/simhash.blood:54` (`compute_exact_text_hash`): changing `words.len == 0` to `words.len == 1` survived.

## License

MIT. See [LICENSE](LICENSE).
