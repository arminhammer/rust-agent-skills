# Error Policy

Strict form of Microsoft's `M-ERRORS-CANONICAL-STRUCTS` and `M-APP-ERROR`. There are no exceptions.

## Which crates are libraries

A crate is a **library** if more than one crate depends on it, or it is published. This includes shared in-repo crates such as `common`. Every other crate is an **application**.

This is stricter than `M-APP-ERROR`, which also lets in-repo crates used only by your application use `anyhow`.

## Libraries

1. Every public error type is a `struct` named for its situation (`ConfigError`, `DownloadError`). No public error enums.
2. All fields are private.
3. Every error captures a `std::backtrace::Backtrace` where it is created, including in `From` conversions.
4. The upstream cause is kept and returned from `Error::source()`.
5. Variants of failure go in a `pub(crate) enum ErrorKind`, never exposed. Callers use `is_xxx()` and accessor methods.
6. Errors implement `Debug`, `Display` and `std::error::Error`, and are `Send + Sync + 'static`.
7. No `anyhow`, `eyre` or `Box<dyn Error>` in a public signature.
8. No shared catch-all error: a function returns an error type that covers only what it can fail with.

`snafu` and `thiserror` are fine for implementing these, as long as the public type is a struct.

## Applications

Use one application error type (`anyhow` or equivalent) throughout the crate. Do not mix several.

## Enforcement

Lints in `resources/Cargo.lints.toml` cover dropped errors (`map_err_ignore`, `let_underscore_must_use`, `unused_result_ok`) and panics. No existing lint checks rules 1-8, so check them in review until a custom lint does.

## Stricter types

- Give domain values newtypes (`UserId(u64)`), not bare primitives.
- Convert with `From` / `TryFrom`, never `as`.
- Use checked or saturating arithmetic.
- Replace boolean parameters with two-variant enums.
