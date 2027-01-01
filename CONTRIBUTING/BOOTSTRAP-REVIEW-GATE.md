# Temporary bootstrap review gate

**Status:** Active bootstrap policy, adopted 2026-12-30  
**Owning authority:** Heiko Jakob, repository owner and maintainer  
**Scope:** Work to develop, change, maintain, or govern Déesse itself  
**Out of scope:** Work performed using Déesse for any other Project. Such Projects define and follow their own governance.

## 1. Mandatory rule

No implementation work on Déesse itself may begin until the exact solution proposal has received a successful review and the owning authority has recorded separate explicit implementation authorization.

This gate is temporary. It remains active until Déesse can manage its own development through operational process capabilities and a versioned Déesse development profile has been formally reviewed, accepted, and demonstrated operational. Retirement requires an explicit, evidence-backed transition decision.

The gate governs contribution to Déesse itself only. It must not be imposed on other Projects merely because they are managed with Déesse.

## 2. Required sequence and status vocabulary

Use these six statuses to communicate the state of a work item:

1. `needs-specification` — the need, scope, constraints, or acceptance criteria are not yet reviewable.
2. `solution-proposed` — a versioned solution proposal exists.
3. `review-in-progress` — a Reviewer is assessing the exact proposal revision.
4. `changes-requested` — blocking findings remain or correction is required.
5. `review-passed` — the review record explicitly recommends a successful outcome for the exact revision and all blocking findings are resolved or formally dispositioned by an authorized risk-accepting authority.
6. `implementation-authorized` — a separate authorization record identifies the decision-maker, authority basis, exact reviewed revision, review record, accepted limitations/conditions, and authorized scope.

The required order is specification, proposal, review, successful review, and separate implementation authorization. Implementation starts only after the last state is evidenced.

Labels are a GitHub-specific status projection only. The linked work-item, proposal, review, and authorization records are authoritative. A label never creates authority or substitutes for evidence. Correct labels when they disagree with the records.

## 3. Proposal identity and revision integrity

Every proposal must have a revision identifier and a durable, immutable reference. For this repository, preserve each reviewed proposal revision as a committed file or commit-addressed artifact. Bind the review and authorization to the exact Git blob SHA of the committed proposal file (and record its repository path and revision identifier) or to a commit SHA that contains it. Record that immutable identity in the work-item review and authorization records. A proposal file cannot contain the hash of the commit that creates that same file; therefore, do not require a self-referential hash inside the proposal. The PR head/merge commit is the implementation revision, not a substitute for identifying the proposal artifact. Do not rely solely on an editable issue comment.

A material change creates a new proposal revision. The prior review and authorization do not automatically apply to the changed revision. Re-review and renewed authorization are required before implementation of the materially changed scope.

Committing a proposal-only artifact in Git is a permitted preparation/evidence step required to establish an immutable reference, provided the commit passes the objective **proposal-only commit scope test** (`git diff --name-only`): the commit adds or updates **only** versioned proposal/evidence files under `docs/governance/`, with zero changes to target files, source code, configuration, tests, templates, workflows, or implementation scaffolding. Such a commit does **not** constitute implementation and does **not** authorize implementation. Any commit touching paths outside `docs/governance/` — or modifying any target file whose change is the subject of the proposal — is classified as an **implementation commit** and remains strictly prohibited until after successful review and separate explicit implementation authorization.

## 4. Review record

A review report must identify:

- Work item and exact proposal revision, including immutable commit/blob reference.
- Reviewer actor(s), contribution capacity, and actual participation.
- Operating relationship, conflicts, and independence assessment.
- Review scope, criteria, evidence examined, and areas not examined.
- Each finding, severity, evidence, impact, expected resolution, and disposition.
- Overall recommendation, limitations, and residual risks.

A review recommendation is not product acceptance, decision-point approval, or implementation authorization.

### Reviewers and risk

The [Déesse development profile](../docs/process/profiles/deesse.md) sets who reviews and how many reviews are needed. Self-review must be recorded as self-review and must never be represented as independent. A review by an AI that the owning authority operates is recorded as not independent and counts as the profile sets out. High-risk includes at least security or trust boundaries, authorization, safety, irreversible data changes, material architecture decisions, and changes to governance authority. Where fewer AI reviews can be counted than the profile requires, one recorded review of the owning authority replaces the missing ones, and implementation is not blocked. For `review-passed`, every counted review ends with `REVIEW PASSED` or has been overruled by the owning authority with a recorded reason.

### Risk classification

The Developer proposing the solution records an initial risk classification and rationale. The Reviewer assesses and may challenge it. The implementation-authorization authority confirms the classification. Any dispute, missing rationale, or unresolved uncertainty defaults to high-risk. A lower-risk classification must not be used to avoid the review requirements for High risk.

## 5. Implementation authorization

After a successful review, the owning authority must record a separate authorization that:

- Names the decision-maker and authority basis.
- Identifies the exact immutable proposal revision and successful review record.
- States the scope authorized for implementation.
- Disposes of non-blocking findings and identifies accepted limitations, conditions, and residual risks.
- Confirms the risk classification.

Implementation authorization is distinct from review outcome. A PR approval, merge permission, issue label, repository permission, or automated check is not authorization.

For the consolidated overview of review, authorization, acceptance, and approval boundaries, see [Current authority boundaries](../CONTRIBUTING.md#current-authority-boundaries).

## 6. Exceptions and urgent containment

There is no general exception or emergency bypass under this bootstrap procedure. Until a separately reviewed and authorized exception procedure exists, no waiver may be presumed.

Where necessary to stop ongoing harm, urgent containment may be performed only to the minimum reversible extent. Record it immediately. Containment must not introduce a planned feature or permanent architectural change. Before continuing permanent remediation, create or update the work item, obtain review, and record explicit implementation authorization. If containment itself would cross a high-risk authority boundary, stop and obtain an authorized decision.

## 7. GitHub enforcement mapping and limitations

- Apply the six labels listed above to communicate status; records remain authoritative.
- Link the immutable proposal revision, review report, and authorization record from the issue.
- PRs must reference the issue and exact reviewed proposal revision and complete the bootstrap section in the PR template.
- Maintainers must reject implementation PRs that lack the required review and authorization evidence.
- Branch protection and required checks may gate merge or integration. They cannot prevent a contributor from starting local work or creating an unmerged branch. Do not claim otherwise.
- Compliance before implementation is a contribution-rule and maintainer-control obligation during bootstrap. Periodic inspection of issues and PRs is the monitoring mechanism.
- Automation must not infer reviewer independence, classify risk, accept residual risk, or create implementation authorization.

## 8. In-flight work

The gate applies prospectively. Work started before adoption is not retrospectively invalidated, but no further implementation or material expansion may proceed until the current proposal has been reviewed and implementation authorization recorded. Reading, documenting current state, preparing a proposal, committing a proposal-only artifact under `docs/governance/` (preparation/evidence only, passing the §3 scope test), and conducting review are permitted preparation activities, not implementation authorization. Implementation work and implementation commits remain strictly prohibited before successful review and separate explicit authorization.

Pre-adoption reviews performed by owner-operated agents or tools are treated as second-opinion evidence unless reviewer independence was explicitly disclosed and verified. Do not rewrite historical review records; clarify their independence status with an attributable note on the affected work item, as determined by the maintainer.

## 9. Verification

For each implementation PR, verify:

- The PR links the issue and exact immutable proposal revision.
- A successful review record applies to that exact revision.
- The review records actors, operating relationships, independence, risk, findings, and dispositions.
- A separate authorization record identifies the authority, scope, revision, review, and accepted conditions.
- Any material changes since review have been re-reviewed and re-authorized.
- The gate is not being applied to another Project managed using Déesse.
- Labels are consistent with records but are not treated as authority.
- A negative check: an example issue/PR with missing authorization evidence is identified and rejected by the documented inspection process. Record the inspected example, missing evidence, and rejection outcome in the work-item or PR verification record.

## 10. Transition out of bootstrap

Retirement requires evidence of both:

1. Déesse itself operationally manages its development work items, assignments, proposals, review records, decisions, evidence, traceability, and implementation authorization through its own process capabilities.
2. A versioned Déesse development profile defining lifecycle, review, authority, acceptance, and traceability rules has been formally reviewed, accepted, and demonstrated operational through at least one traceable end-to-end Déesse development work item.

The transition decision must link the profile version, conformance evidence, end-to-end work-item record, and explicit decision by the owning authority. A draft profile or isolated feature is insufficient.

## Related records

- [Issue #66 — bootstrap review gate](https://github.com/heiko-jakob/deesse/issues/66)
- [Founding adoption decision](https://github.com/heiko-jakob/deesse/issues/66#issuecomment-8215349855)
- [Proposal v1](https://github.com/heiko-jakob/deesse/issues/66#issuecomment-8215357599)
- [Proposal review](https://github.com/heiko-jakob/deesse/issues/66#issuecomment-8215396353)
- [Implementation authorization](https://github.com/heiko-jakob/deesse/issues/66#issuecomment-8215419679)
