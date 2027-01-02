# RFC-0097: Inclusion of TeX Live's data files

Updates: `standards/licences.md`, `standards/clean-room.md` §1.4

## 1. Summary

Allow [TeXCraft](https://github.com/skadge/texcraft) to ship the archive of
the crate `retex-data` as a file beside the app. The archive holds
unmodified TeX Live packages under the licences TeX Live accepts for them:
LPPL, the GUST Font License, Knuth's terms, GPL, LGPL and the terms in a few
files' headers. They are allowed as **TeX Live data**, a class of their own
like the language data of [RFC-0011](0011-language-data-in-craft-i18n.md),
and not added to the allowlist for code, assets or fonts. TeX Live data is
never compiled into a program or a WebAssembly module, as craft-i18n's
[ADR 0004](https://github.com/storytold/craft-i18n/blob/main/docs/adr/0004-third-party-language-data.md)
settled for GPL and LGPL language data. `standards/clean-room.md` §1.4 gets
a narrow exception for it, and agents still don't read its GPL and LGPL
files.

## 2. Motivation

retex, the TeX engine TeXCraft is built on, can typeset with a bundle of
TeX Live packages (since retex 2.6). The bundle is the crate `retex-data`
2026.4.0, whose archive `retex-core-2026.tar.xz` (10.26 MB) holds 129 TeX
Live 2026 packages: the LaTeX kernel, the AMS packages, graphics, hyperref,
babel's English, TikZ, fontspec and unicode-math with Latin Modern,
KOMA-Script, beamer, and common packages of books and articles (microtype,
titlesec, fancyhdr, enumitem, booktabs, listings, tcolorbox, biblatex,
natbib, caption and others). With it, the desktop
app typesets common documents with no TeX Live installed and no network.
Without it, a first-time user must install TeX Live, a multi-gigabyte
download, or wait for each package to download.

The crate's code is CC0-1.0, but the archive's files keep their TeX Live
licences, and `standards/licences.md` allows none of LPPL, GPL, LGPL, the
GUST Font License or Knuth's terms. `standards/clean-room.md` §1.4 also
says copyleft tools MUST NOT be bundled or shipped. `AGENTS.md` rule 26
therefore blocks the archive until an RFC decides.

Out of scope: packages a user's machine fetches at run time, from TeX Live's
mirrors or from a server of TeXCraft's. They are not distributed with the
app, so they are not a dependency, asset or vendored code.

## 3. What the archive holds

1. **Packages.** From `retex-data` 2026.4.0's `MANIFEST.toml`:

   | Licence (TeX Live's catalogue) | Packages | Examples |
   |---|---|---|
   | LPPL (1.3c, 1.3, 1.2, or any version) | 102 | the LaTeX kernel, amsmath, graphics, hyperref, babel, fontspec, unicode-math, xcolor, microtype, biblatex, KOMA-Script |
   | LPPL 1.0 or later, distributed only with their source | 2 | float, natbib |
   | LPPL or GPL (used under LPPL) | 3 | pgf/TikZ, beamer, translator |
   | GPL (2, 3, or either) | 4 | luaotfload (LuaLaTeX's font loader), preview, pdftex's files, mptopdf's file |
   | LGPL-2.1 | 2 | kpathsea: `texmf.cnf` and the tree's other configuration; algorithms |
   | Knuth's terms | 3 | Computer Modern, plain TeX's files, BibTeX's styles |
   | GUST Font License | 2 | Latin Modern, Latin Modern Math |
   | MIT | 2 | enumitem, titlesec |
   | OFL-1.1 | 1 | the AMS fonts |
   | Public domain | 3 | graphics-cfg, placeins, tex-ini-files |
   | LPPL with Unicode's licence | 1 | unicode-data |
   | ulem's own terms | 1 | ulem (quoted in §3.3) |
   | The terms in the files' headers (no licence in TeX Live's catalogue) | 3 | hyphen-base, hyphen-english, latexconfig (quoted in §3.3) |

   For pgf and beamer the manifest also names the FDL, which they offer
   as an alternative to LPPL for their documentation. It is not used here.

2. **Unchanged files.** Every package file is byte-identical to TeX Live's
   package archive at a locked revision: `core.lock` holds each package's
   revision and container checksum, and `retex bundle --locked` checks
   them. The archive leaves out documentation, sources of macro packages,
   scripts and files retex never reads. It adds two kinds of files made
   from the packages, as TeX Live's installer makes them: the file index
   and generated configuration in `texmf-var/` (`ls-R`, `language.dat`,
   `language.def`, `language.dat.lua`, `pdftex.map`), and an extract of
   TeX Live's package database for these packages (`tlpkg/texlive.tlpdb`).

   The GPL and LGPL files are TeX and Lua files the engine reads (LGPL:
   algorithms' two LaTeX packages), and TCX and configuration files.
   kpathsea also brings three shell scripts (`web2c/mktexdir`, `mktexnam`,
   `mktexupd`) that retex never runs. The archive carries each licence's
   text in `LICENSES/`, and in `sources/` the TeX Live source containers of
   luaotfload, preview and algorithms, and those of float and natbib, whose
   files may be distributed only with their source. TeX Live has no source
   container for pdftex, mptopdf or kpathsea. The files the archive takes
   from them are text, and so their own source. The archive leaves out the
   two small fonts of pdftex, which retex doesn't read: 2026.3.0 had them,
   and no source is published for one of them (`dummy-space.pfb`).

3. **Terms in the files' headers.** ulem has terms of its own. TeX Live's
   catalogue gives no licence for three other packages. Their files say,
   under `texmf-dist/tex/`:

   - hyphen-base (10 files):
     - `generic/hyphen/hyphen.tex`: "Unlimited copying and
       redistribution of this file are permitted as long as this file is
       not modified. Modifications are permitted, but only if the
       resulting file is not named hyphen.tex."
     - `generic/hyphen/hypht1.tex`: "This program can be redistributed
       and/or modified under the terms of the LaTeX Project Public License
       […] either version 1 of the License, or any later version."
     - `generic/config/language.us` and `language.dat`: "Created long ago
       by Sebastian Rahtz and others. Public domain."
     - `generic/config/language.us.def`, `language.def`,
       `language.us.lua`, `language.dat.lua`, `generic/hyphen/dumyhyph.tex`
       and `zerohyph.tex` state no terms. The first four are TeX Live's
       own configuration (the `.def` files: "It is explicitly permitted to
       augment this file by adding additional \addlanguage ... commands");
       the last two are a dummy and an empty pattern file of 15 and 13
       lines, by B. Gaulle (1991 and 1997). No notice was found in
       TeX Live 2026 that covers these six files: the package
       `hyphen-base` has no licence field or licence file, CTAN has no
       entry for it, and the "Public domain" line of `language.us` speaks
       of that file only.
       `LICENSE.TL` says that, to the best of its editors' knowledge, all
       software in TeX Live is freely redistributable, but refers to each
       package for the terms, so it does not supply them.
       Karl Berry, for TeX Live, answered the question on the public
       tex-live list in January 2027
       (<https://tug.org/pipermail/tex-live/2027-January/052906.html>).
       `language.def` and `language.dat.lua` are derived files, and the
       others are "the trivial headers for those derived files, and the two
       tiny stub pattern files. To my eyes, there's no "creative" work in
       any of those that can be copyrighted. So, yes, I'll add pd
       statements at some point." The six files are taken as public domain
       on that answer, which `retex-data` 2026.4.0's manifest gives
       as their basis and `LICENSES/Public-Domain.txt` quotes.
   - hyphen-english (8 files):
     - `generic/hyph-utf8/patterns/tex/hyph-en-us.tex`: "Copying and
       distribution of this file, with or without modification, are
       permitted in any medium without royalty provided the copyright
       notice and this notice are preserved." (the FSF's all-permissive
       licence, `FSFAP`)
     - `generic/hyph-utf8/patterns/tex/hyph-en-gb.tex`: "licence: name:
       MIT", with the MIT licence's text.
     - `generic/hyph-utf8/loadhyph/loadhyph-en-us.tex` and
       `loadhyph-en-gb.tex`: "Copyright 2008-2026 TeX Users Group. You may
       freely use, modify and/or distribute this file."
     - `generic/hyph-utf8/patterns/txt/hyph-en-{us,gb}.{pat,hyp}.txt`:
       no header; the same patterns as the two `.tex` files, as plain
       lists. The manifest records them under the terms of the `.tex` file
       whose patterns and exceptions they hold.
   - latexconfig (2 files):
     - `latex/latexconfig/epstopdf-sys.cfg`: "Public domain."
     - `latex/latexconfig/lualatexiniconfig.tex`: "Manuel
       Pégourié-Gonnard, 2009. Public domain."
   - ulem (`generic/ulem/ulem.sty`): "This software may be freely
     transmitted, reproduced, or modified for any purpose provided that
     this copyright notice is left intact. (Small excerpts may be taken
     and used without any restriction.)"

## 4. The licences

1. **LPPL** (1.3c, 1.3, 1.2, 1.0): unchanged files may be copied and
   distributed with the licence. A changed file must say so and, for many
   packages, take another name. The archive holds only unchanged files.
   float's and natbib's files may be distributed only with their source,
   which the archive has. pgf, beamer and translator offer LPPL or GPL;
   they are used under LPPL, the more permissive, as ADR 0004 does for a
   file under several licences.
2. **GUST Font License**: LPPL's terms for fonts (Latin Modern).
3. **Knuth's terms**: free to copy and use. A changed file must not keep
   its name. `hyphen.tex`'s header says the same.
4. **GPL-2.0, GPL-3.0**: these are programs in TeX's and Lua's languages,
   which the engine reads as input; nothing is linked into TeXCraft's code.
   Shipped as one file beside the app and extracted at run time into the
   user's cache, they are read from there as separate files. That is
   aggregation, which both GPL versions permit. The obligations are the
   licence text and the complete source, and the archive ships both.
5. **LGPL-2.1**: configuration files and two LaTeX packages
   (algorithms), read as data, shipped with the licence text and
   algorithms' source. Beside the app, a user can replace them, which is what
   ADR 0004 asks of LGPL files.
6. **Header terms** (§3.3): public domain, MIT, `FSFAP`, LPPL 1.0 or
   later, Knuth-style terms, the TeX Users Group's "freely use, modify
   and/or distribute" and ulem's terms. All allow copying and distributing
   unchanged files. The six files of hyphen-base with no stated terms are
   taken as public domain on the answer of TeX Live's maintainer (§3.3).

None of these licences reaches TeXCraft's own code, or retex's.

## 5. Decision

1. **TeX Live data.** Files of TeX Live's packages are TeX Live data when
   they are:
   - unchanged, byte-identical to TeX Live's package archive at a locked
     revision, or generated from such files as TeX Live's installer
     generates them (file indexes, hyphenation and font map
     configuration, an extract of its package database);
   - read only by a TeX engine, as its input, or not read at all, as the
     shell scripts of §3.2. The app runs none of them as a program of its
     own.

   They may be under these licences, as well as the allowlist's:
   `LPPL-1.3c`, `LPPL-1.3a`, `LPPL-1.2`, `LPPL-1.0` (or later),
   `LicenseRef-GUST-Font-License`, `LicenseRef-Knuth`, `GPL-2.0-only`,
   `GPL-2.0-or-later`, `GPL-3.0-only`, `LGPL-2.1-only`, `FSFAP`, and the
   header terms quoted in §3.3 for hyphen-base, hyphen-english, latexconfig
   and ulem. These identifiers are not added to the allowlist for
   code, assets or fonts.
2. **Beside the app, never compiled in.** TeX Live data ships as a
   separate, unchanged file in the app's package, or as a file the app's
   site serves. It MUST NOT be compiled into a program, a library or a
   WebAssembly module. This is ADR 0004's rule for GPL and LGPL data,
   applied to the whole archive, so there is one file and one rule.
3. **Conditions.** The archive:
   - MUST come with a lock of each package's revision and checksum, and
     the archive's own checksum;
   - MUST carry each licence's text, and a manifest of each package's
     licences. For a package with no licence in TeX Live's catalogue, the
     manifest gives the terms of each file and where they come from: the
     file's header or, for a file that states none, the header of the file
     in the same package whose content it holds, or a confirmation from
     upstream that the manifest cites;
   - MUST carry the complete source of its GPL and LGPL files, and of each
     package whose terms allow distribution only with the source: the
     TeX Live source container, or the files themselves when they are their
     own source. A file whose source is not available is left out.

   Its files MUST NOT be changed: fixes go upstream, and the pin moves. The
   app records the archive in `ATTRIBUTION.md` and `NOTICE`: the crate,
   its version, TeX Live's year, the archive's checksum, and a pointer to
   the manifest.
4. **The dependency.** TeXCraft may ship the archive of `retex-data`
   beside its desktop app and CLI. It takes the file from the published
   crate and checks it against the crate's `core.lock`. A shipped build
   does not enable retex's `bundled` feature, which compiles the archive
   in. retex already finds the file beside the app (§6.1), so retex needs
   no change. TeXCraft has already made this move (§6.5). `retex-data`
   2026.4.0 meets points 1 and 3, and TeXCraft moves to it from 2026.3.0,
   which has the two fonts of §3.2 and records the six files of
   hyphen-base under `LICENSE.TL`. A new version of
   `retex-data` is a dependency update, reviewed as any other: its
   manifest must still meet points 1 and 3.
5. **Clean room.** `standards/clean-room.md` §1.4 gets one sentence after
   "You MUST NOT link, bundle or ship them.":

   > TeX Live data, as [licences.md](../standards/licences.md#tex-live-data) defines it, MAY be
   > shipped as a separate file beside an app; you still MUST NOT read its
   > GPL or LGPL files.

   This is the only exception. An agent still doesn't read the GPL and
   LGPL packages (luaotfload, preview, pdftex's and mptopdf's files,
   kpathsea's, algorithms). pgf, beamer and translator may be read under
   their LPPL licence.
6. **Where the rule lives.** `standards/licences.md` gets a "TeX Live
   data" section with points 1, 2 and 3 and a link to the clean-room
   exception, and a sentence after its paragraph on language data that
   points to it. The pull request of this RFC makes both changes.

## 6. Shipping beside the app

1. **retex today.** retex (2.6 and later, 2.15.1 today) looks for a
   bundle in this order: a path the embedding program passes
   (`Retex::bundle`), the `RETEX_BUNDLE` environment variable, the archive
   compiled in (`bundled`), `retex-NAME-YEAR.tar.xz` next to the
   executable or in `../share/retex/` relative to it, then an extracted
   tree in `/usr/share/retex/` or `/usr/local/share/retex/`. A
   `retex-core-2026.tar.xz.sha256` beside the archive is checked before it
   is extracted. Reading an archive needs retex's `archive` feature, which
   its default `download` feature includes; it doesn't need `bundled`.
   Either way the archive is extracted once into the user's cache and read
   from there.
2. **Desktop.** TeXCraft's programs are built without retex's `bundled`
   feature, so no TeX Live data is compiled into them. One file,
   `retex-core-2026.tar.xz` from `retex-data` 2026.4.0 (129 TeX Live
   2026 packages, 10.26 MB), with `retex-core-2026.tar.xz.sha256` beside it,
   serves both `texcraft` and `texcraft-cli`. `cargo xtask texlive-bundle`
   copies it from the crate that `Cargo.lock` pins after checking it
   against the crate's `core.lock`, and a CI check fails if a program
   links `retex-data`.
   - AppImage: `usr/share/retex/`. Flatpak: `/app/share/retex/`. A Linux
     install (`install.sh`): `PREFIX/share/retex/`. retex finds all three
     at `../share/retex/` from the program.
   - Windows: beside `texcraft.exe`, where retex also looks.
   - macOS: `TeXCraft.app/Contents/Resources/`, where Apple's bundle
     layout puts data. retex doesn't look there, so TeXCraft does and
     passes the path to retex (`Retex::bundle`) and to its build worker.
   - A Debian or other system package: `/usr/share/retex/`.
3. **When the file is missing.** TeXCraft builds with an installed TeX
   Live, and downloads the packages it lacks only if the user's setting
   allows it. It says that the file was not found and where it looked: in
   Settings › Building, through its automation interface, in the messages
   of a build that lacked a package, and in `texcraft-cli compile`'s
   output. With neither the file nor a TeX Live, the build fails with "no
   TeX Live found".
4. **Web.** The browser build ships no TeX Live files: its engine
   downloads the packages a document needs at run time (out of scope). A
   web build that ships the bundle serves it as a separate file beside the
   engine's module: a separate 10.26 MB download, which the server can't
   compress further (it is xz already), fetched once and kept by the
   browser. retex can read it through `RETEX_BUNDLE` in the module's file
   system. Compiled into the module, it would be downloaded again with
   every engine update.
5. **Where it stands.** TeXCraft's desktop builds compiled the archive in
   from 0.23.0. Since this review they ship it beside the app as above,
   which also made each program about 9.7 MB smaller (`texcraft` 118.6 to
   108.9 MB, `texcraft-cli` 69.8 to 60.0 MB, measured with `retex-data`
   2026.1.0). They ship 2026.3.0 today and move to
   2026.4.0 (§5.4).

## 7. Alternatives

- **Compiled in.** Keeps the app one file, but puts GPL and LGPL files
  inside the binary, which ADR 0004 rejects for language data, and a copy
  in each of TeXCraft's two programs. Rejected.
- **LPPL compiled in, GPL and LGPL beside.** ADR 0004 would allow LPPL
  embedded. Two mechanisms and two files gain nothing over one file
  beside the app.
- **Download-only, as ADR 0004 does for GPL language data.** The archive
  would come only when the user asks. That defeats its purpose: a first
  document offline. The reason ADR 0004 gives, that a user can replace a
  separate file, is met by a file beside the app.
- **Leave out the GPL and LGPL packages.** LuaLaTeX would lose its fonts.
  luaotfload is how LuaLaTeX loads every OpenType font, and fontspec and
  unicode-math depend on it.
- **No bundle; download at run time only.** A first document then needs a
  network and several minutes, and an offline machine without TeX Live
  can't typeset at all.
- **Add the identifiers to the allowlist.** That would allow GPL and LPPL
  code and assets in every app, which this RFC does not want.
- **A data repository of the suite's own** (like craft-fonts): `retex-data`
  already pins, locks, checks and documents the files. A copy would add a
  sync job and nothing else.

## 8. Open questions

- **Name and boundary.** Is "TeX Live data" the right name, and "unchanged
  files, read only by a TeX engine" the right boundary?

## 9. References

- retex-data 2026.4.0 (crates.io): `README.md`, `LICENSING.md`,
  `core.txt`, `core.lock`, and the archive's `MANIFEST.toml`.
- retex 2.15.1: `src/bundles.rs` (where retex looks for a bundle) and
  `Retex::bundle`.
- TeX Live's licensing: <https://tug.org/texlive/LICENSE.TL>.
- Karl Berry on the six files of hyphen-base, tex-live list, January 2027:
  <https://tug.org/pipermail/tex-live/2027-January/052906.html>.
- TeXCraft: `docs/ROADMAP.md` W14.
- craft-i18n [ADR 0004](https://github.com/storytold/craft-i18n/blob/main/docs/adr/0004-third-party-language-data.md)
  (licence classes of language data).
- [RFC-0011](0011-language-data-in-craft-i18n.md) (language data, the model
  for a data class), RFC-0027 (storytold/craft-contrib#41; the allowlist,
  now in [`standards/licences.md`](../standards/licences.md)),
  [`standards/clean-room.md`](../standards/clean-room.md) §1.4.
