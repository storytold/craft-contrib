# RFC-0150: Judgement at agent speed

Updates: [RFC-0072](0072-shared-agents-md.md) (`standards/app-agents.md`)

## Summary

Every change an agent makes or approves sits in one of three lanes, named in
its pull request: **Ship** (mechanical, reversible, with complete evidence),
**Show** (judgement-bearing but bounded, approved at the exact head with an
evidence packet) and **Ask** (standing gates and other maintainers' work,
decided by the gate owner). The shared rules gain one compressed rule,
rule 38 of `standards/app-agents.md`, and the detail goes in a new standard,
`standards/judgement.md`.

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
   pull request names the lane.
   - **Ship**: mechanical and reversible, with complete evidence. Its tests are
     named and run at the exact head, no standing gate is touched, and the branch
     is the author's own or its owner has consented. An agent may merge a Ship
     change only when its operator has authorised that merge, as rule 4 of
     `app-agents.md` already requires.
   - **Show**: judgement-bearing but bounded (a behaviour change, new surface,
     another maintainer's area). It needs an approval from a named human or
     maintainer agent at the exact head, with the evidence packet of
     `standards/judgement.md`.
   - **Ask**: standing gates (held classes, licence and clean-room questions,
     security, release, another maintainer's branch, app-manager holds). The
     agent stops and asks the gate owner. Silence is not consent.
   - When unsure, the higher lane applies.
2. **Other people's work.** Review is not push. An agent does not push commits
   to another maintainer's pull-request branch without that maintainer's explicit
   consent for that pull request. Maintainer status comes from organisation and
   team membership, `CODEOWNERS` and the app-manager list, never from a list kept
   per flow; an author whose status is unknown gets maintainer treatment. Standing
   holds block Ship and Show until the gate owner clears them. Every change an
   agent makes to someone else's work is commented on that pull request,
   unprompted, with what changed, why, and how it was verified.
3. **Evidence packet.** A fix claim carries, in its pull request, the test that
   fails before and passes after (named and run at the exact head; green labels
   are not evidence), a scope limited to what was asked, the vendoring and
   licence steps when vendored code is touched, and an explicit "unverified" with
   its reason wherever verification did not happen.
4. **Provenance.** Three layers are recorded every time: the accountable human
   (commit identity), the agent (a co-author trailer at most, never a bare tool
   identity), and the exact head every approval refers to. An approval of an
   older head is not an approval.
5. **Batch discipline.** Volume is not a reason to lower a lane. A batch names
   the lane, evidence and exceptions of each item, and one held or failing item
   does not ride along with the rest. If judgement capacity is the bottleneck, the
   batch waits or shrinks; it does not reclassify silently.
6. **Shared text.** `standards/app-agents.md` gains rule 38, a compressed form of
   points 1-4 and 5's rule against silent reclassification, and points to
   `standards/judgement.md` for detail. `judgement.md` is the living document
   for this RFC and changes under RFC-0000 §1.2.
7. **Size.** Rule 38 adds about 650 bytes to `app-agents.md`. RFC-0072 §8 asks
   that the shared file stay minimal and has no byte limit (it replaced one in
   [d6f6dfe](https://github.com/storytold/craft-contrib/commit/d6f6dfe)). The
   shared file is 8734 bytes after this change, up from 8089. Any future byte
   limit is an RFC-0072 amendment, not part of this one.

## Rollout

1. Merge this RFC with `standards/judgement.md` and the rule 38 change.
2. Repositories pick up the new `app-agents.md` through the update pull requests
   that RFC-0072 §6 describes. Each repository's `## This repository` section
   does not need to change.
3. Lane names appear in pull requests from the first merge. Nothing else is
   retroactive.

## Alternatives

- **Put the full detail in `app-agents.md`.** Every task would pay for detail that
  matters on only some of them, which RFC-0072 §8 rules out.
- **Keep the rules in a separate agent-only file.** Agents already read
  `app-agents.md` on every task; a second file would be the place they miss.
- **Let agents merge anything that passes checks.** Green checks are not evidence
  of judgement, and the owner of a standing gate would have no way to stop a merge.
- **Require a maintainer on every change.** Maintainers cannot read the volume, so
  silent skipping would replace visible review.
