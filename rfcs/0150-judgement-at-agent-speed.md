# RFC-0150: Judgement at agent speed

Updates: [RFC-0072](0072-shared-agents-md.md) (`standards/app-agents.md`)

Adds: `standards/judgement.md` and `standards/gate-registry.md`

## Summary

Every change an agent makes or approves sits in one of three lanes, named in
its pull request: **Ship** (a listed type of change that is reversible, with
complete evidence, merged only when the operator has authorised it and an
independent approval confirms it), **Show** (judgement-bearing but bounded,
approved at the exact head by someone independent of the author) and **Ask**
(standing gates and other people's branches, decided by the gate owner). The
shared rules gain one rule, rule 38 of `standards/app-agents.md`, and the
detail goes in `standards/judgement.md`. The lists the detail reads (class
holds, app managers and automation accounts) live in
`standards/gate-registry.md`.

The lane names are kept. In this suite they mean what `judgement.md` says, not
the meanings of the branching pattern they come from, where Show means merge
first and review afterwards.

## Motivation

Agents now produce and review more pull requests than maintainers can read
line by line. Two failure shapes recur:

1. An agent treats a social gate as no gate. Work another maintainer considers
   held is merged on one approval, or a review request becomes commits pushed
   to the author's branch without consent. The gate is not written where agents
   read, so they do not see it.
2. Fixes land as code-only claims: no test that fails before and passes after,
   scope beyond what was asked, changes hidden in merge commits, and commits
   carrying a bare tool identity.

Reading everything closely does not scale to this volume, and merging
everything at agent speed destroys trust. The proposal is lanes: speed where
evidence is cheap and reversible, human judgement where it is not, and
provenance recorded in every case.

## Proposal

1. **Lanes.** Every change an agent makes or approves is in one lane, and its
   pull request has a line `Lane: Ship`, `Lane: Show` or `Lane: Ask`
   ([judgement.md](../standards/judgement.md) paragraphs 1 to 7).
   - **Ship** is a change of a listed type (formatting, lint fixes that change
     no behaviour, typo and link fixes, reverts, regenerated files) that is
     reversible: a revert restores the previous state with no effect on users'
     files, published artefacts or external systems. It needs no line-by-line
     human review. It merges only when the operator has authorised that merge
     and an independent approval confirms the lane and evidence at the exact
     head. A standing authorisation counts when the operator gave it in writing,
     names the change types it covers and is linked from the pull request.
     Independence applies to every merge, standing authorisation or not.
   - **Show** is judgement-bearing but bounded: a behaviour change, new
     surface, a change in another maintainer's path, or a dependency change. It
     needs an independent approval at the exact head, with its evidence.
   - **Ask** is for standing gates: a class hold, a licence or clean-room
     question, security, release, and a push to someone else's branch. The agent
     stops and asks the gate owner. Silence is not consent for an Ask gate.
   - When unsure, the higher lane applies. A change of lane is commented. Anyone
     may raise a lane; only a maintainer other than the author may lower one,
     with a reason.
   - A change that touches a never-Ship area (new dependency, assets, fonts,
     vendored code, workflows, `unsafe`, process start-up, automation roots,
     secrets, release, file-format or migration code, deleted tests, another
     app's crates) is never Ship, whatever it looks like.
2. **Holds and the registry.** The labels `hold` and `needs decision` block every
   merge in every Craft repository, in every lane. A class hold blocks Ship and
   Show until its gate owner clears it. Gate owners are fixed by a table:
   licence and clean-room to a maintainer, security to a maintainer with access
   to the private advisories, release to the release manager under RFC-0117,
   and a hold label to the person who set it or to the owner the registry names.
   Class holds, app managers and registered automation accounts are data in
   `standards/gate-registry.md`. An ordinary pull request changes a row; a
   maintainer approves it. Maintainer means RFC-0000 §2.1, and path ownership
   comes from `CODEOWNERS`.
   *Choice:* the registry is a file in `standards/`, not a section of
   `## This repository`, because RFC-0072 §10 keeps rules out of that section.
3. **Other people's work.** Review is not push. An agent does not push commits to
   a pull request branch that belongs to someone else without that person's
   written consent on that pull request. GitHub's "allow edits by maintainers"
   setting is not consent. This applies to every author, including outside
   contributors. Where RFC-0000 §4.4 or the integration batch lets a maintainer
   take a pull request over, the maintainer acts under those rules; an agent
   takes work over only by a new pull request that credits the author with
   `Co-authored-by`. Every change an agent makes to someone else's work is
   commented on that pull request, unprompted. A pull request from an author
   without write access is at least Show.
4. **Evidence.** A fix or behaviour change names, in its test and verification
   sections, one of: the test that fails before and passes after, at the exact
   head, with links to both runs; the testing.md exemption that applies and how
   the fixed code was checked by reading; or "unverified", with the reason.
   Other kinds of change give the evidence expected for them: test counts for a
   move, the link check for documentation, a run that uses the changed workflow
   for CI, the craft-libs run at the new `rev` for a dependency move, and the
   craft-i18n check for a translation. A check name or badge alone is not
   evidence; a link to the run at the exact head is. For a vulnerability, the
   evidence goes in the private advisory and the public pull request says so.
5. **Provenance and heads.** Three layers are recorded every time: the
   accountable human as commit author, the agent as a `Co-authored-by` trailer
   or in the pull request description (a bare tool identity is never the commit
   author), and the exact head each approval names. An approval of an older head
   is not an approval. A push needs a new approval unless its diff against the
   base is identical to the approved diff, it is an automated merge of `main`
   with no hand-resolved conflict, or it is a merge-queue rebase. Registered automation accounts,
   listed with their operator, are exempt from the commit-author rule. Commit
   signing is out of scope for this RFC.
6. **Batches and reverts.** A batch is the set of pull requests in one approval
   comment or one merge-service run; each item has its own line, and an approval
   covers exactly the lines it names. Volume is not a reason to lower a lane. A
   batch that waits carries the `waiting-review-capacity` label. A maintainer or
   app manager may revert, without discussion, a merge that bypassed a gate or a
   lane; the revert is Ship, and the change returns through its proper lane. An
   automated merge service must apply these rules and must show every existing
   objection and hold in its decision prompt.
7. **Shared text.** `standards/app-agents.md` gains rule 38. It says: the pull
   request names its lane; when unsure the higher lane applies, and a change of
   lane is commented; Ship needs the operator's authorisation and an independent
   approval at the exact head, and Show needs an independent approval at the
   exact head; Ask stops at the gate owner and silence is not consent; the
   `hold` and `needs decision` labels and class holds block every merge; no push
   to someone else's branch without written consent on that pull request; the
   evidence choice of item 4; and the provenance of item 5. The rest is in
   `judgement.md`, which is the living document for this RFC and changes under
   RFC-0000 §1.2.
8. **Keywords.** The MUST clauses in `judgement.md` and rule 38 are justified
   under RFC-0072 §2 as legal and safety limits. Merging and publishing are
   irreversible steps; holds, gates and the merge-service rules are safety
   limits on who may merge; consent and takeover are safety limits on other
   people's work; provenance, exact-head approval and the evidence choice are
   reports of what was checked; and the never-Ship list is licence, clean-room,
   secret, automation-root and process-start limits. The SHOULD clauses cover the
   expected evidence for each kind of change, scope, batch shape and labels.
   RFC-0072 §2 is not amended.
9. **Size.** RFC-0072 §8 governs the size of the shared file; this RFC adds
   rule 38 only.

## Rollout

1. Merge this RFC with `standards/judgement.md`, `standards/gate-registry.md`,
   rule 38 and the RFC-0072 and README updates.
2. Repositories pick up the new `app-agents.md` through the update pull requests
   that RFC-0072 §6 describes. Each repository's `## This repository` section
   does not need to change.
3. Lane names appear in pull requests from the first merge. Nothing else is
   retroactive.
4. Review this RFC 60 days after it merges: keep, amend or revert, using time to
   merge per lane, reverts within 14 days, reclassifications and gate violations.

## Alternatives

- **Put the full detail in `app-agents.md`.** Every task would pay for detail that
  matters on only some of them, which RFC-0072 §8 rules out.
- **Keep the rules in a separate agent-only file.** Agents already read
  `app-agents.md` on every task; a second file would be the place they miss.
- **Let agents merge anything that passes checks.** Green checks are not evidence
  of judgement, and the owner of a standing gate would have no way to stop a merge.
- **Require a maintainer on every change.** Maintainers cannot read the volume, so
  silent skipping would replace visible review.
