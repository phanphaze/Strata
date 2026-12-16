# Strata

A competitive abstract strategy game and AI research platform exploring adversarial search, self-play reinforcement learning, and neural-guided decision making.

The Cargo workspace currently contains a dependency-free library target,
[`strata-engine`](crates/engine). It builds independently of the browser and
Python. Game rules and a playable client are still to come.

## Local setup

Install Git, [rustup](https://rustup.rs/) and a native linker. On Windows
use the Visual Studio C++ Build Tools with a Windows SDK, or work inside
WSL with a C compiler and development libraries installed.

```sh
git clone https://github.com/phanphaze/Strata.git
cd Strata
cargo build --workspace --locked
```

For an existing checkout, run just the build from the repository root.
The first invocation uses [the pinned toolchain](rust-toolchain.toml) and
may download Rust, rustfmt and Clippy. A successful build writes the library
under `target/debug/` by default.

On ARM64 Linux or ARM64 WSL without a system linker, the current library
can also use Rust's bundled linker. From the repository root, run these
commands in the same shell as the checks.

```sh
rustup target add aarch64-unknown-linux-musl
export CARGO_BUILD_TARGET=aarch64-unknown-linux-musl
export CARGO_TARGET_AARCH64_UNKNOWN_LINUX_MUSL_LINKER=rust-lld
cargo build --workspace --locked
```

See [CONTRIBUTING.md](CONTRIBUTING.md) for local checks and
[AGENTS.md](AGENTS.md) for the project workflow and design references.
