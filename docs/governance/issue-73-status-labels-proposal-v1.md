# Issue #73 — Create the six bootstrap review-gate status labels (proposal v1)

**Work item:** [#73](https://github.com/heiko-jakob/deesse/issues/73)  
**Proposal revision:** 1  
**Status:** Proposal v1 — preparation artifact only (not implementation and not implementation authorization)  
**Base commit:** `8fc0a54` (`master`)

## Problem / Scope

[CONTRIBUTING/BOOTSTRAP-REVIEW-GATE.md](../../CONTRIBUTING/BOOTSTRAP-REVIEW-GATE.md) §2 defines six status labels to communicate a work item's bootstrap-gate state as a GitHub-specific status projection. None of the six labels currently exist in `heiko-jakob/deesse`, preventing the status vocabulary from being exercised on active work items (including [#66](https://github.com/heiko-jakob/deesse/issues/66) and Phase 1 follow-ups).

This proposal covers only:
1. Creating the six GitHub labels with names, hex colors, and descriptions consistent with the repository's existing label set.
2. Recording label creation on Issue #66.
3. Projecting the current evidenced state onto active Phase 1 issues, without treating labels as authority.

Out of scope:
- Modifying repository files, workflow YAML, or `adr` label work ([#80](https://github.com/heiko-jakob/deesse/issues/80)).
- Modifying the bootstrap gate policy or granting implementation authorization via labels.

## Proposed exact changes

Create the following six labels in `heiko-jakob/deesse` (via `gh label create` or GitHub UI) after review and explicit owner authorization:

| Label name | Color | Description |
|---|---|---|
| `needs-specification` | `#d4c5f9` | `Bootstrap gate: need, scope, constraints, or acceptance criteria are not yet reviewable` |
| `solution-proposed` | `#0e8a16` | `Bootstrap gate: a versioned solution proposal exists` |
| `review-in-progress` | `#fbca04` | `Bootstrap gate: a Reviewer is assessing the exact proposal revision` |
| `changes-requested` | `#d93f0b` | `Bootstrap gate: blocking findings remain or correction is required` |
| `review-passed` | `#1d76db` | `Bootstrap gate: exact proposal revision passed review` |
| `implementation-authorized` | `#0052cc` | `Bootstrap gate: separate explicit implementation authorization recorded` |

After creation:
1. Post a comment on Issue #66 recording that all six labels were created with the colors and descriptions above, reiterating that labels are projections only and records remain authoritative.
2. Apply current evidenced status labels to active Phase 1 issues (`#73`, `#84`, `#74`, `#86`, `#87`, `#71`, `#82`, `#66`) strictly matching each issue's linked record state.

## Acceptance criteria coverage

- **#73 AC 1** (*Finding fixed, or explicitly accepted as-is with rationale recorded*): Satisfied once the six labels exist in the repository and creation is recorded on `#66`.
- **#73 AC 2** (*Changes pass documentation-links workflow where applicable*): Not applicable to GitHub label metadata; applies to this proposal file if committed and integrated into a branch checked by lychee.
- **#73 AC 3** (*Implementation follows the #66 bootstrap review gate*): Satisfied by reviewing this exact Proposal v1 revision and recording separate explicit implementation authorization before creating the labels.

## Risk classification and rationale

**Initial classification (Developer):** **Lower-risk**

Rationale:
- GitHub labels are non-authoritative UI projections per `CONTRIBUTING/BOOTSTRAP-REVIEW-GATE.md` §2 and §7 ("A label never creates authority or substitutes for evidence").
- Label creation is reversible, does not alter repository files or branch protection, and does not change security/trust boundaries, authorization rules, safety, irreversible data, architecture decisions, or governance authority.
- **Second-opinion note:** Under Gate §4, if the Reviewer agrees this is lower-risk, a disclosed second-opinion review is eligible if the owning authority explicitly accepts residual review risk before implementation. The Reviewer may assess or challenge this classification; any dispute defaults to high-risk.

## Verification plan

1. Run `gh label list --repo heiko-jakob/deesse --limit 100 --json name,color,description` and verify all six labels exist with exact names, colors, and descriptions matching the table above.
2. Verify the creation-record comment exists on Issue #66.
3. Verify applied status labels match each Phase 1 issue's authoritative record (no issue labeled `implementation-authorized` without a separate authorization comment).

## Participation record

| Actor | Contribution capacity | Scope | Participation |
|---|---|---|---|
| Antigravity (Gemini, operated by Heiko Jakob) | Developer | Draft Proposal v1 artifact for Issue #73 (preparation only; no labels created) | Actually performed 2026-12-30 |
