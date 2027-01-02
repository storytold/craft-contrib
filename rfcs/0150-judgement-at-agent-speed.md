# RFC-0150: Judgement at agent speed

Updates: [RFC-0072](0072-shared-agents-md.md) (`standards/app-agents.md`)

Adds: `standards/judgement.md` and `standards/gate-registry.md`

## 1. Summary

Every change an agent makes or approves sits in one of three lanes, named in
its pull request: **Ship** (a listed type of reversible change, merged on the
operator's authorisation once mechanical checks pass, with no second approver),
**Show** (judgement-bearing but bounded, approved at the exact head by a human
maintainer or a path CODEOWNER, or by an agent operated by a named maintainer)
and **Ask** (standing gates and other people's branches, decided by the gate
owner). The shared rules gain one rule, rule 38 of `standards/app-agents.md`,
and the detail goes in `standards/judgement.md`. The lists the detail reads
(class holds, app managers and automation accounts) live in
`standards/gate-registry.md`.

The lane names are kept. In this suite they mean what `judgement.md` says, not
the meanings of the branching pattern they come from, where Show means merge
first and review afterwards.

## 2. Motivation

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
provenance recorded in every case. The speed lane has to be faster in fact,
not only in name, so it removes the second approver and relies on a closed
list, reversibility and mechanical checks instead.

## 3. Proposal

1. **Lanes.** Every change an agent makes or approves is in one lane, and its
   pull request has a line `Lane: Ship`, `Lane: Show` or `Lane: Ask`
   ([judgement.md](../standards/judgement.md) paragraphs 1 to 7).
   - **Ship** is a change of a type on a closed list (formatting, lint fixes
     that change no behaviour, typo and link fixes, reverts, regenerated files)
     that is reversible: a revert restores the previous state with no effect on
     users' files, published artefacts or external systems. It merges when the
     operator has authorised that merge, per merge or under a standing written
     authorisation linked from the pull request, and three mechanical checks
     pass at the exact head: the lane floor, which is derived from the changed
     paths and the diff; the hold check; and the evidence check. A second
     approver is not required.

     This is the speed lane, and it is safe because of three things. The list
     is closed, so a change takes this lane only by being one of a fixed set
     of types. Each type is reversible, so a mistake costs one revert. And the
     lane floor is computed from the changed paths, so a change cannot take
     this lane by how its author describes it. The operator's authorisation
     is the human decision. A Ship with "unverified" evidence is at least Show.
   - **Show** is judgement-bearing but bounded: a behaviour change, new surface,
     a change in another maintainer's path, or a dependency change. It needs an
     independent approval at the exact head, from a human maintainer or the
     human CODEOWNER of the touched path. An agent's approval counts only when a
     named maintainer operates that agent and answers for its review
     ([RFC-0072](0072-shared-agents-md.md) §1), recorded on the pull request.
     In every case the approver's operator is neither the author nor the
     author's operator. A Show change that meets a product-check trigger (a
     new or changed user-facing surface, a new entry point, a change to stored
     data, permissions, or packaging) also carries the product check that
     `standards/pull-requests.md` defines.
   - **Ask** is for standing gates: a class hold, a licence or clean-room
     question, security, release, and a push to someone else's branch. The agent
     stops and asks the gate owner. Silence is not consent. When the gate owner
     approves in writing on the pull request, the change is reclassified by
     comment to Show, or to Ship if it is of a listed type, and merges under that
     lane. The comment links the gate decision.
   - **Single-maintainer apps.** An app with one active maintainer can use Ship
     for its typo and mechanical changes with the operator's authorisation
     alone. Its Show approval MAY come from any `craft-app-team` maintainer, or
     from the human CODEOWNER of the touched path in whichever repository owns
     it, under the same independence rule. If no such approver responds within
     14 days, the change waits. The author's operator does not merge it alone.
     An owner MAY decide it under RFC-0000 §4.3, and says why.
   - When unsure, the higher lane applies. A change of lane is commented. Anyone
     may raise a lane; only a maintainer other than the author may lower one,
     with a reason. A change that touches a never-Ship area (new dependency,
     assets, fonts, vendored code, workflows, `unsafe`, process start-up,
     automation roots, secrets, release, file-format or migration code, deleted
     tests, another app's crates) is never Ship, whatever it looks like.
2. **Holds and gate owners.** The labels `hold` and `needs decision` block every
   merge in every Craft repository, in every lane. A class hold blocks Ship and
   Show until its gate owner clears it. Gate owners are fixed by a table:
   licence and clean-room to a maintainer, security to a maintainer with access
   to the private advisories, release to the release manager under RFC-0117,
   a class hold to the owner its registry row names, and a hold label to the
   person who set it.

   A hold label whose setter has been unavailable for 14 days is cleared by any
   maintainer, after the setter has been pinged on the pull request and has not
   answered in a further 14 days. The reason is recorded on the pull request. A
   class hold whose gate owner has been unavailable for 14 days after a ping is
   cleared by a majority of `craft-app-team`, approving on the pull request.
3. **Registry.** Class holds, app managers and registered automation accounts
   are data in `standards/gate-registry.md`, and agents read them from nowhere
   else. An ordinary pull request changes a row, and a maintainer approves it.
   An app manager is the gate owner for a class hold that concerns that app
   alone, and the first contact for Ask items in that repository. It has no
   authority over hold labels. Removing or reassigning a row requires the
   current owner's clearance, recorded on the registry pull request; a row
   changed without it stays as it was.

   The registry is seeded with the current public app-manager assignments, and
   an app with no row has no app manager. An automation account whose login is
   not yet known is a placeholder row naming the operator's role; a placeholder
   grants no exemption.

   *Choice:* the registry is a file in `standards/`, not a section of
   `## This repository`, because RFC-0072 §10 keeps rules out of that section.
4. **Other people's work.** Review is not push. An agent does not push commits to
   a pull request branch that belongs to someone else without that person's
   written consent on that pull request. GitHub's "allow edits by maintainers"
   setting is not consent. This applies to every author, including outside
   contributors. Where RFC-0000 §4.4 or the integration batch lets a maintainer
   take a pull request over, the maintainer acts under those rules; an agent
   takes work over only by a new pull request that credits the author with
   `Co-authored-by`. Every change an agent makes to someone else's work is
   commented on that pull request, unprompted. A pull request from an author
   without write access is at least Show.
5. **Evidence.** A fix or behaviour change names, in its test and verification
   sections, one of: the test that fails before and passes after, with links to
   the failing base run and the passing run at the exact head (a test the pull
   request adds is run against a base checkout with only that test applied); the
   testing.md exemption that applies and how the fixed code was checked by
   reading; or "unverified", with the reason. "Unverified" makes the change Show
   at least.

   Other kinds of change give the evidence expected for them: test counts for a
   move, the link check or rendered page for documentation, a run that uses the
   changed workflow for CI, the craft-libs run at the new `rev` for a dependency
   move, the craft-i18n check for a translation, and a run showing no diff for
   formatting. A cited run MUST be a link to a run at the exact head that
   passes; a check name or badge alone is not evidence. For a vulnerability, the
   evidence goes in the private advisory and the public pull request says so.
6. **Provenance and heads.** Three layers are recorded every time: the
   accountable human as commit author, the agent as a `Co-authored-by` trailer
   or in the pull request description (a bare tool identity is never the commit
   author), and the exact head each approval names. An approval of an older head
   is not an approval. A push needs a new approval unless its diff against the
   base is identical to the approved diff, it is an automated merge of `main`
   with no hand-resolved conflict, or it is a merge-queue rebase. A carried
   approval keeps its judgement of the lane and the diff. It does not carry
   evidence or checks: before merge, the lane floor, the hold check, class holds
   and the evidence are checked again at the new head, and the pull request
   records the old and new heads. Registered automation accounts, listed with
   their operator, are exempt from the commit-author rule. Commit signing is out
   of scope for this RFC.
7. **Batches and reverts.** A batch is the set of pull requests in one approval
   comment or one merge-service run; each item has its own line, and an approval
   covers exactly the lines it names. Volume is not a reason to lower a lane. A
   batch that waits carries the `waiting-review-capacity` label. A maintainer or
   app manager may revert, without discussion, a merge that bypassed a gate or a
   lane. The revert is Ship, or Show at least if it touches a never-Ship area.
   Its operator authorisation comes from a maintainer or app manager who is
   neither the revert's author nor that author's operator, so the independence
   is measured against the revert, not against the change it reverts. The
   reverted change returns through its proper lane.
8. **Enforcement.** Any automated merge service operating in the organisation
   applies these rules and shows every existing objection and hold in its
   decision prompt. It is bound by `judgement.md` paragraph 33 and merges no
   held item, no Show without its approval, no Ship without all three
   conditions, and no Ask item. Three mechanical checks, required in every Craft
   repository, enforce the rules: the hold check, which fails while a `hold` or
   `needs decision` label or a class hold applies; the lane-floor check, which
   derives the lane from the changed paths and the diff; and the evidence check.
   Until all three are required, the prose rules are interim, and paragraph 2 of
   the Rollout section applies.
9. **Shared text.** `standards/app-agents.md` gains rule 38. It names the lane;
   says when unsure the higher lane applies and that a change of lane is
   commented; states the Ship, Show and Ask conditions; makes holds block every
   merge; forbids a push to someone else's branch without consent; states the
   evidence choice and the provenance rule; and points to `judgement.md`, which
   is the living document for this RFC and changes under RFC-0000 §1.2. Rule 38
   is 1033 bytes. RFC-0072 §8 governs the size of the shared file.
10. **Keywords.** The MUST clauses in `judgement.md` and rule 38 are justified
    under RFC-0072 §2 as legal and safety limits. Merging and publishing are
    irreversible steps; holds, gates and the merge-service rules are safety
    limits on who may merge; consent and takeover are safety limits on other
    people's work; provenance, exact-head approval and the evidence choice are
    reports of what was checked; and the never-Ship list is licence, clean-room,
    secret, automation-root and process-start limits. The SHOULD clauses cover
    the expected evidence for each kind of change, scope, batch shape and labels.
    RFC-0072 §2 is not amended.

## 4. Rollout

1. Merge this RFC with `standards/judgement.md`, `standards/gate-registry.md`,
   rule 38 and the RFC-0072 and README updates. Open, in craft-contrib, a
   tracking issue for the three mechanical checks of Proposal 8, with a named
   owner. It stays open until all three are required in every Craft repository.
2. Until then the mechanical checks are prose. A Ship change is merged by a
   maintainer, by hand, after reading the changed paths and the checks against
   the list in `judgement.md` paragraph 4 and 5. Merge services do not merge
   Ship changes.
3. Repositories pick up the new `app-agents.md` through the update pull requests
   that RFC-0072 §6 describes. Each repository's `## This repository` section
   does not need to change.
4. Lane names appear in pull requests from the first merge. Nothing else is
   retroactive.
5. The product check named in Proposal 1 is required once its section is in
   `standards/pull-requests.md`. That section is not in that file yet, so until
   it merges the reviewer applies the trigger list in `judgement.md` paragraph 6
   by reading.
6. Review this RFC 60 days after it merges: keep, amend or revert, using time to
   merge per lane, reverts within 14 days, reclassifications and gate violations.

## 5. Alternatives

- **Put the full detail in `app-agents.md`.** Every task would pay for detail that
  matters on only some of them, which RFC-0072 §8 rules out.
- **Keep the rules in a separate agent-only file.** Agents already read
  `app-agents.md` on every task; a second file would be the place they miss.
- **Let agents merge anything that passes checks.** Green checks are not evidence
  of judgement, and the owner of a standing gate would have no way to stop a merge.
  The closed list and the operator's authorisation are what keep Ship from being
  that.
- **Require a maintainer on every change.** Maintainers cannot read the volume, so
  silent skipping would replace visible review.
- **Two lanes only, with Ship dropped.** Ship as now written is cheaper than
  Show in fact, with no second approver, so it is kept.
- **Land the uncontroversial rules first and the lanes later.** The holds, the
  consent rule and the evidence choice name the lanes and the lists they read,
  so they are settled together. Splitting them would put holds with no exit
  into force.
