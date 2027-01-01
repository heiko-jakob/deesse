# Roles (Rollen)

## Purpose

A **role** describes responsibilities, authority, and expected contributions within a project's process. Roles help identify who performs work, maintains products, reviews results, verifies evidence, and makes or records decisions.

A role definition belongs to a process model. A **role assignment** connects a person or account to that role in a particular project and scope. A role is not itself a person, account, job title, team, or permission group.

This document describes the intended Déesse process model. It does not assert that identity management, role assignment, access control, approval enforcement, or separation-of-duties controls have been implemented.

## Role definitions and assignments

| Concept | Meaning |
|---|---|
| Role definition | Reusable description of responsibilities, authority, accountability, and process participation |
| Role assignment | Project-specific association between a person or account and a role |
| Assignment scope | The project and, where needed, the activities or decisions covered by the assignment |
| Assignment validity | The period during which the assignment is effective, including replacement or revocation |

A process profile may define roles without assigning people to them. Assignments are made for concrete projects and should be reviewable and traceable. Project-specific tailoring that changes responsibilities or authority should be explicit, justified, and approved through the applicable project process.

A person may hold more than one role only where the project's rules allow it. Multiple people may share a role if the process defines how responsibility and decisions are coordinated. Temporary substitutions, delegation, conflicts, and handovers should be recorded so accountability remains clear.

## Responsibilities, authority, and accountability

A role definition should state, where applicable:

- **Responsibilities:** work and products the role is expected to perform, maintain, review, or deliver.
- **Authority:** decisions or actions the role is permitted to make.
- **Accountability:** outcomes for which the role is answerable, including completion and escalation.
- **Participation:** activities and decision points in which the role contributes.
- **Constraints:** independence, conflict-of-interest, access, or separation-of-duties requirements.

Responsibilities should be observable. For example, "responsible for quality" is insufficient unless the relevant products, activities, checks, and decisions are identified.

## Participation in activities and products

Activities identify the roles responsible for and participating in work. Products may identify responsibilities for creation, maintenance, review, verification, or acceptance. These responsibilities should be stated in the applicable process definition rather than inferred from a role's name.

The responsible role for an activity coordinates its execution and the expected result. Participating roles may perform work, provide specialist input, review outputs, or supply verification evidence. Product responsibility does not automatically confer approval authority at a decision point.

See [Activities](activities.md) for the relationship between roles, activities, tasks, and outputs, and [Products](products.md) for product concepts.

## Review, verification, and approval

These are distinct responsibilities:

- **Performing work** creates or updates a product.
- **Reviewing** evaluates a product or work result against stated criteria.
- **Verifying** records whether specified requirements or completion criteria have been met.
- **Approving** records an authorized decision, such as passing a decision point.

A process definition should identify the role responsible for each required check or decision. Task completion must not be treated as automatic product acceptance or approval.

The current [Decision Points](decision-points.md) document identifies `system-owner` as the responsible role for `installation-ready`. The repository does not yet define a complete responsibility matrix for the individual bootstrap activities. The six activity definitions in [Activities](activities.md) therefore leave responsible and participating role allocations explicitly unassigned; the `bootstrap-operator` and `security-owner` examples are not binding assignments. Do not infer activity responsibility or separation of duties from those role identifiers.

## Separation of duties

Separation of duties may be necessary when one person performing, reviewing, verifying, and approving the same work would undermine confidence in the result or create an unacceptable security risk.

Where independence is required, the process profile should specify:

1. Which duties must be separated and why.
2. Which roles must be independent.
3. Whether a person may hold multiple relevant roles.
4. How exceptions are authorized and recorded.
5. What evidence demonstrates that the required independence was respected.

The repository has not yet defined a complete separation-of-duties policy or implemented technical enforcement. Do not infer one from the example role names.

## Conceptual bootstrap roles

Only one bootstrap role currently has a documented binding responsibility in the repository:

| Role ID | Example name | Documented responsibility |
|---|---|---|
| `system-owner` | System Owner | Accountable for the system and responsible for the `installation-ready` approval identified in [Decision Points](decision-points.md) (unassigned to any person/account in this repository). |

### Illustrative / candidate roles (non-normative)

The following identifiers appear in the root README's illustrative `bootstrap-minimal` example only. They are **outside the binding role catalogue**, carry **no assigned activities** in [Activities](activities.md), and must not be treated as approved responsibilities or separation-of-duties controls:

| Role ID | Example name | Illustrative focus (non-binding) |
|---|---|---|
| `bootstrap-operator` | Bootstrap Operator | Could perform or coordinate installation configuration activities if assigned by a future accepted profile |
| `security-owner` | Security Owner | Could provide security-focused input or review if required and assigned by a future accepted profile |

Other activity, product, review, and verification assignments must be defined in a reviewed, accepted process profile before they are treated as binding process rules.

### Illustrative assignment

A project could assign a named operator to `bootstrap-operator`, an accountable person to `system-owner`, and a security specialist to `security-owner`. The actual people or accounts, assignment validity, permissions, and independence checks would be project configuration. No real identities or access rights are implied.

## Relationship to V-Modell XT

V-Modell XT is Déesse's reference process model. The role definitions, identifiers, assignments, and responsibility conventions in this document are Déesse's own explicit tailoring; they must not be presented as mandatory V-Modell XT terminology or as a complete reproduction of the reference model.

See the [V-Modell XT reference information](../../CONTRIBUTING.md#v-modell-xt-references).
