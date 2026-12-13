# RFC-0130: crafthub, a workspace for contributors, and craft-skills, the shared agent skills

Related: storytold/crafthub, storytold/craft-skills, RFC-0072 (shared `AGENTS.md`), RFC-0110 (repository instructions), RFC-0010 (ownership), storytold/craft-contrib#19.

## 1. Problem

1. A contribution usually touches more than one repository: an app, craft-libs, sometimes craft-i18n. Every contributor sets up forks, clones, `origin` and `upstream` remotes and worktrees by hand, and writes their own agent instructions on top of the shared `AGENTS.md`.
2. `AGENTS.md` rules 5 and 6 and `standards/claims.md` ask for a search of open and closed issues and pull requests, and a check of live claims, before writing code and again before opening a pull request. Each agent runs this search its own way against the live GitHub API. Duplicates and ignored claims still happen. That's why `claims.md` has a "Live claims" section with a maintainer penalty.
3. `standards/pull-requests.md` defines the shape of a pull request description, but no shared tool helps an agent follow it, so descriptions differ in shape from author to author.
4. `storytold/crafthub` (README: "Placeholder for merges") and `storytold/craft-skills` (README: "Corpus of shared skills used in agentic development") already exist. Neither has content yet.

## 2. crafthub

1. **Purpose.** crafthub is the workspace a contributor clones once and works from. Using it is optional. Nothing in an app repository depends on it.
2. **Layout.**
   - `AGENTS.md`: the shared block (RFC-0072), and under `## This repository` the workspace rules: clones live in `repos/<name>`, `origin` is the contributor's fork and `upstream` is `storytold/<name>`, every change starts on a new branch from `upstream/main`, and pushes go only to `origin`.
   - `repos.json`: one entry per Craft repository, with name, kind (app, library, tooling) and a one-line description. It holds no build or check commands: those come from each repository's own `## This repository` (RFC-0110).
   - `repos/`: the clones, ignored by git.
   - `AGENTS.local.md` and `CLAUDE.local.md`: a contributor's own extra rules, ignored by git.
   - `skills-lock.json`: the craft-skills versions the workspace installs (§3.4).
3. **Commands.**
   - `setup <repo>...`: forks the repository if the contributor has no fork, clones the fork into `repos/`, adds `upstream` and fetches it. Running it again changes nothing that's already in place.
   - `status`: for each clone, the branch, uncommitted changes, commits ahead of and behind `upstream/main`, worktrees, and the contributor's open pull requests.
   - `sync [repo]` and `search <repo> <words>`: §2.4.
4. **Local index of issues and pull requests.**
   - `sync` copies the issues and pull requests of the cloned repositories into a local SQLite database with full-text search (`.cache/items.db`, ignored by git). It stores number, kind, state, title, body, labels, author, and the issues a pull request closes. After the first run it fetches only what changed since the last one.
   - `search` serves the searches of `AGENTS.md` rule 5 and `claims.md` "Before you start" points 1–2 from the index, which avoids repeated API calls (rule 7).
   - Claims are always checked live (the issue's comments, and open pull requests that name `#N`), never from the index, because a claim's status changes within 24 hours (`claims.md` "Live claims").
5. **Language.** The commands are TypeScript run by Bun, with no npm dependencies, using the built-in `bun:sqlite` (FTS5 included). Bun also runs the `skills` CLI (§3.4), so it is the only tool a contributor installs besides git and `gh`. crafthub is not an app, so `AGENTS.md` rule 11 does not apply.
6. **Existing issues.** crafthub's three open issues (#1 SSO, #2 multi-account, #3 FileCraft) are app and suite proposals. A maintainer moves them to craft-contrib or the app concerned. After that, crafthub's issues are about the workspace.

## 3. craft-skills

1. **Purpose.** craft-skills is the registry of agent skills for working on the Craft repositories.
2. **Layout.** One folder per skill, `skills/<name>/SKILL.md`, with a `craft-` name prefix. This is the layout the `skills` CLI discovers, and that Claude Code, Codex and other agents read.
3. **Skills follow standards, they don't make them.**
   - A skill carries out a rule in `standards/` or `AGENTS.md` and links to the section it follows.
   - A skill never adds a rule. Changing what a skill requires starts with an amendment to the standard (RFC-0000 §1.2), and the skill follows once it merges.
   - A skill that only carries out existing rules is an ordinary pull request (RFC-0000 §1.3).
4. **Installing.**
   - Anyone: `bunx skills add storytold/craft-skills` (all skills) or `--skill <name>` (one skill).
   - crafthub commits `skills-lock.json`, and `bunx skills install` restores the pinned versions.
   - The `skills` CLI (vercel-labs/skills, MIT) is a development tool on the contributor's machine, not a dependency of any app. crafthub's instructions set `DO_NOT_TRACK=1`, which turns off its telemetry.
5. **First skills.**
   - `craft-start`: reads the repository's `AGENTS.md`, `CONTRIBUTING.md` and `ROADMAP.md`, then creates a branch from `upstream/main` (`AGENTS.md` rules 5 and 8).
   - `craft-claim`: searches for duplicates and checks live claims, then drafts the claim comment (`claims.md` "Before you start" and "Live claims").
   - `craft-pr`: runs the "Before opening" checklist and writes the description in the order of `pull-requests.md` "Description". It returns the compare link, or opens the pull request when the contributor allows it.

## 4. Non-goals

1. No rule in `standards/` or `AGENTS.md` changes. Using crafthub or a skill stays optional.
2. No CI check enforces a skill.
3. crafthub doesn't replace AutoCraft's mirror. If AutoCraft later offers a read-only similar-item search to contributors, `search` can use it instead of the local index.

## 5. Rollout

1. crafthub: the layout and the rules in `AGENTS.md`, `repos.json`, `setup` and `status`.
2. craft-skills: the layout and the three first skills.
3. crafthub: `sync` and `search`, then `craft-claim` switches to them.

Each step is an ordinary pull request in the repository concerned.

## 6. Ownership

1. Following RFC-0010 §5, each repository names its maintainer in its README.
2. If this RFC is accepted, the author (@nazar-gavrylyk) would be happy to become the maintainer of crafthub and craft-skills: reviewing and merging their pull requests, keeping the skills in step with the standards they follow, and answering issues about the workspace. Owners decide on the repository access this needs (RFC-0000 §2.1).

## 7. Open questions

1. Do the owners agree to the author maintaining crafthub and craft-skills (§6)?
2. Where do crafthub's three open issues go (§2.6)?
3. Should crafthub also offer a shared Rust build cache (`sccache` or a shared `CARGO_TARGET_DIR`) for worktrees, or leave that to each contributor?
