# Issue #13 — Machine-readable `bootstrap-minimal` profile: solution proposal v3

**Work item:** [Issue #13](https://github.com/heiko-jakob/deesse/issues/13) — Create a versioned, machine-readable bootstrap process profile
**Revision:** v3 (this file). Supersedes [v2](issue-13-bootstrap-profile-proposal-v2.md). Reviews of v2 do not apply to v3.
**Status:** `solution-proposed`. Not reviewed. Not authorized. No implementation may start from this document.
**Baseline:** `master` at commit `c23e075`. The process metamodel is accepted at the content with blob `08bdbe930c52a0992598de56c46b6735769ccceb71a96508a87c861d9734f800` ([metamodel status line](../process/metamodel.md)).

## 1. Purpose and changes from v2

This revision fixes the findings of the v2 reviews (Mistral: CHANGES REQUESTED; Meta: CHANGES REQUESTED; xAI: REVIEW PASSED). It keeps the Owner's decisions D1, D1b, D2, D4, D5, D6 and applies the Owner's choices E1 to E4. It writes the missing required elements of the metamodel. It does not write the profile YAML.

Owner choices applied in this revision:

- **E1:** `system-owner` approves tailoring (TA-5). It holds the seat in the configuration decision points.
- **E2:** `system-owner` is the acceptance authority for the five products that require separate acceptance.
- **E3:** the rule for the configuration decision points and for `installation-ready` is `all` with one seat. Rejection is `veto`. The opener may also be the finalizer, and the profile states this and the DecisionRecord discloses it.
- **E4:** the D3 fallback becomes a formal PR-5 independence exception approved by `system-owner`.

## 2. Risk classification

**High.** The work decides governance authority: responsible roles for bootstrap activities, approval of configurations, tailoring approval, acceptance authority, and release of published definitions. Gate §4 lists changes to governance authority as high risk. The Reviewer may challenge this; any dispute defaults to High.

## 3. Authoring family and review requirements

- Author: Claude Haiku 5.5 (model family: Anthropic), Developer capacity, operated by the Owner.
- [deesse.md](../process/profiles/deesse.md), point 1: High risk needs three counted AI reviews from three different model families, none from Anthropic. If fewer can be counted, the Owner's recorded review replaces the missing ones (point 4).
- Each review binds to the commit and blob in §10.

## 4. Fixed inputs

Not reopened here: the six activities and their IDs ([activities.md](../process/activities.md)), the six prerequisite products and `operational-approval` as decision output ([products.md](../process/products.md)), decision point `installation-ready` with authorized role `system-owner` ([decision-points.md](../process/decision-points.md)), and the metamodel rules cited below.

## 5. Required elements (profile scope)

Each element has the obligation of CO-2. The rule is in brackets.

| Element | Kind | Obligation |
|---|---|---|
| `system-owner` | role | mandatory [CF-10, CF-14, TA-5, E1–E4] |
| `bootstrap-operator`, `security-owner` | role | mandatory [G4] |
| Six activities | activity | mandatory [TA-2] |
| Six prerequisite products | product | mandatory [TA-2] |
| `operational-approval` | decision-record output | mandatory |
| `installation-ready` | decision point | mandatory |
| `configuration-approved`, `project-configuration-approved` | decision points | mandatory [CF-5, CF-11] |
| Independence constraint `identity-review` (§7) | constraint | mandatory [PR-5] |
| Evidence, independence, and acceptance declarations (§7) | M1b rules | mandatory |

No element is `default` or `optional` in v1.0. Any tailoring of a mandatory element is refused (TA-2). Therefore the set of tailoring points is empty in v1.0. This is the only way the profile can guarantee the references in §6.

## 6. Role, decision-point, and authority configuration

### 6.1 Responsible and participating roles (D1, option A)

| Activity | Responsible | Participating |
|---|---|---|
| `capture-installation-context` | `bootstrap-operator` | `system-owner` |
| `configure-administrator` | `bootstrap-operator` | `security-owner` |
| `configure-identity` | `security-owner` | `bootstrap-operator` |
| `configure-system` | `bootstrap-operator` | — |
| `activate-process-baseline` | `bootstrap-operator` | `system-owner` |
| `verify-installation` | `security-owner` | `bootstrap-operator` |

Role definitions (PR-2, PR-3): `bootstrap-operator` performs and coordinates the installation steps. `security-owner` is responsible for identity configuration and for the installation verification. Neither role approves a decision point, accepts a product, or approves tailoring. Those functions belong to `system-owner`. Promoting both roles into the binding catalogue changes [roles.md](../process/roles.md) and [activities.md](../process/activities.md); the implementation revision updates both in the same change.

### 6.2 Decision points (CF-5, CF-11, TA-5, D5, D6, E3)

All three decision points use the following common configuration. The rule is set to E3, the rejection semantics are `veto` (explicit), and the overlap is stated (no default, per the decision-points rule on overlap).

| Decision point | Electorate (seats) | Rule | Opening authority | Finalization authority | Cancellation authority | Opener may also be finalizer | Overlap disclosed in DecisionRecord | Extra requirement |
|---|---|---|---|---|---|---|---|---|
| `installation-ready` | `system-owner` | `all` | `system-owner` | `system-owner` | `system-owner` | Yes | Yes | Prerequisites per §6.3 |
| `configuration-approved` | `system-owner` | `all` | `system-owner` | `system-owner` | `system-owner` | Yes | Yes | Tailoring seat: `system-owner` (TA-5) |
| `project-configuration-approved` | `system-owner` | `all` | `system-owner` | `system-owner` | `system-owner` | Yes | Yes | Tailoring seat: `system-owner` (TA-5) |

Rules that apply to each row:

- The electorate is a single seat. Under `all`, a vacant seat at opening fails the viability test. The seat must be held by a human principal. A service or agent principal cannot hold it (PR-4). This satisfies CF-14, which requires that a human can always satisfy the configuration decision point, including its voting rule and independence constraints.
- The seat has an effective `approve` vote only from a valid human assignment. A configuration with changed tailoring is finalized as `approved` only if this seat has an effective `approve` vote (TA-5).
- Rejection semantics are `veto`: an effective `reject` vote blocks approval. No override authority is defined in v1.0.
- Abstention under `all` prevents approval (decision-points rule on abstention). The profile does not add an abstention rule.

### 6.3 Prerequisites of `installation-ready` (D2)

Each prerequisite is the **current** revision and must satisfy the following, evaluated through the basic condition "Product state" (CR-2):

- `verified` at minimum, for all six.
- `accepted` for the five products marked "Separate acceptance: Yes" in §7.

`operational-approval` is never a prerequisite. The `installation-verification-report` does not replace any of the five products (decision-points rule).

## 7. Evidence, independence, and acceptance per product (D3, E2, E4)

| Product | Required evidence types | Minimum review independence | Separate acceptance |
|---|---|---|---|
| `installation-context` | `review` | `second-opinion` | Yes |
| `administrator-account` | `verification` (non-secret evidence only) | n/a | Yes |
| `identity-configuration` | `review` and `verification` | `independent`, with the exception `identity-review` | Yes |
| `system-configuration` | `verification` | n/a | Yes |
| `process-baseline` | `verification` (profile validation, CF-6) | n/a | Yes |
| `installation-verification-report` | `verification` | n/a | No |

Rules that apply to this table:

- **Source rule.** The profile must declare, for each `review` requirement, the minimum independence classification and the finding severities to be closed (products.md, "Evidence for the verified state"). Blocker and Major must be closed or formally dispositioned. Minor and Nit are recorded.
- **Acceptance authority (E2).** `system-owner` is the acceptance authority for each product marked "Yes". Without this, none of them can reach `accepted` (products.md, "Acceptance record"). The acceptance criteria are the version of this profile, with the evidence listed in this table.
- **Exception `identity-review` (E4, PR-5).** The `IndependenceConstraint` names the two duties: the preparation of the identity configuration (`security-owner` or `bootstrap-operator`) and its review. The required separation is "different principals". The role that may approve an exception is `system-owner`. The exception applies only when no independent reviewer is available, and `system-owner` records that condition and its reason.
- **Classification under the exception.** A review counted under the exception is classified `self-review` or `second-opinion` according to the reviewer's actual relationship (decision-points, independence dimensions). It is never described as `independent`. The evidence requirement remains `review` with passed outcome (`products.md`: only a passed ReviewRecord satisfies a review requirement).
- **Expiry.** An exception record expires when an independent review of the same revision is recorded, or when the revision is superseded.
- **Verification.** The `verification` requirement of identity-configuration is not subject to the exception.

## 8. Release and namespace (D4, ID-1, ID-2, ID-8)

- **Namespace.** The profile uses the namespace `deesse.process-profiles`. Under ID-2 the namespace has exactly one owner, a person or organization. The namespace owner is recorded in the namespace registry, not in the profile: the profile names no person (CF-10 trust boundary). For Déesse-published definitions, the namespace owner is the Owner.
- **Release.** Only the namespace owner releases a version. A review can support a release but cannot release, accept, or merge it (`deesse.md`, point 8). Changes to the profile need the Owner's own review and acceptance (point 9).
- **M2 release (ID-8).** The profile names exactly one M2 release: namespace `deesse.process-metamodel`, the accepted content blob `08bdbe930c52a0992598de56c46b6735769ccceb71a96508a87c861d9734f800`. No range is allowed.

## 9. Syntax and identity (ID-1, ID-12)

- **Format.** YAML 1.2, UTF-8, block style only, no anchors, aliases, or tags.
- **Identifiers.** Match `^[a-z][a-z0-9-]{0,62}$`. Unique within the namespace and class (ID-2).
- **Versions.** `major.minor` strings (ID-5). A breaking change increases the major number.
- **References (ID-1).** A mapping `{namespace, id, version, digest}`. `digest` is the SHA-256 of the exact bytes of the referenced profile file as committed. This is a recommendation for the digest algorithm. It has to be confirmed in review, because the metamodel requires a digest (draft to proposed) but does not name an algorithm.
- **Conditions (CR-2).** Built from the basic conditions in the metamodel table (Product state, Evidence, Criterion, Activity completed, Earlier decision, Context attribute), combined with `all-of`, `any-of`, or `not`. Each condition is a mapping with exactly one operator key. v1.0 uses only the Product state and Activity completed conditions, for the preconditions in §11.

## 10. Revision identity

This file is committed as a proposal-only commit under `docs/governance/` (gate §3). Reviews bind to the path `docs/governance/issue-13-bootstrap-profile-proposal-v3.md`, its Git blob SHA, and the commit that adds it. Both are recorded in the review request on #13. The file does not contain its own commit hash.

## 11. Profile inventory

Every definition the implementation writes, with its fields:

- **Activities (six).** Fields: id, display name, responsible role, participating roles, preconditions (as conditions in §9), dependencies (as in [activities.md](../process/activities.md)), inputs, outputs, and completion criteria (as stated in the catalogue). Dependencies and preconditions are taken from activities.md without change. Example: `verify-installation` depends on the five preceding activities, and its precondition is the availability of their five outputs.
- **Products (six plus output).** Fields: id, type, required state for decision points, evidence requirements, independence, and acceptance flag, as in §6.3 and §7.
- **Decision points (three).** Fields: id, prerequisites or required products, electorate, rule, rejection semantics, opening, finalization and cancellation authorities, overlap statement, tailoring seat, and the outputs. See §6.2.
- **Roles (three).** `system-owner`, `bootstrap-operator`, `security-owner`. Definitions per §6.1.
- **Constraints (one).** `identity-review` per §7.
- **Lifecycles.** None added. The profile uses the standard product lifecycle (LC-2: it adds no states or transitions).

## 12. Out of scope

- Process validator and execution kernel (Issues #14, #15).
- Task generation, activity execution, and any runtime behavior.
- Secret handling, credential storage, and concrete people and accounts.
- Metamodel changes. A conflict found in review is recorded as a separate proposal.
- Issue #102 (vacant required tailoring seat viability). v1.0 has no tailoring, so #102 does not affect this profile version. It remains open.

## 13. Verification plan (implementation revision, after authorization)

Until Issue #14 exists, the checks below are manual inspection by a reviewer against this proposal. Each check is recorded with its result. None has been run.

- Every reference resolves, and each digest matches the referenced file.
- Every activity, product, role, and decision point in the profile appears in the catalogues in `docs/process/`.
- The `installation-ready` prerequisites equal the six products in [decision-points.md](../process/decision-points.md).
- Each decision point declares an opening, finalization, and cancellation authority, a rule, rejection semantics, and an overlap statement. Each declares the tailoring seat.
- Each `review` requirement declares minimum independence and finding severities. The `identity-review` exception declares its duties, separation, and exception approver.
- Each product with "Separate acceptance: Yes" names an acceptance authority.
- The human-readable view matches the YAML.
- Negative check: an example profile that omits a responsible role, a required product state, a release authority, or the tailoring seat is found invalid by the manual check, and the finding is recorded. This is a profile check, not the gate §9 check on an issue or PR.

## 14. Points for review

- Whether the D3 exception in §7 is a valid PR-5 `IndependenceConstraint`, with duties, separation, and exception approver named.
- Whether the decision-point table in §6.2 satisfies the decision-points rules on rule selection, rejection, opening, finalization, cancellation, and overlap.
- Whether the digest algorithm in §9 is acceptable.
- Whether §8 satisfies ID-2 and CF-10 without naming a person in the profile.
- Whether each citation in this file is correct. Each cited rule was checked against `master` at `c23e075`.
- The risk classification in §2.
