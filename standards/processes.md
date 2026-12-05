# Starting processes and elevating

The key words MUST, MUST NOT, SHOULD, SHOULD NOT and MAY are used as in RFC 2119 and RFC 8174.

The rules for code that starts another program, from [RFC-0102](../rfcs/0102-no-script-hosts.md), in short form. They apply to apps, the launcher, installers (MSI custom actions, package scripts) and helpers in every Craft repository; the shared `AGENTS.md` links this file. They don't apply to CI workflows, test scripts, test code or developer tooling such as `xtask`, which never ship. A wording fix is an ordinary pull request. Changing a rule needs an RFC that updates RFC-0102.

## Rules

1. **No script hosts.** Shipped code MUST NOT start a script host or a proxy loader that runs code by name: PowerShell (`powershell.exe`, `pwsh`), `cmd.exe /c`, `wscript`, `cscript`, `mshta`, `rundll32` or `regsvr32`, and on macOS and Linux `osascript`, `sh -c` or `bash -c` with a command built at run time. Call the API directly, or start the real program with its arguments as a list.
2. **Nothing encoded.** A command line MUST NOT carry an encoded or compressed command (`-EncodedCommand`, base64 payloads) or code to be evaluated.
3. **Elevation.** On Windows, only these MAY run elevated: `msiexec.exe`, `winget.exe` from the App Installer package (its Microsoft signature checked, never resolved from `PATH`), and a signed helper of our own that `## This repository` names. On every platform, an app or launcher MUST NOT elevate itself. Elevation on macOS and Linux is RFC-0102's open question 2.
4. **Programs by full path.** On Windows, a system program SHOULD be started by the path from the system directory API, not by name through `PATH`.
5. **Windows without a window.** A console program MAY be started without a console window (`CREATE_NO_WINDOW`) when the user sees its result in our UI. A window hidden on purpose is never a reason to break rules 1–3.

## Existing code

Code on `main` when RFC-0102 merged that breaks rules 1–3 MAY stay while it has an open issue listed in RFC-0102 ("Existing code that breaks the rules"). New code MUST follow the rules.

## Why

Antivirus behaviour rules treat hidden, elevated or encoded script hosts as malware, whatever the script does. Users see a security alert and the install fails. This happened twice: the launcher's elevated PowerShell in October 2026, and PdfCraft 0.23.0's MSI custom action in November 2026. The unsafe-code rule didn't catch the second, because the risk was in an installer string, not in Rust.

## Checks

- storytold/craft-common-actions' MSI lint (`actions/msi-lint`, run by `release.yml`) fails a release whose MSI has, at least, a script custom action, or an executable custom action whose `Source` or `Target` names a script host. Its README lists everything it checks.
- A reviewer SHOULD treat a new `Command::new`, `ShellExecute`, `CreateProcess` or custom action as a change that needs these rules checked.
