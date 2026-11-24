# Repository Engineering Practices (from `jackdaw` & `blockseg`)

Good engineering patterns observed across the `jackdaw` and `blockseg` workspaces, aligned with `rust-best-practices` and Microsoft's Pragmatic Rust Guidelines (`https://microsoft.github.io/rust-guidelines/agents/all.txt`).

## 1. Crate Architecture and Shared Infrastructure

- **Extract identical plumbing, not look-alike business logic**: Share genuinely uniform infrastructure (process runners, telemetry setup, CLI flag/driver scaffolding, testkit helpers) in a shared crate (`common`). Leave domain models, config validation messages, and reporting formats per-crate when their contracts differ.
- **Granular Cargo features**: In shared libraries, set `default = []` and gate each subsystem behind an explicit feature (`dep:...`) so downstream binaries pay only for what they use.
- **Clean crate packaging**: Published crates specify an explicit `include = ["/src/**/*", "/README.md", ...]` allowlist in `Cargo.toml` so tests, fixtures, and scratch files stay out of `crates.io` tarballs.

## 2. Error Handling, Types, and Public APIs

- **Library vs. application errors**:
  - Libraries define typed error types (`thiserror` / `snafu` or Microsoft's `M-ERRORS-CANONICAL-STRUCTS` pattern with source chain and context) and avoid `unwrap()`/`expect()`/`panic!()`.
  - Applications/binaries may use `anyhow` at the top level to attach context and format exit diagnostics.
- **Future-proof public APIs**:
  - Annotate public enums and error structs with `#[non_exhaustive]` so variants/fields can be added without breaking semver.
  - Ensure public types implement `Debug` (`M-PUBLIC-DEBUG`) and human-facing/error types implement `Display` (`M-PUBLIC-DISPLAY`).
- **Documentation as a build gate**:
  - Enable `#![warn(missing_docs)]` (or `#![deny(missing_docs)]`) at `lib.rs` root.
  - Check docs with `RUSTDOCFLAGS="-D warnings" cargo doc --workspace --no-deps --locked` (and `--no-default-features` when features gate doc links).

## 3. Feature Hygiene, MSRV, and Cross-Target Checks

- **Verify feature independence**: Run `cargo hack clippy -p <lib> --each-feature --no-dev-deps -- -D warnings` (or loop features) so missing `#[cfg(feature = "...")]` gates fail immediately rather than hiding behind `--all-features` or dev-dependencies.
- **Pin toolchain and MSRV**:
  - Pin the development toolchain in `rust-toolchain.toml` or `mise.toml`.
  - Declare `rust-version` in `[workspace.package]` and verify MSRV compilation in CI (`cargo +<msrv> check --workspace --all-features --locked`).
- **Wasm / platform gates**: When a library supports `wasm32-*` targets, isolate OS-only dependencies under `[target.'cfg(not(target_family = "wasm"))'.dependencies]` and keep Wasm clippy + smoke tests in CI.

## 4. Supply Chain, Security, and Provenance

- **Dependency policy (`deny.toml`)**: Enforce `cargo deny check licenses bans sources`:
  - `wildcards = "deny"` (except `allow-wildcard-paths = true` for workspace path deps).
  - `unknown-registry = "deny"` and `unknown-git = "deny"`.
  - Explicit license allowlist matching the project's license.
- **Vulnerability auditing (`cargo audit`)**: Run `cargo audit` in CI; document any unavoidable temporary advisory ignores in `.cargo/audit.toml` with the exact reason and removal condition.
- **Semver checks**: For published libraries, run `cargo semver-checks -p <crate> --all-features` before releasing.
- **Vendored code provenance**: Never hand-edit vendored code. Update via a reproducible script (`just update-...`) and record an `UPSTREAM` file containing repository URL, ref, commit SHA, and source path.

## 5. Task Runners, Build Environment, and Local CI

- **Single source of truth for commands**: Expose canonical `check`, `lint`, `fmt`, `test`, `doc`, `deny`, and `ci` recipes via `justfile` or `mise.toml`.
- **Use `--locked`**: Pass `--locked` on build, lint, test, and doc commands in CI and git hooks so `Cargo.lock` drift is caught immediately.
- **Build-cache discipline**: Centralize shared env vars (`CARGO_TARGET_DIR`, native library paths) in one sourced script or task config; never set per-invocation `CC`/`CXX`/`CFLAGS`/`RUSTFLAGS` overrides that invalidate C/C++ build scripts (e.g., `libduckdb-sys`, `valhalla`).
- **Fast local git hooks**:
  - `pre-commit`: Run `cargo clippy` (`-D warnings`) and `cargo build` only on crates touched by staged files.
  - `pre-push`: Run offline BDD + unit tests on changed crates; keep `@slow`, `@network`, and large-fixture suites opt-in.
