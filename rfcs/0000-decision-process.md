# RFC-0000: How we make decisions

Changes to this repo, and decisions that affect several apps, are made through pull requests here.

## 1. Pull requests

1. **Proposals.** A pull request that adds `rfcs/NNNN-short-title.md` is an RFC, where NNNN is its pull request's number. RFCs are for cross-app architecture, policy and governance decisions.
2. **Amendments.** RFCs, and documents an RFC names such as `standards/<topic>.md`, are living documents. A pull request that changes what one decides edits it in place, and is decided as an RFC is (§3, §4).
3. **Ordinary pull requests.** Implementation work, minor changes that leave those decisions unchanged, and fixes that don't change a document's meaning (typos, links, formatting) need only a maintainer's approval.
4. **Format.** RFCs and the documents they name number their sections and paragraphs, so a rule can be cited as §2.3.

## 2. People

1. Maintainers are the `craft-app-team` GitHub team. Owners are the storytold org's admins, and are also maintainers.
2. Anyone can open a proposal or an amendment, or comment on one.

## 3. Comment period

1. A maintainer starts the comment period by commenting its end date: 7 days for adding or removing an app or changing this process, 3 days for everything else.
2. In the same comment they request reviews from the maintainers of the affected apps and name them, or request a review from `craft-app-team` when every app is affected.
3. A change to the meaning before merge restarts the comment period, and a maintainer comments the new end date.

## 4. Decision

1. After the period, the pull request merges with approval from a maintainer other than the author, if no maintainer's objection is unresolved. A change to the meaning cancels earlier approvals.
2. An objection gives a reason and says what would resolve it.
3. An owner can decide an objection, or merge or close a pull request early, and says why on it.
4. If the author stops responding, a maintainer can take the pull request over or replace it with a new one.
