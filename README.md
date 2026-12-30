[![Scanned by SonarCloud](https://img.shields.io/badge/Scanned_by-SonarCloud-4b9fd5?style=flat-square&logo=sonarqubecloud&logoColor=white)](https://sonarcloud.io/project/overview?id=storytold_craft-contrib)

# craft-contrib

The Craft apps — PhotoCraft, WordCraft, EffectCraft, VectorCraft and the rest — share one set of rules and one way to make decisions together. This repository holds both. It contains no application code.

**Craft Conventions has moved.** The engineering guides from [`storytold/craft-conventions`](https://github.com/storytold/craft-conventions) now live in [`craft-contrib/conventions/`](conventions/README.md). Please propose updates here.

**Anyone can take part.** You do not need a special role, an invitation, or a merged pull request. Comments from users, developers and newcomers are all welcome — they are the point of this repository.

## What are the Craft apps?

The Craft apps are a suite of independent creative applications for desktop and web, written in Rust. Each app works on its own, but they share libraries, tools and rules. AI-assisted contributions, including coding agents, are welcome; [RFC-0072](rfcs/0072-shared-agents-md.md) explains the rules that apply to them.

## What lives in this repository

| Folder | What it is |
| --- | --- |
| `rfcs/` | Decision documents. Each one proposes a change and records why it was accepted. |
| `AGENTS.md` | Notes for agents working in this repository. |
| `standards/` | `app-agents.md` and `app-accessibility.md`, copied into Craft repositories, and the longer rules they link. |
| [`conventions/`](conventions/README.md) | Engineering defaults for [language choices](conventions/language_preference.md), [Rust](conventions/rust.md), [Craft IDs](conventions/craft_id.md) and [secrets](conventions/secrets.md). |

The most important documents:

- [RFC-0000: How we make decisions](rfcs/0000-decision-process.md) — the decision process itself, including how accepted decisions are changed
- [App agents](standards/app-agents.md) — the shared rules for agents in every Craft repository ([RFC-0072](rfcs/0072-shared-agents-md.md))
- [Judgement](standards/judgement.md) — lanes (Ship, Show, Ask), holds and evidence for agent work ([RFC-0150](rfcs/0150-judgement-at-agent-speed.md))
- [Gate registry](standards/gate-registry.md) — class holds, app managers and automation accounts that the judgement rules read
- [Claims](standards/claims.md) — claiming issues and duplicate pull requests
- [Pull requests](standards/pull-requests.md) — shape, description and review
- [Releases](standards/releases.md) — stable release handoff, checks and PR template
- [Testing](standards/testing.md) — the test rules ([RFC-0071](rfcs/0071-test-rules.md))
- [Clean room](standards/clean-room.md) — where knowledge, assets and fixtures may come from
- [Licences](standards/licences.md) — the licence allowlist, fonts and vendored code
- [Accessibility](standards/accessibility.md) — the full accessibility standard
- [App accessibility](standards/app-accessibility.md) — the shared user-facing statement copied into each Craft application's `ACCESSIBILITY.md` ([RFC-0086](rfcs/0086-accessibility-statements.md))
- [Time](standards/time.md) — dates and the calendar rules
- [Naming](standards/naming.md) — the rules for other companies' names ([RFC-0029](rfcs/0029-other-companies-names.md))
- [Processes](standards/processes.md) — starting programs and elevating ([RFC-0102](rfcs/0102-no-script-hosts.md))

Each repository's `AGENTS.md` starts with a copy of [standards/app-agents.md](standards/app-agents.md). Until a repository moves to it, it carries the generated house-rules blocks from [house-rules-core.md](standards/house-rules-core.md), [house-rules-rust.md](standards/house-rules-rust.md) and [house-rules-accessibility.md](standards/house-rules-accessibility.md), which are deleted once every repository has moved.

## How a decision is made (the short version)

1. Anyone opens a pull request that adds a file like `rfcs/NNNN-short-title.md`, called an **RFC** (Request for Comments), or that edits an accepted RFC or standard, called an **amendment**.
2. A maintainer starts a **comment period** by posting its end date on the pull request: usually **3 days**, or **7 days** for big decisions (adding or removing an app, or changing the process itself).
3. Everyone comments. This is where the real work happens.
4. After the period, the pull request merges when a maintainer (not the author) approves it and no maintainer's objection is left unresolved.

The full text is in [RFC-0000](rfcs/0000-decision-process.md).

## What is being discussed right now

See the [open pull requests](https://github.com/storytold/craft-contrib/pulls) for proposals currently under discussion. Accepted decisions are recorded in [`rfcs/`](rfcs/).

## How you can help

**Comment on an open RFC.** This helps the most, and it is the easiest thing to do. A useful comment does not need to be technical:

- "I use PhotoCraft daily. This change would break my workflow because …"
- "I tried something similar in my project. What worked was …"
- "I don't understand this part. Could someone explain it?"

Questions are comments too. If an RFC is hard to understand, saying so is valuable — it means the text needs work.

**Open an RFC.** If you want to make a new decision, add `rfcs/NNNN-short-title.md` in a pull request. Its number is the pull request's number: once the PR is open, rename the file and set `RFC-NNNN` in its heading and the PR title. If the author doesn't, the maintainer who merges it does. Describe the problem first and the solution second, say which apps it affects, and number the sections and paragraphs as [RFC-0000](rfcs/0000-decision-process.md) does.

**Amend an RFC or standard.** To change an accepted rule, edit its RFC or standard in place in a pull request, and say in the description what changes and why. It is decided the same way as an RFC ([RFC-0000](rfcs/0000-decision-process.md) §1.2).

**Fix small things.** Typos, broken links and wording clarifications that do not change a rule's meaning can be ordinary pull requests. They still need a maintainer's approval.

## Related projects

Projects outside the Craft suite that follow parts of its rules. They are not Craft apps: they share no code with the suite, and the maintainers take on no work for them.

| Project | What it is |
| --- | --- |
| [GuitarCRAFT](https://github.com/walterfr/GuitarCraft) | Guitar tablature and score editor and player for Android and Windows, written in Kotlin with Compose Multiplatform. Opens .gp3–.gp5, .gpx, .gp and MusicXML files. Discussed in [#115](https://github.com/storytold/craft-contrib/pull/115). |

## Glossary

| Term | Meaning |
| --- | --- |
| **RFC** | A proposal discussed on its pull request until a decision is made. |
| **Amendment** | A pull request that edits an accepted RFC or standard in place. It is decided the same way as an RFC. |
| **Comment period** | The days when a proposal is open for comments. A maintainer starts it by posting the end date. |
| **Maintainer** | A member of the `craft-app-team` GitHub team. Maintainers review and merge RFCs. |
| **Owner** | An admin of the storytold organisation who can decide objections. |
| **House rules** | Rules that apply in every Craft repository. They live in `standards/` here, and `standards/app-agents.md` is copied into each repository's `AGENTS.md`. |
| **`AGENTS.md`** | The instruction file that coding agents read in every repository. |
| **`craft-libs`** | The shared Rust library repository that several apps depend on. |
| **Claim** | Saying on an issue that you are working on it, so two people do not fix the same bug ([RFC-0003](rfcs/0003-claiming-issues.md)). |
| **Triager** | Someone with the GitHub Triage role in one app's repository: labelling and closing issues. |
