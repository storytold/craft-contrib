# Limits and persisted files

The key words MUST, MUST NOT, SHOULD, SHOULD NOT and MAY are used as in RFC 2119 and RFC 8174.

The rules for limits on input and on what a persisted file keeps, from [RFC-0138](../rfcs/0138-bounded-input-lossless-persistence.md). They apply to apps and libraries in every Craft repository; the shared `AGENTS.md` links this file. A wording fix is an ordinary pull request. Changing a rule needs a pull request decided under [RFC-0000](../rfcs/0000-decision-process.md) §1.2.

## Rules

1. **Bound the processing, not the stored data.** A limit protects memory,
   time or the interface while an input is handled. It never decides what
   stays in a file the user owns.
2. **Two kinds of limit.** A *format limit* is what a reader accepts, such
   as `stencilcraft-document`'s
   caps on pages and guides. A *soft limit* bounds work in one app and
   may be a setting (rule 6). An app never writes a file it would refuse to
   open. So a format limit is enforced at every gate that adds content
   (create, paste, import, extract, duplicate, automation). The app warns
   before the user reaches the limit, and an action that would pass it is
   refused whole. A format limit may be raised; it is lowered only with a
   migration that opens the older files.
3. **Limits sit at entry gates:** import, paste, extract, create, and
   network and automation messages. Over the limit the gate refuses the whole
   input, says which limit and by how much, and changes nothing. It does not
   take the first N and carry on. Open refuses a file over a format limit
   (rule 2), names the limit and leaves the file untouched; it is never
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
   `craft-libs/docs/settings-storage.md` already treats a file written by a newer build, or
   a failed migration, this way. Moving a broken file aside, as that
   document does for a TOML syntax error, keeps it and is allowed.
5. **Truncation is allowed only** for lists whose meaning is to forget
   (recent items, history), and for reading a foreign file that is not
   written back over its source. The code says which.
6. **A limit is a named constant with an owner and a reason,** documented
   where it is defined and listed in the pull request. A limit a user can
   reasonably need to raise is a setting, and the warning names it.
7. **Tests.** Each persisted list under a soft limit has a load-then-save
   test with more entries than the limit, checking that nothing is lost. Each
   persisted file has a test one byte over its read ceiling, checking that the
   file is unchanged after the app runs and saves. Refusing over a format
   limit (rule 2) and cutting a list that exists to forget (rule 5) are gates.
   A test for a gate follows the keep rule in [testing.md](testing.md): a
   refusal that is one comparison gets no boundary test, and a gate that
   interacts with other state does.
8. **Cost.** Work at a gate is linear, or near-linear, in the input: identities
   are computed once and indexed. A gate that is quadratic in a hostile input is
   a defect even with a limit, because the limit may be raised.
