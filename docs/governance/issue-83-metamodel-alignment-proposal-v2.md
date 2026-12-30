# Issue #83 — Resolve metamodel level, product-state, multi-approver, and review-entity inconsistencies (proposal v2)

- **Work item:** [#83](https://github.com/heiko-jakob/deesse/issues/83) (consolidated from [#72](https://github.com/heiko-jakob/deesse/issues/72) items 5–8; feeds [#12](https://github.com/heiko-jakob/deesse/issues/12) / [draft PR #52](https://github.com/heiko-jakob/deesse/pull/52))
- **Proposal revision:** 2 (supersedes Proposal v1, commit `e93be1f6f1ec3c95d435bc276284306f96f00f6639bc0b06543328d02274e700`, blob `34ac52ed749ca470d6c86fa9e3cbfacff0b63c39b0bd1041fb5e9bd5adcb7245`)
- **Status:** Proposal v2 — preparation artifact only (not implementation, not implementation authorization, and not formal process-model acceptance)
- **Base commit:** `a4760e0` (`master`)
- **Changes from v1:** Addresses independent review ([comment 8234812200](https://github.com/heiko-jakob/deesse/issues/83#issuecomment-8234812200)):
  1. **`MAJOR-1`:** This proposal branch is pushed to `origin` so the exact commit, blob bytes, v1 preservation, and sole-path scope can be directly verified on GitHub.
  2. **`PROVISIONAL-1`:** Adds explicit normative rules for **product-state transition invariants**, **multi-approver electorate snapshot / empty-set prohibition / abstention / revocation / duplicate-principal / rejection precedence**, and **`ReviewRecord` cardinalities and open choices**.
  3. **`PROVISIONAL-2`:** Replaces `"locked-in"` phrasing with explicit **proposed/candidate** status throughout, preserving `#12`'s non-acceptance boundary while formal process-model acceptance authority remains `undefined`.

## Problem / Scope

The 2026-12-30 consistency audit ([Issue #72](https://github.com/heiko-jakob/deesse/issues/72) items 5–8, consolidated in [Issue #83](https://github.com/heiko-jakob/deesse/issues/83)) identified four unresolved semantic inconsistencies between the merged design-stage process documentation on `master` (`docs/process/*`) and the candidate metamodel specification in [draft PR #52](https://github.com/heiko-jakob/deesse/pull/52) (`docs/process/metamodel.md`, [Issue #12](https://github.com/heiko-jakob/deesse/issues/12)):

1. **Conceptual layers & work-execution levels (`#72` item 5):**
   - Draft PR `#52` (§3) defines four conceptual layers (metamodel, definition/profile, project configuration, execution/evidence) and (§4.4–§4.5) three work-execution levels (`ActivityDefinition` → `ActivityExecution` → `Task`).
   - `docs/process/activities.md` on `master` speaks in terms of two work-execution levels (`Activity` definition → `Task` instance) and does not situate them in a shared metamodeling architecture.
2. **Product-instance states (`#72` item 6 / `CLA-02`):**
   - `docs/process/products.md` states that a product *"must reach a defined state before it can be accepted or used as an input to a decision point"*, while `docs/process/decision-points.md` previously referenced a `"finished"` state (now phrased as *"available, current for the baseline being evaluated, and supported by the evidence/acceptance criteria"*).
   - Draft PR `#52` (§6.4) lists prose semantic distinctions without a canonical, standards-neutral core state vocabulary or mapping rule for standard-specific terms (such as V-Modell XT *Fertiggestellt* / `finished`).
3. **Multi-approver decision-point rule (`#72` item 7 / `CLA-06`):**
   - Neither `docs/process/decision-points.md` nor draft PR `#52` (§4.10 / §6.5) specifies how a decision point with multiple `required_approvals` evaluates approval (all listed roles, any one role, or a quorum), how the eligible approver set is snapshotted, or how empty sets, duplicates, abstentions, revocations, and rejections behave.
4. **Missing `ReviewRecord` entity (`#72` item 8 / `MET-01`):**
   - Draft PR `#52` (§4.8–§4.10) models `EvidenceRecord`, `VerificationRecord`, and `DecisionRecord`, but does not model `ReviewRecord` as a first-class entity — even though multi-standard engineering assurance and Déesse's own bootstrap gate ([Issue #66](https://github.com/heiko-jakob/deesse/issues/66), Gate §§4 and 10) require auditable, first-class review records distinct from test verification and gate approval.

This proposal defines four **proposed, design-stage candidate decisions** using **OMG Meta-Object Facility (MOF) M3–M0** as Déesse's conceptual metamodeling architecture, aligns the four `docs/process/*` baseline documents on `master`, and supplies those candidate decisions as inputs for revising [Issue #12](https://github.com/heiko-jakob/deesse/issues/12) / [draft PR #52](https://github.com/heiko-jakob/deesse/pull/52) — without claiming formal process-model acceptance or creating new approval authority.

Affected target files on `master` (not edited until independent review passes and separate explicit authorization is recorded):
1. `docs/process/README.md`
2. `docs/process/activities.md`
3. `docs/process/products.md`
4. `docs/process/decision-points.md`

Out of scope:
- Editing or merging [draft PR #52](https://github.com/heiko-jakob/deesse/pull/52) (`docs/process/metamodel.md`) directly in this change — PR `#52` remains governed by [Issue #12](https://github.com/heiko-jakob/deesse/issues/12).
- Mandating a concrete serialization format or toolchain (e.g., XMI, Eclipse EMF, JSON Schema, YAML) — belongs to [Issue #13](https://github.com/heiko-jakob/deesse/issues/13) and [Issue #14](https://github.com/heiko-jakob/deesse/issues/14).
- Implementing runtime process-engine state machines, role enforcement, or approval services ([Issue #15](https://github.com/heiko-jakob/deesse/issues/15)).
- Formal process-model acceptance or creating a formal acceptance role — formal acceptance authority remains **`undefined`** per `CONTRIBUTING.md` *Current authority boundaries* and is tracked in `#12`/`#64`.
- Structural `README.md` deduplication (tracked separately in [Issue #77](https://github.com/heiko-jakob/deesse/issues/77), which depends on `#83`).

## Proposed candidate decisions (OMG MOF M3–M0 aligned)

### Decision 1 — Conceptual layering (OMG MOF M3–M0) and work-execution granularity (`#72` item 5)

#### 1a. OMG MOF M3–M0 conceptual architecture
Adopt the four-layer **OMG Meta-Object Facility (MOF)** hierarchy conceptually, paired with plain-language Déesse terms so documentation stays accessible across software, electronics, and mechanical engineering domains:

| MOF layer | Plain-language Déesse term | What lives here | Mapping to draft PR `#52` §3 |
|---|---|---|---|
| **M3** | Meta-metamodel *(self-describing)* | Minimal reflexive modeling language defining what a metaclass, attribute, relationship, and constraint are — **M3 describes itself**, terminating the meta-tower cleanly with no `M4`. Conceptually aligned with MOF/EMOF; in Phase 1 realized by a standard self-describing meta-schema (such as JSON Schema) rather than a custom M3 engine or mandatory EMF/XMI. | *(implicit meta-schema foundation)* |
| **M2** | Process Metamodel | Déesse's standards-independent core process metamodel (`#12`): metaclasses such as `ActivityDefinition`, `ActivityExecution`, `Task`, `ProductDefinition`, `ProductInstance`, `RoleDefinition`, `RoleAssignment`, `ReviewRecord`, `VerificationRecord`, `EvidenceRecord`, `DecisionPointDefinition`, `DecisionRecord`, `TailoringRecord`, `TraceLink`. | Layer 1 (Metamodel layer) |
| **M1** | Process Definition, Composable Profile & Project Configuration | Versioned, composable standards/methodology profiles (e.g., `bootstrap-minimal`, V-Modell XT 2.4.0, ISO 26262, IEC 62443, ASPICE) **and** a project's resolved, tailored profile baseline plus project-specific role assignments. | Layer 2 (Definition/profile) + Layer 3 (Project configuration) |
| **M0** | Project Execution & Evidence Instances | Concrete runtime project records: activity executions, tasks, product instances, review records, verification records, evidence artifacts, decision records, and baselines. | Layer 4 (Execution and evidence) |

**Architectural invariants for MOF M3–M0:**
- **Standards- and toolchain-neutrality:** MOF M3–M0 is adopted as the **conceptual layering architecture**, preserving the standards-independence invariant proposed in `ADR-0012` ([Issue #30](https://github.com/heiko-jakob/deesse/issues/30)). It does **not** require OMG XMI serialization, Eclipse EMF, or a dynamic custom M3 runtime.
- **Strict cross-layer version pinning:** Every M0 execution/evidence record must pin the exact M1 resolved project baseline/profile version, and every M1 profile must pin the exact M2 metamodel release (which pins M3). Evolving M2 or M1 must **never** silently reinterpret historical M0 records or baselines.
- **Self-hosting boundary:** Under Déesse self-hosting ([Issue #53](https://github.com/heiko-jakob/deesse/issues/53)), a versioned Déesse development profile at **M1** governs changes to Déesse itself (including M2/M1 revisions), while concrete work items, reviews, and authorizations remain **M0** instances.
- **Proportional governance:** Changes to M3 or M2 semantics remain high-risk changes subject to independent review under the active bootstrap gate.

#### 1b. Work-execution granularity (`ActivityDefinition` → `ActivityExecution` → `Task`)
Resolve `#72` item 5 by adopting **three work-execution concepts** spanning M1 and M0:
1. **`ActivityDefinition` (M1):** Reusable, versioned process-activity definition inside a profile (inputs, outputs, preconditions, roles, completion criteria).
2. **`ActivityExecution` (M0):** A concrete, bounded occurrence of performing an `ActivityDefinition` for a specific project scope, phase, iteration, release, or baseline (cardinality: `1` `ActivityDefinition` : `0..*` `ActivityExecution`).
   - *Minimal-profile simplification:* In linear, single-pass profiles such as `bootstrap-minimal`, an `ActivityExecution` may stand in a **1:1** correspondence with a single `Task`; in iterative or multi-baseline projects, one `ActivityExecution` groups one or more `Task`s.
3. **`Task` (M0):** An assignable, trackable unit of work performed by an actor within an `ActivityExecution` to produce or update product instances and evidence (cardinality: `1` `ActivityExecution` : `1..*` `Task`, or `0..*` while planned).

### Decision 2 — Standards-neutral canonical product-instance states and transitions (`#72` item 6 / `CLA-02`)

Do **not** hardcode V-Modell XT's `"finished"` (*Fertiggestellt*) label into the M2 metamodel.

1. **Canonical M2 core product-instance state vocabulary:**

| Canonical M2 state | Semantic meaning |
|---|---|
| `planned` | Product instance is identified/scheduled by the project baseline; work has not started. |
| `in-progress` | Product instance is actively being authored or modified. |
| `produced` | Producer has completed work on a specific immutable revision and submitted it for review/verification. |
| `verified` | Required review(s) and/or verification(s) for that exact revision have passed and evidence is recorded. |
| `accepted` | Formal acceptance has been recorded by an explicitly authorized role/authority (where required by the profile). |
| `baselined` | Exact product revision is frozen as part of a controlled configuration baseline. |
| `superseded` | Product revision has been replaced by a newer controlled revision (retained for audit traceability). |
| `withdrawn` | Product instance is cancelled or declared non-applicable via controlled tailoring/change decision (retained for audit traceability). |

2. **Minimum state-transition invariants (`PROVISIONAL-1`):**
   - **Forward progression:** `planned → in-progress → produced → verified → accepted → baselined`.
   - **No implicit skipping of assurance/authority gates:** Transition to `verified` requires recorded passing review/verification evidence bound to that exact revision. Transition to `accepted` requires an explicit authorized acceptance record where the profile requires acceptance (if a profile does not require separate acceptance, `verified → baselined` may be explicitly enabled at M1).
   - **Rework loop:** `produced → in-progress` and `verified → in-progress` (or `rejected` review/verification) are allowed only by creating a **new** product revision; prior revision records remain immutable.
   - **Immutability of `baselined`, `superseded`, `withdrawn`:** A `baselined` revision must never be edited in place. Changes produce a new revision, transitioning the prior revision to `superseded` (never deleted). `withdrawn` requires an explicit controlled tailoring/change record and rationale.
   - **Distinctness preserved:** Completing a `Task` never implies `verified` or `accepted`. Reaching `produced` never implies `verified`. Reaching `verified` never implies `accepted` or decision-point approval.
3. **M1 profile mapping:** Standards and methodology profiles at **M1** map display labels or profile-specific sub-states explicitly onto these canonical M2 states (e.g., V-Modell XT *In Bearbeitung* → `in-progress`, *Fertiggestellt* / `finished` → `produced` or `verified` per profile rule, *Akzeptiert* → `accepted`). Unmapped states are invalid in M1 validation.
4. **Decision-point prerequisite binding:** Every `DecisionPointDefinition` (M1) must declare the **exact required canonical M2 state** for each prerequisite product type. For `bootstrap-minimal`'s `installation-ready` decision point, all six required products must reach at least **`verified`** (evidenced as current for the evaluated baseline and backed by `installation-verification-report`) before `system-owner` can approve `operational-approval`.

### Decision 3 — Configurable multi-approver decision-point rule (`#72` item 7 / `CLA-06`)

Define explicit multi-approver semantics on `DecisionPointDefinition` (M2/M1) and `DecisionRecord` (M0), addressing every edge case flagged in `PROVISIONAL-1`:

1. **Non-empty approver set invariant:** A `DecisionPointDefinition` requiring approval must declare a **non-empty** set of distinct `required_approvals` role identifiers (`count(required_approvals) >= 1`). An empty approver set is invalid and **must never** evaluate to approved (fail-closed).
2. **Eligible approver electorate snapshot:** Each evaluation cycle snapshots the exact `required_approvals` role list and active `RoleAssignment`s from the pinned M1 baseline/project configuration **when the evaluation opens**. Role additions, removals, or assignment changes after opening do not silently alter an in-flight evaluation; changing the electorate requires either closing/cancelling the evaluation or opening a new evaluation cycle linked to the prior one.
3. **`approval_rule` policy on `DecisionPointDefinition` (M2/M1):**
   - **`all`** *(fail-safe default when unspecified)*: Every distinct role in the snapshotted `required_approvals` set must record an affirmative approval for the exact evaluated baseline/revision.
   - **`any`**: At least one role in the snapshotted `required_approvals` set must record an affirmative approval.
   - **`quorum`**: At least `quorum_count` distinct roles in the snapshotted `required_approvals` set must record affirmative approvals, where `quorum_count` is an explicit integer satisfying `1 <= quorum_count <= count(required_approvals)`.
4. **Duplicate-principal and separation-of-duties rule:**
   - One principal holding multiple approving roles counts toward **at most one** distinct role vote when `require_distinct_principals: true` is declared at M1 (and never satisfies a multi-role requirement alone under `require_distinct_principals: true`).
   - Whether `require_distinct_principals` defaults to `true` or is profile-opt-in for specific domains remains an explicitly open M1 profile decision (for regulated/high-risk profiles, `true` is recommended).
   - No principal-independence rule is silently inferred beyond what the pinned M1 profile or active policy explicitly declares.
5. **Abstention and revocation:**
   - An **abstention** is neither an approval nor a rejection: it does **not** count toward `all` or `quorum` affirmative counts (and therefore prevents `all` from passing unless the profile explicitly defines an alternate rule).
   - A **revocation** of a previously recorded approval (before finalization of the decision cycle) invalidates that approval for the active evaluation; the historical record is retained and marked revoked, not deleted. Revoking an approval after a decision record is finalized triggers a new re-evaluation `DecisionRecord` linked to the prior record.
6. **Rejection precedence and re-evaluation:**
   - Under `all` (default), **any** recorded rejection by a snapshotted approving role **takes precedence and blocks approval** for that evaluation cycle.
   - Under `any` or `quorum`, a rejection recorded by a snapshotted approving role blocks approval **unless** the M1 profile explicitly defines a rejection-override/escalation rule naming an authorized override authority.
   - Missing, stale, or unverifiable prerequisites leave the decision point **pending / not evaluable** (not approved and not rejected).
   - Re-evaluation after remediation creates a **new** `DecisionRecord` referencing the prior record(s) and refreshed evidence; historical records are never overwritten or erased.

### Decision 4 — First-class `ReviewRecord` metaclass (`#72` item 8 / `MET-01`)

Add **`ReviewRecord`** (M2 metaclass, instantiated at M0; paired with optional **`ReviewDefinition`** at M1 for profile-prescribed review criteria and independence levels) as a **first-class entity** distinct from:
- **`VerificationRecord`** (executing tests, analyses, simulations, or automated checks against requirements), and
- **`DecisionRecord`** (exercising formal decision-point gate approval or rejection authority).

**Minimum attributes & cardinalities of `ReviewRecord` (M2 → M0):**
- **Identity & provenance:** Stable identifier, timestamp, project/baseline reference (`1`), and exact reviewed subject reference + immutable revision identity (`1..*`, e.g., Git commit/blob SHA or versioned product revision).
- **Reviewer attribution:** One or more reviewer actor entries (`1..*`), each recording human identity (or agent name/model/version plus operating human/organization), contribution capacity or assigned role, and required qualification (where specified by the profile/standard).
- **Independence & conflict disclosure:** Operating relationships, disclosed conflicts, and explicit **independence classification** (`independent` | `second-opinion` | `self-review` — or mapped standard independence tier such as ISO 26262 I0–I3). Independence must **never** be inferred from actor type, model count, account count, or tool count.
- **Review scope & criteria:** Scope reviewed, criteria/profile version applied, evidence examined, and explicitly stated areas not examined / limitations.
- **Structured findings (`0..*`):** Each finding records identifier, severity, evidence, impact, expected resolution, and disposition.
- **Outcome & residual risks:** Explicit outcome (`passed` | `passed-with-conditions` | `changes-requested` | `rejected`) and disclosed residual risks.
- **Non-authority invariant:** A `ReviewRecord` is assessment evidence only; it does **not** by itself constitute `DecisionRecord` approval, formal product acceptance, or implementation authorization.

**Open design choices explicitly deferred to Issue `#12` / `#13` / `#14` (not silently decided here):**
- Exact identifier syntax, namespace scheme, and serialization format (JSON/YAML/etc.).
- Whether `require_distinct_principals` defaults globally to `true` or is strictly profile-configured.
- Detailed `ReviewDefinition` inheritance/composition rules across composed M1 profiles.
- Formal process-model acceptance authority and acceptance decision route (tracked in `#12` and `#64`).

## Proposed exact changes (to `master` after independent review & authorization)

1. **`docs/process/README.md`:**
   - Add a `## Metamodeling architecture (OMG MOF M3–M0)` section containing the M3–M0 table above (plain-language pairing, self-describing M3 termination, toolchain/XMI-neutrality, strict cross-layer version pinning, and explicit note that `docs/process/metamodel.md` on Issue `#12` / draft PR `#52` remains proposed/unaccepted).
2. **`docs/process/activities.md`:**
   - Update `## Purpose` and `## Relationships` to align with **M1 `ActivityDefinition` → M0 `ActivityExecution` → M0 `Task`**, explaining the 1:1 simplification for linear profiles (`bootstrap-minimal`) versus multi-task/multi-iteration executions in regulated projects, and referencing the MOF M3–M0 layering in `docs/process/README.md`.
3. **`docs/process/products.md`:**
   - Add a `## Canonical product-instance states` section defining the eight canonical M2 states, minimum transition invariants, M1 standard/profile state mapping (citing V-Modell XT *Fertiggestellt* / `finished` as an illustrative M1 mapping example), and strict separation between `produced`, `verified`, and `accepted`.
4. **`docs/process/decision-points.md`:**
   - Under `### Prerequisites`, state that each required product must reach the canonical M2 state declared by the decision-point definition (`verified` for the six `installation-ready` prerequisites) rather than an undefined `"finished"` state.
   - Under `### Authority and output`, add explicit **Multi-approver rule** semantics (non-empty invariant, electorate snapshot, `approval_rule: all | any | quorum`, default `all`, duplicate-principal/SoD option, abstention/revocation, rejection precedence, non-destructive re-evaluation).
   - Under `## Relationship to activities, products, and roles`, explicitly distinguish **`ReviewRecord`**, **`VerificationRecord`**, and **`DecisionRecord`**, stating the non-authority invariant.
5. **Candidate-content handoff to Issue `#12` / draft PR `#52` (`PROVISIONAL-2`):**
   - Post a cross-reference comment on Issue `#12` linking the merged `#83` edits as **proposed/candidate design inputs** for revising `docs/process/metamodel.md` on draft PR `#52`. Explicitly state that neither `#83` nor an update to PR `#52` constitutes formal process-model acceptance or creates approval authority (which remains `undefined` until separately governed under `#12`/`#64`).

## Acceptance criteria coverage

- **#83 AC 1** (*Finding fixed, or explicitly accepted as-is with rationale recorded*): Resolves all four `#72` items 5–8 (OMG MOF M3–M0 + 3 work-execution levels, canonical M2 product states + transitions + M1 mapping, configurable `all | any | quorum` multi-approver rule with electorate/abstention/revocation/duplicate-principal/rejection rules, and first-class `ReviewRecord` entity) across `docs/process/*` and passes them as **candidate inputs** to `#12`.
- **#83 AC 2** (*Changes pass documentation-links workflow where applicable*): Verified via CI `Check local Markdown links and anchors (Debian)` on the implementation PR.
- **#83 AC 3** (*Implementation follows the #66 bootstrap review gate*): Satisfied by pushing this proposal-only artifact alone under `docs/governance/`, obtaining **independent** review of this exact revision (High-risk), and recording separate explicit authorization before editing any `docs/process/*` file.

## Risk classification and rationale

**Risk classification:** **High-risk**

Rationale:
- Defines foundational M3–M0 metamodeling layering, canonical product-lifecycle states, multi-approver decision-point evaluation rules, and first-class `ReviewRecord` semantics across Déesse's process documentation and Issue `#12`.
- Triggers `CONTRIBUTING/BOOTSTRAP-REVIEW-GATE.md` §4 high-risk criteria (**material architecture decisions** and process/governance-model semantics).
- **Consequence:** Implementation is **blocked** until an appropriately qualified **independent reviewer** (not operated by Heiko Jakob) posts **`REVIEW PASSED`** for this exact pushed revision **and** Heiko Jakob records separate explicit implementation authorization (Gate §5). No convenience waiver is permitted.

## Verification plan

1. Verify this proposal-only commit passes the objective `#84` scope test: `git diff --name-only HEAD~1 HEAD` outputs **only** `docs/governance/issue-83-metamodel-alignment-proposal-v2.md`, leaving Proposal v1 untouched.
2. Push `feature/issue-83-metamodel-alignment-proposal` to `origin` so the independent reviewer can directly verify commit SHA, blob SHA, and sole-path scope on GitHub.
3. Verify zero relative Markdown links and zero trailing spaces exist inside this proposal archive.
4. After independent review and separate explicit authorization, implement the four `docs/process/*` edits on a clean branch from `master`, archive this Proposal v2 verbatim, verify exact blob SHA, confirm CI `Check local Markdown links and anchors (Debian)` passes, and include a Gate §9 negative check confirming `#77` and `#12`/draft PR `#52` remain unimplemented/unaccepted.

## Participation record

| Actor | Contribution capacity | Scope | Participation |
|---|---|---|---|
| Antigravity (Gemini, operated by Heiko Jakob) | Developer | Draft Proposal v2 artifact for Issue #83 addressing `MAJOR-1`, `PROVISIONAL-1`, and `PROVISIONAL-2` from independent review `comment 8234812200` (preparation only; target files unchanged) | Actually performed 2026-12-30 |
