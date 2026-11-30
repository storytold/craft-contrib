# RFC-NNNN: Optional desktop panel compatibility for PhotoCraft

## Summary

Permit PhotoCraft to expose an opt-in dock and document API for separately
installed, isolated panel providers. PluginCraft would use it to display
compatible user-supplied HTML/JavaScript `.ccx` panels inside an official
PhotoCraft build. PhotoCraft would keep its Rust and egui editor.

## Affected apps

PhotoCraft desktop. The proposed exception applies only to PhotoCraft's
decision to defer third-party web-runtime plug-in formats. The shared Rust
standard and the PhotoCraft web build keep their current scope.

## Motivation

People who already have a desktop panel want to work on the active layer
inside PhotoCraft without manually exporting and importing images. One
example is Filter Archive, which ships its interactive panel in a `.ccx`
package and handles sign-in in that panel.

[PluginCraft][plugincraft] is an independent open-source project. A local
macOS prototype built from PhotoCraft source displayed the original Filter
Archive sign-in in a resizable dock. A separate test verified an exact RGBA
round trip with a synthetic CCX in PluginCraft's standalone HTML runtime.
Licensed effects and the external-provider boundary still need verification.

[PhotoCraft PR #6733][panels] implements host-rendered WebAssembly panels
tracked in [#219][automation]. [#11842][custom-ui] also describes docking
and richer native panel UI. That model serves plug-ins that supply a widget
tree. Existing HTML packages supply executable UI and depend on a runtime
that understands the package and the APIs it calls. The
[PhotoCraft roadmap][roadmap] calls for an owner decision on that work.

## Proposed decision

The use of a separate desktop process follows the architectural precedent in
[RFC-0031](0031-hardware-video-helper.md). This proposal adds a registration
and permission model for third-party providers.

1. PhotoCraft may define a desktop API for a user to register and authorize
   a separately installed panel provider. Launch that registered executable
   only when the user selects the provider and package. Check the registered
   executable's identity at launch. Provider approval and package permission
   grants are separate.
2. PhotoCraft owns the dock, sizing, focus and close controls. A dedicated
   process runs the provider and renders the package. The official editor
   stays in Rust and egui without a JavaScript engine or WebView dependency.
   An OS sandbox must enforce the package's access. A separate process
   alone does not provide that isolation.
3. The provider receives explicit grants for the selected document and
   layer. The initial document operations are reading scoped pixels and
   submitting one undoable write. PhotoCraft validates the document
   revision, layer identity and pixel bounds before applying results.
   Package networking requires a separate grant for declared destinations.
4. Limit the protocol to bounded frames, focused panel input and typed
   requests. PhotoCraft must recover from a provider exit or timeout with
   the document intact. Choose the transport, rendering surface and
   accessibility contract in a follow-up design review.

This decision would authorize implementation work in PhotoCraft. The
provider and its compatibility code would live in PluginCraft. The initial
scope covers HTML panels and excludes native add-ons and other plug-in
formats. Users supply their own packages and use the vendor's normal
licensing flow.

## First implementation milestone

Start with a synthetic CCX fixture and one supported desktop platform.
Install a provider into a build of upstream PhotoCraft, then open the fixture
in a dock beside the canvas. Verify resize and collapse, keyboard focus,
pixel read and write, a single undo step, and recovery when the provider
exits during a write. Verify that a stale layer or a denied permission leaves
the document untouched. Measure editor responsiveness while the panel is
idle and during resize before proposing release support.

## Alternatives

- Require a native WebAssembly port for each plug-in. That works for authors
  who can ship a host-rendered UI and maintain a separate implementation.
- Use the current local control protocol with a companion window. This can
  keep image exchange automatic. The panel stays in a separate application.
- Embed a compatibility runtime in PhotoCraft. That places the runtime and
  its platform dependencies in the official editor process.

[automation]: https://github.com/storytold/photocraft/issues/219
[custom-ui]: https://github.com/storytold/photocraft/issues/11842
[panels]: https://github.com/storytold/photocraft/pull/6733
[plugincraft]: https://github.com/jawaddepp/PluginCraft
[roadmap]: https://github.com/storytold/photocraft/blob/main/docs/roadmap.md
