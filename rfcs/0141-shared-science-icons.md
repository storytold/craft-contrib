# RFC-0141: A shared science icon library for VectorCraft and DeckCraft

People use VectorCraft and DeckCraft to draw diagrams and slides for lessons,
talks and papers. When those are about biology or lab work, they need the same
pictures again and again: cells, organs, microbes, molecules and lab equipment.
Neither app has a collection like this. DeckCraft's Insert › Icons gallery has
70 general line icons, such as arrows, and no science artwork. Today a user has
to find science icons on the web, check each licence and credit the authors
themselves.

LabCanvas (https://github.com/sachinharle/labcanvas) already has a library of
science icons. All of them are openly licensed, pinned to their upstream source
and recorded in `ATTRIBUTION.md`. In the review of RFC-0129
(storytold/craft-contrib#129), a maintainer suggested that this library could be
useful in VectorCraft and DeckCraft, as its own proposal. This is that
proposal. It is separate from LabCanvas itself, which is going through the Beta
programme.

## 1. The library

1.1. **The revision.** This RFC covers the icon library of LabCanvas v0.1.2,
commit `db775e87c02bea6f35155fddfb4042c57071958a`, and no later one. The
manifest, `ATTRIBUTION.md`, `NOTICE` and the catalogue script are all taken from
that commit. It has 241 SVG icons in ten categories: Cells (60), Organs & body
(42), Lab & equipment (39), DNA & genes (23), Microbes (18), Plants & animals
(16), People & models (15), Proteins & molecules (10), Safety (10) and Data &
imaging (8). LabCanvas has added icons since then. They are not part of this
proposal and would follow §3.7.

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

1.5. The SVGs come to about 28 MiB: 8 MiB for the `CC0-1.0` icons and 20 MiB for
the `CC-BY-4.0` ones. Compressed one by one with zlib, they come to about
13 MiB (2 and 11).

1.6. **Two icons are left out of the import.** Two pairs of files hold the same
picture: `illumina_reads` and `sequencing_reads`, and `culture_dish` and
`petri_dish`. The import keeps `sequencing_reads` and `petri_dish`. The title of
`illumina_reads` also uses a company's name, which `standards/naming.md` rules
out. That leaves 239 icons: 145 `CC0-1.0` and 94 `CC-BY-4.0`.

## 2. Problem

2.1. Neither VectorCraft nor DeckCraft has a collection of science artwork.
DeckCraft's Insert › Icons gallery holds 70 Lucide icons, stored as single-colour
strokes in `crates/engine/src/icons.rs`. It gives DeckCraft a place to offer icons,
but its format can't hold multicolour drawings like these. VectorCraft has
Lucide icons for its own interface and a few default symbols.

2.2. If each app collected its own icons, the suite would pay for licence
review, attribution and provenance checks more than once, and the copies would
drift apart. RFC-0030 describes the same drift for geometry code.

2.3. About 28 MiB is too much to commit into each app repository, and too much
to compile into every build by default.

## 3. Proposal

3.1. **A new assets repository, `storytold/craft-icons`.** It follows the
pattern of storytold/craft-fonts:

- `icons/<category>/<key>.svg`: the icon files;
- `icons/manifest.json`: one row per icon, holding everything the credit
  record in §3.5 needs, so an app can fill that record from the row alone:
  - key, title, category and SHA-256;
  - `author`, as the source names them;
  - `copyright_notice`, such as "© CSHL, OICR and EBI" or "© 2016 DBCLS
    TogoTV", or empty for `CC0-1.0` icons, which carry none;
  - `licence`, the SPDX identifier, and `licence_url`, the licence's own page
    (https://creativecommons.org/licenses/by/4.0/ or
    https://creativecommons.org/publicdomain/zero/1.0/). The URL is stored
    rather than worked out by each app, and a test checks that it matches the
    identifier;
  - `source`, the upstream path, the pin (commit, or archive date for DBCLS)
    and `source_url`, a link to the file at that pin;
  - `modified`, true or false, and `modification`, a short description when
    true. For `brain_anatomy.svg` it reads "Converted from UTF-16 to UTF-8;
    the XML encoding declaration changed to match." Every other icon at the
    pinned commit is unmodified (§1.3);
- `ATTRIBUTION.md` and `NOTICE`, carried over from LabCanvas and kept per icon;
- `tools/`: the catalogue script, changed to fetch from the pinned commits
  rather than from `main`, and a script that writes the attribution rows and
  notices for the icons an app picks (§3.3);
- `crates/craft-icons`: a small Rust crate that holds the manifest as a static
  table and finds a checkout through an optional `CRAFT_ICONS_DIR` build input.
  Apps don't list it in `Cargo.toml`, for the reason craft-fonts gives in its
  `docs/integration.md`; they read the checkout in `build.rs`;
- `crates/craft-icons-tests`: tests that check each file's SHA-256, that every
  manifest row has a matching `ATTRIBUTION.md` row, that every licence is on
  the allowlist, that every SVG parses with resvg, and that every row has the
  credit fields above: a `licence_url` matching its identifier, a
  `copyright_notice` for each `CC-BY-4.0` icon, a `source_url`, and a
  `modification` whenever `modified` is true.

3.2. **An optional build input, as craft-fonts is.** Apps SHOULD build and run
with `CRAFT_ICONS_DIR` unset, and then not offer the science icons. Anything
else an app offers, such as DeckCraft's existing gallery, stays as it is.

3.3. **What an installed release uses.** `CRAFT_ICONS_DIR` is read only while the
app is being built.

- A release build of an app that offers the icons MUST compile the SVGs and their
  manifest rows into the app. An installed app MUST NOT need the checkout, a
  path from the build machine or the network to show, place or credit an icon.
- Release workflows set a second variable, `CRAFT_ICONS_REQUIRED`, so that a
  missing checkout stops the build instead of shipping an app without the icons.
  craft-fonts does the same with `CRAFT_FONTS_REQUIRED`.
- Each app picks which icons it bundles, by licence, category or key, and pins
  the craft-icons commit it builds from.
- The app's own `ATTRIBUTION.md` MUST have a row for each icon it bundles, and its
  `NOTICE` the notices those icons need, as `standards/clean-room.md` §5.1 and
  §5.2 ask. The script in §3.1 writes both for the app's selection. A test in the
  app SHOULD fail when the rows and the bundled icons differ. A change of
  selection or pin updates the rows in the same pull request.

3.4. **Credits in the app.** An app that offers these icons MUST show the title,
author, source and licence of each icon it bundles, as LabCanvas's Image credits
dialog does. It reads them from the compiled-in rows.

3.5. **Credits in the document.** `CC-BY-4.0` asks people who share a figure to
credit the icons' authors, so the credits have to outlast the library.

- When an app places an icon, it MUST store the artwork and a credit record in the
  document: the icon's key, title, author, copyright notice, source link, SPDX
  licence identifier, licence link and whether the artwork was changed, with the
  description of the change if it was. The app copies these from the icon's
  manifest row (§3.1), which it compiled in (§3.3). The record holds the text
  itself, not only a key to look up.
- "Copy credits", or whatever the app calls its list of credits, MUST be made from
  the records in the document. So it gives the same credits in a build without the
  icons, in one that bundles other icons, and after an icon is renamed or retired.
- The record MUST survive save and reopen, copy and paste, duplicating,
  ungrouping and editing. When an icon is split into parts, each part that stays
  keeps the record, and the list names each icon once. Deleting the artwork
  deletes its record.
- Both apps already save name and value tags on objects: DeckCraft in its own
  files and in PPTX, VectorCraft in its own files. Those tags can hold the record.
- An export that can't carry the record, such as PNG, SHOULD offer the credits
  when it is made. The app MUST NOT suggest that the credits are inside the file.
- Text in a record comes from a file, so an app MUST treat it as plain, untrusted
  text.
- An app that adopts the icons MUST have a test that places a `CC-BY-4.0` icon,
  saves, reopens the document with no icon library available and gets the same
  credits.

3.6. **What stays in the apps.** Each app decides how it shows the library: a
panel or a dialog, search, drag onto the canvas. In DeckCraft it could be a
science collection in the existing Insert › Icons gallery. Each app also decides
how an icon enters a document: as editable paths in VectorCraft, or as a placed
vector image in DeckCraft. The shared repository holds only the files, the
manifest, the records and a loader, as RFC-0010 §4 asks.

3.7. **Adding icons later.** New icons need a licence on the allowlist, the
original source with a pin, a manifest row and an `ATTRIBUTION.md` row in the
same pull request. These are the existing rules in `standards/clean-room.md` §3
and §5. Icons from other fields (chemistry, physics, geography) are welcome
under the same rules.

3.8. **Ownership.** The author of this RFC (sachinharle) is the responsible
maintainer of `storytold/craft-icons`, as RFC-0010 §5 asks. A second reviewer
from VectorCraft or DeckCraft is sought during the comment period.

## 4. Steps

4.1. A maintainer creates `storytold/craft-icons`. The first pull request
imports 239 icons, the manifest, `ATTRIBUTION.md`, `NOTICE` and the script from
sachinharle/labcanvas at commit `db775e87c02bea6f35155fddfb4042c57071958a`
(v0.1.2), and nothing from a later commit. It leaves out the two icons named in
§1.6, changes the licence fields to SPDX identifiers and pins the script's
downloads to the upstream commits in §1.2. For the DBCLS files, which have no
revisions, the script checks the recorded SHA-256. It also fills the credit
fields in §3.1: `copyright_notice` from the credit line each source requires
(§1.2), `licence_url` from the identifier, `source_url` from the pin, and
`modified` and `modification` from `ATTRIBUTION.md`, which records the one
changed file. The pull request lists the imported keys, so a reviewer can
compare them with the manifest at that commit.

4.2. A second pull request adds the `craft-icons` crate and its tests.

4.3. VectorCraft and DeckCraft each add the science icons in a pull request of
their own, when their maintainers want them: DeckCraft as a collection in its
existing gallery, VectorCraft in a panel. That pull request meets §3.3 to §3.5.
This RFC doesn't require either app to adopt the icons.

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

6.1. Do DeckCraft maintainers want a science collection in their gallery, and
VectorCraft maintainers an icon panel? RFC-0010 needs two consumers. Without a
commitment from at least one of these apps, the repository should wait.

6.2. Is `craft-icons` the right name, or does it suggest UI icons? Other
options are `craft-clipart` or `craft-science-icons`.

6.3. Should the apps' default selection be smaller, for example the CC0 icons
only, with the CC BY ones opt-in? Attribution would be simpler, and the icons
would add about 2 MiB compressed instead of 13. Science users would lose most of
the organs, which are CC BY.

Under RFC-0000 §3.1 this takes the 3-day comment period, since it adds no app.
