# RFC-0133: Triage and disclosure of security reports

## 1. Establish ownership and evidence

1. A maintainer with advisory permissions acknowledges a private report and owns triage or names a delegate. A recipient without access routes the report to an authorized maintainer in private. Record who owns the fix, who can publish, and when the reporter can expect the next update. As goals rather than promises, acknowledge a report within 3 working days and update the reporter at least every 14 days until the report is closed.
2. Record the affected entry points, versions and users, the prerequisites, the impact and the evidence for each claim. Distinguish a code finding, an independently reviewed hypothesis, and an observed result. Label estimates. Keep restricted evidence with the report.
3. A second maintainer checks severity against the stated deployment and impact. If a score is proposed, record the vector, assumptions and unresolved questions. Record confidence separately and revisit the assessment as evidence changes.

## 2. Choose where remediation happens

1. The triage owner consults the reporter and affected maintainers and records the disclosure decision in the advisory. Consider whether a public diff would expose users before they can update, whether the information is already public, available mitigations, and the cost of coordinating a private release.
2. Ordinary public remediation is an option when exposure is limited and the participants agree that publishing the work is appropriate. An existing request for confidentiality stays in effect while that decision is pending. Escalate disagreements privately to an organization owner and record the decision and rationale before changing visibility.
3. For a coordinated release, keep identifying details, fix branches, PRs, fixtures and meeting notes in access-controlled locations. Agree who verifies the fix, who ships it and who checks availability before publishing the advisory. For a public fix, record what may be shared and who will communicate the outcome.

## 3. Close the report

1. Record the final disposition, verification evidence, affected and fixed versions where established, and any remaining mitigations. The triage owner updates the reporter and arranges publication on the agreed schedule. Reopen triage if new evidence changes the impact or affected population.
