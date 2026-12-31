# Issue #93 — MOF-based ADR workflow and migration proposal (v2)

**Status:** Proposal only — under second-opinion review; not accepted and not authorized for implementation  
**Revision:** v2  
**Supersedes for review purposes:** proposal v1 (the v1 artifact remains immutable historical evidence)  
**Work item:** [Issue #93](https://github.com/heiko-jakob/deesse/issues/93)  
**Risk:** High — architecture and governance model change

## Revision history

- **v1:** Introduced the subject-based MOF approach, separated ADR lifecycle from MOF level, and proposed migration of the 23 existing ADR proposals.
- **v2:** Clarifies the M1/M0 boundary; distinguishes the process-side ADR record from the architecture-side subject model; defines relationship semantics and conformance evidence requirements; adds a worked authorization example; and resolves the numbering and provisional metamodel-placement questions.

This document is a proposal for review. It does not amend Issue #93, accept any metamodel or ADR, change existing ADRs, or authorize implementation.

## 1. Purpose and governing idea

The current ADR workflow treats proposals as a flat sequence. It does not reliably distinguish product-independent architectural requirements and reusable models from a particular product realization or a concrete deployment.

The intended outcome is not merely to attach labels such as `principle`, `profile`, or `implementation` to ADR documents. The workflow must record **what model subject a decision changes**, the subject's modelling level and conformance context, and how that subject relates to other models and realizations.

The governing rule is:

> The MOF level belongs to the decision subject and its modelling context, not to the ADR document, its title, the technology named in it, or the apparent importance of the decision.

An ADR is a decision record. It is not itself automatically an M0, M1, or M2 model. One ADR may refer to several model elements, but it should identify one primary subject. If it makes independently changeable decisions about subjects at different levels, those decisions should be represented by linked ADRs or explicitly modelled as separate decision subjects.

The architecture must permit a product choice to change without changing a higher-level product-independent requirement, provided the replacement realization satisfies that requirement.

## 2. Provisional modelling levels

The following mapping is a working proposal using the conventional MOF M3/M2/M1/M0 vocabulary. It is not a claim that Issues #12 or #83 have accepted these definitions. Exact terminology and conformance semantics remain subject to the accepted modelling foundation.

| Level | Working meaning in this proposal | Déesse-oriented example |
|---|---|---|
| **M3** | Meta-metamodel / modelling-language foundation: defines how metamodels and their conformance are expressed. | The shared modelling foundation eventually selected through the relevant metamodel work. |
| **M2** | Metamodel: defines the types, relationships, constraints, and semantics used to construct architecture models. | An architecture metamodel defining RuntimeRequirement, RuntimeProvider, Capability, RealizationModel, DeploymentInstance, and ConformanceEvidence. |
| **M1** | Model: a model conforming to an M2 metamodel. It can express product-independent architecture requirements or a reusable, versioned realization/deployment description. | A Déesse architecture model requiring a specified Jakarta EE contract; a realization model binding that requirement to a particular Quarkus release and configuration profile. |
| **M0** | Concrete instance: an actual instance of an M1 model element or realization, in a particular environment. | A specific deployed Déesse runtime, with its concrete runtime distribution, configuration, infrastructure, and observed state. |

### 2.1 M1 is not synonymous with “profile”, and M0 is not synonymous with “implementation”

MOF levels describe instantiation relationships, not a simple ranking of abstraction, volatility, or product specificity.

A reusable model can name a product and still be M1. Conversely, an actual deployment is M0 even if its runtime product is replaceable. Therefore:

- A reusable product-selection policy or realization description is an M1 model.
- A binding in a particular realization model to a specific product release is still model content at M1.
- The concrete deployed runtime and its actual configuration/state are M0 instances.
- A product name appearing in an ADR does not, by itself, establish the ADR subject's MOF level.
- A product-independent requirement may refer to an external standard or specification. Product independence does not mean standards independence.

### 2.2 Runtime example: Jakarta EE, Quarkus, and Open Liberty

The example illustrates the distinction; it does not assert that a particular Quarkus release conforms to a particular Jakarta EE platform profile.

1. **M2 architecture metamodel:** Defines concepts and constraints such as RuntimeRequirement, Capability, RealizationModel, DeploymentInstance, ConformanceClaim, and ConformanceEvidence.
2. **M1 architecture model:** States the required runtime contract. It must identify the exact external specification, version, profile or explicitly selected API/capability set, and any additional Déesse constraints. “Jakarta EE-compatible” without a defined target is insufficient.
3. **M1 realization model:** Describes one proposed realization of that architecture model, for example a particular Quarkus release, supported API/capability set, extensions, configuration profile, and documented limitations. This is a model-level binding, not the concrete running deployment.
4. **M0 deployment instance:** The actual deployed Quarkus distribution and application instance in a particular environment, with its effective configuration and observed state.
5. **Alternative realization:** An Open Liberty realization can be described by a separate M1 realization model and instantiated by its own M0 deployment. It is acceptable only if it satisfies the same applicable M1 architecture requirements.

The architecture requirement must not be weakened merely because a selected product does not satisfy it. The valid options are to select another conforming realization or to propose an explicit change to the higher-level requirement through its own decision path.

### 2.3 Conformance evidence

A statement that a realization “satisfies Jakarta EE” is not sufficient evidence. Every conformance claim must identify:

- the exact requirement/model revision being satisfied;
- the external specification or contract, including exact version and profile or API/capability scope;
- the product and release being assessed;
- the evidence type and evidence artifact/version;
- the assessment scope, exclusions, known limitations, and environment assumptions;
- the assessment result, date, and responsible actor.

Evidence types may include a vendor compatibility statement, formal certification where applicable, a documented API/feature compatibility matrix, compatibility-test results, integration-test results, or a combination. The evidence type must be appropriate to the claim. A passing application test suite does not by itself prove conformance to an entire platform specification.

Conformance is a claim supported by evidence and review; it must not be inferred from a product name or from the existence of an adapter/extension.

## 3. Separate the ADR record from the architecture subject

The workflow must not conflate three different things:

1. **ADR record:** the process/workflow artifact that records a proposal, rationale, review, decision, and lifecycle.
2. **Decision subject:** the architecture model, metamodel element, requirement, realization model, or concrete instance affected by the decision.
3. **Model conformance:** the relationship between the subject and the metamodel/model versions against which it is defined or assessed.

The ADR record should identify its primary subject by stable identity and exact revision. It should record the subject's target level, conformance context, and typed relationships. Those fields describe the subject; they do not turn the ADR document itself into a MOF model.

If one ADR contains independently changeable subjects at different levels, the migration or later revision should split it into linked decision records. Do not split merely because a product is mentioned as an example or as context.

## 4. Provisional metamodel ownership and relationship to #12/#83

The proposal uses a provisional separation of concerns:

- **Process-side ADR record and workflow:** ADR identity, proposal lifecycle, participation, review records, authorization traceability, and the fact that a decision record targets a subject. These are process/workflow concerns and should align with the eventual Déesse process metamodel.
- **Architecture-side subject model:** architectural subject types, model levels, conformance, realization models, deployment instances, and their relationships. These are architecture-modelling concerns and may require a distinct, versioned architecture metamodel.
- **Shared modelling foundation:** both metamodels should conform to the same accepted M3 foundation. This proposal must not create a competing M3 vocabulary.

This is a design hypothesis, not a normative placement decision. The architecture metamodel may be a distinct metamodel or a defined extension/profile of a broader metamodel if the accepted foundation supports that structure. The process metamodel must not be silently expanded to own architecture semantics merely because ADRs are process artifacts.

Issue #12 remains proposed / under development; its product-acceptance authority and decision route are not yet defined. Issue #83 remains a separate proposal concerning metamodel level, product state, approver, and review-entity inconsistencies. Neither issue is treated here as accepted or normative.

The ADR workflow may use provisional terms to make this proposal reviewable. Final conformance claims, level definitions, and implementation dependencies must be checked against the accepted modelling foundation. If the outcome of #12/#83 changes these assumptions, this proposal must be revised and re-reviewed.

## 5. ADR metamodel and typed relationships

### 5.1 Minimum ADR record information

An ADR record must identify:

- stable ADR identity and immutable revision identity;
- proposal lifecycle state, dates, authorship, contribution participation, and review/authorization traceability;
- primary decision-subject identity and exact subject revision;
- provisional or accepted MOF level, with unresolved status and reason permitted where the required metamodel is not yet defined;
- applicable metamodel/model identity and version;
- context, problem, decision, rationale, alternatives, consequences, and evidence;
- typed relationships to other ADR records and model subjects;
- whether the decision defines a metamodel element, changes a model, creates or changes a realization model, or changes a concrete instance.

An unresolved level must be explicit. Contributors must not invent an M2 concept merely to force a classification.

### 5.2 Relationship semantics

The workflow must distinguish the following relationships. A hyperlink or textual mention is not a typed relationship and must not automatically imply normative dependency.

| Relationship | Source → target | Meaning and constraint |
|---|---|---|
| **defines** | M3 foundation → M2 metamodel; M2 metamodel element → M1 model element/type | The source establishes the modelling language or type semantics used by the target. It is not a generic synonym for “describes”. |
| **instantiates** | Lower-level model element/instance → its classifier or model element at the immediately higher level | The source is an instance of the target. The relationship must identify the exact target revision. |
| **conforms-to** | M2 metamodel → M3 foundation; M1 model → M2 metamodel; M0 instance → M1 model | The source satisfies the structural and semantic constraints of the identified target version. A conformance claim must point to evidence where required. |
| **realizes** | M0 concrete instance → M1 realization model | The concrete deployment or runtime instance is an instance/realization of the specified realization model. |
| **satisfies** | M1 realization model or M0 instance → an explicit requirement/contract in an M1 architecture model | The source is assessed against the named requirement. The claim must identify evidence and scope. |
| **refines** | M1 model element/model → M1 model element/model | The source adds detail to the target while preserving its applicable constraints. It must not silently weaken or replace them. |
| **depends-on** | A decision subject or decision record → a versioned subject/decision required for its valid interpretation or application | This is a normative dependency, not a contextual reference. Its semantics, direction, target version, and cycle policy must be explicit. |
| **references** | ADR or model subject → any cited artifact | Informational association only; it creates no normative dependency or conformance claim. |
| **supersedes** | New decision subject/ADR → earlier decision subject/ADR | Replaces the identified earlier decision within an explicit scope. It must not silently change a different subject or level. |

The table is a proposed semantic baseline. Before implementation, the architecture/process metamodel work must validate the exact domain/range, cardinality, version-binding, and constraint rules. In particular, `instantiates`, `conforms-to`, and `realizes` must remain distinct: element-level instantiation, whole-model conformance, and concrete realization are not interchangeable.

### 5.3 Dependency direction and validation

Do not impose a blanket rule on ADR-document links such as “an ADR may depend only on ADRs at its own or higher MOF layer.” That rule confuses record-to-record traceability with model conformance and cannot correctly classify every relationship.

Instead:

- Only an explicit typed `depends-on` relationship creates a normative dependency.
- `references`, `realizes`, `satisfies`, `conforms-to`, `refines`, and `supersedes` must be checked according to their own domain/range and version rules; they are not all dependency edges.
- A reusable higher-level metamodel or architecture requirement must not acquire a normative dependency on a concrete M0 deployment instance.
- A lower-level realization may depend on or satisfy a higher-level requirement only through an explicitly permitted relationship.
- The model must define whether `depends-on` cycles are prohibited, and how any permitted cycles are interpreted.
- Mechanical validation is limited to structured, typed relationships. Prose links and contextual references must not be treated as authoritative dependency data.

This avoids repeating the original proposal's ambiguity and the inconsistencies identified in the reviews. No classification or dependency conclusion is inferred from the current prose Dependencies sections of the 23 source ADRs; those relationships must be reassessed during migration.

## 6. Worked example: authorization architecture (source ADR-0006)

ADR-0006 / Issue #24 is a useful example because it describes product-independent authorization requirements while explicitly leaving selection of a policy engine and implementation of a complete authorization service out of scope. The following is an illustrative decomposition, not a classification or acceptance of the existing proposal.

- **M2 architecture metamodel:** Defines types such as Principal, Identity, Authentication, AuthorizationPolicy, Permission, ResourceScope, ProcessRole, AuditEvent, and SeparationOfDutiesConstraint, together with their valid relationships and semantics.
- **M1 Déesse architecture model:** States requirements such as separating authentication from authorization; distinguishing process roles from technical permissions; supporting scope-aware authorization; preserving policy precedence; and retaining attributable audit history.
- **M1 realization model:** Describes a particular product/provider/policy-engine arrangement and its integration contract, version, policy mapping, and conformance evidence. The choice is a replaceable realization, not a change to the architecture requirement.
- **M0 deployment instance:** The actual running authorization components, deployed policy/configuration, connected identity provider, and observed enforcement state in a particular environment.

A change to the M1 realization model can replace a policy engine without changing the M1 architecture model if the new realization still satisfies the requirements. If the architecture requirement itself changes, that is a separate M1 decision. The metamodel types and constraints remain M2 unless the modelling semantics themselves change.

The current ADR-0006 may contain several decision subjects; the migration must inspect its exact text and decide whether decomposition is justified. This example does not pre-judge that disposition.

## 7. Lifecycle, risk, review, and authority

MOF level does not determine proposal lifecycle state, risk classification, acceptance authority, or review-gate applicability.

- All work on Déesse itself remains subject to the temporary bootstrap review gate.
- Risk is assessed from impact, blast radius, reversibility, security/trust implications, and governance consequences—not inferred from M0/M1/M2.
- No M0 change receives an automatic routine-supersession exemption.
- A product or deployment replacement may be high-risk; a narrow metamodel clarification may still require high-risk treatment because it changes governance or architecture semantics.
- Any future proportional review-depth rules must operate within the bootstrap gate and cannot waive its requirements.
- Review recommendation, product acceptance, decision-point approval, and implementation authorization remain distinct.
- The current absence of a formal ADR acceptance role/decision-point rule must remain explicit. This proposal does not invent one.

For high-risk work, implementation remains blocked until an appropriately qualified independent reviewer has reviewed the exact immutable proposal revision, blocking findings are resolved or formally dispositioned by an authorized risk-accepting authority, and the owning authority records separate explicit implementation authorization.

## 8. Migration of the 23 existing ADR proposals

The 23 current proposals (ADR-0001 through ADR-0023, Issues #19 through #41) are source material for migration. They are not an accepted architecture baseline and do not become normative dependencies merely by being inventoried.

### 8.1 Migration procedure

1. **Inventory and preserve:** capture the exact source text/revision, issue identity, status, links, authorship, and provenance for all 23 proposals.
2. **Identify subjects:** determine the model element, model, metamodel element, requirement, realization model, or concrete instance affected by each decision.
3. **Determine level and context:** assign a level only where the relevant metamodel and subject semantics support it. Otherwise record “unresolved” with the missing definition or evidence.
4. **Decompose where justified:** create linked successor proposals when one source contains independently changeable subjects at different levels. Do not split solely because a product is mentioned.
5. **Create new proposals:** each successor uses the new workflow and records source provenance, subject identity/revision, level or unresolved rationale, conformance context, and typed relationships.
6. **Reassess relationships:** classify each old cross-reference as a typed normative dependency, conformance/realization relationship, supersession, refinement, or informational reference. Do not inherit dependency semantics from prose.
7. **Review and decide individually:** all successors remain Proposed until separately reviewed and accepted through an established authority route. Migration itself confers no acceptance or implementation authorization.
8. **Reconcile:** produce a complete 23/23 source-to-successor traceability matrix, including sources that are deferred, withdrawn, duplicates, or unresolved. No source may disappear from the accounting.
9. **Retire the old workflow only after reconciliation:** retain source history and preserve links to all successor records.

### 8.2 Numbering and identity

Preserve ADR-0001 through ADR-0023 and Issues #19 through #41 as immutable historical identities. Do not renumber, repurpose, or reuse them.

Successor proposals receive new sequential ADR numbers beginning with the next number available under the existing architecture README rule. Before allocation, check active and historical ADR files, open ADR issues, and open PRs that introduce ADRs. An open proposal reserves its number. Each successor receives its own number; if a source is split, each successor gets a distinct new number and records the source ADR/issue.

Do not assign a specific next number in this proposal because the allocation must be checked against the repository at the time migration is authorized. The rule is settled here; the actual allocation is a later migration activity. The old source number is never reused even if its source is withdrawn or decomposed.

### 8.3 Traceability matrix

The migration must provide at least:

| Field | Required content |
|---|---|
| Source | Existing ADR number and issue number |
| Source revision | Exact source text/revision used |
| Decision subject | Metamodel element, model, requirement, realization model, or concrete instance |
| Target level | M3, M2, M1, M0, or unresolved with reason |
| Successor proposal(s) | New ADR number(s) and issue link(s), if any |
| Typed relationships | Defined relationship types and exact versioned targets |
| Disposition | Re-proposed, decomposed, duplicate, withdrawn, deferred, or justified alternative |
| Acceptance state | Proposed until separately reviewed and accepted |

The migration is not complete until all 23 sources have a documented disposition and complete provenance.

### 8.4 Template, issue form, and index synchronization

Any later implementation that changes the canonical ADR template must update or explicitly reconcile the bootstrap GitHub ADR issue form in the same authorized change. The Markdown template remains canonical and the issue form remains its bootstrap adaptation. The architecture index and lifecycle guidance must be updated consistently. No template, issue form, index, ADR, or workflow change is authorized by this proposal.

## 9. Implementation boundary

This proposal authorizes no implementation. If reviewed and separately authorized, a later implementation plan may cover:

- the process-side ADR record schema and lifecycle;
- the architecture-side subject/metamodel representation and versioned conformance relationships;
- canonical ADR template and synchronized bootstrap issue form;
- architecture index and lifecycle guidance;
- structured typed relationships and traceability;
- migration records for all 23 proposals;
- validation checks that are enforceable from structured data.

No current ADR issue, ADR file, template, issue form, architecture index, process metamodel document, or source code is changed by this proposal.

## 10. Acceptance criteria

- [ ] The ADR record, decision subject, and model conformance context are distinct.
- [ ] M3/M2/M1/M0 are used as modelling/instantiation levels rather than as synonyms for principle/profile/implementation.
- [ ] The M1 realization-model versus M0 concrete-instance distinction is explicit and consistently applied.
- [ ] The Jakarta EE / Quarkus / Open Liberty example identifies exact conformance targets as required and makes no unsupported product-conformance claim.
- [ ] Conformance claims require versioned targets, evidence type, scope, limitations, and review.
- [ ] Process-side ADR workflow concerns are distinguished from architecture-side subject metamodel concerns, with shared M3 alignment left subject to #12/#83.
- [ ] Each typed relationship has a defined purpose and proposed source/target level; overlaps are explicitly addressed.
- [ ] Normative dependencies are distinct from references, conformance, realization, satisfaction, refinement, and supersession.
- [ ] The blanket ADR-document dependency-direction rule is removed and replaced with typed relationship validation.
- [ ] The authorization example demonstrates cross-level consequences without pre-classifying or accepting ADR-0006.
- [ ] Risk and review-gate applicability remain independent of MOF level; no routine M0 bypass exists.
- [ ] The 23-source migration has a complete 23/23 traceability requirement and preserves all historical identities.
- [ ] Successor numbering follows the existing sequential reservation rule and avoids reuse.
- [ ] Template, issue form, and index synchronization are explicitly included in later authorized implementation scope.
- [ ] Issue #12 and #83 remain proposals; no acceptance or normative dependency is implied.
- [ ] The exact immutable v2 revision receives the required independent review and separate explicit implementation authorization before implementation.

## 11. Remaining questions for review

1. Does the proposed separation between process-side ADR record and architecture-side subject metamodel fit the eventual #12/#83 modelling foundation?
2. Are the proposed relationship semantics and source/target level constraints correct and complete, especially the distinction between `instantiates`, `conforms-to`, and `realizes`?
3. Is the conformance evidence model sufficiently rigorous without presuming a specific certification scheme?
4. Does the authorization example correctly demonstrate cross-level change propagation?
5. Are any additional subject types or relationship types essential before migration?
6. Should the architecture metamodel be a distinct metamodel or a constrained extension/profile of a broader metamodel, once the shared M3 foundation is accepted?

## 12. Risk, participation, and bootstrap gate

**Risk: High.** This proposal changes architectural decision governance and introduces model-level, conformance, realization, and migration semantics.

The Developer is ChatGPT GPT-6, operated by Heiko Jakob, acting in the Developer contribution capacity. The operating relationship is disclosed. Any review by this model or another model/tool operated by Heiko Jakob is second-opinion evidence only and cannot satisfy the independent-review requirement.

Implementation remains blocked until:

1. An appropriately qualified independent Reviewer, not operated or directed by Heiko Jakob, reviews this exact immutable proposal revision.
2. Blocking findings are corrected or formally dispositioned by an authorized risk-accepting authority, with evidence linked to the exact revision.
3. The owning authority records separate explicit implementation authorization identifying the exact revision, successful review, authorized scope, risk classification, conditions, and accepted residual risks.

No issue label, second-opinion report, PR approval, merge permission, proposal commit, or automated check substitutes for these requirements.

This is a proposal-only preparation artifact. It does not amend Issue #93, change any ADR proposal, implement the workflow, accept any model or decision, or authorize implementation.
