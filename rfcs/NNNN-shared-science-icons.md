# RFC-NNNN: A shared science icon library for VectorCraft and DeckCraft

People use VectorCraft and DeckCraft to draw diagrams and slides for lessons,
talks and papers. When those are about biology or lab work, they need the same
pictures again and again: cells, organs, microbes, molecules and lab equipment.
Neither app ships any artwork like this. Today a user has to find icons on the
web, check each licence and credit the authors themselves.

LabCanvas (https://github.com/sachinmitwpu/labcanvas) already has a library of
241 science icons. All of them are openly licensed, pinned to their upstream
source and recorded in `ATTRIBUTION.md`. In the review of RFC-0129
(storytold/craft-contrib#129), a maintainer suggested that this library could be
useful in VectorCraft and DeckCraft, as its own proposal. This is that
proposal. It is separate from LabCanvas itself, which is going through the Beta
programme.

## 1. The library today

1.1. There are 241 SVG icons in ten categories: Cells (60), Organs & body (42),
Lab & equipment (39), DNA & genes (23), Microbes (18), Plants & animals (16),
People & models (15), Proteins & molecules (10), Safety (10) and Data & imaging
(8).

1.2. The icons come from three sources:

| Source | Icons | Licence | Pinned to |
|---|---|---|---|
| Bioicons | 147 + 1 | `CC0-1.0` (147), `CC-BY-4.0` (1, Zebrafish, © DBCLS) | commit `30f1dd7` of duerrsimon/bioicons |
| Reactome Icon Library | 36 | `CC-BY-4.0`, © CSHL, OICR and EBI | commit `1515550` of reactome/reactome_illustrations |
| DBCLS Togo Picture Gallery | 57 | `CC-BY-4.0`, © 2016 DBCLS TogoTV | archive date and SHA-256 of each file (the archive has no revisions) |

1.3. Both identifiers are on `standards/licences.md`. Each icon was taken from
its original source, as `standards/clean-room.md` §3.2 asks. 240 files are
byte-for-byte identical to upstream. One file, `brain_anatomy.svg`, is a UTF-8
conversion of the archive's UTF-16 file, and `ATTRIBUTION.md` records that
change.

1.4. Each icon has a row in `ATTRIBUTION.md` (title, author, source, licence,
pin). `assets/icons/manifest.json` lists each icon's key, title, category,
author, licence and upstream path. `tools/build_icon_catalog.py` downloads every
icon again, compares it with the saved file and regenerates the manifest.

1.5. The SVGs come to about 28 MiB. Most of that is a few detailed Reactome and
Togo drawings.

## 2. Problem

2.1. Neither VectorCraft nor DeckCraft has a library of ready artwork for
science figures. Both have only their own app icons under `assets/app-icon/`.

2.2. If each app collected its own icons, the suite would pay for licence
review, attribution and provenance checks more than once, and the copies would
drift apart. RFC-0030 describes the same drift for geometry code.

2.3. About 28 MiB is too much to commit into each app repository, and too much
to compile into every build by default.

## 3. Proposal

3.1. **A new assets repository, `storytold/craft-icons`.** It follows the
pattern of storytold/craft-fonts:

- `icons/<category>/<key>.svg`: the icon files;
- `icons/manifest.json`: each icon's key, title, category, author, SPDX licence
  identifier, source, upstream path and pin, and SHA-256;
- `ATTRIBUTION.md` and `NOTICE`, carried over from LabCanvas and kept per icon;
- `tools/`: the catalogue script, changed to fetch from the pinned commits
  rather than from `main`;
- `crates/craft-icons`: a small Rust crate that holds the manifest as a static
  table and finds a checkout through an optional `CRAFT_ICONS_DIR` build input.
  An opt-in `embed` feature compiles the SVGs in;
- `crates/craft-icons-tests`: tests that check each file's SHA-256, that every
  manifest row has a matching `ATTRIBUTION.md` row, that every licence is on
  the allowlist, and that every SVG parses with resvg.

3.2. **An optional build input, as craft-fonts is.** Apps SHOULD build and run
with `CRAFT_ICONS_DIR` unset and hide the icon panel when it is unset. Releases
SHOULD build with it and ship `NOTICE` and the licences.

3.3. **Credits travel with the icons.** An app that offers these icons MUST show
each icon's author, source and licence in the app, as LabCanvas's Image credits
dialog does. `CC-BY-4.0` asks people who share a figure to credit the icon's
authors, so an app SHOULD give users a credit line for the `CC-BY-4.0` icons in
their document (for example "Copy credits"). How that looks is up to each app.

3.4. **What stays in the apps.** Each app decides how it shows the library: a
panel or a dialog, search, drag onto the canvas. It also decides how an icon
enters a document: as editable paths in VectorCraft, or as a placed vector
image in DeckCraft. The shared repository holds only the files, the manifest,
the records and a loader, as RFC-0010 §4 asks.

3.5. **Adding icons later.** New icons need a licence on the allowlist, the
original source with a pin, a manifest row and an `ATTRIBUTION.md` row in the
same pull request. These are the existing rules in `standards/clean-room.md` §3
and §5. Icons from other fields (chemistry, physics, geography) are welcome
under the same rules.

3.6. **Ownership.** The author of this RFC (sachinharle) is the responsible
maintainer of `storytold/craft-icons`, as RFC-0010 §5 asks. A second reviewer
from VectorCraft or DeckCraft is sought during the comment period.

## 4. Steps

4.1. A maintainer creates `storytold/craft-icons`. The first pull request
imports the icons, the manifest, `ATTRIBUTION.md`, `NOTICE` and the script from
sachinmitwpu/labcanvas. It changes the licence fields to SPDX identifiers and
pins the script's downloads.

4.2. A second pull request adds the `craft-icons` crate and its tests.

4.3. VectorCraft and DeckCraft each add an icon panel in a pull request of
their own, when their maintainers want one. This RFC doesn't require them to.

## 5. Alternatives

5.1. **Put the icons in craft-libs.** craft-libs holds code. 28 MiB of SVG
would make every craft-libs checkout heavier for apps that never use the icons.
craft-fonts already set the pattern of a separate assets repository.

5.2. **Keep the icons in LabCanvas, and let apps copy them.** That brings back
the drift and duplicate licence review from §2.2.

5.3. **Fetch the icons from upstream at run time.** That needs network access,
depends on three outside sites staying up, and breaks the pinned-provenance
rule.

## 6. Questions for comment

6.1. Do VectorCraft and DeckCraft maintainers want an icon panel? RFC-0010
needs two consumers. Without a commitment from at least one of these apps, the
repository should wait.

6.2. Is `craft-icons` the right name, or does it suggest UI icons? Other
options are `craft-clipart` or `craft-science-icons`.

6.3. Should the default set be smaller, for example the CC0 Bioicons only, with
the CC BY sets opt-in? That would make attribution simpler in the apps.

6.4. Should apps that use the library embed the SVGs, or always read them from
`CRAFT_ICONS_DIR`?

Under RFC-0000 §3.1 this takes the 3-day comment period, since it adds no app.
