# Issue #93 — MOF-based ADR workflow and migration proposal (v7)

**Status:** Proposal only — second-opinion revision; not accepted and not authorized for implementation  
**Revision:** v7  
**Review base:** v6 commit `378c99c9e42aa360438dfa684ea4ace8284abf88f3b38b172b0a776d3c9b7f43`  
**Work item:** [Issue #93](https://github.com/heiko-jakob/deesse/issues/93)  
**Risk:** High — architecture and governance model change

## Revision history and v3 review disposition

- **v1:** Introduced the subject-based MOF approach and separated ADR lifecycle from MOF level.
- **v2:** Clarified M1/M0, process-side ADR records, typed relationships, conformance evidence, and migration.
- **v3:** Added version-bound relationships, change propagation, external specification claims, a runtime example, and migration coordination.
- **v4:** Resolved the principal v3 findings by introducing first-class satisfaction and conformance claims, clarifying relationship cardinalities and supersession, separating specialization from refinement, operationalizing identity/decomposition, correcting the Jakarta EE example's scope, and clarifying ownership and propagation.
- **v5:** Corrects `satisfies` derivation and assessment-result semantics; defines claim identity, reassessment, supersession, and conflict handling; introduces first-class instance-validity assessments; clarifies deployment-level instantiation and mechanically checkable product-coupling constraints; corrects Jakarta EE terminology; and records the required Issue #93 scope-alignment step.
- **v6:** Defines explicit lifecycle and effective-claim rules for external conformance claims and instance-validity assessments; formalizes partial-satisfaction findings; makes product-dependence classification criteria and ownership explicit; and clarifies assessment-scope terminology and the distinct result vocabularies.
- **v7:** Corrects stale revision references; records the completed Issue #93 scope alignment; and distinguishes the derived external-claim status `indeterminate` from the assessment result `inconclusive`.

The v3 reviews are treated as technical findings, not votes. Muse (Muse Spark) recommended approval with two low-severity recommendations. The Copilot SDK review recommended changes, identifying four blocking findings and eleven additional findings. Both reviews disclosed operation by Heiko Jakob and therefore constitute second-opinion evidence only, not formal independent review.

### Consolidated v3 finding disposition

| v3 finding | v4 disposition |
|---|---|
| F-01 — contradictory `conforms-to` cardinality and terminology collision | **Resolved:** exactly one conformance target per model revision; “MOF conformance relation” is distinguished from external `ConformanceClaim`. |
| F-02 — seven APIs ambiguously presented as Web Profile baseline | **Resolved:** the seven APIs are explicitly a Déesse-scoped subset of Jakarta EE 10 Web Profile; versions are pinned and all other required Web Profile components are explicitly out of scope. |
| F-03 — no first-class satisfaction claim; M0 observation type absent | **Resolved:** introduces `SatisfactionClaim` and `RuntimeObservation`; the `satisfies` view is derived from valid claims. |
| F-04 — subject supersession endpoints allow different subjects | **Resolved:** subject-revision succession is restricted to two revisions of the same stable subject identity, with explicit cardinality. |
| F-05 — refinement preservation and specialization unclear | **Resolved:** separates metamodel classifier specialization from model refinement and defines a constraint-entailment criterion. |
| F-06 — immutable claim conflicts with mutable status | **Resolved:** claim content is immutable; lifecycle status is derived from append-only assessment and transition events. |
| F-07 — dependency cycles unjustified; product-coupling and propagation gaps | **Resolved:** gives the acyclicity rationale, prohibits product-independent requirements depending on product-specific realizations, and defines propagation by relationship type. |
| F-08 — subject identity and split test not operational | **Resolved:** provides an identity-preservation criterion, a decision procedure, and worked split/keep examples. |
| F-09 — #32/#35 ownership conflicts with newly defined types | **Resolved:** marks shared concepts as provisional placeholders; defines ownership and specialization boundaries conditional on accepted #32/#35 outcomes. |
| F-10 — #12/#83 M3/M2 compatibility not examined | **Partially resolved / intentionally open:** records the JSON-Schema/MOF-conformance question and keeps the architecture M2 provisional pending the accepted foundation. This blocks implementation, not independent review of the proposal. |
| F-11 — compatibility, invalidation triggers, and M0 instantiation validity incomplete | **Resolved:** adds minimum compatibility assessment, default invalidation for semantic changes, and separates structural instantiation from instance validity. |
| F-12 — external claim scope and claimant ambiguous | **Resolved:** distinguishes whole-specification from scoped-subset claims and defines product-release and external-artifact references. |
| F-13 — version binding overgeneralized to `references` | **Resolved:** normative relationships require exact revisions; informational references require capture metadata and a revision only where available. |
| F-14 — process concepts mixed into architecture M2 example | **Resolved:** process concepts are referenced across metamodel boundaries, not declared as architecture-M2 types. |
| F-15 — traceability matrix omits conformance context; primary subject rule inconsistent | **Resolved:** primary subject is mandatory subject to a documented multi-subject exception; traceability includes conformance context. |

## 1. Purpose and governing idea

The ADR workflow must record what model subject a decision changes, the subject's modelling level and conformance context, and its typed relationships to other subjects. This is not a classification of ADR documents into principle/profile/implementation categories.

> The MOF level belongs to the decision subject and its modelling context, not to the ADR document, title, named technology, or apparent importance of the decision.

An ADR is a governance/process record, not automatically an M0, M1, or M2 model. Each ADR must identify one primary decision subject. A multi-subject exception is allowed only where the subjects form one inseparable decision under the procedure in §3.2; all affected subjects must still be enumerated.

The architecture must permit a product choice to change without changing a higher-level product-independent requirement, provided the replacement realization satisfies the same requirement revision.

### 1.1 Issue #93 scope alignment

The v4 reviews identified a material divergence between the original Issue #93 wording (ADR-document classification into principle/profile/implementation, a 23-source classification table, template metadata, per-layer lifecycle, and dependency-direction rules) and the subject-based MOF proposal developed in v1–v6. This v7 retains the subject-based architecture because MOF level belongs to the decision subject, not the ADR record. The original classification-specific deliverables have now been explicitly dispositioned in [Issue #93](https://github.com/heiko-jakob/deesse/issues/93), which records the agreed change in solution direction. The dispositions are: replace ADR-document layer classification with subject-level MOF modelling; withdraw the 23-row classification table as a classification deliverable while retaining the 23-source inventory as migration/traceability input; defer/withdraw `mof_layer`/`class` ADR-template metadata; and replace per-layer lifecycle and dependency-direction rules with subject, relationship, risk, and bootstrap-gate semantics. This v7 does not claim that any existing ADR has been accepted or reclassified, and it does not authorize implementation.

## 2. Provisional modelling levels

The following mapping uses conventional MOF M3/M2/M1/M0 vocabulary. It is provisional and does not claim that Issues #12 or #83 have accepted these definitions.

| Level | Working meaning | Déesse-oriented example |
|---|---|---|
| **M3** | Meta-metamodel / modelling-language foundation: defines how metamodels and their conformance are expressed. | Shared modelling foundation, still subject to the #12/#83 outcome. |
| **M2** | Metamodel: defines types, relationships, constraints, and semantics used to construct architecture models. | Provisional architecture metamodel for requirements, realizations, deployments, claims, and evidence. |
| **M1** | Model conforming to an M2 metamodel. May describe product-independent requirements or reusable, versioned product-specific realization models. | Déesse runtime contract; a Quarkus realization model binding that contract to a specific release/configuration. |
| **M0** | Concrete instances of model elements in a particular environment. | A deployed Déesse runtime with concrete build, effective configuration, infrastructure, and observed state. |

MOF levels describe modelling and instantiation, not abstraction, volatility, product specificity, or implementation status. A product-specific realization model is M1; its concrete deployment is M0. Product independence does not mean standards independence.

### 2.1 Architecture metamodel status and shared foundation

The architecture M2 described here is a **provisional domain metamodel proposal**, not an accepted parallel foundation. Its final relationship to the process metamodel and shared M3 is deliberately undecided.

Issue #83's candidate M3 approach includes a self-describing meta-schema such as JSON Schema. Before implementation, the accepted foundation must establish whether that mechanism expresses MOF-style model/metamodel conformance or only structural document/schema validation. JSON Schema validation alone must not be called MOF conformance unless the accepted semantics explicitly justify that mapping.

The eventual architecture domain may be:
- a separate M2 metamodel conforming to the shared M3;
- a profile or constrained extension of an accepted process M2; or
- another explicitly justified arrangement.

This proposal does not choose among these. The architecture M2 and all types below remain provisional until the shared foundation and ownership boundaries are accepted.

### 2.2 Worked runtime example: Jakarta EE, Quarkus, and Open Liberty

This is a **worked modelling example, not an accepted Déesse runtime decision**. It is drawn from proposed ADR-0021 / Issue #39, which remains unaccepted.

**Reference specification:** Jakarta EE 10 Web Profile. Its required-component set is the external reference baseline. The Déesse contract below is explicitly a **scoped subset** of that profile, not a claim of full Web Profile conformance.

**Illustrative Déesse portable application API subset:**

| API | Version in Jakarta EE 10 Web Profile |
|---|---:|
| CDI | 4.0 |
| Jakarta RESTful Web Services | 3.1 |
| Jakarta Persistence | 3.1 |
| Jakarta Transactions | 2.0 |
| Jakarta Bean Validation | 3.0 |
| JSON-B | 3.0 |
| JSON-P | 2.1 |

The remaining required Web Profile components are outside this illustrative Déesse portable application contract: Jakarta Servlet 6.0, Jakarta Faces 4.0, Jakarta Server Pages 3.1, Jakarta WebSocket 2.1, Jakarta Security 3.0, Jakarta Authentication 3.0, Jakarta Concurrency 3.0, Jakarta Enterprise Beans 4.0 Lite, Jakarta Expression Language 5.0, Jakarta Interceptors 2.1, Jakarta Annotations 2.1, Jakarta Dependency Injection 2.0, Jakarta Debugging Support for Other Languages 2.0, and Jakarta Standard Tag Library 3.0. The Web Profile specification also contains additional requirements (including deployment, resource-injection, and JNDI-related requirements) that are not additional API components in this list; the seven-API Déesse subset does not claim to satisfy those profile-wide requirements.

This scope means only that Déesse's illustrative application contract selects seven APIs from the Web Profile's required-component set. It does **not** mean that a product supporting these seven APIs conforms to the full Web Profile. It also does not waive any legal or technical requirement that a selected product meet if the architecture decision later chooses full Web Profile conformance.

Additional Déesse constraints:
- Application database access uses Jakarta Persistence/JPA exclusively.
- Portable domain/application modules do not depend on Quarkus-specific APIs, extensions, build-time behaviour, or persistence-provider APIs.
- Runtime-specific features are isolated behind Déesse-owned ports/adapters.
- The same portable application modules are exercised on Quarkus and at least one independent full Jakarta EE application-server implementation.
- Compatibility tests use the actual persistence providers and a production-representative relational database; an in-memory database alone is insufficient.
- Any MicroProfile API is an additional separately versioned capability requirement, not silently included in this contract.

**M2 architecture metamodel (provisional):** Defines architecture-domain concepts and constraints, including RuntimeRequirement, Capability, RealizationModel, DeploymentInstance, ExternalSpecificationReference, ConformanceClaim, ConformanceEvidence, SatisfactionClaim, and RuntimeObservation. Shared requirement/evidence base concepts may instead be owned by #32/#35 as described in §4.4.

**M1 architecture model:** Contains the product-independent runtime requirement and exact API subset above, identified by stable subject ID and immutable revision. It references the exact external specification edition/profile and selected API revisions.

**M1 Quarkus realization model:** Binds the requirement to a named Quarkus release, extensions, build/configuration profile, packaging strategy, supported API subset, limitations, and evidence. It does not claim that Quarkus is a full Jakarta EE application-server implementation.

**M1 Open Liberty realization model:** Binds the same requirement revision to a named Open Liberty release, supported Jakarta EE level/profile, configuration, and evidence. No release conformance is asserted by this example.

**M0 deployment instances:** Actual Quarkus and Open Liberty deployments, each with a concrete build, effective configuration, environment, database/provider versions, and observed state. Each deployment structurally instantiates its corresponding M1 realization model.

A product replacement changes the M1 realization and M0 deployment instances, not the product-independent M1 requirement, provided the replacement satisfies the same requirement revision. If no realization can meet the requirement, select another realization or propose an explicit requirement change; do not silently weaken the requirement.

## 3. ADR records, decision subjects, and identity

The workflow distinguishes:
1. **ADR record:** proposal, rationale, review, decision, authorization, and lifecycle.
2. **Decision subject:** architecture model, metamodel element, requirement, realization model, or concrete instance affected.
3. **Conformance context:** exact metamodel/model/specification revisions and evidence against which the subject is defined or assessed.

An ADR must identify one primary subject and exact revision. If a single inseparable decision affects multiple subjects, it must enumerate all of them and explain why they cannot be independently decided. Subject metadata does not make the ADR document itself a MOF model.

### 3.1 Subject identity and revision

A subject has:
- a stable identifier in a declared namespace;
- immutable revision identifiers for content revisions;
- subject kind and, when established, MOF level;
- exact metamodel revision for a model subject;
- lifecycle state and provenance.

**Identity-preservation criterion:** retain the same subject identity only when the subject retains the same semantic referent and subject kind, and the change is a revision of that continuing referent. Create a new subject identity when the referent, responsibility, or semantic kind changes such that the old and new subjects could validly coexist as distinct subjects or have independent lifecycles. A change to constraints or realization details alone normally creates a new revision, not a new identity. A split into independently governed subjects creates new identities for the resulting subjects, linked to the source subject and provenance.

The exact identifier syntax and namespace authority remain implementation decisions for the accepted foundation. Until then, migration uses stable provisional IDs, clearly marked as provisional. Revision IDs are immutable and never reused.

### 3.2 ADR decomposition decision procedure

Apply these steps in order:

1. List each distinct decision assertion in the source ADR and identify its proposed subject.
2. Ask whether any pair of subjects could be accepted/rejected independently without making the other decision incoherent.
3. Ask whether either subject could be revised or superseded while the other remains valid and unchanged.
4. Ask whether either subject has a distinct conformance/evidence basis or realization lifecycle.
5. If any answer is yes, split the decisions into linked successor ADRs unless a documented invariant makes separate decisions invalid or incoherent.
6. If all answers are no, keep one ADR and document the invariant that makes the decision inseparable.
7. In either case, preserve source provenance and do not imply acceptance of any successor.

**Worked split example:** A source proposal both requires a product-independent Jakarta API subset and selects Quarkus as the preferred product. The API requirement can remain valid if Quarkus is replaced, and the product selection can change without changing the API contract. These are independently changeable subjects and should be represented by linked decisions.

**Worked keep-one example:** A proposal defines one indivisible authorization invariant whose principal, permission scope, and enforcement rule must be accepted and changed together because splitting any one would make the invariant semantically incomplete. Keep one primary subject, enumerate its constituent model elements, and record the inseparability rationale. If later evidence establishes independent lifecycle, split through a new authorized revision.

## 4. Conformance, satisfaction, claims, and evidence

The model distinguishes:
1. **MOF model conformance:** a model conforms to its defining metamodel.
2. **Architecture requirement satisfaction:** a realization is assessed against a requirement in an architecture model.
3. **External specification/product claim:** a product release or realization claims support for a named external specification, profile, API, or capability scope.

### 4.1 MOF model conformance

`conforms-to` is reserved for whole-model/metamodel conformance:
- M1 model revision → exactly one M2 metamodel revision;
- M2 metamodel revision → exactly one M3 foundation revision.

Each model revision has exactly one conformance target. If a model must be represented against a different metamodel/profile target, create a separately identified model revision or model variant with its own single target. Multiple compatible profiles must not be represented as multiple `conforms-to` targets on one model revision.

This MOF relationship is not an external product conformance claim. M0 instance membership is represented by `instantiates`, not `conforms-to`.

### 4.2 External specification claims

- **ExternalSpecificationReference:** immutable reference to a specification/contract edition, including publisher, title/identifier, version, profile, relevant API/capability scope, source URI, retrieval/capture date, source revision/hash where available, and applicable errata.
- **ProductReleaseReference:** immutable or version-pinned reference to a product, vendor, release/build, distribution, and relevant artifact identifiers.
- **ConformanceClaim:** an immutable claim record whose claimant is a ProductReleaseReference or exact M1 realization revision and whose target is one ExternalSpecificationReference. It declares exactly one scope kind: **whole-specification/profile** or **scoped subset**. A subset claim enumerates the included requirements/APIs/capabilities and exclusions. A subset claim must never be presented as full-profile conformance.
- **ConformanceEvidence:** immutable evidence artifact/record with type, artifact identity/version, provenance, integrity metadata, scope, result, assessor, date, and environment assumptions.

A claim is not a MOF `conforms-to` relation. Vendor statements, certification where applicable, compatibility matrices, compatibility tests, and integration tests may support claims only within their demonstrated scope. Application tests alone do not prove full platform conformance.

### 4.2.1 External conformance-claim lifecycle

External conformance claims use the same immutable-record and append-only lifecycle principles as other claims, while retaining their own assessment subject and scope. The assessment key is the tuple of (1) exact claimant identity and revision (ProductReleaseReference or M1 realization revision), (2) exact ExternalSpecificationReference revision, and (3) declared claim scope, including the scope kind and the exact included/excluded requirement or capability set. Two claims with different keys are not competing assessments and cannot supersede one another.

A ConformanceClaim result uses the closed vocabulary `conforms`, `does-not-conform`, `partially-conforms`, or `inconclusive`, assessed only against its declared scope. A claim is effective only when an authorized assessment in the accepted process-side lifecycle has selected it as the current claim for that exact key. The derived current status is one of:
- `unassessed`: no claim has been assessed;
- `supported`: the effective claim is valid and its result is positive for its complete declared scope;
- `not-supported`: the effective claim is valid and its result is negative for its declared scope;
- `partial`: the effective claim is valid but supports only enumerated parts of its declared scope;
- `indeterminate`: the effective claim's assessment result is `inconclusive`, so evidence does not support a positive or negative determination;
- `invalidated`, `withdrawn`, or `conflicted`: the effective claim is no longer usable as current positive evidence.

These are derived projection values, not mutable claim fields. `supported` requires `conforms` across the complete declared scope; `not-supported` requires `does-not-conform`; `partial` requires `partially-conforms` with the supported subset explicitly enumerated; and `indeterminate` requires an `inconclusive` result. The underlying assessment must record the result vocabulary, criteria, evidence, assessor, timestamp, assumptions, limitations, and provenance. A new assessment creates a new immutable claim ID. Supersession is explicit, links claims with the same assessment key, and never rewrites the predecessor. At most one effective current claim exists for a key. Concurrent or materially conflicting claims remain conflicted until the authorized process-side adjudicator records the selected effective claim and dispositions the competing claims. Without that adjudication, no positive current conformance assertion is emitted.

A change to the claimant release/build, specification edition/errata, claimed scope, evidence, or material environment assumptions triggers impact assessment. The default is invalidation pending reassessment where the change may affect the claim. A claim may remain valid only through a recorded, scoped non-impact assessment. Withdrawal is an explicit lifecycle event and does not imply that a claim was false; invalidation means its prior evidence no longer establishes current validity. Supersession means a successor assessment replaces it for the same key. These meanings must not be conflated.

Issue #35 is the anticipated owner of generic claim/evidence lifecycle and adjudication semantics if accepted. Until that process-side lifecycle defines the authorized adjudicator and transition rules, this proposal defines no substitute authority: claims may be recorded provisionally, but no claim is treated as an effective current positive claim and no derived external conformance status is asserted.

### 4.3 Satisfaction claims and runtime observations

**SatisfactionClaim** is a first-class immutable assessment record for one exact pair of revisions:
- one M1 realization-model revision;
- one M1 architecture-requirement revision.

Each claim has a globally unique claim ID and records declared assessment scope, criteria, result, evidence references, assessor, timestamp, environment assumptions, limitations, and provenance. The result vocabulary is closed for this proposal:

- `satisfied`: all mandatory criteria in the declared claim scope are demonstrated as met;
- `not-satisfied`: at least one mandatory criterion in scope is demonstrated as not met;
- `partially-satisfied`: some, but not all, criteria in scope are demonstrated as met, with the satisfied subset explicitly enumerated;
- `inconclusive`: available evidence is insufficient, contradictory, or not applicable to reach either positive or negative determination.

A current valid claim is not necessarily a positive claim. The derived `satisfies` relationship exists only when the **effective current claim** for the exact realization/requirement pair has result `satisfied`, is valid, and covers the complete requirement scope. A `partially-satisfied` claim may support only explicitly enumerated scoped findings; it never creates the unqualified pair-wide `satisfies` edge. Each scoped finding identifies a stable criterion/requirement-element reference within the exact requirement revision, its local result (`satisfied`, `not-satisfied`, or `inconclusive`), and the evidence supporting that result. The set of findings must account for the declared assessment scope: omitted criteria are unassessed, not implicitly satisfied. A scoped finding cannot be promoted to a whole-requirement assertion without a new assessment covering the complete requirement scope. `not-satisfied` and `inconclusive` never create it. Invalidated, withdrawn, or superseded claims never create a current edge.

There may be multiple historical claims for a pair, but at most one effective current claim. Reassessment creates a new immutable claim with a new ID; it does not edit the earlier claim. A new claim that replaces an earlier claim must explicitly supersede it. Concurrent assessments are retained as separate records in a pending/conflicted state and do not become effective until an authorized adjudication identifies the effective claim and records the disposition of competing claims. Conflicting current outcomes therefore cannot be combined to manufacture satisfaction. The effective-claim selection rule and adjudicator must be defined by the accepted process-side claim lifecycle before implementation; absent that authority, no pair-wide `satisfies` edge is emitted.

`realizes` remains a design/intent relationship and does not imply satisfaction.

**RuntimeObservation** is a first-class M0-scoped record for an observation of a concrete deployment instance. It identifies the M0 instance and exact M1 realization revision it instantiates, observed property/test/measurement, time, environment, collector/assessor, artifact provenance, and result. Runtime observations can contribute evidence to reassess a SatisfactionClaim or ConformanceClaim, but an observation alone does not silently rewrite an M1 design-time claim.

**InstanceValidityAssessment** is a first-class immutable assessment record for an exact M0 deployment-instance revision and its exact M1 realization-model revision. It records the assessment scope, criteria, result (`valid`, `nonconforming`, or `inconclusive`), evidence/RuntimeObservation references, assessor, timestamp, environment, and limitations. Its assessment key is the exact M0 deployment revision, exact M1 realization revision, and declared assessment scope. Reassessment creates a new record with a new immutable ID; it does not edit the earlier record. A successor may supersede only an assessment with the same key, through an explicit `supersedes-assessment` relation. At most one effective current assessment exists per key. Concurrent or materially conflicting assessments remain conflicted until the authorized process-side assessment lifecycle adjudicates them; absent that adjudication, current validity is `unknown`. A semantic change to either endpoint, criteria, evidence, or material environment assumptions triggers impact assessment and defaults to invalidation pending reassessment. The `instantiates` structural relationship persists regardless of assessment result. Current instance validity is derived only from the effective current valid assessment; absence of such an assessment means `unknown`, not implicitly valid.

### 4.4 Immutable claims, identity, supersession, and lifecycle

Claim and evidence content is immutable. Lifecycle is represented by append-only assessment and transition events; the displayed current status is a derived projection, not a mutable field that rewrites the original claim. Claim IDs are never reused. The claim key is the claim ID; the realization/requirement pair is an assessment subject, not a unique claim identifier.

Multiple claims may concern the same pair over time or from concurrent assessors. Historical claims remain addressable. A new assessment creates a new claim record; it may supersede an earlier claim only through an explicit `supersedes-claim` relationship naming the prior claim ID and revision. Supersession does not erase or mutate the earlier assessment. A SatisfactionClaim cannot supersede a claim for a different realization/requirement pair; a ConformanceClaim cannot supersede a claim with a different claimant/specification/scope key. Concurrent claims remain unresolved until the authorized claim-lifecycle process adjudicates them; no effective current claim or derived `satisfies` edge is produced while material conflict remains.

Permitted derived lifecycle statuses include proposed, assessed, valid, invalidated, withdrawn, superseded, and conflicted. These lifecycle statuses are distinct from assessment-result vocabularies: a lifecycle status describes whether a record is current and usable, while a result describes what the assessment concluded. For SatisfactionClaim, the result vocabulary is `satisfied`, `not-satisfied`, `partially-satisfied`, or `inconclusive`; for InstanceValidityAssessment it is `valid`, `nonconforming`, or `inconclusive`; external ConformanceClaim results are scoped to their declared whole-specification/profile or subset criteria and must not be inferred from lifecycle status. Each transition records actor, timestamp, reason, triggering revision/event, and references to supporting evidence. Superseded status requires an explicit supersession relation; invalidation does not. The generic event vocabulary and adjudication authority remain owned by the accepted process-side lifecycle (anticipated in #35 if accepted), not invented here.

Reassessment is required when a relevant product release/build, extension, configuration, dependency, external specification/erratum, requirement revision, realization revision, evidence artifact, or environment assumption changes. Evidence reuse requires compatible scope, versions, configuration, environment, provenance, and validity; the compatibility assessment must record those fields and its rationale. A validity period may be imposed, but expiry does not replace event-triggered reassessment.

### 4.5 Ownership boundary with Issues #12, #32, and #35

The architecture model must not create competing canonical requirement or evidence concepts.

- **Issue #32 / ADR-0014:** if accepted as the canonical requirements/controls metamodel, it owns the base requirement/control types, identity/provenance semantics, and generic verification hooks. #93 may define architecture-specific subtypes or constraints only through explicit conformance/specialization to those accepted types.
- **Issue #35 / ADR-0017:** if accepted as the canonical evidence/verification metamodel, it owns generic Evidence, Verification, Approval, and conformity-claim lifecycle semantics. #93 may define architecture-specific claim specializations or usage constraints, not a second generic evidence lifecycle.
- Until those proposals are accepted, names such as RuntimeRequirement, ConformanceClaim, ConformanceEvidence, SatisfactionClaim, and RuntimeObservation are provisional placeholders in this proposal, not competing canonical definitions. Their eventual ownership, composition, or specialization must be resolved explicitly before implementation.
- **Issues #12/#83:** the process-side ADR record model and shared M3/M2 foundation remain separate from architecture subject semantics. The architecture M2's final form depends on the accepted foundation as described in §2.1.

## 5. Typed relationship semantics

| Relationship | Domain → range | Cardinality and semantics |
|---|---|---|
| **instantiates** | Model element/object at level N → classifier/model element at immediately higher level N+1 | Exactly one classifier target for each typed instance; exact target revision. Structural instance-of relation, not a validity assertion. |
| **conforms-to** | M1 model revision → M2 metamodel revision; M2 metamodel revision → M3 foundation revision | Exactly one target per model/metamodel revision. Whole-model conformance only. |
| **realizes** | M1 realization-model revision → one or more M1 requirement revisions | Version-bound design/intent relation. Does not prove satisfaction. |
| **satisfies** | Derived from the effective current valid SatisfactionClaim for an exact M1 realization/requirement revision pair | Derived only for result `satisfied` over the complete requirement scope; partial, negative, inconclusive, conflicted, or stale claims do not create the pair-wide edge. |
| **specializes** | M2 classifier/type → M2 classifier/type | Represents classifier inheritance/specialization as defined by the accepted M3/M2 inheritance semantics. An M1 element instantiates its specialized M2 classifier; it does not use `refines` to express cross-level classification. |
| **refines** | M1 model revision → M1 model revision; M2 metamodel revision → M2 metamodel revision | Model-level refinement only. The source adds detail while preserving all applicable mandatory constraints of the target. |
| **depends-on** | Versioned architecture subject → versioned architecture subject | Normative prerequisite; source depends on target. Exact revisions. Product-independent requirements must not depend on product-specific realization subjects. |
| **references** | ADR record or subject → cited artifact/record/subject | Informational only; no normative dependency or conformance implied. |
| **supersedes-record** | New ADR record → earlier ADR record | Replaces the earlier record within explicit scope and reason. |
| **supersedes-subject-revision** | New revision of subject S → earlier revision of the same subject S | Revision succession only; both endpoints must share the same stable subject identity. |
| **supersedes-claim** | New immutable claim record → earlier claim record for the same assessment key | Explicit claim succession; exact claim IDs/revisions; never inferred from timestamps or status. |
| **supersedes-assessment** | New immutable instance-validity assessment → earlier assessment for the same exact M0/M1 assessment key | Explicit succession within the same deployment/realization/scope key; exact assessment IDs; never inferred from timestamps or status. |

The inverse of `instantiates` is derived; there is no separate `defines` relationship. `supersedes-claim` is distinct from subject-revision and ADR-record supersession.

### 5.1 Refinement criterion

A model revision A refines model revision B only if:
1. A and B conform to the same metamodel revision or to metamodel revisions with an explicitly accepted compatibility mapping;
2. A preserves every mandatory constraint and invariant applicable to B;
3. every behaviour/structure permitted by A is permitted by B with respect to the refined contract (A is at least as constrained as B); and
4. added constraints/detail are explicit and traceable.

A refinement that weakens or removes a mandatory constraint is not valid refinement. It requires an explicit change to the target subject through its own decision path. The constraint-entailment/subsumption test must be defined by the accepted metamodel for each constraint language; where it cannot be mechanically decided, a recorded qualified assessment is required.

Classifier inheritance is `specializes`, not `refines`. `specializes` is only available if the accepted M3/M2 foundation provides inheritance semantics; otherwise the relevant classifier relationship remains an explicitly unresolved metamodel design item.

### 5.2 Cardinality, version, and supersession rules

- Every **normative** relationship endpoint identifies a stable subject/record ID and immutable revision.
- `references` is informational and may target an external artifact without immutable revision; it must record URI/locator, title/publisher where available, capture/retrieval date, and a content hash or archived snapshot where feasible.
- `instantiates`: exactly one classifier target for each typed instance. For a deployment instance, the whole-deployment shorthand denotes one aggregate structural link from the M0 deployment-instance revision to its exact M1 realization-model revision; it does not replace element-level instantiation where the accepted metamodel requires element-level links. The aggregate link is not a validity assertion.
- `conforms-to`: exactly one metamodel/foundation target per model revision.
- `realizes`: one realization may realize one or more requirements; each edge is version-bound.
- `satisfies`: derived only from the effective current valid SatisfactionClaim whose result is `satisfied` and whose scope covers the complete requirement; no independently asserted edge.
- `supersedes-claim`: new SatisfactionClaim → prior claim for the same exact realization/requirement pair, or new ConformanceClaim → prior claim for the same exact claimant/specification/scope key; at most one effective successor per claim and key. Conflicting concurrent claims require explicit adjudication; no positive current assertion is derived until resolved.
- `supersedes-assessment`: new InstanceValidityAssessment → prior assessment for the same exact M0/M1/scope key; at most one effective successor per assessment and key. Conflicting concurrent assessments require explicit adjudication; current instance validity remains unknown until resolved.
- `specializes`: a classifier may specialize at most one direct classifier in the initial proposal; multiple inheritance is not assumed and requires explicit acceptance in the M3/M2 foundation.
- `refines`: one source revision may refine multiple target revisions only where the accepted metamodel defines the combined constraint semantics; each target relation is separately assessed.
- `depends-on`: the normative dependency graph is directed and acyclic. Acyclicity provides a well-founded order for interpretation, validation, and change-impact evaluation and prevents circular prerequisites. A cycle is rejected, not silently collapsed. Each subject revision carries a provisional `product-dependence` classification (`product-independent`, `product-specific`, or `mixed`) with rationale and evidence. Classify as `product-independent` only when the subject's normative meaning, mandatory constraints, and acceptance criteria remain unchanged under replacement of any named product; classify as `product-specific` when its identity, required behavior, constraints, or acceptance criteria bind to a named product/release or product-specific interface; classify as `mixed` when both kinds of binding are inseparable in the current subject. A product name appearing only as a non-normative example or informational reference does not by itself make a subject product-specific. Classification is revision-specific and must be reassessed when normative content or dependencies change; it is not inherited automatically by successors, refinements, or specializations. The rationale identifies the binding statements and any relevant product references. The accepted shared foundation must assign ownership of this classification and define its representation; until then it remains a provisional proposal-level attribute, not a canonical M2 type. A graph validator rejects any direct or transitive `depends-on` path from a `product-independent` requirement subject to a `product-specific` realization subject. `mixed` subjects require explicit decomposition or a recorded exception approved through the accepted governance process; they are not silently treated as independent.
- `supersedes-record`: one new ADR record may supersede one or more earlier records only with explicit per-record scope/reason; a record may have at most one direct successor for the same decision scope. Independent successor scopes require separate record identities.
- `supersedes-subject-revision`: both endpoints must be revisions of the same subject identity. A revision may supersede one or more earlier revisions only where each superseded revision is explicitly identified and the scopes are non-overlapping or reconciled; a revision may have at most one direct successor for a given scope. Branching successors for the same scope are prohibited unless a deliberate fork creates new subject identities with explicit provenance.
- Supersession is never inferred from file replacement, a new ADR number, or a status label.

## 6. Change propagation, validity, and historical interpretation

Structural relationships and validity assessments are distinct. A deployment can continue to instantiate a realization model while failing one of its constraints. The `instantiates` relation is structural and remains recorded; a separate validity/conformance assessment records the violation.

### 6.1 Propagation by relationship type

- **conforms-to:** a change to the exact target metamodel/foundation revision triggers impact analysis of all model revisions conforming to it. Historical conformance remains bound to the old target revision.
- **instantiates:** a classifier/realization revision change triggers assessment of its instances. Existing instance links remain structurally recorded; instance validity is separately assessed.
- **realizes:** a requirement revision change triggers impact analysis of all realization models linked by `realizes`; realization revisions remain historical and must be reassessed against the new requirement revision.
- **satisfies:** a requirement or realization revision change invalidates the affected SatisfactionClaim by default. A claim may remain valid only after a recorded assessment demonstrates that the change is non-semantic for that claim's declared scope.
- **external ConformanceClaim:** a claimant release/build, specification edition/erratum, declared scope, evidence, or material environment-assumption change triggers impact assessment; potentially semantic changes invalidate the affected claim by default pending reassessment.
- **InstanceValidityAssessment:** a deployment revision, realization revision, criteria, evidence, or material environment-assumption change triggers impact assessment; potentially semantic changes invalidate the affected assessment by default pending reassessment.
- **specializes/refines:** changes to a parent/target trigger constraint-preservation reassessment of all direct and transitive specializations/refinements.
- **depends-on:** changes to a target trigger impact analysis of all transitive dependants in reverse dependency order. Acyclicity ensures a finite evaluation order.
- **references:** no automatic normative invalidation; references may be flagged for human review if their target changes.
- **supersedes:** historical succession remains unchanged; a new revision does not rewrite previous links.
- **supersedes-claim:** the successor claim is a new immutable assessment; prior claim and evidence remain historically addressable.
- **supersedes-assessment:** the successor InstanceValidityAssessment is a new immutable assessment; prior assessment and evidence remain historically addressable.

### 6.2 Compatibility and invalidation rule

A compatibility assessment must compare the old and new revisions across:
- subject kind and semantic referent;
- metamodel conformance target;
- mandatory constraints and invariants;
- declared API/capability and external-specification scope;
- dependency and relationship endpoints;
- evidence assumptions and environment scope.

The assessment records each changed element, whether the change is semantic for each dependent claim, the evidence used, assessor, date, and outcome. If a semantic change could affect a claim's result, the default is **invalidate pending reassessment**. A claim remains valid only where a recorded assessment establishes non-impact within its exact scope. A purely editorial change may be classified non-semantic with a recorded rationale.

### 6.3 M0 deployment divergence and instance validity

An M0 deployment that changes configuration/build/environment away from its M1 realization description still structurally instantiates that realization revision. Its status is determined by an `InstanceValidityAssessment` as defined in §4.3; it is not implicitly valid merely because the structural link exists. The assessment identifies the exact M0 deployment revision, M1 realization revision, criteria, evidence, and outcome. RuntimeObservations may support the assessment but do not replace it. The `instantiates` relation is not deleted or rewritten. If the deployment is to become a supported new configuration, revise the M1 realization model and assess it through the authorized decision process.

### 6.4 Historical integrity

All relationships and claims retain exact immutable endpoint revisions. Historical records are never rewritten to point to a newer revision. Impact analysis records affected and unaffected dependants, rationale, assessor, date, and resulting actions. An invalidated claim cannot be used as current evidence of satisfaction or conformance until reassessed.

## 7. Worked authorization example (source ADR-0006 / Issue #24)

This is illustrative and does not classify or accept the existing proposal.

- **M2 architecture metamodel:** defines architecture-domain concepts such as Principal, Identity, Authentication, AuthorizationPolicy, Permission, ResourceScope, and AuditEvent, subject to ownership alignment with the accepted process/requirements/evidence metamodels.
- **Cross-metamodel references:** ProcessRole and SeparationOfDutiesConstraint may be defined by process/governance metamodels and referenced by architecture subjects; they are not declared as architecture-M2 types here.
- **M1 Déesse architecture model:** requires separation of authentication from authorization; distinguishes process roles from technical permissions; supports scope-aware authorization; preserves policy precedence; and retains attributable audit history.
- **M1 realization model:** describes a particular product/provider/policy-engine arrangement, integration contract, version, policy mapping, and evidence.
- **M0 deployment instance:** actual running authorization components, deployed policy/configuration, connected identity provider, and observed enforcement state.

A realization replacement does not change the requirement if the new realization satisfies the same revision. A requirement change is a separate M1 decision; a change to the types or semantics of authorization concepts may require M2 change.

## 8. Lifecycle, risk, review, authority, and M0 governance

MOF level does not determine lifecycle state, risk, acceptance authority, review-gate applicability, or review depth.

- All work on Déesse itself remains subject to the temporary bootstrap review gate.
- Risk is assessed from impact, blast radius, reversibility, security/trust implications, and governance consequences.
- No M0 change receives an automatic routine-supersession exemption.
- Review recommendation, product acceptance, decision-point approval, and implementation authorization remain distinct.
- This proposal does not invent an ADR acceptance role or operational authority.

Ordinary runtime observations and operational events need not each become architecture ADRs. They may be recorded as M0 instances/RuntimeObservations under an already established and authorized operations process. Until such a process and its authority are established, this proposal creates no interim exemption or alternative approval route. Any change to Déesse itself remains subject to the bootstrap gate as written. Architecture changes to M1 requirements, M1 realizations, M2 metamodels, or trust boundaries must use the applicable authorized decision workflow.

For high-risk work, implementation remains blocked until a qualified independent reviewer has reviewed the exact immutable proposal revision, blocking findings are corrected or formally dispositioned by an authorized risk-accepting authority, and the owning authority records separate explicit implementation authorization.

## 9. Migration of the 23 existing ADR proposals

ADR-0001 through ADR-0023 (Issues #19 through #41) are source material, not accepted architecture baseline.

Normative migration, classification, conformance claims, and dependency validation wait until the required M3/M2 foundation and relevant process-side record semantics are accepted. Non-normative inventories may be prepared earlier and must be marked provisional/unresolved.

### 9.1 Source baseline and procedure

Pin each source issue's exact body, number, title, status, relevant metadata, retrieval timestamp, and content hash in a commit-addressed immutable snapshot before migration. Later edits do not silently change the baseline.

Migration steps:
1. Pin and preserve all 23 sources and provenance.
2. Identify each decision subject.
3. Assign level only where accepted semantics support it; otherwise mark unresolved with reason.
4. Apply the decomposition decision procedure in §3.2.
5. Map overlaps with ADR-0021/#39, ADR-0014/#32, and ADR-0017/#35 without pre-judging their status.
6. Create successor proposals with source provenance and exact subject/conformance context.
7. Reassess cross-references as typed normative relationships or informational references; do not inherit dependency semantics from prose.
8. Keep all successors Proposed until separately reviewed and accepted through an established authority route.
9. Produce complete 23/23 source-to-successor traceability, including deferred, withdrawn, duplicate, merged, unresolved, and justified no-successor cases.
10. Retire old workflow artifacts only through a separately authorized action, preserving history.

### 9.2 Overlap mapping

| Existing proposal | Subject matter | Coordination rule |
|---|---|---|
| **ADR-0021 / Issue #39** | Quarkus preference, Jakarta EE portability, Open Liberty second-runtime CI, JPA-only access, compatibility tests. | Source material for the runtime example; do not imply Quarkus-first or any runtime choice is accepted. |
| **ADR-0014 / Issue #32** | Requirements/controls metamodel, provenance, refinement, allocation, tailoring, verification. | If accepted, #32 owns canonical requirement/control base types; #93 uses explicit architecture-specific specializations/constraints. |
| **ADR-0017 / Issue #35** | Evidence, verification, approvals, conformity claims, validity, reproducibility, provenance, evidence reuse. | If accepted, #35 owns generic evidence/verification/claim lifecycle; #93 defines architecture-specific use, not a competing generic lifecycle. |

For each overlap, migration states shared subject, specialization, dependency, reference, or unresolved relation. Duplicate consolidation retains both source identities/provenance and requires an authorized migration rationale.

### 9.3 Numbering, idempotency, and traceability

Preserve ADR-0001 through ADR-0023 and Issues #19 through #41 as historical identities. Successors receive new sequential numbers under the existing architecture README rule. Allocate all numbers through one controlled migration allocation ledger/change, not independently by parallel migrators. The migration owner is designated by the owning authority; this proposal does not invent that person/role. An open proposal reserves its number. Numbers are never reused.

Rerunning the same migration revision against the same pinned source baseline must not create duplicate successors, allocate new numbers, or change dispositions. Reconciliation uses stable source/subject IDs and migration revision. A changed baseline or mapping requires a new migration revision.

The traceability matrix must include:
- source ADR/issue and immutable source snapshot/hash;
- decision subject and stable ID/revision;
- target level or unresolved rationale;
- **conformance context** (exact metamodel/model/specification revisions);
- successor proposal(s), if any;
- typed relationships and exact endpoints;
- overlap mapping and rationale;
- disposition and acceptance state.

Migration is incomplete until all 23 sources have a documented disposition and complete provenance.

### 9.4 Template, issue form, and index synchronization

Any later authorized implementation changing the canonical ADR template must update or explicitly reconcile the bootstrap GitHub ADR issue form in the same change. The Markdown template remains canonical and the issue form its bootstrap adaptation. Architecture index and lifecycle guidance must be updated consistently. No such changes are authorized by this proposal.

## 10. Implementation boundary

This proposal authorizes no implementation. A later authorized implementation may cover process-side ADR schema/lifecycle, architecture subject metamodel, typed/versioned relationships, claim/evidence lifecycle, impact analysis, templates/forms/index, immutable source snapshots, allocation ledger, migration, and enforceable validation.

No current ADR issue/file, template, issue form, architecture index, process metamodel document, or source code is changed by this proposal.

## 11. Acceptance criteria

- [ ] ADR records, decision subjects, and conformance contexts are distinct.
- [ ] M3/M2/M1/M0 describe modelling/instantiation, not principle/profile/implementation categories.
- [ ] Product-specific realization models are M1; concrete deployments are M0.
- [ ] Architecture M2 and shared type names remain provisional pending #12/#32/#35/#83 outcomes.
- [ ] Jakarta EE 10 Web Profile is identified as the reference specification; the seven selected APIs are explicitly a scoped subset with exact versions and exclusions.
- [ ] MOF `conforms-to` has exactly one target per model revision.
- [ ] External ConformanceClaim is distinct from MOF conformance.
- [ ] SatisfactionClaim is first-class; `satisfies` is derived only from the effective current valid claim with result `satisfied` over the complete requirement scope.
- [ ] Assessment result vocabulary, partial-scope treatment, claim identity, reassessment, supersession, and conflict handling are explicit.
- [ ] External ConformanceClaim has an explicit key, effective-current selection, lifecycle, invalidation, withdrawal, supersession, and conflict/adjudication contract.
- [ ] InstanceValidityAssessment has an explicit M0/M1/scope key, succession, invalidation, and conflict/adjudication contract.
- [ ] Partial SatisfactionClaim findings identify exact criteria, local results, evidence, and unassessed scope without implying whole-requirement satisfaction.
- [ ] Lifecycle status is distinguished from assessment-result vocabulary.
- [ ] InstanceValidityAssessment is first-class and distinct from structural `instantiates` and RuntimeObservation.
- [ ] Deployment-level instantiation is explicitly reconciled with element-level `instantiates` semantics.
- [ ] Product-coupling prohibition has a typed classification and a direct/transitive graph-validation rule.
- [ ] Product-dependence classification has criteria, revision-specific reassessment rules, rationale/evidence expectations, and an explicit provisional ownership boundary.
- [ ] Jakarta EE API and component names are precise; additional Web Profile requirements are distinguished from API components.
- [ ] Issue #93 records the change from ADR-document classification to subject-based MOF modelling before formal independent review.
- [ ] RuntimeObservation is distinct from M1 design-time satisfaction.
- [ ] Claims/evidence are immutable; status is derived from append-only lifecycle events.
- [ ] `supersedes-subject-revision` links revisions of the same subject identity with explicit cardinality.
- [ ] `specializes` and `refines` are distinct and have defined semantics.
- [ ] Product-independent requirements cannot depend on product-specific realization models.
- [ ] Change propagation and invalidation rules are explicit and version-bound.
- [ ] Structural instantiation remains distinct from instance validity.
- [ ] Subject identity and ADR decomposition have operational criteria and examples.
- [ ] Ownership with #32/#35 and M3/M2 foundation questions is explicit and non-prejudicial.
- [ ] Migration preserves all 23 source identities/statuses, provenance, numbering, and idempotency.
- [ ] M0 operations receive no implicit bootstrap-gate exemption.
- [ ] No implementation or existing governance artifact is changed by this proposal.
- [ ] Exact v7 revision receives required independent review and separate implementation authorization.

## 12. Remaining foundation questions

1. Does the accepted M3 support MOF-style conformance semantics, or only structural schema validation?
2. Is the architecture metamodel a separate M2, a profile/extension of a process M2, or another arrangement?
3. Do #32 and #35 own the generic requirement/control and evidence/verification types, respectively, and what specialization mechanism do they permit?
4. Does the accepted foundation support classifier inheritance (`specializes`) and what are its exact constraints?
5. What authorized operational process will record routine M0 observations and operational changes without requiring an ADR for each event?
6. What storage/locking mechanism will implement the migration allocation ledger and idempotency guarantees?
7. What accepted process-side lifecycle defines effective-claim adjudication, including concurrent/conflicting assessments and the authorized adjudicator?
8. Which accepted metamodel owns `product-dependence` classification and the `InstanceValidityAssessment` base type, if #32/#35 are accepted?
9. Which accepted process-side lifecycle owns external ConformanceClaim adjudication, including authorization of the effective-current selection and the treatment of conflicting claims?
10. Does the accepted claim/evidence model provide a reusable generic `supersedes-assessment` relation, or must instance-validity succession use a specialization of the generic claim succession mechanism?

These questions are intentionally unresolved. The first four, sixth through tenth must be resolved before implementation. The scope-alignment action in §1.1 is required before formal independent review; these remaining foundation questions do not prevent second-opinion review of this proposal's conceptual direction.

## 13. Risk, participation, and bootstrap gate

**Risk: High.** This proposal changes architectural decision governance and introduces model-level, relationship, conformance, realization, evidence, and migration semantics.

The Developer is ChatGPT GPT-6, operated by Heiko Jakob, acting in the Developer contribution capacity. Reviews by this model or another model/tool operated or directed by Heiko Jakob are second-opinion evidence only and cannot satisfy the independent-review requirement.

Implementation remains blocked until:
1. An appropriately qualified independent Reviewer, not operated or directed by Heiko Jakob, reviews this exact immutable proposal revision.
2. Blocking findings are corrected or formally dispositioned by an authorized risk-accepting authority, with evidence linked to the exact revision.
3. The owning authority records separate explicit implementation authorization identifying the exact revision, successful review, authorized scope, risk classification, conditions, and accepted residual risks.

No issue label, second-opinion report, PR approval, merge permission, proposal commit, or automated check substitutes for these requirements.

This is a proposal-only preparation artifact aligned with the updated Issue #93 scope. It does not change any ADR proposal, implement the workflow, accept any model or decision, or authorize implementation.
