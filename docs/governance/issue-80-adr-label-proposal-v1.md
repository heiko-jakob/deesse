# Issue #80 — Add `adr` label to ADR issue form (proposal v1)

**Work item:** [#80](https://github.com/heiko-jakob/deesse/issues/80)  
**Proposal revision:** 1  
**Status:** Proposal v1 — preparation artifact only (not implementation and not implementation authorization)  
**Base commit:** `ea6e21c` (`master`)

## Problem / Scope

`.github/ISSUE_TEMPLATE/adr.yml` applies no label, so ADR issues (`#19`–`#41`, 23 open issues) have no `adr` label and are difficult to filter consistently with other specialized issue forms (`problem-report`, `product`, `requirement`, etc.).

Option A:
1. Create the `adr` GitHub label (`#6f42c1`, `Architecture Decision Record (ADR) proposal or record`).
2. Add `labels: ["adr"]` to `.github/ISSUE_TEMPLATE/adr.yml`.
3. Retroactively apply the `adr` label to open ADR issues `#19`–`#41`.

Out of scope:
- Modifying `docs/architecture/decisions/template.md` (`labels` is GitHub issue-form metadata not present in the Markdown ADR template — intentional difference explicitly documented in the PR per the PR template synchronization check).
- Changing ADR content or acceptance status.

## Proposed exact changes

1. **GitHub label creation:**
   - Name: `adr`
   - Color: `#6f42c1`
   - Description: `Architecture Decision Record (ADR) proposal or record`
2. **`.github/ISSUE_TEMPLATE/adr.yml`:**
   Add `labels: ["adr"]` immediately after `title: "ADR: "`:
   ```yaml
   name: Architecture Decision Record
   description: Propose or record an architectural decision using Déesse's ADR template
   title: "ADR: "
   labels: ["adr"]
   ```
3. **Retroactive tagging:** Apply `adr` label to open ADR issues `#19` through `#41` (23 issues).

## Acceptance criteria coverage

- **#80 AC 1** (*Finding fixed, or explicitly accepted as-is with rationale recorded*): Satisfied once the `adr` label exists, `adr.yml` applies it automatically, and open ADR issues `#19`–`#41` are tagged.
- **#80 AC 2** (*Changes pass documentation-links workflow where applicable*): Verified by CI `Check local Markdown links and anchors (Debian)` on the implementation PR.
- **#80 AC 3** (*Implementation follows the #66 bootstrap review gate*): Satisfied by this proposal-only artifact, review, and separate explicit authorization prior to creating the label or editing `adr.yml`.

## Risk classification and rationale

**Initial classification (Developer):** **Lower-risk**

Rationale:
- GitHub UI label metadata and issue-form auto-labeling only; reversible and does not alter ADR acceptance, code, or governance authority.

## Verification plan

1. Verify this proposal-only commit passes the `#84` scope test (`docs/governance/`-only).
2. Validate `.github/ISSUE_TEMPLATE/adr.yml` parses cleanly as YAML (`python` `yaml.safe_load`).
3. After authorized label creation and tagging, verify via `gh label list` and `gh issue list --label adr --state open --limit 50` that all 23 ADR issues (`#19`–`#41`) carry `adr`.
4. Confirm CI `Check local Markdown links and anchors (Debian)` passes on the PR and document the intentional `labels` difference from `docs/architecture/decisions/template.md` in the PR checklist.

## Participation record

| Actor | Contribution capacity | Scope | Participation |
|---|---|---|---|
| Antigravity (Gemini, operated by Heiko Jakob) | Developer | Draft Proposal v1 artifact for Issue #80 (Option A; preparation only, no labels created or files edited) | Actually performed 2026-12-30 |
