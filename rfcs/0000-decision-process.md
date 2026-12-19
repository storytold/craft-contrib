# RFC-0000: How we make decisions

Changes to this repo, and decisions that affect several apps, are made through pull requests here. This RFC says who takes part, who decides what, and how a decision, once made, stays made.

## 1. Pull requests

1. **Proposals.** A pull request that adds `rfcs/NNNN-short-title.md` is an RFC, where NNNN is its pull request's number. RFCs are for cross-app architecture, policy and governance decisions.
2. **Amendments.** RFCs, and documents an RFC names such as `standards/<topic>.md`, are living documents. A pull request that changes what one decides edits it in place, and is decided as an RFC is (§4, §5).
3. **Ordinary pull requests.** Implementation work, minor changes that leave those decisions unchanged, and fixes that don't change a document's meaning (typos, links, formatting) need only a maintainer's approval.
4. **Format.** RFCs and the documents they name number their sections and paragraphs, so a rule can be cited as §2.3.

## 2. People

1. **Roles.** Everyone who takes part has one of three roles. From most to least authority: staff, maintainers and contributors. Each role can do everything the roles below it can.
2. **Staff.** People the company behind ArtCraft employs or contracts to work on the Craft suite, listed in the `craft-staff` GitHub team. The company hires and vets them, and they are accountable to it. Staff are also maintainers.
3. **Maintainers.** Members of the `craft-app-team` team and its per-app teams. Most maintainers are volunteers, and much of the suite exists because of their work. Staff add maintainers. `standards/maintainers.md` will describe how people join, what the role expects, and how it ends; until it exists, staff decide.
4. **Contributors.** Anyone. Anyone can open an issue, a pull request, a proposal or an amendment, and comment on one.

## 3. Who decides what

1. **Staff** decide the product's direction and scope, which apps the suite has, design and brand, releases policy, who holds each role, and this process.
2. **Areas.** Staff divide this work into areas, such as leading an app, owning the design system, or managing releases, each with a staff owner. `standards/ownership.md` lists the areas and their owners, and each repository's `CODEOWNERS` file matches it. Until an area has an owner, any staff member can decide in it.
3. **Maintainers** review and approve pull requests, start comment periods, object, and decide what an area's owner delegates to them.
4. **Disagreements between staff** are settled inside the company. A staff member records the outcome, with its reason, where the question was raised.
5. **Giving reasons.** Whoever decides gives a short reason, on the pull request or issue, in public. A decision that overrides a maintainer's objection says why that objection was not taken.
6. **Asking for a decision.** Anyone who is unsure who decides something, or who disagrees with how a question is being handled, asks the area's owner, or any staff member if there is none.

## 4. Comment period

1. A maintainer starts the comment period by commenting its end date: 7 days for adding or removing an app or changing this process, 3 days for everything else.
2. In the same comment they request reviews from the maintainers of the affected apps and name them, or request a review from `craft-app-team` when every app is affected.
3. A change to the meaning before merge restarts the comment period, and a maintainer comments the new end date.
4. Staff can shorten a comment period, or start one with a shorter end date, and say why.

## 5. Decision

1. After the period, the pull request merges with approval from a maintainer other than the author, if no objection is unresolved. A change to the meaning cancels earlier approvals.
2. An objection gives a reason and says what would resolve it. An objection that only repeats one already decided (§6) does not hold a pull request.
3. An objection is decided by the owner of the area it concerns (§3.2), or by staff where the area has no owner. An objection raised by staff is settled under §3.4. Whoever decides it says why on the pull request.
4. Staff can merge or close a pull request at any time, and say why on it.
5. If the author stops responding, a maintainer can take the pull request over or replace it with a new one.

## 6. Settled decisions

1. **Before a decision, disagree.** Questions, objections and other proposals are welcome while a question is open, and they make the decision better.
2. **After a decision, commit.** A merged RFC, a decided objection, and a decision recorded under §3 are settled. Everyone works within them, including people who argued against them.
3. **Reopening.** A settled decision can be reopened within 90 days only with information that was not available when it was made, and with the agreement of the area's owner or another staff member. After 90 days, anyone can propose a change through §1.2.
4. **Settled threads.** Staff may close or lock a thread, issue or pull request that only reopens a settled decision, linking to the decision.
5. **Working around a decision.** Changing code, documents or settings to undo a settled decision without reopening it, or repeatedly reopening one after being pointed to it, is a conduct matter, not a disagreement. Until a conduct standard exists, staff handle it under §7.

## 7. Access

1. GitHub access follows roles: the access their work needs for staff, and the access in `standards/maintainers.md` for maintainers. Access is held for the work, not owned.
2. Staff can change anyone's access to match their role, and change the role of someone who repeatedly acts against §6.
3. Before reducing a maintainer's access for conduct, a staff member tells them privately what the problem is and what would resolve it, unless the conduct puts people, users' data or the project's security at risk.

## 8. Transition

1. Maintainers keep their role and access when this amendment merges.
2. Staff create the `craft-staff` team and record the first areas in `standards/ownership.md`.
3. This amendment changes who decides. It does not change the rules in `standards/`, which change through §1.2 as before.
