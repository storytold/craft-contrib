# RFC-0086: Shared ACCESSIBILITY.md for Craft applications

Updates: [RFC-0014](0014-accessibility.md)

## Summary

Publish a shared user-facing accessibility statement in
`standards/app-accessibility.md` and copy it into root `ACCESSIBILITY.md` in
every public Craft repository that ships application builds, followed by a short
`## This application` section for repository-specific links and details.

GitHub recognizes `ACCESSIBILITY.md` as a community health file and surfaces it
in an **Accessibility** tab on the repository overview and in the **About**
sidebar. Keeping one canonical source in `craft-contrib`—following the same
shared-prefix and integrity-stamp model as [RFC-0072](0072-shared-agents-md.md)
(`standards/app-agents.md`)—gives users a predictable, plain-language home for
workarounds and barrier reporting without letting application copies drift apart, while
explicitly guarding against coding agents treating `ACCESSIBILITY.md` as a
mandate to overbuild or restyle controls.

## Motivation

[RFC-0014](0014-accessibility.md) and
[`standards/accessibility.md`](../standards/accessibility.md) establish
engineering and review guidance for contributors and coding agents, and each
repository's `AGENTS.md` summarizes them. However, a user who arrives at an
application repository after hitting a keyboard, screen-reader, magnifier, or
contrast barrier has no surfaced user-facing statement telling them:

- how the apps expose accessibility (`egui` + `AccessKit` on native desktop) and what is still early-alpha work in progress;
- known suite-wide gaps and practical workarounds (including `<app>-cli`
  headless workflows where available);
- how to report a barrier without disclosing a disability or recording
  screenshots, and what happens after filing.

GitHub now highlights `ACCESSIBILITY.md` directly on repository overview pages
([GitHub Blog announcement](https://github.blog/open-source/maintainers/accessibility-statements-now-have-a-home-on-github/)).
Inheriting a single organization-wide file from `storytold/.github` would also
attach an application accessibility statement to forks, test-corpus
repositories, fonts, and non-UI crates where it does not fit. Maintaining
independent hand-written files would drift as shared `AccessKit` and `craft-libs`
capabilities improve. A single reference document in `craft-contrib`, copied
into the application repositories with a small per-app tail, avoids both
problems.

At the same time, coding agents routinely read root markdown files when working
in a repository. Sweeping normative slogans or simplified WCAG checklists in a
root `ACCESSIBILITY.md` cause models to overbuild—for example, restyling a flat
button's decorative background when its resting state is already identifiable,
or bolting bespoke accessibility scaffolding onto unrelated pull requests.
The [non-text contrast guidance](https://www.w3.org/WAI/WCAG22/Understanding/non-text-contrast.html)
still applies to cues that identify a control or its state. `standards/app-accessibility.md` therefore uses
calm, descriptive user-facing language, omits duplicate engineering checklists,
and carries an explicit guardrail instructing coding agents to defer to
`AGENTS.md` and `standards/accessibility.md`, preserve shared theme tokens and
visual design, and solve actual user needs rather than naive rule readings.

## Proposal

1. **The shared reference document.** `standards/app-accessibility.md` in this
   repository holds the shared user-facing accessibility statement, ending with
   the `## This application` heading. It is a living document under
   [RFC-0013](0013-amending-rfcs.md) point 5: wording fixes and updates to
   factual status (such as newly resolved suite-wide barriers) are ordinary pull
   requests here; policy changes to our accessibility commitments or contributor
   rules require an RFC updating [RFC-0014](0014-accessibility.md) or this RFC.
2. **Agent anti-overbuilding guardrail.** `standards/app-accessibility.md` stays
   user-focused rather than repeating normative engineering checklists, and
   includes a dedicated `## Note for contributors and coding agents` section
   directing agents not to overbuild, restyle shared theme tokens to chase naive
   interpretations of standards, or widen unrelated pull requests.
3. **Scope.** Every public `storytold` Craft repository that publishes
   application builds carries a root `ACCESSIBILITY.md`. The initial rollout covers these 20
   repositories:
   `anicraft`, `artcraft`, `cadcraft`, `craft-anything`, `craft-launcher`, `deckcraft`,
   `designcraft`, `effectcraft`, `figcraft`, `filmcraft`, `gridcraft`,
   `lightcraft`, `materialcraft`, `pdfcraft`, `photocraft`, `soundcraft`, `stencilcraft`,
   `texturecraft`, `vectorcraft`, and `wordcraft`. New Craft applications added
   to the suite include `ACCESSIBILITY.md` when created. The shared desktop description applies to egui interfaces; apps with a
   different UI stack document the distinction in their local section. Web
   accessibility is a known limitation unless a verified app-specific adapter
   is documented. Retired apps and independently maintained community listings
   are outside this rollout.
4. **Repository file layout and integrity stamp.** Once this RFC merges, each
   application repository's root `ACCESSIBILITY.md` carries the normalized
   contents of `standards/app-accessibility.md` between HTML comment markers:

   ```markdown
   <!-- craft-accessibility:start source=<full merged commit SHA> sha256=<digest> -->
   ...normalized contents of standards/app-accessibility.md, ending with ## This application...
   <!-- craft-accessibility:end -->
   ```

   HTML comments are hidden when GitHub renders the **Accessibility** tab. Below
   `<!-- craft-accessibility:end -->`, each repository describes the application
   itself: published platforms, its `<app>-cli` headless binary (where shipped),
   app-specific known barriers if any, and direct links to open an issue, view
   open `accessibility` issues, and view pull requests labelled
   `needs screen reader test` in that repository.
5. **Validation and sync.** A follow-up pull request in
   `storytold/craft-common-actions` extends the existing `house-rules` generator
   and check (or adds a companion mode using the same normalization and commit
   ancestry check) to verify `craft-accessibility` blocks in repositories where
   `ACCESSIBILITY.md` is present: an edited block or unmerged revision fails,
   and an intact older revision warns when `standards/app-accessibility.md` has
   changed on `main`.
6. **Amendment to RFC-0014.** Updates [RFC-0014](0014-accessibility.md) point 10
   ("Where it lives") to add `standards/app-accessibility.md` here and root
   `ACCESSIBILITY.md` in application repositories alongside
   `standards/accessibility.md`.

## Rollout

1. Merge `standards/app-accessibility.md` and this RFC in `craft-contrib`.
2. Ensure every rollout repository has both GitHub labels: `accessibility`
   (description: “Barrier affecting people with disabilities”) and
   `needs screen reader test` (description: “Awaiting assistive-technology verification”).
   Create missing labels before merging application statements; preserve existing
   labels and do not change the non-blocking verification policy in RFC-0014.
3. Stamp the rollout pull requests across all 20 application repositories from the
   merged `craft-contrib` `main` commit SHA and mark them ready for review:
   - [storytold/anicraft#602](https://github.com/storytold/anicraft/pull/602)
   - [storytold/artcraft#3076](https://github.com/storytold/artcraft/pull/3076)
   - [storytold/cadcraft#3430](https://github.com/storytold/cadcraft/pull/3430)
   - [storytold/craft-anything#2377](https://github.com/storytold/craft-anything/pull/2377)
   - [storytold/craft-launcher#1598](https://github.com/storytold/craft-launcher/pull/1598)
   - [storytold/deckcraft#2344](https://github.com/storytold/deckcraft/pull/2344)
   - [storytold/designcraft#3197](https://github.com/storytold/designcraft/pull/3197)
   - [storytold/effectcraft#4140](https://github.com/storytold/effectcraft/pull/4140)
   - [storytold/figcraft#2588](https://github.com/storytold/figcraft/pull/2588)
   - [storytold/filmcraft#5213](https://github.com/storytold/filmcraft/pull/5213)
   - [storytold/gridcraft#4711](https://github.com/storytold/gridcraft/pull/4711)
   - [storytold/lightcraft#4707](https://github.com/storytold/lightcraft/pull/4707)
   - [storytold/materialcraft#315](https://github.com/storytold/materialcraft/pull/315)
   - [storytold/pdfcraft#8184](https://github.com/storytold/pdfcraft/pull/8184)
   - [storytold/photocraft#16614](https://github.com/storytold/photocraft/pull/16614)
   - [storytold/soundcraft#1731](https://github.com/storytold/soundcraft/pull/1731)
   - [storytold/stencilcraft#251](https://github.com/storytold/stencilcraft/pull/251)
   - [storytold/texturecraft#793](https://github.com/storytold/texturecraft/pull/793)
   - [storytold/vectorcraft#9208](https://github.com/storytold/vectorcraft/pull/9208)
   - [storytold/wordcraft#7710](https://github.com/storytold/wordcraft/pull/7710)
4. Add `craft-accessibility` block generation and checking in
   `storytold/craft-common-actions`.

## Alternatives

- **Put `ACCESSIBILITY.md` in `storytold/.github` for org-wide inheritance.**
  One file to maintain, but GitHub would display an `egui` / `AccessKit`
  application accessibility tab on library forks (`egui`, `wgpu`, `winit`,
  `harfbuzz`), corpus repositories, and infrastructure tools, and per-app CLI or
  issue links could not appear in the page.
- **Maintain independent `ACCESSIBILITY.md` files per repository.** Suite-wide
  facts (`AccessKit` platform support, `craft-libs#437` limitations, triage and
  label practices) would quickly drift across application repositories.
- **Put only a one-line redirect stub in each repository.** People reading an
  accessibility statement have often just hit a barrier; forcing an extra jump
  to another repository before showing workarounds or how to report the issue
  undercuts the purpose of surfacing `ACCESSIBILITY.md` on the repository page.
