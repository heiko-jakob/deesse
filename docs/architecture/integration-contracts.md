# Integration Contracts (Provider-Neutral Capability Contracts)

**Status:** Design-stage specification (Issue #61). This document defines a proposed contract model. It is not an accepted architecture decision, does not select any provider or integration product, and does not claim implemented capability. Contribution review, issue closure, or a pull-request merge is not by itself formal Déesse process-model or product acceptance.

## Purpose

Model process semantics and business capabilities independently of concrete products, vendors, APIs, and provider-specific data structures, so that any capability can be provided by an external product, an alternative provider, or a native Déesse implementation.

## Core concepts

- **Capability contract:** a provider-neutral, versioned description of a capability that Déesse depends on or provides. A contract describes *what* capability is required and *what* observable behavior conforms to it — never *which* product implements it.
- **Adapter:** a replaceable implementation of a capability contract at the integration boundary. Adapters translate between Déesse-owned concepts and provider-specific identifiers, states, lifecycle semantics, and API details.
- **Substitution:** a capability may be provided by an external product, an alternative provider, or a native Déesse implementation. Provider independence covers all three substitution directions; no direction is privileged by the model.

## Contract model

### Identity, versioning, and evolution

- Each capability contract has a stable identifier and a version.
- Contracts define compatibility and evolution rules for contract changes: what constitutes a compatible (additive) change, what constitutes a breaking change requiring a new version, and how deprecation is recorded and communicated.
- Contract versions are referenced explicitly by consumers and adapters; silent reinterpretation of an existing contract version is not permitted.

### Capability differences

- Provider capability gaps and non-equivalent behavior are represented **explicitly in the contract**, not silently approximated.
- Where providers offer different behavior for the same logical capability, the contract records the difference and its conditions; consumers must not assume identical behavior across providers.

### Conformance and contract testing

- Adapters demonstrate satisfaction of the Déesse-owned contract through conformance/contract tests.
- The process core can be tested against fake or in-memory adapters, consistent with ADR-0001 (Issue #19).
- Contract tests are part of the verification evidence for an adapter; they do not by themselves constitute product acceptance.

## Integration boundary rules

- Provider-specific identifiers, states, lifecycle semantics, and API details remain at integration boundaries and are mapped explicitly to Déesse-owned concepts.
- Provider-specific workflows or semantics must not become hardcoded process-engine behavior; the engine remains standards-independent and product-neutral (Issue #30).
- The core remains a modular monolith unless a demonstrated architectural need justifies another boundary (ADR-0001, Issue #19).

## Exchanged data: portability, migration, and ownership

Where external systems exchange or mirror Déesse data, the following are defined at the contract level; detailed semantics remain with their owning issues:

| Topic | Owner |
|---|---|
| Integration boundary pattern, replaceable adapters, modular-monolith constraint | ADR-0001 / Issue #19 |
| Hybrid work-management ownership; synchronization direction and ownership per field/type; conflict handling for work items | ADR-0009 / Issue #27 |
| Stable operation identity, idempotency keys, retry/deduplication, deterministic reconciliation/convergence, compensation | Issue #62 |
| Standards independence of the process engine | Issue #30 / ADR-0012 |
| Staged self-hosting tracking | Issue #53 |

- Data portability and migration behavior for exchanged data are defined per capability contract, including authoritative ownership during coexistence and rollback expectations.
- Detailed retry, deduplication, and convergence semantics are owned by **Issue #62**; this specification references them and does not duplicate them.
- Process-work ownership remains with **Issue #27**; this specification does not redefine it.

## Ownership map and gap assignment

Existing decisions are mapped, not duplicated:

- **ADR-0001 / Issue #19** owns the ports-and-adapters pattern, dependency inversion, replaceable adapters, and the modular-monolith starting point. This specification does not re-decide them.
- **ADR-0009 / Issue #27** owns hybrid Déesse/external work-management ownership and synchronization semantics for work items. This specification does not re-decide them.
- **Issue #62** owns the detailed idempotency and reconciliation contract. This specification references it for exchanged-data behavior.

Gaps assigned by this specification:

- The capability-contract model itself (identity, versioning, evolution, conformance testing expectations) is defined here as a design-stage baseline.
- Per-product adapter catalogs and contract catalogs for specific external systems remain open; they are candidates for ADR drafting through the [ADR process](README.md) once individual integrations are scoped.

## Non-goals

- Selecting any provider or integration product.
- Re-deciding choices owned by ADR-0001 (#19), ADR-0009 (#27), or Issue #62.
- Defining detailed retry, deduplication, convergence, or compensation semantics (owned by #62).
- Claiming implemented runtime capability or formal process-model acceptance.

## Related work

- Issue #61 (this work item), Issue #53 (parent tracking), Issue #19 (ADR-0001), Issue #27 (ADR-0009), Issue #62 (idempotency/reconciliation contract), Issue #30 (standards independence).
