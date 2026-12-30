# Issue #84 — Allow proposal-only commits before review without authorizing implementation (proposal v1)

**Work item:** [#84](https://github.com/heiko-jakob/deesse/issues/84)  
**Proposal revision:** 1  
**Status:** Proposal v1 — preparation artifact only (not implementation and not implementation authorization)  
**Base commit:** `8fc0a54` (`master`)

## Problem / Scope

There is a sequencing contradiction between `CONTRIBUTING.md` Rule 1 and `CONTRIBUTING/BOOTSTRAP-REVIEW-GATE.md` §3:
- `CONTRIBUTING.md` Rule 1 prohibits creating a "change commit" without an already reviewed proposal and explicit implementation authorization.
- `CONTRIBUTING/BOOTSTRAP-REVIEW-GATE.md` §3 requires every reviewed proposal revision to be preserved as a committed file or commit-addressed artifact so review and authorization can bind to its immutable Git identity.
- Gate §8 allows preparing a proposal before authorization, but does not explicitly distinguish a **proposal-only (evidence) commit** from an **implementation commit**.

This proposal covers bounded documentation edits to align all four affected files on the exact sequence:
`valid issue → immutable proposal-only revision commit → review of that exact revision → separate explicit implementation authorization → implementation commits`

Affected files (not edited until authorized):
1. `CONTRIBUTING.md` (Rule 1 and workflow step 2)
2. `CONTRIBUTING/BOOTSTRAP-REVIEW-GATE.md` (§§3 and 8)
3. `CONTRIBUTING/DEVELOPER.md` ("Implementation authorization precondition")
4. `.github/PULL_REQUEST_TEMPLATE.md` (bootstrap review and authorization section)

Out of scope:
- Weakening the mandatory pre-implementation review gate or allowing implementation commits before authorization.
- Changing who holds review or implementation-authorization authority.
- Resolving unrelated audit items tracked in `#68`, `#72`, `#83`, `#85`.

## Proposed exact changes

### 1. `CONTRIBUTING.md`
- **Rule 1** (currently prohibits "create a change commit"):
  Distinguish **proposal/evidence commits** from **implementation work and implementation commits**:
  > 1. **Every change requires an issue and successful proposal review before implementation.** For a valid issue, committing a proposal-only artifact strictly scoped to describing and preparing the solution is permitted as preparation/evidence so that review can bind to an immutable revision; such a commit is not implementation and does not authorize implementation. Do not start implementation work or create implementation commits without an exact, successfully reviewed solution proposal and separate explicit implementation authorization. The temporary Déesse-only bootstrap procedure is defined in [BOOTSTRAP-REVIEW-GATE.md](CONTRIBUTING/BOOTSTRAP-REVIEW-GATE.md). This gate applies only to work on Déesse itself, not work performed with Déesse for other Projects.
- **Workflow step 2** ("Propose, review, and authorize before implementation"):
  State the required sequence explicitly: valid issue → immutable proposal-only revision commit (preparation/evidence only) → review of that exact revision → separate explicit implementation authorization → implementation commits. Reiterate that material proposal changes create a new proposal revision requiring re-review and renewed authorization.

### 2. `CONTRIBUTING/BOOTSTRAP-REVIEW-GATE.md`
- **§3 ("Proposal identity and revision integrity"):**
  Add an explicit sentence clarifying that committing a proposal-only artifact in Git is a permitted preparation/evidence step required to establish an immutable reference, does **not** constitute implementation, and does **not** authorize implementation. Implementation commits remain prohibited until after successful review and separate explicit authorization.
- **§8 ("In-flight work"):**
  Update "preparing a proposal, and conducting review are permitted preparation activities, not implementation authorization" to include "committing a proposal-only artifact (preparation/evidence only)" explicitly, keeping the prohibition on implementation work and implementation commits unchanged.

### 3. `CONTRIBUTING/DEVELOPER.md`
- **"Implementation authorization precondition":**
  Add a brief opening sequence line matching `CONTRIBUTING.md` and Gate §3:
  `valid issue → immutable proposal-only revision → review → separate implementation authorization → implementation commits`
  Note that committing a proposal-only artifact is permitted preparation/evidence, while creating implementation changes or implementation commits still requires all five preconditions to be verified.

### 4. `.github/PULL_REQUEST_TEMPLATE.md`
- **"Bootstrap review and implementation authorization (work on Déesse itself)":**
  Update the guidance comment/checklist line to reflect the same sequence and state explicitly that a proposal-only commit is preparation/evidence, not implementation authorization, and that implementation commits must follow successful review and separate explicit authorization (and re-review/re-authorization on material changes).

## Acceptance criteria coverage

- **AC 1** (`CONTRIBUTING.md` distinguishes proposal/evidence commits from implementation commits and permits the former before review for a valid issue in reviewable scope): Covered by Change 1.
- **AC 2** (`CONTRIBUTING/BOOTSTRAP-REVIEW-GATE.md` explicitly states preserving a proposal revision in Git is preparation, not implementation and not authorization): Covered by Change 2.
- **AC 3** (Consistent sequence across Developer guide and PR template): Covered by Changes 3 and 4.
- **AC 4** (No wording permits implementation work/commits before authorization; material changes still require re-review/re-authorization): Explicitly preserved across all four edits.
- **AC 5** (Documentation link check passes and sequence verified against this example): Covered in Verification plan below.
- **AC 6** (Follows Issue #66 review and authorization requirements before implementation): Covered by committing this proposal-only artifact first, obtaining Muse review, and awaiting separate explicit authorization before editing any of the four target files.

## Risk classification and rationale

**Initial classification (Developer):** **Lower-risk (proposed) — explicitly flagged for Reviewer challenge**

Rationale:
- This change resolves an internal wording deadlock between `CONTRIBUTING.md` Rule 1 and `CONTRIBUTING/BOOTSTRAP-REVIEW-GATE.md` §3 without weakening the gate, removing any review requirement, altering who holds authorization authority, or permitting implementation before authorization.
- **Important challenge point for Reviewer (Muse):** Gate §4 lists "changes to governance authority" as high-risk. Please explicitly assess whether clarifying the boundary between a proposal-only commit and an implementation commit triggers high-risk classification under Gate §4. If you assess it as high-risk (or dispute lower-risk), implementation is **blocked** until an appropriately qualified independent reviewer is available (no convenience waiver permitted).

## Verification plan

1. After authorized edits, run the repository documentation-links check (`lychee --offline --include-fragments --no-progress --verbose` across all `*.md` files) and confirm exit code 0 with zero broken relative links or anchors.
2. Perform a walkthrough check using Issue #84 itself as the worked example: confirm the sequence matches (issue #84 → proposal-only commit on `feature/phase1-gate-proposals` → review → authorization → implementation commits).
3. Perform a negative check: confirm no edited sentence permits implementation work, code/config edits, or implementation commits prior to review and separate explicit authorization.
4. Review `git diff` to ensure no unrelated files or policy terms were modified.

## Participation record

| Actor | Contribution capacity | Scope | Participation |
|---|---|---|---|
| Antigravity (Gemini, operated by Heiko Jakob) | Developer | Draft Proposal v1 artifact for Issue #84 (preparation only; target files unchanged) | Actually performed 2026-12-30 |
