# Issue #84 — Allow proposal-only commits before review without authorizing implementation (proposal v3)

**Work item:** [#84](https://github.com/heiko-jakob/deesse/issues/84)  
**Proposal revision:** 3 (supersedes Proposal v2, commit `e04ef7bbe9370a2632f38984606291a1871ef4c0aaddeea5a3784a3f9cbc6cdd`, blob `223253a1f414798556be0226216cdfcd6e304eb8970e161ed79e3bcfb303a76e`, and Proposal v1, commit `a87dbe30d375270bf214b8c3337b7ea1c87d9883622869e09a8094b6758aab10`, blob `730983a3bc0cc972e9521d94f40eeff6a9d4ba37f6b3291bb5cff76b7e9ad582`)  
**Status:** Proposal v3 — preparation artifact only (not implementation and not implementation authorization)  
**Base commit:** `e6f2f41` (`master`, post-PR #88 merge; v2 was based on `8fc0a54`)  
**Changes from v2:** Addresses independent PR #89 review ([comment 8231443569](https://github.com/heiko-jakob/deesse/pull/89#issuecomment-8231443569), `MAJOR-1` and `MAJOR-2`, CI job `52817695292`):
1. Fixes the broken repository-relative Markdown link in the `CONTRIBUTING.md` Rule 1 blockquote by rendering `[BOOTSTRAP-REVIEW-GATE.md](CONTRIBUTING/BOOTSTRAP-REVIEW-GATE.md)` as inline code so Lychee does not resolve a repo-root path relative to `docs/governance/`. No substantive rule wording changed from v2.
2. Explicitly requires PR #89 verification evidence to record the prior CI failure (job `52817695292`) and report pass only after the updated PR passes `Check local Markdown links and anchors (Debian)`.

## Problem / Scope

There is a sequencing contradiction between `CONTRIBUTING.md` Rule 1 and `CONTRIBUTING/BOOTSTRAP-REVIEW-GATE.md` §3:
- `CONTRIBUTING.md` Rule 1 prohibits creating a "change commit" without an already reviewed proposal and explicit implementation authorization.
- `CONTRIBUTING/BOOTSTRAP-REVIEW-GATE.md` §3 requires every reviewed proposal revision to be preserved as a committed file or commit-addressed artifact so review and authorization can bind to its immutable Git identity.
- Gate §8 allows preparing a proposal before authorization, but does not explicitly distinguish a **proposal-only (evidence) commit** from an **implementation commit**.

This proposal covers bounded documentation edits to align all four affected files on the exact sequence (`CORE-1`):
`valid issue → immutable proposal-only revision commit → review of that exact revision → separate explicit implementation authorization → implementation commits`

Affected files (not edited beyond already-authorized v2 content; updated PR #89 archive waits for independent review of v3 and renewed authorization):
1. `CONTRIBUTING.md` (Rule 1 and workflow step 2)
2. `CONTRIBUTING/BOOTSTRAP-REVIEW-GATE.md` (§§3 and 8)
3. `CONTRIBUTING/DEVELOPER.md` ("Implementation authorization precondition")
4. `.github/PULL_REQUEST_TEMPLATE.md` (bootstrap review and authorization section)

Out of scope:
- Weakening the mandatory pre-implementation review gate or allowing implementation commits before authorization.
- Introducing implied authorization, self-authorization, or changes to who holds review or implementation-authorization authority.
- Resolving unrelated audit items tracked in `#68`, `#72`, `#83`, `#85`.

## Enforceable proposal-only commit scope test (`MINOR-1` / `MAJOR-1`)

Classification of a commit as **proposal-only** must be determined objectively from changed paths and commit content (`git diff --name-only` and diff inspection), **not** from author intent or commit-message wording:

1. **Allowed paths:** A proposal-only commit may add or update **only** versioned proposal/evidence artifact files under `docs/governance/` (e.g., `docs/governance/<issue>-proposal-v<N>.md`).
2. **Forbidden paths and content:** A proposal-only commit must **not** add, modify, rename, or delete any target file, source code, configuration, tests, templates, workflows, or implementation scaffolding in the same commit.
3. **Failure rule:** Any commit that touches any path outside `docs/governance/` — or modifies any target file whose change is the subject of the proposal — is **not** a proposal-only commit. It is classified as an **implementation commit** and remains strictly prohibited before successful review of the exact proposal revision and separate explicit implementation authorization.

*(Note: Preserving earlier proposal revisions verbatim — e.g., keeping `*-proposal-v1.md` and `*-proposal-v2.md` intact when adding `*-proposal-v3.md` — maintains immutable revision history and satisfies Gate §3.)*

## Proposed exact changes

### 1. `CONTRIBUTING.md`
- **Rule 1** (currently prohibits "create a change commit"):
  > 1. **Every change requires an issue and successful proposal review before implementation.** For a valid issue, committing a **proposal-only artifact** is permitted as preparation/evidence so that review can bind to an immutable revision, **provided it passes the objective scope test**: the commit adds or updates only versioned proposal/evidence files under `docs/governance/` and touches no target file, source code, configuration, tests, templates, workflows, or implementation scaffolding. Such a commit is preparation/evidence only — it is **not** implementation and does **not** authorize implementation. Any commit outside that scope is an implementation commit. Do not start implementation work or create implementation commits without an exact, successfully reviewed solution proposal and separate explicit implementation authorization. The temporary Déesse-only bootstrap procedure is defined in `[BOOTSTRAP-REVIEW-GATE.md](CONTRIBUTING/BOOTSTRAP-REVIEW-GATE.md)`. This gate applies only to work on Déesse itself, not work performed with Déesse for other Projects.
  *(In `CONTRIBUTING.md` itself, the Markdown link `[BOOTSTRAP-REVIEW-GATE.md](CONTRIBUTING/BOOTSTRAP-REVIEW-GATE.md)` resolves cleanly from the repository root; it is rendered as inline code above so this proposal archive under `docs/governance/` does not contain a broken relative link.)*
- **Workflow step 2** ("Propose, review, and authorize before implementation"):
  State the required sequence explicitly: `valid issue → immutable proposal-only revision commit (preparation/evidence only, docs/governance/ only) → review of that exact revision → separate explicit implementation authorization → implementation commits`. Reiterate that material proposal changes create a new proposal revision requiring re-review and renewed authorization, and that no wording implies self-authorization or implementation permission before authorization.

### 2. `CONTRIBUTING/BOOTSTRAP-REVIEW-GATE.md`
- **§3 ("Proposal identity and revision integrity"):**
  Add an explicit paragraph stating:
  - Committing a proposal-only artifact in Git is a permitted preparation/evidence step required to establish an immutable reference, provided the commit passes the objective scope test: **only** versioned proposal/evidence files under `docs/governance/`, with zero changes to target files, source code, configuration, tests, templates, workflows, or implementation scaffolding.
  - This commit does **not** constitute implementation and does **not** authorize implementation. Any commit touching paths outside `docs/governance/` is an implementation commit and remains strictly prohibited until after successful review and separate explicit authorization.
- **§8 ("In-flight work"):**
  Update the permitted preparation activities list to explicitly include `"committing a proposal-only artifact under docs/governance/ (preparation/evidence only, passing the §3 scope test)"`, while keeping the prohibition on implementation work and implementation commits unchanged (and preserving the pre-adoption owner-operated review paragraph merged via PR #88).

### 3. `CONTRIBUTING/DEVELOPER.md`
- **"Implementation authorization precondition":**
  Add the consistent sequence line:
  `valid issue → immutable proposal-only revision (docs/governance/ only) → review → separate explicit implementation authorization → implementation commits`
  Note that committing a proposal-only artifact passing the Gate §3 scope test is permitted preparation/evidence, while creating implementation changes or implementation commits still requires all five preconditions to be verified.

### 4. `.github/PULL_REQUEST_TEMPLATE.md`
- **"Bootstrap review and implementation authorization (work on Déesse itself)":**
  Update the guidance/checklist text to reflect the same sequence and state explicitly that a proposal-only commit (verifiable as `docs/governance/`-only via `git diff --name-only`) is preparation/evidence, not implementation authorization, and that implementation commits must follow successful review and separate explicit authorization (plus re-review/re-authorization on material changes).

## Worked negative counterexamples (`MINOR-2` / `MAJOR-1`)

To verify enforcement under Gate §9 (not wording inspection alone), the following three counterexamples must be walked through and recorded in the implementation PR verification evidence:

### Counterexample A — Implementation commit/PR with missing authorization
- **Scenario:** Valid issue `#N` exists and proposal-only commit `P1` adds `docs/governance/issue-N-proposal-v1.md` (passes scope test). Contributor then opens a PR with an implementation commit modifying a target file (e.g., `CONTRIBUTING.md`) without a separate Gate §5 implementation-authorization record.
- **Inspection check:** Gate §9 checks PR traceability fields and linked issue records.
- **Missing evidence identified:** No separate explicit implementation-authorization record naming decision-maker, authority basis, exact revision `P1`, review record, and confirmed risk classification.
- **Result:** **REJECTED** by maintainer inspection. Issue/PR record logs the missing evidence and rejection outcome.

### Counterexample B — Material change without re-review and renewed authorization
- **Scenario:** Valid issue `#N` has Proposal v1 (blob `B1`), reviewed (`REVIEW PASSED`) and authorized for implementation. Contributor materially revises the proposal to Proposal v2 (blob `B2`, different scope/rule), then attempts to commit implementation referencing v1's authorization.
- **Inspection check:** Gate §9 compares exact reviewed/authorized blob SHA (`B1`) against the current proposal revision (`B2`).
- **Missing evidence identified:** Revision mismatch (`B1 ≠ B2`); no successful review record or renewed authorization exists for `B2`.
- **Result:** **REJECTED** by maintainer inspection until `B2` receives fresh review (independent if high-risk) and renewed explicit authorization.

### Counterexample C — Proposal-only scope-test violation
- **Scenario:** Before review or authorization on issue `#N`, a contributor creates a commit titled `"docs(governance): add proposal v1"` that changes both `docs/governance/issue-N-proposal-v1.md` and `CONTRIBUTING.md`.
- **Inspection check:** Run `git diff --name-only <parent> <commit>`.
- **Violation identified:** Output includes `CONTRIBUTING.md` (outside `docs/governance/` and a target file).
- **Result:** Fails the objective scope test; classified as an **unauthorized implementation commit** and **REJECTED** regardless of commit message or stated intent.

## Acceptance criteria coverage

- **AC 1** (`CONTRIBUTING.md` distinguishes proposal/evidence commits from implementation commits with enforceable scope test): Covered by Change 1 + scope test.
- **AC 2** (`CONTRIBUTING/BOOTSTRAP-REVIEW-GATE.md` explicitly states preserving a proposal revision in Git is preparation, not implementation and not authorization): Covered by Change 2.
- **AC 3** (Consistent sequence across Developer guide and PR template): Covered by Changes 3 and 4.
- **AC 4** (No wording permits implementation work/commits before authorization; material changes require re-review/re-authorization): Explicitly preserved across all four edits and verified by Counterexamples A–C.
- **AC 5** (Documentation link check passes and sequence verified against this example + negative counterexamples): Fixed in v3 by removing the broken relative link inside this proposal archive; verified by CI `documentation-links` pass after PR #89 updates to archive v3 verbatim.
- **AC 6** (Follows Issue #66 review and authorization requirements before implementation): Covered by committing this v3 proposal-only artifact alone under `docs/governance/`, obtaining fresh **independent** review of this exact revision, and awaiting renewed separate explicit authorization before updating PR #89's archived proposal to v3.

## Risk classification and rationale

**Risk classification:** **High-risk**

Rationale:
- Per independent reviews ([comment 8230354290](https://github.com/heiko-jakob/deesse/issues/84#issuecomment-8230354290), [comment 8230606017](https://github.com/heiko-jakob/deesse/issues/84#issuecomment-8230606017), [comment 8231443569](https://github.com/heiko-jakob/deesse/pull/89#issuecomment-8231443569)) and Muse second-opinion review ([comment 8228640231](https://github.com/heiko-jakob/deesse/issues/84#issuecomment-8228640231)), this proposal changes the bootstrap gate's own preparation/implementation boundary and the authorization precondition across four governance surfaces, triggering Gate §4 (**"changes to governance authority"**).
- **Consequence:** Updating PR #89 to archive v3 and merging remain **blocked** until an appropriately qualified **independent reviewer** (not operated by Heiko Jakob) posts `REVIEW PASSED` for this exact Proposal v3 revision **and** Heiko Jakob records renewed explicit implementation authorization (Gate §5). No convenience waiver is permitted.

## Verification plan

1. Verify this Proposal v3 commit itself passes the objective scope test: `git diff --name-only HEAD~1 HEAD` outputs **only** `docs/governance/issue-84-proposal-only-commits-proposal-v3.md`.
2. After independent review and renewed authorization, update PR #89 to replace the archived Proposal v2 file with verbatim Proposal v3 (removing v2 from PR #89 so Lychee passes cleanly) and update PR #89's verification evidence to explicitly record the prior CI failure (job `52817695292`, `MAJOR-2`) before reporting pass once CI is green.
3. Confirm CI `Check local Markdown links and anchors (Debian)` passes (exit code 0).
4. Record the walkthrough of Issue #84 itself (including v1 → v2 → v3 revision history) and Counterexamples A, B, and C in PR #89 verification evidence.
5. Review `git diff` on PR #89 to ensure only the four target files (preserving PR #88 edits) plus the verbatim Proposal v3 archive are included.

## Participation record

| Actor | Contribution capacity | Scope | Participation |
|---|---|---|---|
| Antigravity (Gemini, operated by Heiko Jakob) | Developer | Draft Proposal v3 artifact for Issue #84 resolving PR #89 `MAJOR-1` broken relative link and capturing `MAJOR-2` evidence requirement (preparation only; PR #89 and target files unchanged) | Actually performed 2026-12-30 |
