# RFC-0138: Limits bound what we process, never what the user saved

Updates: [RFC-0072](0072-shared-agents-md.md)

`house-rules-rust.md` §1 says to treat input as hostile and to bound
allocations. `craft-libs/docs/settings-storage.md` says a save keeps what
the app does not understand. Nothing says how both hold at once, so each
author decides alone. In storytold/stencilcraft#200 that went wrong twice
in a row; this RFC writes the rule down.

## 1. Where it comes from

1. In StencilCraft#200 an agent capped the saved profile library at 1000
   entries, a sound defence against a hostile or runaway file. The cap was
   applied on load: entries past it were discarded, and the next save wrote
   the shorter list over the user's file. A read followed by a write lost
   data.
2. The fix swung the other way. With the cap removed everywhere, importing a
   file of several thousand profiles froze the window, because the import
   compared every entry with every other and was quadratic.
3. Both mistakes had one cause: a single number applied at one place, with
   no rule about which of three different situations it served: refusing
   hostile input, bounding the work, and deciding what stays in a file.
4. The StencilCraft maintainer decided the policy for profiles on
   storytold/stencilcraft#200: a limit guards the entry gates only, and
   loading and saving never trim. This RFC asks whether it is the policy for
   every app.

## 2. What the libraries already do

Read on 2026-12-15 in craft-libs; not an exhaustive survey.

1. `stencilcraft-document` validation rejects the whole document over its
   caps and names the cap: `pages: more than 100`, `guides: more than 1000`,
   `groups: more than 100000` (`DocError::Model`, `canvas.rs`). It does not
   truncate and carry on.
2. `document-bundle` fails the open when entries or expanded bytes pass its
   limits. Only an optional proxy preview over 1 MiB is skipped, which loses
   nothing the user saved.
3. The recent-files list is cut to `MAX_RECENT_FILES` (10).
   `settings-storage.md` names this merge rule: "a recent list ... cut to its
   limit". Forgetting the oldest is what a recent list means.
4. The DOCX reader cuts freeform paths with `take(MAX_PATHS)`. That reads a
   foreign file into memory; the original stays on disk and is not written
   back.
5. The web settings store reads an item over 4 MB as absent, and the next
   save replaces it (`settings-storage.md`, "Settings on the web"). A save
   over the cap fails and keeps the old item. This is a platform quota. It
   is the one place found where a read then a save loses data. Tracked in
   storytold/craft-libs#9645.

The pattern: user content is rejected whole at the gate; truncation appears
only for lists that exist to forget, and when reading a foreign file that is
not written back.

## 3. Decision

1. **Adopt `standards/limits.md`,** added by this RFC's pull request, as the
   rules for limits and persisted files. In short: a limit bounds what an app
   processes, never what the user saved; an input over a limit is refused
   whole at the gate; loading and saving keep every entry. It is a living
   document under RFC-0000 §1.2.
2. **Shared `AGENTS.md`:** rule 13 gains one sentence, so agents meet the
   rule on every task:

   > A limit SHOULD bound what the app processes, never what the user saved; before adding a limit or changing what a persisted file keeps, read standards/limits.md.

   It joins rule 13, which already says non-test code should not panic, so
   rules keep their numbers. The full text stays out of the shared file
   (RFC-0072 §8).

## 4. What this asks of each app

1. Review the limits it already has against rules 2 to 5 of
   `standards/limits.md`. A limit applied on load to data the app later saves
   is the case to look for.
2. Add the tests in rule 7 of that standard for the persisted lists
   it has. This RFC does not ask for a sweep: an app does it when it next
   touches the list.

## 5. Alternatives considered

1. **Take the first N and report the rest.** Rejected for user content: the
   user cannot tell which entries were dropped, and a later save makes the
   loss permanent. It remains allowed for the cases in rule 5
   of the standard.
2. **No limits.** Rejected: a hostile or runaway file then has no bound on
   memory or time, against `house-rules-rust.md` §1.

## 6. Not in this RFC

1. How long loads stay responsive. A load or import that can exceed about
   100 ms on realistic input should be incremental, cancelable and report
   progress. That is a change to each parser in craft-libs, and the web target
   has limited threads. It needs its own RFC.
2. The web 4 MB item behaviour (§2.5) breaks rule 4 of the standard. Its
   fix is tracked in storytold/craft-libs#9645 and is not part of this RFC.
3. Any change to an existing limit in craft-libs. Those checked already
   follow rule 3 of the standard.
