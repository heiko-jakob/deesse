# Integration Contracts (Provider-Neutral Capability Contracts)

**Status:** Design-stage specification (Issue #61). This document defines a proposed contract model. It is not an accepted architecture decision, does not select any provider or integration product, and does not claim implemented capability. Contribution review, issue closure, or a pull-request merge is not by itself formal Déesse process-model or product acceptance.

**ADR status note:** Per the architecture index ([README.md](README.md): *Active (Accepted) — None yet*), no ADRs have been accepted yet. References to `ADR-0001` (Issue #19), `ADR-0009` (Issue #27), and `ADR-0012` (Issue #30) below denote **Proposed** ADRs tracked in open GitHub issues, not accepted decisions.

## Purpose

Model process semantics and business capabilities independently of concrete products, vendors, APIs, and provider-specific data structures, so that any capability can be provided by an external product, an alternative provider, or a native Déesse implementation.

## Core concepts

- **Capability contract:** a provider-neutral, versioned description of a capability that Déesse depends on or provides. A contract defines the *required semantics* and any *optional capabilities* of that capability — never *which* product implements it.
- **Adapter:** a replaceable implementation of a capability contract at the integration boundary. Adapters translate between Déesse-owned concepts and provider-specific identifiers, states, lifecycle semantics, and API details.
- **Conformance declaration:** the record by which a specific adapter declares how its provider satisfies a contract version, including supported, unsupported, and non-equivalent capabilities with their conditions, limitations, and evidence. Conformance declarations are adapter-level records; they do not modify the shared contract.
- **Substitution:** a capability may be provided by an external product, an alternative provider, or a native Déesse implementation. Provider independence covers all three substitution directions; no direction is privileged by the model.

## Contract model

### Identity, versioning, and evolution

- Each capability contract has a stable identifier and a version.
- Contracts define compatibility and evolution rules for contract changes: what constitutes a compatible (additive) change, what constitutes a breaking change requiring a new version, and how deprecation is recorded and communicated.
- Contract versions are referenced explicitly by consumers and adapters; silent reinterpretation of an existing contract version is not permitted.

### Minimum contract content

For adapters to be tested against observable semantics rather than just a stable name and version, every capability contract must contain, as applicable:

- **Purpose and applicability:** what the capability does and under which conditions it applies.
- **Provider-neutral operations:** the operations or interactions the capability exposes, with their observable inputs and outputs and their state semantics expressed in Déesse-owned concepts.
- **Behavioral invariants and state transitions:** the invariants that must hold and the valid state transitions of the capability's observable behavior.
- **Failure and error semantics:** the observable failure and error behavior of the capability's operations.
- **Observable conformance criteria:** measurable behavior statements that an adapter can be tested against (what observable behavior demonstrates conformance).
- **References to applicable requirements:** references to applicable consistency and security requirements, and to the conformance tests that demonstrate them.
- **Version and compatibility information:** the contract version and its compatibility/evolution rules.
- **Traceability references:** related contracts, owning issues or ADRs, and related standards or process definitions.

Detailed retry and idempotency behavior remains delegated to Issue #62; common adapter-boundary expectations are proposed in ADR-0001 (Issue #19, status: Proposed). A contract lacking observable conformance criteria does not support meaningful adapter conformance testing and should be refined before adapters are written against it. The minimum content above is a concise schema/checklist; it does not prescribe a concrete serialization format.

### Contract requirements vs. adapter conformance declarations

- The **shared contract** defines the provider-neutral requirements: the capability's required semantics, any optional capabilities, purpose, operations, observable conformance criteria, and versioning rules. It is provider-neutral and stable per version.
- Each **adapter's conformance declaration** records how a specific provider satisfies a contract version: the mappings applied, the observed behavior, and any provider-specific gaps or non-equivalent behavior, with their conditions.
- Whether a particular adapter or provider **supports** a required or optional capability, or offers **non-equivalent behavior**, belongs in the adapter's conformance declaration — not in the shared contract itself.
- **Provider-specific gaps and non-equivalent behavior are represented explicitly in the adapter's conformance declaration** against the contract version — never by silently approximating them, and never by mutating the shared contract itself. A provider-specific gap does not change the contract's requirements; it is declared as a difference against them.
- The same contract version must not come to mean different things for different providers: required semantics are identical for all conformant adapters, and every difference is visible through the conformance declarations.
- Consumers must not assume identical behavior across providers; differences are visible through the conformance declarations.

### Conformance declaration versioning and evidence

- Each conformance declaration is **independently versioned**, or is otherwise **immutably tied to an adapter version and the exact contract version** it declares conformance against. A provider's behavior change must not leave the same conformance statement apparently valid without a corresponding declaration change.
- Each conformance declaration requires **evidence for every claimed capability status** — supported, unsupported, or non-equivalent — including the conditions and limitations under which the claim holds.
- Conformance declarations do not prescribe a serialization format; the versioning and evidence requirements above are format-independent.

### Overall conformance outcome

Per-capability statuses in a conformance declaration determine the overall conformance outcome as follows:

- An adapter **conforms** to a contract version only if all **required semantics** are supported and no behavior violates a **required invariant**.
- **Unsupported required semantics**, or non-equivalent behavior that fails a required invariant, means the adapter **does not conform** to that contract version — **disclosing the gap does not by itself make the adapter conformant**.
- Conversely, the **absence of an optional capability** does not by itself invalidate conformance to the required baseline.
- **Conditional or non-equivalent behavior** is evaluated against the contract's observable conformance criteria and required invariants, and is reported in the conformance declaration with its conditions, limitations, and evidence.

This defines the conformance outcome without prescribing a serialization format.

### Conformance and contract testing

- Adapters demonstrate satisfaction of the Déesse-owned contract through conformance/contract tests, evaluated against the contract's observable conformance criteria and the adapter's conformance declaration.
- The process core can be tested against fake or in-memory adapters, consistent with proposed ADR-0001 (Issue #19, status: Proposed).
- Contract tests are part of the verification evidence for an adapter; they do not by themselves constitute product acceptance.

## Integration boundary rules

- Provider-specific identifiers, states, lifecycle semantics, and API details remain at integration boundaries and are mapped explicitly to Déesse-owned concepts.
- Provider-specific workflows or semantics must not become hardcoded process-engine behavior; the engine remains standards-independent and product-neutral (Issue #30).
- The core remains a modular monolith unless a demonstrated architectural need justifies another boundary (proposed ADR-0001, Issue #19, status: Proposed).

## Exchanged data: portability, migration, and ownership

Where external systems exchange or mirror Déesse data, every exchanged data type handled by a capability contract must have an explicit, operationally complete ownership and migration mapping. The minimum mapping required **per exchanged data type** includes, as applicable:

- **Authoritative owner / source of truth** for the data.
- **Synchronization direction** between Déesse and the external system.
- **Identity and correlation mapping:** how records are identified and correlated across systems.
- **Create, update, and delete behavior** for the data in each system.
- **The actual conflict policy** applied when conflicting changes occur — not only *who owns* conflict handling.
- **Reconciliation ownership** for the exchanged data.
- **Migration, cutover, and rollback responsibility:** who performs migration and cutover, and the rollback expectations, including ownership during coexistence.

The generic mapping required by this specification does not redefine the detailed ownership of specific data domains:

| Topic | Tracking issue / proposed ADR |
|---|---|
| Integration boundary pattern, replaceable adapters, modular-monolith constraint | Issue #19 / ADR-0001 (Proposed) |
| Work-item-specific semantics: hybrid ownership, synchronization direction and ownership per field/type, conflict handling for work items | Issue #27 / ADR-0009 (Proposed) |
| Stable operation identity, idempotency keys, retry/deduplication, deterministic reconciliation/convergence, compensation | Issue #62 |
| Standards independence of the process engine | Issue #30 / ADR-0012 (Proposed) |
| Staged self-hosting tracking | Issue #53 |

- The generic mapping above requires that ownership, identity/correlation, create/update/delete behavior, conflict policy, and migration/cutover/rollback responsibility be *specified* for each exchanged data type; the detailed semantics remain with their owning issues: work-item specifics remain with **Issue #27**, and retry, deduplication, and convergence mechanics remain with **Issue #62**. This specification references them and does not duplicate them.

## Ownership map and gap assignment

Related work items and proposed ADRs are mapped, not duplicated:

- **ADR-0001 / Issue #19 (status: Proposed)** proposes the ports-and-adapters pattern, dependency inversion, replaceable adapters, and the modular-monolith starting point. This specification does not re-decide them.
- **ADR-0009 / Issue #27 (status: Proposed)** proposes hybrid Déesse/external work-management ownership and synchronization semantics for work items. This specification does not re-decide them.
- **Issue #62** tracks the detailed idempotency and reconciliation contract. This specification references it for exchanged-data behavior.

Gaps assigned by this specification:

- The capability-contract model itself (identity, versioning, evolution, minimum content, conformance declarations with versioning and evidence, conformance testing expectations) is defined here as a design-stage baseline.
- Per-product adapter catalogs and contract catalogs for specific external systems remain open; they are candidates for ADR drafting through the [ADR process](README.md) once individual integrations are scoped.

## Non-goals

- Selecting any provider or integration product.
- Re-deciding choices proposed in ADR-0001 (#19, Proposed), ADR-0009 (#27, Proposed), or tracked in Issue #62.
- Defining detailed retry, deduplication, convergence, or compensation semantics (owned by #62).
- Claiming implemented runtime capability or formal process-model acceptance.

## Related work

- Issue #61 (this work item), Issue #53 (parent tracking), Issue #19 (ADR-0001, Proposed), Issue #27 (ADR-0009, Proposed), Issue #62 (idempotency/reconciliation contract), Issue #30 (standards independence / ADR-0012, Proposed).
