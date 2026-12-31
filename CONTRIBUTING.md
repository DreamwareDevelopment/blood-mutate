# Contributing to blood-mutate

Contributions are welcome. `blood-mutate` targets Blood `0.0.28` with strict safety and code-quality bars:

- **Zero `unsafe` and zero C FFI:** Keep the package pure Blood so HOL Blood Scanner remains Grade A / `Gate: Clear`.
- **Zero shell wrappers:** Always invoke subprocesses through direct argv arrays (`std.sys.Process`).
- **Lexicon lint clean:** `blood-lint.json` enables `{"lexicon": true}`. Avoid `Opts`, `Cfg`, `Ctx`, `Ctrl`, and `Err` type/service/trait suffixes.

## Local Verification

```sh
blood check
blood lint
blood lint --dead --entry blood_mutate.main
blood test --show-output
blood test --guard
blood test --release --asan
blood build --release blood_mutate.main -o blood-mutate
```

All pull requests run full check, lexicon lint, dead-code audit, guard + ASan test suites, and HOL Blood Scanner in CI.
