# Process Documentation

This directory defines Déesse's process concepts and repository-specific tailoring, aligned with selected V-Modell XT concepts.

## Contents

- [Process metamodel](metamodel.md) — conceptual metamodel
- [Metamodel releases](releases/README.md) — the releases and their acceptance
- [M3 release](m3.md) — the vocabulary in which the metamodel is expressed
- [Process profile `bootstrap-minimal` 1.0](profiles/bootstrap-minimal/1.0/README.md) — the machine-readable profile for installing a system, with a view for readers
- [Namespaces](namespaces.md) — the owner and release authority of each namespace
- [Activities](activities.md) — Units of process work, including inputs, outputs, responsibilities, dependencies, and completion criteria
- [Roles](roles.md) — Role definitions, project assignments, responsibilities, and approval authority
- [Products](products.md) — Product types and examples
- [Decision Points](decision-points.md) — Quality gates and their required products and approvals

## How to read these documents

These documents describe the intended process model and the conventions currently defined by the repository. [Metamodel releases](releases/README.md) states which release of the metamodel is accepted. None of these documents implies that a process engine, task lifecycle, role-assignment service, evidence store, or automated approval mechanism has been implemented.

The root [README](../../README.md) describes the product direction and bootstrap concept. [CONTRIBUTING](../../CONTRIBUTING.md) defines the repository's contribution workflow and its explicit tailoring of V-Modell XT concepts. Architecture decisions are recorded in the [architecture documentation](../architecture/README.md).

## Principles

- Process elements are intended to be represented as structured, versioned models.
- Every repository change is traceable to an issue.
- Bootstrap is conceived as an internal project.
- Bootstrap operations are required to be idempotent.
- Products and evidence support assessment at decision points.
- Project-specific tailoring is explicit and traceable.

## Modelling levels

These rules are part of the process metamodel. [Metamodel releases](releases/README.md) states which release is accepted. They describe no implemented behavior. **MUST** and **MUST NOT** state what a conforming model has to satisfy.

The levels are aligned with the M3 to M0 levels of the OMG Meta-Object Facility (MOF). This is a conceptual alignment and not a claim of MOF compliance.

### Levels

Déesse adopts the following four-level conceptual architecture, with M1 explicitly split into two non-interchangeable sublayers:

| Level | Name | Normative contents | May reference |
|---|---|---|---|
| M3 | Meta-metamodel | The minimal, reflexive modeling vocabulary and semantics for metaclasses, attributes, relationships, constraints, identity, and version declarations. | Itself; no higher M4 layer exists. |
| M2 | Process metamodel | Déesse's standards-independent metaclasses, relationship semantics, cardinalities, constraints, and lifecycle semantics. | One exact M3 release. |
| M1a | Process definition / composable profile | Reusable, versioned, declarative activity, product, role, decision-point, review, evidence, and tailoring definitions; composed profile releases. | One exact M2 release and its transitive M3 dependency. |
| M1b | Resolved project configuration | A project-specific instantiation of an M1a profile release, including recorded tailoring decisions, resolved composition, project-specific role assignments, and project configuration revision. | One exact M1a profile release, one exact M2 release, and its exact M3 dependency. |
| M0 | Project execution and evidence instances | Concrete project records: activity executions, tasks, product instances/revisions, review records, verification records, evidence records, decision records, and baseline records. | One complete pinned M1b/M1a/M2/M3 tuple. |

M1a and M1b are distinct sublayers, not alternative names for one M1 object. An M1b project configuration MUST identify exactly one M1a profile release as its source and MUST record its own immutable configuration revision. The M1b configuration revision is not a product baseline: a product baseline is an M0 record of a controlled set of product revisions.

One M1b configuration revision MUST pin exactly one M1a profile release. Where several profiles are combined, they MUST first be composed into one resolved M1a release that records its source releases. All source releases MUST conform to the same exact M2 release, or to M2 releases for which an explicit compatibility declaration exists. Otherwise the composition is invalid.

### M3 and representation neutrality

M3 is reflexive in the conceptual sense that the M3 modeling vocabulary is defined using the same minimal modeling concepts whose meaning it establishes. This reflexivity terminates the conceptual meta-tower: there is no M4 dependency. It does not require a separate self-hosting executable, a particular metamodeling product, or any particular serialization.

The M3 release MUST have an immutable identifier, version, and content identity. Its release declaration MUST state compatibility rules and whether a later M3 release is compatible with a given earlier release. A compatibility claim MUST be explicit and versioned; it MUST NOT be inferred from a version number or file-format compatibility.

M2 MUST declare and pin one exact M3 release, in its release record (ID-14). M1a MUST declare and pin one exact M2 release. M1b MUST pin one exact M1a release and retain the M2 and M3 identities inherited through that profile. M0 MUST pin the complete tuple defined below. JSON Schema, YAML, XMI, EMF, or another technology MAY be used as a representation by a future, separately decided design, but none is normative here and none is equivalent to M3 semantics merely by being used to serialize a model.

### Pinned versions

Every M0 record MUST carry or unambiguously inherit an immutable `MetamodelPin` tuple containing all of the following:

`(m3_release_id, m3_content_digest, m2_release_id, m2_content_digest, m1a_profile_id, m1a_release_id, m1a_content_digest, m1b_project_id, m1b_configuration_revision_id, m1b_content_digest)`

Each identifier and digest MUST resolve to one immutable artifact. A mutable alias such as `latest`, a branch name, a tag that can be moved, or a project name alone is insufficient. The tuple MUST be captured when the M0 record is created and MUST NOT be silently changed later. A record requiring a different tuple MUST be newly created and linked to its predecessor; historical records remain interpretable under their original tuple.

M2 metaclasses and M2 constraints MUST NOT contain direct references to M0 records or M0 runtime identifiers. M2 defines types and semantics; M0 instantiates them. M1a/M1b may define or configure M0 creation constraints, but may not redefine M2 semantics.

### Classes, elements, and level placement

Names such as `ActivityDefinition`, `ActivityExecution`, `Task`, `ProductRevision`, `RoleAssignment`, `ReviewRecord`, and `DecisionRecord` denote M2 metaclasses. Where these documents call one of them "an M1a definition" or "an M0 record", they mean an element of that metaclass that exists at the stated level.

A `RoleAssignment` is an M1b element. Granting, changing, or revoking an assignment creates a new M1b configuration revision. An M0 record keeps the revision it pinned. A check of whether authority is *still* valid MUST use the M1b configuration revision that is effective at the time of the check, and MUST record that revision.

### Where the rules are applied

| Topic | Document |
|---|---|
| Activity definitions, executions, and tasks | [Activities](activities.md#definitions-executions-and-tasks) |
| Product revisions, states, acceptance, and evidence | [Products](products.md#product-instances-and-revisions) |
| Approval rules, voting, and review records | [Decision Points](decision-points.md#approval-by-several-roles) |

## Reference model

V-Modell XT is a reference process model, not a source of Déesse-specific Git conventions or implementation requirements. Déesse documents its own tailoring; see the V-Modell XT references in [CONTRIBUTING](../../CONTRIBUTING.md#v-modell-xt-references).
