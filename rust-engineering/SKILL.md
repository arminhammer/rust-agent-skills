---
name: rust-engineering
description: >-
  Write, refactor, review, and scaffold Rust code and crates using Clippy pedantic
  and panic-free lints, mandatory red-first BDD test-driven development with Cucumber,
  the rust-best-practices skill, Microsoft's Pragmatic Rust Guidelines
  (https://microsoft.github.io/rust-guidelines/agents/all.txt), and repository
  engineering practices derived from jackdaw and blockseg.
---

# Rust Engineering

Follow this workflow whenever writing, modifying, reviewing, or scaffolding Rust code.

## 1. Load Required Guidelines First

Before designing or writing non-trivial Rust code:

1. **Activate `rust-best-practices`**: Read the `rust-best-practices` skill and its relevant chapters (`references/chapter_01.md` through `chapter_09.md`) for borrowing/ownership, Clippy, performance, error handling, testing, generics, type-state, docs, and pointers.
2. **Consult Microsoft's Pragmatic Rust Guidelines**: Fetch and read `https://microsoft.github.io/rust-guidelines/agents/all.txt` (via web fetch/browser/curl if network is available, or a locally cached copy if offline). Apply its checklist (`M-*` rules) across API design, error structs (`M-ERRORS-CANONICAL-STRUCTS` for libraries vs `M-APP-ERROR` for applications), lint overrides (`M-LINT-OVERRIDE-EXPECT`), `Debug`/`Display` (`M-PUBLIC-DEBUG`, `M-PUBLIC-DISPLAY`), panic discipline (`M-PANIC-ON-BUG`), async signatures, and module structure.

## 2. Enforce Red-First BDD Test-Driven Development

All new behavior and bug fixes follow **Red -> Green -> Refactor**:

1. **Red**: Write or update a Gherkin `.feature` scenario (`Given` / `When` / `Then`) describing the observable behavior first, along with its step definitions in the Cucumber test suite. Run the BDD test target and **watch it fail** (either an assertion failure or a step-definition failure via `.fail_on_skipped()`).
2. **Green**: Implement the minimal, idiomatic Rust code needed to pass the scenario.
3. **Supplement & Refactor**:
   - Add focused `#[cfg(test)]` unit tests for internal edge cases (descriptive behavior names, one behavior per test).
   - Add executable doc tests (`///`) for public API examples.
   - Use `trybuild` compile-fail UI tests when enforcing compile-time invariants (macros, type-state, determinism guards).
   - Keep test-only helpers in a dedicated dev-dependency crate (e.g., `testkit`) so production binaries never link test utilities.

For runner setup, tag conventions (`@todo`, `@implemented`, `@slow`, `@network`, `@region`), hang watchdogs, and isolated `World` patterns, read [references/bdd-conventions.md](./references/bdd-conventions.md) and [resources/bdd_runner.rs](./resources/bdd_runner.rs).

## 3. Configure and Enforce Clippy Pedantic

Every Rust crate or workspace must have Clippy `pedantic` and panic-prevention lints configured and passing with `-D warnings`:

- **Configure `Cargo.toml`**: Ensure `[workspace.lints.clippy]` (inherited via `[lints] workspace = true`) or `[lints.clippy]` enables `pedantic = { level = "warn", priority = -1 }` (or `"deny"`), alongside strict safety/correctness lints (`unwrap_used`, `expect_used`, `panic`, `indexing_slicing`, `fallible_impl_from`, `wildcard_enum_match_arm`, `unneeded_field_pattern`, `fn_params_excessive_bools`, `must_use_candidate`) and `missing_docs` for libraries. Use [resources/Cargo.lints.toml](./resources/Cargo.lints.toml) as the baseline.
- **No silent `#[allow]` in production code**: Refactor the code first. If an override is genuinely required, use `#[expect(clippy::..., reason = "...")]` with a concise justification (never bare `#[allow(...)]`). Test binaries and `#[cfg(test)]` modules may exempt `unwrap_used`, `expect_used`, `panic`, and `indexing_slicing`.
- **Run Clippy cleanly**:
  ```bash
  cargo clippy --workspace --all-targets --all-features --locked -- -D warnings
  ```
  (If a workspace defines heavy opt-in C++/bundled build features that are reserved for release/CI, use the project's canonical `just` or `mise` lint task locally.)

Read [references/clippy-and-lints.md](./references/clippy-and-lints.md) for full lint configuration, `clippy.toml` thresholds, and handling false positives.

## 4. Apply Repository Engineering Practices

Pull forward proven structural, reliability, and supply-chain practices:

- **Error handling & APIs**: Use `thiserror` (or canonical error structs with cause/backtrace) in libraries; reserve `anyhow` for application/CLI crates. Mark public enums and error types `#[non_exhaustive]`. Document public items (`#![warn(missing_docs)]` / `#![deny(missing_docs)]`) and verify docs with `RUSTDOCFLAGS="-D warnings" cargo doc --workspace --no-deps --locked`.
- **Borrowing, ownership, & type safety**: Prefer `&str`, `&[T]`, `Cow<'_, T>`, and iterators over `.clone()` and intermediate `.collect()`. Encode state invariants with the type-state pattern when invalid transitions should be compile errors.
- **Granular features & shared crates**: Factor genuinely identical infrastructure into a shared crate with opt-in Cargo features (`default = []`), keeping divergent domain logic separate. Verify `--no-default-features`, single-feature builds (`cargo hack clippy --each-feature --no-dev-deps -- -D warnings`), and supported targets (e.g., Wasm).
- **Supply chain & reproducibility**: Pin toolchains (`rust-toolchain.toml` or `mise.toml`) and declare `rust-version` (MSRV). Use `--locked` in automation. Maintain `deny.toml` (`cargo deny check licenses bans sources`), `cargo audit` (with justified `.cargo/audit.toml` ignores), and `cargo semver-checks` for published libraries. Record provenance (`UPSTREAM`) for any vendored code.
- **Automation & hooks**: Keep canonical commands in a `justfile` or `mise.toml` and wire fast path-scoped local git hooks (`pre-commit`: clippy + build; `pre-push`: offline BDD/unit tests).

Read [references/repo-practices.md](./references/repo-practices.md) for detailed checklists and patterns.

## 5. Verification Gate (Before Completing Any Task)

Run and verify all applicable checks after your final edit:

1. `cargo fmt --all -- --check`
2. `cargo clippy --workspace --all-targets --all-features --locked -- -D warnings` (or project's `mise run lint` / `just lint`)
3. `cargo test --workspace --locked` (BDD `.feature` suites + unit tests + `cargo test --doc`)
4. `RUSTDOCFLAGS="-D warnings" cargo doc --workspace --no-deps --locked`
5. When dependencies, features, or public APIs changed: feature-matrix clippy (`cargo hack`), `cargo deny check licenses bans sources`, `cargo audit`, and `cargo semver-checks` if configured.
