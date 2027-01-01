# Issue #13 — Machine-readable `bootstrap-minimal` profile: solution proposal v8

**Work item:** [Issue #13](https://github.com/heiko-jakob/deesse/issues/13) — Create a versioned, machine-readable bootstrap process profile
**Revision:** v8 (this file). Supersedes [v7](issue-13-bootstrap-profile-proposal-v7.md). Reviews of v2 to v7 do not apply to v8.
**Status:** `solution-proposed`. Not reviewed. Not authorized. No implementation may start from this document.
**Baseline:** `master` at commit `c23e075`. The process metamodel is accepted at commit `c691f1d45598367a6e00f0c782bae28bc9626a1c919b41eb505e0902ce43220d`, content blob `08bdbe930c52a0992598de56c46b6735769ccceb71a96508a87c861d9734f800`.

## 1. Purpose and changes from v7

The Owner decided: when a person installs alone with neither an agent nor a second account, their own recorded review is enough. v8 writes this as a conditional requirement inside the minimum, using the applicability conditions of the metamodel (CR-7), not as an exception. The criterion for "no second principal available" is a judgement that is recorded with its reason (CR-1, CR-6). The self-review is recorded as not independent. Sections 6, 9, 13, 16 and 19 change. The rest is as in v7.

Changes from v6:

A strict pre-check of v6 against every MUST of the metamodel, products.md and decision-points.md found the gaps fixed here: the explicit distinct-principals selection, the explicit cancellation statement, the linked DecisionRecord for accepted-as-is, the full catalogue synchronization list, and two statements that contradicted each other. The Issue #102 statement is corrected.


v5 was reviewed by four counted reviews: Grok (xAI, REVIEW PASSED), Muse (Meta, CHANGES REQUESTED), ChatGPT (OpenAI, CHANGES REQUESTED) and Vibe Code (Mistral, CHANGES REQUESTED). This revision fixes the findings I checked against `master` and found valid. Technical choices made here are listed in §16. No decision from the Owner changes, and choice B for the identity configuration stands.

## 2. Risk classification

**High.** The work decides governance authority: roles, configuration approval, tailoring approval, acceptance, review requirements, risk disposition, and release. Gate §4 lists changes to governance authority as high risk. The Reviewer may challenge this; any dispute defaults to High.

## 3. Authoring family and review requirements

- Author: Claude Haiku 5.5 (model family: Anthropic), Developer capacity, operated by the Owner.
- [deesse.md](../process/profiles/deesse.md), points 1 to 4: three counted AI reviews from three different non-Anthropic families, or the Owner's recorded review in place of the missing ones.
- Reviews bind to the commit and blob in §15.

## 4. Fixed inputs

The six activities ([activities.md](../process/activities.md)), the six prerequisite products and `operational-approval` as decision output ([products.md](../process/products.md)), decision point `installation-ready` with authorized role `system-owner` ([decision-points.md](../process/decision-points.md)), and the Owner's decisions on #13.

## 5. Profile identity (ID-1, ID-2, ID-5, ID-8, CO-1)

| Field | Value |
|---|---|
| Namespace | `deesse.process-profiles` |
| Owner of namespace | The Owner, as the current assignment in [deesse.md](../process/profiles/deesse.md). The profile names no person. Until a namespace registry exists, that assignment is the record. Creating the registry is an implementation item. |
| Profile id | `bootstrap-minimal` |
| Profile version | `1.0` (major.minor, ID-5) |
| Profile type (CO-1) | Platform baseline. Choice, §16. |
| M2 release (ID-8, exactly one) | namespace `deesse.process-metamodel`, id `process-metamodel`, version `1.0`, digest `git-blob-sha1:08bdbe930c52a0992598de56c46b6735769ccceb71a96508a87c861d9734f800`. The version number is assigned by this profile to the accepted revision (§16). The digest identifies the content. |
| File | `docs/process/profiles/bootstrap-minimal/1.0/profile.yaml` |
| Human-readable view | `docs/process/profiles/bootstrap-minimal/1.0/README.md`, written by hand, must match the YAML |

## 6. Syntax, references, digests, conditions, and review classes (ID-1, ID-12, PR-4)

- **Format.** YAML 1.2, UTF-8, block style, no anchors, aliases, or tags.
- **Identifiers.** Match `^[a-z][a-z0-9-]{0,62}$`, unique within namespace and class (ID-2).
- **Reference.** A mapping `{namespace, id, version, digest}` (ID-1). The digest is a string `<algorithm>:<hex>`.
- **Digest of a profile element.** `sha256:` over the canonical JSON (RFC 8785, JCS) of the element's content, in which each reference carries its own digest. References must be acyclic. The profile release is identified by its namespace and version.
- **Digest of the M2 release.** `git-blob-sha1:` with the accepted blob id.
- **Conditions (CR-2).** Each condition is a mapping with exactly one key: one of the basic conditions below, or `all-of`, `any-of`, `not`. `all-of` and `any-of` take a non-empty list. `not` takes one condition.

| Condition key | Fields | Meaning |
|---|---|---|
| `product-state` | `product` (id), `states` (a non-empty set of product states) | the current revision of the product is in one of the listed states. No ordering of states is assumed. |
| `evidence` | `requirement` (id from §9, for example `identity-configuration.review-second-opinion`) | every required item of that requirement is present, valid, and bound to the exact subject |
| `criterion` | `criterion` (reference), `result: met` | the criterion result is `met` for the exact subject |
| `activity-completed` | `activity` (id), `occurrence: 1` | the required execution of the activity is `completed` |
| `earlier-decision` | `decision-point` (id), `outcome` | a finalized decision record with that outcome exists |
| `context-attribute` | `attribute` (name), `value` | the project configuration attribute has that value |

v1.0 uses `product-state`, `evidence`, `criterion` and `activity-completed`.

**Criteria.** `second-principal-unavailable` is a Criterion with mode `judgement` (see §9). `configuration-valid` is a Criterion with mode `rule`: the configuration passes the validity checks of CF-6 for its exact subject (references resolve, required authority and rules present, applicability determined).

**Review classes (products.md; decision-points, independence dimensions).** A review record is classified by the reviewer's actual relationship to the preparer:

- `self-review`: the preparer reviews their own revision. It never satisfies a `second-opinion` minimum.
- `second-opinion` (defined by this profile): the reviewer is a principal other than the preparer. The reviewer may share an accountable person with the preparer. It is never described as `independent`.
- `independent`: not required in v1.0.

**Who may review.** A second-opinion reviewer is either a second human principal or an agent. An agent may satisfy a review only because the profile permits it (PR-4). The absence or failure of an agent must not prevent a human from performing a function (PR-4). If neither a second human account nor an agent is available, the conditional requirement of §9 applies: the preparer's own recorded review counts as `self-review`. This is the only case in which a self-review counts. It is stated openly in the profile and disclosed in §13.

## 7. Roles (CF-14, PR-4)

| Role | Kind | Definition |
|---|---|---|
| `system-owner` | human seat | Approves the decision points in §8. Is the acceptance authority for the products in §9. Approves tailoring (TA-5). Is the opening, finalization, and cancellation authority of the decision points. May record a Blocker or Major review finding as `accepted-as-is` only as the named authorized risk-accepting authority, with the finding identifiers, the rationale, the residual risk, and a linked DecisionRecord (decision-points, finding dispositions). A service or agent must not hold this seat (PR-4). |
| `bootstrap-operator` | role | Performs and coordinates capture-installation-context, configure-administrator, configure-system and activate-process-baseline. Approves nothing. |
| `security-owner` | role | Responsible for configure-identity and verify-installation. Approves nothing. |

These role definitions make `bootstrap-operator` and `security-owner` binding. The implementation updates, in the same revision, [roles.md](../process/roles.md), [activities.md](../process/activities.md), [decision-points.md](../process/decision-points.md) (its installation-ready gap), [products.md](../process/products.md) (its bootstrap-products gap), [docs/process/README.md](../process/README.md), and the example block in the root [README](../../README.md), which currently presents `bootstrap-minimal` as an example.

## 8. Decision points (D5, D6, E3, DP-1, CF-5, CF-6, CF-11, TA-5)

All three decision points use the same configuration: rule `all`, one seat, rejection `veto` (declared explicitly).

- **Seat assignment.** Each seat has exactly one valid human assignment when the cycle opens. That assignee is the designated voter. Two assignees on the seat, or none, make the configuration invalid (CF-6). The designation is recorded before opening and does not change afterwards.

| Decision point | Electorate | Rule | Opening, finalization, cancellation | Overlaps declared (opener voter, finalizer voter, opener finalizer) | Required products and conditions | Subject and pinned configuration | TA-5 tailoring seat |
|---|---|---|---|---|---|---|---|
| `installation-ready` | `system-owner` | `all` | `system-owner` | Yes, Yes, Yes | The six prerequisites of §11 (product-state and evidence conditions) | The baseline evaluated; prerequisites are exact revisions | Not applicable |
| `configuration-approved` | `system-owner` | `all` | `system-owner` | Yes, Yes, Yes | Condition `criterion` `configuration-valid` met for the new configuration revision | The exact new configuration revision (CF-5); pins the still effective predecessor | Applies when tailoring differs from the predecessor (TA-5) |
| `project-configuration-approved` | `system-owner` of the system project | `all` | `system-owner` | Yes, Yes, Yes | Condition `criterion` `configuration-valid` met for the exact first configuration of the other project | The exact first configuration of another project (CF-11); pins the system project's configuration | Not applicable: the first configuration contains no tailoring records (CF-11) |

Rules for every row:

- **Voter.** The single designated voter is the seat's human assignee (see Seat assignment).
- **Distinct principals.** The configuration explicitly requires distinct principals across seats (decision-points, selection of distinct principals). With one seat this is satisfied by construction, and step 3 of the selection rule never applies, because the seat has exactly one eligible assignee.
- **Cancellation.** The cancellation authority is the same role as the finalization authority, and this is stated here.
- **Human seat.** The seat holder is a human principal (PR-4, CF-14).
- **Veto.** An effective `reject` vote blocks approval. No override authority is defined in v1.0.
- **Abstention.** Under `all`, an abstention prevents approval.
- **Disclosure.** Each DecisionRecord discloses every overlap that takes place.

## 9. Evidence, independence, acceptance, and assessment criteria (D3, E2)

| Product | Requirement id and type | Minimum review independence | Separate acceptance |
|---|---|---|---|
| `installation-context` | `installation-context.review-second-opinion`: `review`, applies unless criterion `second-principal-unavailable` is met | `second-opinion` | Yes |
| `installation-context` (alternative) | `installation-context.review-self`: `review`, applies only if criterion `second-principal-unavailable` is met | `self-review`, recorded as not independent | Yes |
| `administrator-account` | `administrator-account.verification`: `verification` (non-secret evidence only) | n/a | Yes |
| `identity-configuration` | `identity-configuration.review-second-opinion`: `review`, applies unless criterion `second-principal-unavailable` is met; `identity-configuration.verification`: `verification` | `second-opinion` | Yes |
| `identity-configuration` (alternative) | `identity-configuration.review-self`: `review`, applies only if criterion `second-principal-unavailable` is met | `self-review`, recorded as not independent | Yes |
| `system-configuration` | `system-configuration.verification`: `verification` | n/a | Yes |
| `process-baseline` | `process-baseline.verification`: `verification` (profile validation, CF-6) | n/a | Yes |
| `installation-verification-report` | `installation-verification-report.verification`: `verification` | n/a | No |

- **Assessment definitions.** A `review` requirement is assessed with the criteria in [REVIEWER.md](../../CONTRIBUTING/REVIEWER.md) (scope, correctness, security, maintainability, evidence) and the finding severities of the requirement. A `verification` requirement is assessed with the checks listed for that product in §18, and each check records its result. The implementation defines these as `ReviewDefinition` and `VerificationDefinition` elements with versions.
- **Severities.** Each `review` requirement declares that Blocker and Major findings are closed or formally dispositioned by `system-owner` (§7). Minor and Nit are recorded. Only a passed record satisfies a requirement (EV-4, [products.md](../process/products.md#evidence-for-the-verified-state)).
- **Conditional requirement (second principal).** The Criterion `second-principal-unavailable` has mode `judgement`. It is met when no second principal is available for the review, meaning neither a second human account nor an agent. The judgement is made by `system-owner`, and its reason and time are recorded (CR-1, CR-6). For `installation-context` and `identity-configuration`, the review is split into two requirements with applicability conditions (CR-7): `<product>.review-second-opinion` applies when the criterion is not met, and `<product>.review-self` applies when it is met. A requirement whose applicability is `not-determined` blocks verification (CR-5). Both alternatives are declared in the profile, so the rule is not an exception.
- **Self-review.** `self-review` is the classification of the preparer's own review. It is recorded as not independent and is never described as independent (products.md, independence dimensions).
- **Independent review.** Not required in v1.0. The profile recommends, as a later step, an `independent` review for identity-configuration by a reviewer with a different accountable person.
- **Acceptance (E2).** The acceptance authority of each product marked "Yes" is `system-owner`. The acceptance criteria are `bootstrap-product-acceptance` version 1.0: the revision meets the completion criteria of its activity in [activities.md](../process/activities.md), and the requirements of this table are passed and current.

## 10. Activities (responsibilities and dependencies from [activities.md](../process/activities.md))

| Activity | Responsible | Participating | Preconditions (conditions) | Dependencies |
|---|---|---|---|---|
| `capture-installation-context` | `bootstrap-operator` | `system-owner` | None beyond project activation (CF-3). The target identification is part of the completion criteria, not a precondition. | none |
| `configure-administrator` | `bootstrap-operator` | `security-owner` | `product-state` installation-context, states [verified, accepted] | capture-installation-context |
| `configure-identity` | `security-owner` | `bootstrap-operator` | `product-state` installation-context and administrator-account, states [verified, accepted] | capture-installation-context, configure-administrator |
| `configure-system` | `bootstrap-operator` | — | `product-state` installation-context, administrator-account, identity-configuration, states [verified, accepted] | the three above |
| `activate-process-baseline` | `bootstrap-operator` | `system-owner` | `product-state` of the four products in the previous row, states [verified, accepted], and system-configuration | the four above |
| `verify-installation` | `security-owner` | `bootstrap-operator` | `product-state` of the five outputs, states [verified, accepted] | all five above |

The responsible and participating roles and the dependencies are the ones in activities.md. The preconditions are encoded here as conditions. Inputs, outputs, and completion criteria are those listed in activities.md.

## 11. Prerequisites of `installation-ready` (D2)

- Each of the five products marked "Yes" in §9: `product-state` with states `[accepted]`.
- `installation-verification-report`: `product-state` with states `[verified, accepted]`.
- Each product's `evidence` conditions for its requirements in §9.

`operational-approval` is never a prerequisite. `installation-verification-report` does not replace any other product.

## 12. Tailoring (CO-2, CO-3, CO-6, TA-2)

- Every element of the profile is `mandatory` in v1.0: the six activities, the six prerequisite products, the decision points of §8, the roles of §7, and the criteria and requirements of §9. `operational-approval` is a decision-record output and has no obligation.
- TA-2 forbids excluding, replacing, or weakening a mandatory element. CO-3 permits `adapt` of a mandatory element only where it strengthens it (CO-6). v1.0 permits strengthening changes only.

## 13. One-person first installation (walk-through against the rules)

The installer is one human, P, with one human account. The walk-through checks whether any step needs a second accountable person, and which second principal is needed.

1. **Installation record and first configuration (CF-10, CF-12).** P approves the first configuration and assigns roles to P, as CF-10 permits. No constraint requires a second accountable person, because §9 has no `independent` minimum. Result: **no second accountable person needed**.
2. **capture-installation-context.** P acts as `bootstrap-operator`. `installation-context.review-second-opinion` applies unless `second-principal-unavailable` is met. If P has an agent or a second human account, that principal gives the review. If P has neither, system-owner (P) records the judgement with its reason, `installation-context.review-self` applies, and P's own recorded review, classified `self-review` and not independent, satisfies it. Result: **no second accountable person needed. A second principal is used only if one is available; otherwise the self-review applies.**
3. **configure-administrator.** P acts as `bootstrap-operator`. `administrator-account` needs `verification` only. Result: **no second principal needed**.
4. **configure-identity.** P acts as `security-owner`. `identity-configuration.review-second-opinion` applies unless the criterion is met, in which case `identity-configuration.review-self` applies, as in step 2 with the same judgement. Result: **no additional principal needed**.
5. **configure-system.** P acts as `bootstrap-operator`. `system-configuration` needs `verification`. Result: **no second principal needed**.
6. **activate-process-baseline.** P acts as `bootstrap-operator`. `process-baseline` needs `verification` of the profile (CF-6). Result: **no second principal needed**.
7. **verify-installation.** P acts as `security-owner`. `installation-verification-report` needs `verification`. Result: **no second principal needed**.
8. **Acceptance (E2).** P, as `system-owner`, accepts the five products of §9. Acceptance is not a vote in a cycle, and the rules state no separation for it. Result: **no second principal needed**. The overlap with preparation is permitted under D1b and disclosed in the acceptance record.
9. **installation-ready (§8).** P opens, votes and finalizes the single-seat cycle, with overlaps declared and disclosed. Result: **no second principal needed**.

**What the walk-through shows.** No step needs a second accountable person, and no step blocks the installation. With a second human account or an agent, the two reviews are second-opinion reviews. With neither, the two reviews are P's own recorded reviews, classified `self-review` under the conditional requirement. The installation completes, and the two products record that their review was self-review.

## 14. Release (ID-2, metamodel lifecycle table)

The metamodel's lifecycle table requires that `proposed` becomes `active` only when the review required by the namespace owner has passed, and that the release authority of the namespace makes the change. For `bootstrap-minimal` 1.0, this proposal chooses:

- The namespace owner's required review is the Owner's recorded review and acceptance of the release. AI reviews may support it but cannot replace it.
- The release authority is the namespace owner.
- Nothing in this proposal is released or active.

## 15. Revision identity and review

This file is committed as a proposal-only commit under `docs/governance/` (gate §3). Reviews bind to the path `docs/governance/issue-13-bootstrap-profile-proposal-v6.md`, its Git blob SHA, and the commit that adds it. Both are recorded in the review request on #13. The file does not contain its own commit hash.

## 16. Choices for the Owner to confirm

1. **`second-opinion` definition (§6)**: a principal other than the preparer, with an accountable person that may be shared. The metamodel does not define the class.
2. **The second principal may be a human account or an agent (§6, §13).** The profile permits agent reviews (PR-4). The absence of an agent must not block a human, so a human account is the fallback.
3. **M2 version `1.0` (§5).** The metamodel has no version number. The profile assigns `1.0` to the accepted revision. The digest identifies the content.
4. **Profile type** is platform baseline (CO-1).
5. **Digest algorithm** for profile elements is SHA-256 over JCS canonical JSON.
6. **Namespace owner record** is the Owner assignment in deesse.md until a registry exists.
7. **Release review (§14)** is the Owner's recorded review and acceptance.
8. **Risk acceptance (§7)**: a Blocker or Major finding may be dispositioned by `system-owner` only as a recorded risk acceptance.
9. **Conditional self-review (§9, §13)**: the Owner chose that a person installing alone with neither an agent nor a second account may use their own recorded review. The criterion is a judgement made by system-owner, which is P in that case. This is a weaker check, and it is the profile's explicit answer to the PR-4 question. The rules do not settle PR-4 on this point.
10. **Applicability of evidence requirements.** CR-7 states applicability conditions for definitions, and this proposal assumes that evidence requirements are declared definitions with applicability conditions. The metamodel does not say this in those words. If review finds otherwise, this is the one form to change.

## 17. Out of scope

- Process validator and execution kernel (Issues #14, #15).
- Task generation, activity execution, and any runtime behavior.
- Secret handling, credential storage, and concrete people and accounts.
- Metamodel changes. A conflict found in review is recorded as a separate proposal.
- Issue #102 concerns the viability of vacant seats under `any` and `quorum`. v1.0 uses `all`, where a vacant seat fails viability at opening (decision-points), so v1.0 is not affected.

## 18. Verification plan (implementation revision, after authorization)

Manual inspection by a reviewer until the validator of Issue #14 is available. None has been run.

- Each reference resolves, and each digest matches its element's JCS content.
- Each activity, product, role and decision point appears in the catalogues in `docs/process/`.
- The prerequisites of `installation-ready` equal the six products of [decision-points.md](../process/decision-points.md).
- Each decision point declares rule, rejection, opening, finalization, cancellation, the three overlap statements, its required products and conditions, and its subject and pinned configuration.
- Each requirement of §9 declares its id, its type, its minimum classification, and its severities. Each assessment definition exists.
- Each product marked "Yes" names the acceptance authority and the criteria version.
- Each condition uses the exact keys of §6.
- The one-person walk-through of §13 is repeated against the written profile.
- The human-readable view matches the YAML.
- Negative check: an example profile that omits a responsible role, a required product state, the release review, or an overlap statement is found invalid by the manual check. This is a profile check, not the gate §9 check on issues and PRs.

## 19. Points for review

- Whether the `second-opinion` definition and the human fallback of §6 are consistent with PR-4 and the products rules.
- Whether the walk-through of §13 is complete and correct, including the conditional requirement.
- Whether evidence requirements can carry applicability conditions under CR-7 (§16 item 10).
- Whether the criterion `second-principal-unavailable` can be a judgement made by the person it concerns, and how its evidence is recorded (CR-6).
- Whether the decision points of §8 satisfy DP-1 and the decision-points rules on seats, voters, rule, rejection, overlaps, and subject.
- Whether the digest, condition and M2 identity rules of §5 and §6 satisfy ID-1, ID-5, ID-8 and ID-12.
- Whether each citation in this file is correct against master at `c23e075`.
- The risk classification in §2.
