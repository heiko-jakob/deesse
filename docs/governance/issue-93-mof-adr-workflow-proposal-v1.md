# Issue #93 — MOF-based ADR metamodel and workflow proposal v1

- **Work item:** [Issue #93](https://github.com/heiko-jakob/deesse/issues/93).
- **Proposal revision:** 1.
- **Base commit:** `a4760e0e87f753e420b920cc267fe1675f66b5d4f6ef95d6f2ef6ed79987958b`.
- **Status:** Proposed design; preparation artifact only. It is not an accepted ADR metamodel, not an accepted architectural model, not an implementation, and not implementation authorization.
- **Risk:** High-risk. This proposal changes the governance and conceptual structure used to record Déesse architectural decisions. An appropriately qualified independent review of this exact immutable revision is required.
- **Scope discipline:** This revision proposes a model and migration approach only. It does not modify existing ADR proposals, the ADR template, the architecture index, the issue form, or any process/architecture product.

## 1. Purpose

Issue #93 identifies a real problem in the current ADR arrangement: proposals at materially different abstraction levels are presented as one flat sequence. The proposed principle/profile/implementation labels and the technology-replacement test are not sufficient. They classify decisions by informal subject matter, but do not establish the model relationships that make a product-independent architecture possible.

This proposal replaces that approach with a **MOF-based model of architectural decisions and their realization**. The ADR workflow is to capture, review, relate, version, and govern decisions that change or instantiate models at different MOF levels.

The goal is not to avoid concrete technology decisions. Déesse will need such decisions. The goal is to put each decision at the correct level, make its relationship to higher-level models explicit, and allow a concrete product choice to change without silently changing the product-independent architecture it realizes.

For example, Déesse may require a Jakarta EE-compatible runtime at the architecture-model level and select Quarkus as one concrete realization for a particular deployment. A future realization could use Open Liberty if it conforms to the same architectural requirements. These are related decisions at different levels, not competing classifications of one ADR.

## 2. Core modelling rule: classify the decision subject, not the ADR document

An ADR is a governance and traceability record. It is not itself automatically an M0, M1, M2, or M3 model merely because it documents a decision.

Each ADR MUST identify:
- the **decision subject**: the model element, model, metamodel element, or concrete realization being changed, introduced, constrained, selected, or retired;
- the **target MOF level** of that subject;
- the exact model/metamodel version to which the subject conforms or is related;
- whether the decision creates or changes a definition, an architectural model, a concrete instance/binding, or a meta-level modelling rule;
- its typed relationships to the relevant higher-level definitions and lower-level realizations.

The ADR's own document identity, lifecycle state, author, reviewer, and acceptance record remain workflow metadata. They MUST NOT be confused with the MOF level of its decision subject.

A decision may have consequences at more than one level. The proposal MUST identify one primary subject and explicitly model the cross-level consequences or split the decision when it changes independently governed subjects. Do not assign a vague “straddling” class as a substitute for modelling the relationships.

## 3. MOF levels and their architectural meaning

The following is the proposed interpretation for Déesse's architectural decision space. It is a domain application of MOF's meta-level distinction, not a claim that the labels principle/profile/implementation are synonyms for MOF levels.

| MOF level | Déesse architectural meaning | Examples of decision subjects |
|---|---|---|
| **M3 — Meta-metamodel** | The modelling language and semantics used to define metamodels: metaclasses, properties, relationships, constraints, identity, and model conformance. Déesse should reuse a defined MOF-compatible foundation rather than invent a product-specific meta-metamodel. | A change to the modelling language or meta-metamodel semantics itself. |
| **M2 — Metamodel** | The Déesse architecture/process metamodel: the types of architectural elements, their permitted relationships, constraints, and conformance rules. It defines what can be expressed in Déesse models, not which products a deployment uses. | The definition of a RuntimeRequirement, PersistenceCapability, MessagingCapability, ProviderBinding, or the relationship and conformance constraints between them. |
| **M1 — Model** | A particular product-independent architecture model conforming to M2. It expresses the architecture and required capabilities for Déesse without prematurely selecting a concrete product where a replaceable realization is intended. | Déesse requires a Jakarta EE-compatible runtime; persistence and messaging are expressed through defined capabilities/contracts; a runtime must satisfy specified portability constraints. |
| **M0 — Instance / realization** | Concrete instances and realization choices that instantiate or satisfy M1 model elements. Product, version, deployment, and configuration choices belong here when they bind a model requirement to a particular realization. | A specific Déesse deployment selects Quarkus as its Jakarta EE runtime, a particular database/provider, or a specific messaging product and version. |

### 3.1 Illustrative runtime decision chain

This is an explanatory example, not a decision or product selection made by this proposal.

1. **M3:** The modelling foundation defines how metamodel concepts and conformance are expressed.
2. **M2:** The Déesse metamodel defines concepts such as `RuntimeRequirement`, `RuntimeProvider`, `Capability`, `Conformance`, and `RealizationBinding`, including their valid relationships.
3. **M1:** The Déesse architecture model requires a Jakarta EE-compatible runtime and specifies the capabilities and compatibility constraints that the runtime must satisfy. It does not name Quarkus as the only permissible product.
4. **M0:** A concrete deployment binds that requirement to Quarkus (including the selected version and relevant configuration). Another deployment or later revision may bind it to Open Liberty if the required conformance conditions are met.

The exact concepts and names in this example are illustrative. Their formal definitions, constraints, and placement must be established by the relevant metamodel work; this proposal does not pre-empt Issue #12 or its candidate work.

### 3.2 Important distinctions

- Jakarta EE is a platform specification, while Quarkus and Open Liberty are runtime products. A platform requirement and a product binding are not interchangeable.
- A product-independent M1 model may refer to a standard or capability contract where that standard is itself part of the model's declared constraints. “Product-independent” does not mean “technology- or standard-free.”
- A product selection is not automatically M0 merely because it names a product. Its level depends on whether it defines a reusable type/model or binds a concrete project/deployment realization. A reusable product-selection policy may itself be an M1 model; a particular selection for a particular realization is M0.
- The MOF level belongs to the subject and its conformance context, not to the wording or apparent importance of the decision.

## 4. Relationship to the Déesse process metamodel (#12) and metamodel alignment (#83)

This proposal must coordinate with, but must not assume acceptance of, Issue #12 or Issue #83.

- **Issue #12** concerns the Déesse process metamodel and explicitly remains proposed / under development, with acceptance authority and decision route not yet defined.
- **Issue #83** contains a separate candidate for Déesse process-metamodel alignment. Its proposal status, review requirements, and non-acceptance boundary remain unchanged.
- The ADR metamodel proposed here must be compatible with the eventual accepted Déesse modelling foundation. It must not silently establish a competing M3/M2 vocabulary or pre-empt unresolved #12/#83 decisions.
- The ADR workflow may use MOF terminology and a provisional conceptual mapping to make this proposal reviewable. Any normative conformance claim, exact metamodel binding, or implementation dependency must be validated against the accepted metamodel foundation when that exists.
- If the accepted #12/#83 outcome changes the level names, identity rules, or conformance semantics, the ADR metamodel proposal must be revised and re-reviewed rather than declaring compatibility by assertion.

The workflow and migration proposal can be designed now, but no existing ADR is thereby accepted, reclassified as authoritative, or made a normative dependency.

## 5. Proposed ADR metamodel and workflow responsibilities

The new ADR workflow should manage decision records that are explicitly bound to model subjects. At minimum, the ADR metamodel/workflow design must specify the following concepts and their semantics.

### 5.1 ADR record

An ADR record MUST have:
- stable ADR identity and immutable revision identity;
- proposal lifecycle state, dates, authorship, contribution participation, and review/authorization traceability;
- decision subject identity and target MOF level;
- the subject's metamodel/model conformance context, with exact version references where available;
- context, problem, decision, rationale, alternatives, consequences, and evidence;
- typed relationships to other ADRs and to model artefacts;
- explicit status of the decision: proposed, accepted, rejected, superseded, or deprecated (or an explicitly justified equivalent lifecycle);
- a clear statement of whether the decision changes a definition, changes a model, creates a realization binding, or changes the meta-modelling foundation.

### 5.2 Model and realization relationships

The workflow MUST distinguish at least:
- **conforms-to:** a model or instance conforms to a specific metamodel/model version;
- **defines:** a metamodel element defines the type/semantics of a model element;
- **instantiates:** a lower-level element is an instance or realization of a higher-level definition;
- **realizes / satisfies:** a concrete realization satisfies a requirement or contract in a model;
- **depends-on:** a decision cannot be interpreted or validly applied without another specified decision/model;
- **references:** informational association without normative dependency;
- **supersedes:** a later decision replaces an earlier decision at the same subject/level, or explicitly identifies the scope of replacement;
- **refines:** a lower-level decision adds detail while preserving the higher-level constraints.

These relationships MUST have defined direction, cardinality, version binding, and validity rules. A plain link or textual mention MUST NOT automatically imply normative dependency.

### 5.3 Conformance and change propagation

The metamodel/workflow MUST specify:
- how a model is shown to conform to its metamodel;
- how an M0 realization is shown to satisfy the relevant M1 requirements;
- how a higher-level change affects dependent lower-level models and realizations;
- how a lower-level replacement can occur without changing a higher-level requirement;
- how incompatible changes are identified and handled;
- how old model versions and realization records remain interpretable.

A lower-level realization MUST NOT redefine or weaken a higher-level requirement by implication. If a realization cannot satisfy the model, the options are to select another realization or propose an explicit higher-level model change through its own decision and review path.

### 5.4 ADR lifecycle is separate from MOF level

MOF level MUST NOT determine whether an ADR is accepted, the risk of its change, or the review gate it must pass.

Every change to Déesse itself remains subject to the temporary bootstrap review gate. Risk, impact, reversibility, and authority are assessed independently of the MOF level. No M0 decision receives an automatic routine-supersession exemption; no M2/M3 decision receives automatic acceptance or authority merely by being high-level.

A proposed M0 realization may be high-risk, and a narrow M2 clarification may be low-risk; the risk classification must be justified by impact, not inferred from the level.

## 6. Migration of the 23 existing ADR proposals

The 23 current proposals (ADR-0001 through ADR-0023, corresponding to Issues #19 through #41) are **inputs to a migration**, not an accepted architecture baseline and not normative dependencies of this proposal.

The migration must create new ADR proposals that conform to the new ADR metamodel/workflow. It must not silently rewrite the existing proposals or treat their current wording, numbering, links, or assumed dependencies as authoritative.

### 6.1 Migration procedure

1. **Inventory and preserve:** capture the exact current text, issue identity, proposal status, links, and available provenance for each of the 23 source proposals. Preserve the originals as historical source material.
2. **Identify decision subjects:** determine what model element or realization each proposal actually changes or selects. Do not classify by title, technology name, or a single replacement test.
3. **Determine MOF level:** identify the target subject level and its conformance context. If the subject cannot be located because the relevant M2 metamodel is not yet defined, record the gap rather than inventing a classification.
4. **Decompose where necessary:** where one proposal makes independently changeable decisions at different levels, create linked new proposals for the distinct subjects. Preserve the source-to-successor traceability. Do not split merely because one ADR mentions both a requirement and a product as context.
5. **Create new proposals:** each new proposal follows the new ADR template and records its source ADR/issue, target subject, MOF level, model version, typed relationships, and unresolved assumptions.
6. **Reassess relationships:** distinguish normative dependencies from informational references and realization/conformance relationships. Existing cross-references do not become normative dependencies by default.
7. **Review and decide individually:** each new proposal remains Proposed and follows the normal review and acceptance route. Migration does not confer acceptance, approval, or implementation authorization.
8. **Close the migration only after reconciliation:** verify that all 23 sources have a disposition and that every new proposal has provenance, a subject, a level or explicit unresolved-level rationale, and traceable relationships.

### 6.2 Numbering and historical identity

The migration must preserve the identity of every existing ADR and issue. Existing numbers MUST NOT be silently reused or repurposed. New ADR identities must be allocated under a documented rule that avoids collision with the existing sequence and preserves source-to-successor traceability. Whether new ADRs receive new sequential numbers, a migration namespace, or another stable identifier is an open design decision for review; this proposal does not assume that renumbering is harmless.

The old proposals remain unaccepted source records until an authorized migration disposition is made. Their current Proposed status must not be changed merely because a replacement proposal has been drafted.

### 6.3 Migration outcome table

The migration must produce a traceability matrix with, at minimum:

| Field | Required content |
|---|---|
| Source | Existing ADR number and issue number |
| Source revision | Exact source text/revision used |
| Decision subject | Model element, model, metamodel element, or realization |
| Target level | M3, M2, M1, M0, or unresolved with reason |
| New proposal(s) | New ADR identity/identities and issue links |
| Relationship | Defines, conforms-to, instantiates, realizes/satisfies, depends-on, references, refines, or supersedes |
| Disposition | Re-proposed, decomposed, duplicate, withdrawn, deferred, or other explicitly justified outcome |
| Acceptance state | Must remain Proposed until separately reviewed and accepted |

The 23-to-new-proposals mapping must be complete (23/23) before the old workflow is retired.

## 7. Scope and implementation boundary

This proposal authorizes no implementation. If reviewed and separately authorized, a later implementation plan may need to update:
- the canonical ADR template;
- the bootstrap GitHub ADR issue form and its synchronization controls;
- the architecture ADR index and lifecycle guidance;
- the ADR relationship/traceability representation;
- migration records for all 23 proposals;
- validation and CI checks, where enforceable by the chosen representation.

The template and issue form must remain synchronized, as required by the current architecture documentation. The architecture index must not present Proposed decisions as Accepted or authoritative.

No current ADR issue, ADR file, template, issue form, architecture index, or process metamodel document is changed by this proposal.

## 8. Acceptance criteria for this proposal

- [ ] The distinction between an ADR document and its decision subject is explicit and unambiguous.
- [ ] M3, M2, M1, and M0 are defined in a way that is consistent with the accepted MOF/metamodel foundation and do not conflate principle/profile/implementation with MOF levels.
- [ ] The Jakarta EE / Quarkus example correctly distinguishes a product-independent model requirement from a concrete realization binding.
- [ ] The ADR metamodel defines subject identity, level, conformance context, versioning, typed relationships, and lifecycle separation.
- [ ] Conformance, realization, refinement, dependency, and supersession semantics are precise enough to prevent lower-level decisions from silently changing higher-level constraints.
- [ ] Risk and bootstrap review requirements remain independent of MOF level and apply to all work on Déesse.
- [ ] Issue #12 and #83 remain proposals; no acceptance or normative dependency is implied.
- [ ] The migration procedure preserves all 23 source proposals and creates traceable new proposals without treating any source as accepted.
- [ ] Numbering, source-to-successor traceability, split/decomposition, and unresolved-level handling are explicitly decided.
- [ ] The template, issue form, index, and any validation changes are specified as later implementation scope only.
- [ ] The proposal is independently reviewed under the #66 bootstrap gate and receives separate explicit implementation authorization before any implementation begins.

## 9. Open design questions for review

The following are intentionally not silently decided in v1:

1. What exact MOF-compatible M3 foundation and terminology should Déesse pin, given the unresolved #12/#83 outcomes?
2. Should the ADR metamodel be part of the Déesse process metamodel, a distinct architecture metamodel, or a separately versioned metamodel that conforms to the same M3 foundation?
3. Which architectural subject types and relationships must be defined at M2, and which belong in the process metamodel versus an architecture metamodel?
4. How should the workflow represent external standards such as Jakarta EE: as referenced versioned model constraints, external specifications, or typed conformance targets?
5. What evidence is sufficient to claim that an M0 realization satisfies an M1 model?
6. What stable identity and numbering scheme should new proposals use while preserving the historical ADR-0001..0023 and Issues #19..#41?
7. How should source proposals that cannot be classified until an M2 concept is defined be handled without blocking unrelated migrations?
8. Which dependency and conformance checks can be validated mechanically from structured data, and which require review evidence?

## 10. Risk, participation, and bootstrap gate

**Risk: High.** The proposal changes Déesse's architectural decision governance and introduces cross-level modelling, conformance, and migration semantics. It affects material architecture and governance boundaries under the temporary bootstrap review gate.

The authoring Developer is ChatGPT GPT-6, operated by Heiko Jakob. This work is performed in the Developer contribution capacity. The operating relationship is disclosed: the Developer and operator are not independent of one another. Any review by this model or another model/tool operated by Heiko Jakob is second-opinion evidence only and cannot satisfy the independent-review requirement.

Implementation remains blocked until:
1. An appropriately qualified independent Reviewer, not operated or directed by Heiko Jakob, reviews the exact immutable proposal revision and records a successful review recommendation.
2. Blocking findings are corrected or formally dispositioned by an authorized risk-accepting authority, with evidence linked to the exact revision.
3. The owning authority records separate explicit implementation authorization under the bootstrap review gate, identifying the exact revision, successful review, authorized scope, risk classification, conditions, and accepted residual risks.

No issue label, second-opinion report, PR approval, merge permission, or proposal commit substitutes for these requirements.

This is a proposal-only preparation artifact. It does not amend Issue #93, change any ADR proposal, implement the workflow, accept any model or decision, or authorize implementation.
