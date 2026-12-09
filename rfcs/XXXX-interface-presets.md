# RFC-XXXX: Interface presets over the command registry

Related: storytold/soundcraft#2162 (shared egui UI layer), storytold/soundcraft#2080 (rebindable shortcuts), storytold/soundcraft#2164 (default keymap review), [RFC-0029](0029-other-companies-names.md) (descriptive names), [RFC-0052](0052-headless-reach.md) (headless reach).

## 1. Summary

A Craft app keeps one core: engine, commands, project file. How the interface looks and behaves on top of that core becomes data: key map, theme, panel layout, menu and button labels, and editing defaults. A named bundle of that data is an **interface preset**. Today's interface becomes the first preset, unchanged. Users pick a preset, mix layers from several presets ("keys from one, look from another"), and share preset files.

SoundCraft is the first app to adopt it. The shared pieces already exist in storytold/craft-libs, so other Craft apps can follow.

## 2. Motivation

1. SoundCraft serves two groups. Technical users (mixers, post-production, composers) want speed, their own muscle memory and dense screens. Artists and hobbyists want clear first steps, labelled controls and no dead ends. One fixed interface can't serve both.
2. Parity work copies one reference product's capabilities. Copying its look as well makes every interface change a parity argument. Defining parity by **capability** keeps the parity roadmap and lets the interface improve.
3. Users moving from other tools bring their habits. A preset can carry familiar keys and defaults without changing anyone else's.
4. Today some personal habits are saved in the project file: SoundCraft's `EditState` holds the tool, edit mode, grid, nudge, counters and zoom. Opening a colleague's session changes your habits.

## 3. Proposal

### 3.1 Parity of capability

The parity checklist (`cargo xtask parity`) counts what the app can do, through any command path. It doesn't require a reference product's menu layout, labels or default keys. A roadmap line reads "capability parity, with today's interface as the first preset".

### 3.2 Layers

| Layer | Holds | Stored in | Shared piece |
|---|---|---|---|
| Core | audio, MIDI, routing, editing, commands | engine | — |
| Project | music and mix | project file | `scraft-format` |
| Keys | shortcuts, mouse modifiers, tool keys | user settings | `craft_keymap::Profiles` |
| Look | theme, density, font size, contrast | user settings (suite-wide) | `craft-theme-store` |
| Layout | panels, windows, toolbar, menus | user settings | `craft_behavior::dock::WorkspaceSet` |
| Words | menu and button labels, never command ids | user settings | i18n variant or label set (open question 4) |
| Habits | tool, edit mode, grid, counters, zoom | user settings | settings plus `EditState` defaults |

A preset is one file holding any of the five user layers. A layer it leaves out keeps the user's current choice.

### 3.3 Rules

1. **The command registry stays the source.** Each engine command keeps its default menu path and shortcut. The first preset is generated from them, so it can't drift.
2. **Presets are data.** A preset adds no command, no code path and no feature. A command missing from a preset's menus stays reachable from search, the CLI and agents (RFC-0052).
3. **Personal habits leave the project file.** The project keeps selection and playhead; habits become preference defaults applied when a project opens. Old projects still open: their saved habits are read once, as a fallback.
4. **Names are descriptive** (RFC-0029): "Classic post-production", "Loop and clip". Other products appear only in factual compatibility notes in help text.
5. **Defaults change only for a real functional or technical gain**, argued in the PR that changes them. The first preset never changes to suit another.

### 3.4 Adoption order (SoundCraft)

1. One input path: menus and shortcuts through the shared `craft_menu` and `craft_keymap` (storytold/soundcraft#2162 phases 2a and 2b).
2. Rebindable shortcuts with search and conflict display (storytold/soundcraft#2080), on a shared keymap editor in craft-libs.
3. Theme tokens and the shared Appearance page.
4. Named layouts with `WorkspaceSet`. Its `WorkspaceKeeps` flags (shortcuts, menus, toolbar) need theme, words and habits flags; the type is `#[non_exhaustive]` with serde defaults, so the change is additive.
5. The `EditState` split, with a project format step.
6. Preset files, a first-launch picker, and import and export.

Each step is useful alone and ships as its own small PRs, after the alpha gate where it touches gated files.

## 4. Alternatives

1. **Keep one interface, improve it in place.** Cheaper, but every default change becomes a fight between the two groups.
2. **Separate "simple" and "pro" modes.** Two code paths to test, and users outgrow the simple one. Presets keep one code path.
3. **Themes only.** Look is the smallest part; keys, layout and habits matter more to people switching tools.

## 5. Costs and risks

1. Each preset adds tests and help text. Ship two good ones before a third.
2. A preset can't supply a missing feature. The first-launch text says so.
3. The `EditState` split needs a craft-libs change and a format step, with a test that old projects open.
4. Open UI PRs touch the same files. Keep each PR to one component.

## 6. Open questions

1. Is "capability parity, with today's interface as the first preset" acceptable as a roadmap line?
2. May menus, shortcuts and editing habits move out of the engine `cmd!` defaults and the project file into user profiles, with `cmd!` keeping the defaults?
3. Which two presets come first, and under what descriptive names?
4. Labels: an i18n variant, or a separate label set in craft-libs?
5. Which progress measures should sit next to `cargo xtask parity` (time to first recording, greyed-out controls, layout at 1280×720)?

Written with Claude Code (AI) on behalf of @MintTee.
