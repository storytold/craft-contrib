# RFC-0008: Triage, labels and priority

Related: storytold/craft-libs#119, storytold/gridcraft#894.

## Summary

Write down what the triage labels mean, so they mean the same thing in every
craft app. Two bots label issues today. The Ticket Relay triage bot
(`ticket-craft[bot]`, "TicketCraft") sets most of the labels below, plus
priority. AutoCraft (`autocraft-bot[bot]`) sets a type label and two flags on
the apps where it is switched on. This RFC defines all of these, adds a
difficulty label, states how priority is decided, and says who closes issues.

## Motivation

New issues arrive faster than anyone can read them. Without shared labels,
contributors pick issues at random, easy issues get several PRs while real
breakage waits, and issues that are already fixed, duplicates or design
questions eat time.

The bots already label new tickets and issues, which helps. But the labels
can't yet tell a report from code reading alone apart from a failure users
actually hit: some code-audit findings with no reproduction are marked
critical, while data loss in a normal workflow or a broken core tool sits at
the same level or lower. People already build priority lists from these
labels, so they need a written meaning.

## Proposal

1. **Existing labels keep their names** and mean:
   - `duplicate`: the same problem as an earlier issue, which is linked;
   - `regression`: a problem that was fixed before and is back;
   - `needs info`: a real report that is missing what is needed to act
     (steps, expected vs. actual, version, OS, sample file);
   - `multiple issues`: the issue reports several separate problems. A single
     feature request described in several parts is one issue, not several;
   - `shared`: the problem affects several apps (a shared component or the
     installer);
   - `support`: not a development issue (how-to, installation, account);
   - `in progress`: an open PR already works on this problem, and it is
     linked. Check it before starting (RFC-0003 and
     [standards/claims.md](../standards/claims.md));
   - `spam`, `no action needed`: as named;
   - `fixed`: the problem no longer happens on `main`; the fixing PR or commit
     is linked in a comment, which also says whether it is in a release yet;
   - `backlog`: kept open but not planned now: a vague request, a wishlist
     idea, or a very large ask with little reach;
   - `needs decision`: a maintainer must make a product or scope call. Nobody
     merges, closes or replaces the item until a maintainer removes the label;
   - `security`: a real security hole is fixed or reported, or the item is
     security hardening. A crash or hang on a malformed file is a bug, not
     `security`. A suspected vulnerability that is not fixed yet is reported
     privately, not worked through on a public issue with this label;
     [RFC-0133](https://github.com/storytold/craft-contrib/pull/133) is
     settling that process;
   - `ignored claim`: set by a maintainer on a PR, with a warning, as
     [standards/claims.md](../standards/claims.md) describes. It is added to
     every repository with the first claim warning, so one search finds it.
2. **Type** (set by AutoCraft, one per item): `bugfix`, `performance`,
   `missing feature`, `small extra`, `plugin candidate`, `infra`, with the
   meanings in AutoCraft's rules. On apps where AutoCraft sets the type,
   TicketCraft stops setting `bug` and `enhancement`, so an issue doesn't carry
   two labels that say the same thing.
3. **Difficulty**, one per bug: `difficulty: trivial`, `difficulty: easy`,
   `difficulty: medium`, `difficulty: hard`. "Easy" means a clear cause found
   in the code, a fix in one place, and a test. This lets newcomers find a
   first issue and lets experienced contributors leave easy ones to them. The
   prefix keeps `medium` apart from `priority: medium`. No bot sets it yet;
   TicketCraft can add it as a label group, and a person may set it by hand
   now. The existing `fixed` label covers "already fixed"; no new label is
   created.
4. **Priority** (`priority: critical`, `high`, `medium`, `low`, set by
   TicketCraft) weighs four things (suggested by @FredApps):
   - **Impact**: what goes wrong. Lost or corrupted work is worst, then a
     crash or hang, then a broken tool, then wrong output, then cosmetics.
   - **Reachability**: how a user gets there. A normal workflow counts most;
     an unusual file or setting less. A file someone else can send you
     (crafted PSD, SVG, PDF) still counts: a crash or memory blow-up on open
     can be a security problem.
   - **Evidence**: a reproduced failure counts more than a finding from
     reading code. Code-audit findings start one level lower until reproduced.
   - **Workaround**: if there is an easy one, one level lower.

   AutoCraft ranks internally from P0 to P4 and does not write these labels to
   GitHub: P0 is critical, P1 high, P2 medium, P3 low, and P4 is `backlog`.

   Levels, as a guide:
   - **critical**: lost or corrupted work, or a crash or hang, in a normal
     workflow; a reproduced crash from a file a user can be sent; a confirmed
     security hole; the app does not start or install;
   - **high**: a core tool broken or unusable; a regression; corruption
     reachable only with unusual files; credible but unreproduced
     resource-exhaustion findings;
   - **medium**: works with a workaround, layout problems, single-language
     bugs, an important improvement;
   - **low**: cosmetic, wording, internal or test-only issues, questions.

   A regression that also loses work or crashes in a normal workflow is still
   critical, by impact. A `security` issue is ranked one level higher than it
   would be without the label. Before ranking an issue, check whether part of
   it is already fixed on `main`, and rank only what is left.

   Condensed guide for the Ticket Relay console ("What each priority means",
   under its 1,500-character limit):

   ```
   - critical: lost or corrupted work, or a crash or hang, in a normal workflow; a reproduced crash from a file a user can be sent; a security hole; the app does not start or install.
   - high: a core tool broken or unusable; a regression; corruption reachable only with unusual files; credible but unreproduced crash or memory findings.
   - medium: works with a workaround, layout problems, single-language bugs, an important improvement.
   - low: cosmetic, wording, internal or test-only, questions.
   Weigh impact, how a normal user reaches it, whether it was reproduced (a code-reading finding starts one level lower) and whether an easy workaround exists (one level lower). If part is already fixed on main, rank only what is left.
   ```
5. **Before labelling a bug**, check recent commits on `main` and search for
   duplicates within the same app; label `fixed` or `duplicate` with a link
   instead. A problem that also shows up in another app gets `shared` and a
   link, not `duplicate`.
6. **Issues with several problems** get `multiple issues` and a comment listing
   the parts. The reporter or a maintainer opens one issue per problem, so each
   can be claimed and closed on its own. The bots don't split issues
   themselves.
7. **The bots label, people decide.** Automatic labels and comments are fine:
   a wrong label costs little and anyone can point it out in a comment. A label
   a person set or removed by hand wins: the bot doesn't change it back. The
   bots never remove a label and never close a PR.

   Closing:
   - TicketCraft may close an issue it labels `support`, `no action needed` or
     `spam`, only above its confidence threshold, with a comment that says why
     and how to reopen it.
   - `duplicate`, `fixed`, `regression`, `shared` and `in progress` are never
     closed by a bot.
   - A person closes a confirmed duplicate (with a link), an issue verified
     fixed on `main` (the comment links the fix and says whether a release has
     it), and anything the bot didn't close. Someone with the Triage role may
     do these simple closes; anything disputed or security-related goes to a
     maintainer (the [glossary](../README.md#glossary) defines both roles).
     AutoCraft closes only when a maintainer with write access tells it to, and
     then acts as that person.
   - Every close comment says why.

## Alternatives

- **Priority only from maintainers.** Accurate, but maintainers are the
  bottleneck already.
- **No difficulty label.** Then every contributor re-reads the same issues to
  find something they can do.
- **The bot only suggests every close.** Safest against a wrong close, but
  TicketCraft already closes `support`, `no action needed` and `spam` above
  its confidence threshold, and switching those modes to suggest-only would
  put every such close back on people. The close comment that says why and
  how to reopen covers the risk of a wrong close.

## Open questions

- Resolved: `fixed` is closed by a person once the fix is verified on `main`;
  the comment says whether it is released.
- Resolved: colours reuse the priority gradient of storytold/craft-libs#119
  (critical `b60205`, high `e05d44`, medium `f4a29b`, low `fbe1de`);
  `needs decision` is `284c7a`; AutoCraft's type colours stay. A one-time
  label sync sets them, because the bots only colour labels they create.
  AutoCraft's `security` also uses `b60205`, so it moves to another colour.
