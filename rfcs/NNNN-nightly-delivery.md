# RFC-NNNN: Nightly delivery

## 1. Why nightlies miss

1. **Sonar ran red.** On 7 December 2026, an instrumented UI test timed out in LightCraft's [Sonar run for `c8f1d45e`](https://github.com/storytold/lightcraft/actions/runs/47896067609), while the [normal CI gate](https://github.com/storytold/lightcraft/actions/runs/47896067631) passed.
2. **Sonar never finished.** LightCraft's [7 December scheduled nightly](https://github.com/storytold/lightcraft/actions/runs/47748021753) built, but a newer merge bumped [Sonar for that commit](https://github.com/storytold/lightcraft/actions/runs/47746945202) from the queue before it started. On 8 December, 37 of the first 45 LightCraft `main` Sonar runs were cancelled. There is no result to accept.

## 2. Signing and selection

1. **Green signs automatically.** The signer verifies that the build comes from the exact commit being signed and that all required checks, including Sonar, passed on it. Passes on other commits do not count.
2. **A known red can be accepted once.** If the only blocker is a present, verified red Sonar result on that exact commit, a maintainer may accept it for that one build. Record who accepted it, the reason, the failing result, the commit, and the build's artifact digests. Acceptances never carry over to another result, commit, or build.
3. **Missing is not red.** An acceptance cannot cover a missing, pending, cancelled, or unverifiable Sonar result, or any other required check that did not pass. All other signing checks still apply.
4. **Scheduled runs build the newest ready commit on `main`.** Check only commits newer than the last published nightly. Pick the newest one where all required checks, including Sonar, have finished and passed. Pin that commit for the build and re-verify it before signing. If none qualifies, skip with a reason; scheduled runs do not use §2.2.
5. **Manual runs name one commit.** If it cannot be built or signed, stop and say why. Never silently fall back to the tip of `main` or another commit.
6. **Stable is unchanged.** These rules apply only to nightly delivery.

## 3. Feasibility

1. A private LightCraft prototype shows how to tie a red acceptance to one build. It is not adopted or shipping.

## 4. Open questions

1. Can one maintainer accept a red result, or should a second confirm?
2. How old can a ready commit be, and how long should a scheduled run look or wait before reporting a skip?
