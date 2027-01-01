# Issue #81 — Separate planned checks from available checks (proposal v1)

**Work item:** [#81](https://github.com/heiko-jakob/deesse/issues/81)  
**Proposal revision:** 1  
**Status:** Proposal v1 — preparation artifact only (not implementation and not implementation authorization)  
**Base commit:** `36fda80` (`master`)

## Problem / Scope

1. In `CONTRIBUTING.md` under `## Local checks`, the three planned `make test*` targets (`make test`, `make test-bootstrap`, `make test-process-conformance`) appear directly beneath the real, CI-enforced `lychee` check with no subsection separation. Readers may mistake the planned targets for available checks.
2. In `.github/ISSUE_TEMPLATE/inspection.yml`, the `evidence` field asks to link test results/CI runs but does not explicitly instruct contributors to state which relevant checks were **not run or are not yet available** and why (unlike `.github/PULL_REQUEST_TEMPLATE.md`, which already requires this).

Target files (not edited until review passes and separate explicit authorization is recorded):
1. `CONTRIBUTING.md` (`## Local checks`)
2. `.github/ISSUE_TEMPLATE/inspection.yml` (`evidence` field description)

Out of scope:
- Implementing the planned `make test*` targets or modifying CI workflows.
- Modifying `.github/PULL_REQUEST_TEMPLATE.md` (already requires disclosing unrun checks and why).

## Proposed exact changes

### 1. `CONTRIBUTING.md` (`## Local checks`)
- Insert `### Available checks` directly above `### Markdown links and local anchors`, demoting the latter to `#### Markdown links and local anchors` (preserving the `#markdown-links-and-local-anchors` heading anchor slug).
- Insert `### Planned checks (not yet available)` directly above `"The following Make targets are planned for Phase 1; they are not yet established as available checks:"` and tighten the closing note to:
  ````markdown
  ### Planned checks (not yet available)

  The following Make targets are planned for Phase 1; they **do not exist yet** and must not be reported as run or passed:

  ```bash
  make test
  make test-bootstrap
  make test-process-conformance
  ```

  Until these targets are implemented, run only the available checks applicable to the changed files and explicitly state in the pull request or inspection record which relevant checks were not run or are not yet available and why.
  ````

### 2. `.github/ISSUE_TEMPLATE/inspection.yml` (`evidence` field)
Replace:
```yaml
      description: Link reports, test results, review records, CI runs, commit SHAs, or other evidence. Evidence is required before recording a performed result; for a planned inspection, leave this blank.
```
With:
```yaml
      description: Link reports, test results, review records, CI runs, commit SHAs, or other evidence. State explicitly which relevant checks were not run or are not yet available and why. Evidence is required before recording a performed result; for a planned inspection, leave this blank.
```

## Acceptance criteria coverage

- **#81 AC 1** (*Finding fixed, or explicitly accepted as-is with rationale recorded*): Satisfied once `CONTRIBUTING.md` clearly separates `### Available checks` from `### Planned checks (not yet available)` and `inspection.yml` requires explicitly disclosing unrun/unavailable checks.
- **#81 AC 2** (*Changes pass documentation-links workflow where applicable*): Verified by CI `Check local Markdown links and anchors (Debian)` on the implementation PR (anchor `#markdown-links-and-local-anchors` is preserved).
- **#81 AC 3** (*Implementation follows the #66 bootstrap review gate*): Satisfied by this proposal-only artifact, review, and separate explicit authorization prior to editing target files.

## Risk classification and rationale

**Initial classification (Developer):** **Lower-risk**

Rationale:
- Reorganizes documentation headings to distinguish available checks from unimplemented `make` targets and aligns `inspection.yml` wording with the existing PR template.
- Does not modify CI workflows, scripts, tests, templates' required fields, or governance authority.

## Verification plan

1. Verify this proposal-only commit passes the `#84` scope test (`docs/governance/`-only).
2. After authorized edits, validate `.github/ISSUE_TEMPLATE/inspection.yml` parses cleanly as YAML (`python` check or GitHub form syntax check).
3. Verify `git diff` touches only `CONTRIBUTING.md` (`## Local checks`) and `.github/ISSUE_TEMPLATE/inspection.yml` (`evidence` description).
4. Confirm CI `Check local Markdown links and anchors (Debian)` passes on the implementation PR (confirming zero broken `#markdown-links-and-local-anchors` anchors).

## Participation record

| Actor | Contribution capacity | Scope | Participation |
|---|---|---|---|
| Antigravity (Gemini, operated by Heiko Jakob) | Developer | Draft Proposal v1 artifact for Issue #81 (preparation only; target files unchanged) | Actually performed 2026-12-30 |
