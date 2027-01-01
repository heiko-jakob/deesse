# Issue #79 — Mark metamodel references as proposed/unaccepted (proposal v1)

**Work item:** [#79](https://github.com/heiko-jakob/deesse/issues/79)  
**Proposal revision:** 1  
**Status:** Proposal v1 — preparation artifact only (not implementation and not implementation authorization)  
**Base commit:** `36fda80` (`master`)

## Problem / Scope

`README.md` references the process metamodel in two places without indicating that it is currently proposed and unaccepted:
1. Under `## Target Repository Structure` (line 386): `model/metamodel/` directory tree entry.
2. Under `## Roadmap` → `### Phase 3: Process Engine` (line 803): `- Process metamodel`.

No accepted metamodel specification exists under `docs/process/`; the candidate exists only as [Issue #12](https://github.com/heiko-jakob/deesse/issues/12) and [draft PR #52](https://github.com/heiko-jakob/deesse/pull/52). (`docs/process/decision-points.md` line 125 already explicitly states that draft PR `#52`'s proposed metamodel remains unaccepted.)

Target file: `README.md` (not edited until review passes and separate explicit authorization is recorded).

Out of scope:
- Accepting, modifying, or reviewing draft PR `#52` or Issue `#12`.
- Resolving metamodel level/state/approver inconsistencies (tracked separately in `#83`).
- Structural README deduplication (tracked separately in `#77`).

## Proposed exact changes

Update `README.md` only:

1. **Under `## Target Repository Structure`**, immediately below the existing intro line (`The following tree is a proposed target structure. Directories and components shown here are not necessarily present in the current repository.`), add:
   ```markdown
   **Metamodel status:** The process metamodel referenced below (`model/metamodel/`) is currently **proposed and unaccepted** ([Issue #12](https://github.com/heiko-jakob/deesse/issues/12), [draft PR #52](https://github.com/heiko-jakob/deesse/pull/52)). No accepted metamodel specification exists under `docs/process/` yet.
   ```

2. **Under `## Roadmap` → `### Phase 3: Process Engine`**, replace:
   ```markdown
   - Process metamodel
   ```
   With:
   ```markdown
   - Process metamodel *(proposed/unaccepted — [Issue #12](https://github.com/heiko-jakob/deesse/issues/12), [draft PR #52](https://github.com/heiko-jakob/deesse/pull/52))*
   ```

## Acceptance criteria coverage

- **#79 AC 1** (*Finding fixed, or explicitly accepted as-is with rationale recorded*): Satisfied once both `README.md` metamodel references are explicitly marked proposed/unaccepted linking Issue `#12` and draft PR `#52`.
- **#79 AC 2** (*Changes pass documentation-links workflow where applicable*): Verified by CI `Check local Markdown links and anchors (Debian)` on the implementation PR.
- **#79 AC 3** (*Implementation follows the #66 bootstrap review gate*): Satisfied by this proposal-only artifact, review, and separate explicit authorization prior to editing `README.md`.

## Risk classification and rationale

**Initial classification (Developer):** **Lower-risk**

Rationale:
- Adds status clarification and links to already-open Issue `#12` and draft PR `#52` without altering process-model semantics, architecture, code, or governance authority.

## Verification plan

1. Verify this proposal-only commit passes the `#84` scope test (`docs/governance/`-only).
2. After authorized edit to `README.md`, inspect `git diff` to confirm only the two target locations changed.
3. Confirm CI `Check local Markdown links and anchors (Debian)` passes on the implementation PR.

## Participation record

| Actor | Contribution capacity | Scope | Participation |
|---|---|---|---|
| Antigravity (Gemini, operated by Heiko Jakob) | Developer | Draft Proposal v1 artifact for Issue #79 (preparation only; target file unchanged) | Actually performed 2026-12-30 |
