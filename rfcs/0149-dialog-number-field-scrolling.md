# RFC-0149: Prevent accidental edits when scrolling over numeric dialog fields

## 1. Problem

1. In [WordCraft #11675](https://github.com/storytold/wordcraft/issues/11675), a user clicked Size in the Font dialog and then scrolled to see more of the page. The field kept focus and the gesture changed the font size. In a regression test, one ordinary wheel turn changed 12 pt to 13 pt. The user could easily accept the dialog without noticing the edit.
2. The same risk applies to character spacing and paragraph indents. Those values usually change in regular steps. Font sizes often come from a list of presets with uneven gaps. Both controls need to let people scroll safely.

## 2. Scope

1. This proposal covers editable numeric fields and editable numeric combo boxes in dialogs across all Craft apps. It applies to mouse wheels and trackpads.
2. Sliders, canvas navigation and zoom, ribbon and toolbar controls, and fields outside dialogs are out of scope. A slider paired with a numeric field keeps its own behavior. The field follows §3.

## 3. Interaction

1. **Scrolling never edits a value.** Focus, pointer position, keyboard modifiers and trackpad momentum must not turn scrolling into an edit. This includes Option or Alt plus scroll. Preserve existing system shortcuts.
2. **Keep scrolling inside the dialog.** With a list closed, allow the surrounding area of the dialog to scroll. At its limit, or when there is nowhere to scroll, leave the value alone. A modal dialog must keep scroll, click and keyboard input from reaching the document behind it.
3. **Ordinary numeric fields.** Allow direct entry and show up and down buttons beside the value. Clicking a button or pressing the corresponding arrow key changes the value by one normal step. Preserve the field’s units, limits and accessible increment and decrement actions.
4. **Editable lists of presets.** Where common choices have uneven intervals, such as font sizes, offer a dropdown and accept valid typed values between presets. Up and Down navigate presets. Scrolling an open list moves the list without selecting or applying a value. Only an explicit choice or confirmation commits a value.
5. **Accessibility and validation.** Provide a visible focus indicator and expose each control’s name, role, state and value as described in the [accessibility standard](../standards/accessibility.md). Preserve validation, disabled and read-only states, and the dialog’s OK and Cancel behavior.

## 4. Adoption and verification

1. Reuse the shared controls in craft-libs when adding or updating dialogs. Apply this behavior to the controls in §2 without changing unrelated wheel behavior.
2. With a mouse and a trackpad, scroll over a focused field and away from it. Try ordinary scrolling, scrolling with Option or Alt, and letting the trackpad coast. Check that neither the value nor the document behind a modal dialog changes, including at scroll limits.
3. Verify that the step buttons, keyboard and accessible actions adjust an ordinary field. For an editable list, check that scrolling leaves the selection unchanged and that a valid typed value between presets survives confirmation. Check Cancel for both controls.

## 5. Reference implementation and related work

1. [craft-libs #10244](https://github.com/storytold/craft-libs/pull/10244) uses the existing scroll policy and step buttons for the six numeric fields in WordCraft’s Paragraph dialog.
2. [WordCraft #11677](https://github.com/storytold/wordcraft/pull/11677) applies the same behavior to character spacing and the kerning threshold in Font and tests both dialogs. The app change depends on a separate craft-libs revision update.
3. [WordCraft #11685](https://github.com/storytold/wordcraft/issues/11685) tracks the editable Font Size list. [WordCraft #3519](https://github.com/storytold/wordcraft/issues/3519) and [#4269](https://github.com/storytold/wordcraft/issues/4269) track input reaching the document behind a modal dialog. The two reference PRs cover ordinary numeric fields only.
