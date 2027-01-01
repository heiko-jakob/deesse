# Issue #78 — Resolve illustrative roles vs. unassigned bootstrap activities (proposal v1)

**Work item:** [#78](https://github.com/heiko-jakob/deesse/issues/78)  
**Proposal revision:** 1  
**Status:** Proposal v1 — preparation artifact only (not implementation and not implementation authorization)  
**Base commit:** `ea6e21c` (`master`)

## Problem / Scope

In `docs/process/roles.md`, the `## Conceptual bootstrap roles` table lists `bootstrap-operator`, `system-owner`, and `security-owner` together with a `"Possible process focus"` column, even though `docs/process/activities.md` leaves all six bootstrap activities' responsible/participating roles unassigned and only `system-owner` has a documented binding responsibility (`installation-ready` approval in `docs/process/decision-points.md`).

Option A cleanly separates the single documented binding role (`system-owner`) from a clearly marked non-normative **illustrative / candidate roles** subsection (`bootstrap-operator`, `security-owner`) outside the binding table, eliminating ambiguity without prematurely inventing a responsibility matrix before `#12`/`#13`.

Target file: `docs/process/roles.md` (not edited until review passes and separate explicit authorization is recorded).

Out of scope:
- Defining a binding activity-to-role responsibility matrix (deferred to `#12`/`#13`).
- Assigning real people or accounts to roles.
- Modifying `docs/process/activities.md` or `docs/process/decision-points.md`.

## Proposed exact changes

In `docs/process/roles.md`, replace the single 3-row table under `## Conceptual bootstrap roles` with:

```markdown
## Conceptual bootstrap roles

Only one bootstrap role currently has a documented binding responsibility in the repository:

| Role ID | Example name | Documented responsibility |
|---|---|---|
| `system-owner` | System Owner | Accountable for the system and responsible for the `installation-ready` approval identified in [Decision Points](decision-points.md) (unassigned to any person/account in this repository). |

### Illustrative / candidate roles (non-normative)

The following identifiers appear in the root README's illustrative `bootstrap-minimal` example only. They are **outside the binding role catalogue**, carry **no assigned activities** in [Activities](activities.md), and must not be treated as approved responsibilities or separation-of-duties controls:

| Role ID | Example name | Illustrative focus (non-binding) |
|---|---|---|
| `bootstrap-operator` | Bootstrap Operator | Could perform or coordinate installation configuration activities if assigned by a future accepted profile |
| `security-owner` | Security Owner | Could provide security-focused input or review if required and assigned by a future accepted profile |

Other activity, product, review, and verification assignments must be defined in a reviewed, accepted process profile before they are treated as binding process rules.
```
*(In `docs/process/roles.md`, the relative links `decision-points.md` and `activities.md` resolve inside `docs/process/`; they are inside a Markdown code fence here so this proposal archive under `docs/governance/` contains no broken relative links.)*

Keep the existing `### Illustrative assignment` subsection intact beneath it.

## Acceptance criteria coverage

- **#78 AC 1** (*Finding fixed, or explicitly accepted as-is with rationale recorded*): Satisfied once `bootstrap-operator` and `security-owner` are moved into the clearly marked non-normative section separate from `system-owner`.
- **#78 AC 2** (*Changes pass documentation-links workflow where applicable*): Verified by CI `Check local Markdown links and anchors (Debian)` on the implementation PR.
- **#78 AC 3** (*Implementation follows the #66 bootstrap review gate*): Satisfied by this proposal-only artifact, review, and separate explicit authorization prior to editing `docs/process/roles.md`.

## Risk classification and rationale

**Initial classification (Developer):** **Lower-risk**

Rationale:
- Documentation clarification separating the already-documented `system-owner` entry from non-normative README example identifiers.
- Does not create, alter, or assign any formal role, responsibility matrix, separation-of-duties policy, or governance authority.

## Verification plan

1. Verify this proposal-only commit passes the `#84` scope test (`docs/governance/`-only).
2. After authorized edit, inspect `git diff` to confirm only `docs/process/roles.md` `## Conceptual bootstrap roles` changed and `### Illustrative assignment` remains intact.
3. Confirm CI `Check local Markdown links and anchors (Debian)` passes on the implementation PR.

## Participation record

| Actor | Contribution capacity | Scope | Participation |
|---|---|---|---|
| Antigravity (Gemini, operated by Heiko Jakob) | Developer | Draft Proposal v1 artifact for Issue #78 (Option A; preparation only, target file unchanged) | Actually performed 2026-12-30 |
