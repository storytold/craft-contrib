# RFC-0158: Shared beta VBA implementation and agent execution policy

## 1. Problem and scope

1.1. GridCraft's beta VBA contribution combined the interpreter bridge, workbook host, editor/debugger, native wrappers, fixtures and documentation in one large checkpoint. The review of [GridCraft #5892](https://github.com/storytold/gridcraft/pull/5892) requested separate review units and a cross-app architecture discussion here.

1.2. This proposal covers ownership, dependency/release boundaries, review sequencing and agent execution policy. It is part of the bounded execution/workbench scope in GridCraft #1143. It does not replace the broader add-in route in #1123 or claim the read-only reader proposals #3332/#3333/#3334. Coordinate shared reader, bridge and editor ownership before merging overlapping work.

1.3. Affected repositories are craft-libs, GridCraft, craft-i18n and the standalone craft-vba compatibility repository. WordCraft/DeckCraft or other office apps may consume the app-independent crates later; this proposal does not assert that those apps currently integrate or validate them.

## 2. Proposed ownership and dependencies

2.1. Keep original crates.io WinSafe 0.0.29 unmodified. Contribute only the additional safe Windows wrappers inside the existing craft-win32 FFI boundary, under MIT OR Apache-2.0, with SAFETY comments. Do not vendor or depend on a modified SDK fork. Preserve upstream WinSafe attribution/licence and extension notices.

2.2. Own and release the reusable interpreter in craft-libs/crates/vba and its bounded process/form/list bridge in craft-libs/crates/vba-bridge. Retain the original projects' authorship, licences, synthetic examples/tests, fixture provenance and third-party notices. Application-specific workbook objects, consent/trust policy, commands, UI and the COM broker remain in GridCraft.

2.3. The standalone craft-vba repository becomes a compatibility launcher/re-export, conditional on agreement with its maintainer. Shared source ownership removes an independent runtime-repository pin. It does not remove the apps' normal immutable craft-libs dependency revision or runtime capability/checkpoint negotiation with an installed executable.

2.4. The current sibling path dependencies are review staging only. After accepted shared changes merge, move all of an app's craft-libs dependencies to one accepted revision in a separately reviewed integration PR and regenerate lockfiles. Do not invent an upstream merged hash or present the staging layout as a standalone release.

## 3. Agent and user execution boundaries

3.1. Agent-origin requests may inspect and edit source modules, but must not enable/run VBA, dispatch execution/form/document events, drive execution through the debugger or grant VBA file/database/COM capabilities. Nested generic dispatch must retain agent origin; automatic document events must be suppressed during agent-origin edits/opens.

3.2. Normal user execution remains behind explicit workbook consent and the documented capability model. Process isolation is not an OS sandbox, and unrestricted COM capabilities are not confined by SQLite/file grants.

3.3. This proposal does not silently amend existing process, clean-room or confined-agent standards or grant an exception to them. Maintainers must identify and decide any required standards amendment before the affected implementation is mergeable.

## 4. Review and integration sequence

4.1. Review the [Windows wrappers](https://github.com/storytold/craft-libs/pull/12224), [process bridge](https://github.com/storytold/craft-libs/pull/12267) and [interpreter](https://github.com/storytold/craft-libs/pull/12268) as separate upstream drafts. The bridge can be reviewed independently. The interpreter needs the Windows wrappers for that platform. Reconcile the lockfile additions when integrating the second crate. The [initial bridge move](https://github.com/Matheus-TestUser1/craft-libs/pull/1), [interpreter move](https://github.com/Matheus-TestUser1/craft-libs/pull/3) and [behaviour fixes](https://github.com/Matheus-TestUser1/craft-libs/pull/2) remain available for historical comparison.

4.2. Review the [GridCraft workbook host](https://github.com/Matheus-TestUser1/gridcraft/pull/1), [editor/debugger](https://github.com/Matheus-TestUser1/gridcraft/pull/2), [documentation](https://github.com/Matheus-TestUser1/gridcraft/pull/4) and [host regression fix](https://github.com/Matheus-TestUser1/gridcraft/pull/3) separately. The original #5892 remains draft as the integration checkpoint.

4.3. Keep [CI setup](https://github.com/storytold/gridcraft/pull/6030) and [translations](https://github.com/storytold/craft-i18n/pull/1081) separate. Feature UI uses English keys and fallback. Translation availability does not imply language/accessibility acceptance.

4.4. The import originally introduced six native clock lint allowances. The unused allowance was removed, followed by four redundant allowances for bridge and broker deadlines under the craft-libs lint policy. The deadlines still apply. One native exception remains in the GridCraft SQLite progress handler to limit execution time. Maintainers must decide whether to accept this exception or select a shared clock API.

## 5. Verification and acceptance gates

5.1. CI must build the interpreter from the same shared source as the bridge, provide its executable, synthetic broker and fixture paths, enable GRIDCRAFT_VBA_REQUIRED=1 and clear the inner test filter. Missing required resources, invalid flags, empty required selections and incorrect runtime responses must fail. Missing optional resources must be visible skips with reasons, not silent returns or newly ignored tests.

5.2. Recorded corrected-source Linux results are 345 runtime library tests, 14 runtime process tests and 30 bridge tests passed; paired GridCraft has 1,614 engine tests passed with three unrelated existing ignores and 138 inner VBA cases passed. The original 118-check battery passed in each of two consecutive runs. Shared runtime/bridge all-target Clippy passed with warnings denied. Inner cases overlap outer groups; do not add them as unique totals. These are earlier recorded runs, not tests executed for this RFC submission.

5.3. Integrated GitHub CI, corrected native Windows/Excel/COM/ADO/printer acceptance, real FRM/FRX/XLSM corpus checks and platform UI/keyboard/screen-reader acceptance remain pending. Earlier cross-compilation or a successful launch of an earlier portable build does not establish those results.

5.4. Compatibility remains partial. The per-feature contracts identify unsupported functions/object members, advanced forms/charts/pivots, regional/Unicode cases, UDF/Evaluate, external events and source-folder synchronization. A beta label does not waive quality, provenance, testing or review requirements.

## 6. Decisions requested

6.1. Confirm the shared crate ownership/release boundaries, standalone launcher transition and coordination with existing reader/add-in work.

6.2. Confirm the refusal policy for agent-origin execution and whether any separate amendment to existing standards is required for normal-user execution.

6.3. Agree the review/dependency sequence, native-clock decision and acceptance gates. Each intermediate submitted source must state what ran and what did not; the combined final-source results cannot certify every intermediate stage.

6.4. Follow RFC-0000: a maintainer starts the applicable comment period, requests affected-maintainer reviews and makes the decision after the required period and approvals. This draft records no maintainer approval, resolved objection, comment-period start or accepted release.

## 7. Alternatives and provenance

7.1. Keeping a modified WinSafe fork was not preferred by the reviewer; a whole SDK copy adds unnecessary ownership/provenance burden. Keeping the reusable bridge in an app duplicates shared protocol/model code. Keeping an independently released runtime requires an additional source/release coordination contract. These tradeoffs motivate shared ownership, subject to the decision above.

7.2. This document is an original contributor proposal prepared with AI assistance from the public review and repository standards. It contains no proprietary application code or assets. Implementation and fixture notices remain with the respective code changes.
