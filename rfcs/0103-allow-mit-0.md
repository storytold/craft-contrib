# RFC-0103: Add `MIT-0` to the licence allowlist

`dunce`, which `craft-update` and `craft-design-lint` in craft-libs depend
on, is licensed `CC0-1.0 OR MIT-0 OR Apache-2.0`. `standards/licences.md`
allows an expression only when every identifier in it is on the list, and
`MIT-0` isn't. RFC-0027 left `MIT-0` out because nothing used it then ("an
identifier is added when something depends on it"). Something does now.

## Where it comes from

- `dunce` 1.0.5 provides `dunce::canonicalize`: `std::fs::canonicalize`
  without the `\\?\` prefix that Windows adds, dropped only when that is
  safe.
- In craft-libs:
  - `craft-update` depends on it on Windows only
    (`[target.'cfg(target_os = "windows")'.dependencies]`), from five call
    sites;
  - `craft-design-lint` depends on it on every target.
- GitHub code search on 2026-12-02 finds `craft-update` in the
  `Cargo.toml` of at least 14 Craft repositories, so `dunce` is in their
  lockfiles too. CADCraft's licence check in storytold/cadcraft#3607,
  which tests every identifier in an expression, flags it.
- RFC-0027 noted that PdfCraft's `deny.toml` already allowed `MIT-0`.

## The licence

`MIT-0` (SPDX "MIT No Attribution", OSI-approved) is the MIT licence
without its one condition, that the copyright and permission notice be
kept with copies. It grants the same rights as `MIT` and asks nothing in
return, so it is more permissive than `MIT`, which is already on the list.

## Decision

- Add `MIT-0` to the licence allowlist in `standards/licences.md` and
  `standards/house-rules-rust.md`.
- Record a dependency under `MIT-0` in `ATTRIBUTION.md` and `NOTICE` like
  any other listed licence. The licence doesn't require it, but one rule
  for every identifier is simpler to follow and check.
- A repository whose `deny.toml` lists allowed licences may add `MIT-0`
  there in the same change.

## Not in this RFC

- Expressions whose other alternatives are copyleft:
  - `self_cell` (`Apache-2.0 OR GPL-2.0-only`, through `epaint`);
  - `r-efi` (`MIT OR Apache-2.0 OR LGPL-2.1-or-later`, through
    `getrandom`, built only for UEFI targets).

  Each offers an allowed alternative. Whether an `OR` expression is
  allowed when one of its alternatives is allowed, or every identifier
  must be listed, is a separate question that needs its own decision.
