# RFC-0138: Limits bound what we process, never what the user saved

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
   storytold/stencilcraft#200 (option A below). This RFC asks whether it is
   the policy for every app.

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

1. **Bound the processing, not the stored data.** A limit protects memory,
   time or the interface while an input is handled. It never decides what
   stays in a file the user owns.
2. **Two kinds of limit.** A *format limit* is what a reader accepts, such
   as the document caps in §2.1. A *soft limit* bounds work in one app and
   may be a setting (§3.6). An app never writes a file it would refuse to
   open. So a format limit is enforced at every gate that adds content
   (create, paste, import, extract, duplicate, automation). The app warns
   before the user reaches the limit, and an action that would pass it is
   refused whole. A format limit may be raised; it is lowered only with a
   migration that opens the older files.
3. **Limits sit at entry gates:** import, paste, extract, create, and
   network and automation messages. Over the limit the gate refuses the whole
   input, says which limit and by how much, and changes nothing. It does not
   take the first N and carry on. Open refuses a file over a format limit
   (§3.2), names the limit and leaves the file untouched; it is never
   rewritten.
4. **Loading and saving are lossless for soft limits.** Reading user data and
   writing it back keeps every entry, including entries over a soft limit,
   entries that cannot be read, and a value of an unexpected shape. A stored
   value above a soft limit gets a warning and keeps working. Order is kept
   where the format allows it. Each persisted file has a read ceiling in
   bytes, set far above any soft limit so that realistic data never reaches
   it. A file above the ceiling, or one that cannot be parsed, is not loaded
   and not saved over. The app names the file and the ceiling, and keeps the
   store read-only on defaults until the user moves or replaces the file.
   `settings-storage.md` already treats a file written by a newer build, or
   a failed migration, this way. Moving a broken file aside, as that
   document does for a TOML syntax error, keeps it and is allowed.
5. **Truncation is allowed only** for lists whose meaning is to forget
   (recent items, history), and for reading a foreign file that is not
   written back over its source. The code says which.
6. **A limit is a named constant with an owner and a reason,** documented
   where it is defined and listed in the pull request. A limit a user can
   reasonably need to raise is a setting, and the warning names it.
7. **Tests.** Each limit has a test at N and N+1 at its gate. Each persisted
   list has a load-then-save test with more entries than its limit, checking
   that nothing is lost. Each persisted file has a test one byte over its
   read ceiling, checking that the file is unchanged after the app runs and
   saves. A test must fail when the behaviour it names is reverted, and when
   it is applied too widely.
8. **Cost.** Work per entry at a gate is linear in the input: identities are
   computed once and indexed. A gate that is quadratic in a hostile input is
   a defect even with a limit, because the limit may be raised.

## 4. What this asks of each app

1. Review the limits it already has against §3.2 to §3.5. A limit applied on
   load to data the app later saves is the case to look for.
2. Add the §3.7 tests for the persisted lists it has. This RFC does not ask
   for a sweep: an app does it when it next touches the list.
3. Where the rule lives (a section of `house-rules-rust.md`, a new
   `standards/` document, or `app-agents.md`) is for maintainers to say; see
   the open questions.

## 5. Alternatives considered

1. **Take the first N and report the rest.** Rejected for user content: the
   user cannot tell which entries were dropped, and a later save makes the
   loss permanent. It remains allowed for the cases in §3.5.
2. **No limits.** Rejected: a hostile or runaway file then has no bound on
   memory or time, against `house-rules-rust.md` §1.

## 6. Not in this RFC

1. How long loads stay responsive. A load or import that can exceed about
   100 ms on realistic input should be incremental, cancelable and report
   progress. That is a change to each parser in craft-libs, and the web target
   has limited threads. It needs its own RFC.
2. The web 4 MB item behaviour (§2.5) breaks §3.4. Its fix is tracked in
   storytold/craft-libs#9645 and is not part of this RFC.
3. Any change to an existing limit in craft-libs. Those checked already
   follow §3.3.
