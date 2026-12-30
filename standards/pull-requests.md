# Pull requests

The key words MUST, MUST NOT, SHOULD, SHOULD NOT and MAY are used as in RFC 2119 and RFC 8174.

These rules apply to every pull request in the Craft repositories, by a person or an agent. `AGENTS.md` carries the short form and links here. Changing a rule follows [RFC-0000](../rfcs/0000-decision-process.md) §1.2.

## Shape

1. A pull request SHOULD be easy to review, whatever its size.
   - Related changes SHOULD go together, not in a pull request each. A bug SHOULD be fixed on every path it affects in the same pull request.
   - The author chooses the structure that suits the work. Organised commits, stacked pull requests, and one pull request that integrates several smaller ones all work, alone or combined. Commits MAY be reorganised before review.
   - Unrelated changes SHOULD stay out, including refactors and formatting the work does not need. For an unrelated bug, open an issue unless one exists.
2. Moving code (to craft-libs, or switching an app onto a shared crate) and changing behaviour SHOULD be separate commits or pull requests, so that a move reviews as a move.
   - A move SHOULD keep behaviour, limits, attribution and tests. Its description SHOULD list the tests that pass and that skip before and after, with counts.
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
5. What changed and why. If there is more than one part, what each part contains and how to review it.
6. The test: its name and what it checks.
7. Verification: what was built and run, and where (your machine or CI); whether a person tried the change in the app, and on which platform; and what was not done. A check that did not run MUST NOT be reported as passed, and an agent's check MUST NOT be reported as a person's.

Reviewers check the description against this list, and a maintainer MAY ask for a missing section; no CI check enforces it.

A pull request that changes UI SHOULD add the Accessibility section that [accessibility.md](accessibility.md) describes. Screenshots of our own app SHOULD go in the description and SHOULD NOT be committed to the repository.

## Before opening

You SHOULD review the diff against the issue:

- every identifier exists as used;
- the test (if one is required) fails with the fix reverted (run it once that way);
- nothing unrelated changed;
- the description is true.

You SHOULD also build the app on your own machine, run the tests that cover the change, and use the change in the app by hand, above all if you are new to the project. CI confirms a result you have already seen; it is not the first build. If you could not do part of this, open the pull request anyway and say which part.

## Drafts

You SHOULD open a pull request as a draft only while the work is unfinished, and SHOULD mark it ready as soon as it is done and the checks pass. Reviewers do not look at drafts.

## Maintainer approval

A pull request needs a maintainer's approval. Pull requests authored by a maintainer SHOULD be approved by at least one other maintainer when the pull request is large or contains breaking changes.

## After opening

1. **Review responses.** You SHOULD respond within 3 days to an actionable review request. A reminder comes at 7 days, and a maintainer MAY close the pull request at 14.
   - The clock starts when an actionable request waits on the author. Optional suggestions, unconfirmed bot findings and a merge conflict do not start it.
   - A fix, an explanation or an agreed plan resets it. Unrelated activity does not.
   - Waiting on a reviewer or a maintainer pauses it and does not count against the author.
   - Closure is a maintainer's decision and is not automatic.
2. **Keeping current.** When a reviewer or maintainer asks, you SHOULD bring the pull request up to date with `main` and check that the fix is still needed. A conflict alone needs no push while the pull request waits for review. On a conflict in a generated file, you SHOULD merge `main` and regenerate the file, and SHOULD NOT resolve it by hand. You SHOULD NOT push to a pull request a maintainer has taken into an integration batch or asked you not to push to.
3. **Red `main`.** If a check fails on a test your pull request does not touch, run or look up the same test on `main`. If it fails there too, you SHOULD link the failing `main` run on the pull request and change nothing unrelated. If it passes on `main`, your change caused the failure, and you SHOULD fix it.
