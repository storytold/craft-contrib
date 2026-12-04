# RFC-NNNN: Record the allowed alternative elected in an SPDX expression

Updates: [RFC-0072](0072-shared-agents-md.md)

## Proposal

A project may use a dependency or asset offered under alternative licences when one complete alternative satisfies its applicable licence policy. At each OR, elect one permitted option. At each AND, meet both terms. Evaluate a WITH exception together with its licence. The full declared expression must be valid SPDX syntax.

For each election, record the item, its declared expression and the selected terms in the repository licence records, and retain the notices those terms require. For example, an app using self_cell 1.3 would record its declaration, `Apache-2.0 OR GPL-2.0-only`, and its election, `Apache-2.0`. Under `Apache-2.0 AND GPL-2.0-only`, both terms would have to be permitted.

## Motivation

[Issue #83](https://github.com/storytold/craft-contrib/issues/83) identifies different readings of the current every-identifier rule. This proposal makes the choice explicit and auditable. Existing restrictions on individual licences and repository-specific shorter lists continue to apply.
