# RFC-0102: No script hosts, nothing encoded, and only named programs elevate

Updates: [RFC-0072](0072-shared-agents-md.md)

Related: [craft-libs#565](https://github.com/storytold/craft-libs/issues/565), [pdfcraft#8791](https://github.com/storytold/pdfcraft/pull/8791), [craft-launcher#1737](https://github.com/storytold/craft-launcher/pull/1737)

## Summary

Adopt `standards/processes.md`, added by this RFC's pull request, as the rules for code that starts another program. Shipped code doesn't start script hosts, doesn't pass encoded commands, and on Windows nothing elevates except `msiexec`, a verified `winget.exe` and a signed helper the repository names. The shared `AGENTS.md` gets one sentence in rule 20 that links the standard.

Affects every Craft app with a Windows installer, the launcher, and storytold/craft-common-actions.

## Motivation

Twice in two months a Craft install set off Microsoft Defender:

| When | What ran | Where |
|---|---|---|
| October 2026 | Hidden, elevated PowerShell with an encoded script, for all-users downgrades | craft-launcher (`msi_batch.rs`; on `main` when this RFC was written) |
| November 2026 | `powershell.exe -NoP -W Hidden -C (Add-Type … DllImport("shell32") …)::SHChangeNotify(…)` after `InstallFinalize` | PdfCraft 0.23.0 MSI custom action, added by pdfcraft#1125 |

Defender blocked the second as "a malicious command line", and a user reported it against PdfCraft and VectorCraft. The script itself was harmless: it told Explorer that file associations had changed. Behaviour rules flag the pattern (a script host, a hidden window, inline P/Invoke) whatever the script does.

No written rule covered it. Rule 13 limits `unsafe` in Rust, so pdfcraft#1125 passed review as an "installer-only change". The test that guarded it was written in the same pull request and checked only that the action was sequenced. The October lesson stayed in craft-launcher's `docs/incident-2026-10-windows-antivirus.md`, which no other repository's agents read.

## Proposal

1. **Adopt `standards/processes.md`**, added by this RFC's pull request, as the rules for starting processes and elevating. It is a living document under RFC-0013 point 5. Wording fixes are ordinary PRs. Adding, removing or changing a rule needs an RFC that updates this one.
2. **Three rules use MUST or MUST NOT:**
   - shipped code doesn't start a script host;
   - a command line carries no encoded command;
   - on Windows, only `msiexec.exe`, `winget.exe` (signature checked, not from `PATH`) and a signed helper named in `## This repository` run elevated; on every platform, an app or launcher never elevates itself.
3. **Shared `AGENTS.md`:** rule 20 gains one sentence, so agents meet the rule on every task:

   > Shipped code MUST NOT start a script host, pass an encoded command or elevate itself; before starting a process, read standards/processes.md.

   Rule 20 is the shared file's security rule, and the sentence joins it instead of a new rule 23 so rules keep their numbers and references to them elsewhere stay valid.
4. **Enforcement:** storytold/craft-common-actions' MSI lint, run by its release workflow, fails a release whose MSI has, at least, a script custom action, or an executable custom action whose executable (`Source`) or arguments (`Target`) name a script host. It lands in its own PR there (storytold/craft-common-actions#485), which also checks property values, searches, script files and `%ComSpec%`.
5. **Transition:** the rules apply to new code from the day this RFC merges. Code already on `main` that breaks them MAY stay while it has an open issue in its repository, listed under "Existing code that breaks the rules" below; the issue closes when the replacement ships. Nothing new joins that list after merge.

**Size budget (RFC-0072 §8):** `standards/app-agents.md` grows from 7,993 to 8,135 bytes (+142). RFC-0072 says "under 8 KB, measured in bytes" without saying whether KB is 1,000 or 1,024 bytes. Read as 8,192 bytes, this fits; read as 8,000, the file is already within 7 bytes of the limit, so any addition goes over. Other open PRs that edit the file (RFC-0090 at +114, and #105, #108 and #110) meet the same question. See Open questions.

## Existing code that breaks the rules

This list is the register of allowed existing breaches. The RFC's author opens an issue in the repository for each item when this RFC merges; the item may stay until that issue closes (Proposal point 5):

- craft-launcher: the all-users downgrade route (`install.rs` → `msi_downgrade.rs`, `msi_batch.rs`); self-elevation of the launcher exe (`msi_session.rs`); the nightly signature check (`nightly_signing.rs`, PowerShell). All three are replaced under the plan in craft-launcher#1737 (steps 5 and 6).

The Claude Desktop restart (craft-launcher#1673) and PdfCraft's custom action (pdfcraft#8791) were fixed before this RFC and need no issue.

## Alternatives

- **A note in each repository's `## This repository`.** That is where the October lesson lived, and it didn't spread.
- **Only the CI lint.** It catches MSI custom actions, but not process calls in Rust code, which an agent reads AGENTS.md before writing.
- **A full rule in `app-agents.md`.** It wouldn't fit the size budget, and RFC-0072 §8 sends rules that only some tasks need to a standard.

## Open questions

1. **Size budget.** Does RFC-0072 §8's "8 KB" mean 8,000 or 8,192 bytes? If 8,192, state it in a wording fix to §8; this RFC then fits, and the shorter sentence "Before starting a process, read standards/processes.md" (+56 bytes) leaves room for RFC-0090. If 8,000, the shared file needs trimming before any RFC adds to it.
2. **macOS and Linux.** Rule 1 covers `osascript` and `sh -c` with a command built at run time, and rule 3's list of elevated programs is Windows only. The launcher uses fixed, compiled-in scripts on both:
   - it quits Claude Desktop on macOS with a fixed AppleScript constant (`process.rs`, `osascript`);
   - on Linux it runs fixed `/bin/sh -c` scripts as root through `pkexec` to copy and remove system-wide installs (`install.rs` `run_as_root`, `root_record.rs`), and the system package manager (`apt-get`, `dnf`, `zypper`, `rpm`, `pacman`, `dpkg`) as root the same way.

   Allow fixed, compiled-in scripts and `pkexec` with a fixed command, or replace them and name an allowed elevation route per platform? Until this is settled they aren't breaches, and they join "Existing code that breaks the rules" if the answer is to replace them.
