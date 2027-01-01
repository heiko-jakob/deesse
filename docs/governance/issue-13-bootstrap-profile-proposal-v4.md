# Issue #13 — Machine-readable `bootstrap-minimal` profile: solution proposal v4

**Work item:** [Issue #13](https://github.com/heiko-jakob/deesse/issues/13) — Create a versioned, machine-readable bootstrap process profile
**Revision:** v4 (this file). Supersedes [v3](issue-13-bootstrap-profile-proposal-v3.md). Reviews of v2 and v3 do not apply to v4.
**Status:** `solution-proposed`. Not reviewed. Not authorized. No implementation may start from this document.
**Baseline:** `master` at commit `c23e075`. The process metamodel is accepted at the revision recorded in its status line: commit `c691f1d45598367a6e00f0c782bae28bc9626a1c919b41eb505e0902ce43220d`, content blob `08bdbe930c52a0992598de56c46b6735769ccceb71a96508a87c861d9734f800`.

## 1. Purpose and changes from v3

v3 was reviewed by Grok (xAI, REVIEW PASSED), Muse (Meta, CHANGES REQUESTED) and ChatGPT (OpenAI, CHANGES REQUESTED). Each review counts. This revision fixes the findings of the two CHANGES REQUESTED reviews that I checked against `master` and found valid. It keeps the Owner decisions D1–D6 and E1–E4. The rule-settled fixes are made directly. Where a fix needed a technical choice, the choice is stated in §15 so that the Owner can redirect it.

## 2. Risk classification

**High.** The work decides governance authority: responsible roles, configuration approval, tailoring approval, acceptance, independence exceptions, and release. Gate §4 lists changes to governance authority as high risk. The Reviewer may challenge this; any dispute defaults to High.

## 3. Authoring family and review requirements

- Author: Claude Haiku 5.5 (model family: Anthropic), Developer capacity, operated by the Owner.
- [deesse.md](../process/profiles/deesse.md), points 1 to 4: three counted AI reviews from three different non-Anthropic families, or the Owner's recorded review in place of the missing ones.
- Reviews bind to the commit and blob in §14.

## 4. Fixed inputs

The six activities ([activities.md](../process/activities.md)), the six prerequisite products and `operational-approval` as decision output ([products.md](../process/products.md)), decision point `installation-ready` with authorized role `system-owner` ([decision-points.md](../process/decision-points.md)), and the decisions D1–D6 and E1–E4 recorded in the Owner's answers on #13.

## 5. Profile identity (ID-1, ID-2, ID-8, CO-1)

| Field | Value |
|---|---|
| Namespace | `deesse.process-profiles` |
| Owner of namespace | The Owner, recorded as the current assignment in [deesse.md](../process/profiles/deesse.md). The profile names no person. Until a namespace registry exists, that assignment is the record. Creating the registry is an implementation item. |
| Profile id | `bootstrap-minimal` |
| Profile version | `1.0` (major.minor, ID-5) |
| Profile type (CO-1) | Platform baseline (Issue #22 type). This is a choice (§15). |
| M2 release (ID-8, exactly one) | namespace `deesse.process-metamodel`, id `process-metamodel`, version `c691f1d45598367a6e00f0c782bae28bc9626a1c919b41eb505e0902ce43220d` (the accepted revision), digest `git-blob-sha1:08bdbe930c52a0992598de56c46b6735769ccceb71a96508a87c861d9734f800` |
| File | `docs/process/profiles/bootstrap-minimal/1.0/profile.yaml` |
| Human-readable view | `docs/process/profiles/bootstrap-minimal/1.0/README.md`, written by hand, must match the YAML |

## 6. Syntax, references, and digests (ID-1, ID-12)

- **Format.** YAML 1.2, UTF-8, block style, no anchors, aliases, or tags.
- **Identifiers.** Match `^[a-z][a-z0-9-]{0,62}$`, unique within namespace and class (ID-2).
- **Reference.** A mapping `{namespace, id, version, digest}` (ID-1). The digest is a string `<algorithm>:<hex>`.
- **Digest of a profile element.** `sha256:` over the canonical JSON (RFC 8785, JCS) of the element's content, where every reference inside that content is written with its own digest. Element content may reference only elements that do not reference it back (EV-5 style acyclicity). A profile release is identified by its M2 and namespace fields above, not by a digest of the whole file.
- **Digest of repository artifacts** (the M2 release): `git-blob-sha1:` with the accepted blob id, as in §5.
- **Conditions (CR-2).** Each condition is a mapping with exactly one key: one of the six basic conditions below, or `all-of`, `any-of`, `not`. `all-of` and `any-of` take a non-empty list of conditions. `not` takes one condition.

Basic condition fields (exact keys):

| Condition key | Fields | Meaning |
|---|---|---|
| `product-state` | `product` (id), `state` (one of the product states) | current revision of the product is at least `state` |
| `evidence` | `requirement` (id of the evidence requirement in §9) | every required item present, valid, bound to the exact subject |
| `criterion` | `criterion` (reference), `result: met` | the criterion result is `met` for the exact subject |
| `activity-completed` | `activity` (id), `occurrence: 1` | the required execution of the activity is `completed` |
| `earlier-decision` | `decision-point` (id), `outcome` | a finalized decision record with that outcome exists |
| `context-attribute` | `attribute` (name), `value` | the project configuration attribute has that value |

v1.0 uses only `product-state` and `activity-completed`, in the preconditions of §10.

## 7. Roles (CF-14, PR-4)

| Role | Kind | Definition |
|---|---|---|
| `system-owner` | human seat | Approves the decision points in §8, is the acceptance authority for the products in §9, approves tailoring (TA-5), may approve an independence exception (§9), and is the opening, finalization and cancellation authority of the decision points. A service or agent must not hold this seat (PR-4). |
| `bootstrap-operator` | role | Performs and coordinates capture-installation-context, configure-administrator, configure-system and activate-process-baseline. It approves nothing. |
| `security-owner` | role | Responsible for configure-identity and verify-installation. It approves nothing. |

These role definitions make `bootstrap-operator` and `security-owner` binding. The implementation updates [roles.md](../process/roles.md) and [activities.md](../process/activities.md) in the same revision.

## 8. Decision points (D5, D6, E3, CF-5, CF-11, TA-5)

Each decision point uses the same configuration. Rule `all`, one seat, rejection `veto` (declared explicitly, as required).

| Decision point | Electorate | Rule | Opening | Finalization | Cancellation | Overlap declared: opener is voter | Overlap declared: finalizer is voter | Overlap declared: opener is finalizer | Subject and pinned configuration | TA-5 tailoring seat |
|---|---|---|---|---|---|---|---|---|---|---|
| `installation-ready` | `system-owner` | `all` | `system-owner` | `system-owner` | `system-owner` | Yes | Yes | Yes | Exact prerequisite revisions of §9 and the baseline they are evaluated against | Not applicable |
| `configuration-approved` | `system-owner` | `all` | `system-owner` | `system-owner` | `system-owner` | Yes | Yes | Yes | The exact new configuration revision (CF-5); pins the still effective predecessor | Applies: `system-owner` must approve any configuration whose tailoring differs from its predecessor (TA-5) |
| `project-configuration-approved` | `system-owner` of the system project | `all` | `system-owner` | `system-owner` | `system-owner` | Yes | Yes | Yes | The exact first configuration of another project (CF-11); pins the system project's configuration | Not applicable: the first configuration contains no tailoring records (CF-11) |

Rules that apply to every row:

- **Voter selection.** Each seat has one designated voter: the principal holding the seat when the cycle opens. The designation is recorded before opening and cannot change afterwards (decision-points, "Opening a cycle and designating voters"). A vacant seat fails the viability test under `all`.
- **Human seat.** The seat holder must be a human principal (PR-4, CF-14). A seat with no eligible human makes the configuration invalid (CF-6).
- **Veto.** An effective `reject` vote blocks approval. No override authority is defined in v1.0.
- **Abstention.** Under `all`, an abstention prevents approval.
- **Disclosure.** Each DecisionRecord discloses every overlap that takes place.

## 9. Evidence, independence, and acceptance (D3, E2, E4)

| Product | Required evidence | Minimum review independence | Separate acceptance |
|---|---|---|---|
| `installation-context` | `review` | `second-opinion` | Yes |
| `administrator-account` | `verification` (non-secret evidence only) | n/a | Yes |
| `identity-configuration` | `review` and `verification` | `independent` (see the exception below) | Yes |
| `system-configuration` | `verification` | n/a | Yes |
| `process-baseline` | `verification` (profile validation, CF-6) | n/a | Yes |
| `installation-verification-report` | `verification` | n/a | No |

**Source rule.** Each `review` requirement declares its minimum classification and the finding severities to close. Blocker and Major are closed or formally dispositioned. Minor and Nit are recorded. The satisfying record must have outcome `passed` (EV-4, [products.md](../process/products.md#evidence-for-the-verified-state)).

**Acceptance (E2).** The acceptance authority of each product marked "Yes" is `system-owner` (products.md, "Acceptance record"). The acceptance criteria are `bootstrap-product-acceptance` version 1.0: the revision meets the completion criteria in [activities.md](../process/activities.md) for its activity, and the evidence in this table is passed and current. Disposition of Blocker and Major findings is made by `system-owner`.

**Independence exception `identity-review` (E4, PR-5).**

- **Duties.** (a) preparation of the identity configuration, by `security-owner` or `bootstrap-operator`; (b) its review.
- **Separation.** Different **accountable persons** (PR-1, PR-6). Different principals is not enough, because a person and that person's own agent are not independent (PR-6). This matches the `independent` minimum in §9.
- **Exception approver.** `system-owner`. The approver must not be the principal who performed duty (a) or (b) for the revision concerned.
- **Trigger.** No reviewer with a different accountable person is available. The exception record names the revision, the reason, and the time.
- **Classification.** A review under the exception is recorded as `self-review` or `second-opinion` according to the reviewer's actual relationship. It is never recorded as `independent`.
- **Not at first configuration.** The exception cannot be approved for the first configuration of the system project (CF-10). The first configuration must leave the constraint satisfiable; see §15 for the consequence.
- **Expiry.** The exception expires when an independent review of the same revision is recorded, or when the revision is superseded.
- **Verification.** The `verification` requirement of identity-configuration is not subject to the exception.

## 10. Activities (from [activities.md](../process/activities.md), unchanged)

| Activity | Responsible | Participating | Preconditions (conditions) | Dependencies |
|---|---|---|---|---|
| `capture-installation-context` | `bootstrap-operator` | `system-owner` | Project exists; target identifiable | none |
| `configure-administrator` | `bootstrap-operator` | `security-owner` | `product-state` installation-context ≥ verified | capture-installation-context |
| `configure-identity` | `security-owner` | `bootstrap-operator` | installation-context and administrator-account ≥ verified | capture-installation-context, configure-administrator |
| `configure-system` | `bootstrap-operator` | — | installation-context, administrator-account, identity-configuration ≥ verified | the three above |
| `activate-process-baseline` | `bootstrap-operator` | `system-owner` | installation-context, administrator-account, identity-configuration, system-configuration ≥ verified | the four above |
| `verify-installation` | `security-owner` | `bootstrap-operator` | the five outputs ≥ verified | all five above |

Inputs and outputs are those listed in activities.md. The completion criteria are those of the catalogue.

## 11. Decision-point prerequisites (D2)

Each of the six prerequisites of `installation-ready` is the **current** revision, at `verified` at minimum, and at `accepted` where §9 says so. `operational-approval` is never a prerequisite. `installation-verification-report` does not replace any other product.

## 12. Tailoring (CO-2, CO-3, CO-6, TA-2)

- Every element of the profile has obligation `mandatory` in v1.0: the six activities, the six prerequisite products, the decision points of §8, the roles of §7, and the constraint `identity-review`. `operational-approval` is a decision-record output, not an included definition, and has no obligation.
- TA-2 forbids excluding, replacing, or weakening a mandatory element. CO-3 permits `adapt` of a mandatory element only where it strengthens it (CO-6). v1.0 therefore permits strengthening changes only, and the profile states this.

## 13. Release (ID-2, LC-1, namespace lifecycle)

The definition lifecycle of the metamodel requires that `proposed` becomes `active` only when the review required by the namespace owner has passed, and that the release authority of the namespace makes the change ([metamodel lifecycle table](../process/metamodel.md)). For `bootstrap-minimal` 1.0:

- The namespace owner's required review is the Owner's own recorded review and acceptance of the release (deesse.md point 9). AI reviews may support it and cannot replace it (deesse.md point 8).
- The release authority is the namespace owner.
- Nothing in this proposal is released or active.

## 14. Revision identity and review

This file is committed as a proposal-only commit under `docs/governance/` (gate §3). Reviews bind to the path `docs/governance/issue-13-bootstrap-profile-proposal-v4.md`, its Git blob SHA, and the commit that adds it. Both are recorded in the review request on #13. The file does not contain its own commit hash.

## 15. Choices made in v4 for the Owner to confirm

These are not fixed by the rules. Each is my recommendation.

1. **Separation for `identity-review` is different accountable persons**, not different principals. The rules force this once the minimum is `independent`. Consequence: a one-person installation cannot satisfy identity-review at first configuration. Option A (recommended, rules-consistent): keep `independent`, and the installation waits for a second accountable person or an external reviewer. Option B: lower the minimum for identity-configuration to `second-opinion`, which needs no exception. Option B is the only way for a one-person installation to proceed without an external reviewer. It changes the D3 decision you approved.
2. **Exception approver cannot be the preparer or reviewer** of the revision. This is my rule, not in the metamodel.
3. **Profile type** is the platform baseline (CO-1).
4. **Digest algorithm** for profile elements is SHA-256 over JCS canonical JSON. The repository artifact keeps its Git blob id.
5. **Namespace owner record** is the Owner assignment in deesse.md until a registry exists.

## 16. Out of scope

- Process validator and execution kernel (Issues #14, #15).
- Task generation, activity execution, and any runtime behavior.
- Secret handling, credential storage, and concrete people and accounts.
- Metamodel changes. A conflict found in review is recorded as a separate proposal.
- Issue #102 (vacant required tailoring seat viability). v1.0 has no tailoring, so it does not affect this version.

## 17. Verification plan (implementation revision, after authorization)

Manual inspection by a reviewer until Issue #14 exists. Results are recorded. None has been run.

- Each reference resolves and each digest matches its element's JCS content.
- Each activity, product, role and decision point appears in the catalogues in `docs/process/`.
- The prerequisites of `installation-ready` equal the six products of [decision-points.md](../process/decision-points.md).
- Each decision point declares rule, rejection, opening, finalization, cancellation, the three overlap statements, and its subject and pinned configuration.
- Each `review` requirement declares its minimum classification and finding severities. The exception `identity-review` declares duties, separation by accountable person, approver, trigger, classification, and expiry.
- Each product marked "Yes" names an acceptance authority and the criteria version.
- Each condition uses the exact keys of §6.
- The human-readable view matches the YAML.
- Negative check: an example profile that omits a responsible role, a required product state, the release review, or an overlap statement is found invalid by the manual check, and the finding is recorded. This is a profile check, not the gate §9 check on issues and PRs.

## 18. Points for review

- Whether §15 items 1 to 5 are correct.
- Whether §8 satisfies the decision-points rules on rule, rejection, voter selection, overlaps, and subject.
- Whether the digest rules in §6 satisfy ID-1 and ID-12.
- Whether §5 identifies the M2 release with ID-1 completeness.
- Whether each citation in this file is correct against master at `c23e075`.
- The risk classification in §2.
