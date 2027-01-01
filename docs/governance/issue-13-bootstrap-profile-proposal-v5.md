# Issue #13 — Machine-readable `bootstrap-minimal` profile: solution proposal v5

**Work item:** [Issue #13](https://github.com/heiko-jakob/deesse/issues/13) — Create a versioned, machine-readable bootstrap process profile
**Revision:** v5 (this file). Supersedes [v4](issue-13-bootstrap-profile-proposal-v4.md). Reviews of v2, v3 and v4 do not apply to v5.
**Status:** `solution-proposed`. Not reviewed. Not authorized. No implementation may start from this document.
**Baseline:** `master` at commit `c23e075`. The process metamodel is accepted at commit `c691f1d45598367a6e00f0c782bae28bc9626a1c919b41eb505e0902ce43220d`, content blob `08bdbe930c52a0992598de56c46b6735769ccceb71a96508a87c861d9734f800`.

## 1. Purpose and changes from v4

This revision applies the Owner's choice **B** for the identity configuration: the minimum independence is `second-opinion`, and no independence exception exists. The exception `identity-review` and its approver are removed everywhere. §13 walks through a complete first installation by one person, to confirm that no step needs a second accountable person. It also defines what `second-opinion` requires, because the metamodel does not define it (§6). All other decisions D1–D6 and E1–E4 stand, except where E4 depended on the exception.

## 2. Risk classification

**High.** The work decides governance authority: responsible roles, configuration approval, tailoring approval, acceptance, review requirements, and release. Gate §4 lists changes to governance authority as high risk. The Reviewer may challenge this; any dispute defaults to High.

## 3. Authoring family and review requirements

- Author: Claude Haiku 5.5 (model family: Anthropic), Developer capacity, operated by the Owner.
- [deesse.md](../process/profiles/deesse.md), points 1 to 4: three counted AI reviews from three different non-Anthropic families, or the Owner's recorded review in place of the missing ones.
- Reviews bind to the commit and blob in §15.

## 4. Fixed inputs

The six activities ([activities.md](../process/activities.md)), the six prerequisite products and `operational-approval` as decision output ([products.md](../process/products.md)), decision point `installation-ready` with authorized role `system-owner` ([decision-points.md](../process/decision-points.md)), and the Owner's decisions on #13.

## 5. Profile identity (ID-1, ID-2, ID-8, CO-1)

| Field | Value |
|---|---|
| Namespace | `deesse.process-profiles` |
| Owner of namespace | The Owner, as the current assignment in [deesse.md](../process/profiles/deesse.md). The profile names no person. Until a namespace registry exists, that assignment is the record. Creating the registry is an implementation item. |
| Profile id | `bootstrap-minimal` |
| Profile version | `1.0` (major.minor, ID-5) |
| Profile type (CO-1) | Platform baseline (Issue #22 type). Recommended choice, for the Owner to confirm. |
| M2 release (ID-8, exactly one) | namespace `deesse.process-metamodel`, id `process-metamodel`, version `c691f1d45598367a6e00f0c782bae28bc9626a1c919b41eb505e0902ce43220d` (the accepted revision), digest `git-blob-sha1:08bdbe930c52a0992598de56c46b6735769ccceb71a96508a87c861d9734f800` |
| File | `docs/process/profiles/bootstrap-minimal/1.0/profile.yaml` |
| Human-readable view | `docs/process/profiles/bootstrap-minimal/1.0/README.md`, written by hand, must match the YAML |

## 6. Syntax, references, digests, and independence (ID-1, ID-12, PR-4, products.md)

- **Format.** YAML 1.2, UTF-8, block style, no anchors, aliases, or tags.
- **Identifiers.** Match `^[a-z][a-z0-9-]{0,62}$`, unique within namespace and class (ID-2).
- **Reference.** A mapping `{namespace, id, version, digest}` (ID-1). The digest is a string `<algorithm>:<hex>`.
- **Digest of a profile element.** `sha256:` over the canonical JSON (RFC 8785, JCS) of the element's content, in which each reference carries its own digest. References must be acyclic. The profile release is identified by the namespace and version fields, not by a digest of the whole file.
- **Digest of the M2 release.** `git-blob-sha1:` with the accepted blob id.
- **Conditions (CR-2).** Each condition is a mapping with exactly one key: one of the six basic conditions below, or `all-of`, `any-of`, `not`. `all-of` and `any-of` take a non-empty list. `not` takes one condition.

| Condition key | Fields | Meaning |
|---|---|---|
| `product-state` | `product` (id), `state` | the current revision of the product is at least `state` |
| `evidence` | `requirement` (id in §9) | every required item is present, valid, and bound to the exact subject |
| `criterion` | `criterion` (reference), `result: met` | the criterion result is `met` for the exact subject |
| `activity-completed` | `activity` (id), `occurrence: 1` | the required execution of the activity is `completed` |
| `earlier-decision` | `decision-point` (id), `outcome` | a finalized decision record with that outcome exists |
| `context-attribute` | `attribute` (name), `value` | the project configuration attribute has that value |

v1.0 uses only `product-state` and `activity-completed`.

**Second-opinion (defined by this profile).** A review record has the classification `second-opinion` if its reviewer is a principal other than the principal who prepared the revision, and the reviewer may share an accountable person with the preparer. A review by the preparer is `self-review` and does not satisfy a `second-opinion` minimum. A `second-opinion` record is never described as `independent` (products.md). The metamodel does not define this class, so the definition is a proposal for the reviewers to confirm (§16).

**Agent reviewers.** A service or agent may give a review that satisfies a requirement, because the profile permits it explicitly (PR-4). It must record its kind, accountable person, and model and version (PR-1). It may never vote, finalize, accept, or approve tailoring (PR-4).

## 7. Roles (CF-14, PR-4)

| Role | Kind | Definition |
|---|---|---|
| `system-owner` | human seat | Approves the decision points in §8. Is the acceptance authority for the products in §9. Approves tailoring (TA-5). Is the opening, finalization, and cancellation authority of the decision points. Disposes of the Blocker and Major findings of the reviews in §9. A service or agent must not hold this seat (PR-4). |
| `bootstrap-operator` | role | Performs and coordinates capture-installation-context, configure-administrator, configure-system and activate-process-baseline. Approves nothing. |
| `security-owner` | role | Responsible for configure-identity and verify-installation. Approves nothing. |

These role definitions make `bootstrap-operator` and `security-owner` binding. The implementation updates [roles.md](../process/roles.md) and [activities.md](../process/activities.md) in the same revision.

## 8. Decision points (D5, D6, E3, CF-5, CF-11, TA-5)

All three decision points use the same configuration: rule `all`, one seat, rejection `veto` (declared explicitly, as required).

| Decision point | Electorate | Rule | Opening, finalization, cancellation | Overlaps declared (opener voter, finalizer voter, opener finalizer) | Subject and pinned configuration | TA-5 tailoring seat |
|---|---|---|---|---|---|---|
| `installation-ready` | `system-owner` | `all` | `system-owner` | Yes, Yes, Yes | The exact prerequisite revisions of §11 and the baseline evaluated | Not applicable |
| `configuration-approved` | `system-owner` | `all` | `system-owner` | Yes, Yes, Yes | The exact new configuration revision (CF-5); pins the still effective predecessor | Applies: `system-owner` must approve any configuration whose tailoring differs from its predecessor (TA-5) |
| `project-configuration-approved` | `system-owner` of the system project | `all` | `system-owner` | Yes, Yes, Yes | The exact first configuration of another project (CF-11); pins the system project's configuration | Not applicable: the first configuration contains no tailoring records (CF-11) |

Rules for every row:

- **Voter selection.** The seat has one designated voter: the principal holding the seat when the cycle opens. The designation is recorded before opening and does not change afterwards.
- **Human seat.** The seat holder is a human principal (PR-4, CF-14). Without an eligible human, the configuration is invalid (CF-6).
- **Veto.** An effective `reject` vote blocks approval. No override authority is defined in v1.0.
- **Abstention.** Under `all`, an abstention prevents approval.
- **Disclosure.** Each DecisionRecord discloses every overlap that takes place.

## 9. Evidence, independence, and acceptance (D3, E2)

| Product | Required evidence | Minimum review independence | Separate acceptance |
|---|---|---|---|
| `installation-context` | `review` | `second-opinion` | Yes |
| `administrator-account` | `verification` (non-secret evidence only) | n/a | Yes |
| `identity-configuration` | `review` and `verification` | `second-opinion` | Yes |
| `system-configuration` | `verification` | n/a | Yes |
| `process-baseline` | `verification` (profile validation, CF-6) | n/a | Yes |
| `installation-verification-report` | `verification` | n/a | No |

- **Source rule.** Each `review` requirement declares its minimum classification and the finding severities to close. Blocker and Major are closed or formally dispositioned. Minor and Nit are recorded. Only a passed record satisfies a requirement (EV-4, [products.md](../process/products.md#evidence-for-the-verified-state)).
- **Independent review recommended.** The profile recommends, but does not require, a review by an `independent` reviewer (a different accountable person) for identity-configuration as a later step.
- **Acceptance (E2).** The acceptance authority of each product marked "Yes" is `system-owner`. The acceptance criteria are `bootstrap-product-acceptance` version 1.0: the revision meets the completion criteria of its activity in [activities.md](../process/activities.md), and the evidence in this table is passed and current.

## 10. Activities (from [activities.md](../process/activities.md), unchanged)

| Activity | Responsible | Participating | Preconditions (conditions) | Dependencies |
|---|---|---|---|---|
| `capture-installation-context` | `bootstrap-operator` | `system-owner` | Project exists; target identifiable | none |
| `configure-administrator` | `bootstrap-operator` | `security-owner` | installation-context ≥ verified | capture-installation-context |
| `configure-identity` | `security-owner` | `bootstrap-operator` | installation-context and administrator-account ≥ verified | capture-installation-context, configure-administrator |
| `configure-system` | `bootstrap-operator` | — | installation-context, administrator-account, identity-configuration ≥ verified | the three above |
| `activate-process-baseline` | `bootstrap-operator` | `system-owner` | installation-context, administrator-account, identity-configuration, system-configuration ≥ verified | the four above |
| `verify-installation` | `security-owner` | `bootstrap-operator` | the five outputs ≥ verified | all five above |

Inputs, outputs, and completion criteria are those listed in activities.md.

## 11. Prerequisites of `installation-ready` (D2)

Each of the six prerequisites is the **current** revision, at `verified` at minimum, and at `accepted` where §9 says so. `operational-approval` is never a prerequisite. `installation-verification-report` does not replace any other product.

## 12. Tailoring (CO-2, CO-3, CO-6, TA-2)

- Every element of the profile is `mandatory` in v1.0: the six activities, the six prerequisite products, the decision points of §8, and the roles of §7. `operational-approval` is a decision-record output and has no obligation.
- TA-2 forbids excluding, replacing, or weakening a mandatory element. CO-3 permits `adapt` of a mandatory element only where it strengthens it (CO-6). v1.0 permits strengthening changes only.

## 13. One-person first installation (walk-through against the rules)

The installer is one human, P. P has one human account. P can also run one AI agent, operated by P, that is a different principal. The walk-through checks whether any step needs a second accountable person.

1. **Installation record and first configuration (CF-10, CF-12).** P, as the installer, creates the installation record and approves the first configuration, which assigns the roles `bootstrap-operator`, `security-owner`, and `system-owner` to P. The installer may assign these roles to themselves. No constraint of the profile requires a second accountable person, because §9 has no `independent` minimum. Result: **no second person needed**.
2. **capture-installation-context.** P acts as `bootstrap-operator` (PR-3 records the role). The product needs a `review` at `second-opinion`. The reviewer is the agent A, operated by P, which is a different principal from P. A is not `self-review`. Result: **the agent must exist; no second person needed**.
3. **configure-administrator.** P acts as `bootstrap-operator`. `administrator-account` needs `verification` only. No review is required. Result: **no second person needed**.
4. **configure-identity.** P acts as `security-owner`. `identity-configuration` needs a `second-opinion` review. The reviewer is A again, a different principal. Result: **no second person needed**.
5. **configure-system.** P acts as `bootstrap-operator`. `system-configuration` needs `verification`. Result: **no second person needed**.
6. **activate-process-baseline.** P acts as `bootstrap-operator`. `process-baseline` needs `verification` of the profile (CF-6). Result: **no second person needed**.
7. **verify-installation.** P acts as `security-owner`. `installation-verification-report` needs `verification`. Result: **no second person needed**.
8. **Acceptance (E2).** P, as `system-owner`, accepts the five products in §9. Acceptance is not a vote in a cycle and is not restricted to a different principal (§6 and §9 state no separation for acceptance). Result: **no second person needed**. Overlap with preparation is permitted under D1b and is recorded in the acceptance record.
9. **installation-ready (§8).** P opens, votes and finalizes the cycle, with overlaps declared and disclosed. Under `all` with one seat, the only seat is P's. Result: **no second person needed**.

**What the walk-through shows.** No step needs a second accountable person. Two things are needed, and neither is a person: an agent that can give `second-opinion` reviews for `installation-context` and `identity-configuration`, and the agent must be a principal other than P. If no agent is available, those two reviews cannot be recorded, the two products cannot reach `verified`, and `installation-ready` stays not-evaluable. The Owner must decide this before the first installation. No step requires a second person, and no exception is needed.

## 14. Release (ID-2, LC lifecycle)

The metamodel's lifecycle table requires that `proposed` becomes `active` only when the review required by the namespace owner has passed, and that the release authority of the namespace makes the change. For `bootstrap-minimal` 1.0:

- The namespace owner's required review is the Owner's recorded review and acceptance (deesse.md point 9). AI reviews may support it but cannot replace it (deesse.md point 8).
- The release authority is the namespace owner.
- Nothing in this proposal is released or active.

## 15. Revision identity and review

This file is committed as a proposal-only commit under `docs/governance/` (gate §3). Reviews bind to the path `docs/governance/issue-13-bootstrap-profile-proposal-v5.md`, its Git blob SHA, and the commit that adds it. Both are recorded in the review request on #13. The file does not contain its own commit hash.

## 16. Choices for the Owner to confirm

These are not fixed by the rules. Each is a recommendation.

1. **`second-opinion` definition (§6):** a principal other than the preparer, with accountable-person sharing allowed. The metamodel does not define the class.
2. **Agents may give the `second-opinion` reviews (§6, §13)**, because the profile permits them (PR-4).
3. **Profile type** is the platform baseline (CO-1).
4. **Digest algorithm** for profile elements is SHA-256 over JCS canonical JSON.
5. **Namespace owner record** is the Owner assignment in deesse.md until a registry exists.

## 17. Out of scope

- Process validator and execution kernel (Issues #14, #15).
- Task generation, activity execution, and any runtime behavior.
- Secret handling, credential storage, and concrete people and accounts.
- Metamodel changes. A conflict found in review is recorded as a separate proposal.
- Issue #102 (vacant required tailoring seat viability). v1.0 has no tailoring, so it does not affect this version.

## 18. Verification plan (implementation revision, after authorization)

Manual inspection by a reviewer until Issue #14 exists. None has been run.

- Each reference resolves, and each digest matches its element's JCS content.
- Each activity, product, role and decision point appears in the catalogues in `docs/process/`.
- The prerequisites of `installation-ready` equal the six products of [decision-points.md](../process/decision-points.md).
- Each decision point declares rule, rejection, opening, finalization, cancellation, the three overlap statements, and its subject and pinned configuration.
- Each `review` requirement declares its minimum classification and finding severities, and the `second-opinion` definition of §6 is referenced.
- Each product marked "Yes" names the acceptance authority and the criteria version.
- Each condition uses the exact keys of §6.
- The one-person walk-through of §13 is repeated against the written profile.
- The human-readable view matches the YAML.
- Negative check: an example profile that omits a responsible role, a required product state, the release review, or an overlap statement is found invalid by the manual check. This is a profile check, not the gate §9 check on issues and PRs.

## 19. Points for review

- Whether the `second-opinion` definition of §6 is acceptable, and whether agents may give those reviews.
- Whether the walk-through of §13 is complete and correct against the rules.
- Whether §8 satisfies the decision-points rules on rule, rejection, voter selection, overlaps, and subject.
- Whether the digest rules of §6 satisfy ID-1 and ID-12.
- Whether each citation in this file is correct against master at `c23e075`.
- The risk classification in §2.
