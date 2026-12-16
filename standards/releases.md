# Releases

Use this checklist on the release PR or in a linked release record. It applies to stable first-party Craft app releases, including Launcher. Routine hotfixes use the same gate. Focus hands-on testing on the fix and workflows it could affect. Nightlies keep their existing process.

See the [app release ownership RFC](../rfcs/0117-app-release-process.md) for release manager eligibility, required testing, safe staging, and the emergency exception. The existing operator-approval and repository permission rules still apply.

## How to run the release

Aim for a response within one business day: accept the handoff as release manager or pass it to another eligible person. That’s a response target, not a deadline to publish. If the app lead and release manager disagree, document the concern. A primary maintainer can clarify policy or arrange a new review. The replacement release manager must test independently.

### Test the candidate

- Together, the app lead and release manager must test the candidate on **macOS, Linux, and Windows**. For this OS requirement, one supported architecture per OS is enough. VMs and remote desktops count if they use the same candidate and meet the same test requirements. The app’s release matrix still applies to any additional checks.
- The release matrix lists each supported OS and distribution path and specifies what evidence each requires: hands-on testing, final-package smoke checks, and downstream delivery verification, as applicable.
- The release manager must perform their own hands-on testing.
- Both must record the OS, build, workflows tested, and results.
- **Minimum workflows:** Launch, open/create, edit, save/reopen, export (where relevant), and any changed high-risk paths. You don’t have to test every feature. Required OS coverage and both sign-offs still apply.
- Skipped tests or documented limitations do **not** count as coverage.

### Check the final packages

- Install or unpack and launch the **actual final packages** on hosted runners for **macOS, Linux, and Windows**. A VM and one supported architecture per OS are sufficient for this OS requirement. Use the release matrix to identify which package to smoke-test on each OS.
- If Launcher offers a stable FreeBSD build, install the actual final FreeBSD package on one supported architecture and confirm the app opens and responds. A VM counts. Record the result before publishing.
- Verify build identity, version, signatures/checksums, and the expected artifact list, then link the run results on the release PR.
- Use the shared required smoke job once available. During rollout, a manually triggered hosted run is acceptable if it checks the same artifacts and criteria.
- Representative packages are acceptable only if the release matrix specifies separate checks for the other supported distribution paths and those checks pass.
- Source tests, unsigned rebuilds, and nightly dry runs do **not** count.

### Pin and stage the release

- Record the exact source commit/tree, workflow run, and artifact hashes in the staged candidate’s manifest. The lead’s initial readiness statement starts the handoff. Before publication, both the app lead and release manager must explicitly sign off on the candidate identified by that same manifest.
- If executable source, dependencies, build inputs, packaging, or release config change, update the manifest, rerun affected checks, and renew both sign-offs before promotion.
- Never promote “whatever is currently on `main`” and never rebuild at promotion time. After publication, verify that the delivered artifacts match the tested artifacts.

Once the version-bump PR passes required checks and normal PR review, the release manager coordinates merging it through a path that keeps stable distribution off. Stage the final signed artifacts from the pinned source away from stable users, then promote those exact artifacts only after both release sign-offs and all checks pass.

> **Note:** A GitHub Draft Release only gates GitHub. An OCI stable tag, a web deployment, and a Launcher feed each need their own publication controls.

Until an app can stage every affected channel safely, use a non-public artifact store or a genuinely isolated candidate channel that never points stable users at the build. If neither option can safely stage the exact final artifacts, hold the release. Do not silently skip a supported channel.

### Verify publication

- The release manager verifies GitHub and every applicable downstream channel, records what is live, and follows up on anything missing. The release manager keeps this responsibility when someone else publishes.
- The **app lead** owns app regressions. The **release manager** coordinates containment and a corrected release.
- Never overwrite public artifacts or reuse a released version number.

### During rollout

Record the evidence on the release PR or a linked checklist while the shared workflow rolls out. Keep the same checks. Track time from readiness to publication and why releases are held for the first month.

## Release checklist

### 1. Readiness *(App lead, or Skylar/Martin if no lead)*
- [ ] Open a narrow version-bump PR containing:
  - Release notes and previous stable version
  - Exact candidate commit and tested build
  - Supported platform and distribution matrix, with required checks for each target
  - Tests run and any known blockers
- [ ] Post *“I tested this candidate and consider it ready for review.”*
- [ ] Ask a different eligible person to act as release manager.

### 2. Review & Staging *(Release manager)*
- [ ] Accept ownership on the PR.
- [ ] Independently test the candidate and record OS, build, core/changed workflows, and results.
- [ ] Confirm your evidence and the lead’s evidence together cover macOS, Linux, and Windows and any additional required hands-on targets.
- [ ] Once required PR checks and normal PR review pass, coordinate the merge through the normal repository rules using a path that keeps stable distribution off.
- [ ] Stage the final artifacts from the pinned source with stable distribution turned off.
- [ ] Link hosted smoke runs on macOS, Linux, and Windows using the actual final packages. Confirm the other required pre-publication checks in the matrix passed, and record the source, workflow run, package versions, signing status, expected outputs, and hashes in the manifest.
- [ ] If Launcher offers a stable FreeBSD build, record a successful install and launch of the final FreeBSD package before publication.
- [ ] Record the lead’s readiness sign-off and your explicit release approval against the same staged manifest. Ordinary code review approval does not authorise publication.
- [ ] If you lack publish permissions, name the authorised person who will publish.

### 3. Publish & Verify
- [ ] The release manager or named authorised publisher promotes the exact tested artifacts once the applicable release gates pass.
- [ ] The release manager verifies GitHub and each applicable downstream channel, then records the published version, hashes, release URL, channel status, and any unresolved delivery or containment work.

### Emergency exception only

- [ ] Before publication, record both primary maintainer approvals, why it cannot wait, what was tested or skipped, and who owns rollout, containment, and remaining checks.
- [ ] Keep all applicable signature, integrity, and authorised publication requirements in place.
- [ ] After publication, link the post-incident review. Cover why it shipped early, follow-up test results, and what will prevent a repeat.
