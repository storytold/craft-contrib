# RFC-0159: A terminal panel the user opens may run PowerShell

Updates: [RFC-0102](0102-no-script-hosts.md), [RFC-0072](0072-shared-agents-md.md)

Related: [filmcraft#7300](https://github.com/storytold/filmcraft/issues/7300), [craft-libs#12284](https://github.com/storytold/craft-libs/issues/12284)

`standards/processes.md` rule 1 says shipped code MUST NOT start PowerShell. That also rules out a terminal panel, where the user opens a shell, sees it and types into it. This RFC proposes one narrow exception for that case. Everything else in RFC-0102 stays as it is.

Affects: FilmCraft now, and any Craft app that later adds a terminal panel on Windows. It asks nothing of other repositories.

## 1. Where things stand

1. FilmCraft users who work with command-line tools, including command-line coding assistants, have to leave the editor for another window and find the project's folder again. filmcraft#7300 asks for a dockable terminal on Windows.
2. A terminal needs a shell. On Windows that is PowerShell or `cmd.exe`, and rule 1 names both.
3. RFC-0102 was written after Microsoft Defender flagged two Craft installs. One ran hidden, elevated PowerShell with an encoded script. The other ran a hidden `powershell.exe` with inline `Add-Type` and `DllImport` from an MSI. In both, our code ran a script the user never saw.
4. A terminal panel is the opposite case: the user asks for the shell, its output is on screen, it has no more rights than the app, and the commands are the user's own.
5. Some risk remains. Antivirus behaviour rules look at the pattern, not the intent, and a graphical app starting `powershell.exe` is part of that pattern. §2.9 therefore requires a check before release.

## 2. Decision

An app MAY start PowerShell in a terminal panel on Windows when all of these hold:

1. **Named.** The app's `## This repository` section names the terminal panel and the module that starts the shell. Nothing else in the app starts a shell.
2. **The user starts it.** Each session starts from the user's own action in the app's window, such as opening the panel or pressing Start or Restart. It MUST NOT start from an installer, at app launch, when a saved layout is restored, when a document is opened, or from automation, MCP, a script or a plug-in. In those cases the panel MAY appear with a Start button.
3. **The user sees it.** The session's output is shown in the panel. It MAY keep running while the panel is hidden, once the user has started it. The app MUST NOT use a shell for its own work.
4. **Never elevated.** The app MUST NOT ask for elevation for the shell, and MUST NOT start one while the app itself runs elevated. The panel says why.
5. **The real program.** The app starts `powershell.exe` from the system directory, or a PowerShell 7 the user installed, by full path. It MUST NOT look in `PATH`, the current folder or the document's folder.
6. **A constant command line.** The command line is fixed at build time and is the same for every session. It MAY carry one setup command in plain text, which only sets the starting folder and reports the current folder and whether a command is running. The setup command:
    1. has its full text in the source, with a comment on what each part does;
    2. MUST NOT change the execution policy or the user's profile, hide a window, use `Add-Type`, download anything, or write a file;
    3. gets values that vary, such as the starting folder, through environment variables, and uses them as data, never as code.
7. **Only the user types.** The app sends the shell only what the user types or pastes. A control the user presses, such as Choose Folder, MAY enter a command, which appears in the terminal as if typed. Automation, MCP, scripts and plug-ins MUST NOT send input to the terminal or read its text.
8. **It ends with the app.** The shell and the programs started from it end when the app ends, including after a crash.
9. **Checked against antivirus before release.** Before the first release with the panel, the release build is run on a clean, up-to-date Windows 11 with Microsoft Defender's default settings, including cloud-delivered protection: open the panel, run commands, change folder, restart the shell and close the app. The result is recorded on the pull request. If Defender raises an alert, the panel does not ship until the cause is removed. Asking users to add an exclusion is not a fix.

## 3. What changes in the standards

1. `standards/processes.md` gains rule 6, the short form of §2, and rules 1 and 2 point to it.
2. The shared rule 20 in `standards/app-agents.md` points to that exception, so an agent doesn't read an absolute ban there and an exception elsewhere.
3. RFC-0102 gets an "Updated by" line. Its register of existing breaches does not change, because this is an allowed case and not a breach.

## 4. What has been tried

1. On Windows 11 with Windows PowerShell 5.1, one constant setup command took its starting folder from an environment variable. It opened the right folder for all seven names tried, which included a space, `'`, `’`, `[x]`, `ñ`, `;`, `$(…)` and a backtick. Nothing about the folder was on the command line.
2. A throwaway program started the shell inside a job object. When that program was killed, the shell and a program started from it with `Start-Process` ended too. Without the job, that program kept running.
3. Not tried yet: the check in §2.9, PowerShell 7, and the complete setup command in a release build.

## 5. Alternatives

1. **Keep the rule as it is.** Safest for antivirus, and no app can have a terminal.
2. **Open the user's own terminal app in the document's folder.** Much smaller, but the session is outside the app. It also still starts a shell, directly or through the terminal app, so the rule would need a decision anyway.
3. **Allow the shell but no setup command.** Rule 2 would stay untouched. The panel could not follow or show the folder, and Windows PowerShell ignores a starting folder with `[x]` in its name. This is the fallback if §2.6 is not accepted or §2.9 finds that the setup causes alerts.
4. **Allow any shell the user picks.** More flexible, but `cmd.exe` and arbitrary programs are harder to check, and filmcraft#7300 does not need them.

## 6. Open questions

1. Is the setup command in §2.6 acceptable, or should the exception allow only a bare shell (§5.3)?
2. Should the exception cover FilmCraft only until a second app asks for it?
3. Should administrators be able to turn the panel off through the policies proposed in RFC-0082 (#82)?

## 7. Not in this RFC

1. The `unsafe` module for the Windows pseudoconsole. RFC-0137 §4.1 asks for a separate RFC for each Windows subsystem, and craft-libs#12284 asks where that module belongs.
2. Whether craft-libs accepts a shared terminal crate (RFC-0010).
3. `cmd.exe`, WSL and other shells, and terminals on macOS and Linux.
4. Letting agents run commands in the terminal.
