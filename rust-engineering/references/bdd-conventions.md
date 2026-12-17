# BDD Test-Driven Development Conventions

Derived from `blockseg` (`AGENTS.md`, `blockseg/tests/features/README.md`, `common/tests/features.rs`), `jackdaw` (`CONTRIBUTING.md`, `implement.md`, `tests/lib_features.rs`), and `rust-best-practices` (Chapter 5).

## Red-First Workflow

Use this for behavior a user or calling system can observe. SKILL.md section 2 says when another test layer fits better.

1. **Write the `.feature` file first**: Capture the user/system requirement in plain Gherkin (`Feature` -> `As a ... / I want ... / So that ...`, `Rule`, `Scenario`, `Scenario Outline`) using `Given` / `When` / `Then`.
2. **Write or verify step bindings**: Leave steps unimplemented or assert the expected post-condition before writing production code.
3. **Run and observe failure (Red)**:
   ```bash
   cargo test --test features -- --name '<scenario>'
   ```
   Because `.fail_on_skipped()` is enabled on the Cucumber runner, an unimplemented step fails immediately rather than silently passing.
4. **Implement (Green)**: Write the minimal production code to satisfy the scenario.
5. **Refactor & verify**: Clean up under passing tests and run Clippy pedantic (`-D warnings`).

## Cucumber Runner Setup

Configure the BDD target in `Cargo.toml` with `harness = false`:

```toml
[dev-dependencies]
cucumber = "0.23" # or workspace version
tokio = { version = "1", features = ["macros", "rt-multi-thread"] }

[[test]]
name = "features"
harness = false
```

Key runner invariants (see [../resources/bdd_runner.rs](../resources/bdd_runner.rs)):
- **`.fail_on_skipped()`**: Mandatory. Prevents unimplemented steps from masquerading as green tests.
- **`.max_concurrent_scenarios(N)`**: Run scenarios concurrently (e.g., 4–8, configurable via env var) to surface shared-state bugs early.
- **Isolated `World`**: Every scenario creates a fresh `TempDir`, fresh store/database, and deterministic virtual clock or mock server (`wiremock`, `TestEngine`). Never mutate shared repository fixtures.
- **Hang watchdog (for async/engine suites)**: Track active scenarios and abort with diagnostic output (names of overdue scenarios) if a scenario exceeds a timeout so hangs fail fast instead of stalling CI.

## Steps Under Strict Lints

- Put steps in `tests/steps/mod.rs`. A `tests/steps.rs` file becomes a separate test target.
- Declare the world `pub(crate)`.
- Name step functions so no parameter shadows them (`given_age`, not `age`).
- Cucumber fixes the step signature, so a step that only reads needs:
  ```rust
  #[expect(
      clippy::needless_pass_by_value,
      clippy::needless_pass_by_ref_mut,
      reason = "cucumber fixes the step signature"
  )]
  ```
  List only the lints that fire, or `#[expect]` reports the rest as unfulfilled.

## Standard Tag Vocabulary

Filter tags in the runner's `filter_run_and_exit` closure so default `cargo test` stays fast and completely offline:

| Tag | Meaning | Default `cargo test` behavior | Opt-in gate |
|---|---|---|---|
| `@implemented` | Feature is built and active | Runs | Always |
| `@todo` | Spec written ahead of implementation | Skipped | Remove `@todo` (or swap to `@implemented`) when landing |
| `@slow` | Takes >1 minute or heavy fixtures | Skipped | `<CRATE>_SLOW=1` |
| `@network` | Requires external HTTP/S3/API access | Skipped | `<CRATE>_NETWORK=1` |
| `@region` / `@fixtures` | Requires large external data fixtures | Skipped when path missing | `<CRATE>_FIXTURES=/path` |
| `@docker` / `@postgres` | Requires external container/DB | Skipped when daemon/URL absent | Docker running / `DATABASE_URL` |
| `@wasm` | Compiles and executes Wasm targets | Skipped if target/runtime absent | `<CRATE>_REQUIRE_WASM=1` in CI |

## Dedicated `testkit` Crate Pattern

When multiple crates or test suites share fixtures, assertions, mock harnesses, or renderers:
- Put shared test utilities in a dedicated workspace member (e.g., `common/testkit`) added strictly under `[dev-dependencies]`.
- Never compile test harnesses or mock helpers into production libraries or binaries.

## Complementary Test Layers (`rust-best-practices` Chapter 5)

BDD `.feature` scenarios specify externally observable behavior. The other layers cover the rest, and count equally towards coverage and mutation testing:

1. **Unit tests (`#[cfg(test)]`)**: Co-located in the module under test for edge cases, boundary math, and internal invariants.
   - Name tests like sentences describing behavior: `parse_should_reject_empty_input()`.
   - Group related tests in `mod <unit_name> { ... }`.
   - Test one behavior and ideally one assertion per test; include context in assertion messages (`assert_eq!(got, expected, "context...")`) or use `std::assert_matches::assert_matches!` (Rust 1.96+).
   - Share setup helpers, not test bodies; clarity beats DRY in test code.
2. **Doc tests (`///`)**: Provide runnable examples on public items; verified by `cargo test --doc`.
3. **Compile-fail UI tests (`trybuild`)**: For proc macros, type-state APIs, or compile-time safety guards, add `tests/ui/*.rs` cases verifying invalid usage fails with clear compiler errors.
4. **Snapshot tests (`cargo insta`)**: Appropriate for generated code, serialized reports, or CLI output; avoid snapshotting primitives or huge unredacted structs.
