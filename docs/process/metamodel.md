# Déesse Process Metamodel

> **Status: Part of process metamodel release 1.0.**
>
> [Metamodel releases](releases/README.md) states which releases are accepted. The release record names the exact content that belongs to a release. A later edit to this file is not part of it. The specification is not a machine-readable schema or evidence that the described capabilities are implemented. Open design decisions are listed in section 12.

## 1. Purpose and design principles

The Déesse process metamodel defines the concepts and relationships needed to describe, tailor, instantiate, and later execute engineering processes. It is the common conceptual foundation for process profiles across software, electronics, mechanical engineering, and cross-domain projects.

The metamodel is intended to be:

1. **Standards-independent.** The core model contains generic process concepts. Standards, regulations, methodologies, and engineering frameworks contribute versioned declarative definitions and profile content; they do not introduce hardcoded workflow branches into the engine. This follows the direction proposed in [Issue #30](https://github.com/heiko-jakob/deesse/issues/30).
2. **Technology-independent.** The model does not prescribe a programming language, persistence technology, serialization format, workflow product, issue tracker, or deployment platform.
3. **Definition/instance separated.** Reusable definitions are distinct from project-specific assignments, product instances, task records, evidence, and decisions.
4. **Explicit and traceable.** Relationships, applicability, tailoring, provenance, versions, and decisions are represented explicitly rather than inferred from names, file order, or tool state.
5. **Composable and extensible.** Profiles can reuse and extend definitions while preserving source identity and traceability.
6. **Capability-honest.** The model describes intended concepts. It does not imply that storage, execution, authorization, evidence integrity, or automated approval is implemented.
7. **Authority-aware.** Process roles, technical permissions, and principals are distinct. A model element or tool permission does not create authority.

### 1.1 Scope boundary

This document specifies a generic process metamodel. It does not define the complete semantics of requirements engineering, risk management, configuration management, every engineering domain, or any individual standard. Such concepts may be introduced by composable profiles and specialized metamodel extensions, subject to LV-7. Profile types follow the direction proposed in [Issue #22](https://github.com/heiko-jakob/deesse/issues/22). Both issues are open and not accepted decisions.

The model can reference externally or separately defined requirements, risks, source clauses, controls, and engineering artifacts through typed references and traceability relationships without claiming to define their full domain models here.

## 2. Terminology

| Term | Proposed meaning |
|---|---|
| Metamodel | The versioned conceptual vocabulary, constraints, and relationship semantics used to define process models and profiles. |
| Process definition | A reusable, versioned element of a process profile, such as an activity, role, product, or decision point. |
| Process profile | A versioned, applicable, composable selection and configuration of process definitions for a project context. |
| Profile composition | The combination of profile releases and operations into one resolved profile release (CO-5). |
| Project | A bounded undertaking with its own identity, project configuration, assignments, execution records, products, evidence, and decisions. |
| Definition | A reusable specification of an element's meaning and expected behavior, independent of a particular project execution. |
| Instance | A project-scoped occurrence created or configured from a definition. |
| Activity | A repeatable unit of process work, with applicability, preconditions, dependencies, inputs, outputs, roles, and completion criteria. |
| Activity execution | A project-specific record that an activity is applicable and is being or has been performed. |
| Task | A concrete, bounded work item derived from an activity execution. A task records work; it does not redefine the activity. |
| Role | A formal process definition describing responsibilities, accountability, authority, and constraints. |
| Role assignment | A project- and scope-specific assignment of a principal to a formal role. |
| Product | A managed result or artifact that is defined by a product type and instantiated in a project. |
| Evidence | A record that identifies and supports a claim about a subject, activity, product, requirement, verification, or decision. Evidence is not automatically proof of correctness. |
| Verification | The execution of defined checks against criteria, with a result. |
| Decision point | A defined quality gate with applicability, required conditions, required products/evidence, and authorized decision responsibilities. |
| Decision record | The finalized, attributable record of one evaluation and its outcome. |
| Tailoring | A justified, traceable change to the resolved profile of one project (TA-1). |
| Principal | A human, service, or agent that acts in a project. |
| Trace link | A typed, attributable relationship between model elements, project instances, requirements, evidence, and decisions. |
| Review | The assessment of one exact revision by one reviewer. It gives a recommendation. |
| Acceptance | The formal decision of an authorized role that one exact product revision meets its acceptance criteria. |
| Approval | A finalized decision record with the outcome `approved` at a decision point. |
| Project configuration | The immutable record of all rules that apply to a project. |
| Product baseline | A controlled set of exact product revisions. |
| Evaluation | One cycle of a decision point, from opening to finalization or cancellation. |

Terms such as *review*, *verification*, *acceptance*, and *approval* must not be used interchangeably. A review recommendation is not product acceptance; product acceptance is not automatically a decision-point approval.

## 3. Levels and element kinds

The rules in sections 3 to 8 are the normative text of this document. Each has an identifier and is stated once. The status at the top links to the accepted releases. **MUST** and **MUST NOT** state what a conforming model has to satisfy. Text marked *Note* or *Example* is informative.

- **LV-1.** The metamodel uses the levels M3, M2, M1a, M1b, and M0 and the pinned version tuple as defined in [Modelling levels](README.md#modelling-levels).
- **LV-2.** Every element kind is an M2 class. Every M1a, M1b, or M0 element is `typed-by` exactly one M2 class.
- **LV-3.** Elements exist only at the level stated in this table:

| M2 class | Level | An M0 record `instantiates` |
|---|---|---|
| `ProcessProfile`, `LifecycleDefinition`, `Criterion`, `IndependenceConstraint`, `SourceMapping`, `CompatibilityDeclaration` | M1a | n/a |
| `ActivityDefinition`, `RoleDefinition`, `ProductDefinition`, `ReviewDefinition`, `VerificationDefinition`, `DecisionPointDefinition` | M1a | n/a |
| `Project`, `ProjectConfiguration`, `RoleAssignment`, `TailoringRecord`, `ApplicabilityDetermination` | M1b | n/a |
| `ActivityExecution` | M0 | One `ActivityDefinition` version |
| `ProductRevision` | M0 | One `ProductDefinition` version |
| `ReviewRecord` | M0 | One `ReviewDefinition` version, if the configuration requires the review |
| `VerificationRecord` | M0 | One `VerificationDefinition` version |
| `DecisionPointEvaluation` | M0 | One `DecisionPointDefinition` version |
| `Task`, `ProductInstance`, `EvidenceRecord`, `AcceptanceRecord`, `Vote`, `DecisionRecord`, `ProductBaseline`, `StatusEvent` | M0 | None. They are linked to their context by the relationships in section 5. |
| `TraceLink` | M1a, M1b, or M0 | None |

- **LV-4.** None of these classes may stand in for another. In particular, activity, task, product, evidence, verification, review, acceptance, and decision are distinct.
- **LV-5.** An M1a element MUST NOT refer to an M1b or M0 element. An M1b element MUST NOT refer to an M0 record. An M0 record may refer to any level.
- **LV-6.** The relationships between levels are:

| Relationship | From | To | Meaning |
|---|---|---|---|
| `conforms-to` | A model release | The release of its modelling language | Exactly one target. M1a and M1b conform to M2, and M2 conforms to M3. |
| `typed-by` | An element | An M2 class | Exactly one target. It decides which attributes and constraints apply. |
| `instantiates` | An M0 record | An M1a definition version | Exactly one target for the kinds named in LV-3. It does not say that the record is valid or accepted. |
| `specializes` | An M2 class | An M2 class | At most one direct parent. All constraints of the parent apply. |
| `refines` | A definition version | A definition version of the same class | It adds detail and weakens no constraint (CO-6). |

- **LV-7.** An extension adds M2 classes that specialize existing classes, or adds attributes. It MUST have its own namespace and version, MUST name the M2 release it extends, and MUST NOT change the meaning of an existing class. An M2 release together with its extensions forms one new M2 release that models can pin.

- **LV-8.** This metamodel and the relationship vocabulary of Issue #93 v7 correspond as follows. Definitions, profiles, and schemas of Déesse processes MUST use the terms of this metamodel.

| Relation in Issue #93 v7 | Term in this metamodel |
|---|---|
| `instantiates` from an M1 element to an M2 classifier | `typed-by` |
| `instantiates` from an M0 element to an M1 element | `instantiates` |
| No counterpart: Issue #93 links adjacent levels only | `typed-by` from an M0 record to an M2 class |
| `conforms-to`, `specializes` | Same terms |
| `refines` between model revisions | `refines` between definition versions, which are parts of models |

## 4. Elements and records

Tailoring and applicability are in [section 8.2](#82-tailoring-and-applicability).

### 4.1 Conditions and criteria

- **CR-1.** A `Criterion` is a versioned M1a element with a statement, the class it applies to, its inputs, and an evaluation mode: `rule` or `judgement`. A criterion with the mode `judgement` is assessed by a person or another permitted principal and does not have to be machine-evaluable.
- **CR-2.** A condition is one of the basic conditions below, or is built from other conditions with `all-of`, `any-of`, or `not`. An `all-of` or `any-of` condition MUST have at least one member.

| Basic condition | True if |
|---|---|
| Product state | The current revision of the named product satisfies the required state under the [eligibility rules](products.md#product-states-and-eligibility) |
| Evidence | Every required evidence item is present, valid, and bound to the exact subject |
| Criterion | The named criterion has the result `met` for the exact subject |
| Activity completed | The required executions of the named activity definition are `completed` |
| Earlier decision | The named decision point has a finalized decision record with the required outcome |
| Context attribute | The named attribute of the project configuration has the required value |

- **CR-3.** The result of a criterion or condition is `met`, `not-met`, or `not-determined`. Missing, stale, or contradictory input gives `not-determined`.
- **CR-4.** Conditions are combined as follows. The order of the members has no effect.

| Operator | `met` | `not-met` | Otherwise |
|---|---|---|---|
| `all-of` | All members are `met` | At least one member is `not-met` | `not-determined` |
| `any-of` | At least one member is `met` | All members are `not-met` | `not-determined` |
| `not` | The member is `not-met` | The member is `met` | `not-determined` |

- **CR-5.** `not-determined` MUST NOT be treated as `met` or as `not-met`.
- **CR-6.** An evaluation MUST record the condition version, the exact inputs, each partial result, the principal for each judgement, and the time. With the same inputs and recorded judgements, the result MUST be the same.
- **CR-7.** Applicability conditions, preconditions, completion criteria, transition guards, and decision-point conditions all use this model. Each is stated only in the definition it belongs to: completion criteria in the activity definition, product quality and acceptance criteria in the product definition, and assessment criteria in the review or verification definition.

The written syntax of conditions follows ID-12.

### 4.2 Project and project configuration

- **CF-1.** A `Project` has a stable identifier, name, purpose, and context attributes. Context attributes describe the project, for example its kind or strategy. They have an effect only where a condition refers to them. This version of the metamodel defines no project lifecycle. Whether a project can have M0 records follows from CF-3.
- **CF-2.** A `ProjectConfiguration` is the immutable record of the rules that apply to a project. This list is its complete content:
  - the project, the configuration revision, and the content digest
  - exactly one resolved profile release, with its exact M2 and M3 releases
  - the source profile releases and recorded conflict resolutions
  - the editions of all external sources that the profile names (XR-4)
  - tailoring records and applicability determinations
  - role assignments
  - the named authorities, voting rules, and overlaps that the decision points need
  - context attributes
  - the configuration revision it succeeds, if there is one
- **CF-3.** A project has at most one `effective` configuration. Before the first one is effective, no M0 record of the project can exist. Tasks are therefore created only after activation, including the six bootstrap tasks.
- **CF-4.** Every M0 record pins the configuration that is effective when the record is created, as part of the [pinned version tuple](README.md#pinned-versions). The pin is never changed.
- **CF-5.** The approval of a new configuration is a decision record that names the exact new revision as its subject. The profile MUST define a decision point for this purpose. The record pins the configuration that is still effective. The first configuration of a project has no effective predecessor and follows CF-10 or CF-11. A recovery follows CF-15.
- **CF-6.** A configuration is invalid if a reference does not resolve, a required authority or rule is missing, or the applicability of an element is `not-determined`. An invalid configuration MUST NOT become effective.
- **CF-7.** The decision record that approves a new configuration MUST record the effect on open work and on existing records. For each open activity execution, it records one of these options:
  - **Continue:** it finishes under the configuration that it pins. This is permitted only if its definition does not conflict with a mandatory rule of the new configuration.
  - **Replace:** it is cancelled, and a new execution with a link to it is created under the new configuration.
  - **Cancel:** it is cancelled without replacement because the activity is no longer applicable.
- **CF-8.** Evidence, verification, review, and acceptance records pinned to an earlier configuration count under the new one only if that decision record states that they are still valid and gives a reason. Otherwise they are stale. One statement may cover all records whose rules have not changed, for example if only a role assignment changes. Open decision-point evaluations are cancelled. A finalized decision keeps its effect unless the decision record requires a new evaluation.
- **CF-9.** A `ProductBaseline` is an M0 record of a controlled set of exact product revisions. It is not a configuration. "Platform baseline" is the name of a profile type (CO-1).
- **CF-10.** The **system project** is the one project created when a system is installed. The human who installs the system (the installer) approves its first configuration, which contains the first role assignments. This is the trust boundary of the model: before a configuration exists, the model cannot check who controls the installation. The authority is limited as follows:
  - It applies only while the installation record has the state `unconfigured` (CF-12). A restart or an upgrade does not renew it.
  - It covers only the approval of that one configuration revision. It does not cover votes, acceptance, decisions, or exceptions.
  - The revision contains no tailoring records. Tailoring needs a later revision under CF-5.
  - The installer may assign themselves roles that the profile defines. The assignments MUST leave every `IndependenceConstraint` of the resolved profile possible to satisfy. Otherwise the configuration is invalid (CF-6). No exception to a constraint can be approved at this step.
  - Assigning a role to oneself never satisfies or waives a constraint. The constraints apply to every later act.
  - A service or agent MUST NOT hold this authority, and PR-4 cannot grant it.

  The installer is recorded by name, as a principal (PR-1), with the time, the exact configuration revision, and any self-assignment, in the activation event of that revision (LC-4).
- **CF-11.** The first configuration of any other project is approved by a decision record of the system project. The profile of the system project MUST define a decision point for this purpose and name its role seats. It names roles and never principals. The principals come from the role assignments in the system project's effective configuration. The decision record names the new configuration revision as its subject and pins the system project's configuration. Independence constraints apply as to any decision. Without such a decision point, no other project can be activated. The first configuration contains no tailoring records. Tailoring needs a later revision under CF-5. The same decision point also approves the recovery of such a project (CF-15). The recovered configuration keeps the tailoring records of its predecessor unchanged.
- **CF-12.** Every installation has one **installation record**. It contains the installation identity and the state `unconfigured` or `configured`, is protected against undetected change, and is kept outside any configuration, as release metadata (LC-4). It is created only once, when the persistent data of the installation is first set up from empty. The state changes only from `unconfigured` to `configured`, in the first activation (CF-13). The record also keeps an entry for every recovery (CF-15). A backup MUST contain the record, and a restore MUST NOT change the state from `configured` to `unconfigured`. If the record is missing while project data exists, cannot be read, fails its integrity check, or contradicts the stored configurations, its state is `not-determined`, and no configuration can be activated (CR-5). An installation has at most one system project.
- **CF-13.** Every activation of a configuration is one atomic operation: all of its parts take effect, or none. It checks that the revision is still `proposed` and valid, and that the revision it succeeds is the one that is `effective` now, or that there is none. It then records the approval, makes this revision `effective`, supersedes the predecessor, and applies the effects recorded under CF-7 and CF-8, or those that CF-15 states for a recovery. The first activation of an installation also requires the state `unconfigured` and sets it to `configured`.
  - Of several attempts at the same time, at most one succeeds. Every other attempt is rejected, changes no configuration, and is recorded with the principal, the revision, the time, and the reason.
  - Under CF-5 and CF-11, and for a recovery that a decision record approves (CF-15), finalizing an evaluation with the outcome `approved` is part of this operation. If the activation cannot take place, no decision record with that outcome is created, and the evaluation stays `open`.
  - A rejected, not evaluable, cancelled, or failed approval leaves the target revision inactive. A project without an effective configuration then has no M0 record (CF-3).
- **CF-14.** Every configuration MUST leave at least one human principal able to approve its successor. A configuration is invalid (CF-6) if its assigned human principals cannot satisfy the decision point for new configurations, including its voting rule and independence constraints. No permission for a service or agent and no independence constraint can remove this.
- **CF-15.** **Recovery** applies only if the assigned human principals can no longer satisfy the decision point for new configurations, because one or more of those needed are permanently unavailable or have lost their authority. These limits apply to every recovery:
  - It approves exactly one successor of the effective configuration, which is activated under CF-13.
  - The successor changes only role assignments, and only as far as needed to satisfy that decision point again. Everything else stays the same, including all tailoring records and all element versions. It MUST be valid (CF-6, CF-14).
  - Open activity executions continue, and existing records stay valid, because no other rule has changed. Open decision-point evaluations of the recovered project are cancelled. This applies in place of CF-7 and CF-8.
  - The record of the recovery names the time, the reason, each former assignee with the cause of unavailability, each changed assignment, and these effects. The installation record keeps a permanent entry that refers to it.
  - A profile MUST NOT remove this rule. It may require additional records or notifications, but they MUST NOT prevent a recovery.

  Who approves the successor depends on the project:
  - **System project:** the human who administers the installation outside Déesse (the recovering person). There is no decision record. The record of the recovery is the activation event of the revision (LC-4), which also names the recovering person as a principal (PR-1). This authority ends with the activation. It does not cover votes, acceptance, decisions, or exceptions. A service or agent MUST NOT hold it, and PR-4 cannot grant it.
  - **Any other project:** a decision record of the system project, at the decision point that CF-11 requires, with its role seats, voting rule, and independence constraints. The subject is the successor. For a recovery, the only conditions are that this rule applies and that the successor meets the limits above. All other conditions, required products, and required evidence types of that decision point apply only to a first configuration. The decision record is the record of the recovery. If nobody can approve in the system project either, the system project is recovered first.

*Note:* CF-12 cannot detect that all persistent data of an installation, including the record, was destroyed or replaced. Whoever can do that is inside the trust boundary of CF-10, and the result is a new installation with a new identity. The same applies to a restore from a backup taken before the first activation, if no later record is available.

*Note:* The metamodel cannot check whether a former approver is really unavailable. The recovering person already controls the installation and is inside the trust boundary of CF-10. The protection is that the act is limited, attributable, and permanently visible.

*Note:* One person who holds every role can approve later changes alone, unless a constraint requires a second person. A profile that needs this protection has to state the constraint.

*Note:* Of the bootstrap attributes `kind`, `deletable`, and `lifecycle`, `kind` is a context attribute. Protection against deletion and discovery after start-up are functions of the platform and not part of the metamodel.

### 4.3 Records

**Principals, roles, and independence**

- **PR-1.** Wherever a principal is named, the entry contains its identifier, its kind (`human`, `service`, or `agent`), and for a service or agent the accountable person or organization. A human is accountable for their own actions. For an agent, it also contains the model and version at the time of the action, or states that the version is not known. *Principal* means the same as *actor* in the repository's contribution rules.
- **PR-2.** A `RoleAssignment` links one principal to one role definition version, with its scope, validity period, and basis of authority. A change creates a new configuration revision.
- **PR-3.** Activity executions, tasks, product revisions, reviews, verifications, acceptances, votes, and decisions name the role assignment under which the principal acted. If no role was required, the record says so.
- **PR-4.** A service or agent principal MAY perform work, verification, and review where the profile permits it, and a review by it MAY satisfy a required review. Issuing a review outcome is not finalizing an evaluation. A service or agent principal MUST NOT vote, finalize an evaluation, accept a product, or approve tailoring, and no profile can permit it. It MAY open an evaluation only if the profile permits it and names an accountable human. A human who holds the role that the profile names for this purpose can overrule any review outcome of a service or agent, with a recorded reason. [Overruling a review outcome](decision-points.md#overruling-a-review-outcome) states the effect. The absence or failure of a service or agent MUST NOT prevent a human from performing any function.
- **PR-5.** An `IndependenceConstraint` names two duties, the required separation, and the role that may approve an exception. The separation is one of: different principals, different accountable persons, or different organizations.
- **PR-6.** Two principals with the same accountable person are not independent of each other. This includes two agents operated by one person, and a person and their own agent.
- **PR-7.** Process roles, technical permissions, and repository contribution capacities are different things. None of them creates another. Contribution capacities are not part of the metamodel.

**Products**

- **PD-1.** Product identity, revisions, states, replacement, and acceptance follow [Products](products.md#product-instances-and-revisions). State, evidence, acceptance, and use at a decision point always belong to one exact `ProductRevision`.
- **PD-2.** A new revision inherits no verification, review, or acceptance. An earlier result counts for it only if a new record assesses that result for the new revision.
- **PD-3.** A product revision may consist of other exact product revisions. Accepting the whole does not accept a part, and accepting all parts does not accept the whole. A profile may require the parts to be in a certain state first.
- **PD-4.** A design, a released production file, and a manufactured unit are separate products with their own definitions. A `built-from` link connects them. Evidence for one of them does not count for another. Serial numbers and unit tracking belong to an extension.
- **PD-5.** An acceptance is not revoked by changing its record. Its effect ends when the revision becomes `superseded` or `withdrawn`.

**Evidence, verification, and review**

- **EV-1.** An `EvidenceRecord` describes the origin and content of information. A `VerificationRecord` judges a subject against criteria and refers to evidence. A judgement MUST NOT be recorded only as evidence.
- **EV-2.** An evidence record MUST contain: identifier, type, one or more exact subjects, source with digest, method, principal, time, pinned configuration, and known limitations. If a digest or exact revision cannot be given, the record states why, and this counts as a limitation. Tool, environment, and validity period are required only if the configuration says so.
- **EV-3.** A verification record MUST contain: the verification definition version, one or more exact subjects, a result for each subject, the evidence used, the principal and role assignment, the time and environment, and any findings.
- **EV-4.** The result for a subject is `passed`, `failed`, or `inconclusive`. Only `passed` can satisfy an evidence requirement.
- **EV-5.** Evidence MUST NOT support itself, directly or through other records. The `evidenced-by` links contain no cycle.
- **EV-6.** If evidence becomes invalid, this is recorded as an event. Every open evaluation that uses it is assessed again. Finalized records do not change, and a new evaluation is needed if their result has to be reconsidered.
- **EV-7.** Review records follow [Review records](decision-points.md#review-records). A review recommendation is neither acceptance nor approval.

**Decision points**

- **DP-1.** A `DecisionPointDefinition` contains its conditions, the required state of each required product definition, the required evidence types, the role seats, and the voting rule. It has at least one condition, required product definition, or required evidence type. It names definitions and never project records.
- **DP-2.** A `DecisionPointEvaluation` is one evaluation cycle in one project. At opening, it selects its exact subjects and evidence and records them.
- **DP-3.** A `Vote` is the contribution of one role seat. Each vote is a separate record. **Approval** means a finalized decision record with the outcome `approved`.
- **DP-4.** The pending state of a decision point in a project is derived and not stored: a decision point is pending while no finalized evaluation with the outcome `approved` or `rejected` exists, or while a new evaluation is required under CF-8.
- **DP-5.** The decision record is the result of the evaluation. It MUST NOT be a condition of the same decision point.
- **DP-6.** An evaluation has at most one decision record. A new evaluation refers to the previous one.

**External references and sources**

- **XR-1.** A reference to something outside the model contains: the owner or namespace, source type, identifier, exact version or edition, location within the source if needed, and the date it was read. A content digest is added where possible.
- **XR-2.** An external reference resolves if the owner, identifier, and edition identify exactly one published item. Permission to read the item is not required. A licensed standard can therefore be referenced without copying its text.
- **XR-3.** The source types for normative and guiding sources are: normative standard, regulation, guidance, method, vocabulary, technical specification, and community framework. Requirements, risks, controls, change requests, exceptions, and follow-up work are referenced in the same way until they are modelled. Findings are part of the review or verification record that reports them.
- **XR-4.** A profile release MUST list the exact edition of every source that it uses. A new edition has an effect only through a new profile release and a new configuration.
- **XR-5.** A `SourceMapping` links one source location to one element with the meaning `addresses`, `partly-addresses`, or `informs`, and gives a reason. A source may map to many elements, and an element to many sources.
- **XR-6.** A mapping, a profile, or an approved decision MUST NOT be presented as certification or conformity with a source. Such a claim needs its own assessment, which this metamodel does not define.

**Trace links**

- **TR-1.** A `TraceLink` has one source, one target, one type, a reason, and a principal. A **referenceable element** is any versioned M1a element, M1b element, M0 record, or external reference.
- **TR-2.** The core types are `derives-from`, `satisfies`, `allocated-to`, `depends-on`, `evidenced-by`, `built-from`, and `supersedes`. A profile may add a type that specializes a core type. A link type MUST NOT replace a record: acceptance, approval, review, and verification are always records.
- **TR-3.** `depends-on`, `derives-from`, `evidenced-by`, `built-from`, `supersedes`, `refines`, and the composition of products contain no cycles. No core type permits a cycle.
- **TR-4.** A link follows LV-5: a link that belongs to a definition MUST NOT point to a project record.

## 5. Relationships and cardinalities

"Per source" is the number of targets for one source. "Per target" is the number of sources for one target.

| Source | Relationship | Target | Per source | Per target |
|---|---|---|---|---|
| Profile release | conforms to | M2 release | 1 | 0..* |
| Composed profile release | composed from | Profile release | 1..* | 0..* |
| Profile release | includes | Definition version | 1..* in a resolved profile | 0..* |
| Definition version | uses | Criterion version | 0..* | 0..* |
| Definition version | governed by | Lifecycle definition version | 0..1; the standard lifecycle applies if there is none | 0..* |
| Source mapping | links | External reference and definition version | 1 of each | 0..* |
| Activity definition | responsible role | Role definition | 1 | 0..* |
| Activity definition | participating role | Role definition | 0..* | 0..* |
| Activity definition | depends on | Activity definition | 0..* | 0..* |
| Activity definition | requires | Product definition | 0..* | 0..* |
| Activity definition | produces | Product definition | 1..* | 0..* |
| Decision-point definition | role seat | Role definition | 1..* | 0..* |
| Decision-point definition | requires | Product definition with a required state, or evidence type | 0..* | 0..* |
| Project | has | Project configuration | 0..*; at most one effective | 1 |
| Project configuration | resolves | Profile release | 1 | 0..* |
| Project configuration | contains | Role assignment | 0..* | 1..* |
| Project configuration | contains | Tailoring record | 0..* | 1..* |
| Project configuration | contains | Applicability determination | 0..* | 1..* |
| Role assignment | assigns | Role definition version | 1 | 0..* |
| Activity execution | instantiates | Activity definition version | 1 | 0..* |
| Activity execution | contains | Task | 0..* while planned, 1..* once started | 1 |
| Activity execution or task | performed under | Role assignment | 0..* | 0..* |
| Activity execution | contributes to | Product revision | 0..*; 1..* once completed | 1..* once `produced` |
| Task | contributes to | Product revision | 0..* | 0..* |
| Activity execution | results in | Verification or review record | 0..* | 0..1 |
| Product instance | is for | Product definition identifier | 1 | 0..* |
| Product revision | instantiates | Product definition version | 1 | 0..* |
| Product instance | has | Product revision | 1..*; at most one current | 1 |
| Product revision | consists of | Product revision | 0..* | 0..* |
| Product baseline | includes | Product revision | 1..* | 0..* |
| Verification record | instantiates | Verification definition version | 1 | 0..* |
| Verification record | assesses | Exact subject | 1..*, with a result for each | 0..* |
| Verification record | uses | Evidence record | 1..* | 0..* |
| Review record | instantiates | Review definition version | 0..1; 1 if the configuration requires the review | 0..* |
| Review record | assesses | Exact subject revision | 1 | 0..* |
| Evidence record | supports | Exact subject | 1..* | 0..* |
| Acceptance record | concerns | Product revision | 1 | 0..* |
| Decision-point evaluation | instantiates | Decision-point definition version | 1 | 0..* |
| Decision-point evaluation | assesses | Product revision, project configuration, or evidence record | 1..* | 0..* |
| Vote | belongs to | Decision-point evaluation | 1 | 0..* |
| Decision record | concludes | Decision-point evaluation | 1 | 0..1 |
| M0 record | pins | Project configuration | 1 | 0..* |

- **RL-1.** Where a profile allows fewer or more than stated here, it may only narrow a range.

*Note:* The bootstrap activities do not yet have a responsible role. Until Issue #13 or a responsibility matrix assigns one, the bootstrap profile does not meet the row "responsible role". This document does not assign it.

## 6. Lifecycles

- **LC-1.** The metamodel defines the states and transitions in this section and those for [product revisions](products.md#state-transitions). A transition that is not listed is not permitted.
- **LC-2.** A `LifecycleDefinition` is a versioned M1a element. For one definition or product type, it names the permitted part of the standard lifecycle, the guard conditions, and for each transition the role that may trigger it. It may leave out transitions and add guards. It MUST NOT add a state or transition, or remove a guard.
- **LC-3.** If a transition has no role that may trigger it, the configuration is invalid.
- **LC-4.** Status is not part of the immutable content of an element. Each change is recorded as an append-only event with the element version, old and new state, principal, authority, time, and reason. For M0 records, the event is a `StatusEvent`. For M1a and M1b elements, the event is release metadata kept by the owner of the namespace or project.
- **LC-5.** A lifecycle MUST NOT merge completed work, verification, and acceptance into one state.

**Definition versions** (every versioned M1a element)

| From | To | Guard | Who may trigger it |
|---|---|---|---|
| (new) | `draft` | The namespace owner permits it | Author |
| `draft` | `proposed` | The content is fixed and has a digest | Author |
| `proposed` | `active` | The review required by the namespace owner has passed | Release authority of the namespace |
| `draft`, `proposed` | `withdrawn` | A reason is recorded | Author or release authority |
| `active` | `deprecated` | A reason and, if one exists, the successor are recorded | Release authority |
| `active`, `deprecated` | `retired` | A reason is recorded | Release authority |

- **LC-6.** A version is published when it becomes `proposed`. From then on its content is immutable.
- **LC-7.** A project may add only `active` versions to its configuration. It may keep a `deprecated` version that it already uses. It may keep a `retired` version only with a recorded reason and approval by the role that approves tailoring (TA-5). A recovery (CF-15) keeps the versions of its predecessor and needs no such approval.

**Project configuration revisions**

| From | To | Guard | Who may trigger it |
|---|---|---|---|
| (new) | `proposed` | Composition has succeeded (CO-7) | Role named in the profile, the installer under CF-10, or for a recovery (CF-15) the recovering person or a human with a role that the CF-11 decision point of the system project names |
| `proposed` | `effective` | The configuration is valid and its activation is approved (CF-5, CF-10 for the system project's first, CF-11 for another project's first, or CF-15 for a recovery). The step is atomic and follows CF-13. The previous revision becomes `superseded` in the same step. | Role named in the profile, the installer under CF-10, or for a recovery (CF-15) the recovering person or a human with a role that the CF-11 decision point of the system project names |
| `proposed` | `withdrawn` | A reason is recorded | Role named in the profile |
| `effective` | `superseded` | Only together with the activation of a successor | Same step |

**Activity executions and tasks**

| Record | From | To | Guard |
|---|---|---|---|
| Execution | (new) | `planned` | The activity is applicable (TA-7) |
| Execution | `planned` | `started` | Preconditions are `met`, and at least one task exists |
| Execution | `started` | `completed` | Completion criteria are `met`. No task is open, and at least one is `completed`. Every required output has a current revision that satisfies `produced`. |
| Execution | `planned`, `started` | `cancelled` | A reason is recorded. Open tasks are cancelled in the same step. |
| Task | (new) | `planned` | Its execution is `planned` or `started` |
| Task | `planned` | `in-progress` | Its execution is `started`, and its dependencies are `completed` |
| Task | `in-progress` | `blocked` | The obstacle is recorded |
| Task | `blocked` | `in-progress` | The obstacle is resolved or no longer applies |
| Task | `in-progress` | `completed` | The expected outcome is recorded |
| Task | `planned`, `in-progress`, `blocked` | `cancelled` | A reason is recorded |

- **LC-8.** The responsible role of the activity triggers these transitions unless the `LifecycleDefinition` names another role. Completed and cancelled executions and tasks are not reopened. Further work uses a new task, or a new execution with a link to the earlier one. Their identity follows ID-13.
- **LC-9.** Completing a task or an execution does not change the state of a product beyond `produced` and does not pass a decision point.

**Assessments and decisions**

- **LC-10.** A verification or review record is created when the assessment is finished. The progress of the assessment is the state of the task that performs it. A verification record has a result for each subject (EV-4). A review record has one outcome from [Review records](decision-points.md#review-records).
- **LC-11.** A decision-point evaluation has these transitions. The cycle rules are those in [Approval by several roles](decision-points.md#approval-by-several-roles).

| From | To | Guard | Who may trigger it |
|---|---|---|---|
| (new) | `open` | The electorate passes the viability test | Opening authority |
| (new) | `invalid-electorate` | The electorate fails the viability test | Opening authority |
| `open` | `paused` | The authority of a voter has become invalid | Any principal who records the evidence |
| `paused` | `open` | The required approvals can still be reached | Opening authority |
| `open` | `finalized` | A decision record exists | Finalization authority |
| `open`, `paused` | `cancelled` | A reason is recorded | Cancellation authority |

- **LC-12.** The outcomes of a decision record are `approved`, `rejected`, and `not-evaluable`. Conditional approval is not an outcome. Deferral means that no evaluation has been finalized. An exception is a tailoring decision made before the evaluation.

## 7. Identity, versions, and compatibility

- **ID-1.** A versioned element is identified by namespace, identifier, and version. A reference between versioned elements MUST contain all three and the content digest. A name is not an identifier.
- **ID-2.** A namespace has exactly one owner, which is a person or organization. An identifier is unique within its namespace and class. A record identifier is unique within its project.
- **ID-3.** An identifier is kept for the life of a concept, also when a breaking change is made. A different concept gets a new identifier and a `supersedes` link.
- **ID-4.** A published version is immutable. Every correction creates a new version. An M0 record is corrected only by a new record or event that refers to it.
- **ID-5.** A version has a major and a minor number. A breaking change MUST increase the major number. A minor increase states the publisher's claim that the change is compatible. The claim is valid only with a `CompatibilityDeclaration` (ID-6).
- **ID-6.** A `CompatibilityDeclaration` names two exact versions, the result `compatible` or `incompatible`, the reason, and the principal and authority behind it. Without a declaration, two versions are treated as incompatible.
- **ID-7.** A change is breaking if it does at least one of the following:

| Element | Breaking change |
|---|---|
| M2 class | Removes or renames an attribute or relationship, adds a mandatory one, narrows a cardinality, or changes a meaning, state, or transition |
| Activity definition | Adds a mandatory input, removes an output, or changes completion criteria |
| Product definition | Changes required content, the lifecycle, or the required evidence |
| Role definition | Changes authority or an independence constraint |
| Decision-point, review, or verification definition | Changes conditions, required states, voting rule, outcomes, or independence |
| Profile | Contains a breaking change of an included element, removes an element, or changes an obligation (CO-2) |

- **ID-8.** A profile release names exactly one M2 release. It MUST NOT name a range. To support another M2 release, a new profile release is published.
- **ID-9.** No migration may change an existing record. If a project moves to an incompatible version, it creates a new configuration revision and follows CF-7.
- **ID-10.** A generated record has an identity derived from fixed inputs. Creating it again with the same inputs MUST return the existing record and create no duplicate:

| Record | Identity is derived from |
|---|---|
| Activity execution | Project, activity definition identifier and version, and occurrence key |
| Task | Activity execution and task key |
| Product instance | Project, product definition identifier, and occurrence key |

- **ID-11.** The occurrence key has the fixed value `1` unless the activity or product is declared repeatable. For a repeatable one, the key MUST be given explicitly, for example the number of an iteration. A task key is unique within its activity definition version.

*Note:* The identity of a product instance does not contain the version of its definition. If a new definition version is used, the product keeps its history and gets a new revision under the new version.

*Note:* ID-10 meets the requirement of the root README that a key such as `system-bootstrap:configure-identity:v1` is stable across retries.

- **ID-12.** The written (character) syntax of identifiers, references, and conditions is not part of this metamodel. [Issue #13](https://github.com/heiko-jakob/deesse/issues/13) decides it with the profile format, and [Issue #14](https://github.com/heiko-jakob/deesse/issues/14) checks it. The syntax MUST express ID-1 to ID-11, ID-13, ID-14, and CR-1 to CR-7 without changing their meaning.
- **ID-13.** Creation under ID-10 also returns the existing record when attempts run at the same time: exactly one record is created. A record that succeeds a cancelled or completed one (LC-8, CF-7) includes the identity of its predecessor in its inputs, and so has its own identity. Creating again with the inputs of the predecessor returns the latest record in that chain.
- **ID-14.** An M3 or M2 release is described by one release record. The record contains the namespace, identifier, and version, and the digest of every file that belongs to the release, with the sections that are normative. An M2 release record also names exactly one M3 release. The digest of the record is the content digest of the release. A published record is immutable. The namespace owner assigns the version and decides whether the release is accepted. That decision is recorded outside the record. An M3 release that consists of one file may contain its own record. In that case, the digest of the file is the content digest of the release.

## 8. Profile composition and tailoring

### 8.1 Profile composition

- **CO-1.** A `ProcessProfile` is the only package of definitions. It has one of the types proposed in [Issue #22](https://github.com/heiko-jakob/deesse/issues/22): platform baseline, engineering project profile, or execution policy profile. These are types of M1a profiles and not modelling levels. A definition may be contained in the profile or referenced by it. Both have the same meaning.
- **CO-2.** Every included element has one obligation:

| Obligation | Meaning |
|---|---|
| `mandatory` | It cannot be excluded, replaced, or weakened |
| `default` | It applies unless a profile or tailoring record changes it with a reason |
| `optional` | It applies only if it is selected |

- **CO-3.** These are the only operations on elements:

| Operation | Precondition | Effect |
|---|---|---|
| `include` | The exact version exists and may be used (LC-7) | The element becomes part of the result |
| `exclude` | The element is not `mandatory`. Every reference to it is resolved in the same step. | The element is removed, and the exclusion stays recorded |
| `adapt` | The element is not `mandatory`, or the change only strengthens it (CO-6) | The named attributes or declared relationships change, and the identifier is kept |
| `replace` | The element is not `mandatory`. The new element has the same class. | All references point to the new element |

- **CO-4.** An operation MUST record its reason, source, and author. This applies to profiles and to project tailoring. The result keeps the origin of every element and operation.
- **CO-5.** Composition combines sets of elements and operations. The order of the profiles MUST NOT change the result. These conflicts are possible:

| Conflict | Example | Permitted resolution |
|---|---|---|
| Version | Two profiles include different versions of one element | Select one version that every source permits |
| Change | Two profiles set one attribute to different values | Select one value, with a reason |
| Operation | One profile excludes an element and another adapts or requires it | Select one operation, with a reason |
| Obligation | One profile sets `mandatory` and another sets a weaker obligation | None needed. `mandatory` applies. |
| Mandatory rule | An operation would exclude, replace, or weaken a `mandatory` element | None. Composition fails. |
| Reference | An element refers to something that is not included | Include it, or change the reference |
| Cycle | Activities depend on each other in a circle | Remove a dependency with an `adapt` operation. If CO-3 does not permit it, composition fails (CO-7). |
| Language | The profiles use different M2 releases without a declaration that they are compatible | None. Composition fails. |

The row "Mandatory rule" takes precedence over every other row. No recorded resolution can remove, skip, or override such a conflict, and a resolution of another conflict MUST NOT weaken a `mandatory` element.

- **CO-6.** A change **strengthens** an element only if it does one or more of the following: adds a member to an `all-of` condition, adds required evidence, raises the minimum independence, adds a guard or an independence constraint, raises `quorum_count` with the same role seats, or changes the voting rule from `any` to `quorum` or from `quorum` to `all` with the same role seats. Every other change to a rule counts as weakening.
- **CO-7.** Composition succeeds only if every conflict has a recorded resolution, every reference resolves, and the result includes at least one element. A failed composition has no partial result. A conflict without a permitted resolution makes composition fail.
- **CO-8.** The platform baseline has no general precedence over the other types. It is protected because its controls are `mandatory`. Neither of the other two types has precedence over the other, so their conflicts need a recorded resolution.

### 8.2 Tailoring and applicability

- **TA-1.** A `TailoringRecord` contains one or more operations from CO-3 on the resolved profile of one project. Each operation has its own reason and lists the elements it affects.
- **TA-2.** Tailoring MUST NOT exclude, replace, or weaken a `mandatory` element, whether or not this is documented.
- **TA-3.** Tailoring MUST NOT grant authority that the profile does not define.
- **TA-4.** If an excluded element is used elsewhere, for example as a required product of a decision point, the same tailoring record MUST resolve that use.
- **TA-5.** The profile MUST name the role that approves tailoring. This role has a seat in the decision point for new configurations. Tailoring takes effect only through a new configuration (CF-5). A configuration whose tailoring differs from that of its predecessor, because a tailoring record or operation is added, changed, or left out, needs the approval of the role that approves tailoring. The evaluation for it can be finalized with the outcome `approved` only if the seat of that role has an effective `approve` vote, whatever the voting rule is. If the profile of the new configuration names different roles for different scopes, each role whose scope is affected MUST approve.
- **TA-6.** An `ApplicabilityDetermination` records, for one definition with an applicability condition, whether it applies to the project, with the inputs and the reason. Leaving out an applicable element is tailoring and not a determination.
- **TA-7.** An activity execution exists only for an applicable activity. If a decision point does not apply, no evaluation is opened. "Not applicable" is not a decision outcome.

## 9. Roles, principals, and authority

This section explains rules that are stated elsewhere. Five things are different and none of them implies another: the **principal** that acts, the formal **process role**, the **role assignment** of a principal to a role, the **technical permission** to perform an operation, and any contribution capacity that a repository uses in its own workflow. PR-1 to PR-7 in [section 4.3](#43-records) state what a principal, an assignment, and an independence constraint contain. CF-10 and CF-11 in [section 4.2](#42-project-and-project-configuration) state where the first authority comes from, and CF-15 states how it is restored.

These concepts express constraints. They do not implement identity management, authorization enforcement, or a universal separation-of-duties rule.

## 10. Evidence, provenance, and auditability

This section explains rules that are stated elsewhere. EV-1 to EV-7 in [section 4.3](#43-records) keep the origin of information (evidence) apart from the judgement about it (verification). ID-4 and LC-4 keep history: nothing published or recorded is overwritten.

Evidence integrity does not prove that evidence is correct, complete, or applicable.

## 11. Examples

The examples are informative. They use assumed values where the bootstrap profile has not decided something. They do not decide it.

### 11.1 One bootstrap activity with a failed verification

**Assumptions:** the profile requires `identity-configuration` in the state `verified`, with one verification as required evidence. It does not require separate acceptance. All required authorities are named.

| Step | Level | What is recorded |
|---|---|---|
| 1 | M1a | The profile `bootstrap-minimal` contains the definition `configure-identity`, version 1. Its output is `identity-configuration`. |
| 2 | M1b | Project `system-bootstrap` has configuration revision 1. The installer approves it (CF-10), and it becomes `effective`. No task exists before this step (CF-3). |
| 3 | M0 | The execution `system-bootstrap:configure-identity:v1` is created as `planned`, with one task. The product instance gets revision 1 as `planned`. All three pin configuration revision 1. |
| 4 | M0 | The products `installation-context` and `administrator-account` are available, so the precondition is `met`. The execution is `started`. The task and product revision 1 become `in-progress`. |
| 5 | M0 | Product revision 1 is submitted and becomes `produced`. The login test passes, but no audit event is found. Evidence records store both outputs. The verification record has the result `failed` and one finding. Revision 1 stays `produced`. |
| 6 | M0 | Rework creates product revision 2 as `in-progress`, with a link to the defect. It is corrected, becomes `produced`, and passes a new verification. It is now `verified`. |
| 7 | M0 | A replacement event makes revision 2 current. Revision 1 becomes `superseded`. |
| 8 | M0 | The completion criteria are `met`. The task and the execution become `completed`. |
| 9 | M0 | `activate-process-baseline` produces the product `process-baseline`. Its content names the exact configuration revision that is confirmed for operation. It is not the configuration itself. |
| 10 | M0 | `verify-installation` produces the product `installation-verification-report`. The report is a product revision. The verification records it summarizes remain separate records. |
| 11 | M0 | An evaluation of `installation-ready` is opened. It records the current revisions of the six required products. |
| 12 | M0 | The designated voter for the role `system-owner` votes `approve`. The evaluation is finalized. The decision record with the outcome `approved` is the `operational-approval`. |

**Repeated start:** the bootstrap runs again after step 4. The same inputs give the same identities (ID-10), so the existing execution, task, and product instance are found. Nothing is created twice.

**What this settles:** `operational-approval` is a decision record and the result of the evaluation. It is not one of the required products, so there is no circular requirement. The documents on `master` already say this.

### 11.2 One test for two engineering domains

The root README has the requirement "Housing must provide IP65 protection". It is linked to a mechanical CAD model and an electronics interface drawing.

- The CAD model and the drawing are two product instances. Each has an exact revision with a `satisfies` link to the requirement.
- The tested prototype is a third product. `built-from` links connect it to both revisions (PD-4).
- One water-ingress test creates one evidence record. Its subject is the prototype.
- One verification record assesses the prototype against the IP65 criterion, with the result `passed`.
- This result does not verify the CAD model or the drawing by itself. If the profile accepts a prototype test as evidence for a design, a verification record names both design revisions as subjects, uses the test evidence, and gives a result for each.
- The decision point "design baseline approved" requires both design revisions to be `verified`. If one is changed later, its new revision starts without verification (PD-2).

## 12. Open design decisions

| No. | Question | Affected rules | Needed for |
|---|---|---|---|
| 2 | Are phases needed as a concept of their own? | ID-11, CF-1 | Later profiles |
| 5 | Does a project need its own lifecycle? | CF-1, LC-1 | Before a profile uses project states |

### 12.1 Moved to other issues

| Decision | Moved to | Condition |
|---|---|---|
| Written syntax of identifiers, references, and conditions | Issues #13 and #14 | ID-12 |
| Release authority for definitions that Déesse publishes | Issue #13 | Decided before the first profile version becomes `active` |

### 12.2 Decided

| No. | Question | Affected rules | Decision |
|---|---|---|---|
| 1 | Which edition of the MOF specification does M3 refer to, and is the part called EMOF sufficient? | LV-1 | Decided: none. [M3 release 1.0](m3.md) defines its own small vocabulary. MOF is an informative comparison, and no conformance is claimed. |
| 3 | Is the default in PR-4 for agents and services right for Déesse? | PR-4 | Decided: PR-4 states the rule, and the [Déesse development profile](profiles/deesse.md) applies it |
| 4 | Who formally accepts the metamodel, and at which decision point? | None | Set for this specification by the [temporary bootstrap acceptance rule](../../CONTRIBUTING/BOOTSTRAP-METAMODEL-ACCEPTANCE.md); no decision point |

## 13. Review criteria and expected outcome

A review should assess:
- Conceptual completeness and consistency.
- Clear definition/instance boundaries.
- Unambiguous semantics and cardinalities.
- Standards and technology independence.
- Extensibility across engineering domains.
- Versioning, compatibility, and configuration integrity.
- Traceability, evidence provenance, and auditability.
- Separation of work, review, verification, product acceptance, and decision approval.
- Security, role authority, and separation-of-duties boundaries.
- Consistency with the existing process documents and bootstrap example.
- Clear distinction between proposal, accepted model, and implemented capability.

Record findings with severity, evidence, impact, and expected resolution in accordance with the [Reviewer guide](../../CONTRIBUTING/REVIEWER.md). Re-review corrections against the exact revised candidate. A positive review recommendation is not formal product acceptance.

## 14. Relationship to implementation

This document is a conceptual specification only.

It does not define:
- A JSON/YAML/XML schema or serialization format.
- Database tables, persistence, APIs, or event formats.
- A runtime execution algorithm or task-generation behavior.
- An authorization or policy enforcement implementation.
- A workflow engine, scheduler, or user interface.
- A complete domain model for requirements, risks, standards, or engineering artifacts.

Those decisions belong to later, separately scoped work. In particular, [Issue #13](https://github.com/heiko-jakob/deesse/issues/13) may define the machine-readable bootstrap profile only after the metamodel semantics and compatibility contract are accepted.

## 15. Known process-model gaps

[Issue #12](https://github.com/heiko-jakob/deesse/issues/12) records these gaps. This document does not fill them.

1. No reusable activity for process-model design and development is defined.
2. No authority and decision route for the formal acceptance of process-model specifications is defined in the process model. For this specification only, the [temporary bootstrap acceptance rule](../../CONTRIBUTING/BOOTSTRAP-METAMODEL-ACCEPTANCE.md) applies.
3. The product catalogue does not include this product type.

## 16. Relationship to V-Modell XT

V-Modell XT is the reference process model of the repository. Its use in this repository is explicit tailoring, described in [CONTRIBUTING](../../CONTRIBUTING.md#v-modell-xt-references). It is not part of this metamodel, and the terms here must not be presented as V-Modell XT terminology.
