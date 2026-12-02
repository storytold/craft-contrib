# RFC-0105: App release ownership and approval

Updates: [RFC-0072](0072-shared-agents-md.md)

## Summary

App leads decide when their apps are ready for stable release. A separate release reviewer validates the candidate and owns the release from handoff through publication. Aim for frequent releases without requiring all apps to ship together. The procedure and PR template live in [standards/releases.md](../standards/releases.md).

## Motivation

Preparing several releases can take days when no one owns the handoff from app testing to packaging and publication. We want independent human testing without concentrating application readiness decisions in a central release team or requiring a meeting for every release.

Existing practice already separates version preparation from publication. For example, [GridCraft #4897](https://github.com/storytold/gridcraft/pull/4897) records main CI and a release dry run; [SoundCraft #1914](https://github.com/storytold/soundcraft/pull/1914) identifies the tested main commit and calls for artifact verification; [EffectCraft #4256](https://github.com/storytold/effectcraft/pull/4256) records an outstanding blocker; [PDFCraft #8796](https://github.com/storytold/pdfcraft/pull/8796) is a narrow installer hotfix. The [shared release workflow](https://github.com/storytold/craft-common-actions/blob/main/.github/workflows/release.yml) supports draft releases and nightly dry runs. We should standardise the human handoff around that infrastructure.

## Proposal

1. Each first-party Craft application (including Launcher) has an app lead or designated delegate accountable for stable release readiness. The app lead SHOULD assess readiness weekly, but MAY release more often or skip a week. Shared libraries, services and independently governed community apps are outside this RFC.
2. A stable release MUST have two distinct human sign-offs: the app lead's explicit readiness statement and one authorised release reviewer's independent approval. Skylar and Martin are proposed as initial release reviewers, subject to confirmation. Maintainers may designate backups. If one is the app lead, another authorised reviewer approves. Agents MAY prepare evidence and draft changes but MUST NOT substitute for either human sign-off.
3. The app lead SHOULD open a narrow version-bump PR with release notes or a link to them, evidence, candidate identity and known blockers, then request a reviewer. A draft PR is not a readiness statement. An authorised reviewer MUST accept ownership explicitly and SHOULD respond within one business day; if unavailable, hand off to another authorised reviewer.
4. The reviewer MUST independently smoke-test the candidate and verify required checks before approving the PR. The reviewer then owns merging, promoting the approved source, tracking packaging, inspecting final artifacts and publication. Application defects return to the app lead; release infrastructure defects go to its maintainers with the reviewer retaining coordination ownership. This role does not grant publishing permissions or override existing operator approvals.
5. Publication MUST use the approved source tree, except reviewed version/release metadata changes, and MUST wait for required packaging and signing checks and verification of the actual candidate artifacts. Changes to executable source, dependencies, build inputs or release configuration invalidate affected validation and require renewed sign-off. Unrelated merges to main need not delay the pinned release.
6. Known non-critical defects MAY ship with disclosure where relevant. Credible data loss, security regressions, startup failures, broken core workflows, failed required checks or broken supported distribution paths MUST block publication until resolved. Missing translations alone SHOULD NOT block release, consistent with the shared agent standard.
7. Hotfixes use the same two-person gate with targeted testing and no weekly scheduling delay. Nightlies and clearly identified non-stable test builds are exempt from this human gate but remain subject to existing CI, signing and distribution rules. A prerelease MUST NOT silently become a stable release.
8. The reviewer records the published version, commit, artifact verification and downstream distribution outcome on the PR or linked release record. The app lead owns application regressions after release; the reviewer coordinates mitigation and a corrected release as needed.

## Adoption

After acceptance, use the standard manually on the next stable releases. Link it from the shared agent instructions and distribute the canonical release template to app repositories using the existing standards distribution process. No new CI dependency is required to begin.

Separately, audit app workflow triggers and protection settings, release environment reviewers, draft publication paths (including non-GitHub channels), candidate provenance and artifact manifests. Ensure the approval precedes any stable-channel exposure, including OCI or hosted web updates; a GitHub draft alone is not a universal publication barrier. Prefer shared automation over per-app copies. Do not enable automatic stable publication until equivalent human approval and artifact gates are enforced. Track time from readiness to publication and blocked-release causes for the first month; adjust operational targets based on evidence.

## Alternatives

- One app lead ships alone: fast, but no independent testing.
- Require both release reviewers in addition to the lead: introduces a third person and needless scheduling friction.
- Central team decides all app readiness: duplicates app expertise and makes release volume scale poorly.
- Fixed suite-wide release train: delays ready apps and pressures unready ones.

## Open questions

Confirm the initial reviewer roster, backup coverage and which distribution targets are required per app. Determine whether any accepted exceptions need separate governance. The one-business-day response target is a proposed service target, not a guarantee of build completion.
