# RFC-0117: App Release Ownership and Approval

## Summary

We’ve previously shipped stable Craft releases without independent testing or full coverage across every supported OS. This RFC closes both gaps while still letting each app ship whenever it’s ready.

It applies to stable first-party Craft apps, including Launcher. Routine hotfixes follow the same gate, with narrower hands-on testing. Shared libraries, services, independently governed apps, and nightlies keep their existing processes. This updates [RFC-0072](0072-shared-agents-md.md).

## Who owns a release

- The **app lead or delegate** decides when the app is ready, identifies the candidate, and records what was tested and what’s still broken.
- The **release manager** must be a different person from the one signing off for the app. They independently test the candidate and own the release through publication and verification. They must be able to test on macOS, Linux, and Windows and either publish or hand publication to a named authorised person. Backups meet the same bar.
- The **GitHub release team** stays as it is, as backup for urgent releases. This policy changes who’s accountable, not who has access. Team membership, ordinary PR approval, CI, and AI-prepared evidence don’t replace either human sign-off or operator approval.

App leads should check readiness roughly weekly. If an app has no lead, Skylar or Martin checks it weekly instead. If it’s ready, whoever checks it tests the candidate and starts the handoff. They can publish if authorised, after they and a different eligible release manager sign off and all checks pass. If it isn’t ready, skip that week.

## What has to pass

1. **Two human sign-offs** on the same staged candidate, before any stable channel goes live.
2. **Hands-on testing** on macOS, Linux, and Windows. The app lead and release manager cover those three systems together, and the release manager does their own testing. A skipped test is not coverage.
3. **Hosted smoke tests** on the actual final packages for macOS, Linux, and Windows. The app’s release matrix defines any additional checks for supported distribution paths.
4. **FreeBSD launch check for builds offered through Launcher.** If Launcher offers a stable FreeBSD build, install the actual final FreeBSD package and confirm the app opens and responds before publishing. Record the result. A full FreeBSD feature pass is not required.

Test the core workflows and what changed. You don’t have to test every feature. That doesn’t make required OS coverage or either sign-off optional.

For the required OS coverage, one supported architecture per OS is enough. VMs and remote desktops count if they use the same candidate and meet the same test requirements. Physical machines are not required.

Stage the release away from stable users, then publish the exact tested artifacts without rebuilding. Recheck any material changes and renew both sign-offs. The release manager verifies what actually went live across all applicable channels.

Hold for credible data loss, security regressions, startup failures, broken core workflows, failed required checks, or broken supported distribution paths. Known non-blocking issues may ship with disclosure where appropriate. Missing translations alone don’t block a release. If the app lead and release manager disagree, hold the release. A primary maintainer can arrange another independent review but can’t waive a failed gate.

## Emergencies

If waiting would cause more harm, two distinct primary maintainers may agree to publish an emergency release before the normal gate is complete. Document why it can’t wait and what was skipped, and link a post-incident review from the release PR. Signature, integrity, and authorised publication requirements still apply.

## Rollout

This takes effect as soon as the RFC lands, with no opt-in. Use the [release standard and checklist](../standards/releases.md) right away. Manual evidence and equivalent hosted smoke runs are fine until the shared job is available. Make that job required as each app adopts it. Don’t enable automatic stable publication until it enforces the same gates.
