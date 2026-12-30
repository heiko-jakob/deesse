# Issue #76 — Add explicit authority table (proposal v1)

**Work item:** [#76](https://github.com/heiko-jakob/deesse/issues/76)  
**Proposal revision:** 1  
**Status:** Proposal v1 — preparation artifact only (not implementation and not implementation authorization)  
**Base commit:** `ea6e21c` (`master`)

## Problem / Scope

Repository documents distinguish review recommendations, bootstrap implementation authorization, formal product acceptance, and formal decision-point approval, but have no single summary table showing the current holder (or `undefined`) for each authority type.

Option A adds a **purely descriptive** authority-boundaries table in `CONTRIBUTING.md` (reflecting only already-documented state — creating or altering **zero** authority) and links to it from `CONTRIBUTING/BOOTSTRAP-REVIEW-GATE.md` and `CONTRIBUTING/PROCESS-MAPPING.md`.

Target files (not edited until review passes and separate explicit authorization is recorded):
1. `CONTRIBUTING.md` (new `### Current authority boundaries` subsection under `## Guidance precedence and conflicts`)
2. `CONTRIBUTING/BOOTSTRAP-REVIEW-GATE.md` (cross-reference link under `§5 Implementation authorization`)
3. `CONTRIBUTING/PROCESS-MAPPING.md` (cross-reference link under `## Interpretation rules` rule 4)

Out of scope:
- Granting or assigning formal product-acceptance authority or new decision-point approval authority (tracked in `#12` and `#64`).
- Modifying any existing authority rule or bootstrap gate requirement.

## Proposed exact changes

### 1. `CONTRIBUTING.md` (under `## Guidance precedence and conflicts`)
Add subsection:
```markdown
### Current authority boundaries

This table summarizes the currently documented state only. It does **not** grant, assign, or alter any process authority.

| Authority type | Current holder / state | Scope and basis |
|---|---|---|
| Review recommendation | Assigned `Reviewer` contribution capacity | Evaluates work and recommends an outcome; **does not** authorize implementation, accept products, or approve decision points ([Reviewer guide](CONTRIBUTING/REVIEWER.md)). |
| Bootstrap implementation authorization (Déesse itself) | `Heiko Jakob` (repository owner and maintainer) | Temporary bootstrap gate only ([BOOTSTRAP-REVIEW-GATE.md](CONTRIBUTING/BOOTSTRAP-REVIEW-GATE.md) §5); does **not** govern other Projects managed using Déesse. |
| Formal product acceptance | `undefined` | Process-model gap tracked in Issues #12 and #64; review, PR merge, or issue closure is **not** formal product acceptance. |
| Formal decision-point approval | `system-owner` role for `installation-ready` (unassigned in repository); all other decision points `undefined` | Only `installation-ready` has a documented responsible role ([Decision points](docs/process/decision-points.md)). |
```
*(In `CONTRIBUTING.md`, the relative links above resolve from the repository root; they are inside a Markdown code fence here so this proposal archive under `docs/governance/` contains no broken relative links.)*

### 2. `CONTRIBUTING/BOOTSTRAP-REVIEW-GATE.md` (§5)
Add one cross-reference sentence at the end of `## 5. Implementation authorization`:
```markdown
For the consolidated overview of review, authorization, acceptance, and approval boundaries, see [Current authority boundaries](../CONTRIBUTING.md#current-authority-boundaries).
```

### 3. `CONTRIBUTING/PROCESS-MAPPING.md` (Interpretation rule 4)
Append to rule 4 (`Do not infer authority.`):
```markdown
See [Current authority boundaries](../CONTRIBUTING.md#current-authority-boundaries) for the currently documented state.
```

## Acceptance criteria coverage

- **#76 AC 1** (*Finding fixed, or explicitly accepted as-is with rationale recorded*): Satisfied once the table is added in `CONTRIBUTING.md` and referenced from `BOOTSTRAP-REVIEW-GATE.md` and `PROCESS-MAPPING.md`.
- **#76 AC 2** (*Changes pass documentation-links workflow where applicable*): Verified by CI `Check local Markdown links and anchors (Debian)` (including the new `#current-authority-boundaries` anchor).
- **#76 AC 3** (*Implementation follows the #66 bootstrap review gate*): Satisfied by this proposal-only artifact, review, and separate explicit authorization prior to editing target files.

## Risk classification and rationale

**Initial classification (Developer):** **Lower-risk**

Rationale:
- Purely descriptive consolidation of authority boundaries already documented across `CONTRIBUTING.md`, `BOOTSTRAP-REVIEW-GATE.md`, `PROCESS-MAPPING.md`, and `docs/process/decision-points.md`.
- Creates, removes, or reassigns **zero** authority; leaves formal product acceptance and non-`installation-ready` approvals explicitly `undefined`.

## Verification plan

1. Verify this proposal-only commit passes the `#84` scope test (`docs/governance/`-only).
2. After authorized edits, verify each row matches existing source docs verbatim with no invented authority.
3. Confirm CI `Check local Markdown links and anchors (Debian)` passes (validating `#current-authority-boundaries` anchor resolution).

## Participation record

| Actor | Contribution capacity | Scope | Participation |
|---|---|---|---|
| Antigravity (Gemini, operated by Heiko Jakob) | Developer | Draft Proposal v1 artifact for Issue #76 (Option A; preparation only, target files unchanged) | Actually performed 2026-12-30 |
