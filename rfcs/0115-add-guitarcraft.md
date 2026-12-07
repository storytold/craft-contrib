# RFC-0115: Add GuitarCRAFT to the Craft apps

Affects: adds one app; no change for the existing apps or shared libraries.

## 1. Problem

1. The Craft apps have no music-notation app. Musicians who want to write and play guitar tablature have no Craft tool.
2. GuitarCRAFT is an open-source (MIT) guitar tablature and score editor and player for Android and Windows desktop: <https://github.com/walterfr/GuitarCraft>. It already follows most Craft standards, but it is written in Kotlin, and app-agents.md §11 says apps SHOULD be Rust only.
3. This RFC asks whether GuitarCRAFT can join as an **exception to §11**. It lists which standards it follows now, which it cannot follow, and what would close each gap.

## 2. What the app does

1. Opens `.gp3`, `.gp4`, `.gp5`, `.gpx`, `.gp`, MusicXML (`.musicxml`, `.xml`, `.mxl`) and its own `.json` tabs. Saves `.gp` and MusicXML, and exports MIDI, PDF, SVG, PNG, ASCII text tab and WAV.
2. Edits tabs from the keyboard and the mouse or touch: notes, durations, effects, bends, lyrics, tunings, bar widths, piano grand staff, an automatic fingering optimizer, and undo and redo.
3. Plays scores with a 960-PPQ sequencer: an SF2 SoundFont on desktop, a built-in plucked-string synthesizer on Android, and per-track EQ, overdrive and reverb.
4. Includes a tuner, a metronome, a fretboard, a piano keyboard and a drum pad.

## 3. Why the family

1. It would be the first Craft app for musicians.
2. It already works the Craft way on clean room: formats are implemented from public specifications, never from another implementation's source and never from the commercial app's binary. Notation uses the SMuFL Bravura font (OFL-1.1).
3. Its [`AGENTS.md`](https://github.com/walterfr/GuitarCraft/blob/main/AGENTS.md) §9 adopts the parts of the standards that fit a Kotlin project: instructions as data, one change per pull request, honesty in the UI, naming (RFC-0029), accessibility goals, licences and tests.

## 4. Standards: where GuitarCRAFT stands

| Standard | Status | Note |
| --- | --- | --- |
| app-agents.md §11, Rust only | **Not met** | Kotlin Multiplatform + Compose Multiplatform. A Rust port is not planned (§5). |
| egui / AccessKit UI, `egui_kittest` tests | **Not met** | The UI is Compose: semantics instead of AccessKit, and Compose UI tests (`runComposeUiTest`) instead of kittest. |
| §9–10, shared code in `craft-libs` | **Not met** | Parsers are pure Kotlin. Nothing is shared with the Rust apps. |
| §16, translations | Partly met | All UI text goes through `tr()` with English keys and a pt-BR table ([translations.md](https://github.com/walterfr/GuitarCraft/blob/main/docs/translations.md)). Not wired to craft-i18n. |
| §18, `<app>-cli mcp` automation roots | Met | `guitarcraft-cli mcp --automation-read-root R --automation-write-root W` refuses to start without both roots and refuses paths outside them ([automation.md](https://github.com/walterfr/GuitarCraft/blob/main/docs/automation.md)). |
| naming.md / RFC-0029 | Met for current labels | Borrowed names were renamed ([feature-names.md](https://github.com/walterfr/GuitarCraft/blob/main/docs/feature-names.md)). File-format names stay as compatibility names. The rule 4 register search has not been run yet. |
| clean-room.md, code | Met | Specifications only. The commercial binary is never inspected. |
| clean-room.md, fixtures and assets | Met | Test files are generated in code. The bundled sample is our own arrangement of a public-domain tune. Every asset is in [`ATTRIBUTION.md`](https://github.com/walterfr/GuitarCraft/blob/main/ATTRIBUTION.md). Older commits still contain third-party song files that were removed from the tree. |
| licences.md | Met | Dependencies are Apache-2.0 (Kotlin, Compose, AndroidX) and the font is OFL-1.1, all on the allowlist. |
| accessibility.md (goals) | Partly met | Keyboard paths, labels and contrast are followed. There is no screen-reader audit on Android TalkBack or Windows Narrator yet. |
| testing.md, pull-requests.md | Met in spirit | Tests guard behaviour, and the full gate runs before every push. |

## 5. Proposal: the exception

1. **Language and UI toolkit.** GuitarCRAFT stays Kotlin + Compose Multiplatform, because Android is a first-class target and a rewrite would stop feature work for a long time. Standards that name egui, AccessKit or kittest are met with their Compose equivalents and the same intent (§4).
2. **Shared libraries.** GuitarCRAFT depends on no Craft crate, and no Craft app depends on it. If a Rust app later needs `.gp` or MusicXML parsing, the Kotlin readers can serve as a reference written by the same project. Because they are the project's own code, this does not break clean-room.md §5.
3. **Everything else applies as written**: naming, clean room, licences, honesty, the pull-request rules and the decision process.

## 6. If accepted

1. Done before this proposal: generated fixtures, our own sample, `ATTRIBUTION.md`, the translation layer, the automation entry point and the feature-name record.
2. Still open: the trademark register search on feature names, and a screen-reader audit.
3. Repository location: move it to `storytold/guitarcraft`, or keep it at `walterfr/GuitarCraft` and list it as a member. The app's maintainer joins `craft-app-team`.
4. Translations: connect the English-keyed table to craft-i18n if maintainers want a non-Rust app to use it.

## 7. Alternatives

1. **Do not add it.** GuitarCRAFT stays independent and keeps following the standards it already adopted. Nothing changes for the family.
2. **"Related project" listing only.** It is linked from craft-contrib without being a member: no exception to §11, and no maintainer obligations.
3. **Rust rewrite.** This meets §11 fully, but it is the costliest option and puts the Android app at risk.

## 8. Open questions

1. Is a non-Rust member acceptable at all, or does §7.2 (related project) fit the family better?
2. Should the app move under the storytold organization?
3. Which Compose-based checks count as equal to the egui/AccessKit accessibility requirements?
