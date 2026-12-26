# RFC-0154: Organization-wide security policy

Add one default `SECURITY.md` to storytold/.github, so every public
storytold repository without a security policy of its own shows the same
private reporting route.

## 1. Problem

1. On 2026-12-22, 12 of the 92 public, non-archived storytold
   repositories have a `SECURITY.md`. 48 have GitHub private vulnerability
   reporting enabled, and 44 don't.
2. Shared AGENTS.md rule 20 ([RFC-0072](0072-shared-agents-md.md)) tells
   contributors to report a vulnerability through the repository's private
   security advisory. A reporter who hasn't read AGENTS.md sees no pointer,
   and may open a public issue instead.
3. Adding the file repository by repository is churn that maintainers
   don't always want (storytold/vectorcraft#13429, closed: the Security
   tab's button is enough).

## 2. Proposal

1. Add `SECURITY.md` to storytold/.github. GitHub uses a community health
   file from the organization's public `.github` repository for every
   repository that has no file of its own. The 12 repositories with their
   own `SECURITY.md` keep theirs.
2. The file is repo-neutral. It points to the Security tab of the affected
   repository, asks reporters not to open a public issue or pull request
   before a fix is released, and lists what a useful report includes.
   Draft in section 4.
3. Owners enable private vulnerability reporting for every public
   repository (organization settings, Code security), so the file's one
   route works everywhere. A repository that should stay without it is
   named in the decision, with the contact that covers it.
4. The file makes no promises about response times, supported versions or
   scope. A repository that wants those adds its own `SECURITY.md`.
5. Once accepted, the file goes to storytold/.github in a separate pull
   request, as [RFC-0002](0002-pr-template.md) did with the pull request
   template. Changes to it follow RFC-0000 section 1.2.

## 3. Why an organization default here, unlike RFC-0086

[RFC-0086](0086-accessibility-statements.md) chose copies in each
application repository over an organization default, because an
application accessibility statement doesn't fit forks, test corpora, fonts
or non-UI crates. A security reporting route fits every repository: any of
them can hold a vulnerability, and the route (the Security tab) is the
same for all. Forks that carry their upstream's policy (cpal, wgpu,
harfbuzz) already have their own `SECURITY.md` and keep it. Copies in 80
repositories would take 80 pull requests for the same few lines.

## 4. Draft of the default file

```markdown
# Security policy

This is the default security policy for storytold repositories.
A repository with its own SECURITY.md uses that one instead.

## Reporting a vulnerability

Please report security problems privately: open the affected repository's
**Security** tab and choose **Report a vulnerability**
(Security tab > Advisories > Report a vulnerability).

Don't open a public issue or pull request for a vulnerability until a fix
is released.

Useful to include:
- the repository, the version or commit, and the platform;
- what an attacker can do, and what they need (a crafted file, MCP, CLI
  or control-channel access, a local account...);
- steps or a sample file that reproduce it.
```

## 5. Affects

The whole organization: every public storytold repository without its own
`SECURITY.md` (80 on 2026-12-22). No code changes.
