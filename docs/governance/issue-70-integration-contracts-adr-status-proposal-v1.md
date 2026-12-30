# Issue #70 — Clarify proposed ADR status in integration-contracts.md (proposal v1)

**Work item:** [#70](https://github.com/heiko-jakob/deesse/issues/70)  
**Proposal revision:** 1  
**Status:** Proposal v1 — preparation artifact only (not implementation and not implementation authorization)  
**Base commit:** `36fda80` (`master`)

## Problem / Scope

`docs/architecture/integration-contracts.md` references `ADR-0001` (Issue `#19`), `ADR-0009` (Issue `#27`), and `ADR-0012` (Issue `#30`) as if they are accepted, owning decisions (e.g., `"owns"`, `"remains with ADR-XXXX"`, `"Existing decisions"`). However, `docs/architecture/README.md` explicitly states:
- `### Active (Accepted) — None yet.`
- `### Historical (Superseded / Rejected / Deprecated) — None yet.`

All ADR-numbered items (`ADR-0001`–`ADR-0023`) currently exist only as open GitHub issues (proposals), not accepted ADR documents.

Target file: `docs/architecture/integration-contracts.md` (not edited until review passes and separate explicit authorization is recorded).

Out of scope:
- Accepting or drafting ADRs (`#19`, `#27`, `#30`).
- Modifying `docs/architecture/README.md` or changing any technical capability-contract semantics.

## Proposed exact changes

Update `docs/architecture/integration-contracts.md` only:

1. **Top status note (below the existing `**Status:**` paragraph):** Add an explicit ADR-status note:
   > **ADR status note:** Per the architecture index (`README.md`: *Active (Accepted) — None yet*), no ADRs have been accepted yet. References to `ADR-0001` (Issue #19), `ADR-0009` (Issue #27), and `ADR-0012` (Issue #30) below denote **Proposed** ADRs tracked in open GitHub issues, not accepted decisions.

2. **Inline ADR references (update phrasing consistently):**
   - Line 46: `"common adapter-boundary expectations remain with ADR-0001 (Issue #19)"` → `"common adapter-boundary expectations are proposed in ADR-0001 (Issue #19, status: Proposed)"`.
   - Line 75: `"consistent with ADR-0001 (Issue #19)"` → `"consistent with proposed ADR-0001 (Issue #19, status: Proposed)"`.
   - Line 82: `"(ADR-0001, Issue #19)"` → `"(proposed ADR-0001, Issue #19, status: Proposed)"`.
   - Line 93–94 (table header): `| Topic | Owner |` → `| Topic | Tracking issue / proposed ADR |`.
   - Line 94: `| ... | ADR-0001 / Issue #19 |` → `| ... | Issue #19 / ADR-0001 (Proposed) |`.
   - Line 95: `| ... | ADR-0009 / Issue #27 |` → `| ... | Issue #27 / ADR-0009 (Proposed) |`.
   - Line 97: `| ... | Issue #30 / ADR-0012 |` → `| ... | Issue #30 / ADR-0012 (Proposed) |`.
   - Lines 105–107 (under `## Ownership map and gap assignment`):
     - `"Existing decisions are mapped, not duplicated:"` → `"Related work items and proposed ADRs are mapped, not duplicated:"`
     - `"**ADR-0001 / Issue #19** owns the ports-and-adapters pattern..."` → `"**ADR-0001 / Issue #19 (status: Proposed)** proposes the ports-and-adapters pattern..."`
     - `"**ADR-0009 / Issue #27** owns hybrid Déesse/external work-management ownership..."` → `"**ADR-0009 / Issue #27 (status: Proposed)** proposes hybrid Déesse/external work-management ownership..."`
     - `"**Issue #62** owns the detailed idempotency and reconciliation contract."` → `"**Issue #62** tracks the detailed idempotency and reconciliation contract."` (keeps clear distinction between issue tracking and accepted decision).
   - Line 117 (`## Non-goals`): `"Re-deciding choices owned by ADR-0001 (#19), ADR-0009 (#27), or Issue #62."` → `"Re-deciding choices proposed in ADR-0001 (#19, Proposed), ADR-0009 (#27, Proposed), or tracked in Issue #62."`
   - Line 123 (`## Related work`): append `(Proposed)` to `ADR-0001`, `ADR-0009`, and add `/ ADR-0012 (Proposed)` to `Issue #30`.

## Acceptance criteria coverage

- **#70 AC 1** (`integration-contracts.md` no longer treats proposed ADRs as accepted/owning decisions): Covered by changes 1–2.
- **#70 AC 2** (All ADR references include their current status `Proposed`): Covered by changes 1–2 across lines 46, 75, 82, 94–97, 105–107, 117, 123.
- **#70 AC 3** (Consistent with `docs/architecture/README.md` `"Active (Accepted): None yet"`): Explicitly stated in the new ADR-status note and consistent throughout.

## Risk classification and rationale

**Initial classification (Developer):** **Lower-risk**

Rationale:
- Documentation accuracy fix aligning ADR citations with the authoritative index (`docs/architecture/README.md`).
- Does not make, accept, or alter any architectural decision, security boundary, code, or governance authority.

## Verification plan

1. Verify this proposal-only commit passes the `#84` scope test (`docs/governance/`-only).
2. After authorized edit to `docs/architecture/integration-contracts.md`, verify zero remaining `"owns"`/`"remains with ADR"`/`"Existing decisions"` phrasing for ADRs in the file and confirm all `ADR-` occurrences include `Proposed`.
3. Verify CI `Check local Markdown links and anchors (Debian)` passes on the implementation PR.

## Participation record

| Actor | Contribution capacity | Scope | Participation |
|---|---|---|---|
| Antigravity (Gemini, operated by Heiko Jakob) | Developer | Draft Proposal v1 artifact for Issue #70 (preparation only; target file unchanged) | Actually performed 2026-12-30 |
