# RFC-0106: Record the allowed alternative elected in an SPDX expression

Updates: [RFC-0072](0072-shared-agents-md.md)

## Proposal

An expression with OR is also allowed when one of its alternatives is allowed, that is, when every identifier in that alternative is on the allowlist. The base rule stays: an expression is allowed when every identifier in it is on the list. Record the declared expression and the alternative used in `ATTRIBUTION.md`.

For example, an app using self_cell 1.3 records its declaration, `Apache-2.0 OR GPL-2.0-only`, and the alternative used, `Apache-2.0`. An expression joined by AND still needs every term on the list.

The same sentence goes into `standards/licences.md` and, until it is deleted, `standards/house-rules-rust.md`, so the two don't disagree.

## Motivation

[Issue #83](https://github.com/storytold/craft-contrib/issues/83) identifies different readings of the current every-identifier rule. cargo-deny reads an OR expression this way, and craft-anything and anicraft already work this way. This proposal writes it down. [RFC-0103](0103-allow-mit-0.md) left the question open.
