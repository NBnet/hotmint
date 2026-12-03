# Rust patch version

When the selected changes include a Rust source file (`*.rs`), increment the
patch component of `[workspace.package].version` in the root `Cargo.toml` once.
Documentation-only commits keep the current version.

Read back the selected manifest version before committing. Create a tag only
when explicitly requested.
