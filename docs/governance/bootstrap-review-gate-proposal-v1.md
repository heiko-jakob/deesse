# Bootstrap review gate — implementation proposal v1

**Work item:** #66  
**Proposal revision:** 1  
**Review:** Muse review passed, comment 8215396353  
**Implementation authorization:** comment 8215419679  
**Preservation purpose:** This file is a concise committed implementation reference derived from, and not a verbatim copy of, the reviewed proposal in [Issue #66 comment 8215357599](https://github.com/heiko-jakob/deesse/issues/66#issuecomment-8215357599). The Issue #66 comment is the authoritative original proposal text; this file preserves its approved deliverables and constraints for repository traceability. The review and authorization records remain linked in Issue #66. This file must not be used to silently broaden or replace the authorized proposal.

## Deliverables

1. Add `CONTRIBUTING/BOOTSTRAP-REVIEW-GATE.md` as the detailed, temporary operating procedure.
2. Update `CONTRIBUTING.md` with the mandatory rule, applicability boundary, workflow summary, and link to the detailed procedure.
3. Update `CONTRIBUTING/DEVELOPER.md` so a Developer verifies review and implementation authorization before creating implementation changes.
4. Update `.github/PULL_REQUEST_TEMPLATE.md` with the issue, reviewed proposal revision, review record, explicit authorization record, and re-review evidence fields.
5. Update the General Contribution and ADR issue forms with the Déesse-only rule.
6. Document GitHub status labels and review-record conventions as a non-normative provider mapping.

## Workflow and status model

The issue record is the traceability anchor. The six statuses are `needs-specification`, `solution-proposed`, `review-in-progress`, `changes-requested`, `review-passed`, and `implementation-authorized`. Transitions require linked evidence. Review and authorization apply only to the exact proposal revision. Material changes require re-review and renewed authorization. Labels are status projections, not authority or evidence.

## Review record and independence

The review report identifies the exact proposal revision, reviewer actors and capacities, operating relationships and conflicts, independence assessment, review scope and criteria, evidence, findings and dispositions, recommendation, limitations, and residual risks.

Different models, accounts, or tools operated by the same person are not independent. High-risk work requires an appropriately qualified independent reviewer; if unavailable, implementation remains blocked. For lower-risk work, a second-opinion review is acceptable only when the independence limitation is disclosed and the authorized decision-maker explicitly accepts residual review risk. Self-review is never represented as independent review.

## Risk and exceptions

High-risk triggers include security/trust boundaries, authorization, safety, irreversible data changes, material architecture decisions, and changes to governance authority. The Developer records initial classification and rationale; the Reviewer assesses/challenges it; the authorization authority confirms it. Disputes or missing rationale default to high-risk.

No general exception or emergency bypass is introduced. Urgent containment is limited to the minimum reversible action necessary to stop ongoing harm, recorded immediately, and cannot introduce planned features or permanent architectural changes. Permanent remediation requires review and authorization.

## GitHub mapping and limits

Labels communicate state only. The issue/review/authorization records are authoritative. PRs link the issue and exact proposal revision. Branch protection may gate merge/integration but cannot prevent local implementation or unmerged branches. Compliance before implementation is a contribution-rule and maintainer-control obligation with periodic inspection. Automation does not infer independence, risk, residual-risk acceptance, or authorization.

## In-flight work and transition

The gate applies prospectively. Issue #62 and draft PR #52 are not retrospectively invalidated, but further implementation or material expansion requires review and authorization. Preparation and review remain permitted.

Retirement requires operational Déesse-native development capabilities and a versioned, formally reviewed, accepted, operational Déesse development profile demonstrated through at least one traceable end-to-end work item, followed by an explicit evidence-backed transition decision.

## Verification

Review the implementation diff against every acceptance criterion; validate Markdown links and issue-form YAML; inspect PR traceability fields; verify the other-Project scope boundary; confirm labels and PR approvals are not described as authority; and include a negative check showing missing authorization evidence is caught by inspection.
