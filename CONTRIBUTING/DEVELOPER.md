# Developer contribution guide

## Purpose and applicability

This guide defines the working instructions for an actor performing the **Developer contribution capacity** on a repository work item. It applies to implementation and maintenance changes, including changes to source code, configuration, tests, architecture documentation, and process documentation.

A Developer is a contribution capacity, not a Déesse formal process role. The actor may be a human contributor or an automated agent. The capacity selects these working instructions; it does not assign process responsibilities or grant authority to accept products or approve decision points.

Follow [CONTRIBUTING.md](../CONTRIBUTING.md) for the common repository rules and lifecycle. This guide supplements those rules and does not replace them. The maintained [contribution-capacity process mapping](PROCESS-MAPPING.md) records how this capacity relates to the process documentation currently available.

## Responsibilities

When performing the Developer capacity:

1. Understand the requested outcome and establish the bounded scope before changing repository content.
2. Identify applicable requirements, acceptance criteria, constraints, risks, dependencies, affected products, and relevant process documentation.
3. Check that required inputs and preconditions are available; identify unresolved gaps instead of assuming answers.
4. Plan and perform the change in a way that is focused, traceable, maintainable, and consistent with the repository's architecture and conventions.
5. Update all affected products and supporting documentation, not only the immediately visible implementation.
6. Verify the result against the acceptance criteria and applicable requirements.
7. Record verification evidence and link it to the work item and affected products.
8. Hand over a reviewable change with enough context for another actor to assess it.

The Developer is responsible for performing and recording the work and its self-verification. This does not make the Developer the formal process owner of an activity or product, and does not imply product acceptance.

## Before implementation

### Establish the task and scope

- Read the work item, its acceptance criteria, relevant discussion, and linked dependencies.
- Confirm the intended result, exclusions, affected versions or configurations, and expected deliverables.
- Identify ambiguities, contradictory instructions, missing acceptance criteria, or scope that cannot be completed safely. Stop the affected work and seek clarification through the [documented escalation route](../CONTRIBUTING.md#guidance-precedence-and-conflicts) rather than silently choosing an interpretation.
- Keep the change focused on the agreed work item. If implementation reveals independently reviewable work or a process-model gap, record and link a separate proposal instead of expanding scope without agreement.

### Identify applicable requirements and process context

Identify, where relevant:

- Stakeholder, system, software, hardware, security, safety, and quality requirements.
- Architecture decisions, interfaces, constraints, and compatibility expectations.
- Risks, dependencies, affected configurations, and supported product versions.
- Existing products, activities, formal process roles, decision points, and required evidence.
- Tests, analyses, reviews, or other verification methods needed to demonstrate the acceptance criteria.

Use the current process documentation as the authority for formal process semantics:

- [Activities](../docs/process/activities.md) describe activity definitions and execution concepts.
- [Roles](../docs/process/roles.md) describe formal role responsibilities and authority.
- [Products](../docs/process/products.md) describes currently identified product types.
- [Decision points](../docs/process/decision-points.md) describes the currently documented decision point.

The process documents explicitly leave some activity assignments and responsibility mappings undefined. Do not infer a formal role, activity assignment, product state, approval, or decision-point criterion from a contribution capacity, file ownership, account permission, or tool workflow. Record a relevant gap in the work item and request clarification through the [documented escalation route](../CONTRIBUTING.md#guidance-precedence-and-conflicts), or propose a separately governed process change.

### Check preconditions and inputs

Before implementation, confirm that:

- The work item exists and its scope is sufficiently clear.
- Required source material, specifications, dependencies, and access are available.
- The intended base and target branches and affected product version are understood, following the branch-selection procedure in [CONTRIBUTING.md](../CONTRIBUTING.md).
- Required decisions or approvals that are genuine preconditions have been recorded by the authority identified in the applicable process documentation.
- The planned verification can be performed, or any limitation is identified before it affects the result.

Do not treat the absence of a documented precondition as permission to invent one. Raise uncertainty where it could affect correctness, safety, security, compatibility, or acceptance.

## Implementation authorization precondition

The required sequence for work on Déesse itself is: **valid issue → immutable proposal-only revision (`docs/governance/` only) → review → separate explicit implementation authorization → implementation commits**. Committing a proposal-only artifact passing the `BOOTSTRAP-REVIEW-GATE.md` §3 objective scope test (`docs/governance/`-only, zero target/source/config/test/template/workflow/scaffolding changes) is permitted preparation/evidence, not implementation and not authorization.

Before creating implementation changes or implementation commits for work on Déesse itself, verify all of the following against the linked work-item record:

1. A versioned solution proposal exists and its exact revision is preserved by an immutable Git commit/blob reference.
2. A review record explicitly records **REVIEW PASSED** for that exact revision, including reviewer actors, contribution capacities, operating relationships, independence assessment, scope, findings, and dispositions.
3. A separate implementation-authorization record names the authorized decision-maker and authority basis, identifies the exact reviewed proposal revision and review record, and states accepted conditions and limitations.
4. The work item has not materially changed since that authorization. If it has, stop and obtain re-review and renewed authorization.
5. The risk classification and rationale are recorded. The Reviewer must assess or challenge the classification; the implementation-authorization authority confirms it. Disputed or undocumented classification defaults to high-risk. High-risk work requires the reviews that the [Déesse development profile](../docs/process/profiles/deesse.md) sets out.

A status label, PR approval, merge permission, or tool/account permission is not review evidence or implementation authorization. The bootstrap gate applies only to work on Déesse itself, not work performed with Déesse for another Project. Follow [BOOTSTRAP-REVIEW-GATE.md](BOOTSTRAP-REVIEW-GATE.md).

## Implementation and product maintenance

- Implement only the agreed scope and preserve existing behavior unless a change is required by the work item.
- Follow the repository's established language, architecture, security, compatibility, and documentation conventions.
- Update requirements, architecture, process documentation, configuration, tests, and other affected products when the change makes them inaccurate or incomplete.
- Keep process-model changes separate from ordinary implementation. A contribution guide cannot authorize changes to formal role definitions, assignments, authority, activities, decision points, approval criteria, or enforcement.
- Preserve traceability from the work item to changed products, requirements, decisions, and verification evidence.
- Do not commit credentials, secrets, generated local state, or unrelated changes.
- For bootstrap or migration changes, preserve safe repeated execution and verify idempotency as required by the common contribution rules.
- Record design choices and unresolved trade-offs where they materially affect maintainability, compatibility, security, or future work.

If the implementation exposes a missing or contradictory process definition, describe the gap and link a separate proposal. Do not fill the gap with a binding rule in code or contribution documentation.

## Developer self-verification

Verify the change before handing it to review. At minimum:

1. Check every acceptance criterion and applicable requirement against the resulting products.
2. Run the tests, static checks, formatters, documentation checks, and other validation relevant to the changed files.
3. For behavior changes, check expected behavior and relevant failure or boundary cases.
4. For interfaces or shared contracts, check compatibility and affected consumers where relevant.
5. For security-sensitive changes, examine trust boundaries, input validation, authorization, secret handling, and failure behavior as applicable.
6. For bootstrap or migration changes, verify safe repeated execution.
7. Check that documentation, examples, and links agree with the implementation.
8. Review the final diff for accidental changes, omissions, and unrelated content.

Record the commands or methods used, the outcome, and any limitations. A test that was not run must not be reported as passed. If verification is blocked or incomplete, state why, identify the affected criteria, and seek an explicit disposition; do not conceal the gap.

Self-verification is evidence produced by the Developer. It is not a substitute for a required independent review, a separately assigned verification responsibility, product acceptance, or approval at a decision point.

## Expected outputs and completion checks

The Developer handover should include, as applicable:

- The implemented or updated products.
- Updated tests, specifications, architecture, or process documentation required by the change.
- A traceable participation record identifying the actor, Developer capacity, scope, and actual participation, following [Recording contribution capacities](../CONTRIBUTING.md#recording-contribution-capacities).
- A concise account of the implementation and any material design decisions.
- Verification evidence: checks performed, commands or methods, results, and known limitations.
- Links from the work item to the change submission, affected products, and evidence.
- Explicitly recorded unresolved risks, deviations, assumptions, follow-up work, and process-definition gaps.

The Developer's work is ready for handover when the agreed implementation is present, applicable self-verification has been performed or its limitations are disclosed, traceability is updated, and the next actor can review the result without reconstructing the work from undocumented context.

A completed Developer handover does not itself mean that the work item is complete, the products are accepted, or a decision point has passed. Those outcomes depend on the applicable review, verification, acceptance, and approval arrangements.

## Review and handover

- Submit the change for review using the repository workflow in [CONTRIBUTING.md](../CONTRIBUTING.md). For automated agents, creating or updating a remote branch or publishing a review submission is subject to the [shared-state action boundary](../CONTRIBUTING.md#guidance-precedence-and-conflicts); explicit authorization is required.
- Identify affected products, requirements, decision points, verification evidence, and any areas requiring particular reviewer attention.
- Respond to findings, make corrections within the agreed scope, and rerun affected checks. Record the correction and updated evidence.
- Keep the participation record accurate if another actor takes over or performs an additional capacity. Preserve material changes as history.
- Do not mark a review finding resolved or claim acceptance merely because a code change was made; provide evidence so the appropriate reviewer or authority can assess it.

Review is a distinct contribution capacity. Follow the [Reviewer guide](REVIEWER.md) when performing that capacity; do not infer Reviewer responsibilities from this guide.

## Illustrative development-task dry-run

This example demonstrates how the Developer capacity is performed and handed over for review. It is a contribution-workflow example, not a process-model activity definition, product definition, role assignment, or approval scenario.

1. A work item describes a bounded change to a documented requirement and identifies its acceptance criteria, affected artifacts, constraints, and expected verification. Human actor A is recorded as **planned Developer** for that scope.
2. Actor A checks the task inputs and relevant process documentation. No repository-development activity, formal Developer role, or general repository-change decision point is inferred where the process model does not define one.
3. Actor A implements the agreed change, updates the affected documentation and tests, and links the resulting revision and artifacts to the work item. The participation record is updated from planned to **actually performed**, preserving the original entry and recording the material change with an ISO 8601 timestamp.
4. Actor A performs self-verification against each acceptance criterion, runs the applicable tests and documentation checks, and records the commands, results, and any limitations. The handover links the changed artifacts and evidence and identifies any unresolved risks or assumptions.
5. Human actor B is recorded separately as **planned Reviewer** for the submitted revision. Actor B performs the Reviewer capacity under [REVIEWER.md](REVIEWER.md), records actual participation, and reports one actionable finding with its evidence, impact, severity, and expected resolution. Actor B's review recommendation is not product acceptance or decision-point approval.
6. Actor A remains responsible for the Developer follow-up: corrects the finding, links the new revision, reruns the affected checks, and records the updated evidence. The participation history retains both actors' entries; it does not overwrite Actor A's earlier work or attribute implementation to Actor B.
7. Actor B re-reviews the exact corrected revision and evidence, records whether the finding is verified or otherwise dispositioned, and hands the outcome back. The finding is not closed merely because a correction was submitted.
8. The work-item record links the issue, revisions, affected artifacts, verification evidence, review report, and finding history. Completion of this contribution workflow does not itself assert formal product acceptance or passage of a decision point.

The example demonstrates multiple actors performing distinct contribution capacities, planned-to-actual participation updates, correction and re-review, and traceability across the handover.

## Related guidance

- [Common contribution rules and workflow](../CONTRIBUTING.md)
- [Agent entry point](../AGENTS.md)
- [Contribution-capacity process mapping](PROCESS-MAPPING.md)
- [Process documentation](../docs/process/README.md)
