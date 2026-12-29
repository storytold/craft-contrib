# Repository and language choices

If several Craft apps can use a parser, codec, protocol or widget, [look for its crate in `craft-libs`](../standards/pull-requests.md#shape). Keep each app's integration in its own repository.

## Which language?

For Craft apps, [rule 11](../standards/app-agents.md#changing-code) recommends Rust throughout. The TypeScript guidance below is for separate web projects and tooling.

- Build new web services in Rust. Prefer Rust for native code where the platform supports it. Keep any required C or C++ interop behind a small Rust interface.
- Prefer TypeScript for web UI and tooling that runs in a JavaScript environment. Give API requests and responses explicit types at the client boundary.
- Extend existing components in their established language. A feature request alone is rarely a reason to port a working component.
