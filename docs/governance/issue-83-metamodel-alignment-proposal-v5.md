# Issue #83: Metamodel alignment proposal v5

- **Work item:** [Issue #83](https://github.com/heiko-jakob/deesse/issues/83), consolidated from [Issue #72](https://github.com/heiko-jakob/deesse/issues/72) items 5–8; candidate input to [Issue #12](https://github.com/heiko-jakob/deesse/issues/12) / [draft PR #52](https://github.com/heiko-jakob/deesse/pull/52).
- **Proposal revision:** 5.
- **Supersedes for current consideration:** Proposal v4, commit `1444aaa7fab070ca444ace7c915c3fb8e685bce8c40a5ff7e812658aadc1e4a9`, blob `306be968da1656e189fa19cf0407c6b6955c7171af1415205bd4b20c49699332`.
- **Preservation:** Proposals v1 to v4 remain unchanged as historical evidence. This file does not replace or rewrite them.
- **Status:** Proposed candidate design; preparation artifact only. Not an accepted metamodel, not implementation, and not implementation authorization.
- **Risk:** High-risk, confirmed by the earlier reviews. Independent review of this exact immutable v5 revision is required.
- **Direction:** On 2027-01-01 Heiko Jakob confirmed a MOF-style M3 foundation. That is a direction for the design, not a review or an authorization.

### Changes from v4

Two second-opinion reviews of v4 ([first](https://github.com/heiko-jakob/deesse/issues/83#issuecomment-8277731782), [second](https://github.com/heiko-jakob/deesse/issues/83#issuecomment-8277861305)) considered both v3 Major findings resolved and raised three Minor points. Neither is an independent review.

| v4 finding | Change in v5 |
|---|---|
| `V4-MINOR-1`, also in the first review: no authority for opening a cycle, and no fixed rule for choosing a voter | §6.3 requires a named `opening_authority` and a deterministic selection rule. The opener no longer chooses freely. |
| `V4-MINOR-2`: outcomes of an AcceptanceRecord and the effect of a refusal | §4.5 defines `accepted` and `refused` and what each permits. |
| First review: condition for naming another current revision after a withdrawal | §4.4 states the condition and the effect on open evaluations. |
| `V4-GATE-1`: no independent review yet | Cannot be resolved by a text change. It remains open. |

### Changes from v3 (made in v4)

| v3 finding | Change |
|---|---|
| `V3-MAJOR-1`: transition table contradicts the text, and older revisions have no lawful exit | §§4.1–4.4 separate the creation of a revision from state transitions, define a current-revision pointer and a replacement event, and add the missing transitions to `superseded` and `withdrawn`. Also resolves Muse `MINOR-2`. |
| `V3-MAJOR-2`: votes are indeterminate when a role seat has several assignees | §§6.1, 6.3, and 6.4 designate exactly one voter per seat at open, and define what happens to votes by others and the order of vote events. |
| `V3-MINOR-1`: documents cannot supply executable evidence | §8.2 requires documentary inspection and says so. |
| `V3-MINOR-2` and Muse `MINOR-3`: cancellation authority, stale evidence, voter and finalizer overlap | §§5, 6.4, and 6.5 |
| `V3-MINOR-3`: level notation, role assignments, composition, baseline wording | §§2.1 and 2.4 |
| `V3-MINOR-4`: reviewer independence for `verified` | §5 |
| `V3-MINOR-5`: closure path for #83 | §9.1 |
| `V3-MINOR-6`, Muse `MINOR-1`, and Muse `NIT-1`: theme numbering and check results | §§11 and 12.1 |
| `V3-NIT-1`: escaped backticks and wording | Corrected throughout |

One change goes beyond the v3 findings: product acceptance now has its own `AcceptanceRecord` (§4.5). In v3 it was a DecisionRecord, which blurred product acceptance and decision-point approval. Reviewers should assess this addition specifically.

## 1. Purpose, scope, and authority boundary

This revision resolves the consolidated blocking themes from the v2 and v3 second-opinion reviews by specifying normative rules, cardinalities, guards, state transitions, authority boundaries, and verification criteria. The words **MUST**, **MUST NOT**, **REQUIRED**, **SHALL**, and **SHALL NOT** are normative.

The candidate decisions cover:

1. MOF-inspired conceptual layering and immutable cross-layer identity/version pinning.
2. Activity definition, execution, and task cardinalities.
3. Product-instance/revision identity and the complete canonical state-transition model.
4. Evidence requirements for `verified`.
5. Multi-approver voting, electorate viability, and finalization.
6. A first-class, immutable, traceable `ReviewRecord` model.

### 1.1 In scope

The proposed implementation scope, only after the Gate conditions below are met, is limited to these four existing design-stage process documents:

1. `docs/process/README.md`
2. `docs/process/activities.md`
3. `docs/process/products.md`
4. `docs/process/decision-points.md`

The implementation must align those documents with the candidate semantics in this proposal, without asserting runtime implementation.

### 1.2 Out of scope

This proposal does not authorize or specify:

- Any edit to `docs/process/*` before independent review and separate explicit implementation authorization.
- Any edit, retargeting, approval, merge, or other change to [draft PR #52](https://github.com/heiko-jakob/deesse/pull/52) or its `docs/process/metamodel.md` candidate.
- Any edit to the body, labels, state, or metadata of Issue #83, Issue #12, or PR #52.
- A formal acceptance authority, process-model development activity, process-role assignment, or decision route that the current process model has not established.
- A serialization format, schema language, persistence model, runtime, engine behavior, executable state machine, or technical authorization enforcement.
- Implementation of a Déesse product, profile, validator, engine, or service.

The proposal remains standards-independent: standards, regulations, methodologies, and engineering frameworks contribute composable, versioned declarative definitions. They MUST NOT introduce hardcoded workflow logic into the Déesse engine. This preserves the architectural invariant recorded in [ADR-0012 / Issue #30](https://github.com/heiko-jakob/deesse/issues/30).

## 2. Normative conceptual layers and pinned identity tuple

### 2.1 Layer definitions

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

### 2.2 M3 reflexivity and representation neutrality

M3 is reflexive in the conceptual sense that the M3 modeling vocabulary is defined using the same minimal modeling concepts whose meaning it establishes. This reflexivity terminates the conceptual meta-tower: there is no M4 dependency. It does not require a separate self-hosting executable, a particular metamodeling product, or any particular serialization.

The M3 release MUST have an immutable identifier, version, and content identity. Its release declaration MUST state compatibility rules and whether a later M3 release is compatible with a given earlier release. A compatibility claim MUST be explicit and versioned; it MUST NOT be inferred from a version number or file-format compatibility.

M2 MUST declare and pin one exact M3 release. M1a MUST declare and pin one exact M2 release. M1b MUST pin one exact M1a release and retain the M2 and M3 identities inherited through that profile. M0 MUST pin the complete tuple defined below. JSON Schema, YAML, XMI, EMF, or another technology MAY be used as a representation by a future, separately decided design, but none is normative here and none is equivalent to M3 semantics merely by being used to serialize a model.

### 2.3 Required pinned tuple

Every M0 record MUST carry or unambiguously inherit an immutable `MetamodelPin` tuple containing all of the following:

`(m3_release_id, m3_content_digest, m2_release_id, m2_content_digest, m1a_profile_id, m1a_release_id, m1a_content_digest, m1b_project_id, m1b_configuration_revision_id, m1b_content_digest)`

Each identifier and digest MUST resolve to one immutable artifact. A mutable alias such as `latest`, a branch name, a tag that can be moved, or a project name alone is insufficient. The tuple MUST be captured when the M0 record is created and MUST NOT be silently changed later. A record requiring a different tuple MUST be newly created and linked to its predecessor; historical records remain interpretable under their original tuple.

M2 metaclasses and M2 constraints MUST NOT contain direct references to M0 records or M0 runtime identifiers. M2 defines types and semantics; M0 instantiates them. M1a/M1b may define or configure M0 creation constraints, but may not redefine M2 semantics.

### 2.4 Classes, elements, and level placement

Names such as `ActivityDefinition`, `ActivityExecution`, `Task`, `ProductRevision`, `RoleAssignment`, `ReviewRecord`, and `DecisionRecord` denote M2 metaclasses. Where this proposal calls one of them "an M1a definition" or "an M0 record", it means an element of that metaclass that exists at the stated level.

A `RoleAssignment` is an M1b element. Granting, changing, or revoking an assignment creates a new M1b configuration revision. An M0 record keeps the revision it pinned. A check of whether authority is *still* valid MUST use the M1b configuration revision that is effective at the time of the check, and MUST record that revision.

## 3. ActivityDefinition, ActivityExecution, and Task cardinalities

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

## 4. Product identity, revisions, states, and transitions

### 4.1 Product instance, product revision, and creation of revisions

A `ProductInstance` is the project-scoped identity/lineage for one product obligation. It has one or more `ProductRevision` records. Lifecycle state applies to one specific ProductRevision, never to the lineage.

Creating a revision is an event on the ProductInstance. It is not a state transition of an existing revision:

| Creation event | Initial state of the new revision | Effect on existing revisions |
|---|---|---|
| Initial creation: the obligation is scheduled | `planned` | None exist |
| Rework: a change to a `produced`, `verified`, `accepted`, or `baselined` revision is needed | `in-progress` | None. Every existing revision keeps its state. |

A rework event MUST record the actor, time, reason, and source revision. At most one revision of a ProductInstance may be `planned` or `in-progress` at a time. If rework is caused by a defect, the defect MUST be recorded against the source revision and the validity of that revision's evidence MUST be reassessed (§5).

A revision's content and identifier MUST be immutable once it is `produced`. Immutability applies to content, not to lifecycle metadata, which may advance only through §4.3.

### 4.2 Canonical states and eligibility

The canonical M2 state vocabulary is:

- `planned`: a revision is scheduled; production has not started.
- `in-progress`: work on the revision is active.
- `produced`: the producer has submitted a specific immutable revision for assessment.
- `verified`: all M1b-declared required review and verification evidence for that exact revision has passed and is recorded.
- `accepted`: a separately required, authorized product acceptance has been recorded for that exact revision.
- `baselined`: the exact revision has been included in a controlled product baseline.
- `superseded`: the revision has been replaced by a later revision; it remains retained and traceable.
- `withdrawn`: the revision has been cancelled or declared non-applicable through an authorized, recorded decision; it remains retained and traceable.

`rejected` is not a ProductRevision state. Rejection is an outcome of a ReviewRecord, VerificationRecord, AcceptanceRecord, or DecisionRecord.

Eligibility MUST be evaluated with these predicates and not with an assumed ordering of states:

| A prerequisite requires | It is satisfied by the current revision if its state is |
|---|---|
| `produced` | `produced`, `verified`, `accepted`, or `baselined` |
| `verified` | `verified`, `accepted`, or `baselined`, with evidence that is still valid for the evaluated baseline |
| `accepted` | `accepted`, or `baselined` with an AcceptanceRecord with outcome `accepted` for that exact revision |
| `baselined` | `baselined` |

Only the **current revision** (§4.4) can satisfy a prerequisite.

### 4.3 Complete transition table

Only the transitions below are permitted. An unlisted transition is invalid. Every transition MUST record the actor and authority, time, revision, source and target state, and guard evidence.

| From | To | Guard and required record |
|---|---|---|
| `planned` | `in-progress` | Work is authorized to start under the pinned M1b configuration. |
| `in-progress` | `produced` | The producer submits an immutable revision with required provenance and declared assessment scope. |
| `produced` | `verified` | Every evidence requirement declared under §5 is met for this exact revision. |
| `verified` | `accepted` | M1b requires separate acceptance, and an authorized AcceptanceRecord with outcome `accepted` exists for this exact revision. |
| `verified` | `baselined` | M1b explicitly declares that separate acceptance is not required, and controlled baseline inclusion is recorded. |
| `accepted` | `baselined` | Controlled baseline inclusion of this exact revision is recorded. |
| `produced`, `verified`, `accepted` | `superseded` | A replacement event (§4.4) takes effect. |
| `baselined` | `superseded` | A replacement event takes effect together with a recorded baseline change that names the successor. |
| `planned`, `in-progress`, `produced`, `verified`, `accepted` | `withdrawn` | An authorized tailoring/change decision records cancellation or non-applicability and the rationale. |
| `baselined` | `withdrawn` | An authorized baseline-change decision removes the revision from the baseline and records the rationale. |

`superseded` and `withdrawn` are terminal. There is no transition back to `in-progress`, because rework creates a new revision (§4.1). A `planned` or `in-progress` revision cannot be superseded, because §4.1 permits no later revision while it is open. It is completed or withdrawn.

### 4.4 Current revision and replacement

Each ProductInstance has at most one **current revision**, recorded as an explicit pointer. The pointer MUST NOT be inferred from timestamps, version numbers, or the latest file.

- The first revision becomes current when it is created.
- A revision created by rework is not current until a replacement event takes effect.
- A **replacement event** makes a later revision current. It requires that the later revision satisfies the §4.2 predicate for the state of the current revision. For example, a `verified` revision can be replaced only by one that satisfies `verified`. A `baselined` revision can be replaced only by one that becomes `baselined` in the same recorded baseline change.
- The event atomically moves the pointer and changes every earlier non-terminal revision of that ProductInstance to `superseded`. If any part cannot be recorded, none of it takes effect.
- Until then the earlier revision remains current and keeps its state. It is not silently demoted while a successor is being authored.
- If a successor is withdrawn, the pointer does not move.
- If the current revision is withdrawn and another non-terminal revision exists, the withdrawal decision MUST either name that revision as current or withdraw it as well. The named revision MUST be non-terminal and keeps its actual state, which may be lower than that of the withdrawn revision. It satisfies only the prerequisites that its own state satisfies under §4.2. Any open evaluation that relied on the withdrawn revision becomes `not-evaluable` and must be cancelled or evaluated in a new cycle. If none remains, the ProductInstance has no current revision and cannot satisfy any prerequisite. Resuming the obligation requires an authorized decision and a new revision created as `planned`, which becomes current.

**Example.** Revision 1 is `accepted` and current. Rework creates revision 2 as `in-progress`. Revision 2 becomes `verified`, but acceptance is refused, so revision 3 is created and reaches `accepted`. Until then, revision 1 is current. The replacement event makes revision 3 current and supersedes revisions 1 and 2.

### 4.5 Acceptance record

An `AcceptanceRecord` is an M2 metaclass whose M0 records capture the formal acceptance or refusal of one exact ProductRevision. It MUST identify the revision, criteria and their version, supporting evidence, principal and role assignment, authority basis, outcome, rationale, and time. It is distinct from a ReviewRecord, a VerificationRecord, and a DecisionRecord.

The outcome is exactly one of:

- `accepted`: permits the transition `verified` to `accepted`.
- `refused`: permits no transition. The revision stays `verified`, and the record MUST state the unmet criteria or other reason.

Both outcomes can be recorded only for a revision that is `verified`. A refusal does not create a rework revision by itself. The responsible role decides whether to start rework (§4.1) or to withdraw the revision. A refused revision can later be accepted only through a new AcceptanceRecord that refers to the refusal and states what changed in the evidence, criteria, or circumstances. If its content must change, a new revision is required. AcceptanceRecords are never edited or deleted.

M1b MUST name the acceptance authority for every product type that requires separate acceptance. Without one, no revision of that type can become `accepted`. This proposal does not name or create such an authority for Déesse itself (§9).

## 5. Verified-state evidence requirements

A ProductRevision MUST NOT enter `verified` unless its pinned M1b configuration declares the required evidence types for that product type and revision context.

For each product type, the M1b configuration MUST declare a non-empty set of required evidence types, with each type classified as one of:

- `review`: a passing ReviewRecord bound to the exact ProductRevision;
- `verification`: a passing VerificationRecord bound to the exact ProductRevision;
- `other-evidence`: a defined evidence type with an explicit acceptance predicate and exact subject binding.

The required set MUST contain at least one evidence type. An empty set, absent declaration, unresolved type, or rule that can be satisfied by “no evidence required” is invalid for a product type that can reach `verified`. A profile that does not require verification for a product MUST define a different permitted lifecycle path and MUST NOT label the product `verified` by vacuity.

Every required evidence item MUST be present, attributable, current, integrity-verifiable, and bound to the exact product revision and pinned metamodel tuple. All required evidence predicates MUST pass. An optional evidence item cannot substitute for a missing required item. A review of one revision or verification of another cannot be combined to satisfy a single revision's requirement.

For each `review` requirement, M1b MUST also declare the minimum independence classification (`independent`, `second-opinion`, or `self-review`) and the finding severities that must be closed or formally dispositioned. A profile MAY allow a non-independent review for a product type, but it MUST say so explicitly, and the result MUST NOT be described as independently reviewed. Only a ReviewRecord with outcome `passed` satisfies a `review` requirement.

Evidence is **stale** if at least one of the following holds:

- It is bound to a different product revision or to a pinned tuple that is not valid for the evaluated baseline.
- A later assessment of the same subject and criteria has failed, or has invalidated it.
- A validity period declared in M1b has expired.
- A recorded defect invalidates its result.

A ReviewRecord is assessment evidence, not a VerificationRecord; a VerificationRecord is not a ReviewRecord. M1b MUST explicitly state which of these evidence types is required. “Review(s) and/or verification(s)” without a declared, non-empty requirement set is not a valid rule.

## 6. Multi-approver decision semantics

### 6.1 Ballot unit and vote uniqueness

The ballot unit is one required role seat in the electorate snapshot. Each distinct role identifier in `required_approvals` creates exactly one role seat and therefore exactly one counted ballot. Multiple principals assigned to the same role are alternative eligible voters for that one role seat; they do not create multiple votes.

Each role seat has exactly one **designated voter** for the cycle, selected when the cycle opens (§6.3). Only the designated voter can cast the vote of that seat: `approve`, `reject`, or `abstain`.

- A seat has at most one effective vote. Until finalization, the designated voter may replace it with an explicit vote event that refers to the earlier one.
- A vote attempt by any other principal, including another assignee of the same role, has no effect on the count. It MUST be rejected and the attempt retained in the history.
- Another assignee who objects can record a finding or comment. It is not a vote or a veto, but the finalizer MUST address it in the rationale.
- All vote events of a cycle form one append-only sequence with unique, increasing sequence numbers. The effective vote of a seat is its valid vote event with the highest number. Timestamps do not decide the order. Finalization takes the next number, and later vote events are invalid.
- A designated voter's authority MUST be valid both when voting and at finalization.

### 6.2 Rule evaluation and abstention denominator

The M1b decision-point configuration MUST select exactly one rule:

- `all`: every role seat in the electorate snapshot must have an effective `approve` vote.
- `any`: at least one role seat must have an effective `approve` vote.
- `quorum`: at least `quorum_count` distinct role seats must have effective `approve` votes.

The default, where a profile explicitly permits a default, is `all`. A missing or invalid rule is a configuration error, not an implicit approval.

For `quorum`, the denominator is the number of role seats in the immutable electorate snapshot, not the number of voters who have voted, not the number of non-abstaining voters, and not the number of currently active principals. `quorum_count` MUST be an integer with `1 <= quorum_count <= electorate_role_count`. Abstentions do not count as approvals and do not reduce the denominator. Under `all`, any abstention prevents approval. Under `any` and `quorum`, abstention neither approves nor rejects; it can leave the cycle pending if the threshold is not reached.

### 6.3 Duplicate principals and quorum reachability at open

The M1b configuration MUST explicitly select whether distinct principals are required across role seats. If they are, one principal can be the designated voter of at most one seat and cannot vote for any other seat, even one whose role is also assigned to that principal. If they are not, one principal may be designated for several seats and votes separately for each.

M1b MUST name an `opening_authority` role for each decision-point definition. Only a principal with a currently valid assignment to that role may open a cycle, and the authority basis MUST be recorded. M1b MUST state whether the opener may also be a designated voter or the finalizer. Where overlap is allowed, the DecisionRecord MUST disclose it.

The designated voter of each seat is determined as follows:

1. If M1b names a voter for the seat, that principal is designated, provided that the principal is eligible.
2. Otherwise, if exactly one eligible assignee exists, that principal is designated.
3. Otherwise, the selection rule declared in M1b decides. The rule MUST give the same single result for the same snapshot, for example a fixed order of assignees.

If M1b declares no selection rule and step 3 is needed, this is a configuration error and the cycle MUST NOT open. The opener records the result and MUST NOT choose a voter at discretion. If a voter named in M1b is not eligible, steps 2 and 3 do not apply and the seat is vacant.

Where distinct principals are required, the selection rule MUST be applied to all seats together and MUST produce a designation that passes the viability test below whenever one exists (a maximum matching). A seat whose only eligible assignees are designated for other seats is treated as vacant.

The designation MUST be recorded before the cycle opens and MUST NOT be changed afterwards. A seat without an eligible assignee is vacant. It remains in the electorate and in the quorum denominator.

At evaluation open, the system or the opener MUST validate electorate viability against the actual snapshotted role assignments and authority evidence. It MUST calculate whether the selected rule can be satisfied by the designated voters:

- For `all`, every role seat must have a designated voter.
- For `any`, at least one role seat must have a designated voter.
- For `quorum`, at least `quorum_count` role seats must have a designated voter.

If the designation does not pass, the evaluation MUST NOT open. It MUST be marked `invalid-electorate` with the failed roles/constraints recorded. The system MUST NOT lower the quorum, silently drop a role, count one principal twice, or treat an empty electorate as satisfied. This is a configuration/authority failure, not a rejection of the underlying proposal or product.

### 6.4 Snapshot, vacancy, delegation, revocation, and carry-over

Opening a cycle snapshots the required role seats, eligible principals, their role assignments, authority basis, designated voters, vacant seats, decision rule, quorum count, and the exact baseline/product/evidence revision being evaluated.

- **Vacancy:** Under `all`, a vacant seat at open fails the viability test. Under `any` and `quorum`, the cycle can open if enough designated voters remain.
- **Delegation:** A delegate is eligible only if a valid, explicit delegation record exists at open, identifies the delegating authority, delegate, role seat, scope, effective period, and permitted decision, and is included in the snapshot. Informal substitution is invalid.
- **Authority revoked before finalization:** A revoked, expired, or otherwise invalidated assignment/delegation cannot support a final vote. Its vote becomes ineffective for finalization, but the vote event and revocation evidence remain in history. The cycle MUST be paused and viability recalculated. If the threshold is still reachable, the cycle resumes with that seat vacant. If it is not, the cycle MUST be cancelled or remain blocked; it MUST NOT finalize. The voter of a seat is never replaced within a cycle.
- **Assignment changes after open:** New assignments do not silently enter the snapshot. The current cycle must be cancelled by an authorized actor and a new cycle opened if the electorate must change.
- **Cancellation authority:** M1b MUST name a `cancellation_authority` role for each decision-point definition. It may be the same role as `finalization_authority`, but this must be stated. "Authorized actor" in this section means a principal with a currently valid assignment to that role.
- **Carry-over:** Votes do not carry over to a new cycle by default. A profile MAY permit carry-over only if it explicitly specifies the same role seat, unchanged decision subject revision and pinned tuple, continuing authority of the same principal, and a verifiable prior vote; each carried vote must be revalidated and linked. No vote carries across a changed product revision, baseline, electorate, or decision rule.

A new cycle MUST reference the prior cycle and the cancellation/reopening rationale. Historical votes, assignments, delegations, and decisions MUST NOT be deleted or overwritten.

### 6.5 Rejection, veto, and finalization authority

The M1b configuration MUST explicitly declare rejection semantics. The default is `veto`: any effective `reject` vote blocks approval under `all`, `any`, and `quorum`. An override is permitted only where M1b explicitly names an override authority, its scope, the permitted override condition, and the required record. Without that declaration, rejection is a veto.

The evaluation result is not finalized merely because a mathematical threshold is reached. The pinned decision-point definition (M1a, as resolved in M1b) MUST name a `finalization_authority` role and the applicable authority basis. A finalization event MUST be performed by an identified principal whose active assignment/delegation to that role is valid at the time of finalization. The finalizer MUST record the exact electorate snapshot, effective votes, revocations, evidence, calculation, outcome, rationale, and authority basis in an immutable DecisionRecord.

M1b MUST explicitly state whether the finalizer may also be a designated voter in the same cycle. There is no default, and a missing statement is a configuration error. Where overlap is allowed, the DecisionRecord MUST disclose it. This permits a decision point with a single approving role, without hiding that one principal performed both functions.

The finalizer may finalize only one of these outcomes:

- `approved`: the configured threshold is met, no effective veto remains, all required prerequisites are evaluable, and the finalizer has valid authority.
- `rejected`: an effective veto applies or the authorized decision-maker records a rejection within the declared authority.
- `not-evaluable`: required evidence or authority is missing, stale (§5), invalid, or unverifiable. This is not an approval or rejection and MUST NOT be converted to one.

If no valid finalization authority is assigned, no DecisionRecord may be finalized. Reaching a numerical threshold alone MUST NOT create approval. Revocation after finalization does not rewrite the finalized DecisionRecord; it requires a new linked evaluation and DecisionRecord under the applicable authority.

## 7. ReviewRecord metaclass and immutable review evidence

### 7.1 Record unit and cardinality

A `ReviewRecord` is one reviewer's assessment of exactly one subject revision under one review scope and one pinned metamodel tuple. It MUST identify exactly one reviewer actor and exactly one reviewed subject revision. It MUST NOT combine multiple reviewers or multiple subject revisions in a single record.

Where several reviewers assess the same revision, each reviewer creates a separate ReviewRecord. Records MAY be linked by a common review-campaign identifier, but that grouping does not merge their identities, outcomes, independence assessments, or findings. A re-review of a corrected revision creates a new ReviewRecord linked to the prior record; it does not overwrite the earlier review.

### 7.2 Required attributes

Each ReviewRecord MUST include:

- Stable record identifier, creation timestamp, and immutable record/content identity.
- One reviewer actor identity; for an agent, the agent name and model/version plus the operating human/organization. The agent and operator MUST NOT be counted as two independent reviewers merely because both are named.
- Contribution capacity and/or applicable assigned role, plus qualification evidence where the profile requires it.
- One exact subject identity and immutable revision identity (for example, repository, path, Git blob/commit, or versioned product revision), and the complete pinned metamodel tuple.
- Review scope, criteria and exact criteria/profile revision, evidence examined, limitations, and areas not examined.
- Reviewer-specific operating relationship, conflict disclosures, and independence dimensions.
- Zero or more individually identified findings, each with severity, affected subject location, requirement/criterion, evidence, impact, expected resolution, disposition, disposition authority where applicable, and links to correction/re-review evidence.
- One explicit outcome and rationale, plus residual risks and conditions.

### 7.3 Independence dimensions and aggregation

Independence is assessed per reviewer and MUST NOT be stored only as a ReviewRecord-level label. Each ReviewRecord MUST separately record for its reviewer:

1. **Operating relationship:** who operates or directs the reviewer and for whom.
2. **Conflict status:** none disclosed, disclosed and assessed, or unresolved; include the conflict and disposition.
3. **Review independence classification:** `independent`, `second-opinion`, or `self-review`.
4. **Applicable independence/qualification standard:** exact profile or standard and mapped tier, if any.

A mapped standard tier MUST NOT upgrade a `second-opinion` or `self-review` classification to `independent`. Independence cannot be inferred from model count, account count, tool count, or agent/human distinction.

A review campaign with multiple ReviewRecords MUST preserve each reviewer's classification. Campaign-level conclusions MUST state the aggregation rule and MUST NOT describe the campaign as independent if any review relied upon to satisfy an independent-review requirement is not independently qualified and disclosed. An owner-operated second opinion is evidence only and does not satisfy the Gate §4 High-risk independent-review requirement.

### 7.4 Findings and outcome-to-gate mapping

Finding dispositions MUST be explicit: open, corrected-awaiting-re-review, verified-closed, accepted-as-is, or not-applicable. `accepted-as-is` requires a named authorized risk-accepting authority, rationale, and linked decision record; a Reviewer cannot accept their own finding as-is unless the applicable authority explicitly grants that authority.

The outcome vocabulary and Gate mapping are normative:

| ReviewRecord outcome | Meaning | Bootstrap Gate §2 mapping |
|---|---|---|
| `passed` | The exact subject revision meets the review criteria; no blocking finding remains unresolved. | May support `review-passed`, subject to the High-risk independent-review requirement and complete Gate §4 evidence. |
| `passed-with-conditions` | Review is otherwise positive but one or more explicit conditions remain. | Does **not** by itself satisfy `review-passed`. Conditions must be met or formally dispositioned by an authorized risk-accepting authority; a new immutable ReviewRecord must then record the resulting `passed` outcome for the exact revision. |
| `changes-requested` | Correction or further evidence is required. | Maps to `changes-requested`; implementation remains blocked. |
| `rejected` | The submission is not acceptable under the stated criteria or is invalid for the proposed purpose. | Maps to `changes-requested`; implementation remains blocked. |

No unresolved Blocker or Major finding may coexist with a `passed` outcome unless the finding has been formally dispositioned by an authorized risk-accepting authority in accordance with the Gate. A Reviewer recommendation is not product acceptance, decision-point approval, risk acceptance, or implementation authorization.

### 7.5 Evidence and immutability

A ReviewRecord MUST be append-only after publication. Corrections, clarifications, finding disposition, or re-review results MUST be recorded as linked immutable events or new ReviewRecords; the original record MUST remain retrievable with its original content identity. A ReviewRecord references VerificationRecords and EvidenceRecords it examined; it does not own, silently rewrite, or become the producer of those records.

ReviewRecord, VerificationRecord, AcceptanceRecord, and DecisionRecord are distinct M2 metaclasses with distinct purposes. A ReviewRecord records assessment; a VerificationRecord records execution and results of defined checks; an AcceptanceRecord records formal acceptance of a product revision; a DecisionRecord records an authorized decision-point outcome. None substitutes for another.

## 8. Exact implementation scope and verification plan

Implementation is a separate future activity and is prohibited until the exact v5 revision has received a successful, appropriately qualified independent review and the owning authority has recorded separate explicit implementation authorization under [BOOTSTRAP-REVIEW-GATE.md](https://github.com/heiko-jakob/deesse/blob/master/CONTRIBUTING/BOOTSTRAP-REVIEW-GATE.md) §§1–5.

### 8.1 Exact implementation scope

After authorization, the implementation change may edit only the four files listed in §1.1. It must:

- Add the conceptual layering and pinned tuple to `docs/process/README.md`.
- Align activity concepts/cardinalities with §3 in `docs/process/activities.md`.
- Add product identity/revision/state/evidence rules from §§4–5 to `docs/process/products.md`.
- Add ballot, electorate, finalization, and ReviewRecord distinctions from §§6–7 to `docs/process/decision-points.md`.

It MUST NOT edit `docs/process/metamodel.md`, any other `docs/process/*` file, PR #52, issue bodies, implementation code, schemas, tests, configuration, templates, or workflows under this authorization. Any expansion requires a revised proposal and renewed review/authorization.

### 8.2 Verification required by Gate §§3, 5, and 9

The future implementation PR and its verification record MUST provide:

1. **Revision identity (§3):** Exact v5 path, revision, Git blob SHA, and containing commit; confirm the PR links this exact revision. Any material proposal change requires a new review and authorization.
2. **Scope (§3):** A sole-path proposal-only commit check for the preparation artifact. For implementation, compare changed paths with the four-file allowlist and reject any out-of-scope path.
3. **Review evidence (§§4, 9):** Link the successful independent review report(s) bound to the exact v5 blob/revision; record reviewer identity, operating relationship, independence, qualifications, scope, criteria, evidence, findings, and dispositions.
4. **Authorization (§5):** Link a separate authorization record naming the decision-maker and authority basis, exact v5 revision and review, authorized scope, risk classification, accepted limitations, conditions, and residual risks.
5. **No material drift (§9):** Compare the implementation PR to the reviewed scope; re-review and re-authorize any material change before proceeding.
6. **Documentation verification:** Run the repository's Documentation links workflow, including the offline Markdown links/anchors check, on the implementation PR. Record the workflow result and link.
7. **Documentary inspection of semantics:** Supply a traceability matrix that maps every normative rule in §§2–7 to the implementing file and section. Cover at least: the non-empty evidence requirement, electorate viability, one designated voter per seat, no M2 reference to M0 records, and the full pinned tuple on M0 records.
8. **State-table inspection:** List every pair of the eight states as permitted or not permitted, and confirm that the documents agree with §4.3. Confirm that the creation events and the replacement event are described as in §§4.1 and 4.4.
9. **Method label:** Describe items 7 and 8 as documentary inspection. No executable model exists, so they MUST NOT be reported as tests that were run. Executable negative tests belong to a later, separately authorized work item.
10. **Non-acceptance checks:** Confirm the implementation does not edit or merge PR #52, does not claim Issue #12 acceptance, does not assign a formal process-model acceptance authority, and does not close or alter Issue #12/#83 as a substitute for the missing acceptance route.
11. **Gate §9 negative check:** Identify an example implementation PR/work item missing either the exact-revision successful review or separate authorization evidence; record that the documented inspection process rejects it. Do not treat labels or repository permissions as evidence of authority.

The proposal-only preparation commit itself MUST pass the Gate §3 objective scope test: its diff from its parent contains only this new file under `docs/governance/`; earlier revisions remain unchanged; no process document, PR, issue body, source, configuration, test, template, or workflow is changed.

## 9. Explicit #12 / PR #52 non-acceptance boundary

Issue #83 defines candidate design inputs only. A successful review of this proposal is not acceptance of the process-metamodel product in Issue #12. Incorporating any of this text into PR #52, updating PR #52, approving it, or merging it does not constitute formal process-model acceptance and does not create or imply an acceptance authority.

Issue #12 remains proposed / under development. Its product-acceptance authority and decision route remain undefined until separately established through an appropriate governed process. PR #52 remains a draft candidate under its own review and acceptance requirements. Neither this proposal nor a future implementation of the four design-stage process documents may be used to bypass that boundary.

The known process-model gaps remain gaps: no repository process-model development activity, no formal process-model product-acceptance authority/decision route, and no accepted product-catalogue entry for this proposed product. This proposal MUST NOT invent those missing elements.

### 9.1 Closure of Issue #83 and alignment of PR #52

The four-file implementation aligns the design-stage documents on `master`. It does not align `docs/process/metamodel.md` in PR #52, which follows the separate #12 route. Issue #83 may be closed when all of the following hold:

1. The four-file implementation is merged with the required review and authorization evidence.
2. Issue #12 links the exact reviewed #83 revision as a candidate input, and records which differences between `metamodel.md` and that revision remain.
3. The closing comment states that neither Issue #12 nor PR #52 is accepted by the closure.

## 10. Risk, review, and implementation gate

**Risk classification: High-risk.** This proposal defines foundational architecture, lifecycle semantics, approval/electorate behavior, and governance/review evidence. It therefore triggers the material architecture and governance-authority criteria in Gate §4.

The authoring Developer of v4 and v5 is Claude Opus 5.6 (Anthropic), operated by Heiko Jakob. It builds on v3 by ChatGPT GPT-6, also operated by Heiko Jakob. This work is performed in the Developer contribution capacity. The operating relationship is disclosed: the Developer and operator are not independent of one another. Any review by this model or another model/tool operated by Heiko Jakob is second-opinion evidence only and cannot satisfy the independent-review requirement.

Implementation remains blocked until all of the following occur:

1. An appropriately qualified independent Reviewer, not operated or directed by Heiko Jakob, reviews the exact immutable v5 revision and records a successful `REVIEW PASSED` recommendation.
2. All blocking findings are corrected or formally dispositioned by an authorized risk-accepting authority, with evidence linked to the exact revision.
3. The owning authority records a separate explicit implementation authorization under Gate §5, identifying the exact v5 revision, successful review, authorized four-file scope, risk classification, conditions, and accepted residual risks.

No PR approval, issue label, merge permission, second-opinion report, or proposal commit substitutes for these requirements. No convenience waiver is permitted.

## 11. Disposition of consolidated blocking themes

The numbers are those of the [consolidated v2 findings](https://github.com/heiko-jakob/deesse/issues/83#issuecomment-8252318353). The last column maps the detailed findings of the [v2 review by Kimi](https://github.com/heiko-jakob/deesse/issues/83#issuecomment-8236172521). "Addressed" means that text exists in this proposal. Closing a finding requires re-review.

| Theme | Concern | Addressed in | Related |
|---:|---|---|---|
| 1 | M1 conflation and layer classification | §§2.1, 2.4 | `R-01` |
| 2 | Version pinning | §§2.2, 2.3 | `R-02` |
| 3 | ActivityExecution and Task cardinality | §3 | `R-03` |
| 4 | Product state, revisions, and transitions | §§4.1–4.4 | `R-04`, `V3-MAJOR-1`, `V4-MINOR-2` (§4.5) |
| 5 | `verified` without evidence | §§4.2, 5 | `R-05`, `V3-MINOR-4` |
| 6 | Ballot unit and multiple assignees | §§6.1–6.3 | `R-06`, `V3-MAJOR-2`, `V4-MINOR-1` |
| 7 | Electorate viability and cancellation | §§6.3, 6.4 | `R-07`, `V3-MINOR-2` |
| 8 | Finalization | §6.5 | `R-08`, `V3-MINOR-2` |
| 9 | ReviewRecord structure | §§7.1, 7.2, 7.5 | `R-09` |
| 10 | Independence classification | §7.3 | `R-10` |
| 11 | Mapping of review outcomes to the Gate | §§5, 7.4 | `R-11` |
| 12 | Closure sequence and exact scope | §§8, 9, 9.1 | `R-12`, `R-13`, `V3-MINOR-1`, `V3-MINOR-5` |

## 12. Preparation verification and participation record

### 12.1 Preparation verification

These checks were run on the file before it was committed. Results that depend on the commit itself are recorded in the review request on Issue #83.

| Check | Result |
|---|---|
| Repository link and anchor check (lychee 0.25.0, offline) | 0 errors; 131 links checked |
| Trailing whitespace | None found |
| Escaped backticks | None found |
| Every non-terminal state has a permitted exit, and every state except `planned` has a permitted entry by transition | Confirmed by reading §§4.1 and 4.3 |
| No rule permits `verified` without evidence, a cycle with an unreachable threshold, or an M2 reference to an M0 record | Confirmed by reading §§2.3, 5, and 6.3 |

The last two are self-checks by the author and not independent evidence.

### 12.2 Participation

| Actor | Contribution capacity | Operating relationship | Scope | Participation |
|---|---|---|---|---|
| ChatGPT GPT-6 (OpenAI; operated by Heiko Jakob) | Developer | Operated by the repository owner | Proposal v3, on which this revision is based | Actually performed 2026-12-31 |
| Claude Opus 5.6 (Anthropic; operated by Heiko Jakob) | Developer | Operated by the repository owner; not independent of Heiko Jakob | Proposals v4 and v5. No process document was edited. | Actually performed 2027-01-01 |

This record covers proposal preparation only. It does not claim Reviewer capacity, independent review, formal process authority, product acceptance, or implementation authorization.
