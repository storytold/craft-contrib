# RFC-0102: No script hosts, nothing encoded, and only named programs elevate

Updates: [RFC-0072](0072-shared-agents-md.md)

Related: [craft-libs#565](https://github.com/storytold/craft-libs/issues/565), [pdfcraft#8791](https://github.com/storytold/pdfcraft/pull/8791), [craft-launcher#1737](https://github.com/storytold/craft-launcher/pull/1737)

## Summary

Adopt `standards/processes.md`, added by this RFC's pull request, as the rules for code that starts another program. Shipped code doesn't start script hosts, doesn't pass encoded commands, and nothing elevates except `msiexec`, a verified `winget.exe` and a signed helper the repository names. The shared `AGENTS.md` gets one sentence in rule 20 that links the standard.

Affects every Craft app with a Windows installer, the launcher, and storytold/craft-common-actions.

## Motivation

Twice in two months a Craft install set off Microsoft Defender:

| When | What ran | Where |
|---|---|---|
| October 2026 | Hidden, elevated PowerShell with an encoded script, for all-users downgrades | craft-launcher (`msi_batch.rs`; still on `main`) |
| November 2026 | `powershell.exe -NoP -W Hidden -C (Add-Type … DllImport("shell32") …)::SHChangeNotify(…)` after `InstallFinalize` | PdfCraft 0.23.0 MSI custom action, added by pdfcraft#1125 |

Defender blocked the second as "a malicious command line", and a user reported it against PdfCraft and VectorCraft. The script itself was harmless: it told Explorer that file associations had changed. Behaviour rules flag the pattern (a script host, a hidden window, inline P/Invoke) whatever the script does.

No written rule covered it. Rule 13 limits `unsafe` in Rust, so pdfcraft#1125 passed review as an "installer-only change". The test that guarded it was written in the same pull request and checked only that the action was sequenced. The October lesson stayed in craft-launcher's `docs/incident-2026-10-windows-antivirus.md`, which no other repository's agents read.

## Proposal

1. **Adopt `standards/processes.md`**, added by this RFC's pull request, as the rules for starting processes and elevating. It is a living document under RFC-0013 point 5. Wording fixes are ordinary PRs. Adding, removing or changing a rule needs an RFC that updates this one.
2. **Three rules use MUST or MUST NOT:**
   - shipped code doesn't start a script host;
   - a command line carries no encoded command;
   - only `msiexec.exe`, `winget.exe` (signature checked, not from `PATH`) and a signed helper named in `## This repository` run elevated, and an app or launcher never elevates itself.
3. **Shared `AGENTS.md`:** rule 20 gains one sentence, so agents meet the rule on every task:

   > Shipped code MUST NOT start a script host, pass an encoded command or elevate itself; before starting a process, read standards/processes.md.

   Rules keep their numbers, so references to them elsewhere stay valid.
4. **Enforcement:** storytold/craft-common-actions' packaging lint fails a release whose MSI has a script custom action, or an executable custom action whose executable (`Source`) or arguments (`Target`) name a script host. That lands in its own PR there.
5. **Transition:** the rules apply to new code from the day this RFC merges. Code already on `main` that breaks them MAY stay while it has an open issue in its repository, listed under "Existing code that breaks the rules" below; the issue closes when the replacement ships. Nothing new joins that list after merge.

**Size budget (RFC-0072 §8):** `standards/app-agents.md` grows from 7,993 to 8,135 bytes (+142), under 8 KiB (8,192 bytes). With RFC-0090's +114 it would be 8,249, over 8 KiB. See Open questions.

## Existing code that breaks the rules

Each item gets an issue in its repository when this RFC merges, and may stay until that issue closes (Proposal point 5):

- craft-launcher: the all-users downgrade route (`install.rs` → `msi_batch.rs`); self-elevation of the launcher exe (`msi_session.rs`); the nightly signature check (`nightly_signing.rs`, PowerShell). All three are replaced under craft-launcher#1737's plan (steps 5 and 6).
- craft-launcher: the Claude Desktop restart (`process.rs`, PowerShell with `-ExecutionPolicy Bypass`): fixed by craft-launcher#1673.
- PdfCraft: fixed by pdfcraft#8791.

## Alternatives

- **A note in each repository's `## This repository`.** That is where the October lesson lived, and it didn't spread.
- **Only the CI lint.** It catches MSI custom actions, but not process calls in Rust code, which an agent reads AGENTS.md before writing.
- **A full rule in `app-agents.md`.** It wouldn't fit the size budget, and RFC-0072 §8 sends rules that only some tasks need to a standard.

## Open questions

1. **Size budget.** If RFC-0090 merges first, the shared file goes over 8 KiB. Shorten the new sentence to "Before starting a process, read standards/processes.md" (+57 bytes), or trim RFC-0090's wording?
2. **macOS and Linux.** Rule 1 covers `osascript` and `sh -c` with a command built at run time. The launcher quits Claude Desktop on macOS with a fixed AppleScript constant. Allow fixed, compiled-in scripts on macOS, or replace them too?
