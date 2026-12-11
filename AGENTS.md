# AGENTS.md

`shipcheck` is a small Rust CLI: it reads `.shipcheck.yml`, runs each check's `cmd` through `sh -c` in parallel, prints a PASS/WARN/FAIL table, and exits 0, 1 or 2. The README is the user contract: flags, exit codes and the `--json` schema.

## Layout

- `src/lib.rs`: argument and config parsing, running one check, and the JSON report, plus their unit tests.
- `src/main.rs`: runs the checks in parallel on scoped threads, prints the table, and sets the exit code.
- `tests/cli.rs`: integration tests. They run the built binary, most of them against a config written to a fresh directory under the system temp directory.
- `.shipcheck.yml`: this repo's own gate. It is also the example config.

## Test

```sh
cargo test                                   # 25 unit + 21 integration tests
cargo clippy --all-targets -- -D warnings
cargo fmt --check
```

There is no CI workflow, so run all three before you open a PR.

`cargo run -q` runs this repo's own `.shipcheck.yml`. Its `disk space` check fails whenever `/` is 90% full or more. A FAIL there is about the machine, not the code.

## Rules for changes

- Exit codes are an interface: 0 when every required check passes, 1 when a required check fails, 2 for a config error (missing file, invalid YAML, zero checks). A check whose `sh -c` cannot be started counts as FAIL and exits 1, even when the check is `optional`. Keep this behaviour, and add a test in `tests/cli.rs` for any new path.
- With `--json`, stdout carries only the JSON report. Send all human output to stderr in that mode. The exception is `--version` (or `-V`): it is handled first and prints plain text, even with `--json`.
- If you change a flag, an exit code or a JSON field, update the README tables and the `--json` schema section in the same PR.
- Keep the dependency list short: `serde`, `serde_yaml`, `serde_json`.
- Install it locally with `cargo install --path .` only when the user asks. It writes `~/.cargo/bin/shipcheck`.
