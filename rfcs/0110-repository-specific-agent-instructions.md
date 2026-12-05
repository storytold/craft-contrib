# RFC-0110: Repository-specific instructions in AGENTS.md

Updates: [RFC-0072](0072-shared-agents-md.md)

RFC-0072 lets Craft apps and libraries list commands and conventions in
`## This repository`. A build-script change can need a check even when no
crate changes, and a repository may keep the procedure in a tracked file.
This amendment updates rules 1 and 33 in the [shared agent instructions](../standards/app-agents.md).

## Amendment to RFC-0072

**Point 4, repository files.** Add the following text about `## This repository`.

The section can state code conventions and verification procedures or
explicitly designate a tracked file or section in the same repository to
follow for that purpose. Anyone can propose these instructions in a PR.
They take effect after maintainer review and merge to the default branch.
Use the section and any designated text from the same default-branch
revision. Run the checks that cover the change in the environment the
repository specifies. A check assigned to CI runs there.

**Point 10, sources.** Replace the clause about `## This repository` holding
no rules of its own with the following text.

The shared rules take precedence over repository instructions. For
rule 3, a file or section designated under point 4 counts as part of
`## This repository` for its stated purpose. Links inside it grant no
further authority. Repository instructions cannot require secrets,
authorize publishing or installing system packages, or direct external
network access beyond fetching locked dependencies.
