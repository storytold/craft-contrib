# Releases

The key words MUST, MUST NOT, SHOULD, SHOULD NOT and MAY are used as in RFC 2119 and RFC 8174. This standard applies to stable first-party Craft app releases, including Launcher. See the [app release ownership RFC](../rfcs/NNNN-app-release-process.md) and [pull requests](pull-requests.md).

## Prepare (app lead)

Assess readiness regularly, aiming for weekly release opportunities. Review changes since the last stable version, known regressions, required CI, recent packaging dry runs and app-specific risks. Exercise core workflows on an identified candidate. Use the app's established versioning process to update workspace metadata and lockfile entries; keep unrelated fixes in separate PRs. Prepare user-facing release notes using the app's existing mechanism. Open a ready PR with explicit sign-off and request one authorised release reviewer. Record which checks ran and which did not.

## Review and cut (release reviewer)

Accept ownership on the PR. If you cannot complete the release, hand it off to another authorised reviewer. The role does not grant release permissions or replace operator approval. Independently test a build traceable to the candidate; record commit, platform, artifact or run link, workflows exercised and outcome. For an ordinary release, aim for a short smoke test (roughly 10–15 minutes of active testing, not a cap): launch, create/open, edit, save/reopen and export where applicable. Include changed high-risk paths and use the app lead's guidance. Verify required CI and resolve blockers. Do not claim tests on platforms not tested.

Approve and merge through the normal repository rules. Before promoting source, check what the release workflow exposes. Use a staged path that keeps stable distribution off until verification. Then promote the exact approved source to the existing release mechanism, normally the release branch. Do not blindly promote the newest main head. Verify the resulting tree and relevant build inputs; if they differ materially from the approved candidate, return for affected validation and renewed sign-off. Coordinate with the app lead if a release is superseded. Avoid a blanket main freeze.

## Verify and publish (release reviewer)

Confirm required build jobs succeeded, required platform artifacts are present, versions match, applicable signatures/checksums and package checks pass, and the release notes are accurate. Smoke-test an actual final installable artifact on an available representative platform and targeted platform-specific changes where needed; record any manual coverage limits. Nightly dry runs do not prove macOS signing or final installer behavior. Check expected artifact names/targets, not just asset count.

Keep stable distribution gated until validation is complete. A GitHub draft does not hold back a stable OCI tag or a web deployment. If the workflow cannot stage a required channel safely, resolve that gap before shipping. Publish the draft or invoke the app's authorised equivalent, then verify release visibility and applicable update catalog, launcher, website and other supported channels. Record outcomes and follow up on failed downstream delivery rather than declaring it successful. Never bypass a required check or silently drop a required platform to ship.

If a blocker appears, hold the release and link the fix. For a serious published regression, coordinate containment (such as stopping a rollout where supported), notify the relevant maintainers and prepare a corrected version. Do not overwrite published binaries or reuse a released version. Security issues follow private advisory handling.

## Release PR template

Use this template in addition to applicable ordinary PR rules. The app lead's explicit sign-off and reviewer's GitHub approval are the two human gates; checkboxes document evidence, not substitutes for approval.

```markdown
## Release: AppName vX.Y.Z

App lead: @
Requested release reviewer: @
Previous stable version:
Candidate source commit / build link:
Release notes (or link):

### Readiness (app lead)
- [ ] Version metadata updated; unrelated fixes are separate.
- [ ] Required CI and available release dry runs reviewed.
- [ ] Core workflows and relevant changes tested.
- [ ] Known blockers resolved; non-blocking issues recorded below.

Tests performed (platform, build, result):
Checks not run / limitations:
Known issues or linked blockers:

App lead sign-off: I have tested this candidate and consider it ready for release.

### Independent validation (release reviewer)
Reviewer accepting ownership:
Tested commit / artifact / platform:
Smoke test results and coverage limitations:
- [ ] Candidate independently tested and required CI checked.
- [ ] PR approved and merged through normal rules.
- [ ] Approved source promoted; release workflow/run linked.

### Publication (release reviewer)
Release commit / workflow URL:
- [ ] Required artifacts, versions, signing and packaging verified.
- [ ] Final installable artifact smoke-tested; limits recorded.
- [ ] Release notes checked and stable distribution authorised.
- [ ] Release published and downstream channels checked.

Published release URL:
Distribution status / outstanding follow-up:
```

A release reviewer MAY update the checklist in a comment or linked record after merge. Hotfixes use the same template with a smaller, risk-based test scope. Nightlies do not require this template.
