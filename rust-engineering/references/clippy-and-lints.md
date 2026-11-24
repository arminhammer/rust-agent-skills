# Clippy Pedantic and Lint Configuration

Standards derived from `jackdaw`, `blockseg`, `rust-best-practices` (Chapter 2), and Microsoft's Pragmatic Rust Guidelines (`M-STATIC-VERIFICATION`, `M-LINT-OVERRIDE-EXPECT`).

## Workspace `Cargo.toml` Baseline

Add `[workspace.lints]` to the workspace root `Cargo.toml` and opt every member crate into it with `[lints] workspace = true` (for single-crate repos, use `[lints.rust]` and `[lints.clippy]` directly). See [../resources/Cargo.lints.toml](../resources/Cargo.lints.toml) for a copy-pasteable template.

### Priority Rules

In Cargo's `[lints]` table, lint groups (`all`, `pedantic`) must have lower priority (`priority = -1`) than individual lint overrides (default priority `0`), otherwise Cargo rejects the configuration as ambiguous:

```toml
[workspace.lints.rust]
future_incompatible = { level = "warn", priority = -1 }
nonstandard_style = { level = "deny", priority = -1 }
missing_docs = "warn" # upgrade to "deny" for published library crates

[workspace.lints.clippy]
all = { level = "deny", priority = -1 }
pedantic = { level = "warn", priority = -1 }

# Correctness & panic prevention in production code
unwrap_used = "deny"
expect_used = "deny"
panic = "deny"
indexing_slicing = "deny"
fallible_impl_from = "deny"
wildcard_enum_match_arm = "deny"
unneeded_field_pattern = "deny"
fn_params_excessive_bools = "deny"
must_use_candidate = "deny"

# Performance & clarity
redundant_clone = "deny"
needless_collect = "deny"
large_enum_variant = "deny"
```

### Library vs. Test Boundaries

If `unwrap_used`, `expect_used`, `panic`, or `indexing_slicing` are denied at the workspace level, exempt test code cleanly without weakening production code:

- **Approach A (Crate-root conditional attribute, used in `blockseg`)**:
  ```rust
  #![cfg_attr(not(test), deny(clippy::unwrap_used, clippy::expect_used, clippy::panic))]
  ```
- **Approach B (Workspace-level deny + test-module/harness exemption, used in `jackdaw`)**:
  Keep `unwrap_used` / `expect_used` / `indexing_slicing` denied in `[workspace.lints.clippy]`, and add `#![allow(clippy::unwrap_used, clippy::expect_used, clippy::panic)]` (or `#[expect(...)]`) at the top of `#[cfg(test)] mod tests` and integration test binaries (`tests/*.rs`).

## `clippy.toml` Thresholds

When domain complexity legitimately requires tuning thresholds (e.g., macro-heavy DSLs or state machines), configure thresholds in `clippy.toml` at the workspace root rather than scattering local ignores:

```toml
too-many-lines-threshold = 200
type-complexity-threshold = 300
```

## Override Discipline (`#[expect]` vs `#[allow]`)

Per `rust-best-practices` Chapter 2 and Microsoft `M-LINT-OVERRIDE-EXPECT`:

1. **Refactor first**: Most pedantic warnings (`needless_pass_by_value`, `unnecessary_wraps`, `cast_possible_truncation`, `struct_excessive_bools`) point to cleaner APIs or explicit conversions (`TryFrom` / `u64::from`).
2. **Use `#[expect(...)]` with `reason`**: When an override is genuinely warranted, use `#[expect(clippy::lint_name, reason = "...")]` so the compiler warns if the suppression later becomes stale.
   ```rust
   #[expect(clippy::unused_async, reason = "must match trait signature for native executor")]
   async fn run_local(&self) -> Result<(), Error> {
       Ok(())
   }
   ```
3. **Never globally allow pedantic lints** across a whole repo without documenting why in `Cargo.toml` (e.g., known proc-macro expansion false positives).

## Running Clippy

- Standard verification:
  ```bash
  cargo clippy --workspace --all-targets --all-features --locked -- -D warnings
  ```
- When a workspace contains heavy opt-in C++ or bundled features (such as `duckdb-bundled`) that are reserved for release/CI builds, run Clippy against the explicit feature set used in dev (and keep `--all-features` in CI or an on-demand `ci` task).
- For crates supporting multiple feature combinations or alternative targets (e.g., Wasm), verify:
  ```bash
  cargo hack clippy -p <crate> --each-feature --no-dev-deps -- -D warnings
  ```
