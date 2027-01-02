# Licences

The key words MUST, MUST NOT, SHOULD, SHOULD NOT and MAY are used as in RFC 2119 and RFC 8174.

These rules apply to every dependency, asset, font and piece of vendored code in the Craft repositories. `AGENTS.md` carries the short form and links here. An identifier is added by an amendment ([RFC-0000](../rfcs/0000-decision-process.md) §1.2), and only when a dependency or asset uses it.

## The allowlist

Dependencies and assets use SPDX identifiers. A licence expression is allowed when every identifier in it is on this list. An expression with OR is also allowed when one of its alternatives passes that test; record the declared expression and the alternative used in `ATTRIBUTION.md`. A licence not on this list MUST NOT be used until it is added here.

- `ISC`
- `MIT`
- `MIT-0`
- `BSD-2-Clause`
- `BSD-3-Clause`
- `Apache-2.0`
- `Apache-2.0 WITH LLVM-exception`
- `Unicode-3.0`
- `Unicode-DFS-2016`
- `Zlib`
- `BSL-1.0`
- `0BSD`
- `Unlicense`
- `IJG`
- `NCSA`
- `CDLA-Permissive-2.0`
- `CC0-1.0`
- `CC-BY-4.0`
- `CC-BY-SA-4.0`
- `OFL-1.1`
- `Ubuntu-font-1.0`
- `Bitstream-Vera`
- `LicenseRef-Public-Domain`

Each keeps its notice: you MUST record it in `ATTRIBUTION.md` and `NOTICE`. For `IJG`, you MUST also state that the software is based in part on the work of the Independent JPEG Group.

Language data in storytold/craft-i18n under `LicenseRef-SCOWL`, `LicenseRef-BSD-Lebedev` and `LicenseRef-hyph-bg` is outside this list until its own RFC decides; it stays as it is until then.

TeX Live data is outside this list and has its own rules, [below](#tex-live-data).

A repository MAY enforce a shorter list in its configuration (`deny.toml`); its `## This repository` section states that. A repository SHOULD NOT add an identifier.

## MPL-2.0

`MPL-2.0` is allowed for third-party dependencies used unmodified. `MPL-2.0+` counts as `MPL-2.0`. Its copyleft applies file by file:

- Depending on an unmodified MPL-2.0 crate needs no separate process or library. Our code that uses it keeps its own licence.
- You SHOULD NOT copy MPL-2.0 code into our own files: that file would become MPL-2.0. Copying, vendoring or patching MPL-2.0 code, including through a `[patch]` entry in `Cargo.toml`, SHOULD have a maintainer's approval on the pull request first.
- A patched MPL-2.0 file's source MUST be published under MPL-2.0. Keep the patch in a public repository and link it in the pull request.
- A pull request that adds an MPL-2.0 dependency SHOULD name the crate and the apps that ship it.
- A package that ships MPL-2.0 code MUST tell users where to get that code's source and MUST keep its licence and notice files.

## TeX Live data

Files of TeX Live's packages MAY ship with an app as TeX Live data, under the conditions of this section ([RFC-0097](../rfcs/0097-texlive-data.md)).

1. **What it is.** A file is TeX Live data when both of these hold:
   - It is byte-identical to the file in TeX Live's package archive at a locked revision, or generated from such files as TeX Live's installer generates them (file indexes, hyphenation and font map configuration, an extract of its package database).
   - Only a TeX engine reads it, as its input, or nothing reads it. The app MUST NOT run it as a program of its own.
2. **Licences.** Besides the allowlist's, TeX Live data MAY be under `LPPL-1.3c`, `LPPL-1.3a`, `LPPL-1.2`, `LPPL-1.0` (or later), `LicenseRef-GUST-Font-License`, `LicenseRef-Knuth`, `GPL-2.0-only`, `GPL-2.0-or-later`, `GPL-3.0-only`, `LGPL-2.1-only`, `FSFAP`, and the header terms that RFC-0097 §3.3 quotes. These identifiers are not on the allowlist: they MUST NOT be used for code, or for assets or fonts that are not TeX Live data.
3. **Beside the app.** TeX Live data MUST ship as a separate, unchanged file in the app's package, or as a file the app's site serves. It MUST NOT be compiled into a program, a library or a WebAssembly module.
4. **What ships with it.** The archive of TeX Live data:
   - MUST come with a lock of each package's revision and checksum, and the archive's own checksum.
   - MUST carry each licence's text, and a manifest of each package's licences. For a package with no licence in TeX Live's catalogue, the manifest MUST give the terms of each file and where they come from: the file's header or, for a file that states none, the header of the file in the same package whose content it holds, or a confirmation from upstream that the manifest cites.
   - MUST carry the complete source of its GPL and LGPL files, and of each package whose terms allow distribution only with the source: the TeX Live source container, or the files themselves when they are their own source. A file whose source is not available MUST be left out.
5. **No changes.** Its files MUST NOT be changed: fixes go upstream, and the pin moves.
6. **Record.** The app MUST record the archive in `ATTRIBUTION.md` and `NOTICE`: where it comes from, its version, TeX Live's year, the archive's checksum, and a pointer to the manifest.
7. **Clean room.** Agents MUST NOT read its GPL or LGPL files ([clean-room.md](clean-room.md)).

## Vendored and ported code

Code copied, vendored or ported from another project MUST keep its upstream copyright and licence notice and MUST get an `ATTRIBUTION.md` row with its source URL, commit and licence. Apache-2.0 code MUST keep its `NOTICE`, and changed files MUST be marked as changed.

## Fonts

1. Font files SHOULD live in [storytold/craft-fonts](https://github.com/storytold/craft-fonts). New fonts SHOULD be added there and SHOULD NOT be added to another repository. A minimal font made for a parser test MAY stay in its repository, with its provenance recorded.
2. craft-fonts is the optional build input `CRAFT_FONTS_DIR` (an absolute path) and SHOULD NOT be a `Cargo.toml` dependency. Code and tests SHOULD build and run with it unset; tests that need its glyphs SHOULD skip. Releases SHOULD build with it and ship its licences.
3. An `OFL-1.1` font is allowed whoever designed it, if it comes from its open-source release and not from a copy a product installed.
4. An `OFL-1.1` font with a Reserved Font Name MUST be used unmodified under that name. A subset or modified copy MUST get a new name.
5. A font installed on the user's machine MAY be read at runtime. It SHOULD NOT be embedded, shipped or committed in the project's own files, and SHOULD NOT appear in published screenshots. A user's own documents and exports MAY embed the fonts the user chose.

## Trademarks

`LicenseRef-ArtCraft-Trademark` is not on the list. It covers only the ArtCraft name and logos in `docs/brand/`, under `docs/brand/LICENSE-brand.txt`, as [clean-room.md](clean-room.md) describes. pdfcraft's records use the earlier identifier `LicenseRef-Storyteller-Trademark` for the same marks until pdfcraft moves to the shared `AGENTS.md`.
