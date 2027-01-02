# RFC-0125: A reviewed `unsafe` module for the Windows clipboard, in craft-libs

(Draft. The number is the pull request's number: `rfcs/NNNN-windows-clipboard-unsafe.md`.)

## 1. Where it comes from

1.1 Spreadsheet programs and drawing programs put a copied range or object on the Windows clipboard in several formats at once: text, a bitmap, and a vector picture as an Enhanced Metafile (`CF_ENHMETAFILE`). A drawing application that pastes only text and bitmaps turns the vector picture into pixels.

1.2 CADCRAFT already shows an Enhanced Metafile inside an embedded object (OLE2FRAME), sharp at any zoom, and pastes a bitmap from the clipboard as such an object. The one step it cannot take is reading the metafile from the clipboard.

1.3 On Windows the metafile is not bytes in memory but a GDI handle. Its bytes come from `GetEnhMetaFileBits`, a call that needs `unsafe`. The crate the clipboard path already uses (`arboard`, through `clipboard-win`) reads text and bitmaps and has no safe way to read this format.

1.4 `AGENTS.md` (rule 13) allows `unsafe` only in modules that "This repository" names, and no Craft repository names one for the clipboard. An agent or a contributor therefore cannot add the call, and a change to that rule is an RFC (rule 2).

1.5 Reading a clipboard format is not specific to one app: any Craft app that pastes a picture from a spreadsheet needs the same call. `AGENTS.md` rule 9 sends reusable code to `storytold/craft-libs`, and RFC-0137 (`storytold/craft-contrib#137`, merged on 20 December) does the same for scanners: one bounded crate there, with every app keeping `unsafe_code = "forbid"`. A module named in each app would put the same `unsafe` code in several repositories, each reviewed and fixed separately.

## 2. Decision

2.1 `storytold/craft-libs` MAY name one bounded Windows-only module (a crate, or a module of one) for Windows clipboard formats that no safe crate offers, in its `## This repository` section of `AGENTS.md`, and allow `unsafe` there with `allow(unsafe_code)` only on the functions that make the Win32 calls. No app names a module of its own for this.

2.2 The module is bounded:

- 2.2.1 It is compiled only for Windows (`cfg(windows)`), and has a safe function as its only public interface: given the format and a size limit, it returns the bytes of the format, or `None`.
- 2.2.2 Each `unsafe` block carries a `// SAFETY:` comment saying why the handle is valid and when it is released (the clipboard is open, the handle comes from it, the copy is made before it closes).
- 2.2.3 It uses a maintained binding crate (`windows-sys` or `windows`, licence MIT or Apache-2.0, on the allowlist), and no hand-written declarations.
- 2.2.4 The size of what it copies is checked before the allocation, against the limit the caller passes (CADCRAFT passes the limit its metafile reader has: 64 MB). A larger object gives `None`.
- 2.2.5 It has no other `unsafe` use and no `extern` block of its own.

2.3 This RFC grants no `unsafe` permission outside the module of 2.1. It does not change an exception that was reviewed and merged separately (such as the scanning module of RFC-0137). Every other crate of `storytold/craft-libs`, and every Craft app without such an exception, keeps `unsafe_code = "forbid"`.

2.4 A test in `storytold/craft-libs` reads a metafile written to the clipboard by the same test (Windows only) and checks that the bytes round-trip, that an empty clipboard and a format that is absent both give `None`, and that an object over the limit gives `None`.

## 3. What this asks of each repository

3.1 Apps that do not read Windows clipboard formats ask for nothing, and the rule stays as it is for them.

3.2 `storytold/craft-libs` adds the module in a separate pull request after this RFC merges, and names it in `## This repository` of its `AGENTS.md`.

3.3 CADCRAFT (and any other app that needs the format) uses it through a normal `craft-libs` `rev` update (`AGENTS.md` rule 10), keeps `unsafe_code = "forbid"` across its whole workspace, and then pastes a vector picture from a spreadsheet as an embedded object. CADCRAFT adds no `unsafe` module and changes nothing in its `AGENTS.md`.

## 4. Not in this RFC

4.1 `unsafe` for anything else (printing, window handles, file access).

4.2 Reading the proprietary clipboard formats of another drawing program: that stays under the clean-room standard.

4.3 Running another program (for example PowerShell) to read the clipboard.

4.4 An `unsafe` module inside an app.

## 5. Alternatives considered

5.1 Keep pasting the bitmap only. It works today; the picture is pixels at screen resolution and does not stay sharp when the drawing is zoomed or plotted.

5.2 Run PowerShell to save the metafile to a file. No `unsafe`, but it starts an external process at every paste, takes about 300 ms and depends on what is installed.

5.3 Ask `arboard` or `clipboard-win` to read the format. That is the better place for the call, and the module in 2.1 can be replaced the day one of them offers it, without changing its safe interface.

5.4 Name a module in each app (the first version of this RFC). The same `unsafe` code could end up in several repositories, each reviewed and fixed separately, which `AGENTS.md` rule 9 is meant to prevent.

## 6. References

- `AGENTS.md` rules 2, 9, 10, 13, 23.
- RFC-0137 (`storytold/craft-contrib#137`, merged): the same shape for Windows scanning.
- CADCRAFT pull requests: an OLE2FRAME shows its bitmap; an OLE2FRAME shows its Enhanced Metafile; paste a clipboard picture as an embedded object.
