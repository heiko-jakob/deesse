# Roles (Rollen)

A role defines a set of responsibilities, authority, and accountability within a project. In Déesse, roles are part of the process model. A role definition is distinct from the assignment of a concrete person or account to that role in a specific project.

## Role definition versus assignment

- **Role definition**: Describes responsibilities, required competences, and the products and activities for which the role is accountable or participates. Role definitions are part of the process model and are subject to project-specific tailoring.
- **Role assignment**: The binding of a person, GitHub account, or system identity to a role within a concrete project. Assignments are recorded in the project and may change over time.

## Responsibilities and accountability

- The role responsible for a product is accountable for that product reaching the required state.
- The role responsible for an activity is accountable for the activity’s execution and its produced products.
- Participating roles contribute to an activity or product but do not carry the primary accountability.
- Review, verification, and approval responsibilities are assigned to specific roles (for example, the role that must approve a decision point).

## Participation in the process

- Roles participate in activities according to the process profile selected for the project.
- Role assignments can be tailored per project. Separation of duties is applied where relevant, especially for security-sensitive activities such as bootstrap and operational approval.
- Evidence of review, verification, or approval is recorded against the responsible role and the affected products or decision points.

## Example (conceptual — bootstrap)

The following roles appear in the existing repository documentation and are used here as conceptual examples only. They do not imply that the roles or the associated controls are already implemented.

| Role ID | Responsibility (conceptual) |
|---------|-----------------------------|
| `bootstrap-operator` | Performs bootstrap activities (e.g. configuring identity) and produces the corresponding products. |
| `system-owner` | Accountable for the overall installation and for approving the `installation-ready` decision point. |
| `security-owner` | Provides security-related review or approval where separation of duties is required during bootstrap or approval. |

In a concrete project these role definitions would be assigned to accounts, and the assignments would be recorded for traceability.

## Relation to V-Modell XT

V-Modell XT is the reference process model. Déesse documents its own explicit tailoring of roles, responsibilities, and assignments. The descriptions above are Déesse’s representation; they do not claim that V-Modell XT mandates these specific role identifiers or this assignment model.

See the [V-Modell XT 2.4.0 release](https://ftp.tu-clausthal.de/pub/institute/informatik/v-modell-xt/Releases/2.4/) and the [complete process documentation (PDF)](https://ftp.tu-clausthal.de/pub/institute/informatik/v-modell-xt/Releases/2.4/Dokumentation/V-Modell-XT-Gesamt.pdf) for the reference model.
