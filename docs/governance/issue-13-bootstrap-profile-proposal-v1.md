# Issue #13 — Machine-readable `bootstrap-minimal` profile: solution proposal v1

**Work item:** [Issue #13](https://github.com/heiko-jakob/deesse/issues/13) — Create a versioned, machine-readable bootstrap process profile
**Revision:** v1 (this file). A material change creates a new revision (v2, …) and requires re-review.
**Status:** `solution-proposed`. Not reviewed. Not authorized. No implementation may start from this document.
**Baseline:** `master` at commit `c23e075` (includes PRs #95–#98, #100, #101). The process metamodel is accepted at the revision recorded in [`docs/process/metamodel.md`](../process/metamodel.md) and [`CONTRIBUTING/BOOTSTRAP-METAMODEL-ACCEPTANCE.md`](../../CONTRIBUTING/BOOTSTRAP-METAMODEL-ACCEPTANCE.md). Issue #12 is closed.

## 1. Purpose

Issue #13 has to close the gaps that the process documents explicitly assign to it, so that a versioned `bootstrap-minimal` profile can be written without inventing process semantics. This proposal lists each gap, gives one recommended resolution, and names the decisions that only the Owner can make. It does not write the profile.

## 2. Risk classification (initial, Developer)

**Proposed: High.** Rationale: the work decides governance authority (who may approve configurations, who is responsible for bootstrap activities, and who may release definitions that Déesse publishes). The gate (§4 of [BOOTSTRAP-REVIEW-GATE.md](../../CONTRIBUTING/BOOTSTRAP-REVIEW-GATE.md)) lists "changes to governance authority" as high-risk. The Reviewer may challenge this; the Owner confirms it. Any dispute defaults to High.

## 3. Authoring family and review requirements

- Author: Claude (model family: Anthropic), Developer capacity, operated by the Owner.
- Under [docs/process/profiles/deesse.md](../process/profiles/deesse.md), High risk needs **three counted AI reviews from three different model families, none from Anthropic**. If fewer can be counted, the Owner's recorded review replaces the missing ones.
- Review must bind to the exact commit that contains this file (see §9).

## 4. Inputs fixed by the process documents

These are not reopened here. The profile must use them as they are.

- Six bootstrap activities with stable IDs: `capture-installation-context`, `configure-administrator`, `configure-identity`, `configure-system`, `activate-process-baseline`, `verify-installation` ([activities.md](../process/activities.md#bootstrap-activity-catalogue)).
- Six prerequisite products plus `operational-approval` as decision-record output ([products.md](../process/products.md), [decision-points.md](../process/decision-points.md)).
- Decision point `installation-ready`, authorized role `system-owner`.
- Metamodel rules, including ID-1 (references contain namespace, identifier, version, and content digest), ID-8 (a profile release names exactly one M2 release), CF-5, CF-10, CF-11, CF-14, and LC-2/LC-3 (no new states or transitions in a profile).

## 5. Gap-by-gap resolution

### G1 — Written syntax of identifiers, references, and conditions (ID-12)

**Recommendation:** YAML 1.2, UTF-8, block style only, no anchors or aliases, no tags. Keys are lower-case, hyphen-separated. Identifiers match `^[a-z][a-z0-9-]{0,62}$`. A reference is a mapping `{namespace, id, version, digest}` where `digest` is the content digest of the referenced version (ID-1). Conditions use the CR-2 forms (`all-of`, `any-of`, `not`, and the basic conditions) as mappings with one operator key each.

*Check required in review:* the syntax must express ID-1 to ID-11, ID-13, and CR-1 to CR-7 without changing their meaning. Issue #14 checks the syntax; this proposal only sets it.

### G2 — Profile format and location

**Recommendation:** one file per profile version: `docs/process/profiles/bootstrap-minimal/1.0/profile.yaml`, plus a generated human-readable view `docs/process/profiles/bootstrap-minimal/1.0/README.md`. The view is written by hand in the implementation PR and must match the YAML (checked in review). The README example block (`### Example Bootstrap Profile`) is not a profile and is replaced by a link to the file.

The profile is declarative data only. It contains no runtime behavior, no task generation, and no execution algorithm (metamodel §14).

### G3 — Profile identity, version, and metamodel compatibility

**Recommendation:** fields `profile.id: bootstrap-minimal`, `profile.version: "1.0"` (major.minor per ID-5), `profile.metamodel` naming the single accepted M2 release (ID-8). The metamodel release identifier is the accepted blob or commit recorded in the metamodel status line at implementation time. No range is allowed.

### G4 — Responsible and participating roles for the six activities

**Gap:** [activities.md](../process/activities.md) and [roles.md](../process/roles.md) leave every activity's responsible role unassigned. The root README example names `bootstrap-operator` and `security-owner`, but those IDs are outside the binding catalogue and carry no activities.

**Recommendation (Owner decision D1):** assign one responsible role per activity, and name participants explicitly:

| Activity | Responsible (recommended) | Participating (recommended) |
|---|---|---|
| `capture-installation-context` | `bootstrap-operator` | `system-owner` (reviews scope) |
| `configure-administrator` | `bootstrap-operator` | `security-owner` |
| `configure-identity` | `security-owner` | `bootstrap-operator` |
| `configure-system` | `bootstrap-operator` | — |
| `activate-process-baseline` | `bootstrap-operator` | `system-owner` |
| `verify-installation` | `security-owner` | `bootstrap-operator` |

Promoting `bootstrap-operator` and `security-owner` into the binding role catalogue is a governance change. It is therefore part of D1, not a profile-only edit.

**Separation of duties:** this proposal does **not** require the preparer and the verifier to be different people. [decision-points.md](../process/decision-points.md) says any independence rule must come from an accepted policy. Option D1b below decides that.

### G5 — Product states required at `installation-ready`

**Gap:** [decision-points.md](../process/decision-points.md) requires every decision-point definition to declare the state each prerequisite must reach. The example does not.

**Recommendation (Owner decision D2):** every one of the six prerequisites must be the **current** revision, in state `verified` at minimum, for `installation-ready` to be evaluable. Products whose definitions require separate acceptance (D3) must also be `accepted`. `operational-approval` is never a prerequisite.

### G6 — Evidence, review independence, and acceptance per bootstrap product

**Gap:** [products.md](../process/products.md#gaps-for-the-bootstrap-products) states that no bootstrap product can be `verified` until the profile declares evidence requirements, review independence, and whether separate acceptance is required.

**Recommendation (Owner decision D3):**

| Product | Required evidence (recommended) | Minimum review independence | Separate acceptance |
|---|---|---|---|
| `installation-context` | `review` | `second-opinion` | Yes |
| `administrator-account` | `verification` (non-secret evidence only) | n/a | Yes |
| `identity-configuration` | `review` and `verification` | `independent` | Yes |
| `system-configuration` | `verification` | n/a | Yes |
| `process-baseline` | `verification` (profile validation, CF-6) | n/a | Yes |
| `installation-verification-report` | `verification` | n/a | No (its own `verified` state suffices) |

Every `review` requirement also needs the finding severities that must be closed. Recommended: Blocker and Major closed or formally dispositioned, Minor and Nit recorded. Any non-independent review must be named as such in the profile (products.md, evidence rules).

### G7 — Release authority for published definitions (before first `active`)

**Gap:** [metamodel.md](../process/metamodel.md#12-1-moved-to-other-issues) requires a release authority before the first profile version becomes `active`. [products.md](../process/products.md#product-states-and-eligibility) says no acceptance authority exists for Déesse.

**Recommendation (Owner decision D4):** the Owner is the release authority for `bootstrap-minimal` versions. An AI review can support a release but cannot accept, release, or merge it ([deesse.md](../process/profiles/deesse.md), point 8). A change to the profile itself needs the Owner's own review and acceptance (point 9).

### G8 — Approval configuration for `installation-ready`

**Gap:** [decision-points.md](../process/decision-points.md) lists as undefined the opening, finalization, and cancellation authorities, the approval rule, and the permitted overlaps.

**Recommendation (Owner decision D5):** `system-owner` opens, finalizes, and cancels; approval rule is a single approving role; preparers may not be the approver for the same evaluation *only if* D1b selects that independence rule. Without D1b, the profile records that no independence rule applies.

### G9 — Tailoring points (CO-2, CO-3)

**Recommendation:** the six activities, six prerequisite products, `installation-ready`, and `system-owner` are `mandatory`. No operation may exclude, replace, or weaken them. Other elements in the profile (for example the optional `security-owner` participation in `capture-installation-context`) are `default` and may be adapted with a recorded reason (CO-4). Every reference must resolve after any tailoring (CF-6). The profile lists its tailoring points explicitly.

### G10 — Configuration approval (CF-5, CF-11)

**Gap:** CF-5 and CF-11 require the profile to define a decision point for approving new configurations and for the first configuration of another project.

**Recommendation (Owner decision D6):** define two decision points in the profile, `configuration-approved` and `project-configuration-approved`, both with `system-owner` as the approving seat. The `installer` of CF-10 is a named human seat, not a role ID in this profile. The profile does not name any person. Defining these decision points is necessary for CF-14 to be satisfiable. This is the most consequential choice in this proposal.

## 6. Decisions reserved to the Owner

| ID | Decision | Recommended | Alternative |
|---|---|---|---|
| D1 | Responsible and participating roles per activity; promote the two illustrative roles | Table in G4 | Keep unassigned; profile is incomplete |
| D1b | Separation-of-duties rule for preparer vs approver | None, recorded as such | Require different principals |
| D2 | Required product state at `installation-ready` | `verified` for all six; `accepted` where D3 says so | `accepted` for all six |
| D3 | Evidence, independence, and acceptance per product | Table in G6 | Different split |
| D4 | Release authority for profile versions | Owner | Named governance authority (not yet defined) |
| D5 | Approval configuration for `installation-ready` | G8 | Other rule from an accepted policy |
| D6 | Configuration-approval decision points | `configuration-approved`, `project-configuration-approved` | Defer; CF-14 then cannot be satisfied |

The Owner may accept, change, or refuse each decision. No decision in this table is taken by this proposal.

## 7. Out of scope

- Process validator and execution kernel (Issues #14, #15).
- Task generation, activity execution, or any runtime behavior.
- Secret handling, credential storage, or concrete people and accounts. No person is named in the profile.
- Changes to the metamodel. If review finds a metamodel conflict, it is recorded as a separate proposal.

## 8. Verification plan (for the implementation revision, after authorization)

- Schema-level check that every reference resolves and carries a digest matching the referenced version.
- Check that every activity, product, and decision point in the profile appears in the catalogues in `docs/process/`.
- Check that `installation-ready` prerequisites equal the six products in [decision-points.md](../process/decision-points.md).
- Check that the human-readable view matches the YAML.
- Negative check (gate §9): an example profile missing a responsible role, a required product state, or a release authority is rejected, and the rejection is recorded.

These checks are listed for review only. They are not run and no result is claimed.

## 9. Revision identity

This file is committed as a proposal-only commit under `docs/governance/`, as the gate allows (§3). Reviews and the later authorization bind to the blob SHA and path of this file, `docs/governance/issue-13-bootstrap-profile-proposal-v1.md`, and to the commit that adds it. The commit is recorded in the issue comment that requests review. Editing this file creates v2.

## 10. Open points for review

- Whether G4's role table is consistent with the responsibility statements in [roles.md](../process/roles.md).
- Whether the decision-point pair in G10 satisfies CF-5 and CF-11 without naming people.
- Whether any recommendation here assigns governance authority that the Owner has not already given. If so, it must be marked as a decision in §6 and not treated as settled.
- The risk classification in §2.
