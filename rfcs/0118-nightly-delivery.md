# RFC-0118: Nightly delivery

## 1. Why nightlies miss

1. **Sonar never finished.** On 8 December 2026, 37 of the first 45 LightCraft main-branch Sonar runs were cancelled. A newer merge had also bumped [the Sonar run for the previous day's nightly](https://github.com/storytold/lightcraft/actions/runs/47746945202) out of the queue.
2. **Sonar finished red.** On 7 December, [an instrumented LightCraft UI test timed out](https://github.com/storytold/lightcraft/actions/runs/47896067609) even though [normal CI passed](https://github.com/storytold/lightcraft/actions/runs/47896067631). Fixing queue cancellation won't fix that test.

## 2. What can ship

1. **The exact commit must pass.** The protected signer verifies the build and its source commit and requires a passing Sonar quality gate and the other required checks on that commit. Missing, pending, cancelled, unverifiable, or failing checks block signing. A pass on a different commit doesn't count.
2. **Retry or fix flakes; don't waive them.** A release manager may rerun a check once on the same commit when there's a linked flake issue. The retry must run the usual checks and produce its own passing result. If it still fails, skip signing and send the failure to the release managers. Fix quality findings before signing.
3. **Scheduled runs pick the newest ready commit.** At the start of the run, snapshot protected main. Look back at most 24 hours by when commits entered main, and consider only commits newer than the last successfully published nightly. Pick the newest whose required checks passed, pin it for the build, and verify it again at signing. If nothing qualifies, skip and say why.
4. **Manual runs name one commit.** Release managers can request a nightly at any time for a named, eligible main commit. The same checks apply. If it isn't ready, report why rather than silently picking another commit.
5. **Release managers own delivery.** They keep the workflow working, get a notice when a scheduled run is blocked, and handle recurring flakes. Record the selected commit or skip reason for every run; a routine skip when there are no new commits does not need a page.
6. **Stable is unchanged.** This RFC applies only to nightlies.

## 3. Rollout

1. Start with LightCraft. Make sure unrelated merges do not discard the selected commit's Sonar analysis. If its result is missing or cancelled, allow a bounded rerun of the same trusted analysis. Preserve the sequence of results the project presents as current. Don't simply turn off cancellation on a shared queue and assume pending runs will survive.
2. Replay several rapid merges. Check exact-commit selection, the 24-hour cutoff, manual requests, missing and red results, skip notices, and that a late analysis for an older commit doesn't become the project's latest result. Count skips by cause before and after the pilot and look at runner cost before expanding.
