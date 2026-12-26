# Pull requests

The key words MUST, MUST NOT, SHOULD, SHOULD NOT and MAY are used as in RFC 2119 and RFC 8174.

These rules apply to every pull request in the Craft repositories, by a person or an agent. `AGENTS.md` carries the short form and links here. Changing a rule follows [RFC-0000](../rfcs/0000-decision-process.md) §1.2.

## Shape

1. A pull request SHOULD fix only what the issue describes, where the bug is, and SHOULD fix the same bug on other paths in the same pull request. For a different bug, open an issue unless one exists. It SHOULD NOT change code the fix does not need: no refactors, no formatting.
2. Moving code (to craft-libs, or switching an app onto a shared crate) and changing behaviour SHOULD be separate pull requests.
   - A move SHOULD keep behaviour. Its description SHOULD list the tests that pass and that skip before and after, with counts.
   - A behaviour change SHOULD add a test that fails without it, unless testing.md's C1 exemption applies, and SHOULD list the tests whose result changes.
3. Title and commits SHOULD follow the style of the last commits on `main`.
4. A pull request that waits for another SHOULD link it in its description.
5. A pull request that needs newer craft-libs code SHOULD NOT move the craft-libs `rev` itself. A pull request of its own moves every craft-libs crate to the new `rev`, and the feature pull request waits for it.
6. A file-format parser, codec, protocol or widget that another app could use SHOULD be added or fixed in the craft-libs crate that owns it, not in an app copy (`AGENTS.md` rule 9). If no crate owns it yet, its craft-libs pull request SHOULD propose a new one. The app part (calling the crate, settings, UI) is its own pull request in the app. A reviewer who finds such code in an app pull request SHOULD name the crate it belongs in, or say it needs a new one.

## Description

The description SHOULD be short, in this order:

1. First line: what the user gains, for example "Opening a large file is 3x faster".
2. `Fixes #N.` only when the pull request fixes the whole issue; otherwise `Part of #N.` and what is left.
3. What the user saw.
4. The cause.
5. What changed, and why the change is this wide and no wider.
6. The test: its name and what it checks.
7. Verification: what ran and where (CI, a test run, a check in the app), and what did not run. A check that did not run MUST NOT be reported as passed.

Reviewers check the description against this list, and a maintainer MAY ask for a missing section; no CI check enforces it.

A pull request that changes UI SHOULD add the Accessibility section that [accessibility.md](accessibility.md) describes. Screenshots of our own app SHOULD go in the description and SHOULD NOT be committed to the repository.

## Before opening

You SHOULD review the diff against the issue:

- every identifier exists as used;
- the test (if one is required) fails with the fix reverted (run it once that way);
- nothing outside the bug changed;
- the description is true.

## Drafts

You SHOULD open a pull request as a draft only while the work is unfinished, and SHOULD mark it ready as soon as it is done and the checks pass. Reviewers do not look at drafts.

## After opening

1. **Review responses.** You SHOULD respond within 3 days to an actionable review request. A reminder comes at 7 days, and a maintainer MAY close the pull request at 14.
   - The clock starts when an actionable request waits on the author. Optional suggestions, unconfirmed bot findings and a merge conflict do not start it.
   - A fix, an explanation or an agreed plan resets it. Unrelated activity does not.
   - Waiting on a reviewer or a maintainer pauses it and does not count against the author.
   - Closure is a maintainer's decision and is not automatic.
2. **Keeping current.** When a reviewer or maintainer asks, you SHOULD bring the pull request up to date with `main` and check that the fix is still needed. A conflict alone needs no push while the pull request waits for review. On a conflict in a generated file, you SHOULD merge `main` and regenerate the file, and SHOULD NOT resolve it by hand. You SHOULD NOT push to a pull request a maintainer has taken into an integration batch or asked you not to push to.
3. **Red `main`.** If a check fails on a test your pull request does not touch, run or look up the same test on `main`. If it fails there too, you SHOULD link the failing `main` run on the pull request and change nothing unrelated. If it passes on `main`, your change caused the failure, and you SHOULD fix it.

## Independent review

1. **Scope the review.** For a large or high-risk change (item 3), consider the questions below. Record the answers that affected the merge decision, the evidence inspected, and material gaps. For other changes the questions are optional.

   | Question | What to check |
   | --- | --- |
   | Necessity | Which user need or defect justifies the change? |
   | Correctness | Do the normal and failure paths produce the intended result? |
   | Architecture | Which component owns the behavior? |
   | Design | Can callers use the interface correctly? |
   | Security | What can an untrusted caller or input make the system do? |
   | Performance | What bounds the work, memory and I/O as input grows? |
   | Reliability | What happens on interruption, failure or retry? |
   | Maintainability | Can another contributor understand and change this code? |
   | Verification | Which checks demonstrate the behavior, and what remains untested? |
   | Compatibility | What happens to existing files, integrations and users? |
   | Operability | How will maintainers detect a failure and recover? |
   | Scope | Which parts can land independently? |
   | Evolution | Which future changes become easier or harder? |

2. **Split large changes.** Treat a change as large when it combines independently shippable behaviors or requires separate areas of expertise to judge safely. Split along those boundaries where practical. If the pieces must land together, explain the dependency. A mechanical rename can touch hundreds of files and still need only ordinary review. Behavior that must work on several platforms does not by itself make a change large. Such a change records evidence from each supported platform (tests or recordings on each one) and a review tool's pass, and needs the two reviewers of item 3 only when one of its risk triggers applies.
3. **Get a second perspective.** A large change, or one that adds a trust boundary, changes persistent data compatibility, expands an agent's authority, or changes CI, release, signing or update channels, needs two distinct reviewers beyond the implementation author or agent. At least one must be a human maintainer accountable for merge. The other may be a person or a separate review tool. A review tool counts only when it is not the agent that wrote the change and is not run only by the change's author. Each inspects the diff and records their own assessment. Repeated passes by one tool count as one reviewer. Apply the risk triggers to each PR in a split series.
4. **Test the assumptions.** For example, when a change accepts user-controlled work, identify where the implementation enforces its budget and check behavior at the limit with a bounded test. When an integration gains a permission, check the denied path as well as the allowed path. Record what ran and distinguish observed failures from predictions.
5. **Close the loop.** For each blocker the reviewer gives a concrete failure or unmet requirement. The author links the fix and verification, or explains why the finding does not apply. A reviewer checks the resolution on the updated diff before approval and rechecks affected conclusions after material changes. Track accepted follow-ups with an owner. Judge review quality by the evidence and resolutions.
