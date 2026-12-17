# RFC-0111: Running a copyleft program the user installed

Updates: [RFC-0072](0072-shared-agents-md.md)

Related: storytold/photocraft#9471 (File › Edit in Raw Editor and Develop in Raw Editor, which hand
a raw file to darktable or RapidRAW).

## Summary

A Craft app may start a program the user installed and chose, as a separate process, whatever that
program's licence, including GPL and AGPL. The app never links, bundles, ships, downloads or
installs the program, talks to it only through its command line, files and exit status, and works
fully without it. Only the user chooses the program; automation cannot. The app drives the program
only through its public, documented interface, learned without reading its source.

## Motivation

[`standards/clean-room.md`](../standards/clean-room.md) §1.4 lets copyleft tools such as ffmpeg run
as separate processes in tests, and says we MUST NOT link, bundle or ship them. It says nothing
about a shipped app starting a copyleft program that the user installed themselves. Reviewers read
that silence differently, so the question comes back on every pull request that meets it.

storytold/photocraft#9471 is the first. It adds File › Edit in Raw Editor, which opens a raw file in
darktable (GPL-3.0) or RapidRAW (AGPL-3.0), and File › Develop in Raw Editor, which runs the
editor's command-line export and opens the 16-bit TIFF it writes. The user picks the editor in
Preferences. The pull request adds no dependency, and its review found the process handling sound,
but it was held until this question is decided.

The same need will come from any app that wants to hand a file to a tool the user already uses:
another raw developer, a converter, an external image or text editor. One rule, written once, keeps
the answer the same in every app.

This is a conservative policy, not legal advice. Our reading is that a program run as a separate
process, exchanging files and command-line arguments with ours, is a separate program, as the
[GNU GPL FAQ on aggregation](https://www.gnu.org/licenses/gpl-faq.html#MereAggregation) describes,
and that we distribute nothing of it. AGPL section 13 concerns users of a modified version over a
network; the app neither modifies nor serves the program. Owners can get legal advice, and decide
when a case is unclear, as [RFC-0029](0029-other-companies-names.md) does for names.

## Proposal

### 1. What is allowed

An app MAY start a program the user installed, as a separate process, whatever its licence, when
all of these hold:

1. **Nothing of it is ours to ship.** The app does not link it, load its libraries or plug-ins,
   bundle it, vendor any of its code, download it or install it. Packages, installers and release
   archives do not contain it.
2. **The user chose it.** The program's location comes from a setting only the user changes, in the
   app's own interface. The app does not search the disk or the `PATH` for it on its own.
3. **Arm's length.** The app and the program exchange only command-line arguments, files and exit
   status (and the program's own output text, for error messages). No shared memory, no plug-in or
   library interface, no in-process calls.
4. **Optional.** The app works fully without the program. A feature that needs it is shown as
   unavailable, with the reason, until the user sets it up, and in builds that cannot start
   programs (web) it reports that it is not available there.

### 2. Who may choose the program

The setting that names the program is the user's alone. The automation interface, the MCP server,
scripts and plug-ins MUST NOT set or change it; the app refuses such a change.

Automation MAY run an already-configured program through a registered command. The program can
read and write files outside the folders an agent is confined to, so it must not become a way
around them. When automation starts the program:

1. Every file argument, input and output, MUST be inside the folders that agent may already use.
   The app checks this before it starts the program, and refuses the command otherwise.
2. Automation MUST NOT pass options or free text to the program's command line. The app builds
   every argument itself; automation supplies only the command's own typed parameters, such as
   which file to open.

### 3. Where the interface comes from

1. The app drives the program only through its public documentation: its user manual, manual pages,
   and the usage text the program itself prints. A pull request cites the page for each option it
   uses.
2. An option the documentation does not describe SHOULD NOT be used. If one is needed, the pull
   request says so, and the app treats it as able to change in any release: it checks the result
   and reports a clear error rather than assuming it worked.
3. §1.4 still applies: no one writing the integration reads the program's source, whatever its
   licence. Running the program with our own inputs to see what it does is allowed.

### 4. Running it safely

1. The program runs without a shell, from an argument list. File arguments are absolute paths, so
   none can be read as an option.
2. A long-running call can be cancelled by the user and has a time limit; when either ends it, the
   program is stopped and nothing it wrote is opened.
3. Whatever the program writes is untrusted input, read by our own readers with their usual limits,
   as a file the user opened would be.
4. A failure names the program and gives its exit status and the end of its error output. It is
   never shown as success ([`app-agents.md`](../standards/app-agents.md) rule 15).

### 5. Names and notices

Naming the program in the setting, its help and error messages is a factual compatibility statement
under RFC-0029. Our own menu items and features keep our own names. Since nothing of the program is
distributed, it gets no `ATTRIBUTION.md` row or `NOTICE` entry; the help text says it is a separate
program under its own licence, and where its project publishes it.

### 6. Changes to the standards

`standards/clean-room.md` §1.4 gains a sentence after the one about tests:

> An app MAY also start a copyleft program the user installed and chose, as a separate process, under [RFC-0111](../rfcs/0111-user-installed-copyleft-programs.md).

`app-agents.md` is unchanged: rule 23 forbids reading copyleft source, which still holds, and links
`clean-room.md` for the detail.

## What this leaves alone

- Reading, copying or linking copyleft code: still forbidden (§1.4).
- Copyleft tools in tests and fixture generation: unchanged.
- Shipping or downloading any program for the user, whatever its licence.
- Proprietary programs. Starting one the user installed raises the same arm's-length questions, but
  also the observing rules of `clean-room.md` §2; it needs its own decision.

## Acceptance tests

An app that adopts this passes:

1. With no program set, the feature reports that it needs one and how to set it, and runs nothing.
2. Setting the program through the automation interface, the MCP server, a script or a plug-in is
   refused and changes nothing.
3. A file argument is always an absolute path.
4. Cancelling a call, or its time limit passing, stops the program and opens nothing.
5. A program that exits with an error produces an error that names it, never a success.
6. The release packages contain no file of the program.
7. When automation runs the program with a file argument, input or output, outside the folders
   that agent may use, the app refuses before starting it, and runs nothing.
8. Automation cannot add an option or free text to the program's command line: any such parameter
   is refused, and the arguments the program receives are the ones the app built.

## Alternatives

- **Keep it forbidden.** Users run the other program themselves and open its output. That works,
  but every app that wants the hand-off asks again, and storytold/photocraft#9471 is dropped.
- **Only permissively licensed programs.** It sidesteps the licence question, but the programs users
  ask for most are often copyleft, and arm's-length use is the same whatever the licence.
- **Only as a plug-in.** The integration moves out of the app (storytold/photocraft#9471 is labelled
  a plug-in candidate). A plug-in would follow the same rules, so this decides the policy either
  way; where the code lives is the app's choice.

## Open questions

1. Should an app check that the chosen file is the program it expects (by its version output, for
   example), or is the user's choice enough? storytold/photocraft#9471 checks only the file name, to
   pick the right command line. Reviewers so far find the user's choice enough.
