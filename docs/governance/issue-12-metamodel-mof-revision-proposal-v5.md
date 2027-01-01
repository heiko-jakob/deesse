# Issue #12: process metamodel rules (proposal v5)

- **Work item:** [Issue #12](https://github.com/heiko-jakob/deesse/issues/12)
- **Target of the proposed change:** `docs/process/metamodel.md` in [draft PR #52](https://github.com/heiko-jakob/deesse/pull/52), at commit `61c1beccb46d7e413b1dd3f72e50c7909f8adb50e668a52fc8fc4e4ed5e5f5ee`
- **Proposal revision:** 5. It replaces [v4](issue-12-metamodel-mof-revision-proposal-v4.md), which was reviewed with the outcome [CHANGES REQUESTED](https://github.com/heiko-jakob/deesse/issues/12#issuecomment-8281226976). Section 6.7 answers that review.
- **Status:** Proposed. Preparation artifact only: not reviewed, not implementation, not implementation authorization, and not acceptance of the process metamodel.
- **Risk:** High (material architecture decision and governance semantics, [bootstrap review gate](../../CONTRIBUTING/BOOTSTRAP-REVIEW-GATE.md) section 4)

## 1. Purpose

PR #52 has 24 Major findings. Seven come from a [review comment](https://github.com/heiko-jakob/deesse/pull/52#issuecomment-8163741480) (`M-01` to `M-07`). Seventeen were left on individual lines (`MAJOR-1` to `MAJOR-6`, `CLA-01` to `CLA-11`). Most have the same cause: the candidate names concepts but leaves their rules open.

This proposal decides a minimal set of rules, so that Issue #13 does not have to invent them. Section 4 contains the rules. Section 6 shows which rules answer each finding. Section 7 lists what stays open.

[Proposal v1](issue-12-metamodel-mof-revision-proposal-v1.md) covered only `M-01` to `M-07` and was written before Issue #83 was settled. [Proposal v2](issue-12-metamodel-mof-revision-proposal-v2.md) was the first to cover all 24, and [proposal v3](issue-12-metamodel-mof-revision-proposal-v3.md) and [proposal v4](issue-12-metamodel-mof-revision-proposal-v4.md) revised it. This revision replaces all four.

## 2. Inputs

| Input | Exact revision | Status | Use here |
|---|---|---|---|
| PR #52 candidate | commit `61c1bec…` (full value above) | Draft, not accepted, this revision not reviewed | Text being revised |
| Issue #83 proposal v5 | commit `f626386b2c8b8be6b603f5d4defb6fa70dfe83de78fef502237599238d4c3f32`, blob `46b3e3bd631be74fdce5990b329cb600638d3234823168362c327a32e5c3ebcd` | [Independently reviewed](https://github.com/heiko-jakob/deesse/issues/83#issuecomment-8278098006), [authorized](https://github.com/heiko-jakob/deesse/issues/83#issuecomment-8278199511), and merged with [PR #95](https://github.com/heiko-jakob/deesse/pull/95) | Levels, activity cardinalities, product states, evidence, votes, and review records |
| Differences between v5 and the candidate | [Comment on Issue #12](https://github.com/heiko-jakob/deesse/issues/12#issuecomment-8278641790) | Recorded by the author of this proposal | All listed points are adopted here |
| Issue #93 proposal v7 | blob `8e6ca49a0f2767c48c064d8ece98713e0ece44a5d7a93019c0b4f1256e4a5f1e` | Independently reviewed and [authorized](https://github.com/heiko-jakob/deesse/issues/93#issuecomment-8264303455). It keeps its shared M3 provisional. | Meanings of `conforms-to`, `specializes`, and `refines` |
| Review of proposal v2 | [Comment on Issue #12](https://github.com/heiko-jakob/deesse/issues/12#issuecomment-8280733194) | `CHANGES REQUESTED`: all 24 findings answered, three new Major findings | Corrections in section 6.5 |
| Review of proposal v3 | [Comment on Issue #12](https://github.com/heiko-jakob/deesse/issues/12#issuecomment-8280947289) | `CHANGES REQUESTED`: three new Major findings | Corrections in section 6.6 |
| Review of proposal v4 | [Comment on Issue #12](https://github.com/heiko-jakob/deesse/issues/12#issuecomment-8281226976) | `CHANGES REQUESTED`: three new Major findings | Corrections in section 6.7 |
| [Issue #22](https://github.com/heiko-jakob/deesse/issues/22) and [Issue #30](https://github.com/heiko-jakob/deesse/issues/30) | Open issues, read 2027-01-01 | Direction, not accepted decisions | Profile types and standards independence |

The rules from Issue #83 are now in four process documents. To avoid two versions of one rule, this proposal refers to them and does not repeat them:

- [Modelling levels](../process/README.md#modelling-levels)
- [Definitions, executions, and tasks](../process/activities.md#definitions-executions-and-tasks)
- [Product revisions, states, acceptance, and evidence](../process/products.md#product-instances-and-revisions)
- [Approval by several roles](../process/decision-points.md#approval-by-several-roles) and [review records](../process/decision-points.md#review-records)

## 3. Main design decisions

Reviewers should look at these first. Each one could have been decided differently.

| ID | Decision | Reason | Alternative not chosen |
|---|---|---|---|
| D1 | `typed-by` links every element to its M2 class. `instantiates` links an M0 record to the M1a definition it follows. | One word for both would leave records without a definition, such as evidence, untyped. | One relation, as in Issue #93 v7, which uses `instantiates` for every step between levels. LV-8 states how the two vocabularies correspond. |
| D2 | The resolved baseline is the M1b **project configuration**. "Baseline" is used only for products. | One word had four meanings in the candidate. | A separate baseline class beside M1b |
| D3 | `Project` is an M1b element, not an M0 record. | Every M0 record must pin a configuration. A project exists before it has one. | `Project` at M0, as in v1 |
| D4 | Approval and status records name the revision they apply to. The configuration does not point back to them. | M1b may refer only to M1a, M2, and M3. It also keeps the content immutable. | Storing status and approval inside the configuration |
| D5 | The **process profile** is the only package of definitions. | No use case needs a second package. | Separate process definition and profile |
| D6 | An identifier is kept for the life of a concept. A breaking change is shown by the version and by a compatibility declaration. | Trace links survive a breaking change. | A new identifier for every breaking change |
| D7 | Composition has no order. Any conflict without a recorded resolution makes it fail. | The same inputs always give the same result. | Precedence by layer or by order |
| D8 | Service and agent principals have no decision authority unless a profile grants it and names an accountable person. | Authority should be given by a decision, not by default. | Any principal with a role assignment may decide |
| D9 | A product revision has one state, as decided in Issue #83. Verification results and evidence validity are recorded separately. | It keeps one authoritative state model. | Four separate status dimensions, as `CLA-02` suggests. See section 6.2. |
| D10 | One person can install a system. The installer approves the first configuration of the system project and may assign roles to themselves, within the limits of CF-10. Heiko Jakob chose to proceed with this on 2027-01-01. | No role exists in the model before the first configuration is effective, and a small installation may have only one person. | A second person for every installation |

## 4. Proposed rules

The rules below are the proposed normative text. Each has an identifier and is stated once. Until the metamodel is accepted, all of them are proposals. **MUST** and **MUST NOT** state what a conforming model has to satisfy. Text marked *Note* or *Example* is informative.

### 4.1 Levels and element kinds

- **LV-1.** The metamodel uses the levels M3, M2, M1a, M1b, and M0 and the pinned version tuple as defined in [Modelling levels](../process/README.md#modelling-levels).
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
| `Task`, `ProductInstance`, `EvidenceRecord`, `AcceptanceRecord`, `Vote`, `DecisionRecord`, `ProductBaseline`, `StatusEvent` | M0 | None. They are linked to their context by the relationships in section 4.9. |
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

### 4.2 Identity, versions, and compatibility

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

- **ID-12.** The written (character) syntax of identifiers, references, and conditions is not part of this metamodel. [Issue #13](https://github.com/heiko-jakob/deesse/issues/13) decides it with the profile format, and [Issue #14](https://github.com/heiko-jakob/deesse/issues/14) checks it. The syntax MUST express ID-1 to ID-11, ID-13, and CR-1 to CR-7 without changing their meaning.
- **ID-13.** Creation under ID-10 also returns the existing record when attempts run at the same time: exactly one record is created. A record that succeeds a cancelled or completed one (LC-8, CF-7) includes the identity of its predecessor in its inputs, and so has its own identity. Creating again with the inputs of the predecessor returns the latest record in that chain.

### 4.3 Conditions and criteria

- **CR-1.** A `Criterion` is a versioned M1a element with a statement, the class it applies to, its inputs, and an evaluation mode: `rule` or `judgement`. A criterion with the mode `judgement` is assessed by a person or another permitted principal and does not have to be machine-evaluable.
- **CR-2.** A condition is one of the basic conditions below, or is built from other conditions with `all-of`, `any-of`, or `not`. An `all-of` or `any-of` condition MUST have at least one member.

| Basic condition | True if |
|---|---|
| Product state | The current revision of the named product satisfies the required state under the [eligibility rules](../process/products.md#product-states-and-eligibility) |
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

### 4.4 Lifecycles

- **LC-1.** The metamodel defines the states and transitions in this section and those for [product revisions](../process/products.md#state-transitions). A transition that is not listed is not permitted.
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
- **LC-7.** A project may add only `active` versions to its configuration. It may keep a `deprecated` version that it already uses. It may keep a `retired` version only with a recorded reason and approval by the role that approves tailoring (TA-5).

**Project configuration revisions**

| From | To | Guard | Who may trigger it |
|---|---|---|---|
| (new) | `proposed` | Composition has succeeded (CO-7) | Role named in the profile, or the installer under CF-10 |
| `proposed` | `effective` | The configuration is valid and its activation is approved (CF-5, CF-10 for the system project's first, or CF-11 for another project's first). The step is atomic and follows CF-13. The previous revision becomes `superseded` in the same step. | Role named in the profile, or the installer under CF-10 |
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

- **LC-10.** A verification or review record is created when the assessment is finished. The progress of the assessment is the state of the task that performs it. The record itself has only an outcome (EV-4).
- **LC-11.** A decision-point evaluation has these transitions. The cycle rules are those in [Approval by several roles](../process/decision-points.md#approval-by-several-roles).

| From | To | Guard | Who may trigger it |
|---|---|---|---|
| (new) | `open` | The electorate passes the viability test | Opening authority |
| (new) | `invalid-electorate` | The electorate fails the viability test | Opening authority |
| `open` | `paused` | The authority of a voter has become invalid | Any principal who records the evidence |
| `paused` | `open` | The required approvals can still be reached | Opening authority |
| `open` | `finalized` | A decision record exists | Finalization authority |
| `open`, `paused` | `cancelled` | A reason is recorded | Cancellation authority |

- **LC-12.** The outcomes of a decision record are `approved`, `rejected`, and `not-evaluable`. Conditional approval is not an outcome. Deferral means that no evaluation has been finalized. An exception is a tailoring decision made before the evaluation.

### 4.5 Project and project configuration

- **CF-1.** A `Project` has a stable identifier, name, purpose, context attributes, and a lifecycle status. Context attributes describe the project, for example its kind or strategy. They have an effect only where a condition refers to them.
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
- **CF-4.** Every M0 record pins the configuration that is effective when the record is created, as part of the [pinned version tuple](../process/README.md#pinned-versions). The pin is never changed.
- **CF-5.** The approval of a new configuration is a decision record that names the exact new revision as its subject. The profile MUST define a decision point for this purpose. The record pins the configuration that is still effective. The first configuration of a project has no effective predecessor and follows CF-10 or CF-11.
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
- **CF-11.** The first configuration of any other project is approved by a decision record of the system project. The profile of the system project MUST define a decision point for this purpose and name its role seats. It names roles and never principals. The principals come from the role assignments in the system project's effective configuration. The decision record names the new configuration revision as its subject and pins the system project's configuration. Independence constraints apply as to any decision. Without such a decision point, no other project can be activated.
- **CF-12.** Every installation has one **installation record**. It contains the installation identity and the state `unconfigured` or `configured`, is protected against undetected change, and is kept outside any configuration, as release metadata (LC-4). It is created only once, when the persistent data of the installation is first set up from empty. The state changes only from `unconfigured` to `configured`, in the first activation (CF-13). A backup MUST contain the record, and a restore MUST NOT change the state from `configured` to `unconfigured`. If the record is missing while project data exists, cannot be read, fails its integrity check, or contradicts the stored configurations, its state is `not-determined`, and no configuration can be activated (CR-5). An installation has at most one system project.
- **CF-13.** Every activation of a configuration is one atomic operation: all of its parts take effect, or none. It checks that the revision is still `proposed` and valid, and that the revision it succeeds is the one that is `effective` now, or that there is none. It then records the approval, makes this revision `effective`, supersedes the predecessor, and applies the effects recorded under CF-7 and CF-8. The first activation of an installation also requires the state `unconfigured` and sets it to `configured`.
  - Of several attempts at the same time, at most one succeeds. Every other attempt is rejected, changes no configuration, and is recorded with the principal, the revision, the time, and the reason.
  - Under CF-5 and CF-11, finalizing an evaluation with the outcome `approved` is part of this operation. If the activation cannot take place, no decision record with that outcome is created, and the evaluation stays `open`.
  - A rejected, not evaluable, cancelled, or failed approval leaves the target revision inactive. A project without an effective configuration then has no M0 record (CF-3).

*Note:* CF-12 cannot detect that all persistent data of an installation, including the record, was destroyed or replaced. Whoever can do that is inside the trust boundary of CF-10, and the result is a new installation with a new identity. The same applies to a restore from a backup taken before the first activation, if no later record is available.

*Note:* One person who holds every role can approve later changes alone, unless a constraint requires a second person. A profile that needs this protection has to state the constraint.

*Note:* In `M-07`, a review mentions the bootstrap attributes `kind`, `deletable`, and `lifecycle`. `kind` is a context attribute. Protection against deletion and discovery after start-up are functions of the platform and not part of the metamodel.

### 4.6 Profile composition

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
| `adapt` | The element is not `mandatory`, or the change only strengthens it (CO-6) | The named attributes change, and the identifier is kept |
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
| Cycle | Activities depend on each other in a circle | Remove a dependency |
| Language | The profiles use different M2 releases without a declaration that they are compatible | None. Composition fails. |

The row "Mandatory rule" takes precedence over every other row. No recorded resolution can remove, skip, or override such a conflict, and a resolution of another conflict MUST NOT weaken a `mandatory` element.

- **CO-6.** A change **strengthens** an element only if it does one or more of the following: adds a member to an `all-of` condition, adds required evidence, raises the minimum independence, adds a guard or an independence constraint, raises `quorum_count` with the same role seats, or changes the voting rule from `any` to `quorum` or from `quorum` to `all` with the same role seats. Every other change to a rule counts as weakening.
- **CO-7.** Composition succeeds only if every conflict has a recorded resolution, every reference resolves, and the result includes at least one element. A failed composition has no partial result. A conflict without a permitted resolution makes composition fail.
- **CO-8.** The platform baseline has no general precedence over the other types. It is protected because its controls are `mandatory`. Neither of the other two types has precedence over the other, so their conflicts need a recorded resolution.

### 4.7 Tailoring and applicability

- **TA-1.** A `TailoringRecord` contains one or more operations from CO-3 on the resolved profile of one project. Each operation has its own reason and lists the elements it affects.
- **TA-2.** Tailoring MUST NOT exclude, replace, or weaken a `mandatory` element, whether or not this is documented.
- **TA-3.** Tailoring MUST NOT grant authority that the profile does not define.
- **TA-4.** If an excluded element is used elsewhere, for example as a required product of a decision point, the same tailoring record MUST resolve that use.
- **TA-5.** The profile MUST name the role that approves tailoring. This role has a seat in the decision point for new configurations. Tailoring takes effect only through a new configuration (CF-5).
- **TA-6.** An `ApplicabilityDetermination` records, for one definition with an applicability condition, whether it applies to the project, with the inputs and the reason. Leaving out an applicable element is tailoring and not a determination.
- **TA-7.** An activity execution exists only for an applicable activity. If a decision point does not apply, no evaluation is opened. "Not applicable" is not a decision outcome.

### 4.8 Records

**Principals, roles, and independence**

- **PR-1.** Wherever a principal is named, the entry contains its identifier, its kind (`human`, `service`, or `agent`), and for a service or agent the accountable person or organization. A human is accountable for their own actions. For an agent, it also contains the model and version at the time of the action, or states that the version is not known. *Principal* means the same as *actor* in the repository's contribution rules.
- **PR-2.** A `RoleAssignment` links one principal to one role definition version, with its scope, validity period, and basis of authority. A change creates a new configuration revision.
- **PR-3.** Activity executions, tasks, product revisions, reviews, verifications, acceptances, votes, and decisions name the role assignment under which the principal acted. If no role was required, the record says so.
- **PR-4.** A service or agent principal MUST NOT vote, open or finalize an evaluation, accept a product, or approve tailoring, unless the profile permits it for that exact function and names an accountable human.
- **PR-5.** An `IndependenceConstraint` names two duties, the required separation, and the role that may approve an exception. The separation is one of: different principals, different accountable persons, or different organizations.
- **PR-6.** Two principals with the same accountable person are not independent of each other. This includes two agents operated by one person, and a person and their own agent.
- **PR-7.** Process roles, technical permissions, and repository contribution capacities are different things. None of them creates another. Contribution capacities are not part of the metamodel.

**Products**

- **PD-1.** Product identity, revisions, states, replacement, and acceptance follow [Products](../process/products.md#product-instances-and-revisions). State, evidence, acceptance, and use at a decision point always belong to one exact `ProductRevision`.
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
- **EV-7.** Review records follow [Review records](../process/decision-points.md#review-records). A review recommendation is neither acceptance nor approval.

**Decision points**

- **DP-1.** A `DecisionPointDefinition` contains its conditions, the required state of each required product definition, the role seats, and the voting rule. It names definitions and never project records.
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

### 4.9 Relationships and cardinalities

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
| Decision-point definition | requires | Product definition with state, evidence type, or other condition | 1..* | 0..* |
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
| Review record | assesses | Exact subject revision | 1 | 0..* |
| Evidence record | supports | Exact subject | 1..* | 0..* |
| Acceptance record | concerns | Product revision | 1 | 0..* |
| Decision-point evaluation | instantiates | Decision-point definition version | 1 | 0..* |
| Decision-point evaluation | assesses | Product revision, project configuration, or evidence record | 1..* | 0..* |
| Vote | belongs to | Decision-point evaluation | 1 | 0..* |
| Decision record | concludes | Decision-point evaluation | 1 | 0..1 |
| M0 record | pins | Project configuration | 1 | 0..* |

- **RL-1.** Where a profile allows fewer or more than stated here, it may only narrow a range.

*Note:* The bootstrap activities do not yet have a responsible role. Until Issue #13 or a responsibility matrix assigns one, the bootstrap profile does not meet the row "responsible role". This proposal does not assign it.

### 4.10 Terms

These entries are added to the glossary. Entries for "process definition", "profile composition", and "tailoring" are adapted to sections 4.6 and 4.7.

| Term | Meaning |
|---|---|
| Review | The assessment of one exact revision by one reviewer. It gives a recommendation. |
| Verification | The execution of defined checks against criteria, with a result |
| Acceptance | The formal decision of an authorized role that one exact product revision meets its acceptance criteria |
| Approval | A finalized decision record with the outcome `approved` at a decision point |
| Project configuration | The immutable record of all rules that apply to a project |
| Product baseline | A controlled set of exact product revisions |
| Evaluation | One cycle of a decision point, from opening to finalization or cancellation |
| Principal | A human, service, or agent that acts in a project |

## 5. Examples

The examples are informative. They use assumed values where the bootstrap profile has not decided something. They do not decide it.

### 5.1 One bootstrap activity with a failed verification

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

**What this settles:** `operational-approval` is a decision record and the result of the evaluation. It is not one of the required products, so there is no circular requirement. The documents on `master` already say this, but `products.md` still lists it as a product type (section 8).

### 5.2 One test for two engineering domains

The root README has the requirement "Housing must provide IP65 protection". It is linked to a mechanical CAD model and an electronics interface drawing.

- The CAD model and the drawing are two product instances. Each has an exact revision with a `satisfies` link to the requirement.
- The tested prototype is a third product. `built-from` links connect it to both revisions (PD-4).
- One water-ingress test creates one evidence record. Its subject is the prototype.
- One verification record assesses the prototype against the IP65 criterion, with the result `passed`.
- This result does not verify the CAD model or the drawing by itself. If the profile accepts a prototype test as evidence for a design, a verification record names both design revisions as subjects, uses the test evidence, and gives a result for each.
- The decision point "design baseline approved" requires both design revisions to be `verified`. If one is changed later, its new revision starts without verification (PD-2).

## 6. Disposition of findings

"Answered" means that rules exist in this proposal. A finding is closed only after re-review of the changed document.

### 6.1 The 24 Major findings

| Finding | Subject | Answered by |
|---|---|---|
| `M-01` | No entity for the resolved baseline | CF-2 to CF-4, and the configuration transitions in section 4.4 |
| `M-02` | Acceptance and review records not defined | LV-3, PD-1, EV-7, and section 4.10 |
| `M-03` | Decision-point instance not defined | DP-1, DP-2, DP-5, LC-11 |
| `M-04` | Executions and tasks not linked to role assignments | PR-3 and section 4.9 |
| `M-05` | Three profile layers claimed as existing, and precedence missing | CO-1, CO-5, CO-8. The source is Issue #22, and it is named as a proposal. |
| `M-06` | Task identity not repeatable | ID-10, ID-11 |
| `M-07` | Bootstrap example differs from existing documents | Section 5.1, CF-1, CO-1, and section 8 |
| `MAJOR-1` | Normative rules deferred | Section 4. What remains open is listed in section 7. |
| `MAJOR-2` | No lifecycle transitions | LC-1 to LC-12 |
| `MAJOR-3` | No model for conditions and applicability | CR-1 to CR-7, TA-6 |
| `MAJOR-4` | No rules for composition conflicts | CO-2 to CO-8 |
| `MAJOR-5` | Acceptance has no entity | LV-3, PD-1, PD-5 |
| `MAJOR-6` | External references too weak | XR-1 to XR-6 |
| `CLA-01` | Lifecycles and criteria have no definition | LC-2, CR-1, CR-2 |
| `CLA-02` | Lifecycles unspecified and inconsistent | LC-1 to LC-12, and section 6.2 |
| `CLA-03` | Source editions cannot be pinned | XR-1, XR-2, XR-4, CF-2, TR-1 |
| `CLA-04` | Baseline is not an entity, and records are not bound to it | CF-2 to CF-9 |
| `CLA-05` | Product instance and version mixed | LV-3, PD-1, PD-2, PD-4 |
| `CLA-06` | Acceptance, approval, and review not modelled | LV-3, PD-1, EV-7, DP-3, and section 4.10 |
| `CLA-07` | Identity and compatibility deferred and contradictory | ID-1 to ID-11 |
| `CLA-08` | Tailoring rules open and contradictory | CO-2 to CO-7, TA-1 to TA-5 |
| `CLA-09` | Cardinalities incomplete | Section 4.9, PD-3, EV-3, DP-4, TA-1, and section 5.2 |
| `CLA-10` | Principals not specified | PR-1 to PR-6, and CF-10 and CF-11 for the first authority |
| `CLA-11` | Bootstrap example hides a circular requirement | DP-5 and section 5.1 |

### 6.2 Where this proposal departs from a reviewer's suggestion

- **`CLA-02`** asks for separate product dimensions for work, verification, acceptance, and disposition. Issue #83 decided on one state for each revision, and that decision passed review. The case behind the finding can still be expressed: if an accepted revision later fails verification, it stays `accepted`, a `failed` verification record exists, and its evidence is stale. A decision point that also requires valid evidence is then `not-determined`. A profile that wants this protection MUST require the evidence and not only the state `accepted`.
- **`CLA-02`** also refers to a "finished state" in `decision-points.md`. That wording is no longer on `master`. Required states now use the product states.
- **`MAJOR-5`** asks for revocation of an acceptance. There is no outcome `revoked`. PD-5 ends the effect through the state of the revision.
- **`CLA-09`** suggests a defined project-level decision point for the pending state. DP-4 derives it from the evaluations.

### 6.3 Minor findings and nits

| Finding | Answered by |
|---|---|
| `CLA-12`, `m-05` | EV-1 to EV-6 |
| `CLA-13` | TA-6, TA-7 |
| `CLA-14` | LV-5, DP-1, TR-4 |
| `CLA-15` | PR-7 |
| `CLA-16` | Section 6.4 |
| `CLA-17` | CO-1 |
| `CLA-18` | XR-3 |
| `CLA-19` | Rule identifiers in section 4. Section 7 names the affected rules. |
| `CLA-20` | CO-1 and section 2 link the issues. The document has to do the same. |
| `CLA-21`, `m-11` | PR-1 and section 4.10 |
| `m-01` | EV-2 |
| `m-02` | LC-5 |
| `m-03` | CR-7, EV-3 |
| `m-04` | PR-5 |
| `m-06` | LC-4, LC-6, ID-2, ID-3 |
| `m-07` | CO-3, TA-1, TA-5 |
| `m-08`, `m-09` | Section 8 |
| `m-10` | TR-3 |
| `m-12` | CO-7 |
| `m-13` | LV-7 |
| `N-01` | TR-2 |

### 6.4 Concepts compared with the existing documents

| Concept | Change | Reason | Document to update later |
|---|---|---|---|
| Activity execution | Already added through Issue #83 | Separates the plan from each occurrence | Root README, domain model and task example |
| Blocking tasks of a decision point | Kept as the condition "activity completed" | The listed identifiers are activities | Root README, decision-point example |
| `blocking` attribute of a task | Dropped | The decision point states what it needs | Root README, task example |
| Project `strategy` | Kept as a context attribute without rules of its own | The model has no phases or iterations | None |
| Iterations | Expressed by repeatable activities with an occurrence key | No separate concept is needed yet | None |
| Process definition as a package | Dropped | See D5 | `metamodel.md` |
| Order of the bootstrap flow | The installer approves the first configuration before the six tasks are created | See CF-3 and CF-10 | Root README, bootstrap flow |
| Baseline | Divided into project configuration and product baseline | See D2 | Root README, domain model |
| `operational-approval` as a product type | Changed to a decision record | It is the result of the decision | `products.md`, catalogue |
| `DecisionApproval` in the candidate | Renamed to `DecisionRecord` | Same name as in Issue #83 | `metamodel.md` |

### 6.5 Findings of the review of v2

| Finding | Correction |
|---|---|
| Ambiguous result of a conflict with a mandatory rule | CO-5 and CO-7: composition fails, without exception |
| Open decisions that Issue #13 would inherit: relationship vocabulary | LV-8, D1 |
| Open decisions that Issue #13 would inherit: first authority | CF-10, CF-11, D10 |
| Open decisions that Issue #13 would inherit: identifier and condition syntax | ID-12 moves them to Issues #13 and #14 |
| D1 differs from Issue #93 without a normative mapping | LV-8. The text of Issue #93 v7 is not changed by this proposal. |

The review also listed question 4 of v2, the release authority for definitions, as open. This proposal does not name that authority. It moves the decision to Issue #13 (section 7.1), because a project can use only `active` definition versions (LC-7).

### 6.6 Findings of the review of v3

| Finding | Correction |
|---|---|
| The installer can grant themselves authority without a safeguard | CF-10 states the trust boundary and limits: once per installation, one revision, no tailoring, no exception, and no constraint made impossible or waived. One-person installation stays possible (D10). |
| No clear approval route for the first configuration of another project | CF-11: a decision record of the system project, with roles from M1a and principals from M1b |
| The bootstrap order in the root README conflicts with CF-3 | CF-3 keeps its rule and states that tasks are created after activation. The root README has to change (sections 6.4 and 8). |

### 6.7 Findings of the review of v4

| Finding | Correction |
|---|---|
| Concurrent starts can create competing first configurations | CF-13: activation is atomic and at most one attempt succeeds. Rejected attempts are recorded. CF-12 allows one system project. |
| No observable marker distinguishes a restore or reinstall from a new installation | CF-12: a persistent, integrity-protected installation record. A missing or contradictory record blocks activation. Its limit is stated in the note after CF-13. |
| Approval and activation of another project's first configuration are not atomic | CF-13 applies to every activation, including CF-11 |

A check by the author for the same kind of gap also led to ID-13. Without it, the replacement of a cancelled execution (LC-8, CF-7) would have had the same identity as its predecessor.

## 7. Open questions

| No. | Question | Affected rules | Needed for |
|---|---|---|---|
| 1 | Which edition of the MOF specification does M3 refer to, and is the part called EMOF sufficient? | LV-1 | Before the first M3 release |
| 2 | Are phases needed as a concept of their own? | ID-11, CF-1 | Later profiles |
| 3 | Is the default in PR-4 for agents and services right for Déesse? | PR-4 | Owner decision, before acceptance |
| 4 | Who formally accepts the metamodel, and at which decision point? | None | Before acceptance (recorded in Issue #12) |

### 7.1 Moved to other issues

| Decision | Moved to | Condition |
|---|---|---|
| Written syntax of identifiers, references, and conditions | Issues #13 and #14 | ID-12 |
| Release authority for definitions that Déesse publishes | Issue #13 | Decided before the first profile version becomes `active` |

The open decisions in section 12 of the candidate are handled as follows: 1, 2, 4 to 9, 11, 12, and 14 to 17 are decided by section 4. Decision 3 is decided except for the syntax, which ID-12 moves to Issue #13. Decision 10 is decided for references only. Decision 13 is decided by PR-7: authorization belongs in a separate security model. Decision 18 remains a question for every review.

## 8. Implementation after review and authorization

The later change may edit only `docs/process/metamodel.md` on the PR #52 branch, and the entry for that file in `docs/process/README.md`. Before that, the branch needs the current `master`. The bootstrap profile (Issue #13) has to define the decision points of CF-5 and CF-11. How the installation record and atomic activation are built belongs to later implementation work. When the metamodel is accepted, Issues #13 and #14 take over the items in section 7.1.

| Part of the candidate | Change |
|---|---|
| Status banner, §1, §13, §14 | Keep. Link Issues #22 and #30 where their direction is used. Remove contribution capacities from §1. |
| §2 Terminology | Apply section 4.10 |
| §3 Conceptual layers | Replace with section 4.1 |
| §4 Candidate entities | Replace with sections 4.3, 4.5, 4.7, and 4.8 |
| §5 Relationships | Replace with section 4.9 |
| §6 Lifecycle | Replace with section 4.4 |
| §7 Identity and versions | Replace with section 4.2 |
| §8 Composition and tailoring | Replace with sections 4.6 and 4.7 |
| §9 and §10 | Keep only text that explains the rules, and refer to the rules |
| §11 Bootstrap example | Replace with section 5 |
| §12 Open decisions | Replace with section 7 |
| New section | Name the three gaps recorded in Issue #12: no activity for process-model development, no acceptance authority, and no such product type in the catalogue. Do not fill them. |
| New section | State that the relationship to V-Modell XT is tailoring in this repository and not part of the metamodel |

These follow-ups are outside that scope and need their own change: the root README and the product catalogue as listed in section 6.4, and a note in `activities.md` that refers to the execution and task states in section 4.4.

Before implementation, three things are needed:

1. A reviewer who is not operated or directed by Heiko Jakob reviews this exact revision and passes it.
2. Heiko Jakob authorizes the implementation of this exact revision.
3. The change stays within the scope above.

None of this accepts Issue #12 or PR #52.

## 9. Verification

Checks for this proposal:

- The commit changes only this file under `docs/governance/`.
- The offline link and anchor check passes.
- Every rule identifier is used once, and every rule named in section 6 or 7 exists.
- All 24 Major findings are listed in section 6.1.

Checks for the later implementation:

- Every rule in section 4 is in `metamodel.md`, and a table shows where.
- No rule contradicts the four process documents changed by PR #95.
- "Baseline" is used only for product baselines and the platform baseline.
- Each Major finding is reviewed again against the new revision.

These are inspections of documents. No executable model or validator exists.

## 10. Participation record

| Actor | Contribution capacity | Scope | Participation |
|---|---|---|---|
| Claude Opus 5.6 (Anthropic; operated by Heiko Jakob) | Developer | Proposal v2. No process document or pull request was changed by it. | Actually performed 2027-01-01 |
| GitHub Copilot, Auto mode (model version not exposed; operated by Maximilian Gerhard Jakob) | Reviewer | [Review of proposal v2](https://github.com/heiko-jakob/deesse/issues/12#issuecomment-8280733194): `CHANGES REQUESTED` | Actually performed 2027-01-01 |
| Claude Sonnet 5.6 (Anthropic; operated by Heiko Jakob) | Developer | Proposal v3. No process document was changed by it. | Actually performed 2027-01-01 |
| GitHub Copilot, Auto mode (model version not exposed; operated by Maximilian Gerhard Jakob) | Reviewer | [Review of proposal v3](https://github.com/heiko-jakob/deesse/issues/12#issuecomment-8280947289): `CHANGES REQUESTED` | Actually performed 2027-01-01 |
| Claude Sonnet 5.6 (Anthropic; operated by Heiko Jakob) | Developer | Proposal v4. No process document was changed by it. | Actually performed 2027-01-01 |
| GitHub Copilot, Auto mode (model version not exposed; operated by Maximilian Gerhard Jakob) | Reviewer | [Review of proposal v4](https://github.com/heiko-jakob/deesse/issues/12#issuecomment-8281226976): `CHANGES REQUESTED` | Actually performed 2027-01-01 |
| Claude Sonnet 5.6 (Anthropic; operated by Heiko Jakob) | Developer | Proposal v5. No process document was changed by it. | Actually performed 2027-01-01 |

Findings `CLA-01` to `CLA-21` were written by Claude Opus 5.6, which also wrote proposals v1 and v2, and was operated by Heiko Jakob. The author's view that they are answered is therefore not independent. A review by any tool that Heiko Jakob operates is second-opinion evidence and does not meet the independent-review requirement.
