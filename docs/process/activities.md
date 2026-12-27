# Activities (Aktivitäten)

## Purpose

An **activity** is a defined unit of work in a project's process model. It describes the purpose of the work, when it applies, which roles are responsible or participate, what inputs are needed, which products it creates or changes, and how completion is assessed.

A project uses the activities included in its selected process profile, together with explicit project-specific tailoring. An activity definition is not the same as a task: an activity describes the repeatable process; a task records a concrete instance of work in a project.

This document describes the intended Déesse process model. It does not assert that an activity engine, task generator, task lifecycle, or automated process execution has been implemented.

## Relationships

| Element | Relationship to an activity |
|---|---|
| Project and process profile | The project selects a profile that defines the applicable activities. Tailoring records justified inclusions, exclusions, or adaptations. |
| Roles | The activity identifies a responsible role and any participating roles. Actual people or accounts are assigned to roles at project level. |
| Inputs | Products, information, prior decisions, or evidence needed before work starts. |
| Outputs | Products created or updated by performing the activity. |
| Tasks | Concrete project work items that refer back to the activity definition and record execution. |
| Evidence | Records that support completion, review, verification, or acceptance. |
| Decision points | Gates that assess required products and approvals; activity outputs may contribute to those gates. |
| Traceability | Links to requirements, risks, issues/changes, related products, evidence, and downstream decisions. |

## Activity definition

An activity definition should specify, where applicable:

- **Identifier and name:** a stable identifier within the process profile and a readable name.
- **Purpose and applicability:** why the activity exists and under which project or profile conditions it applies.
- **Preconditions:** conditions that must hold before work begins.
- **Dependencies:** required preceding activities, products, or decisions.
- **Responsible and participating roles:** who is accountable for coordinating the work and who contributes, reviews, or verifies it.
- **Inputs and outputs:** required information and products created or updated.
- **Completion criteria:** observable conditions for considering the activity's work complete.
- **Verification evidence:** records showing that the completion criteria and relevant product criteria were checked.
- **Traceability:** related requirements, risks, issues/changes, products, and decision points.

If an element is not applicable, the process definition should say so where its absence could otherwise cause ambiguity.

## Execution and completion

The intended process is:

1. Determine whether the activity applies under the project's selected and tailored profile.
2. Check its preconditions, dependencies, and required inputs.
3. Create or identify project task records for the work.
4. Assign the responsible and participating roles.
5. Perform the work and create or update the specified products.
6. Record the evidence required by the completion criteria.
7. Review the result and record the task outcome.
8. Make resulting products and evidence available to dependent activities and decision points.

The repository does not yet define an implemented task-state model or transition rules. Those details require a separately reviewed process-engine design.

A task marked complete is an execution record; it does not automatically mean that every output product has been accepted or that a decision point has passed. Product assessment and decision-point approval remain distinct. See [Decision Points](decision-points.md).

## Dependencies, decision points, and traceability

Dependencies should be explicit in the process model and should identify the preceding activity, required product, or decision. Do not rely solely on document ordering to imply a dependency.

Decision points assess whether required products have reached their required states and whether the responsible roles have recorded the required approval. Activities contribute by producing or updating those products and by recording supporting evidence.

Traceability should work in both directions:

- From a requirement, risk, issue, or change to the activities and tasks that address it.
- From an activity or task to its inputs, outputs, evidence, and relevant decision points.

For repository changes, follow [CONTRIBUTING](../../CONTRIBUTING.md): the issue records the need and acceptance criteria; the pull request links the change to that issue; affected products and verification evidence are updated as applicable.

## Conceptual bootstrap example

The identifiers below are drawn from the root README's `bootstrap-minimal` example and the process documents. The role allocation and criteria are illustrative, not an approved responsibility matrix.

| Field | Example |
|---|---|
| Activity | `configure-identity` |
| Project / profile | `system-bootstrap` / `bootstrap-minimal` |
| Purpose | Configure identity and permission settings for controlled operation |
| Responsible role | `bootstrap-operator` (illustrative) |
| Participating role | `security-owner` (illustrative review) |
| Input | `administrator-account` |
| Output | `identity-configuration` |
| Preconditions | The installation context and administrator account are available |
| Completion criteria | Required identity settings are configured and checked against the project's approved configuration |
| Evidence | Configuration record and verification result linked to `identity-configuration` |
| Downstream decision point | `installation-ready` |

This is a conceptual process example. It does not assert that identity configuration, task creation, role assignment, evidence capture, or automated decision-point evaluation is implemented.

## Relationship to V-Modell XT

V-Modell XT is Déesse's reference process model. The activity fields, identifiers, and execution conventions in this document are Déesse's own explicit tailoring; they must not be presented as mandatory V-Modell XT terminology or as a complete reproduction of the reference model.

See the [V-Modell XT reference information](../../CONTRIBUTING.md#v-modell-xt-references).
