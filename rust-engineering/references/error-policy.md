# Error Policy

Errors are **thorough**, always, and **exhaustive** unless the API is expected to grow.

- **Exhaustive**: a caller can `match` every failure without a `_` arm, so a new failure stops their build until they handle it.
- **Thorough**: every failure a caller or operator would handle differently is its own case, and carries what they need to handle it.

This builds on Microsoft's `M-ERRORS-CANONICAL-STRUCTS` and `M-APP-ERROR`, and departs from the former in one place: the failure kind is public, not hidden behind `is_xxx()` methods.

## Which crates are libraries

A crate is a **library** if more than one crate depends on it, or it is published. This includes shared in-repo crates such as `common`. Every other crate is an **application**.

This is stricter than `M-APP-ERROR`, which also lets in-repo crates used only by your application use `anyhow`.

## Libraries

1. Every public error type is a `struct` named for its situation (`StoreError`, `DownloadError`).
2. The struct's fields are private: the kind and the backtrace.
3. Every error captures a `std::backtrace::Backtrace` where it is created, including in `From` conversions.
4. Its failure cases are a public `enum` named after it (`StoreErrorKind`), returned by `kind()`.
5. No error type or kind is `#[non_exhaustive]` unless [the rule below](#exhaustive-or-non_exhaustive) allows it.
6. The upstream cause is kept in the variant and returned from `Error::source()`.
7. Errors implement `Debug`, `Display` and `std::error::Error`, and are `Send + Sync + 'static`.
8. No `anyhow`, `eyre` or `Box<dyn Error>` in a public signature or a public field. Name the cause's type, or wrap an open-ended one in your own type.
9. No shared catch-all error: a function returns an error type that covers only what it can fail with.

`snafu` and `thiserror` are fine for implementing these, as long as the public type is a struct.

## Thoroughness

- No catch-all variants (`Other`, `Internal`, `Unknown`).
- No `message: String` standing in for a cause or a reason. Never format an upstream error into a string: keep the value.
- Each variant has named fields with the context of that failure: the operation, the id, the limit.
- If callers may retry, the variant or a method on the error says which failures are worth it.

## Example

```rust
#[derive(Debug)]
pub struct StoreError {
    kind: StoreErrorKind,
    backtrace: Backtrace,
}

/// Every way a store operation can fail.
#[derive(Debug)]
pub enum StoreErrorKind {
    /// The backend could not be reached. Worth retrying.
    Unavailable { operation: &'static str, cause: Cause },
    /// A stored record could not be decoded.
    CorruptRecord { instance_id: String, cause: Cause },
    /// This store cannot do what was asked.
    Unsupported { feature: &'static str },
}

/// The upstream error behind a failure, of a type this crate does not fix.
#[derive(Debug)]
pub struct Cause(Box<dyn Error + Send + Sync>);

impl StoreError {
    pub const fn kind(&self) -> &StoreErrorKind {
        &self.kind
    }
}
```

A caller handles every case:

```rust
match error.kind() {
    StoreErrorKind::Unavailable { .. } => retry(),
    StoreErrorKind::CorruptRecord { instance_id, .. } => quarantine(instance_id),
    StoreErrorKind::Unsupported { feature } => report(feature),
}
```

Code outside the crate that implements one of its traits has to create these errors, so give it public constructors (and `Cause::new`). Errors that only the crate creates keep their constructors `pub(crate)`.

## Exhaustive or `#[non_exhaustive]`

Types are exhaustive by default. This applies to every public enum and struct, not only errors.

| API | Choice |
|---|---|
| Extension points: traits others implement (providers, stores, plugins) and the types and errors that cross them | **Exhaustive.** Implementers and the crate must handle every case, so a new one should stop the build. |
| Surfaces that many consumers use and that are expected to grow, such as the API for writing workflows | **Consider `#[non_exhaustive]`.** A new case then ships without breaking callers, who must keep a `_` arm. |
| Anything else | **Exhaustive.** |

Each `#[non_exhaustive]` states on the same line why the type is expected to grow. The `lint` task fails without it:

```rust
#[non_exhaustive] // New step outcomes arrive with new workflow features.
pub enum StepErrorKind {
```

Adding a variant to an exhaustive enum, a field to one of its variants, or a public field to an exhaustive struct with public fields is a breaking change. `cargo semver-checks` reports it, and it needs the version bump (the minor version before 1.0).

A `#[non_exhaustive]` enum from another crate needs a `_` arm. List every variant you know beside it; `wildcard_enum_match_arm` enforces the list.

## Applications

Use one application error type (`anyhow` or equivalent) throughout the crate. Do not mix several.

## Enforcement

Lints in `resources/Cargo.lints.toml` cover dropped errors (`map_err_ignore`, `let_underscore_must_use`, `unused_result_ok`) and panics. The `lint` task rejects a `#[non_exhaustive]` with no reason. No existing lint checks the other rules or thoroughness, so check them in review until a custom lint does.

## Stricter types

- Give domain values newtypes (`UserId(u64)`), not bare primitives.
- Convert with `From` / `TryFrom`, never `as`.
- Use checked or saturating arithmetic.
- Replace boolean parameters with two-variant enums.
