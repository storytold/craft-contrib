# Rust style guide

The Tauri examples describe ArtCraft's existing desktop app. For Craft suite apps, follow the [Rust-only guidance in rule 11](../standards/app-agents.md#changing-code).

Follow the upstream Rust Style Guide and the workspace’s checked-in `rustfmt.toml`. ArtCraft and ArtCraft Services both configure two-space indentation. Run `cargo fmt --all` from the workspace root and verify with `cargo fmt --all --check`. [Rust Style Guide](https://doc.rust-lang.org/style-guide/)

## Organize modules for the reader

- Put imports and constants first, then the main public type and its supporting types. Within an `impl`, put constructors first, followed by public methods and the private helpers they call.
- Use explicit `use` imports for repeated names. When two crates export the same type name, give the import a meaningful alias, such as `CommonResolutionRouter` for the router’s `CommonResolution`.
- Keep `mod.rs` for module declarations and re-exports. In the ArtCraft desktop app, give each Tauri command a file named after the command. Keep its registered IPC name and arguments stable when moving it.

## Design for callers

- Use distinct types for distinct IDs. A function accepting `ProjectId` and `UserId` lets the compiler catch swapped arguments. Wrap the opaque ID at the API boundary.
- Define shared wire types in request, response, error order. Keep HTTP status mapping in the handler. When optimizing an endpoint, preserve field names, defaults and pagination so deployed clients keep working.
- Return typed errors when callers need to distinguish failures. In application code using `anyhow`, add context that names the failed operation. Use the project logger for runtime diagnostics, such as `log::warn!` when a provider request will be retried.
- Put each query in the crate that owns the data access. In ArtCraft Services, handlers and workers call `mysql_queries`. Prefer SQLx’s checked `query!` and `query_as!` macros and refresh the workspace’s offline metadata when a query changes.

## Test the behavior callers rely on

Run Clippy and `cargo test -p <crate>` for the affected crate. For a parser, exercise a valid value and malformed input. For a wire-format change, test a previously published value and its serialized spelling. Keep test cases above their fixture builders so readers see the behavior first. Use a local HTTP stub for provider calls and give parallel database tests their own rows.

## Preferred crates

Use this table where the project leaves the choice open. For calendar dates in Craft apps, the [time standard](../standards/time.md) specifies `chrono` and records the `craft-launcher` exception for `jiff`. Keep using `egui` in apps built on it.

| Task | Default | Avoid for new work |
| --- | --- | --- |
| HTTP services | [axum](https://docs.rs/axum/) or [actix-web](https://docs.rs/actix-web) | `iron`, `rocket` |
| Dates, times and time zones | [jiff](https://docs.rs/jiff/) | `chrono` |
| Native desktop UI | [GPUI](https://www.gpui.rs/) | `egui` |

Use these defaults when choosing a dependency for new work. Within an existing service, use its established stack so the feature fits the surrounding code.

## Project references

- Desktop workspace layout, Rust module conventions and Tauri command boundaries. [ArtCraft agent guide](https://github.com/storytold/artcraft/blob/main/AGENTS.md) · [Desktop command guide](https://github.com/storytold/artcraft/blob/main/crates/desktop/artcraft/src/services/storyteller/commands/AGENTS.md)
- Service architecture, shared query ownership and public API compatibility. [ArtCraft Services README](https://github.com/storytold/artcraft-services/blob/main/README.md) · [Services agent guide](https://github.com/storytold/artcraft-services/blob/main/AGENTS.md)
- Import aliases, file layout and test fixtures. [ArtCraft code style](https://github.com/storytold/artcraft/blob/main/.claude/rules/code-style.md) · [Services testing guide](https://github.com/storytold/artcraft-services/blob/main/.claude/rules/testing.md)
