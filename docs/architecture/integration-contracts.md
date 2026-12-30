# Integration Contracts (Provider-Neutral Capability Contracts)

**Status:** Design-stage specification (Issue #61). This document defines a proposed contract model. It is not an accepted architecture decision, does not select any provider or integration product, and does not claim implemented capability. Contribution review, issue closure, or a pull-request merge is not by itself formal Déesse process-model or product acceptance.

## Purpose

Model process semantics and business capabilities independently of concrete products, vendors, APIs, and provider-specific data structures, so that any capability can be provided by an external product, an alternative provider, or a native Déesse implementation.

## Core concepts

- **Capability contract:** a provider-neutral, versioned description of a capability that Déesse depends on or provides. A contract describes *what* capability is required and *what* observable behavior conforms to it — never *which* product implements it.
- **Adapter:** a replaceable implementation of a capability contract at the integration boundary. Adapters translate between Déesse-owned concepts and provider-specific identifiers, states, lifecycle semantics, and API details.
- **Conformance declaration:** the record by which a specific adapter declares how its provider satisfies a contract version, including any provider-specific gaps or differences. Conformance declarations are adapter-level records; they do not modify the shared contract.
- **Substitution:** a capability may be provided by an external product, an alternative provider, or a native Déesse implementation. Provider independence covers all three substitution directions; no direction is privileged by the model.

## Contract model

### Identity, versioning, and evolution

- Each capability contract has a stable identifier and a version.
- Contracts define compatibility and evolution rules for contract changes: what constitutes a compatible (additive) change, what constitutes a breaking change requiring a new version, and how deprecation is recorded and communicated.
- Contract versions are referenced explicitly by consumers and adapters; silent reinterpretation of an existing contract version is not permitted.

### Minimum contract content

For adapters to be tested against observable semantics rather than just a stable name and version, every capability contract must contain, as applicable:

- **Purpose and applicability:** what the capability does and under which conditions it applies.
- **Provider-neutral operations:** the operations or interactions the capability exposes, with their inputs, outputs, and state semantics expressed in Déesse-owned concepts.
- **Observable conformance criteria:** measurable behavior statements that an adapter can be tested against (what observable behavior demonstrates conformance).
- **Version and compatibility information:** the contract version and its compatibility/evolution rules.
- **Traceability references:** related contracts, owning issues or ADRs, and related standards or process definitions.

A contract lacking observable conformance criteria does not support meaningful adapter conformance testing and should be refined before adapters are written against it.

### Contract requirements vs. adapter conformance declarations

- The **shared contract** defines the provider-neutral requirements: the capability's purpose, operations, observable conformance criteria, and versioning rules. It is provider-neutral and stable per version.
- Each **adapter's conformance declaration** records how a specific provider satisfies a contract version: the mappings applied, the observed behavior, and any provider-specific gaps or non-equivalent behavior, with their conditions.
- **Provider-specific gaps and non-equivalent behavior are represented explicitly in the adapter's conformance declaration** against the contract version — never by silently approximating them, and never by mutating the shared contract itself. A provider-specific gap does not change the contract's requirements; it is declared as a difference against them.
- Consumers must not assume identical behavior across providers; differences are visible through the conformance declarations.

### Conformance and contract testing

- Adapters demonstrate satisfaction of the Déesse-owned contract through conformance/contract tests, evaluated against the contract's observable conformance criteria and the adapter's conformance declaration.
- The process core can be tested against fake or in-memory adapters, consistent with ADR-0001 (Issue #19).
- Contract tests are part of the verification evidence for an adapter; they do not by themselves constitute product acceptance.

## Integration boundary rules

- Provider-specific identifiers, states, lifecycle semantics, and API details remain at integration boundaries and are mapped explicitly to Déesse-owned concepts.
- Provider-specific workflows or semantics must not become hardcoded process-engine behavior; the engine remains standards-independent and product-neutral (Issue #30).
- The core remains a modular monolith unless a demonstrated architectural need justifies another boundary (ADR-0001, Issue #19).

## Exchanged data: portability, migration, and ownership

Where external systems exchange or mirror Déesse data, every exchanged data type handled by a capability contract must have an explicit generic ownership and migration mapping. For each such data type, the contract or its governing specifications define:

- **Synchronization direction** and **authoritative ownership** of the data.
- **Migration and portability behavior**, including ownership during coexistence and rollback expectations.
- **Conflict-handling ownership** and **reconciliation ownership** for the exchanged data.

The generic mapping required by this specification does not redefine the detailed ownership of specific data domains:

| Topic | Owner |
|---|---|
| Integration boundary pattern, replaceable adapters, modular-monolith constraint | ADR-0001 / Issue #19 |
| Work-management data: hybrid ownership, synchronization direction and ownership per field/type, conflict handling for work items | ADR-0009 / Issue #27 |
| Stable operation identity, idempotency keys, retry/deduplication, deterministic reconciliation/convergence, compensation | Issue #62 |
| Standards independence of the process engine | Issue #30 / ADR-0012 |
| Staged self-hosting tracking | Issue #53 |

- The generic mapping above requires that ownership and migration be *specified* for each exchanged data type; the detailed semantics remain with their owning issues: work-management data specifics remain with **Issue #27**, and retry, deduplication, and convergence details remain with **Issue #62**. This specification references them and does not duplicate them.

## Ownership map and gap assignment

Existing decisions are mapped, not duplicated:

- **ADR-0001 / Issue #19** owns the ports-and-adapters pattern, dependency inversion, replaceable adapters, and the modular-monolith starting point. This specification does not re-decide them.
- **ADR-0009 / Issue #27** owns hybrid Déesse/external work-management ownership and synchronization semantics for work items. This specification does not re-decide them.
- **Issue #62** owns the detailed idempotency and reconciliation contract. This specification references it for exchanged-data behavior.

Gaps assigned by this specification:

- The capability-contract model itself (identity, versioning, evolution, minimum content, conformance declarations, conformance testing expectations) is defined here as a design-stage baseline.
- Per-product adapter catalogs and contract catalogs for specific external systems remain open; they are candidates for ADR drafting through the [ADR process](README.md) once individual integrations are scoped.

## Non-goals

- Selecting any provider or integration product.
- Re-deciding choices owned by ADR-0001 (#19), ADR-0009 (#27), or Issue #62.
- Defining detailed retry, deduplication, convergence, or compensation semantics (owned by #62).
- Claiming implemented runtime capability or formal process-model acceptance.

## Related work

- Issue #61 (this work item), Issue #53 (parent tracking), Issue #19 (ADR-0001), Issue #27 (ADR-0009), Issue #62 (idempotency/reconciliation contract), Issue #30 (standards independence).
