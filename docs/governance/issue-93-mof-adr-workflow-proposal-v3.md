# Issue #93 — MOF-based ADR workflow and migration proposal (v3)

**Status:** Proposal only — under second-opinion review; not accepted and not authorized for implementation  
**Revision:** v3  
**Supersedes for review purposes:** v2 (v1 and v2 remain immutable historical review artifacts)  
**Work item:** [Issue #93](https://github.com/heiko-jakob/deesse/issues/93)  
**Risk:** High — architecture and governance model change  
**Base:** v2 commit `0a1f42f6e41357e6105aba611d306df94d1eceb76e1449c2cf07d8406c0f8155`

## Revision history and review disposition

- **v1:** Introduced the subject-based MOF approach, separated ADR lifecycle from MOF level, and proposed migration of the 23 existing ADR proposals.
- **v2:** Clarified M1/M0, separated process-side ADR records from architecture subjects, introduced typed relationships and evidence requirements, and added a worked authorization example.
- **v3:** Corrects relationship semantics; separates realization from satisfaction and MOF conformance; adds explicit external-specification conformance claims, change propagation and invalidation; makes the runtime example concrete but explicitly non-normative; maps overlapping existing proposals; and operationalizes subject identity, decomposition, evidence lifecycle, and migration safeguards.

The v2 second-opinion reviews are treated as findings, not votes. This revision addresses the recurring blocking findings and records unresolved design boundaries explicitly. Reviews operated by the repository owner remain second-opinion evidence only and do not satisfy the independent-review gate.

### Consolidated v2 finding disposition

| Finding theme | v3 disposition |
|---|---|
| `conforms-to` incorrectly included M0→M1 | **Corrected:** reserved for whole-model/metamodel conformance M1→M2 and M2→M3. |
| `realizes` overlapped `instantiates` | **Corrected:** `realizes` is M1 realization model → M1 architecture requirement; M0→M1 is `instantiates`. |
| `defines` duplicated the inverse of `instantiates` | **Removed:** inverse navigation is derived; no separately asserted edge. |
| Change propagation and conformance invalidation were missing | **Added:** versioned impact analysis and invalidation rules in §7. |
| External specification claims had no typed representation | **Added:** `ExternalSpecificationReference`, `ConformanceClaim`, and `ConformanceEvidence` in §4. |
| `depends-on` mixed record and subject domains; cycle policy open | **Corrected:** subject-to-subject only, version-bound, directed, and acyclic in the normative dependency graph. |
| Design-time and runtime `satisfies` were conflated | **Corrected:** design-time satisfaction is assessed for M1 realizations; M0 observations are separately qualified evidence/assessment records. |
| `refines` excluded M2 | **Corrected:** supports M2→M2 and M1→M1 subject to preservation constraints. |
| `supersedes` mixed records and subjects | **Corrected:** separate record supersession from subject-revision succession. |
| Concrete Jakarta EE target absent | **Added:** Jakarta EE 10 Web Profile as an illustrative candidate only, with an explicit API scope and Déesse constraints; not an accepted decision or conformance claim. |
| Overlap with ADR-0021/#39, ADR-0014/#32, ADR-0017/#35 absent | **Added:** non-prejudicial migration mapping in §9. |
| Subject identity and ADR decomposition were not operational | **Added:** stable identity/revision rules and a test for independent changeability in §3. |
| Evidence validity/revalidation/withdrawal absent | **Added:** claim lifecycle and reassessment triggers in §5. |
| M0 governance path unclear | **Clarified:** this proposal creates no exemption from the bootstrap gate; operational changes require an already-authorized operational process and remain subject to the gate where applicable (§8). |
| Migration baseline, numbering allocation, and idempotency insufficient | **Added:** immutable source snapshots, one allocation ledger, and idempotent rerun rules in §9. |

## 1. Purpose and governing idea

The current ADR workflow treats proposals as a flat sequence. It does not reliably distinguish product-independent architectural requirements and reusable models from a particular product realization or a concrete deployment.

The intended outcome is not merely to attach labels such as `principle`, `profile`, or `implementation` to ADR documents. The workflow must record **what model subject a decision changes**, the subject's modelling level and conformance context, and how that subject relates to other models and realizations.

> The MOF level belongs to the decision subject and its modelling context, not to the ADR document, its title, the technology named in it, or the apparent importance of the decision.

An ADR is a governance/process record. It is not automatically an M0, M1, or M2 model. One ADR may refer to several model elements, but it should identify one primary subject. If it makes independently changeable decisions about subjects at different levels, those decisions should be represented by linked ADRs or explicitly modelled as separate decision subjects.

The architecture must permit a product choice to change without changing a higher-level product-independent requirement, provided the replacement realization satisfies that requirement.

## 2. Provisional modelling levels

The following mapping is a working proposal using conventional MOF M3/M2/M1/M0 vocabulary. It is not a claim that Issues #12 or #83 have accepted these definitions. Exact terminology and conformance semantics remain subject to the accepted modelling foundation.

| Level | Working meaning | Déesse-oriented example |
|---|---|---|
| **M3** | Meta-metamodel / modelling-language foundation: defines how metamodels and their conformance are expressed. | The shared modelling foundation eventually selected through the relevant metamodel work. |
| **M2** | Metamodel: defines types, relationships, constraints, and semantics used to construct architecture models. | An architecture metamodel defining RuntimeRequirement, RealizationModel, DeploymentInstance, ExternalSpecificationReference, ConformanceClaim, and ConformanceEvidence. |
| **M1** | Model conforming to an M2 metamodel. It can express product-independent requirements or reusable, versioned product-specific realization/deployment descriptions. | A Déesse architecture model specifying a runtime contract; a realization model binding that contract to a particular Quarkus release and configuration. |
| **M0** | Concrete instance of model elements in a particular environment. | A specific deployed Déesse runtime, with its concrete distribution, effective configuration, infrastructure, and observed state. |

### 2.1 M1 is not “profile”, and M0 is not “implementation”

MOF levels describe instantiation relationships, not a ranking of abstraction, volatility, or product specificity.

- A reusable product-selection policy or realization description is an M1 model.
- A binding in a particular realization model to a specific product release is still model content at M1.
- The concrete deployed runtime and its actual configuration/state are M0 instances.
- A product name appearing in an ADR does not establish the ADR subject's MOF level.
- A product-independent requirement may refer to an external standard or specification. Product independence does not mean standards independence.

### 2.2 Worked runtime example: Jakarta EE, Quarkus, and Open Liberty

This is a **worked modelling example, not an accepted Déesse runtime decision**. It uses a concrete candidate contract so the relationships can be reviewed. The candidate is drawn from the subject matter of proposed ADR-0021 / Issue #39; that proposal remains unaccepted. The example must not be read as accepting ADR-0021, selecting a production runtime, or asserting that a named Quarkus release conforms to a full Jakarta EE platform profile.

**Illustrative M1 architecture requirement (candidate):**

- Portability contract: Jakarta EE 10 Web Profile as the specification baseline.
- Portable application API scope: CDI, Jakarta REST, Jakarta Persistence, Jakarta Transactions, Jakarta Validation, JSON-B and JSON-P, at the versions included in that selected platform baseline.
- Déesse-specific constraints: application database access uses Jakarta Persistence/JPA exclusively; portable domain and application modules do not depend on Quarkus-specific APIs, extensions, build-time behaviour, or persistence-provider APIs; runtime-specific features are isolated behind Déesse-owned ports/adapters.
- Compatibility requirement: the same portable application modules must be exercised on Quarkus and on at least one independent full Jakarta EE application-server implementation. Compatibility tests must exercise the actual persistence providers and a production-representative relational database; an in-memory database alone is insufficient.
- Any MicroProfile API is an additional, separately versioned capability requirement, not silently included in the Jakarta EE contract.

The exact platform/API version selection and any deviation from this illustrative candidate require their own authorized architecture decision. The candidate API list is a scope for this example, not proof that every listed API is supported by a particular product release.

**M2 architecture metamodel:** Defines RuntimeRequirement, Capability, RealizationModel, DeploymentInstance, ExternalSpecificationReference, ConformanceClaim, ConformanceEvidence, and constraints on their valid relationships and evidence.

**M1 architecture model:** Contains the product-independent runtime requirement above, identified by stable subject ID and immutable revision. It references the exact external specification edition/profile and records the API/capability scope and Déesse-specific constraints.

**M1 Quarkus realization model:** Binds the requirement to a named Quarkus release, extension set, build/configuration profile, packaging strategy, supported API subset, limitations, and compatibility evidence. It does **not** claim Quarkus is a full Jakarta EE application-server implementation. Support for individual Jakarta APIs is not equivalent to full-platform conformance.

**M1 Open Liberty realization model:** Binds the same requirement revision to a named Open Liberty release, its supported Jakarta EE level/profile, configuration, and evidence. The exact release and platform level must be pinned when the realization proposal is made; this example does not assert them.

**M0 deployment instances:** Actual Quarkus and Open Liberty deployments, each with a concrete build, effective configuration, environment, database/provider versions, and observed state. Each deployment instantiates its corresponding M1 realization model.

A Quarkus-to-Open-Liberty replacement changes the M1 realization model and the M0 deployment instances, but not the product-independent M1 requirement, provided the alternative satisfies the same requirement revision. If no realization can meet the pinned requirement, the choices are to select another realization or propose an explicit change to the M1 requirement. The requirement must not be weakened silently to accommodate a selected product.

## 3. Separate ADR records from architecture subjects

The workflow must distinguish:

1. **ADR record:** process artifact recording a proposal, rationale, review, decision, authorization, and lifecycle.
2. **Decision subject:** architecture model, metamodel element, requirement, realization model, or concrete instance affected by the decision.
3. **Conformance context:** the exact metamodel/model/specification revisions and evidence against which the subject is defined or assessed.

The ADR record identifies its primary subject by stable identity and exact revision. Those fields describe the subject; they do not turn the ADR document itself into a MOF model.

### 3.1 Subject identity and revision

A subject requires:

- a stable, globally unique subject identifier within a declared namespace/owner;
- an immutable revision identifier for each content revision;
- a subject kind and, where established, its MOF level;
- the exact metamodel revision to which a model subject conforms;
- explicit lifecycle state and provenance.

Changing the content of a subject creates a new immutable revision under the same subject identity when it is the same continuing subject. Creating a semantically distinct subject creates a new identity. A revision identifier must never be reused. The concrete identifier syntax and namespace authority are implementation decisions for the accepted metamodel/process foundation; until then, migration records must use stable provisional IDs and mark the namespace scheme provisional.

### 3.2 When to split an ADR

Split a source ADR into linked decision records when two or more candidate subjects can be independently:

- accepted or rejected;
- revised/versioned;
- superseded without superseding the other subject;
- implemented or realized on different schedules; or
- assessed against different conformance/evidence criteria.

Do not split solely because a product is mentioned as an example or context. Keep one ADR when the subjects form one inseparable decision whose acceptance, revision, and supersession must occur together. Record the rationale for either choice. A split must preserve source provenance and must not imply acceptance of any successor.

## 4. Model conformance and external-specification claims

Three concepts must not be conflated:

1. **MOF model conformance:** a model conforms to the metamodel that defines its language.
2. **Architecture requirement satisfaction:** a realization is assessed against a requirement in an architecture model.
3. **External specification/product claim:** a product release or realization claims support for a named external specification, profile, API, or capability scope.

### 4.1 MOF conformance

The typed `conforms-to` relationship is reserved for whole-model/metamodel conformance:

- M1 model → M2 metamodel;
- M2 metamodel → M3 foundation.

It does not express M0 instance membership. An M0 object is an instance of an M1 classifier/model element, represented by `instantiates`.

### 4.2 External specification and product claims

The M2 metamodel should provide at least these subject types:

- **ExternalSpecificationReference:** an identified external specification/contract edition, including version, profile, API/capability scope, source provenance, and applicable errata where relevant.
- **ConformanceClaim:** a scoped, attributable claim relating a named product/release or M1 realization model to an ExternalSpecificationReference and/or an explicit subset of its requirements.
- **ConformanceEvidence:** an immutable evidence record with type, artifact identity/version, provenance, integrity metadata, scope, result, assessor, date, and environment assumptions.

A ConformanceClaim is not a MOF `conforms-to` edge. It is an evidence-bearing model element that links a product/release or realization model to an external specification reference. Its target and scope must be explicit. A product can claim support for a subset of APIs without claiming full platform conformance.

Evidence types may include vendor statements, formal certification where applicable, documented compatibility matrices, compatibility-test results, and integration-test results. The evidence type must be appropriate to the claim. A passing application test suite does not prove conformance to an entire platform specification.

### 4.3 Claim lifecycle

Claims and evidence are versioned and immutable. A claim must record:

- the exact requirement and external-specification revisions;
- product name and exact release/build, or exact realization-model revision;
- evidence artifact IDs and immutable versions;
- scope, exclusions, known limitations, and environment assumptions;
- result, assessor, date, and any validity/reassessment condition;
- status: proposed, assessed, valid, invalidated, withdrawn, or superseded.

Reassessment is required when a relevant product release/build, extension, configuration, dependency, external specification/erratum, requirement revision, test/evidence artifact, or environment assumption changes. A claim may have an explicit validity period where appropriate, but expiry does not replace event-triggered reassessment. Withdrawal and invalidation preserve the historical claim and reason; they do not delete evidence. Evidence reuse is allowed only when version, scope, configuration, environment, provenance, and validity are demonstrably compatible.

## 5. Typed relationship semantics

The following is a proposed semantic baseline. It is more precise than v2 but remains subject to validation against the accepted M3/M2 foundation before implementation.

| Relationship | Domain → range | Semantics and constraints |
|---|---|---|
| **instantiates** | Model element/object at level N → its classifier/model element at the immediately higher level N+1 | Instance-of relationship. Used for M1 element→M2 classifier and M0 instance→M1 classifier. Exact classifier revision required. It does not mean whole-model conformance. |
| **conforms-to** | M1 model→M2 metamodel; M2 metamodel→M3 foundation | Whole-model conformance to the exact target metamodel/foundation revision. It does not apply to M0→M1. |
| **realizes** | M1 realization model→M1 architecture requirement/model element | The realization model provides a product-specific design/binding that implements the identified architecture requirement. It is not instance-of and does not by itself prove satisfaction. |
| **satisfies** | M1 realization model→M1 requirement | An evidence-backed assessment that the realization meets the named requirement revision within a declared scope. One realization may satisfy multiple requirements; one requirement may be satisfied by multiple realizations. Each claim is separately scoped and evidenced. |
| **refines** | M2 metamodel element/model→M2 element/model; M1 model element/model→M1 element/model | Adds detail or specialization while preserving the target's applicable constraints. Refinement must not silently weaken a mandatory constraint; any weakening requires an explicit decision path. |
| **depends-on** | Versioned architecture subject→versioned architecture subject | The source requires the target for valid interpretation or application. Direction: source depends on target. It is normative, not a contextual mention. The target revision is exact. The normative subject-dependency graph is acyclic; cycles are rejected and must be resolved by modelling a common subject or removing the dependency. |
| **references** | ADR record or subject→any cited artifact/record/subject | Informational association only. No normative dependency, conformance, realization, or acceptance is implied. |
| **supersedes-record** | New ADR record→earlier ADR record | Replaces the earlier decision record within an explicitly stated scope. It does not automatically supersede the subject or all subject revisions. |
| **supersedes-subject-revision** | New subject revision/subject→earlier subject revision/subject | Replaces the identified subject revision within an explicit scope. It does not imply that the ADR record itself is superseded. |

**Removed:** `defines`. Its proposed meaning duplicated the inverse navigation of `instantiates`. The inverse can be derived from the asserted instance-of relationship; it must not be separately asserted as an independently mutable edge.

### 5.1 Relationship cardinality and version rules

- Every relationship endpoint identifies a stable subject/record ID and an immutable revision, not merely a mutable name or “latest” pointer.
- `instantiates` has exactly one classifier target for each typed instance. A model element may have many instances.
- `conforms-to` has exactly one metamodel/foundation target per model revision. A model may have multiple conformance claims only where the metamodel explicitly supports multiple compatible profiles; those profiles must be represented as distinct, versioned targets rather than ambiguous multi-target conformance.
- `realizes` may connect one realization model to one or more explicitly identified requirements; the relation does not assert satisfaction.
- `satisfies` is many-to-many, but every source-requirement pair requires its own scoped claim and evidence.
- `refines` may have multiple refinements of a target. Conflicting refinements are not resolved by relationship order; explicit constraints and decision records govern.
- `depends-on` is subject-to-subject only. Record-level contextual links use `references`. The normative dependency graph is directed and acyclic.
- `supersedes-record` and `supersedes-subject-revision` are distinct and require explicit scope, reason, and target revision. Neither is inferred from a changed file or a new ADR number.

The process metamodel may later add record-specific relationship types if necessary. This proposal does not overload subject relationships to represent workflow participation, approval, or review.

## 6. Worked authorization example (source ADR-0006 / Issue #24)

ADR-0006 describes product-independent authorization requirements while leaving policy-engine selection and implementation of a complete authorization service out of scope. The following is illustrative, not a classification or acceptance of the existing proposal.

- **M2 architecture metamodel:** defines Principal, Identity, Authentication, AuthorizationPolicy, Permission, ResourceScope, ProcessRole, AuditEvent, and SeparationOfDutiesConstraint, with valid relationships and semantics.
- **M1 Déesse architecture model:** requires separation of authentication from authorization; distinguishes process roles from technical permissions; supports scope-aware authorization; preserves policy precedence; and retains attributable audit history.
- **M1 realization model:** describes a particular product/provider/policy-engine arrangement, integration contract, version, policy mapping, and conformance evidence.
- **M0 deployment instance:** the actual running authorization components, deployed policy/configuration, connected identity provider, and observed enforcement state in a particular environment.

A change to the M1 realization model can replace a policy engine without changing the M1 architecture model if the new realization satisfies the same requirement revision. A change to the authorization requirement is a separate M1 decision. A change to the types or semantics of Principal, Permission, or policy constraints may require an M2 metamodel change. The migration must inspect ADR-0006's exact source and decide whether its subjects are independently changeable; this example does not pre-judge that disposition.

## 7. Change propagation, invalidation, and historical interpretation

A change to a model or metamodel must not silently leave downstream models or claims appearing valid. Change impact is assessed against exact revisions and typed relationships.

### 7.1 M2 change impact

A new M2 metamodel revision triggers impact analysis for every M1 model revision that conforms to or depends on the changed metamodel elements. The analysis identifies affected M1 elements, constraints, realizations, evidence, and M0 instances. Existing M1 revisions remain historically interpretable against the exact M2 revision they originally conformed to; they do not silently become instances of the new metamodel revision.

A new M2 revision does not automatically rewrite or supersede M1 models. Each affected M1 model must be assessed and either:
- shown to remain compatible under an explicitly defined compatibility rule;
- revised into a new immutable M1 revision and revalidated; or
- marked incompatible/deprecated/withdrawn through an authorized decision.

### 7.2 M1 requirement change impact

A change to an M1 architecture requirement triggers impact analysis of all realization models, `realizes` relationships, `satisfies` claims, external-specification claims, evidence, and M0 deployments that depend on the affected requirement.

Affected `satisfies` assessments and conformance claims are marked **invalidated pending reassessment** where the change could alter their result. They are not silently carried forward as valid. The prior assessment and evidence remain immutable and historically visible.

A requirement change does **not** automatically supersede a realization-model decision. Supersession occurs only through an explicit `supersedes-record` or `supersedes-subject-revision` relationship with a stated scope. Invalidation means that an earlier claim can no longer be relied upon without reassessment; supersession means that an identified decision or subject revision has been replaced. These are different events.

### 7.3 M1 realization and M0 deployment changes

A realization-model revision triggers reassessment of the requirements it realizes/satisfies and of evidence that names the prior realization revision. A new M0 deployment instance must identify the exact M1 realization revision it instantiates.

Changes to effective M0 configuration, runtime build, infrastructure, database/provider, or environment trigger reassessment of the runtime observations and any evidence whose assumptions are affected. They do not automatically change the M1 requirement or realization model. If the deployment no longer matches its realization model, it is nonconforming to that realization description until corrected or the realization model is explicitly revised.

### 7.4 Historical and dependency integrity

- Every claim and relationship is bound to immutable endpoint revisions.
- Historical records are never rewritten to point to a newer revision.
- Impact analysis records affected and unaffected dependants, rationale, assessor, date, and resulting actions.
- Normative `depends-on` edges are acyclic. A change to a target triggers impact analysis of its transitive dependants.
- Informational `references` do not trigger normative invalidation, though a reference may warrant human review.
- A conformance or satisfaction claim may be invalidated without superseding its ADR or subject. Supersession requires an explicit decision record.

## 8. Lifecycle, risk, review, authority, and M0 governance

MOF level does not determine proposal lifecycle state, risk classification, acceptance authority, review-gate applicability, or review depth.

- All work on Déesse itself remains subject to the temporary bootstrap review gate.
- Risk is assessed from impact, blast radius, reversibility, security/trust implications, and governance consequences—not inferred from M0/M1/M2.
- No M0 change receives an automatic routine-supersession exemption.
- A product or deployment replacement may be high-risk; a narrow metamodel clarification may also be high-risk because it changes architecture/governance semantics.
- Review recommendation, product acceptance, decision-point approval, and implementation authorization remain distinct.
- The current absence of a formal ADR acceptance role/decision-point rule remains explicit. This proposal does not invent one.

**M0 operational path:** This proposal does not require every runtime observation or ordinary operational event to become an architecture ADR. Such events may be recorded as M0 instances, operational changes, and evidence under a separately established and authorized deployment/operations process. However, this proposal creates no exemption from the bootstrap gate. Until an applicable operational process and its authority are established, any change to Déesse itself remains subject to the gate as written. A change that alters a governed M1 requirement, M1 realization, M2 metamodel, trust boundary, or architecture decision must be assessed through the relevant decision workflow; it cannot be disguised as routine M0 maintenance.

For high-risk work, implementation remains blocked until an appropriately qualified independent reviewer has reviewed the exact immutable proposal revision, blocking findings are resolved or formally dispositioned by an authorized risk-accepting authority, and the owning authority records separate explicit implementation authorization.

## 9. Migration of the 23 existing ADR proposals

The 23 current proposals (ADR-0001 through ADR-0023, Issues #19 through #41) are source material for migration. They are not an accepted architecture baseline and do not become normative dependencies merely by being inventoried.

### 9.1 Migration sequence and precondition

Normative migration, classification, conformance claims, and dependency validation must wait until the required M3/M2 foundation and relevant process-side record semantics are accepted through their proper governance path. Before that point, the project may prepare non-normative inventories and draft mappings clearly marked provisional/unresolved; these do not alter source status or create normative model edges.

The source baseline must be pinned before migration: capture each source issue's exact body, issue number, title, status, relevant metadata, and retrieval timestamp in a commit-addressed snapshot or equivalent immutable artifact. Record the source revision/hash. Later edits to an issue do not silently change the migration baseline; a deliberate baseline update requires a new migration revision.

### 9.2 Migration procedure

1. **Pin and preserve:** capture immutable source snapshots and provenance for all 23 proposals.
2. **Identify subjects:** determine the model element, model, metamodel element, requirement, realization model, or concrete instance affected by each decision.
3. **Determine level and context:** assign a level only where the accepted metamodel and subject semantics support it. Otherwise record “unresolved” and the missing definition/evidence.
4. **Apply the decomposition test:** split only where candidate subjects can be independently accepted/rejected, revised/versioned, superseded, realized, or assessed. Record why a source is split or kept whole.
5. **Map overlaps:** identify existing proposals that address related subject semantics; use the mapping in §9.4 and do not silently duplicate, absorb, or pre-empt them.
6. **Create successor proposals:** each successor uses the authorized workflow and records source provenance, subject identity/revision, level or unresolved rationale, conformance context, and typed relationships.
7. **Reassess relationships:** classify each old cross-reference as a typed normative dependency, conformance/realization/satisfaction relationship, supersession, refinement, or informational reference. Do not inherit dependency semantics from prose.
8. **Review and decide individually:** successors remain Proposed until separately reviewed and accepted through an established authority route. Drafting a successor does not change the source proposal's status.
9. **Reconcile:** produce a complete 23/23 source-to-successor traceability matrix, including deferred, withdrawn, duplicate, unresolved, and merged sources. No source may disappear from the accounting.
10. **Retire old workflow only after reconciliation:** retain source history and links to successor records. Any retirement or status change requires its own authorized action.

### 9.3 Identity, numbering, and idempotency

Preserve ADR-0001 through ADR-0023 and Issues #19 through #41 as immutable historical identities. Do not renumber, repurpose, or reuse them.

Successor proposals receive new sequential ADR numbers under the existing architecture README rule. Allocate numbers in one controlled migration allocation ledger/change, not independently by parallel migrators. The authorized migration owner (to be designated by the owning authority; not invented by this proposal) records each reservation and checks active/historical ADR files, open ADR issues, and open PRs. An open proposal reserves its number. Each successor receives its own number; a split source may produce multiple successors. A source number is never reused, including when its source is withdrawn or decomposed.

Migration operations must be idempotent: rerunning the same migration revision against the same pinned source baseline must not create duplicate successor records, allocate new numbers, or change dispositions. Existing outputs are reconciled by stable source/subject IDs and migration revision. Any changed source baseline or changed mapping requires a new migration revision and explicit reconciliation, not an in-place reinterpretation.

### 9.4 Non-prejudicial overlap mapping

The following existing proposals overlap with concepts in this proposal. This mapping is for migration coordination only; it does not accept, reject, merge, supersede, or classify any source proposal.

| Existing proposal | Existing subject matter | Relationship to this proposal | Migration safeguard |
|---|---|---|---|
| **ADR-0021 / Issue #39** | Quarkus as preferred runtime; strict Jakarta EE portability; Open Liberty as mandatory second-runtime CI target; JPA-only application data access; compatibility tests. | Provides source material for the runtime example and candidate architecture requirements/realization concepts. | Do not restate Quarkus-first or any specific runtime selection as accepted by #93. Preserve the source proposal's status and provenance. Any successor must identify which requirement/realization subjects it addresses and whether it is a decomposition, refinement, or separate proposal. |
| **ADR-0014 / Issue #32** | Common metamodel for source statements, requirements, obligations, controls, recommendations, guidance, provenance, refinement, allocation, tailoring, and verification. | Overlaps with requirement and control subject types and their relationships. | Do not create a competing requirements/controls metamodel or duplicate stable-ID/provenance semantics. Determine whether the architecture subject metamodel consumes, specializes, references, or defers to the eventual accepted #32 outcome. |
| **ADR-0017 / Issue #35** | Evidence, verification, approvals, conformity claims, validity, reproducibility, provenance, and evidence reuse. | Overlaps directly with ConformanceClaim and ConformanceEvidence lifecycle. | Do not create a second evidence lifecycle under a different name. The eventual accepted evidence model should own or define these semantics; #93 may reference or constrain its use for architecture conformance. Preserve #35's source status and avoid pre-judging its fate. |

For each overlap, migration records must state whether the relationship is shared subject, refinement, dependency, reference, or unresolved. If two source proposals are duplicate at the subject level, retain both source identities/provenance and create one successor only when an authorized migration decision explains the consolidation and records both origins. Do not silently drop either source.

### 9.5 Traceability matrix

At minimum:

| Field | Required content |
|---|---|
| Source | Existing ADR number and issue number |
| Source baseline | Exact snapshot/hash and capture metadata |
| Decision subject | Metamodel element, model, requirement, realization model, or concrete instance |
| Subject identity/revision | Stable provisional or accepted ID and immutable revision |
| Target level | M3, M2, M1, M0, or unresolved with reason |
| Successor proposal(s) | New ADR number(s) and issue link(s), if any |
| Typed relationships | Relationship type and exact versioned endpoints |
| Overlap mapping | Related ADR source(s), disposition, and rationale |
| Disposition | Re-proposed, decomposed, merged, duplicate, withdrawn, deferred, or justified alternative |
| Acceptance state | Proposed until separately reviewed and accepted |

The migration is not complete until all 23 sources have a documented disposition and complete provenance.

### 9.6 Template, issue form, and index synchronization

Any later implementation that changes the canonical ADR template must update or explicitly reconcile the bootstrap GitHub ADR issue form in the same authorized change. The Markdown template remains canonical and the issue form remains its bootstrap adaptation. The architecture index and lifecycle guidance must be updated consistently. No template, issue form, index, ADR, or workflow change is authorized by this proposal.

## 10. Implementation boundary

This proposal authorizes no implementation. If reviewed and separately authorized, a later implementation plan may cover:

- process-side ADR record schema and lifecycle;
- architecture-side subject/metamodel representation and versioned relationships;
- external specification references, conformance claims, and evidence lifecycle;
- impact analysis and invalidation records;
- canonical ADR template and synchronized bootstrap issue form;
- architecture index and lifecycle guidance;
- structured typed relationships and traceability;
- immutable source snapshots and migration allocation ledger;
- idempotent migration of all 23 proposals;
- validation checks enforceable from structured data.

No current ADR issue, ADR file, template, issue form, architecture index, process metamodel document, or source code is changed by this proposal.

## 11. Acceptance criteria

- [ ] ADR record, decision subject, and conformance context are distinct.
- [ ] M3/M2/M1/M0 describe modelling/instantiation levels, not principle/profile/implementation categories.
- [ ] Product-specific realization models are correctly M1; concrete deployment instances are M0.
- [ ] The runtime example is concrete but explicitly illustrative and non-normative.
- [ ] External specification/product claims are distinct from MOF `conforms-to`.
- [ ] `conforms-to` is restricted to whole-model M1→M2 and M2→M3 conformance.
- [ ] `instantiates` expresses instance-of to an exact classifier at the immediately higher level.
- [ ] `realizes` expresses M1 realization-model to M1 requirement; it does not duplicate instance-of.
- [ ] `satisfies` is an evidence-backed, scoped M1 realization-to-requirement assessment.
- [ ] `defines` is removed; inverse navigation is derived from `instantiates`.
- [ ] Relationship domains, ranges, directions, cardinalities, version binding, and cycle policy are explicit.
- [ ] M2/M1/M0 change propagation and conformance invalidation are distinct from supersession.
- [ ] Evidence claims are versioned, attributable, scoped, and subject to revalidation/withdrawal.
- [ ] Subject identity/revision and ADR decomposition rules are operationally defined.
- [ ] Migration maps overlaps with ADR-0021/#39, ADR-0014/#32, and ADR-0017/#35 without pre-judging their status.
- [ ] Migration pins immutable source snapshots, preserves all 23 identities/statuses, allocates successor numbers once, and is idempotent.
- [ ] M0 operations receive no implicit bootstrap-gate exemption.
- [ ] Issues #12 and #83 remain proposals; no acceptance or normative dependency is implied.
- [ ] No implementation or existing governance artifact is changed by this proposal.
- [ ] The exact immutable v3 revision receives the required independent review and separate explicit implementation authorization before implementation.

## 12. Remaining questions for review

1. Does the proposed relationship set fit the eventual accepted M3/M2 foundation, especially instance-of, model conformance, realization, and evidence-backed satisfaction?
2. Should the accepted evidence model from #35 own ConformanceClaim/ConformanceEvidence, with #93 only defining their architecture-specific use?
3. Should requirements/control subjects from #32 be the canonical source types used by the architecture metamodel?
4. Is the M0 operational path sufficiently clear without inventing an exemption from the bootstrap gate?
5. Does the Jakarta EE 10 Web Profile candidate and stated API scope provide a useful worked example without pre-empting ADR-0021?
6. Should the architecture metamodel be distinct or a constrained extension/profile of a broader metamodel once the shared M3 foundation is accepted?

## 13. Risk, participation, and bootstrap gate

**Risk: High.** This proposal changes architectural decision governance and introduces model-level, conformance, realization, evidence, and migration semantics.

The Developer is ChatGPT GPT-6, operated by Heiko Jakob, acting in the Developer contribution capacity. The operating relationship is disclosed. Any review by this model or another model/tool operated by Heiko Jakob is second-opinion evidence only and cannot satisfy the independent-review requirement.

Implementation remains blocked until:

1. An appropriately qualified independent Reviewer, not operated or directed by Heiko Jakob, reviews this exact immutable proposal revision.
2. Blocking findings are corrected or formally dispositioned by an authorized risk-accepting authority, with evidence linked to the exact revision.
3. The owning authority records separate explicit implementation authorization identifying the exact revision, successful review, authorized scope, risk classification, conditions, and accepted residual risks.

No issue label, second-opinion report, PR approval, merge permission, proposal commit, or automated check substitutes for these requirements.

This is a proposal-only preparation artifact. It does not amend Issue #93, change any ADR proposal, implement the workflow, accept any model or decision, or authorize implementation.
