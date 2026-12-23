---
name: rust-engineering
description: >-
  Write, refactor, review, and scaffold Rust code and crates using strict,
  panic-free lints, Microsoft-style canonical error structs, mandatory red-first test-driven development (Cucumber BDD for observable behavior),
  the rust-best-practices skill, Microsoft's Pragmatic Rust Guidelines
  (https://microsoft.github.io/rust-guidelines/agents/all.txt), and repository
  engineering practices derived from jackdaw and blockseg.
---

# Rust Engineering

Follow this workflow whenever writing, modifying, reviewing, or scaffolding Rust code.

## 1. Load Required Guidelines First

Before designing or writing non-trivial Rust code:

1. **Activate `rust-best-practices`**: Read the `rust-best-practices` skill and its relevant chapters (`references/chapter_01.md` through `chapter_09.md`) for borrowing/ownership, Clippy, performance, error handling, testing, generics, type-state, docs, and pointers.

   It is a separate skill from [apollographql/skills](https://www.skills.sh/apollographql/skills/rust-best-practices) and is not bundled with this one. If it is not in your skill list or skills directories:
   - Tell the user it is missing and ask to install it with this command, replacing `claude-code` with the agent you are running as (needs Node.js; `-g` installs for the user, so the project is left untouched):
     ```bash
     npx skills add apollographql/skills --skill rust-best-practices -g -a claude-code -y
     ```
   - After installing, read its `SKILL.md` from the path the installer prints. It may not appear in your skill list until the next session.
   - If the user declines, cannot be asked, or the install fails, read `SKILL.md` and the chapters from `https://raw.githubusercontent.com/apollographql/skills/main/skills/rust-best-practices/` without installing.
   - If neither works, continue with the rest of this skill and state in your final report that `rust-best-practices` was not applied.
2. **Consult Microsoft's Pragmatic Rust Guidelines**: Fetch and read `https://microsoft.github.io/rust-guidelines/agents/all.txt` (via web fetch/browser/curl if network is available, or a locally cached copy if offline). Apply its checklist (`M-*` rules) across API design, error structs (`M-ERRORS-CANONICAL-STRUCTS` for libraries vs `M-APP-ERROR` for applications), lint overrides (`M-LINT-OVERRIDE-EXPECT`), `Debug`/`Display` (`M-PUBLIC-DEBUG`, `M-PUBLIC-DISPLAY`), panic discipline (`M-PANIC-ON-BUG`), async signatures, and module structure.

## 2. Enforce Red-First Test-Driven Development

All new behavior and bug fixes follow **Red -> Green -> Refactor**:

1. **Pick the layer**: Use the one test layer that states the behavior most directly:

   | Behavior | Test |
   |---|---|
   | Observable by a user or calling system: a requirement, workflow or acceptance criterion | Gherkin `.feature` scenario (`Given` / `When` / `Then`) with Cucumber step definitions |
   | Internal logic, edge cases, boundary math, invariants, error paths | `#[cfg(test)]` unit test (descriptive behavior name, one behavior per test) |
   | A crate's public API, or several modules together | Integration test in `tests/` |
   | Compile-time invariants (macros, type-state, determinism guards) | `trybuild` compile-fail UI test |
   | Public API examples | Doc test (`///`) |

2. **Check the existing tests**: A test at any layer counts. Do not add a `.feature` scenario, or any other test, that only repeats what an existing test already checks. A refactor that changes no behavior needs no new test.
3. **Red**: Write or update the test first, run it and **watch it fail**.
4. **Green**: Implement the minimal, idiomatic Rust code needed to pass it.
5. **Refactor**: Clean up under passing tests. Keep test-only helpers in a dedicated dev-dependency crate (e.g., `testkit`) so production binaries never link test utilities.

For runner setup, tag conventions (`@todo`, `@implemented`, `@slow`, `@network`, `@region`), hang watchdogs, and isolated `World` patterns, read [references/bdd-conventions.md](./references/bdd-conventions.md) and [resources/bdd_runner.rs](./resources/bdd_runner.rs).

### Stateful and concurrent correctness

When correctness depends on scheduling, retries, cancellation, or crash recovery, use the `verify-local` skill if available. Otherwise use deterministic integration tests with the project's existing harness. Apply these principles in either case.

- **Before implementation**, state the invariant, observable outcomes, and when to check them. Derive expectations from the requirement or an independent model. Calling production logic to compute expected results can reproduce the same bug in the test.
- **Exercise the production path**. Control time, randomness, scheduling, and I/O where relevant. Require evidence that the intended fault or interleaving occurred (a *witness*). For an idempotent write, drop the reply after commit, observe the retry, then check that exactly one durable effect remains.
- **When a failure appears**, reproduce it, reduce the sequence, and retain the seed and failing trace as a regression. Confirm it fails for the intended reason before fixing the code. Keep the property unchanged through the repair unless the requirement changes.
- **Report the limits** of exploration, including modeled dependencies and untested behavior. Missing witnesses or unresolved obligations make the result inconclusive.

## 3. Configure and Enforce Strict Lints

Every Rust crate or workspace must pass the strict lint set with `-D warnings`:

- **Configure lints**: Copy [resources/Cargo.lints.toml](./resources/Cargo.lints.toml) into the root `Cargo.toml` and [resources/clippy.toml](./resources/clippy.toml) beside it. Do not lower a level.
- **No `#[allow]`**: Refactor the code first. If an override is genuinely required, use `#[expect(clippy::..., reason = "...")]`. Test code may panic through the `clippy.toml` settings, so it needs no attribute. The error policy in section 4 takes no overrides.
- **Run Clippy cleanly**:
  ```bash
  cargo clippy --workspace --all-targets --all-features --locked -- -D warnings
  ```
  (If a workspace defines heavy opt-in C++/bundled build features that are reserved for release/CI, use the project's canonical `mise` lint task locally.)

Read [references/clippy-and-lints.md](./references/clippy-and-lints.md) for full lint configuration, `clippy.toml` thresholds, and handling false positives.

## 4. Apply Repository Engineering Practices

Pull forward proven structural, reliability, and supply-chain practices:

- **Error handling & APIs**: Follow the strict error policy in [references/error-policy.md](./references/error-policy.md): library errors are canonical structs, and `anyhow` is for application crates only. Mark public enums `#[non_exhaustive]`. Document public items (`#![warn(missing_docs)]` / `#![deny(missing_docs)]`) and verify docs with `RUSTDOCFLAGS="-D warnings" cargo doc --workspace --no-deps --locked`.
- **Borrowing, ownership, & type safety**: Prefer `&str`, `&[T]`, `Cow<'_, T>`, and iterators over `.clone()` and intermediate `.collect()`. Encode state invariants with the type-state pattern when invalid transitions should be compile errors.
- **Granular features & shared crates**: Factor genuinely identical infrastructure into a shared crate with opt-in Cargo features (`default = []`), keeping divergent domain logic separate. Verify `--no-default-features`, single-feature builds (`cargo hack clippy --each-feature --no-dev-deps -- -D warnings`), and supported targets (e.g., Wasm).
- **Supply chain & reproducibility**: Pin toolchains (`rust-toolchain.toml` or `mise.toml`) and declare `rust-version` (MSRV). Use `--locked` in automation. Maintain `deny.toml` (`cargo deny check licenses bans sources`), `cargo audit` (with justified `.cargo/audit.toml` ignores), and `cargo semver-checks` for published libraries. Record provenance (`UPSTREAM`) for any vendored code.
- **Automation & hooks**: Keep canonical commands in `mise.toml` tasks and run the full gate in CI and from the `pre-push` hook (section 5).

Read [references/repo-practices.md](./references/repo-practices.md) for detailed checklists and patterns.

## 5. Verification Gate (Before Completing Any Task)

Run `mise run check` after your final edit. It must pass, and no step may be skipped or weakened:

| Task | Requirement |
|---|---|
| `fmt` | `rustfmt` clean |
| `lint`, `doc` | No warnings |
| `hack` | Every feature combination passes Clippy |
| `test` | All tests pass |
| `coverage` | All tests together reach 100% of lines and functions |
| `mutants` | All tests together catch every mutant |
| `deny`, `audit` | No findings beyond the documented ignores |
| `semver` | No breaking change without the matching version bump |
| `verify` (projects with a `verify-local` manifest only) | Retained regressions pass and the bounded campaign completes with all required properties and witnesses |

For projects with a manifest, follow [bounded verification](./references/repo-practices.md#6-bounded-verification) to wire the project-specific task into both `check` and CI.

If a project has no gate, install it first:

| From `resources/` | To |
|---|---|
| `mise.toml`, `deny.toml`, `clippy.toml` | workspace root |
| `audit.toml` | `.cargo/audit.toml` |
| `ci.yml` | `.github/workflows/ci.yml` |
| `pre-push` | `.git/hooks/pre-push` |
| `bdd_runner.rs` | `tests/features.rs`, with steps in `tests/steps/mod.rs` (only for crates with `.feature` scenarios) |

Tools: `mise install` fetches the versions pinned in `mise.toml`, and `rustup component add llvm-tools-preview` adds what coverage needs. Keep `cargo-llvm-cov` at 0.9 or later, since older releases find no coverage data with recent Cargo.

Never add an ignore, raise a skip or lower a threshold to make the gate pass without the user's approval.
