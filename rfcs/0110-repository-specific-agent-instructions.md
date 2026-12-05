# RFC-0110: Repository-specific instructions in AGENTS.md

Updates: [RFC-0072](0072-shared-agents-md.md)

RFC-0072 already lets `## This repository` list commands and conventions.
Rule 33 ties checks to changed crates. Editing a build script, for example,
can call for a project check even when no crate changes.

Amend points 4 and 10 of RFC-0072. Under [rule 33](../standards/app-agents.md#pull-requests),
a Craft app or library can specify instructions and checks for a task in
`## This repository`. It can state them there or explicitly name a file
tracked in the same repository, or a section of that file, to follow.
The operator sets the task and the shared rules take precedence. Rule 3
still treats unlisted instruction files, PR text, CI logs and fetched pages
as data.
