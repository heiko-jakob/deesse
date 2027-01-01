# Reviewer contribution guide

## Purpose and applicability

This guide describes how an actor performs the **Reviewer contribution capacity** for a unit of repository work. It applies when a work item calls for review of a change, product, or its supporting evidence. It is product- and platform-neutral: the review principles and finding lifecycle remain applicable regardless of the collaboration or source-control tools used.

The Reviewer evaluates the submitted result; the Reviewer does not take over implementation. An actor performing this capacity may be a human contributor or an automated agent. An agent is an actor, not a capacity. Record the actor, Reviewer capacity, scope, and actual participation in the work item's [participation record](../CONTRIBUTING.md#recording-contribution-capacities).

This guide is subordinate to the Déesse process model and the common repository rules in [CONTRIBUTING.md](../CONTRIBUTING.md). It does not create a formal process role, role assignment, acceptance authority, decision point, approval criterion, or mandatory separation-of-duties rule.

## Temporary bootstrap review gate for work on Déesse itself

When reviewing work on Déesse itself, apply the [temporary bootstrap review gate](BOOTSTRAP-REVIEW-GATE.md) in addition to this guide. In particular:

- Confirm that the review is bound to the exact immutable proposal revision and that the proposal is within the authorized scope.
- Assess and challenge the Developer's risk classification and rationale. Missing or disputed classification defaults to high-risk.
- Disclose operating relationships, conflicts, model family, and independence limitations.
- Apply the [Déesse development profile](../docs/process/profiles/deesse.md) to decide whether a review counts. Do not refuse to recommend proceeding only because a review that counts under the profile is not independent of the owning authority.
- Record findings, limitations, and the review outcome. A successful review recommendation is not implementation authorization; the owning authority must record that separately.

This gate applies only to work on Déesse itself. Do not impose it on another Project merely because that Project is managed using Déesse.

## Responsibilities

The Reviewer is responsible for an evidence-based assessment of the submitted work within the agreed review scope. The Reviewer should:

- Understand the work item, requested scope, acceptance criteria, applicable requirements, and stated constraints before assessing the change.
- Identify the products and artifacts affected by the change and the relevant process activities, formal roles, and decision points where documented.
- Examine the change and its supporting evidence against the criteria in this guide and any additional criteria explicitly applicable to the work.
- Record findings clearly, with enough context and evidence for another actor to understand and reproduce the concern.
- State the review outcome and any limitations, assumptions, or areas not covered.
- Reassess corrections and update the disposition of findings based on verification, not merely on the existence of a new change.
- Maintain traceability between the work item, reviewed products, findings, corrections, and verification evidence.
- Hand the result back with unresolved findings and required next steps clearly identified.

The Reviewer should not silently expand the agreed scope. If an issue outside scope is discovered, record it and explain whether it affects the current review or should be handled as separate work.

## Inputs

Before starting, obtain or identify, as applicable:

- The work item and its agreed scope.
- Acceptance criteria and linked requirements.
- The submitted change and the relevant baseline or prior state needed for comparison.
- Affected products, specifications, architecture, process documentation, and interfaces.
- Developer handover and self-verification results.
- Test, analysis, security, compatibility, documentation, and other verification evidence relevant to the change.
- Known risks, deviations, assumptions, dependencies, and previously reported findings.

Check that the inputs are sufficiently complete to conduct the review. If essential information or evidence is missing, record the gap and request it. Do not infer that an unprovided check passed.

## Review criteria

Apply the criteria that are relevant to the work. Record why a criterion is not applicable when its relevance could reasonably be questioned.

### Scope and requirements

- Does the change address the stated problem and remain within the agreed scope?
- Does it satisfy each applicable acceptance criterion and requirement?
- Are assumptions, constraints, dependencies, and deviations explicit and justified?
- Are affected requirements and products traceable to the change and its evidence?

### Correctness and completeness

- Is the result internally consistent and technically correct based on the available evidence?
- Are relevant normal, boundary, failure, and recovery cases addressed?
- Are interfaces, contracts, data formats, and dependent consumers handled consistently?
- Are there omissions, regressions, unintended side effects, or unrelated changes?

### Security and safety

Where relevant, examine trust boundaries, authentication and authorization, input validation, data exposure, secret handling, error behavior, auditability, and security-sensitive configuration. Consider safety constraints and hazards where the work has safety implications. Do not claim a specialist assessment was performed unless it was.

### Maintainability and compatibility

- Is the result understandable and maintainable within the repository's conventions?
- Are abstractions, dependencies, and complexity justified?
- Are supported environments, interfaces, and consumers kept compatible, or are breaking changes identified?
- Are portability constraints respected where applicable?

### Tests, verification, and evidence

- Are tests and other checks appropriate to the changed behavior and risks?
- Do the reported commands or methods and results support the claims made?
- Are failures, skipped checks, limitations, and known gaps disclosed?
- Is the evidence current and traceable to the reviewed revision?
- Does the documentation accurately describe the result and its current implementation status?

A Reviewer may verify a correction by inspecting the revised product and rerunning or examining relevant checks. This correction verification is part of review follow-up; it must not be confused with a separately assigned formal verification responsibility or with product acceptance.

## Findings

A **finding** is a recorded observation that identifies a concern, omission, non-conformance, question, or improvement opportunity relevant to the review. Findings must be actionable and evidence-based.

Each finding should include, as applicable:

1. **Identifier:** a stable reference within the review record.
2. **Severity:** Blocker, Major, Minor, or Nit, using the convention below.
3. **Location and context:** the affected product, artifact, section, behavior, or change location.
4. **Observation:** what was found, stated precisely and without speculation.
5. **Evidence:** the relevant requirement, acceptance criterion, test result, reproducible behavior, or other basis.
6. **Impact:** why the observation matters and what may happen if it remains.
7. **Expected resolution:** the correction, clarification, evidence, or explicit disposition needed to address it.
8. **Disposition and history:** current state, responsible follow-up where known, and links to corrections and re-review evidence.

Avoid vague findings such as "this is wrong" or "please improve". Explain the specific condition and its consequence. Separate independent concerns into separate findings when they can be corrected or dispositioned independently. Do not split one coherent concern into multiple findings merely to inflate counts.

### Severity convention

Severity describes the impact of a finding on the reviewed result. Use the smallest severity that accurately represents the supported impact; explain the rationale where it is not obvious.

| Severity | Meaning | Effect on review recommendation |
|---|---|---|
| **Blocker** | A fundamental failure, serious security/safety concern, or unmet essential requirement that makes the result unusable, unsafe, or unsuitable for integration in its current state. | Prevents recommending completion until corrected or explicitly handled by an authority established outside this guide. |
| **Major** | A material defect, requirement or acceptance-criterion failure, significant regression, or important missing evidence that materially undermines the result. | Prevents recommending completion until corrected or explicitly handled by an authority established outside this guide. |
| **Minor** | A limited defect, omission, or weakness that should be corrected but does not materially invalidate the result or its intended use. | Does not by itself prevent recommending completion. Consider the combined effect and context of all findings. |
| **Nit** | A non-blocking editorial, stylistic, or small consistency improvement with negligible impact on behavior or acceptance. | Does not by itself prevent recommending completion. |

Severity is an assessment of the finding, not a process-model classification. A Reviewer must not waive a requirement, redefine an acceptance criterion, or grant an exception merely by assigning a severity or recording a disposition. If the impact is uncertain, state the uncertainty and seek clarification rather than understating a potentially material concern.

Blocker and Major findings prevent the Reviewer from recommending the submitted result as complete in its current state. Minor and Nit findings do not automatically prevent that recommendation, but several findings may combine into a material concern. Any applicable process-model requirement or authorized decision-point criterion remains controlling.

## Finding lifecycle and disposition

Keep the finding's history traceable. A finding normally moves through the following lifecycle:

1. **Identified:** the Reviewer records the observation, severity, evidence, impact, and expected resolution.
2. **Communicated:** the finding is made available to the responsible contributor and linked to the review record.
3. **Correction in progress:** the Developer or other responsible actor addresses the finding, or requests clarification.
4. **Ready for re-review:** a correction or supporting evidence is submitted and linked to the finding.
5. **Verified:** the Reviewer checks the correction against the original concern and records the result and evidence.
6. **Closed or otherwise dispositioned:** the Reviewer records the justified final disposition. A finding is not closed solely because a change was submitted.

Use these product-neutral dispositions as appropriate:

- **Open:** the concern has been recorded and still requires action or assessment.
- **Correction in progress:** work to address the finding is underway.
- **Ready for re-review:** a proposed correction or evidence is available for assessment.
- **Verified / closed:** the Reviewer has confirmed that the concern is adequately addressed.
- **Accepted as-is:** the concern remains, but an actor with the applicable authority has explicitly accepted the resulting state. The Reviewer records the decision and its source; the Reviewer does not create that authority.
- **Deferred:** follow-up is explicitly moved to another traceable work item or later scope. Record the link and the rationale; do not use deferral to conceal an unresolved blocker.
- **Not applicable / invalid:** the finding was based on a misunderstanding, does not apply to the agreed scope, or is otherwise withdrawn. Record the reason.
- **Duplicate:** the concern is already tracked by another finding. Link the retained finding.

A finding can be closed after verification, or dispositioned through another justified route. Preserve the original observation and material status changes; do not erase or silently rewrite review history. If a correction is incomplete or introduces a related problem, keep the finding open or create a linked finding as appropriate.

### Re-review

When a correction is submitted:

- Identify the exact revision or evidence being reassessed.
- Check whether it addresses the original finding and whether it introduces regressions or new concerns.
- Rerun or inspect relevant verification where necessary.
- Record the result, evidence, and any remaining work.
- Close the finding only after its resolution has been verified, or apply another justified disposition with its authority and rationale recorded.

A new review may reveal further findings. Link them to the review and relevant work item; do not silently broaden the original finding's meaning.

## Review outcome and handover

Provide one coherent review report for the reviewed submission. It should include:

- The work item, scope, and revision reviewed.
- The criteria and evidence examined.
- A concise overall assessment.
- Findings grouped or listed with their identifiers and severities.
- Checks not performed, unavailable inputs, assumptions, and limitations.
- The recommendation and the conditions or follow-up needed.
- Links to the findings, corrections, and relevant evidence.

Use one overall report as the durable review summary, with individual findings recorded separately and linked from that report. Where the tool supports anchored findings, place each finding at the relevant location as well as including it in the overall report. A summary report does not replace the individual finding records.

The Reviewer hands the result back to the work item's responsible contributor or coordination point. The handover must make clear whether corrections are required, whether re-review is needed, and which findings remain unresolved. Record the Reviewer actor and actual participation in the work item's participation record.

### Review recommendation is not formal acceptance

A review outcome describes the Reviewer contribution. It may recommend completion, request correction, or record observations and limitations. It does not, by itself:

- Accept a product.
- Complete an activity or work item under the process model.
- Verify every requirement unless that verification was explicitly performed and evidenced.
- Approve or pass a decision point.
- Assign or exercise a formal Déesse process role.

Only the role and authority defined by the applicable process model can make the relevant formal acceptance or approval decision. A tool-specific review state, account permission, or contribution capacity does not change this.

### GitHub implementation note (non-normative)

For this repository's GitHub pull requests, the product-neutral report and finding convention can be represented as follows. These are tool mappings only; they do not change the review criteria or create process authority.

- Publish one top-level review summary in the pull-request conversation. It is the overall report and should identify the reviewed revision, scope, outcome, limitations, and all finding identifiers/severities.
- Record each actionable finding as an individual inline review comment anchored to the relevant changed lines where possible. Keep the finding's severity, evidence, impact, and expected resolution in that finding record; do not rely on the summary alone for the actionable detail.
- Use the platform's review submission choices (such as comment or request changes) only to communicate the contribution review outcome. A platform approval is not product acceptance or decision-point approval.
- When a correction is submitted, re-review it. Resolve/close the corresponding inline discussion only after the correction has been verified, or after another justified disposition has been recorded. Do not mark an unresolved concern as resolved merely because the author replied or pushed a commit.
- If a finding cannot be anchored to a changed line and is recorded only in the top-level report, update the report or add a traceable follow-up when its disposition changes; a plain conversation comment may not provide a resolvable thread lifecycle.
- Keep the top-level report and inline findings consistent. If a finding is withdrawn, duplicated, deferred, or accepted as-is, record the reason and link the relevant follow-up or authority rather than silently deleting it.

## Independence and conflicts of interest

Review should be sufficiently objective for its purpose and risk. The Reviewer must disclose a material conflict of interest or limitation that could affect the credibility of the assessment and seek an appropriate alternative or disposition.

Do not infer a mandatory separation-of-duties rule from this guide. The process documentation describes separation of duties as something that may be required where the process defines it; the repository does not currently define a complete separation-of-duties policy. Where the applicable process or project tailoring requires independent review, comply with that requirement and record the relevant evidence. Where no such rule is defined, do not invent one.

An actor may perform more than one contribution capacity where the work and review arrangements make that appropriate. Record each capacity separately. If the same actor both developed and reviewed a change, disclose that fact in the review record so the review's context is transparent; do not present self-review as independent review. If independence is required but cannot be established, stop and seek clarification.

## Automated-agent attribution and action boundaries

An automated agent may perform the Reviewer capacity when it is explicitly assigned and has the necessary task context. Attribute material agent-authored findings, review analysis, and report content to the agent, including its name and model/version and the operating human or organization where applicable. Publishing through a human-controlled account must not obscure the actual author. Keep the participation record consistent with [CONTRIBUTING.md](../CONTRIBUTING.md#recording-contribution-capacities).

Within the explicitly assigned scope, an agent may inspect the submission, analyse evidence, draft a review report, prepare findings, and recommend a review outcome. By default, the agent must not publish comments or reviews, request changes through a shared system, make approval decisions, merge changes, close work items, or otherwise alter shared project state without explicit authorization for that action or a separately documented, applicable automation policy.

Authorization to publish a review is not authorization to approve a product or decision point. Technical permissions and account identity do not establish formal process authority. An agent must not claim to have performed a human review, hold a formal process role, or make an approval decision that the process model reserves to an authorized role.

## Process-model relationship and known gaps

Use the maintained [contribution-capacity process mapping](PROCESS-MAPPING.md) to understand the currently documented relationships between the Reviewer capacity and process activities, products, outputs, evidence, roles, and decision points.

The current process documentation describes activities generally, identifies the `installation-ready` decision point and its `system-owner` responsibility, and explains the distinctions between work, review, verification, and approval. It does not define a repository-development or repository-review activity, a general Reviewer formal role, a universal review product, or a general repository-change decision point. This guide therefore describes contribution practice only; it does not fill those process-model gaps.

If review exposes a missing or contradictory process definition, record the gap and link a separate proposal. Do not add a binding activity, role assignment, product type, authority, decision point, approval criterion, or enforcement rule through this guide.

## Illustrative review dry-run

This example demonstrates the guide's finding and correction lifecycle. It is not a process-model activity definition, product definition, role assignment, or approval scenario.

1. A human actor performs the Developer capacity for a work item and records the planned and then actual participation, scope, changed artifact, and self-verification evidence. The Developer handover links the submitted revision and relevant tests.
2. A second actor performs the Reviewer capacity and records that participation separately. The Reviewer checks the acceptance criteria and relevant security/test evidence. The review identifies a **Major** finding: an applicable authorization requirement is not met. The finding records the affected location, requirement, observed behavior, impact, and expected correction.
3. The Reviewer publishes one overall report and records the Major finding as an individual, traceable finding. The outcome requests correction; the Reviewer does not claim product acceptance or decision-point approval.
4. The Developer actor corrects the issue, links the new revision, and records the relevant verification result. The finding moves to ready for re-review; it is not yet closed.
5. The Reviewer reassesses the exact revision and evidence, confirms the authorization requirement is now met, records the verification, and closes the finding. The overall report is updated to reflect the final disposition.
6. If a different actor takes over the Developer or Reviewer capacity, or one actor performs both capacities, the participation record preserves separate actor/capacity/scope entries and the material change history. Any required independence rule is taken from the applicable process definition, not invented by this guide.

The dry-run confirms that findings remain traceable across report, correction, and re-review, and that completion recommendations remain distinct from formal acceptance and approval.

## Completion checks

Before handing over the review, confirm that:

- [ ] The work item, scope, acceptance criteria, and reviewed revision are identified.
- [ ] Relevant requirements, affected products, and available process documentation were considered.
- [ ] Applicable review criteria were assessed, with non-applicable or unassessed areas explained where material.
- [ ] Findings are evidence-based, actionable, individually traceable, and assigned an appropriate severity.
- [ ] The overall report records the review outcome, limitations, and recommendation.
- [ ] Corrections have been re-reviewed before findings are marked verified / closed.
- [ ] Other dispositions include a rationale and, where required, a link to the decision or follow-up work.
- [ ] The participation record identifies the Reviewer actor, capacity, scope, and actual participation.
- [ ] Agent-authored content is attributed accurately and shared-state actions were authorized.
- [ ] The handover identifies unresolved findings and the next required action.
- [ ] No product acceptance or decision-point approval is claimed without the applicable process authority.

## Related guidance

- [Common contribution rules and workflow](../CONTRIBUTING.md)
- [Agent entry point](../AGENTS.md)
- [Developer guide](DEVELOPER.md)
- [Contribution-capacity process mapping](PROCESS-MAPPING.md)
- [Activities](../docs/process/activities.md)
- [Roles](../docs/process/roles.md)
- [Products](../docs/process/products.md)
- [Decision points](../docs/process/decision-points.md)
