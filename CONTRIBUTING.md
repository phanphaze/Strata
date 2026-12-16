# Contributing to Strata

Start with the [task workflow](AGENTS.md). Branch from current `main` using
`type/ST-NNN-short-description`. Keep one task per pull request.

## Local checks

After [setup](README.md#local-setup), run these from the workspace root.

```sh
cargo fmt --all -- --check
cargo check --workspace --all-targets --locked
cargo clippy --workspace --all-targets --locked -- -D warnings
cargo test --workspace --locked
cargo build --workspace --locked
git diff --check
git diff --cached --check
```

Use `cargo test -p strata-engine --locked` to isolate the engine.
The initial library has no tests. A zero-test run checks that the harness
builds and starts. Add deterministic tests with the first behavior.

Keep `Cargo.lock` in Git. Review intentional dependency changes with the
lockfile diff. The `--locked` checks fail if Cargo needs to rewrite it.

## Review

Target `main` and link the Notion task. Include the scope, acceptance evidence,
commands and results, skipped checks, remaining risks and screenshots for UI
changes. Resolve CI and review feedback before merging with Cadence's approval.
