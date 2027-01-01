# Déesse Process Metamodel — Proposal

> **Status: Proposed — under independent review.**
>
> This document is a design candidate for [Issue #12](https://github.com/heiko-jakob/deesse/issues/12). It is not yet an accepted process specification, a machine-readable schema, or evidence that the described capabilities are implemented. Open design decisions are intentionally visible. Do not treat illustrative examples or proposed semantics as binding until the product has been reviewed and accepted through an authorized process.

## 1. Purpose and design principles

The Déesse process metamodel defines the concepts and relationships needed to describe, tailor, instantiate, and later execute engineering processes. It is the common conceptual foundation for process profiles across software, electronics, mechanical engineering, and cross-domain projects.

The metamodel is intended to be:

1. **Standards-independent.** The core model contains generic process concepts. Standards, regulations, methodologies, and engineering frameworks contribute versioned declarative definitions and profile content; they do not introduce hardcoded workflow branches into the engine.
2. **Technology-independent.** The model does not prescribe a programming language, persistence technology, serialization format, workflow product, issue tracker, or deployment platform.
3. **Definition/instance separated.** Reusable definitions are distinct from project-specific assignments, product instances, task records, evidence, and decisions.
4. **Explicit and traceable.** Relationships, applicability, tailoring, provenance, versions, and decisions are represented explicitly rather than inferred from names, file order, or tool state.
5. **Composable and extensible.** Profiles can reuse and extend definitions while preserving source identity and traceability.
6. **Capability-honest.** The model describes intended concepts. It does not imply that storage, execution, authorization, evidence integrity, or automated approval is implemented.
7. **Authority-aware.** Process roles, technical permissions, contribution capacities, and actors are distinct. A model element or tool permission does not create authority.

### 1.1 Scope boundary

This proposal specifies a generic process metamodel. It does not define the complete semantics of requirements engineering, risk management, configuration management, every engineering domain, or any individual standard. Such concepts may be introduced by composable profiles and specialized metamodel extensions, subject to compatibility rules.

The model can reference externally or separately defined requirements, risks, source clauses, controls, and engineering artifacts through typed references and traceability relationships without claiming to define their full domain models here.

## 2. Terminology

| Term | Proposed meaning |
|---|---|
| Metamodel | The versioned conceptual vocabulary, constraints, and relationship semantics used to define process models and profiles. |
| Process definition | A reusable collection of process element definitions, including activities, roles, products, and decision points. |
| Process profile | A versioned, applicable, composable selection and configuration of process definitions for a project context. |
| Profile composition | The explicit combination of base and extension profiles into a resolved profile, with provenance and conflict handling. |
| Project | A bounded undertaking with its own identity, selected profile baseline, assignments, execution records, products, evidence, and decisions. |
| Definition | A reusable specification of an element's meaning and expected behavior, independent of a particular project execution. |
| Instance | A project-scoped occurrence created or configured from a definition. |
| Activity | A repeatable unit of process work, with applicability, preconditions, dependencies, inputs, outputs, roles, and completion criteria. |
| Activity execution | A project-specific record that an activity is applicable and is being or has been performed. |
| Task | A concrete, bounded work item derived from an activity execution. A task records work; it does not redefine the activity. |
| Role | A formal process definition describing responsibilities, accountability, authority, and constraints. |
| Role assignment | A project- and scope-specific assignment of a principal to a formal role. |
| Product | A managed result or artifact that is defined by a product type and instantiated in a project. |
| Evidence | A record that identifies and supports a claim about a subject, activity, product, requirement, verification, or decision. Evidence is not automatically proof of correctness. |
| Verification | An assessment against identified criteria, producing a result and evidence. |
| Decision point | A defined quality gate with applicability, required conditions, required products/evidence, and authorized decision responsibilities. |
| Decision record | A project-scoped, attributable record of an evaluation and its outcome. |
| Tailoring | A justified, traceable project-specific selection or adaptation of profile content. |
| Principal | A human, service, automated agent, or other identified actor that may participate in project work. Principal identity does not itself confer process authority. |
| Trace link | A typed, attributable relationship between model elements, project instances, requirements, evidence, and decisions. |

Terms such as *review*, *verification*, *acceptance*, and *approval* must not be used interchangeably. A review recommendation is not product acceptance; product acceptance is not automatically a decision-point approval.

## 3. Conceptual layers (MOF-style levels)

The proposal organizes process concepts into four conceptual levels, following the usual MOF-style layering of meta-metamodel (M3), metamodel (M2), model (M1), and instances (M0). The levels are modeling conventions for this document. They are not a claim of formal MOF conformance or of any tool implementation.

| Level | Name | Content | Relation to the level below |
|---|---|---|---|
| **M3** | MOF foundation | Meta-constructs used to describe M2: *Class* (a named kind with attributes), *Property* (a typed attribute or reference), *Association* (a typed relationship between classes), *Generalization* (`specializes`), and *Instance* (`instantiates`). | Each M2 kind is a Class built from these constructs. |
| **M2** | Process metamodel | The element kinds of this proposal: **Activity**, **Task**, **Product**, **Evidence**, **Verification**, **DecisionApproval**, together with supporting kinds **Role**, **Profile**, **DecisionPoint**, **Project**, **Principal**, **TailoringRecord**, **TraceLink**, and **MetamodelRelease**. Each kind has attributes, associations, constraints, and lifecycle semantics. | Each M1 element instantiates exactly one M2 kind. |
| **M1** | Definitions and project configuration | Reusable definitions (activity, product, verification, and decision-point definitions; role definitions; versioned profiles) and project configuration (the resolved baseline, role assignments, tailoring records). Each M1 element is an instance of an M2 kind. | Each M0 element instantiates one M1 definition or configuration element. |
| **M0** | Execution and evidence | Project occurrences: activity executions, task records, product instances, verification records, evidence records, and decision records. Each M0 element is an instance of an M2 kind and of the M1 definition it uses. | Leaf level; not defined further here. |

### 3.1 Process element kinds (M2)

The following M2 kinds are distinct. A kind must not be used as a synonym for another:

- **Activity**: a repeatable unit of process work.
- **Task**: a bounded work item that records work performed under an activity execution.
- **Product**: a managed result or artifact.
- **Evidence**: a record supporting a claim about a subject. It is not proof of correctness.
- **Verification**: an assessment against criteria that produces a result and evidence.
- **DecisionApproval**: an attributable, authorized outcome recorded when a decision point is evaluated. It is distinct from the decision point itself (the gate definition), from verification, and from product acceptance. Product acceptance is not modeled as a separate M2 kind in this revision; its representation is open (Section 12, item 7).

### 3.2 Relations between levels and kinds

The proposal uses three relations. Each relation has one meaning, and no relation implies another:

- **instantiates** relates an element to the kind or definition it is an occurrence of. It connects M1 to M2 (a definition instantiates a kind) and M0 to M1 (an execution instantiates a definition). It expresses that the element has the structure and constraints of its target.
- **specializes** relates a more specific kind or definition to a more general one. It is generalization: every instance of the specific kind is also an instance of the general kind. It is used, for example, when a profile defines a product kind that specializes the generic Product kind. It does not mean that one level is refined by another.
- **refines** relates a more detailed element to the less detailed element it elaborates, at the same kind. The refining element adds detail or constraints but does not change its kind. It is used, for example, when a profile activity definition refines a generic preparation activity. Refinement does not make the refining element a subtype.

Relations are typed and attributable. Each relation must name its source and target, the profile or release that asserts it, and the version context in which it holds.

### 3.3 Correspondence to the previous four layers

The earlier four conceptual layers map onto the MOF levels as follows: the metamodel layer becomes M2 (with the meta-constructs in M3); the definition/profile layer and the project configuration layer become M1; the execution and evidence layer becomes M0.

These levels are conceptual boundaries, not a required software deployment architecture.

### 3.4 Definition versus instance

A definition answers: *What is this process element, what does it require, and how is it related to other definitions?*

An instance answers: *What is the corresponding element in this project, which exact definition version does it use, what happened, and what evidence or decision resulted?*

A project instance must retain references to the exact profile and definition versions from which it was initialized. Updating a reusable definition must not silently rewrite an existing project's baseline or execution history.

## 4. Candidate entities

The following entities form the proposed core. Attributes are conceptual; names and serialization shapes are not yet prescribed. Each subsection below describes an M2 kind (Section 3.1) together with its M1 definition and M0 occurrence. Where a subsection names both a definition and a record, the definition is at M1 and the record is at M0. Records of the distinct kinds Activity, Task, Product, Evidence, Verification, and DecisionApproval are never merged into one another.

### 4.1 Metamodel release

Represents a published version of the metamodel itself.

Proposed attributes:
- Stable metamodel identifier.
- Version.
- Status and lifecycle dates.
- Compatibility policy.
- Change summary and provenance.

A metamodel release defines the vocabulary and constraints against which process definitions and profiles are interpreted. A profile declares the metamodel version or compatible range it requires.

### 4.2 Process definition and profile

A **process definition** groups reusable definitions. A **process profile** selects and composes process definitions for an intended context.

Proposed attributes:
- Stable identifier and version.
- Name, purpose, and description.
- Applicability conditions.
- Required metamodel version/compatibility declaration.
- Declared base profiles and extension profiles.
- Included, excluded, and adapted element references.
- Provenance, owner, status, and lifecycle information.

Composition must be explicit and deterministic. The resolved profile must retain the origin of each included or adapted element. Conflicts must be reported or resolved by explicit rules; document order or last-write-wins behavior must not silently determine process meaning.

### 4.3 Project

Represents a bounded project or managed undertaking.

Proposed attributes:
- Stable project identifier.
- Name and purpose.
- Selected/resolved profile baseline reference.
- Project lifecycle status.
- Applicable context and tailoring record references.
- Start/end or effective dates, where relevant.

A project pins the exact metamodel and resolved profile versions used for its baseline. A profile update creates a proposed change to the project configuration; it does not silently mutate the existing baseline.

### 4.4 Activity definition and activity execution

An **activity definition** specifies repeatable work.

Proposed attributes:
- Stable identifier and version.
- Purpose and applicability.
- Preconditions and dependencies.
- Responsible and participating role references.
- Required inputs and expected outputs.
- Completion criteria.
- Required verification/evidence expectations.
- Constraints and trace links.

An **activity execution** records the project-specific occurrence of an applicable activity.

Proposed attributes:
- Project and activity-definition/version references.
- Applicability decision and rationale.
- Execution status and relevant dates.
- Assigned role references and participation records.
- Linked task, product, evidence, and decision references.

An activity definition is not a task, and an activity execution is not itself proof that its outputs have been accepted.

### 4.5 Task

A task is a bounded work item derived from an activity execution.

Proposed attributes:
- Stable task identifier within its project.
- Parent activity-execution reference.
- Purpose, scope, and expected outcome.
- Planned/actual principal and contribution information.
- Task status and status history.
- Inputs, outputs, dependencies, and completion criteria.
- Verification evidence and handover references.

A task records execution of work. Task completion must not automatically transition a product to accepted or pass a decision point.

### 4.6 Role definition and role assignment

A **role definition** describes process responsibilities and authority.

Proposed attributes:
- Stable identifier and version.
- Purpose.
- Responsibilities and accountability.
- Permitted process decisions/actions.
- Participation constraints and independence requirements.
- Applicability.

A **role assignment** binds a principal to a role in a project and scope.

Proposed attributes:
- Project, role-definition/version, and principal references.
- Assignment scope.
- Validity period and status.
- Delegation, substitution, or revocation history.
- Assignment provenance and authorization reference.

A role definition does not identify a person. A role assignment does not, by itself, implement technical authorization. Technical permissions and enforcement policies are separate concerns that may be linked to process roles but must not be conflated with them.

### 4.7 Product definition and product instance

A **product definition** describes a kind of managed result or artifact.

Proposed attributes:
- Stable identifier and version.
- Product type/category.
- Purpose and expected content.
- Required state/quality criteria.
- Producing and consuming activity references.
- Review, verification, and acceptance criteria where applicable.
- Applicable lifecycle definition.

A **product instance** is a project-specific occurrence.

Proposed attributes:
- Project and product-definition/version references.
- Stable project-scoped identifier.
- Current lifecycle state and state history.
- Exact artifact or content reference, where applicable.
- Producer and responsible role/principal references.
- Version/baseline information.
- Linked verification, evidence, review, acceptance, and decision records.

Product completion, verification, acceptance, and use as a decision-point input are distinct conditions. The state model must make these distinctions explicit.

### 4.8 Evidence record

An evidence record identifies a piece of information supporting an assessment or claim.

Proposed attributes:
- Stable identifier.
- Subject references (for example requirement, product instance, activity execution, task, verification, or decision).
- Evidence type and description.
- Source/artifact reference and exact revision where available.
- Method, result, timestamp, and responsible principal.
- Tool/environment and relevant configuration where applicable.
- Provenance, integrity metadata, and validity limitations.
- Review/disposition status.

Evidence may support multiple subjects where the relationships and applicability are explicit. Reuse must not imply that evidence is valid for a different version, configuration, scope, or project without assessment.

### 4.9 Verification definition and verification record

A verification definition specifies an assessment method and criteria. A verification record captures an actual assessment.

Proposed verification-definition attributes:
- Stable identifier/version.
- Subject type and applicability.
- Criteria and method.
- Required independence or qualification constraints, where defined.
- Expected evidence.

Proposed verification-record attributes:
- Exact subject and criteria/version references.
- Method and actual result.
- Performing principal and relevant role assignment.
- Time, environment, and revision assessed.
- Evidence references.
- Findings and disposition references.

A verification result states what was assessed and what the evidence supports. It does not automatically accept the product or approve a decision point.

### 4.10 Decision-point definition and decision record

A **decision-point definition** specifies a quality gate.

Proposed attributes:
- Stable identifier and version.
- Purpose and applicability.
- Required product definitions/instances and required states.
- Required verification/evidence conditions.
- Authorized role references.
- Evaluation criteria and permitted outcomes.
- Conditions for deferral, failure, reopening, or exception, where permitted.

A **decision record** captures an actual evaluation.

Proposed attributes:
- Project and decision-point-definition/version references.
- Exact profile/baseline and subject references.
- Evaluated conditions and evidence.
- Responsible authorized principal and role assignment.
- Outcome, rationale, and timestamp.
- Any conditions, exceptions, or follow-up references.
- Provenance and history.

A decision outcome must be attributable to an authorized role assignment valid for the decision scope and time. A tool state or contribution-capacity label cannot substitute for this authority.

### 4.11 Tailoring record

A tailoring record captures project-specific changes to a selected profile.

Proposed attributes:
- Project and source-profile/version references.
- Element reference and tailoring operation (include, exclude, adapt, replace, or extend — exact operation vocabulary remains open).
- Rationale and applicability context.
- Impacted relationships and trace links.
- Proposer, reviewer, and authorized decision references where required.
- Effective profile-baseline version and history.

Tailoring must be explicit and traceable. It must not silently remove mandatory platform constraints, required controls, or dependencies. The authority to approve tailoring must be defined by the applicable profile/process; this proposal does not invent a universal approver.

### 4.12 Trace link

A trace link represents a typed relationship between definitions or project records.

Proposed attributes:
- Source and target references.
- Relationship type.
- Scope and applicability.
- Provenance and rationale.
- Version/baseline context.
- Status and history, where the relationship can change.

The model should support relationships such as derives-from, refines, satisfies, allocated-to, depends-on, produces, consumes, verifies, evidenced-by, reviewed-by, accepted-by, approved-at, and supersedes. This list is illustrative; the final vocabulary and semantics require review.

## 5. Candidate relationships and cardinalities

The table describes conceptual cardinalities. Exact constraints, optionality, and profile-specific extensions remain subject to review.

| Source | Relationship | Target | Candidate cardinality / constraint |
|---|---|---|---|
| Metamodel release | defines | Element kinds and constraints | One release defines many kinds; each profile declares one compatible release or range. |
| Process profile | composes | Base/extension profiles | Zero or more; composition order and conflict resolution must be explicit and deterministic. |
| Process profile | includes/configures | Element definitions | Zero or more; every reference resolves to a versioned definition. |
| Project | selects | Resolved profile baseline | Exactly one active baseline at a time; historical baselines remain traceable. |
| Project | has | Role assignments | Zero or more; each assignment references one role definition and one principal. |
| Project | instantiates | Activity executions | Zero or more; each execution references one activity definition/version. |
| Activity execution | derives | Tasks | Zero or more; each task has one parent activity execution in the initial model. |
| Activity definition | requires/produces | Product definitions | Zero or more; relationships may be conditional and profile-specific. |
| Project | instantiates | Product instances | Zero or more; each instance references one product definition/version. |
| Product instance | has | Evidence/verification/acceptance records | Zero or more; records identify exact subject/version and provenance. |
| Verification record | assesses | Subject | Exactly one primary subject; may reference multiple criteria and evidence records. |
| Decision-point definition | requires | Product/evidence conditions | One or more conditions for an applicable gate; exact expression model remains open. |
| Project | records | Decision records | Zero or more; each record references one decision-point definition/version. |
| Decision record | evaluates | Decision-point instance/context | Exactly one evaluation context; may reference many required products and evidence records. |
| Tailoring record | modifies | Profile element reference | One or more explicit operations, each with rationale and provenance. |
| Trace link | connects | Two referenceable elements | Exactly one source and one target; relationship type is mandatory. |
| M1 element (definition) | instantiates | M2 kind | Exactly one M2 kind per definition; a definition may not instantiate two kinds. |
| M0 element (execution or record) | instantiates | M1 definition or configuration element | Exactly one definition version; the version must be recorded. |
| Profile-specific kind or definition | specializes | Generic M2 kind or definition | Zero or more; the specialization must preserve all constraints of the general kind. |
| Profile-specific definition | refines | Generic or base definition of the same kind | Zero or more; the refining element must not change the kind it refines. |

The relations in the last four rows use the meanings defined in Section 3.2.

### 5.1 Relationship integrity

- Every reference must resolve within its declared version/baseline context.
- A reference to a definition must identify the exact version or a clearly defined compatible-version rule.
- Cyclic dependencies must be detected. Whether a cycle is prohibited depends on the relationship type; dependency cycles are expected to be invalid unless explicitly modeled otherwise.
- Composition conflicts must be surfaced, not silently overwritten.
- Historical records must remain interpretable after definitions are superseded.
- A project baseline must preserve the resolved composition and tailoring decisions that produced it.

## 6. Lifecycle semantics

The metamodel must distinguish lifecycle of definitions from lifecycle of project instances and execution records.

### 6.1 Definition lifecycle

Candidate lifecycle concepts:
- **Draft:** under preparation; not eligible for project selection.
- **Proposed:** submitted for review.
- **Active:** accepted for use in new profile baselines.
- **Deprecated:** not recommended for new use; existing baselines remain valid unless changed through controlled action.
- **Retired:** no longer available for new use; historical references remain resolvable.

Whether all definition types share one lifecycle or define constrained variants is an open question. The transition authority must come from an applicable process, not from this list alone.

### 6.2 Project and baseline lifecycle

A project has a lifecycle independent of the profile baseline it uses. A project baseline identifies an immutable resolved configuration of metamodel version, profile versions, composition, and tailoring decisions.

Changing the profile or tailoring creates a new proposed baseline. The project must retain the previous baseline and trace the change impact. No update may silently reinterpret existing tasks, products, evidence, or decisions.

### 6.3 Execution lifecycle

Activity executions, tasks, product instances, verification records, and decision records have distinct lifecycles.

- Task state records work progress and completion.
- Product state records the maturity and disposition of a deliverable.
- Verification state records the outcome of an assessment.
- Decision state records the result of an authorized gate evaluation.

The final model must define permitted transitions, guards, and responsible authority for each lifecycle. A generic state-machine capability may interpret these definitions, but the engine must not hardcode profile-specific workflow.

### 6.4 Product-state distinction

At minimum, the model must be able to distinguish:
- Work not yet started or planned.
- Work in progress.
- Work completed by its producer.
- Verification performed and its result recorded.
- Product accepted by an authorized role, where acceptance is required.
- Product superseded or withdrawn.

This is a set of semantic distinctions, not yet an approved universal enumeration or transition graph. Some product types may require additional states or may not use every state.

### 6.5 Decision outcomes

A decision point must define its permitted outcomes and their meaning. Candidate generic outcomes include passed, failed, deferred, and not-applicable. Conditional approval, exception, waiver, and reopening semantics require explicit authority and constraints; they must not be inferred from free-text comments or external tracker status.

## 7. Identity, versioning, and compatibility

### 7.1 Stable identifiers

- Every reusable definition has a stable identifier within its owning namespace.
- The identifier remains stable across compatible revisions of the same conceptual element.
- A semantic replacement that is not backward-compatible receives a new identity and an explicit supersession relationship.
- Every versioned definition has an immutable version identifier.
- Project instances have project-scoped identifiers and references to their source definition/version.
- Human-readable names are not identifiers and may change without changing identity.
- References must be unambiguous across profile composition and namespaces.

The exact identifier syntax, namespace ownership, and version scheme are open design decisions.

### 7.2 Versioning

Version independently:
- The metamodel release.
- Process definitions and profile releases.
- Composed/resolved project profile baselines.
- Project product instances and controlled artifacts.
- Execution records and decisions where corrections or amendments are permitted.

Published versions are immutable. Corrections create a new version or an attributable amendment, according to the final lifecycle rules. A project baseline records exact versions and must remain reproducible.

### 7.3 Compatibility

A profile declares which metamodel versions it supports. Compatibility must be assessed against declared semantics, not merely syntactic parsing.

The final policy must define:
- Backward-compatible additions and optional elements.
- Changes to required attributes, relationships, enumerations, and lifecycle semantics.
- Deprecation and removal behavior.
- Migration or adaptation requirements.
- How incompatible profile compositions are rejected.
- How existing project baselines remain stable.

No automatic migration may silently change the meaning of historical execution or decision records.

## 8. Profile composition and tailoring

Profiles allow the generic model to serve different domains and process approaches without changing the engine.

The proposal distinguishes:
- **Platform baseline:** mandatory platform-level constraints and controls.
- **Engineering/process profile:** lifecycle, activities, roles, products, evidence, and decision constraints for the project.
- **Execution-policy profile:** constraints on principals, agents, tools, and data handling.

These are architectural layers already described in the project's profile direction; the exact metamodel representation and composition semantics remain open.

Composition must preserve:
- Source profile identity and version.
- Provenance of each included or adapted element.
- Explicit precedence and conflict resolution.
- Mandatory constraints that lower layers cannot weaken.
- Traceability from project configuration to originating definitions.

Tailoring may narrow applicability or add project-specific detail where permitted. It must not silently delete required outputs, weaken mandatory controls, remove trace links, or grant authority not defined by the applicable process.

## 9. Roles, principals, authorization, and separation of duties

The model distinguishes:

1. **Principal:** the human, service, or automated agent performing an action.
2. **Formal process role:** the responsibilities and authority defined by the process.
3. **Role assignment:** the project/scope/time-bound assignment of a principal to a role.
4. **Technical permission:** the system-enforced ability to perform an operation on a resource.
5. **Contribution capacity:** the task-specific function (for example Developer or Reviewer) used to describe repository contribution work.

These concepts may be linked, but none implies another. A technical permission does not establish process authority. A contribution capacity does not assign a formal process role. An automated agent is an actor/principal, not a role or contribution capacity.

Where a process requires independence or separation of duties, the profile must identify:
- Which duties must be separated and why.
- Which role assignments must be independent.
- Whether one principal may hold multiple relevant roles.
- How delegation, substitution, exceptions, and conflicts are handled.
- What evidence demonstrates compliance with the rule.

The generic metamodel provides concepts to express these constraints. It does not itself implement identity management, authorization enforcement, or universal separation-of-duties rules.

## 10. Evidence, provenance, and auditability

Evidence must be linked to the exact subject and context it supports. The model should preserve, where relevant:
- Who or what produced the evidence.
- When and by which method it was produced.
- The exact product, requirement, profile, source, and baseline versions assessed.
- Tool and environment information.
- Result, limitations, and validity period.
- Review, verification, and acceptance disposition.
- Integrity/provenance information and amendment history.

Evidence integrity does not prove that the evidence is correct, complete, or applicable. Reuse requires an explicit applicability assessment.

Execution and decision records must be attributable and auditable. Corrections should preserve history rather than silently overwrite prior results.

## 11. Bootstrap example (illustrative)

The following example connects the existing bootstrap concepts to the proposed entities. It is conceptual and does not define a machine-readable syntax or assert implementation.

1. The metamodel release defines generic concepts for project, profile, activity, role, product, task, evidence, verification, and decision point.
2. The versioned `bootstrap-minimal` profile selects the required definitions and declares its metamodel compatibility.
3. The `system-bootstrap` project pins a resolved profile baseline.
4. Project role assignments associate authorized principals with `bootstrap-operator`, `system-owner`, and `security-owner` role definitions. Actual assignments and authority must be configured; role names alone do not grant them.
5. Applicable activity executions are instantiated from profile activity definitions.
6. Tasks are derived from those activity executions and record concrete work.
7. Tasks produce or update product instances such as `installation-context`, `administrator-account`, `identity-configuration`, `system-configuration`, and `process-baseline`.
8. Verification records assess the required products and attach evidence, including the `installation-verification-report`.
9. The `installation-ready` decision point evaluates its required product states, evidence, and approval conditions.
10. A decision record captures the authorized `system-owner` outcome and its provenance.

This example intentionally does not specify task-generation algorithms, database structures, API contracts, state-machine implementation, or authorization enforcement.

## 12. Open design decisions for review

Reviewers should challenge these points rather than assume the proposal has already settled them.

1. **Core package boundaries:** Should process definition and process profile be separate first-class entities, or should a profile itself be the only reusable process package?
2. **Profile composition:** What is the minimal deterministic composition model? How should conflicts, overrides, and mandatory platform constraints be represented?
3. **Identifier scope:** Which namespace and identifier syntax best support global reuse, extensions, and stable references?
4. **Version scheme:** Is semantic versioning sufficient for definitions and profiles? Which changes are breaking, and how is compatibility declared?
5. **Activity execution and task cardinality:** Can one activity execution create multiple tasks, and can a task ever legitimately span multiple activity executions?
6. **Product lifecycle:** Which states are universal semantic states, and which belong to product-type-specific lifecycle definitions?
7. **Acceptance semantics:** Is product acceptance a distinct record/state transition, and how does it relate to verification and decision-point approval?
8. **Verification modeling:** Should verification be a specialized activity, a distinct definition/record pair, or both?
9. **Decision evaluation:** How are conditions expressed, and how are conditional approvals, exceptions, deferrals, and reopening governed?
10. **Requirement and risk references:** Which minimal common reference contracts are needed now, and which detailed domain models should remain separate extensions?
11. **Trace-link vocabulary:** Which relationship types are core, and which should be extensible by profiles?
12. **Principal and role assignment:** How should human, service, and agent principals be represented without binding the metamodel to one identity provider?
13. **Authorization boundary:** Which authorization concepts belong in the metamodel, and which belong in a separate platform security model?
14. **Separation of duties:** How can profiles declare independence constraints while avoiding a universal rule that is not appropriate for every project?
15. **Evidence integrity and validity:** Which provenance fields are mandatory, optional, or profile-specific?
16. **Metamodel evolution:** How are extensions, deprecations, migrations, and historical interpretation governed?
17. **Bootstrap consistency:** Does the example faithfully represent the current process documentation, and which current examples must change to become consistent?
18. **Portability and implementation neutrality:** Does any part of the proposal accidentally prescribe a specific workflow engine, schema technology, issue tracker, or runtime architecture?

## 13. Review criteria and expected outcome

A review should assess:
- Conceptual completeness and consistency.
- Clear definition/instance boundaries.
- Unambiguous semantics and cardinalities.
- Standards and technology independence.
- Extensibility across engineering domains.
- Versioning, compatibility, and baseline integrity.
- Traceability, evidence provenance, and auditability.
- Separation of work, review, verification, product acceptance, and decision approval.
- Security, role authority, and separation-of-duties boundaries.
- Consistency with the existing process documents and bootstrap example.
- Clear distinction between proposal, accepted model, and implemented capability.

Record findings with severity, evidence, impact, and expected resolution in accordance with the [Reviewer guide](../../CONTRIBUTING/REVIEWER.md). Re-review corrections against the exact revised candidate. A positive review recommendation is not formal product acceptance.

## 14. Relationship to implementation

This document is a conceptual proposal only.

It does not define:
- A JSON/YAML/XML schema or serialization format.
- Database tables, persistence, APIs, or event formats.
- A runtime execution algorithm or task-generation behavior.
- An authorization or policy enforcement implementation.
- A workflow engine, scheduler, or user interface.
- A complete domain model for requirements, risks, standards, or engineering artifacts.

Those decisions belong to later, separately scoped work. In particular, [Issue #13](https://github.com/heiko-jakob/deesse/issues/13) may define the machine-readable bootstrap profile only after the metamodel semantics and compatibility contract are accepted.
