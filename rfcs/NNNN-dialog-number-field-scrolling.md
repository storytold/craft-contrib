# RFC-NNNN: Prevent accidental edits when scrolling over numeric dialog fields

## 1. Problem

1. In [WordCraft #11675](https://github.com/storytold/wordcraft/issues/11675), a user clicked Size in the Font dialog and then scrolled to see more of the page. The field kept focus and the gesture changed the font size. In a regression test, one ordinary wheel turn changed 12 pt to 13 pt. The user could easily accept the dialog without noticing the edit.
2. People also use the wheel to adjust values quickly. A consistent way to signal that intent lets them keep the shortcut without having to remember which field last had focus.

## 2. Scope

1. This proposal covers editable numeric fields in dialogs across all Craft apps, including fields for measurements, percentages and counts. It applies to mouse wheels and trackpad scrolling.
2. Sliders, canvas navigation and zoom, ribbon and toolbar controls, and fields outside dialogs are out of scope. A slider paired with a numeric field keeps its own behavior. The field follows §3.

## 3. Interaction

1. **Plain scrolling moves the view.** A numeric field must leave ordinary scroll input available to the surrounding view, even when the field has keyboard focus and the pointer is over it. At a scroll limit or in a dialog with nowhere to scroll, the number must still stay unchanged.
2. **Provide visible and keyboard controls.** Show up and down buttons beside the value. Support direct entry, Up and Down keys, and accessible increment and decrement actions. Use the field’s existing step, units and limits. Keep the field’s accessible name, value and focus indication, following the [accessibility standard](../standards/accessibility.md).
3. **Offer a deliberate shortcut.** Hold Option on macOS or Alt on other platforms and scroll vertically over the focused field to adjust it. Require that modifier alone, keyboard focus and the pointer over the same editable field. Apply the normal step in the same direction as the corresponding arrow. Option or Alt selects the action and must not also reduce the step.
4. **Stop immediately.** Recheck those conditions for each event. Releasing the modifier, moving the pointer away or losing focus stops the adjustment, even during a gesture. Trackpad momentum must never change a value. Horizontal swipes and other modifier combinations must not trigger this shortcut.
5. **Respect the host and the dialog.** Preserve system shortcuts. If the platform intercepts the gesture, the buttons and keyboard controls remain available. Disabled and read-only fields cannot be adjusted. The dialog keeps its existing validation, apply and cancel behavior.

## 4. Adoption and verification

1. Apps should reuse the shared number field and step buttons in craft-libs. Adopt the behavior in new dialogs and when updating existing ones. Keep the policy scoped to the fields in §2 so unrelated controls retain their behavior.
2. Test a focused field in a scrollable dialog. A plain scroll should move the view while leaving the value unchanged. Repeat at the end of the view. Verify that hovering over a different field cannot edit either one.
3. With a mouse wheel and a trackpad, check that the modified gesture steps the focused field in both directions. Release the modifier mid-gesture, move away and allow the trackpad to coast. Check that each stops the edit. Also check typing, buttons, arrow keys, accessible actions, disabled fields and Cancel.

## 5. Reference implementation

1. [craft-libs #10244](https://github.com/storytold/craft-libs/pull/10244) introduces the opt-in `WheelScope::AltStep` policy and uses the shared step buttons for the six numeric fields in WordCraft’s Paragraph dialog.
2. [WordCraft #11677](https://github.com/storytold/wordcraft/pull/11677) applies the policy to the three numeric fields in Font and tests both dialogs with mouse wheel and trackpad events. The app change depends on WordCraft adopting a craft-libs revision that includes the shared change.
