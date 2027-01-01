# Issue #69 — Branch naming convention mismatch (proposal v1)

**Work item:** [#69](https://github.com/heiko-jakob/deesse/issues/69)  
**Proposal revision:** 1  
**Status:** Proposal v1 — preparation artifact only (not implementation and not implementation authorization)  
**Base commit:** `ea6e21c` (`master`)

## Problem / Scope

`README.md` (`### The Branches`) and `CONTRIBUTING.md` (workflow step 3) document `master`, `feature/*`, `bugfix/*`, `release/*`, `hotfix/*`, `develop`, and `maintenance/*`. Historical pull requests also used `docs/*` (14+ PRs), `fix/*` (PR `#50`), `vibe/*` (PRs `#58`, `#65`), and unprefixed `issue-66-bootstrap-review-gate` (PR `#67`).

Option A aligns documentation with legitimate repository practice without codifying tool-specific (`vibe/*`), redundant (`fix/*`), or ad-hoc unprefixed branch names:
- Add `docs/*` consistently to both `README.md` and `CONTRIBUTING.md`.
- Retain `bugfix/*` (do not add `fix/*`).
- Do **not** codify `vibe/*` or unprefixed branch names; state prospectively that historical merged PRs using those names are pre-convention legacy practice (Git history is not rewritten) and all new branches must use the documented types.

Target files (not edited until review passes and separate explicit authorization is recorded):
1. `README.md` (`### The Branches`)
2. `CONTRIBUTING.md` (workflow step 3 branch table and rule list)

Out of scope:
- Rewriting Git history or renaming historical merged branches.
- Enforcing branch-name regexes via GitHub branch protection or CI workflows.

## Proposed exact changes

### 1. `README.md` (`### The Branches`)
Add this row after `bugfix/*`:
```markdown
| `docs/*`       | Documentation, process, governance, or specification changes | Hours to a few days |
```
Append a one-sentence prospective note directly below the table:
```markdown
Historical merged pull requests that used `fix/*`, `vibe/*`, or unprefixed branch names are pre-convention legacy practice (history is not rewritten); all new branches must use the documented branch types above.
```

### 2. `CONTRIBUTING.md` (workflow step 3)
Add the matching row to the branch table after `bugfix/*`:
```markdown
| `docs/*` | Documentation, process, governance, or specification changes | Active integration line (normally `develop`, or `master` if no `develop` exists) | Pull request to the same integration line after review and verification | Hours to a few days |
```
Add matching item `8. **\`docs/*\`:**` to the numbered branch rules list, and add the same prospective note about historical `fix/*`, `vibe/*`, and unprefixed branches.

## Acceptance criteria coverage

- **AC 1** (`README.md` lists documented branch prefixes including `docs/*`, clarifying legacy prefixes prospectively): Covered by Change 1.
- **AC 2** (`CONTRIBUTING.md` branch table consistent with `README.md`): Covered by Change 2.
- **AC 3** (Each documented branch type has clear purpose and lifetime): Covered in both tables.
- **AC 4** (*No merged PR uses a branch prefix absent from the documentation*): Historical PRs are immutable Git records and are explicitly dispositioned as pre-convention legacy practice; the rule applies prospectively to all new branches and PRs.

## Risk classification and rationale

**Initial classification (Developer):** **Lower-risk**

Rationale:
- Documentation-only branch-naming alignment; does not modify code, CI, branch protections, security boundaries, or governance authority.

## Verification plan

1. Verify this proposal-only commit passes the objective `#84` scope test (`git diff --name-only origin/master HEAD` lists only `docs/governance/` files).
2. After authorized edits, verify `README.md` and `CONTRIBUTING.md` list the exact same 8 branch types (`master`, `feature/*`, `bugfix/*`, `docs/*`, `release/*`, `hotfix/*`, `develop`, `maintenance/*`) and both include the prospective legacy note.
3. Confirm CI `Check local Markdown links and anchors (Debian)` passes on the implementation PR.

## Participation record

| Actor | Contribution capacity | Scope | Participation |
|---|---|---|---|
| Antigravity (Gemini, operated by Heiko Jakob) | Developer | Draft Proposal v1 artifact for Issue #69 (Option A; preparation only, target files unchanged) | Actually performed 2026-12-30 |
