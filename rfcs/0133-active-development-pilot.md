# RFC-0133: Pilot an Active Development channel

## 1. Decision and audience

1. Invite one app with a willing app lead, release operator and backup to trial an opt-in Active Development channel for four weeks. It gives users who want frequent updates a build that a person has installed and exercised. Keep Stable the default. Label the preview, its support expectations and how to switch back before users opt in.
2. Nightly serves users who want an automated daily build. Stable serves users who need deeper human review, including business and education deployments. Once or twice monthly is a planning target for routine Stable releases in the pilot app. Readiness and urgent bugfix patches determine the actual dates.

## 2. Promote a candidate

1. Aim for one Active Development promotion per day when a candidate and operator are available. Start from an eligible Nightly, identify the exact signed artifacts and verify their recorded digests. The operator installs the candidate, checks startup and a representative core workflow, and exercises the most consequential change since the previous promotion. Record the operator, artifacts, platform, results and known limitations.
2. Publish the tested artifacts to the opt-in feed only after the checks pass. Skip the day and record why if a check fails or nobody is available. On a regression, pause promotion, identify the last good build, and give affected users recovery instructions that account for document or profile compatibility.
3. A preview may be considered for Stable once it completes the app's full Stable process. The existing proposals cover [release ownership and hands-on checks](https://github.com/storytold/craft-contrib/pull/117), [Nightly eligibility](https://github.com/storytold/craft-contrib/pull/118) and [Stable artifact promotion](https://github.com/storytold/craft-contrib/pull/119). Align the pilot with their final decisions before launch.

## 3. Decide whether to continue

1. Before launch, the app lead and release team agree on a weekly operator-time budget, a way to count opt-in usage, and how to withdraw the feed safely. Collect operator minutes, promotions and skipped days, preview usage, regressions caught before Stable, and delays to Stable work.
2. At four weeks, publish the results and decide whether the app should continue, adjust the cadence or return to Nightly and Stable. If the pilot ends, notify subscribers and provide a tested path back. Suite-wide adoption needs a separate decision informed by the pilot.
