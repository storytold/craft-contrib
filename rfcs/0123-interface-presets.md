# RFC-0123: Interface presets over the command registry

Related: storytold/soundcraft#2162 (shared egui UI layer), storytold/soundcraft#2080 (rebindable shortcuts), storytold/soundcraft#2164 (default keymap review), [RFC-0029](0029-other-companies-names.md) (descriptive names), [RFC-0052](0052-headless-reach.md) (headless reach).

## 1. Summary

A Craft app keeps one core: engine, commands, project file. How the interface looks and behaves on top of that core becomes data: key map, theme, panel layout, menu and button labels, and view habits. A named bundle of that data is an **interface preset**. Today's interface becomes the first preset, unchanged. Users pick a preset, mix layers from several presets ("keys from one, look from another"), and share preset files.

SoundCraft is the first app to adopt it. The shared pieces already exist in storytold/craft-libs, so other Craft apps can follow.

## 2. Motivation

1. SoundCraft serves two groups. Technical users (mixers, post-production, composers) want speed, their own muscle memory and dense screens. Artists and hobbyists want clear first steps, labelled controls and no dead ends. One fixed interface can't serve both.
2. Parity work copies one reference product's capabilities. Copying its look as well makes every interface change a parity argument. Defining parity by **capability** keeps the parity roadmap and lets the interface improve.
3. Users moving from other tools bring their habits. A preset can carry familiar keys and defaults without changing anyone else's.
4. Today some personal habits are saved in the project file: SoundCraft's `EditState` holds the tool, edit mode, grid, nudge, counters and zoom. Opening a colleague's session changes your habits. Some of these values also decide what a command does, so they can't all leave the project (§3.4).

## 3. Proposal

### 3.1 Parity of capability

The parity checklist (`cargo xtask parity`) counts what the app can do, through any command path. It doesn't require a reference product's menu layout, labels or default keys. A roadmap line reads "capability parity, with today's interface as the first preset".

### 3.2 Layers

| Layer | Holds | Stored in | Shared piece |
|---|---|---|---|
| Core | audio, MIDI, routing, editing, commands | engine | — |
| Project | music and mix, and every value an edit depends on (§3.4) | project file | `scraft-format` |
| Keys | shortcuts, mouse modifiers, tool keys | user settings | `craft_keymap::Profiles` |
| Look | theme, density, font size, contrast | user settings, for this app only unless the user chooses all apps (§3.5) | `craft-theme-store` |
| Layout | panels, windows, toolbar, menus | user settings | `craft_behavior::dock::WorkspaceSet` |
| Words | menu and button labels, never command ids | user settings | a label set in craft-libs, keyed by command id and arguments (§3.3.3) |
| Habits | view habits such as zoom, rulers and the sub counter, and starting values for new projects (§3.4) | user settings | app settings |

A preset is one file holding any of the five user layers. A layer it leaves out keeps the user's current choice.

### 3.3 Rules

1. **The first preset is today's interface, complete.** It is generated from both registries: the engine commands (default menu path and shortcut) and the app's UI commands with their menu overrides. In SoundCraft the second is `UI_COMMANDS`, which holds Window › Transport and Cmd+1. A test compares the menus and shortcuts the preset produces with the ones the app has without presets, and fails on any difference.
2. **Presets are data.** A preset adds no command, no code path and no feature. A command that a preset leaves out of its menus stays reachable wherever it is reachable today:
   - in the desktop app, search finds engine commands and UI commands alike;
   - the CLI, the MCP server and agents reach engine commands. Hiding a UI command in a preset neither adds nor removes a headless command: what is desktop-only stays desktop-only ([RFC-0052](0052-headless-reach.md)).
3. **A menu row carries its command and its arguments.** Both are stored apart from the words shown and from the row's place. Renaming or moving a row never changes what it does, and no argument is read from a label. SoundCraft's six Clip › Rating rows all run `clip.rating` and take the rating from the row's text today, so they have to change first. The test renames the `5` row to "Favorite", moves it, runs it, and expects rating 5.
4. **Names are descriptive** ([RFC-0029](0029-other-companies-names.md)): "Classic post-production", "Loop and clip". Other products appear only in factual compatibility notes in help text.
5. **Defaults change only for a real functional or technical gain**, argued in the PR that changes them. The first preset never changes to suit another.

### 3.4 What stays in the project

1. **The same project and the same command give the same edit, on any machine and for any user.** A preset or a user setting never changes the result of a command, run from the app, the CLI or an agent.
2. So a value that any command reads to work out an edit stays in the project file. In SoundCraft's `EditState` that is the edit mode, grid, nudge, the options that say what an edit, a selection or the playhead takes along, and the pre- and post-roll.
3. Two values look like view habits and are not, in today's code:
   - **Main counter:** a position given as text without a format is read in the main counter's format first, and the grid and nudge can follow it.
   - **Tool:** repeating a selection refuses MIDI tracks while the Grabber is active.

   They stay in the project as long as a command reads them. Either can move later, once no command does: for example when a position without a format has one fixed meaning.
4. A value that no command reads to work out an edit is a view habit, and moves to user settings: zoom, scroll position, the rulers shown, the sub counter and the grid lines. Old projects still open. The view habits saved in one are used for that project until the user changes them, and don't overwrite the user's settings.
5. A preset or a user's preferences may give **starting values** for the values of §3.4.2 and §3.4.3. They are written into a project when it is created in the app. They never change a project that exists, and a project created by the CLI or an agent gets the app's fixed defaults unless the command says otherwise.
6. The PR that moves a value lists the commands that read it. A test opens one project under two different user settings, runs the same commands and compares the results.

### 3.5 Look

1. Choosing a preset changes the look of that app only. Applying it to every Craft app is a separate choice the user makes. `craft-theme-store` already keeps both scopes.
2. **A preset never overrides an accessibility value the user has set:** contrast, text size, reduced motion and the like. A preset may suggest one only where the user has set none, and going back to another preset takes the suggestion away again.

### 3.6 Shared preset files

An imported preset is untrusted input.

1. The file's size, the number of its entries and the length of each text are limited, and checked before the file is applied. A file over a limit is refused whole, with the reason.
2. It holds data only: no scripts, no paths to read and no addresses to load.
3. An unknown command id, or arguments the command doesn't accept, is skipped and named in a notice. The rest still applies.
4. Shortcut conflicts, with the user's own shortcuts or inside the file, are shown before anything is applied. The user's own shortcut wins unless they choose otherwise.
5. Applying a preset can be undone in one step, back to the settings before it.

### 3.7 Adoption order (SoundCraft)

1. One input path: menus and shortcuts through the shared `craft_menu` and `craft_keymap` (storytold/soundcraft#2162 phases 2a and 2b), with each menu row carrying its arguments (§3.3.3).
2. Rebindable shortcuts with search and conflict display (storytold/soundcraft#2080), on a shared keymap editor in craft-libs.
3. Theme tokens and the shared Appearance page.
4. Named layouts with `WorkspaceSet`. Its `WorkspaceKeeps` flags (shortcuts, menus, toolbar) need theme, words and habits flags; the type is `#[non_exhaustive]` with serde defaults, so the change is additive.
5. The `EditState` split of §3.4, with a project format step if an older reader would lose something.
6. Preset files, a first-launch picker, and import and export.

Each step is useful alone and ships as its own small PRs, after the alpha gate where it touches gated files.

## 4. Alternatives

1. **Keep one interface, improve it in place.** Cheaper, but every default change becomes a fight between the two groups.
2. **Separate "simple" and "pro" modes.** Two code paths to test, and users outgrow the simple one. Presets keep one code path.
3. **Themes only.** Look is the smallest part; keys, layout and habits matter more to people switching tools.

## 5. Costs and risks

1. Each preset adds tests and help text. Ship two good ones before a third.
2. A preset can't supply a missing feature. The first-launch text says so.
3. The `EditState` split needs a craft-libs change, perhaps a format step, and a test that old projects open. It moves fewer values than it first seems (§3.4.3).
4. Open UI PRs touch the same files. Keep each PR to one component.

## 6. Questions

Settled in review:

1. "Capability parity, with today's interface as the first preset" is the roadmap line.
2. View habits move to user settings. Values that affect an edit stay in the project (§3.4).
3. Today's interface comes first. The second preset is chosen later.
4. Labels are a separate label set in craft-libs, independent of translations, so languages aren't multiplied by presets. A label set gives its own words per language, and falls back to the normal translation.
5. Two measures sit next to `cargo xtask parity`: the time to a first recording, and how many commands are reachable without any menu (search, CLI, agents).

Still open: the limits of §3.6.1, set in the PR that adds import.

Written with Claude Code (AI) on behalf of @MintTee.
