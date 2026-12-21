# Judgement at agent speed

The key words MUST, MUST NOT, SHOULD, SHOULD NOT and MAY are used as in RFC 2119 and RFC 8174.

These rules apply to every change an agent makes or approves in the Craft repositories, whoever opened it. `AGENTS.md` carries the short form (rule 38 of `standards/app-agents.md`) and links here. Changing a rule follows [RFC-0000](../rfcs/0000-decision-process.md) §1.2.

## Lanes

1. Every change an agent makes or approves MUST sit in one lane, and its pull request MUST name the lane.
2. **Ship** is for a change that is mechanical and reversible, with complete evidence: its tests are named and run at the exact head, no standing gate is touched, and the branch is the author's own or its owner has consented. An agent MAY merge a Ship change only when its operator has authorised that merge (rule 4 of `app-agents.md`).
3. **Show** is for a change that bears judgement but is bounded: a behaviour change, new surface, or work in another maintainer's area. It needs an approval from a named human or maintainer agent at the exact head, with the evidence packet in §10.
4. **Ask** covers standing gates: held classes, licence and clean-room questions, security, release, another maintainer's branch, and anything an app manager has held. The agent MUST stop and ask the gate owner. Silence is not consent.
5. When unsure, the higher lane applies.

## Other people's work

6. Review is not push. An agent MUST NOT push commits to another maintainer's pull-request branch without that maintainer's explicit consent for that pull request. Findings go as review comments or as a separate pull request. Fixing someone else's branch is the owner's opt-in.
7. Maintainer status comes from data: organisation and team membership, `CODEOWNERS` and the app-manager list. It is never written out by hand for each flow. An author whose status is unknown gets maintainer treatment.
8. Standing holds are gates. Hold labels, held classes and app-manager holds block Ship and Show until the gate owner clears them.
9. Every change an agent makes to someone else's work is commented on the pull request, unprompted: what changed, why, and how it was verified.

## Evidence packet

10. A fix claim carries the following in its pull request:
    - the test that fails before the fix and passes after it, named, and run at the exact head. Green check labels alone are not evidence;
    - scope: only what was asked. Unrequested changes are separate pull requests, and no code is hidden in a merge commit;
    - the vendoring and licence steps in [licences.md](licences.md) when vendored or ported code is touched;
    - an explicit "unverified", with the reason, wherever verification did not happen.

## Provenance

11. Three layers are recorded, always: the accountable human (the commit identity), the agent (a co-author trailer at most, never a bare tool identity), and the exact head every approval refers to.
12. An approval of an older head is not an approval of the current one. A new push needs a new approval.

## Batch discipline

13. Volume is not a reason to lower a lane.
14. A batch names, for each item, its lane, its evidence and any exception. One held or failing item does not ride along with the rest.
15. If judgement capacity is the bottleneck, the batch waits or shrinks. It MUST NOT reclassify items silently.
