# Issue #83 — Metamodel alignment proposal v3

- **Work item:** [Issue #83](https://github.com/heiko-jakob/deesse/issues/83), consolidated from [Issue #72](https://github.com/heiko-jakob/deesse/issues/72) items 5–8; candidate input to [Issue #12](https://github.com/heiko-jakob/deesse/issues/12) / [draft PR #52](https://github.com/heiko-jakob/deesse/pull/52).
- **Proposal revision:** 3.
- **Supersedes for current consideration:** Proposal v2, commit \`5508fb6c0acb400877efeb04a231800b378d7335fdcf7f37c25b4646ade0ba23\`, blob \`2e22498b7fea1f0c823ba683f9cb1da35e0e0856f93181506db042cd166c33b2\`.
- **Preservation:** Proposal v1 and Proposal v2 remain unchanged and retained as historical evidence. This file does not replace or rewrite either.
- **Status:** Proposed candidate design; preparation artifact only. Not an accepted metamodel, not implementation, and not implementation authorization.
- **Risk:** High-risk, confirmed. Independent review of this exact immutable v3 revision is required.
- **Base:** Proposal v2 commit above. The v3 branch is proposal-only.

## 1. Purpose, scope, and authority boundary

This revision resolves the consolidated blocking themes from the v2 second-opinion reviews by specifying normative rules, cardinalities, guards, state transitions, authority boundaries, and verification criteria. The words **MUST**, **MUST NOT**, **REQUIRED**, **SHALL**, and **SHALL NOT** are normative.

The candidate decisions cover:

1. MOF-inspired conceptual layering and immutable cross-layer identity/version pinning.
2. Activity definition, execution, and task cardinalities.
3. Product-instance/revision identity and the complete canonical state-transition model.
4. Evidence requirements for \`verified\`.
5. Multi-approver voting, electorate viability, and finalization.
6. A first-class, immutable, traceable \`ReviewRecord\` model.

### 1.1 In scope

The proposed implementation scope, only after the Gate conditions below are met, is limited to these four existing design-stage process documents:

1. \`docs/process/README.md\`
2. \`docs/process/activities.md\`
3. \`docs/process/products.md\`
4. \`docs/process/decision-points.md\`

The implementation must align those documents with the candidate semantics in this proposal, without asserting runtime implementation.

### 1.2 Out of scope

This proposal does not authorize or specify:

- Any edit to \`docs/process/*\` before independent review and separate explicit implementation authorization.
- Any edit, retargeting, approval, merge, or other change to [draft PR #52](https://github.com/heiko-jakob/deesse/pull/52) or its \`docs/process/metamodel.md\` candidate.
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

M1a and M1b are distinct sublayers, not alternative names for one M1 object. An M1b project configuration MUST identify exactly one M1a profile release as its source and MUST record its own immutable configuration revision. A project baseline is an M1b instance; it is not the M1a profile definition.

### 2.2 M3 reflexivity and representation neutrality

M3 is reflexive in the conceptual sense that the M3 modeling vocabulary is defined using the same minimal modeling concepts whose meaning it establishes. This reflexivity terminates the conceptual meta-tower: there is no M4 dependency. It does not require a separate self-hosting executable, a particular metamodeling product, or any particular serialization.

The M3 release MUST have an immutable identifier, version, and content identity. Its release declaration MUST state compatibility rules and whether a later M3 release is compatible with a given earlier release. A compatibility claim MUST be explicit and versioned; it MUST NOT be inferred from a version number or file-format compatibility.

M2 MUST declare and pin one exact M3 release. M1a MUST declare and pin one exact M2 release. M1b MUST pin one exact M1a release and retain the M2 and M3 identities inherited through that profile. M0 MUST pin the complete tuple defined below. JSON Schema, YAML, XMI, EMF, or another technology MAY be used as a representation by a future, separately decided design, but none is normative here and none is equivalent to M3 semantics merely by being used to serialize a model.

### 2.3 Required pinned tuple

Every M0 record MUST carry or unambiguously inherit an immutable \`MetamodelPin\` tuple containing all of the following:

\`(m3_release_id, m3_content_digest, m2_release_id, m2_content_digest, m1a_profile_id, m1a_release_id, m1a_content_digest, m1b_project_id, m1b_configuration_revision_id, m1b_content_digest)\`

Each identifier and digest MUST resolve to one immutable artifact. A mutable alias such as \`latest\`, a branch name, a tag that can be moved, or a project name alone is insufficient. The tuple MUST be captured when the M0 record is created and MUST NOT be silently changed later. A record requiring a different tuple MUST be newly created and linked to its predecessor; historical records remain interpretable under their original tuple.

M2 metaclasses and M2 constraints MUST NOT contain direct references to M0 records or M0 runtime identifiers. M2 defines types and semantics; M0 instantiates them. M1a/M1b may define or configure M0 creation constraints, but may not redefine M2 semantics.

## 3. ActivityDefinition, ActivityExecution, and Task cardinalities

The three concepts are mandatory and distinct:

- \`ActivityDefinition\` is an immutable, versioned M1a definition.
- \`ActivityExecution\` is an M0 occurrence of exactly one pinned \`ActivityDefinition\` revision in one project scope and one pinned M1b configuration.
- \`Task\` is an M0 assignable unit of work belonging to exactly one \`ActivityExecution\`.

The following cardinalities are normative:

| Relationship | Cardinality | Guard / invariant |
|---|---:|---|
| ActivityDefinition revision → ActivityExecution | \`1 : 0..*\` | Each execution references exactly one immutable definition revision. A definition may have no executions or many executions. |
| ActivityExecution → Task | \`1 : 0..*\` while planned; \`1 : 1..*\` once started | A planned execution may have no tasks. Before the execution enters an active/started state, at least one task MUST exist. |
| Task → ActivityExecution | \`1 : 1\` | Every task belongs to exactly one execution. A task MUST NOT exist independently or be shared across executions. |
| ActivityExecution → ActivityDefinition | \`1 : 1\` | An execution MUST NOT combine tasks derived from different definition revisions. |

A profile MAY constrain an execution to exactly one task (\`1:1\`) where that is appropriate, including a linear minimal profile. This is a profile-level restriction of the M2 cardinality, not a different metamodel.

An execution MUST retain the exact ActivityDefinition revision and M1b configuration revision under which it was opened. Updating a definition or project configuration MUST NOT mutate an existing execution's references. A task reassignment changes the task's assignment history, not its identity or execution ownership. A task moved to a different execution MUST be represented by a newly created task linked to the prior task; ownership is immutable.

## 4. Product identity, revisions, states, and transitions

### 4.1 Product instance versus product revision

A \`ProductInstance\` is the project-scoped identity/lineage for one product obligation. It has one or more immutable \`ProductRevision\` records. Lifecycle state applies to a specific ProductRevision, not to mutable content shared by the lineage.

A revision's content identity and revision identifier MUST be immutable after it is submitted as \`produced\`. Lifecycle metadata MAY advance only through the transitions in §4.3. A change to content after production MUST create a new revision; it MUST NOT edit the existing revision in place.

### 4.2 Canonical states

The canonical M2 state vocabulary is:

- \`planned\`: an obligation/revision is scheduled; production has not started.
- \`in-progress\`: work on the revision is active.
- \`produced\`: the producer has submitted a specific immutable revision for assessment.
- \`verified\`: all M1b-declared required review and verification evidence for that exact revision has passed and is recorded.
- \`accepted\`: a separately required, authorized product-acceptance decision has been recorded for that exact revision.
- \`baselined\`: the exact revision has been included in a controlled project baseline.
- \`superseded\`: the revision has been replaced by a newer revision through a controlled change; it remains retained and traceable.
- \`withdrawn\`: the obligation/revision has been cancelled or declared non-applicable through an authorized, recorded tailoring/change decision; it remains retained and traceable.

\`rejected\` is not a ProductRevision state. Rejection is an outcome of a ReviewRecord, VerificationRecord, or DecisionRecord according to that record's purpose. A rejected assessment can guard a transition but MUST NOT be represented by adding an implicit product state.

State eligibility MUST be evaluated by explicit predicates, not by an assumed numeric ordering or an informal phrase such as “at least verified.” A requirement for \`verified\` is satisfied only by a current \`verified\`, \`accepted\`, or \`baselined\` revision of the required ProductInstance if that revision has not been superseded or withdrawn and the evidence remains valid for the evaluated baseline. A \`superseded\` or \`withdrawn\` revision never satisfies a current prerequisite. Where a prerequisite requires \`accepted\` or \`baselined\`, a lower state does not satisfy it.

### 4.3 Complete transition table

Only the transitions listed below are permitted. Every transition MUST record the actor/authority, timestamp, source revision, target state, guard evidence, and any resulting new revision or decision record. An unlisted transition is invalid.

| From | To | Guard and required record |
|---|---|---|
| \`planned\` | \`in-progress\` | Work is authorized to start under the pinned M1b configuration; start event is recorded. |
| \`planned\` | \`withdrawn\` | Authorized tailoring/change decision records non-applicability or cancellation and rationale. |
| \`in-progress\` | \`produced\` | Producer submits an immutable revision with required provenance and declared assessment scope. |
| \`in-progress\` | \`withdrawn\` | Authorized tailoring/change decision records cancellation and rationale. |
| \`produced\` | \`verified\` | Every required evidence type declared under §5 exists for this exact revision, is valid, and has a passing outcome. |
| \`produced\` | \`in-progress\` | A new revision is opened for rework; the produced revision and assessment history remain immutable. |
| \`produced\` | \`withdrawn\` | Authorized tailoring/change decision records cancellation and rationale. |
| \`verified\` | \`accepted\` | The pinned M1b configuration requires separate acceptance and an authorized acceptance DecisionRecord approves this exact revision. |
| \`verified\` | \`baselined\` | The pinned M1b configuration explicitly declares that separate acceptance is not required; controlled baseline inclusion is recorded. |
| \`verified\` | \`in-progress\` | A new revision is opened because a defect/change requires rework; prior verified revision and evidence remain immutable. |
| \`verified\` | \`withdrawn\` | Authorized tailoring/change decision records cancellation/non-applicability; prior verification history is retained. |
| \`accepted\` | \`baselined\` | Controlled baseline inclusion of this exact accepted revision is recorded. |
| \`accepted\` | \`in-progress\` | A new revision is opened for rework; the previously accepted revision remains accepted until a controlled replacement takes effect. |
| \`baselined\` | \`superseded\` | A controlled change creates a successor revision and a baseline-change record atomically identifies the successor; the predecessor remains immutable and traceable. |
| \`baselined\` | \`withdrawn\` | An authorized baseline/change decision explicitly removes the obligation or product from the applicable baseline; the decision and rationale are recorded. |

\`superseded\` and \`withdrawn\` are terminal for that revision. No transition out of either state is permitted. A successor is a new revision in the same ProductInstance lineage, not a revival or mutation of the terminal revision.

When rework starts from \`produced\`, \`verified\`, or \`accepted\`, the prior revision retains its state and history until the controlled successor is produced and the applicable replacement/supersession event is recorded. In particular, an accepted or baselined predecessor is not silently demoted while a successor is being authored. Baseline membership changes only through a recorded controlled baseline change.

## 5. Verified-state evidence requirements

A ProductRevision MUST NOT enter \`verified\` unless its pinned M1b configuration declares the required evidence types for that product type and revision context.

For each product type, the M1b configuration MUST declare a non-empty set of required evidence types, with each type classified as one of:

- \`review\`: a passing ReviewRecord bound to the exact ProductRevision;
- \`verification\`: a passing VerificationRecord bound to the exact ProductRevision;
- \`other-evidence\`: a defined evidence type with an explicit acceptance predicate and exact subject binding.

The required set MUST contain at least one evidence type. An empty set, absent declaration, unresolved type, or rule that can be satisfied by “no evidence required” is invalid for a product type that can reach \`verified\`. A profile that does not require verification for a product MUST define a different permitted lifecycle path and MUST NOT label the product \`verified\` by vacuity.

Every required evidence item MUST be present, attributable, current, integrity-verifiable, and bound to the exact product revision and pinned metamodel tuple. All required evidence predicates MUST pass. An optional evidence item cannot substitute for a missing required item. A review of one revision or verification of another cannot be combined to satisfy a single revision's requirement.

A ReviewRecord is assessment evidence, not a VerificationRecord; a VerificationRecord is not a ReviewRecord. M1b MUST explicitly state which of these evidence types is required. “Review(s) and/or verification(s)” without a declared, non-empty requirement set is not a valid rule.

## 6. Multi-approver decision semantics

### 6.1 Ballot unit and vote uniqueness

The ballot unit is one required role seat in the electorate snapshot. Each distinct role identifier in \`required_approvals\` creates exactly one role seat and therefore exactly one counted ballot. Multiple principals assigned to the same role are alternative eligible voters for that one role seat; they do not create multiple votes.

Each role seat may have at most one effective vote at a time: \`approve\`, \`reject\`, or \`abstain\`. A principal may cast at most one effective vote for a given role seat. A vote change MUST be an explicit, attributable superseding vote event by the same currently authorized principal before finalization. Vote history MUST be retained. No duplicate or concurrent vote may be counted twice. A principal cannot vote for a role seat unless the snapshotted assignment authorizes that principal for that role and the authority remains valid at finalization.

### 6.2 Rule evaluation and abstention denominator

The M1b decision-point configuration MUST select exactly one rule:

- \`all\`: every role seat in the electorate snapshot must have an effective \`approve\` vote.
- \`any\`: at least one role seat must have an effective \`approve\` vote.
- \`quorum\`: at least \`quorum_count\` distinct role seats must have effective \`approve\` votes.

The default, where a profile explicitly permits a default, is \`all\`. A missing or invalid rule is a configuration error, not an implicit approval.

For \`quorum\`, the denominator is the number of role seats in the immutable electorate snapshot, not the number of voters who have voted, not the number of non-abstaining voters, and not the number of currently active principals. \`quorum_count\` MUST be an integer with \`1 <= quorum_count <= electorate_role_count\`. Abstentions do not count as approvals and do not reduce the denominator. Under \`all\`, any abstention prevents approval. Under \`any\` and \`quorum\`, abstention neither approves nor rejects; it can leave the cycle pending if the threshold is not reached.

### 6.3 Duplicate principals and quorum reachability at open

The M1b configuration MUST explicitly select whether distinct principals are required across role seats. If distinct principals are required, one principal can be allocated to at most one role seat for the evaluation cycle. The allocation MUST be deterministic and recorded when the cycle opens; it MUST NOT be chosen after observing votes.

At evaluation open, the system/authorized opener MUST validate electorate viability against the actual snapshotted role assignments and authority evidence. It MUST calculate whether the selected rule can be satisfied by the available distinct eligible principals:

- For \`all\`, every role seat must have at least one eligible voter, and a distinct-principal allocation MUST exist if distinctness is required.
- For \`any\`, at least one role seat must have at least one eligible voter.
- For \`quorum\`, a maximum matching/allocation MUST show at least \`quorum_count\` separately votable role seats after applying the distinct-principal rule.

If the viability test fails, the evaluation MUST NOT open. It MUST be marked \`invalid-electorate\` with the failed roles/constraints recorded. The system MUST NOT lower the quorum, silently drop a role, count one principal twice, or treat an empty electorate as satisfied. This is a configuration/authority failure, not a rejection of the underlying proposal or product.

### 6.4 Snapshot, vacancy, delegation, revocation, and carry-over

Opening a cycle snapshots the required role seats, eligible principals, their role assignments, authority basis, distinct-principal allocation, decision rule, quorum count, and the exact baseline/product/evidence revision being evaluated.

- **Vacancy:** If a role has no active eligible principal at open, the viability test fails and the cycle cannot open.
- **Delegation:** A delegate is eligible only if a valid, explicit delegation record exists at open, identifies the delegating authority, delegate, role seat, scope, effective period, and permitted decision, and is included in the snapshot. Informal substitution is invalid.
- **Authority revoked before finalization:** A revoked, expired, or otherwise invalidated assignment/delegation cannot support a final vote. Its vote becomes ineffective for finalization, but the vote event and revocation evidence remain in history. The cycle MUST be paused and viability recalculated. If the threshold is no longer reachable, the cycle MUST be cancelled by an authorized actor or remain blocked; it MUST NOT finalize.
- **Assignment changes after open:** New assignments do not silently enter the snapshot. The current cycle must be cancelled by an authorized actor and a new cycle opened if the electorate must change.
- **Carry-over:** Votes do not carry over to a new cycle by default. A profile MAY permit carry-over only if it explicitly specifies the same role seat, unchanged decision subject revision and pinned tuple, continuing authority of the same principal, and a verifiable prior vote; each carried vote must be revalidated and linked. No vote carries across a changed product revision, baseline, electorate, or decision rule.

A new cycle MUST reference the prior cycle and the cancellation/reopening rationale. Historical votes, assignments, delegations, and decisions MUST NOT be deleted or overwritten.

### 6.5 Rejection, veto, and finalization authority

The M1b configuration MUST explicitly declare rejection semantics. The default is \`veto\`: any effective \`reject\` vote blocks approval under \`all\`, \`any\`, and \`quorum\`. An override is permitted only where M1b explicitly names an override authority, its scope, the permitted override condition, and the required record. Without that declaration, rejection is a veto.

The evaluation result is not finalized merely because a mathematical threshold is reached. The pinned M1b decision-point definition MUST name a \`finalization_authority\` role and the applicable authority basis. A finalization event MUST be performed by an identified principal whose active assignment/delegation to that role is valid at the time of finalization. The finalizer MUST record the exact electorate snapshot, effective votes, revocations, evidence, calculation, outcome, rationale, and authority basis in an immutable DecisionRecord.

The finalizer may finalize only one of these outcomes:

- \`approved\`: the configured threshold is met, no effective veto remains, all required prerequisites are evaluable, and the finalizer has valid authority.
- \`rejected\`: an effective veto applies or the authorized decision-maker records a rejection within the declared authority.
- \`not-evaluable\`: required evidence or authority is missing, stale, invalid, or unverifiable. This is not an approval or rejection and MUST NOT be converted to one.

If no valid finalization authority is assigned, no DecisionRecord may be finalized. Reaching a numerical threshold alone MUST NOT create approval. Revocation after finalization does not rewrite the finalized DecisionRecord; it requires a new linked evaluation and DecisionRecord under the applicable authority.

## 7. ReviewRecord metaclass and immutable review evidence

### 7.1 Record unit and cardinality

A \`ReviewRecord\` is one reviewer's assessment of exactly one subject revision under one review scope and one pinned metamodel tuple. It MUST identify exactly one reviewer actor and exactly one reviewed subject revision. It MUST NOT combine multiple reviewers or multiple subject revisions in a single record.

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

Independence is assessed per reviewer and MUST NOT be stored only as a ReviewRecord-level label. Each reviewer entry MUST separately record:

1. **Operating relationship:** who operates or directs the reviewer and for whom.
2. **Conflict status:** none disclosed, disclosed and assessed, or unresolved; include the conflict and disposition.
3. **Review independence classification:** \`independent\`, \`second-opinion\`, or \`self-review\`.
4. **Applicable independence/qualification standard:** exact profile or standard and mapped tier, if any.

A mapped standard tier MUST NOT upgrade a \`second-opinion\` or \`self-review\` classification to \`independent\`. Independence cannot be inferred from model count, account count, tool count, or agent/human distinction.

A review campaign with multiple ReviewRecords MUST preserve each reviewer's classification. Campaign-level conclusions MUST state the aggregation rule and MUST NOT describe the campaign as independent if any review relied upon to satisfy an independent-review requirement is not independently qualified and disclosed. An owner-operated second opinion is evidence only and does not satisfy the Gate §4 High-risk independent-review requirement.

### 7.4 Findings and outcome-to-gate mapping

Finding dispositions MUST be explicit: open, corrected-awaiting-re-review, verified-closed, accepted-as-is, or not-applicable. \`accepted-as-is\` requires a named authorized risk-accepting authority, rationale, and linked decision record; a Reviewer cannot accept their own finding as-is unless the applicable authority explicitly grants that authority.

The outcome vocabulary and Gate mapping are normative:

| ReviewRecord outcome | Meaning | Bootstrap Gate §2 mapping |
|---|---|---|
| \`passed\` | The exact subject revision meets the review criteria; no blocking finding remains unresolved. | May support \`review-passed\`, subject to the High-risk independent-review requirement and complete Gate §4 evidence. |
| \`passed-with-conditions\` | Review is otherwise positive but one or more explicit conditions remain. | Does **not** by itself satisfy \`review-passed\`. Conditions must be met or formally dispositioned by an authorized risk-accepting authority; a new immutable ReviewRecord must then record the resulting \`passed\` outcome for the exact revision. |
| \`changes-requested\` | Correction or further evidence is required. | Maps to \`changes-requested\`; implementation remains blocked. |
| \`rejected\` | The submission is not acceptable under the stated criteria or is invalid for the proposed purpose. | Maps to \`changes-requested\`; implementation remains blocked. |

No unresolved Blocker or Major finding may coexist with a \`passed\` outcome unless the finding has been formally dispositioned by an authorized risk-accepting authority in accordance with the Gate. A Reviewer recommendation is not product acceptance, decision-point approval, risk acceptance, or implementation authorization.

### 7.5 Evidence and immutability

A ReviewRecord MUST be append-only after publication. Corrections, clarifications, finding disposition, or re-review results MUST be recorded as linked immutable events or new ReviewRecords; the original record MUST remain retrievable with its original content identity. A ReviewRecord references VerificationRecords and EvidenceRecords it examined; it does not own, silently rewrite, or become the producer of those records.

ReviewRecord, VerificationRecord, and DecisionRecord are distinct M2 metaclasses with distinct purposes. A ReviewRecord records assessment; a VerificationRecord records execution and results of defined checks; a DecisionRecord records an authorized decision. None substitutes for another.

## 8. Exact implementation scope and verification plan

Implementation is a separate future activity and is prohibited until the exact v3 revision has received a successful, appropriately qualified independent review and the owning authority has recorded separate explicit implementation authorization under [BOOTSTRAP-REVIEW-GATE.md](https://github.com/heiko-jakob/deesse/blob/master/CONTRIBUTING/BOOTSTRAP-REVIEW-GATE.md) §§1–5.

### 8.1 Exact implementation scope

After authorization, the implementation change may edit only the four files listed in §1.1. It must:

- Add the conceptual layering and pinned tuple to \`docs/process/README.md\`.
- Align activity concepts/cardinalities with §3 in \`docs/process/activities.md\`.
- Add product identity/revision/state/evidence rules from §§4–5 to \`docs/process/products.md\`.
- Add ballot, electorate, finalization, and ReviewRecord distinctions from §§6–7 to \`docs/process/decision-points.md\`.

It MUST NOT edit \`docs/process/metamodel.md\`, any other \`docs/process/*\` file, PR #52, issue bodies, implementation code, schemas, tests, configuration, templates, or workflows under this authorization. Any expansion requires a revised proposal and renewed review/authorization.

### 8.2 Verification required by Gate §§3, 5, and 9

The future implementation PR and its verification record MUST provide:

1. **Revision identity (§3):** Exact v3 path, revision, Git blob SHA, and containing commit; confirm the PR links this exact revision. Any material proposal change requires a new review and authorization.
2. **Scope (§3):** A sole-path proposal-only commit check for the preparation artifact. For implementation, compare changed paths with the four-file allowlist and reject any out-of-scope path.
3. **Review evidence (§§4, 9):** Link the successful independent ReviewRecord(s) bound to the exact v3 blob/revision; record reviewer identity, operating relationship, independence, qualifications, scope, criteria, evidence, findings, and dispositions.
4. **Authorization (§5):** Link a separate authorization record naming the decision-maker and authority basis, exact v3 revision and review, authorized scope, risk classification, accepted limitations, conditions, and residual risks.
5. **No material drift (§9):** Compare the implementation PR to the reviewed scope; re-review and re-authorize any material change before proceeding.
6. **Documentation verification:** Run the repository's Documentation links workflow, including the offline Markdown links/anchors check, on the implementation PR. Record the workflow result and link.
7. **Semantic negative checks:** Demonstrate that no ProductRevision can become \`verified\` with an absent or empty M1b evidence requirement; no evaluation opens with an empty electorate or unreachable \`all\`/\`quorum\`; no role seat receives duplicate counted votes; no M2 definition references M0 runtime records; and no M0 record lacks the full pinned tuple.
8. **State and authority checks:** Check every permitted transition and reject unlisted transitions; demonstrate that a numerical threshold without a valid named finalizer cannot create an approved DecisionRecord; and show that a revoked authority cannot finalize a vote.
9. **Review-record checks:** Demonstrate one reviewer and one subject revision per ReviewRecord, immutable correction/re-review history, per-reviewer independence, and correct outcome-to-Gate mapping.
10. **Non-acceptance checks:** Confirm the implementation does not edit or merge PR #52, does not claim Issue #12 acceptance, does not assign a formal process-model acceptance authority, and does not close or alter Issue #12/#83 as a substitute for the missing acceptance route.
11. **Gate §9 negative check:** Identify an example implementation PR/work item missing either the exact-revision successful review or separate authorization evidence; record that the documented inspection process rejects it. Do not treat labels or repository permissions as evidence of authority.

The proposal-only preparation commit itself MUST pass the Gate §3 objective scope test: its diff from its parent contains only this new file under \`docs/governance/\`; v1 and v2 remain unchanged; no process document, PR, issue body, source, configuration, test, template, or workflow is changed.

## 9. Explicit #12 / PR #52 non-acceptance boundary

Issue #83 defines candidate design inputs only. A successful review of this proposal is not acceptance of the process-metamodel product in Issue #12. Incorporating any of this text into PR #52, updating PR #52, approving it, or merging it does not constitute formal process-model acceptance and does not create or imply an acceptance authority.

Issue #12 remains proposed / under development. Its product-acceptance authority and decision route remain undefined until separately established through an appropriate governed process. PR #52 remains a draft candidate under its own review and acceptance requirements. Neither this proposal nor a future implementation of the four design-stage process documents may be used to bypass that boundary.

The known process-model gaps remain gaps: no repository process-model development activity, no formal process-model product-acceptance authority/decision route, and no accepted product-catalogue entry for this proposed product. This proposal MUST NOT invent those missing elements.

## 10. Risk, review, and implementation gate

**Risk classification: High-risk.** This proposal defines foundational architecture, lifecycle semantics, approval/electorate behavior, and governance/review evidence. It therefore triggers the material architecture and governance-authority criteria in Gate §4.

The authoring Developer is ChatGPT GPT-6, operated by Heiko Jakob. This work is performed in the Developer contribution capacity. The operating relationship is disclosed: the Developer and operator are not independent of one another. Any review by this model or another model/tool operated by Heiko Jakob is second-opinion evidence only and cannot satisfy the independent-review requirement.

Implementation remains blocked until all of the following occur:

1. An appropriately qualified independent Reviewer, not operated or directed by Heiko Jakob, reviews the exact immutable v3 revision and records a successful \`REVIEW PASSED\` recommendation.
2. All blocking findings are corrected or formally dispositioned by an authorized risk-accepting authority, with evidence linked to the exact revision.
3. The owning authority records a separate explicit implementation authorization under Gate §5, identifying the exact v3 revision, successful review, authorized four-file scope, risk classification, conditions, and accepted residual risks.

No PR approval, issue label, merge permission, second-opinion report, or proposal commit substitutes for these requirements. No convenience waiver is permitted.

## 11. Disposition of consolidated blocking themes

| Theme | Blocking concern | Normative resolution in v3 |
|---:|---|---|
| 1 | M3 reflexivity, representation neutrality, and version identity were conflated or underspecified. | §2.2 defines conceptual reflexivity separately from representation; M3 gets immutable identity/digest and compatibility rules; M2 pins one M3 release. |
| 2 | M1 combined reusable profile definition and resolved project configuration. | §2.1 splits M1a/M1b; §2.3 defines the full immutable pin tuple and instantiation chain. |
| 3 | ActivityExecution/Task cardinality and lifecycle guards conflicted. | §3 provides one cardinality per relationship, both directions, ownership, definition pinning, and the planned/started guard. |
| 4 | Product states lacked a complete transition graph and conflated instance/revision semantics. | §§4.1–4.3 separate ProductInstance lineage from immutable ProductRevision and enumerate every permitted transition with guards and terminal states. |
| 5 | \`verified\` could be reached with no declared evidence. | §5 requires a non-empty M1b-declared evidence-type set and passing, exact-revision-bound evidence; empty/absent declarations are invalid. |
| 6 | Ballot unit and role/principal multiplicity were ambiguous. | §6.1 defines one ballot per role seat, alternative voters within a seat, one effective vote, and retained supersession history. |
| 7 | Quorum denominator, abstention, and unreachable quorum were not deterministic. | §§6.2–6.3 fix the denominator to snapshotted role seats, keep abstentions in it, and require reachability validation at open. |
| 8 | Vacancy, delegation, revocation, cancellation, and carry-over could deadlock or change an electorate silently. | §6.4 defines snapshot eligibility, valid delegation, vacancy failure, revocation pause/revalidation, authorized cancellation, new-cycle linkage, and no carry-over by default. |
| 9 | Vote threshold and finalization authority were not consistently separated. | §6.5 makes threshold satisfaction insufficient; a named M1b finalization role and currently authorized principal must create the immutable DecisionRecord. |
| 10 | ReviewRecord cardinality, exact revision binding, independence dimensions, and outcome mapping were incomplete. | §§7.1–7.5 define one reviewer/one subject revision per immutable record, per-reviewer independence/conflict dimensions, findings, evidence links, and explicit Gate outcome mapping. |
| 11 | Implementation scope and Gate verification were insufficiently exact. | §§1.1, 1.2, and 8 define the four-file allowlist, prohibited targets, revision/scope checks, semantic negative checks, documentation workflow, and Gate §§3/5/9 evidence. |
| 12 | Issue #12 / PR #52 could be treated as accepted by implication. | §9 expressly preserves non-acceptance, draft status, undefined acceptance authority, and prohibition on inventing missing process elements. |

## 12. Preparation verification and participation record

### 12.1 Preparation verification

The following checks are required on the pushed proposal-only branch and must be recorded with exact results:

- **Sole-path diff:** Compare the v3 commit with its parent. The only changed path MUST be \`docs/governance/issue-83-metamodel-alignment-proposal-v3.md\`.
- **Preservation:** Verify the v1 and v2 paths and blob identities are unchanged from the parent history.
- **Link check:** Verify every Markdown link in this artifact resolves to its intended repository resource; this artifact uses absolute GitHub URLs and contains no relative Markdown links.
- **Whitespace check:** Verify no trailing spaces or tabs occur in this artifact.
- **Negative semantic checks:** Search the artifact for any rule permitting vacuous \`verified\`; any rule permitting an empty or unreachable electorate/quorum to open; and any M2-to-M0 reference. All three checks MUST return no prohibited occurrence. M2 definitions may define M0-instantiated metaclasses, but MUST NOT reference M0 instance identifiers or runtime records.

A failed or unperformed check MUST be reported as such; it MUST NOT be described as passed.

### 12.2 Participation

| Actor | Contribution capacity | Operating relationship | Scope | Participation |
|---|---|---|---|---|
| ChatGPT GPT-6 (OpenAI; operated by Heiko Jakob) | Developer | Operated by the repository owner/requester; not independent of Heiko Jakob | Draft Proposal v3 as a proposal-only preparation artifact; no process-document, PR #52, or issue-body edits | Actually performed 2026-12-31 |

This participation record describes proposal preparation only. It does not claim Reviewer capacity, independent review, formal process authority, product acceptance, or implementation authorization.
