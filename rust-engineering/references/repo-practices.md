# Repository Engineering Practices (from `jackdaw` & `blockseg`)

Good engineering patterns observed across the `jackdaw` and `blockseg` workspaces, aligned with `rust-best-practices` and Microsoft's Pragmatic Rust Guidelines (`https://microsoft.github.io/rust-guidelines/agents/all.txt`).

## 1. Crate Architecture and Shared Infrastructure

- **Extract identical plumbing, not look-alike business logic**: Share genuinely uniform infrastructure (process runners, telemetry setup, CLI flag/driver scaffolding, testkit helpers) in a shared crate (`common`). Leave domain models, config validation messages, and reporting formats per-crate when their contracts differ.
- **Granular Cargo features**: In shared libraries, set `default = []` and gate each subsystem behind an explicit feature (`dep:...`) so downstream binaries pay only for what they use.
- **Clean crate packaging**: Published crates specify an explicit `include = ["/src/**/*", "/README.md", ...]` allowlist in `Cargo.toml` so tests, fixtures, and scratch files stay out of `crates.io` tarballs.

## 2. Error Handling, Types, and Public APIs

- **Library vs. application errors**:
  - Follow [error-policy.md](./error-policy.md): canonical error structs in libraries, one application error type in applications.
- **Future-proof public APIs**:
  - Annotate public enums with `#[non_exhaustive]` so variants can be added without breaking semver. Keep struct fields private.
  - Ensure public types implement `Debug` (`M-PUBLIC-DEBUG`) and human-facing/error types implement `Display` (`M-PUBLIC-DISPLAY`).
- **Documentation as a build gate**:
  - Deny `missing_docs` through the workspace lints.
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
- **Vendored code provenance**: Never hand-edit vendored code. Update via a reproducible script (`mise run update-...`) and record an `UPSTREAM` file containing repository URL, ref, commit SHA, and source path.

## 5. Task Runners, Build Environment, and Local CI

- **Single source of truth for commands**: Expose canonical `check`, `lint`, `fmt`, `test`, `doc`, `deny`, and `ci` tasks in `mise.toml`.
- **Use `--locked`**: Pass `--locked` on build, lint, test, and doc commands in CI and git hooks so `Cargo.lock` drift is caught immediately.
- **Build-cache discipline**: Centralize shared env vars (`CARGO_TARGET_DIR`, native library paths) in one sourced script or task config; never set per-invocation `CC`/`CXX`/`CFLAGS`/`RUSTFLAGS` overrides that invalidate C/C++ build scripts (e.g., `libduckdb-sys`, `valhalla`).
- **Fast local git hooks**:
  - `pre-commit`: Run `cargo clippy` (`-D warnings`) and `cargo build` only on crates touched by staged files.
  - `pre-push`: Run `mise run check`, the full gate, including `@slow` and `@network` scenarios.

## 6. Bounded verification

For projects with a `verify-local` manifest, define a `verify` task in the project's `mise.toml`. Pin the controller version and use the project's manifest, adapter, and retained cases. Add `{ task = "verify" }` to `tasks.check.run` for pre-push and add `verify` to the task loop in [CI](../resources/ci.yml). The generic templates leave these project-specific choices open.

- **During development**, explore the affected property with targeted faults. Replay failures against the original build, then check the retained cases against changed code with `verify-local regression`. Preserve the original checks and witnesses.
- **For pre-push and CI**, run retained regressions and a fresh, short campaign with a fixed seed and explicit run, step, and time limits. Require each regression to pass and the campaign to return `NO_FAILURE_WITHIN_BOUNDS`. Fail the task on a violation, inconclusive result, or harness error, including a missing controller.
- **For scheduled CI**, use larger budgets and rotate seeds to explore additional histories. Keep campaign output in ignored `.verify/` directories and promote reproducible failures to version-controlled regression cases.

Record the seed, bounds, properties, witnesses, assumptions, and evidence paths. A successful campaign covers only the explored histories. Verify assumptions about real storage or native scheduling with targeted tests against those dependencies.
