# Issue #13 — Machine-readable `bootstrap-minimal` profile: solution proposal v2

**Work item:** [Issue #13](https://github.com/heiko-jakob/deesse/issues/13) — Create a versioned, machine-readable bootstrap process profile
**Revision:** v2 (this file). Supersedes [v1](issue-13-bootstrap-profile-proposal-v1.md). The v1 review and authorization do not apply to v2.
**Status:** `solution-proposed`. Not reviewed. Not authorized. No implementation may start from this document.
**Baseline:** `master` at commit `c23e075`. The process metamodel is accepted at the revision recorded in [`docs/process/metamodel.md`](../process/metamodel.md) and [`CONTRIBUTING/BOOTSTRAP-METAMODEL-ACCEPTANCE.md`](../../CONTRIBUTING/BOOTSTRAP-METAMODEL-ACCEPTANCE.md). Issue #12 is closed.

## 1. Purpose

Issue #13 closes the gaps that the process documents explicitly assign to it, so a versioned `bootstrap-minimal` profile can be written without inventing process semantics. This revision records the Owner's decisions (§6). It does not write the profile.

## 2. Risk classification (Developer proposal)

**High.** The work decides governance authority: who is responsible for bootstrap activities, who approves configurations, and who releases definitions that Déesse publishes. The gate (§4 of [BOOTSTRAP-REVIEW-GATE.md](../../CONTRIBUTING/BOOTSTRAP-REVIEW-GATE.md)) lists changes to governance authority as high risk. The Reviewer may challenge this. The Owner confirms it. Any dispute defaults to High.

## 3. Authoring family and review requirements

- Author: Claude Haiku 5.5 (model family: Anthropic), Developer capacity, operated by the Owner (heiko-jakob).
- Under [docs/process/profiles/deesse.md](../process/profiles/deesse.md), High risk needs **three counted AI reviews from three different model families, none from Anthropic**. If fewer can be counted, the Owner's recorded review replaces the missing ones.
- Each review binds to the exact commit and blob identified in §9.

## 4. Fixed inputs

These are not reopened here.

- Six bootstrap activities with stable IDs: `capture-installation-context`, `configure-administrator`, `configure-identity`, `configure-system`, `activate-process-baseline`, `verify-installation` ([activities.md](../process/activities.md#bootstrap-activity-catalogue)).
- Six prerequisite products, plus `operational-approval` as decision-record output ([products.md](../process/products.md), [decision-points.md](../process/decision-points.md)).
- Decision point `installation-ready`, authorized role `system-owner`.
- Metamodel rules: ID-1 (references carry namespace, identifier, version, and content digest), ID-8 (a profile release names exactly one M2 release), CF-5, CF-10, CF-11, CF-14, and LC-2/LC-3 (a profile adds no states or transitions).

## 5. Gap-by-gap resolution

### G1 — Written syntax (ID-12)

YAML 1.2, UTF-8, block style only, no anchors, aliases, or tags. Keys are lower-case and hyphen-separated. Identifiers match `^[a-z][a-z0-9-]{0,62}$`. A reference is a mapping `{namespace, id, version, digest}`, where `digest` is the content digest of the referenced version (ID-1). Conditions use the CR-2 forms (`all-of`, `any-of`, `not`, and basic conditions), each as a mapping with one operator key.

Review must check that the syntax expresses ID-1 to ID-11, ID-13, and CR-1 to CR-7 without changing their meaning. Issue #14 checks it later.

### G2 — Format and location

One file per profile version: `docs/process/profiles/bootstrap-minimal/1.0/profile.yaml`, plus a hand-written human-readable view `docs/process/profiles/bootstrap-minimal/1.0/README.md` that must match the YAML. The README example block is replaced by a link to the file.

The profile is declarative data only. It contains no runtime behavior, task generation, or execution algorithm (metamodel §14).

### G3 — Identity, version, compatibility

`profile.id: bootstrap-minimal`, `profile.version: "1.0"` (major.minor per ID-5), and `profile.metamodel` naming exactly one accepted M2 release (ID-8), with no range. The release identifier is fixed at implementation time from the metamodel status line.

### G4 — Responsible and participating roles (D1, decided: option A)

| Activity | Responsible | Participating |
|---|---|---|
| `capture-installation-context` | `bootstrap-operator` | `system-owner` (reviews scope) |
| `configure-administrator` | `bootstrap-operator` | `security-owner` |
| `configure-identity` | `security-owner` | `bootstrap-operator` |
| `configure-system` | `bootstrap-operator` | — |
| `activate-process-baseline` | `bootstrap-operator` | `system-owner` |
| `verify-installation` | `security-owner` | `bootstrap-operator` |

`bootstrap-operator` and `security-owner` are promoted into the binding role catalogue. That is a governance change, and the implementation must update [roles.md](../process/roles.md) and [activities.md](../process/activities.md) in the same revision.

### G5 — Product states at `installation-ready` (D2, decided: option A)

All six prerequisites must be the **current** revision, at `verified` at minimum. Products that require separate acceptance under G6 must also be `accepted`. `operational-approval` is never a prerequisite.

### G6 — Evidence, independence, and acceptance per product (D3, decided with amendment)

| Product | Required evidence | Independence of review | Separate acceptance |
|---|---|---|---|
| `installation-context` | `review` | `second-opinion` | Yes |
| `administrator-account` | `verification` (non-secret evidence only) | n/a | Yes |
| `identity-configuration` | `review` and `verification` | `independent`, with the fallback below | Yes |
| `system-configuration` | `verification` | n/a | Yes |
| `process-baseline` | `verification` (profile validation, CF-6) | n/a | Yes |
| `installation-verification-report` | `verification` | n/a | No |

**Amendment for `identity-configuration`.** The minimum review independence is `independent`. When no independent reviewer is available, a recorded review by the Owner stands in. The profile must declare this fallback explicitly. The result must then be recorded as a self-review or a non-independent review, and must never be described as independently reviewed. This is permitted by the metamodel evidence rules, which allow a non-independent review only when the profile says so explicitly. It does not conflict with an accepted rule.

Each `review` requirement also declares the finding severities to close: Blocker and Major closed or formally dispositioned, Minor and Nit recorded.

### G7 — Release authority (D4, decided: option A)

The Owner is the release authority for `bootstrap-minimal` versions. An AI review can support a release but cannot accept, release, or merge it ([deesse.md](../process/profiles/deesse.md), point 8). A change to the profile needs the Owner's own review and acceptance (point 9).

### G8 — Approval of `installation-ready` (D1b and D5, decided: option A)

- `system-owner` opens, finalizes, and cancels the decision.
- The approval rule is a single approving role.
- No separation rule applies. The person who prepared a step may also approve the decision. The profile records that no independence rule applies.

### G9 — Tailoring points (CO-2, CO-3)

The six activities, six prerequisite products, `installation-ready`, and `system-owner` are `mandatory`. No operation may exclude, replace, or weaken them. Other elements are `default` and may be adapted with a recorded reason (CO-4). Every reference must still resolve after any tailoring (CF-6). The profile lists its tailoring points explicitly.

### G10 — Configuration approval (CF-5, CF-11, D6, decided: option A)

The profile defines two decision points, both approved by the `system-owner` seat:

- `configuration-approved` (CF-5, new configuration revisions)
- `project-configuration-approved` (CF-11, first configuration of another project)

The installer of CF-10 is a named human seat, not a role ID. The profile names no person.

## 6. Decisions

| ID | Decision | Status |
|---|---|---|
| D1 | Responsible and participating roles; promote the two example roles | Decided: option A (G4) |
| D1b | Separation of duties between preparer and approver | Decided: option A, no rule (G8) |
| D2 | Required product state at `installation-ready` | Decided: option A (G5) |
| D3 | Evidence, independence, and acceptance per product | Decided with amendment (G6) |
| D4 | Release authority for profile versions | Decided: option A, Owner (G7) |
| D5 | Approval configuration for `installation-ready` | Decided: option A (G8) |
| D6 | Configuration-approval decision points | Decided: option A (G10) |

Decisions were recorded by the Owner on 2027-01-01 in the project thread, as an answer to the question of whether to accept the recommended set with the D3 amendment.

## 7. Out of scope

- Process validator and execution kernel (Issues #14, #15).
- Task generation, activity execution, or any runtime behavior.
- Secret handling, credential storage, or concrete people and accounts.
- Metamodel changes. Any conflict found in review is recorded as a separate proposal.
- The vacant tailoring seat gap, tracked in Issue #102.

## 8. Verification plan (for the implementation revision, after authorization)

- Every reference resolves and carries a digest matching the referenced version.
- Every activity, product, and decision point in the profile appears in the catalogues in `docs/process/`.
- The `installation-ready` prerequisites equal the six products in [decision-points.md](../process/decision-points.md).
- The human-readable view matches the YAML.
- Negative check (gate §9): an example profile missing a responsible role, a required product state, or a release authority is rejected, and the rejection is recorded.
- The D3 fallback is declared, and a review counted under it is recorded as non-independent.

These checks are listed for review only. They have not been run and no result is claimed.

## 9. Revision identity

This file is committed as a proposal-only commit under `docs/governance/`, as the gate allows (§3). Reviews and the later authorization bind to the path `docs/governance/issue-13-bootstrap-profile-proposal-v2.md`, its Git blob SHA, and the commit that adds it. Both are recorded in the review request on #13. This file does not contain its own commit hash (gate §3). Editing this file creates v3.

## 10. Points for review

- Whether G4 is consistent with the responsibility statements in [roles.md](../process/roles.md) and with the activity catalogue.
- Whether the decision-point pair in G10 satisfies CF-5 and CF-11 without naming people.
- Whether the G6 fallback is allowed by the metamodel evidence rules and the profile's independence rules.
- The risk classification in §2.
