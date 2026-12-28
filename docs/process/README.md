# Process Documentation

This directory defines Déesse's process concepts and repository-specific tailoring, aligned with selected V-Modell XT concepts.

## Contents

- [Metamodel proposal](metamodel.md) — proposed conceptual metamodel; under independent review and not yet accepted
- [Activities](activities.md) — Units of process work, including inputs, outputs, responsibilities, dependencies, and completion criteria
- [Roles](roles.md) — Role definitions, project assignments, responsibilities, and approval authority
- [Products](products.md) — Product types and examples
- [Decision Points](decision-points.md) — Quality gates and their required products and approvals

## How to read these documents

These documents describe the intended process model and the conventions currently defined by the repository. The metamodel document is explicitly a proposal until reviewed and accepted. None of these documents implies that a process engine, task lifecycle, role-assignment service, evidence store, or automated approval mechanism has been implemented.

The root [README](../../README.md) describes the product direction and bootstrap concept. [CONTRIBUTING](../../CONTRIBUTING.md) defines the repository's contribution workflow and its explicit tailoring of V-Modell XT concepts. Architecture decisions are recorded in the [architecture documentation](../architecture/README.md).

## Principles

- Process elements are intended to be represented as structured, versioned models.
- Every repository change is traceable to an issue.
- Bootstrap is conceived as an internal project.
- Bootstrap operations are required to be idempotent.
- Products and evidence support assessment at decision points.
- Project-specific tailoring is explicit and traceable.

## Reference model

V-Modell XT is a reference process model, not a source of Déesse-specific Git conventions or implementation requirements. Déesse documents its own tailoring; see the V-Modell XT references in [CONTRIBUTING](../../CONTRIBUTING.md#v-modell-xt-references).
