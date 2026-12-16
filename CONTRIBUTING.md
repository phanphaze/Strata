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

## Continuous integration

[CI](.github/workflows/ci.yml) runs on pull requests into `main` and pushes
to `main`. Linux runs all five Cargo commands above. Windows runs the same
test command with native MSVC so that building and linking the test binaries
is checked on both platforms. Both jobs use rustup and the repository's
[`rust-toolchain.toml`](rust-toolchain.toml). Compare `rustc -Vv` with the
job log if a failure occurs on only one platform.

Linux checks whitespace from the PR base to GitHub's test merge, or from
the previous tip to the new tip on a push. To check committed changes
locally on a feature branch, run `git fetch origin` and
`git diff --check origin/main...HEAD`. The two local diff commands above
cover unstaged and staged edits separately.

Each job starts with a fresh checkout. Cargo reuses build output between
steps in the same job. Revisit cross-run caching when dependencies make
clean builds expensive.

## Tests and dependencies

Use `cargo test -p strata-engine --locked` to isolate the engine.
The initial library has no tests. A zero-test run checks that the harness
builds and starts. Add deterministic tests with the first behavior.

Keep `Cargo.lock` in Git. Review intentional dependency changes with the
lockfile diff. The `--locked` checks fail if Cargo needs to rewrite it.

## Review

Target `main` and link the Notion task. Include the scope, acceptance evidence,
commands and results, skipped checks, remaining risks and screenshots for UI
changes. Resolve CI and review feedback before merging with Cadence's approval.
