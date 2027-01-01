# Activities

## Purpose

An **activity** is a defined unit of work in a project's process model. It describes the purpose of the work, when it applies, which roles are responsible or participate, what inputs are needed, which products it creates or changes, and how completion is assessed.

A project uses the activities included in its selected process profile, together with explicit project-specific tailoring. An activity definition is not the same as a task. The definition describes the repeatable process. An activity execution is one occurrence of it in a project, and a task is a concrete unit of work within that execution.

This document describes the intended Déesse process model. It does not assert that an activity engine, task generator, task lifecycle, or automated process execution has been implemented.

## Relationships

| Element | Relationship to an activity |
|---|---|
| Project and process profile | The project selects a profile that defines the applicable activities. Tailoring records justified inclusions, exclusions, or adaptations. |
| Roles | The activity identifies a responsible role and any participating roles. Actual people or accounts are assigned to roles at project level. |
| Inputs | Products, information, prior decisions, or evidence needed before work starts. |
| Outputs | Products created or updated by performing the activity. |
| Activity executions | Occurrences of the activity definition in a project. Each refers to exactly one definition revision. |
| Tasks | Concrete project work items. Each belongs to exactly one activity execution and through it refers to the activity definition. |
| Evidence | Records that support completion, review, verification, or acceptance. |
| Decision points | Gates that assess required products and approvals; activity outputs may contribute to those gates. |
| Traceability | Links to requirements, risks, issues/changes, related products, evidence, and downstream decisions. |

## Definitions, executions, and tasks

These are design-stage rules from [Issue #83](https://github.com/heiko-jakob/deesse/issues/83), proposal v5. They are not an accepted process metamodel (see [Issue #12](https://github.com/heiko-jakob/deesse/issues/12)) and describe no implemented behavior. **MUST** and **MUST NOT** state what a conforming model has to satisfy.

The levels M1a, M1b, and M0 are explained in [Modelling levels](README.md#modelling-levels).

The three concepts are mandatory and distinct:

- `ActivityDefinition` is an immutable, versioned M1a definition.
- `ActivityExecution` is an M0 occurrence of exactly one pinned `ActivityDefinition` revision in one project scope and one pinned M1b configuration.
- `Task` is an M0 assignable unit of work belonging to exactly one `ActivityExecution`.

The following cardinalities are normative:

| Relationship | Cardinality | Guard / invariant |
|---|---:|---|
| ActivityDefinition revision → ActivityExecution | `1 : 0..*` | Each execution references exactly one immutable definition revision. A definition may have no executions or many executions. |
| ActivityExecution → Task | `1 : 0..*` while planned; `1 : 1..*` once started | A planned execution may have no tasks. Before the execution enters an active/started state, at least one task MUST exist. |
| Task → ActivityExecution | `1 : 1` | Every task belongs to exactly one execution. A task MUST NOT exist independently or be shared across executions. |
| ActivityExecution → ActivityDefinition | `1 : 1` | An execution MUST NOT combine tasks derived from different definition revisions. |

A profile MAY constrain an execution to exactly one task (`1:1`) where that is appropriate, including a linear minimal profile. This is a profile-level restriction of the M2 cardinality, not a different metamodel.

An execution MUST retain the exact ActivityDefinition revision and M1b configuration revision under which it was opened. Updating a definition or project configuration MUST NOT mutate an existing execution's references. A task reassignment changes the task's assignment history, not its identity or execution ownership. A task moved to a different execution MUST be represented by a newly created task linked to the prior task; ownership is immutable.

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

## Bootstrap activity catalogue

This catalogue defines the six reusable technical activities referenced by the README's `bootstrap-minimal` example. The stable IDs are the identifiers; the display names are the corresponding Bootstrap Process table labels.

**Role-allocation status:** No complete responsibility matrix for these activities has been approved. The role IDs `bootstrap-operator` and `security-owner` appear in the profile as conceptual examples only; they must not be interpreted as assigned responsible or participating roles. The responsible and participating role assignments for each activity remain to be defined through the applicable process/profile work. Only `system-owner` as the approving role for the `installation-ready` decision point is currently documented as binding. Actual actors/principals are associated through project-specific assignments or execution records, not embedded in reusable activity definitions.

### Stable identifier and display-name mapping

| Activity ID | Display name / Bootstrap Process label | Output product |
|---|---|---|
| `capture-installation-context` | Capture installation context | `installation-context` |
| `configure-administrator` | Configure administrator account | `administrator-account` |
| `configure-identity` | Configure identity and permissions | `identity-configuration` |
| `configure-system` | Configure system parameters | `system-configuration` |
| `activate-process-baseline` | Activate process baseline | `process-baseline` |
| `verify-installation` | Verify installation | `installation-verification-report` |

### `capture-installation-context` — Capture installation context

- **Purpose and applicability:** Establish a traceable description of the target installation and its deployment context. Applies to every `system-bootstrap` project.
- **Preconditions:** The bootstrap project exists and the deployment target can be identified.
- **Dependencies:** None among the six bootstrap activities.
- **Responsible role:** Unassigned; no formal process-role ID is allocated by the current design baseline.
- **Participating roles:** Unassigned; no formal process-role IDs are allocated by the current design baseline. See the role-allocation note above.
- **Inputs:** Deployment and environment information, intended instance identity, selected bootstrap profile/version, and references to required services. Secret values must not be copied into the product.
- **Output:** `installation-context`.
- **Completion criteria:** The context identifies the target instance, deployment/environment characteristics, selected profile baseline, and required service dependencies sufficiently for subsequent configuration and verification.
- **Verification evidence:** A completeness check and traceable references to the source of the recorded environment information.
- **Traceability:** `system-bootstrap`, deployment/change record, selected `bootstrap-minimal` profile version, and downstream bootstrap activities.

### `configure-administrator` — Configure administrator account

- **Purpose and applicability:** Establish the initial administrator identity needed to administer the installation securely.
- **Preconditions:** `installation-context` is available.
- **Dependencies:** `capture-installation-context`.
- **Responsible role:** Unassigned; no formal process-role ID is allocated by the current design baseline.
- **Participating roles:** Unassigned; no formal process-role IDs are allocated by the current design baseline. See the role-allocation note above.
- **Inputs:** `installation-context`, approved account/bootstrap policy, and securely handled credential material.
- **Output:** `administrator-account`.
- **Completion criteria:** The initial administrator account exists, can authenticate, has only the intended administrative authority, and any temporary credential has been replaced or securely handled. No default password is permitted.
- **Verification evidence:** Successful authentication and an auditable check of the account's assigned authority. Evidence must not contain passwords, tokens, recovery codes, or other secret values.
- **Traceability:** `installation-context`, account provisioning/change record, and downstream identity configuration.

### `configure-identity` — Configure identity and permissions

- **Purpose and applicability:** Configure the identity and authorization mechanisms required for controlled system operation.
- **Preconditions:** `installation-context` and `administrator-account` are available.
- **Dependencies:** `capture-installation-context`, `configure-administrator`.
- **Responsible role:** Unassigned; no formal process-role ID is allocated by the current design baseline.
- **Participating roles:** Unassigned; no formal process-role IDs are allocated by the current design baseline. See the role-allocation note above. The existing `security-owner` example is not an approved assignment.
- **Inputs:** `installation-context`, `administrator-account`, and the intended identity/authorization configuration.
- **Output:** `identity-configuration`.
- **Completion criteria:** Required authentication and authorization settings are configured; the administrator can authenticate; permissions behave according to the approved configuration; and audit events are generated for relevant security actions.
- **Verification evidence:** Authentication test, permission checks, and audit-event evidence linked to the configuration. No secret values are included.
- **Traceability:** Identity/security requirements, `administrator-account`, configuration changes, and downstream system verification.

### `configure-system` — Configure system parameters

- **Purpose and applicability:** Configure the application and infrastructure parameters required for the intended system instance.
- **Preconditions:** `installation-context`, `administrator-account`, and `identity-configuration` are available.
- **Dependencies:** `capture-installation-context`, `configure-administrator`, `configure-identity`.
- **Responsible role:** Unassigned; no formal process-role ID is allocated by the current design baseline.
- **Participating roles:** Unassigned; no formal process-role IDs are allocated by the current design baseline. See the role-allocation note above.
- **Inputs:** Installation context, administrator and identity configuration, deployment parameters, and references to required services.
- **Output:** `system-configuration`.
- **Completion criteria:** Required system settings are present and syntactically valid; persistence and required services are configured; and the configuration is consistent with the selected installation context.
- **Verification evidence:** Configuration validation, migration/persistence checks, and required service reachability results.
- **Traceability:** Deployment requirements, `installation-context`, identity configuration, and system configuration changes.

### `activate-process-baseline` — Activate process baseline

- **Purpose and applicability:** Establish the versioned process baseline used to govern the bootstrap project and subsequent operation.
- **Preconditions:** The installation context and required administrator, identity, and system configuration products are available.
- **Dependencies:** `capture-installation-context`, `configure-administrator`, `configure-identity`, `configure-system`.
- **Responsible role:** Unassigned; no formal process-role ID is allocated by the current design baseline.
- **Participating roles:** Unassigned; no formal process-role IDs are allocated by the current design baseline. See the role-allocation note above.
- **Inputs:** `installation-context`, `identity-configuration`, `system-configuration`, and the selected `bootstrap-minimal` profile version.
- **Output:** `process-baseline`.
- **Completion criteria:** The selected profile is validated, its version and tailoring are recorded, and the resulting baseline is identifiable and available to the bootstrap project.
- **Verification evidence:** Profile validation result and a traceable record identifying the activated baseline/version.
- **Traceability:** Profile source/version, tailoring rationale, installation context, and project baseline record.

### `verify-installation` — Verify installation

- **Purpose and applicability:** Assess whether the configured installation satisfies the defined technical, security, and process-readiness checks.
- **Preconditions:** The five preceding output products are available for assessment.
- **Dependencies:** `capture-installation-context`, `configure-administrator`, `configure-identity`, `configure-system`, `activate-process-baseline`.
- **Responsible role:** Unassigned; no formal process-role ID is allocated by the current design baseline.
- **Participating roles:** Unassigned; no formal process-role IDs are allocated by the current design baseline. See the role-allocation note above. This definition does not impose an independent-verifier or separation-of-duties rule.
- **Inputs:** `installation-context`, `administrator-account`, `identity-configuration`, `system-configuration`, and `process-baseline`.
- **Output:** `installation-verification-report`.
- **Completion criteria:** The report records the checks performed, their results, the product/baseline versions assessed, identified deviations, and references to supporting evidence. The report must clearly identify failed, incomplete, or not-performed checks; it must not represent an incomplete verification as successful.
- **Verification evidence:** Technical checks (database, migrations, required services, configuration), security checks (authentication, permissions, secret handling, audit events), and process checks (profile/baseline and required work/evidence availability).
- **Traceability:** All five input products, their versions, verification criteria, test/evidence records, deviations, and the `installation-ready` decision point.

### Boundary to the installation-ready decision

The six activities above produce the six required products: five configuration/baseline products and the verification report. The `installation-ready` decision point evaluates those products and the required approval; it is not an activity. Its authorized decision role is `system-owner`, and its `operational-approval` decision record is an output of that evaluation. See [Decision Points](decision-points.md) and [Products](products.md).

The definitions are a documented design-stage baseline. They do not establish formal process-model acceptance, an approved activity responsibility matrix, a task-state model, or implemented runtime execution.

## Execution and completion

The intended process is:

1. Determine whether the activity applies under the project's selected and tailored profile.
2. Check its preconditions, dependencies, and required inputs.
3. Open an activity execution for the exact definition revision and project configuration, and create its task records. At least one task must exist before the execution starts.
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

## Bootstrap activity examples

The canonical definitions and role-allocation status for all six bootstrap activities are maintained in the [Bootstrap activity catalogue](#bootstrap-activity-catalogue) above. Do not define an activity ID a second time in a separate example. Profile-specific role assignments belong in the relevant profile or project assignment records; the catalogue deliberately leaves them unassigned until a responsibility matrix is approved.

## Relationship to V-Modell XT

V-Modell XT is Déesse's reference process model. The activity fields, identifiers, and execution conventions in this document are Déesse's own explicit tailoring; they must not be presented as mandatory V-Modell XT terminology or as a complete reproduction of the reference model.

See the [V-Modell XT reference information](../../CONTRIBUTING.md#v-modell-xt-references).
