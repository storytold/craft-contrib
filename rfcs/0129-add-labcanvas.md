# RFC-0129: Add LabCanvas, a life-science figure editor, to the Craft apps

Researchers, students and teachers draw the same kinds of figures again and
again: cells, organs, molecules and lab equipment, joined by arrows and
labelled, for papers, posters, slides and lessons. The tools they use for this
today are mostly paid subscriptions, and general vector editors don't come with
a ready library of scientific artwork. No Craft app covers this: VectorCraft is
a general vector tool and DesignCraft is for page layout; neither ships a
science icon library or figure templates.

This RFC proposes adding LabCanvas to the suite as its own app and repository.

## 1. The app today

1.1. LabCanvas is at https://github.com/sachinmitwpu/labcanvas (MIT licence).
Its author built it using ArtCraft, and it follows the
suite's stack: Rust, egui/eframe, resvg and tiny-skia.

1.2. Features:

- an icon library of 241 openly licensed science icons, searchable and filtered
  by category;
- a New canvas dialog (slide, square, A4, custom sizes, background colour,
  optional grid) and templates;
- rectangles, ellipses, lines, arrows and text;
- move, resize, rotate, duplicate, undo and redo, layers, snapping to guides;
- PNG export at 1×, 2× or 3×, rendered offscreen;
- save and open project files.

1.3. It is one crate of about 8,500 lines. It is tested on macOS; a
cross-platform build workflow builds it on Windows, macOS and Linux.

## 2. Assets and licences

2.1. Icons: 148 from Bioicons (147 `CC0-1.0`, 1 `CC-BY-4.0`), 36 from the
Reactome Icon Library (`CC-BY-4.0`) and 57 from the DBCLS Togo Picture Gallery
(`CC-BY-4.0`). All three identifiers are on `standards/licences.md`. Every icon
has a row in `ATTRIBUTION.md`, pinned to the upstream revision it was checked
against (a git commit for Bioicons and Reactome; the archive date and SHA-256
for the Togo archive, which has no revisions). The CC BY notices are in
`NOTICE` and in the app's Image credits dialog.

2.2. Font: Inter (`OFL-1.1`) is embedded today. Inter is already in
storytold/craft-fonts (`fonts/inter/`); LabCanvas will read it through
`CRAFT_FONTS_DIR` as `standards/licences.md` §Fonts asks.

2.3. Dependencies: eframe, egui, resvg, tiny-skia, fontdue, winit, serde,
serde_json. A `cargo deny` licence check will be added with the move.

2.4. Naming: the README and UI name no other company's product
(`standards/naming.md`). The app name was checked against the USPTO register on
2026-12-11 with no "LabCanvas" mark found; the EUIPO and WIPO searches are
still open. The record is in `docs/feature-names.md`.

## 3. Decision

3.1. Add LabCanvas to the Craft apps.

3.2. A maintainer creates `storytold/labcanvas` and imports the history of
sachinmitwpu/labcanvas, keeping its authorship.

3.3. Before its first release from storytold, the app meets the shared rules in
`standards/app-agents.md`. Known gaps, each its own PR:

- move the Inter font to craft-fonts through `CRAFT_FONTS_DIR`;
- route panel actions through registered commands, and add a CLI and automation
  interface (`labcanvas-cli mcp` with the read and write roots);
- put user-facing text through the translation system, English only;
- accessibility: keyboard reach, accessible names and roles, contrast checks;
- switch workflows to storytold/craft-common-actions;
- relicense as `MIT OR Apache-2.0` to match the other apps, if maintainers want
  that.

## 4. Questions for comment

4.1. Is "LabCanvas" acceptable, or should the app take a Craft name such as
"FigureCraft" or "LabCraft"? Either would need its own naming check.

4.2. Should the icon library live in the app, or in craft-libs (or a new
assets repository) so VectorCraft, DeckCraft and DesignCraft can use it too?

4.3. Is SVG and PDF export expected before the first release, or is PNG enough
to start?

## 5. Not in this RFC

5.1. Web/WASM builds, and any AI features through craft-ai-integrations.

5.2. Adding more icon sources; each would follow the clean-room standard.
