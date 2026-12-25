# RFC-0157: One Linux touchpad scroll speed for the Craft suite

## 1. Problem

1. Linux reports touchpad motion as point deltas and a mouse wheel as lines or discrete steps. An app that consumes point deltas 1:1 scrolls far slower than the platform's own gesture feels; reported for the whole suite (figcraft#3218, pdfcraft#1904, wordcraft#6146).
2. The suite solves this three different ways today: pdfcraft and wordcraft scale globally through craft-ui's `RootEnv::wheel_speed` → `scale_wheel`; figcraft#3970 adds a canvas-local gain with its own device classifier; the rest of the suite consumes raw deltas and stays slow.
3. Three apps have invented the same mouse-versus-touchpad classification independently: figcraft's `WheelInput`, vectorcraft's `quick_pen_wheel`, and each app's `is_mouse_wheel` guess. The identity exists inside the winit fork's Wayland backend — it shapes the touch phase (W13, storytold/winit `5506b1a9`) — but never reaches the app.

## 2. Current state (measured 2026-12-25, working trees of the suite)

1. wordcraft: gain 4.0, global `scale_wheel`, user preference `ui.touchpadScrollSpeed` (slow/normal/fast).
2. pdfcraft: gain 3.0, same mechanism, follows the one scroll-speed preference.
3. figcraft (PR #3970): gain 4.0 on the canvas only, own classifier with separate smoothing states, no preference.
4. vectorcraft: own classifier in `quick_pen_wheel`, for the radial pen menu's steps, not scroll speed.
5. fontcraft: `WheelSpeed` used for a local list-hover factor only.
6. designcraft, effectcraft, soundcraft, gridcraft, deckcraft, filmcraft, lightcraft, cadcraft, materialcraft, texturecraft, stencilcraft, photocraft: raw `smooth_scroll_delta` or the default `WheelSpeed` 1.0 — the slow scroll of figcraft#3218 is open in all of them.
7. `scale_wheel` (craft-ui, `runtime/egui/input.rs`) runs in the input hook on raw events, before egui's smoothing, so every craft-ui app inherits whatever `RootEnv.wheel` carries — including apps whose canvas reads `smooth_scroll_delta` directly.
8. Every winit rev pinned in the suite already carries the W13 wheel-phase policy, but egui is pinned at ten or more different revs, winit at four, and craft-anything vendors both by path and inherits no fork fix at all.

## 3. Decisions this RFC asks for

1. **Scope.** Global — the `scale_wheel` path, one gesture one distance on every surface, the pdfcraft and wordcraft model — or canvas-only, figcraft#3970's model. Global is cheaper and internally consistent once the identity is exact; canvas-only needs a per-app splitter and preserves the current panel feel.
2. **Default factor.** One suite default — pdfcraft 3.0, wordcraft and figcraft 4.0, with one Plasma tester calling 4.0 "somewhat too fast" — exposed as a preference in every app; wordcraft's `ScrollSpeed` slow/normal/fast is the proven shape. The preference replaces per-app constants.
3. **Sourceless compositors.** A compositor that sends no `wl_pointer.axis_source` makes a pixel-only wheel and a finger gesture indistinguishable. The conservative answer — no gain for `Unknown` — keeps wheels correct and leaves the slow scroll open there; figcraft's current policy counts their `Start`…`Move` stream as finger, which accelerates touchpads and over-accelerates such wheels. The policy cannot satisfy both and should be picked once, suite-wide.

## 4. Proposal

1. **winit fork:** carry `wl_pointer.axis_source` on the wheel event (W13 already consumes it for the phase), with the §3.3 answer for compositors that omit it.
2. **egui-winit fork:** map the Linux sources to `MouseWheelSource` — `Wheel` and `WheelTilt` to `Wheel`, `Finger` to `Trackpad` — extending the existing macOS branch; egui's own trackpad-aware timeouts then work on Linux too.
3. **craft-libs:** make `scale_wheel` device-aware, so the point gain applies only to finger-driven events, and lift wordcraft's `ScrollSpeed` into ui-contract's values so every app shares the shape.
4. **Apps:** set `RootEnv::wheel_speed` from the preference and add the preference row and command, on wordcraft's pattern. figcraft's `WheelInput` and vectorcraft's `quick_pen_wheel` classifier retire once the identity arrives.
5. **Rev discipline:** one shared pin list for the egui and winit fork revs, bumped together; craft-anything un-vendors, or the exception is recorded.

## 5. Non-goals

1. No gain in egui-core `InputOptions`: it would change every `ScrollArea` of every app at once, with no per-app scope, and grows the fork divergence.
2. X11 stays as it is: the X11 backend reports only `LineDelta`, no phases, no identity; the slow scroll remains open there.

## 6. Sequencing

1. The winit fork with tests (the W13 pattern, `tests/pointer_patches.rs`), then a rev bump in all apps.
2. The egui-winit mapping, then a rev bump.
3. craft-libs: `scale_wheel` and `ScrollSpeed`. Behaviour-affecting for wordcraft and pdfcraft pixel-only wheels, which lose an accidental gain, so each app verifies.
4. Per-app adoption. figcraft lands #3970 first and migrates after; designcraft is the most exposed sibling — the same canvas code, no gain, no PR of its own.

## 7. Open questions

1. Who owns reviewing the winit-fork API addition, and at what cadence do the suite's rev pins move?
2. One suite default factor, or per-app defaults under one shared preference shape?
