# Issue #13 — Machine-readable `bootstrap-minimal` profile: solution proposal v10

**Work item:** [Issue #13](https://github.com/heiko-jakob/deesse/issues/13) — Create a versioned, machine-readable bootstrap process profile
**Revision:** v10 (this file). Supersedes [v9](https://github.com/heiko-jakob/deesse/blob/3439ccd767cf3b12807387e289ecd82f1e944a873d476419853b238efc28e29b/docs/governance/issue-13-bootstrap-profile-proposal-v9.md), which was never reviewed. Reviews of earlier versions do not apply to v10.
**Status:** `solution-proposed`. Not reviewed. Not authorized.
**Baseline:** `master` at commit `dd7febf713b9e7fdf9baf09e763414cf28a2e79383bab9187813d579e500bb3d`. All rules are cited from there.
**Author:** Claude Opus 5.6 (model family Anthropic), Developer capacity, operated by the Owner. Versions 1 to 8 were written by Claude Haiku 5.5 (same family).
**Risk:** High. The work decides roles, approval, acceptance, review requirements, and release, which are changes to governance authority ([gate](../../CONTRIBUTING/BOOTSTRAP-REVIEW-GATE.md), section 4).
**Reviews needed:** three counted AI reviews from three model families other than Anthropic, or the Owner's recorded review in place of missing ones ([Déesse development profile](../process/profiles/deesse.md), points 1 to 4).

## 1. What this proposal decides

It fixes the complete content of `bootstrap-minimal` version 1.0, so that the profile can be written without inventing process rules. It changes no file outside `docs/governance/`.

The Owner has decided:

| ID | Decision | Section |
|---|---|---|
| D1 | `bootstrap-operator` and `security-owner` are responsible for the six activities | 6, 10 |
| D1b | The same person may prepare and approve | 6, 11 |
| D2 | All six required products must be verified, and five of them also accepted | 11 |
| D3, B | Each product has its own evidence. `identity-configuration` needs a second-opinion review and no exception. An independent review is only recommended. | 8, 9 |
| D4 | Only the Owner releases versions of the profile | 14 |
| D5 | `system-owner` runs `installation-ready`, with one approval | 11 |
| D6 | Two decision points approve configurations, both held by `system-owner` | 11 |
| E1 | `system-owner` approves tailoring | 11, 12 |
| E2 | `system-owner` accepts the five products that need acceptance | 9 |
| E3 | One seat for each decision point. A rejection blocks. The person who opens an evaluation may also finalize it. | 11 |
| F | For someone who installs alone, with no agent and no other person, their own recorded review is enough. It is marked as not independent. | 7, 8 |
| P1 | The profile names process metamodel release 1.0 | 4 |
| P2 | `system-owner` may formally accept a serious review finding, with a recorded reason | 6, 8, 11 |
| G6 | A limited recovery is possible when nobody can approve a configuration any more. The metamodel contains the rule (CF-15). | 11, 13, 15 |

## 2. Metamodel release

The profile follows process metamodel release 1.0. The Owner [accepted](https://github.com/heiko-jakob/deesse/issues/103#issuecomment-8294251342) it on 2027-01-02, together with the M3 release that it names. The [release record](../process/releases/process-metamodel-1.0.md) lists its normative sections. Rules such as CF-15 in this proposal are rules of that release.

Where the metamodel already defines something, this proposal refers to it and does not define it again. This now applies to the three review classes, the effect of an overrule, and the recovery.

## 3. Files

| File | Content |
|---|---|
| `docs/process/profiles/bootstrap-minimal/1.0/profile.yaml` | The profile and its definitions. Immutable once `proposed` (LC-6). |
| `docs/process/profiles/bootstrap-minimal/1.0/release.yaml` | Release metadata: the profile digest and the append-only list of state changes (LC-4) |
| `docs/process/profiles/bootstrap-minimal/1.0/README.md` | The view for human readers, written by hand, with how to read and evolve the profile |
| `docs/process/namespaces.md` | For each namespace, its one owner (ID-2) and its release authority. It also lists `deesse.process-metamodel` and `deesse.meta-metamodel`, as their release records state them. |

The profile is declarative data. None of these files implements a validator, a process engine, or any runtime behavior.

## 4. Profile identity

| Field | Value |
|---|---|
| Namespace | `deesse.process-profiles`. Its owner is the repository owner, recorded in `docs/process/namespaces.md` and not in the profile. |
| Identifier and version | `bootstrap-minimal`, `1.0` (ID-5) |
| Type | Platform baseline (CO-1) |
| Applies to | The system project `system-bootstrap` (CF-10) |
| M2 release | Namespace `deesse.process-metamodel`, identifier `process-metamodel`, version `1.0`, digest `git-blob-sha256:820b35e8ea1114a433a9905ef4251cee4b2e2a303d0d395fd38b79233832d4b4` (the release record, ID-14) |
| M3 release | Not named in the profile. It follows from the M2 release record: `deesse.meta-metamodel`, `meta-metamodel`, version `1.0`. A configuration records both (CF-2). |
| Sources (XR-4) | No external standard. The catalogues in `activities.md`, `decision-points.md`, `products.md`, and `roles.md` in `docs/process/` at the baseline commit, each file with its blob, as source type `technical specification` (XR-1, XR-3) |

Every definition in the profile has the same namespace and its own version `1.0`. The profile contains no `CompatibilityDeclaration`, because no other version exists, and no `SourceMapping`.

## 5. Written syntax (ID-12)

### 5.1 Format and identity

- **Format.** YAML 1.2, core schema, UTF-8. No anchors, aliases, tags, or duplicate keys. Values are mappings, lists, strings, booleans, and whole numbers. There is no `null` and no decimal number. Versions are quoted strings.
- **Namespace.** One or more parts separated by dots. Each part matches `^[a-z][a-z0-9-]{0,62}$`.
- **Identifier.** Matches `^[a-z][a-z0-9-]{0,62}$`. It is unique within its namespace and class (ID-2).
- **Version.** Matches `^(0|[1-9][0-9]*)\.(0|[1-9][0-9]*)$` (ID-5).
- **Reference.** A mapping with exactly the keys `namespace`, `id`, `version`, and `digest` (ID-1). The key under which it stands gives the class. For example, `role:` always refers to a `RoleDefinition`. **Every reference between definitions has this form.** The tables in this proposal show only the identifier to stay readable.
- **Digest.** A string `<algorithm>:<64 lower-case hexadecimal digits>`.

| Algorithm | Used for | Computed over |
|---|---|---|
| `sha256` | Each definition and the profile | The UTF-8 bytes of its canonical JSON (RFC 8785) |
| `git-blob-sha256` | The M2 release | The Git blob of its release record (ID-14). The repository uses the SHA-256 object format. |

- **Succession.** A definition that replaces a different concept carries `supersedes` with a reference (ID-3). Version 1.0 has none. A `CompatibilityDeclaration` has the keys `from`, `to` (references), `result` (`compatible` or `incompatible`), `reason`, `principal`, and `authority` (ID-6).

### 5.2 No circular digests

A definition never contains its own digest. References point only to a lower layer, or from one activity to another that it depends on. The activity dependencies contain no cycle (section 10), so all digests can be computed from the bottom up.

| Layer | Definitions | Refers to |
|---|---|---|
| 1 | `RoleDefinition`, `Criterion` | Nothing |
| 2 | `LifecycleDefinition`, `ReviewDefinition`, `VerificationDefinition` | Layer 1 |
| 3 | `ProductDefinition` | Layers 1 and 2 |
| 4 | `ActivityDefinition`, `DecisionPointDefinition` | Layers 1 and 3, and activities to activities |
| 5 | `ProcessProfile` | All definitions, and the M2 release record |

The profile digest is computed over the `profile` mapping, which contains a reference with a digest to every definition. It is stored in `release.yaml`.

### 5.3 Conditions (CR-2)

A condition is a mapping with exactly one key. `all-of` and `any-of` take a list with at least one condition. `not` takes one condition. Results are combined as CR-3 to CR-5 state.

| Key | Fields | Basic condition in CR-2 |
|---|---|---|
| `product-state` | `product` (reference), `requires` (`produced`, `verified`, `accepted`, or `baselined`) | Product state |
| `evidence` | `review-definition` or `verification-definition` (reference), `of` | Evidence |
| `criterion` | `criterion` (reference), `of` | Criterion |
| `activity-completed` | `activity` (reference) | Activity completed |
| `earlier-decision` | `decision-point` (reference), `outcome` (an outcome from LC-12) | Earlier decision |
| `context-attribute` | `attribute` (identifier), `equals` (string) | Context attribute |

- **`requires`** names a predicate of the [eligibility table](../process/products.md#product-states-and-eligibility), not a literal state. For example, `requires: verified` is satisfied by a `verified`, `accepted`, or `baselined` revision whose evidence is still valid. Only the current revision counts.
- **`of`** names the exact subject. It is either the word `subject`, for the subject of the record that is being evaluated, or a mapping with the key `product`, for the current revision of that product.

An evaluation records what CR-6 requires: the condition version, the exact inputs, each partial result, the principal for each judgement, and the time. The version of a condition is the version of the definition that contains it.

### 5.4 Keys of generated records (ID-10, ID-11, ID-13)

| Record | Written form | Example |
|---|---|---|
| Activity execution | `<project>:<activity>:v<version>:<occurrence>` | `system-bootstrap:configure-identity:v1.0:1` |
| Task | `<activity execution>:<task key>` | `system-bootstrap:configure-identity:v1.0:1:perform` |
| Product instance | `<project>:<product>:<occurrence>` | `system-bootstrap:identity-configuration:1` |

Nothing in version 1.0 is repeatable, so the occurrence is always `1` (ID-11). A record that succeeds another one has the key of its predecessor, followed by `~` and its position in the chain, starting with `~2` (ID-13). The root README shows the shorter example `system-bootstrap:configure-identity:v1`. It is updated with the profile.

### 5.5 Example

The digests are placeholders. Everything else is as it would be written.

```yaml
id: identity-review-self
version: "1.0"
applicability:
  context-attribute:
    attribute: second-reviewer
    equals: none
minimum-classification: self-review
severities-to-close: [blocker, major]
criteria:
  - namespace: deesse.process-profiles
    id: identity-reviewed
    version: "1.0"
    digest: "sha256:0000000000000000000000000000000000000000000000000000000000000000"
```

## 6. Roles

| Role | Who can hold it | Responsibility and authority |
|---|---|---|
| `system-owner` | Exactly one human | Accountable for the system. Holds the one seat and is the opening, finalization, and cancellation authority in every decision point (section 11). Accepts products (section 9). Approves tailoring (TA-5). Proposes, withdraws, and activates configurations (section 13). Is the role that may overrule the review outcome of a service or agent with a recorded reason (PR-4). Is the risk-accepting authority for review findings (section 8). |
| `bootstrap-operator` | At least one human. Services and agents may hold it in addition. | Responsible for `capture-installation-context`, `configure-administrator`, `configure-system`, and `activate-process-baseline`. Approves and accepts nothing. |
| `security-owner` | At least one human. Services and agents may hold it in addition. | Responsible for `configure-identity` and `verify-installation`. Approves and accepts nothing. |

- **Several roles.** One human may hold all three roles. The profile contains no `IndependenceConstraint`. The same person may prepare, verify, accept, and approve (D1b). The records show this, because each one names the principal and the role assignment (PR-3).
- **Exactly one `system-owner`.** With two assignees, a rule for choosing the voter would be needed ([designating voters](../process/decision-points.md#opening-a-cycle-and-designating-voters)). Version 1.0 declares no such rule, so that configuration is invalid because a required rule is missing (CF-6). If the only `system-owner` is permanently lost, a recovery assigns a new one (CF-15).
- **Services and agents.** The profile permits them to perform work, verification, and review (PR-4). It does not permit them to open an evaluation. They can never vote, finalize, accept a product, or approve tailoring.

## 7. Context attribute `second-reviewer`

The configuration contains the context attribute `second-reviewer` (CF-1, CF-2). The profile's description defines its meaning and its two values:

| Value | Meaning |
|---|---|
| `available` | Besides the person who installs, at least one other human, service, or agent can perform the reviews in section 8. |
| `none` | One human installs alone, and no other human, service, or agent can perform these reviews. |

- A second account of the same human is not a second reviewer, because it is the same principal (PR-1).
- The installer states the value in the first configuration (CF-10). Later, `system-owner` states it in the revision they propose.
- The configuration contains an applicability determination for each of the four review definitions, with this value as input and the reason (TA-6).
- If the attribute is missing, applicability is `not-determined` and the configuration is invalid (CF-6).
- If the situation changes, for example because an agent fails for good, `system-owner` approves a new configuration with the other value. They can do this alone. This is a new determination and not tailoring (TA-6). The decision record states which earlier reviews still count (CF-8).

A determination belongs to the configuration, which exists before any review. That is why this is a context attribute and not a judgement recorded during the installation: an M1b element must not refer to an M0 record (LV-5).

## 8. Reviews and verifications

### 8.1 Review classes

The profile uses the classes `independent`, `second-opinion`, and `self-review` exactly as the metamodel [defines](../process/decision-points.md#independence-dimensions-and-aggregation) them, including their order. A review satisfies a minimum if its class is the same or stronger. An agent of the person who prepared a revision gives a `second-opinion`.

A `second-opinion` or `self-review` result is never described as independently reviewed.

### 8.2 Review definitions

| Review definition | Applies if | Minimum class | Criterion |
|---|---|---|---|
| `context-review-second` | `not` (`second-reviewer` equals `none`) | `second-opinion` | `context-reviewed` |
| `context-review-self` | `second-reviewer` equals `none` | `self-review` | `context-reviewed` |
| `identity-review-second` | `not` (`second-reviewer` equals `none`) | `second-opinion` | `identity-reviewed` |
| `identity-review-self` | `second-reviewer` equals `none` | `self-review` | `identity-reviewed` |

- **One of each pair applies.** The two conditions are opposites, so in a valid configuration exactly one definition of each pair applies. Each condition stands in the definition it belongs to (CR-7). A value other than the two in section 7 leads to the stricter definition.
- **Non-independent review.** The profile states explicitly that a review that is not independent is enough for these two products, as [products.md](../process/products.md#evidence-for-the-verified-state) requires.
- **Role.** These reviews require no role. The review record says so and names the reviewer as a principal (PR-1, PR-3).
- **Findings.** Blocker and Major findings must be closed or formally dispositioned. Minor and Nit findings are recorded.
- **Accepting a finding.** A Blocker or Major finding can be `accepted-as-is` only through the decision point `finding-accepted` (section 11). This provides the decision record that [Findings and outcomes](../process/decision-points.md#findings-and-outcomes) requires. The finding is then no longer open. A new review record with the outcome `passed` follows. If a service or agent still does not give that outcome, `system-owner` can overrule it.
- **Overruling.** `system-owner` can overrule the outcome of a service or agent, with the effects that [Overruling a review outcome](../process/decision-points.md#overruling-a-review-outcome) defines. A record that counts as passed satisfies the requirement if it meets the minimum class. No new review is needed. A correct finding cannot be set aside in this way. It is corrected or accepted.
- **Recommendation.** For `identity-configuration`, an `independent` review is recommended as a later step. It is not required.

### 8.3 Verification definitions

There are five: `administrator-verified`, `identity-verified`, `system-verified`, `baseline-verified`, and `report-verified`. Each uses the criterion with the same name. `installation-context` has none, because it is reviewed and not verified.

### 8.4 Criteria (CR-1)

Every criterion is version `1.0`. For a statement with several parts, the record gives a result for each part (CR-6). Evidence contains no secret values.

| Criterion | Class | Mode | Inputs | Statement |
|---|---|---|---|---|
| `target-identified` | `ActivityExecution` | `judgement` | Deployment and environment information | The deployment target can be identified. |
| `context-completed` | `ActivityExecution` | `judgement` | The output revision | Completion criteria of `capture-installation-context` |
| `administrator-completed` | `ActivityExecution` | `judgement` | The output revision and its evidence | Completion criteria of `configure-administrator` |
| `identity-completed` | `ActivityExecution` | `judgement` | The output revision and its evidence | Completion criteria of `configure-identity` |
| `system-completed` | `ActivityExecution` | `judgement` | The output revision and its evidence | Completion criteria of `configure-system` |
| `baseline-completed` | `ActivityExecution` | `judgement` | The output revision and its evidence | Completion criteria of `activate-process-baseline` |
| `report-completed` | `ActivityExecution` | `judgement` | The output revision and its evidence | Completion criteria of `verify-installation` |
| `context-reviewed` | `ProductRevision` | `judgement` | The revision and the sources it names | (a) The target instance, environment, profile version, and required services are identified. (b) Each statement names its source. (c) No secret value is included. |
| `identity-reviewed` | `ProductRevision` | `judgement` | The revision and the intended configuration | (a) Authentication and authorization match the intended configuration. (b) No account has more authority than intended. (c) Security actions are audited. (d) No default password and no secret value is included. |
| `administrator-verified` | `ProductRevision` | `rule` | Authentication result, account authority, credential status | (a) The account can authenticate. (b) Its authority is exactly the intended one. (c) No default or temporary password is in use. |
| `identity-verified` | `ProductRevision` | `rule` | Authentication test, permission checks, audit events | (a) The administrator can authenticate. (b) Permitted actions succeed and forbidden ones are refused. (c) The tested security actions create audit events. |
| `system-verified` | `ProductRevision` | `rule` | Configuration, migration and persistence results, service checks | (a) All required settings are present and valid. (b) Migrations and persistence work. (c) Required services can be reached. |
| `baseline-verified` | `ProductRevision` | `rule` | The revision, the effective configuration, the profile | (a) The named profile version and digest are those of the effective configuration. (b) The named configuration revision is the effective one. (c) Its tailoring is recorded, or the baseline states that there is none. |
| `report-verified` | `ProductRevision` | `rule` | The report, the records it cites, the five assessed revisions | (a) Every check listed for `verify-installation` has a result, or is marked as not performed. (b) The report names the exact revisions it assessed, and they are current. (c) Each result matches the cited record. |
| `checks-passed` | `ProductRevision` | `rule` | The results in the report | Every technical, security, and process check listed for `verify-installation` has passed. A failed check gives `not-met`. A missing or not performed check gives `not-determined`. |
| `product-acceptable` | `ProductRevision` | `judgement` | The revision and its passed reviews and verifications | The verified revision is suitable for this installation, and its open findings and limitations are acceptable. |
| `configuration-valid` | `ProjectConfiguration` | `rule` | The new configuration revision, the profile, the effective configuration | (a) Every check of CF-6 passes. (b) CF-14 is satisfied. (c) The role assignments follow the profile that the revision resolves. (d) If the revision has no predecessor, it contains no tailoring records (CF-10, CF-11). |
| `risk-described` | `ProductRevision` | `judgement` | The review record and the finding | The finding, the exact revision, the reason for accepting it, and the remaining risk are stated. |

The statements of the six completion criteria are copied word for word from the field "Completion criteria" in the [activity catalogue](../process/activities.md#bootstrap-activity-catalogue) at the baseline.

A report that correctly records a failed check satisfies `report-verified` and not `checks-passed`. Such a report can be evaluated but cannot support an approval, as [decision-points.md](../process/decision-points.md#prerequisites) states.

## 9. Products

| Product | Required evidence | Separate acceptance | Lifecycle |
|---|---|---|---|
| `installation-context` | Review: `context-review-second`, `context-review-self` | Yes | `operator-product` |
| `administrator-account` | Verification: `administrator-verified` | Yes | `operator-product` |
| `identity-configuration` | Review: `identity-review-second`, `identity-review-self`. Verification: `identity-verified`. | Yes | `security-product` |
| `system-configuration` | Verification: `system-verified` | Yes | `operator-product` |
| `process-baseline` | Verification: `baseline-verified` | Yes | `operator-product` |
| `installation-verification-report` | Verification: `report-verified` | No | `report-product` |

- **What counts.** The configuration resolves the profile and contains the determinations. Together they declare the required evidence for each product: every listed definition that applies. A definition that does not apply requires nothing. Because one of each review pair always applies, the set is never empty. All required evidence must pass for the exact revision.
- **Acceptance.** Where it is required, the authority is `system-owner` and the criterion is `product-acceptable`. Someone who prepared the product may accept it (D1b).
- **Type and content.** Each definition takes its type and required content from the [product table](../process/products.md#example-product-types).
- **`operational-approval`** is not a product definition. It is the decision record of `installation-ready` with the outcome `approved` or `rejected`, and it is never a prerequisite.

**Lifecycles.** The standard transitions in [products.md](../process/products.md#state-transitions) apply with their guards. They name no role, and LC-3 makes a configuration invalid if a transition has none. The three lifecycle definitions therefore name the roles. **R** is `bootstrap-operator` in `operator-product`, and `security-owner` in the other two.

| Transition | `operator-product`, `security-product` | `report-product` |
|---|---|---|
| `planned` to `in-progress`, `in-progress` to `produced`, `produced` to `verified` | R | R |
| `verified` to `accepted` | `system-owner` | Left out |
| `verified` to `baselined` | Left out | `system-owner` |
| `accepted` to `baselined` | `system-owner` | Left out |
| `produced` or `verified` to `superseded` | R | R |
| `accepted` to `superseded` | R | Left out |
| `baselined` to `superseded` | `system-owner` | `system-owner` |
| `planned`, `in-progress`, `produced`, `verified`, or `baselined` to `withdrawn` | `system-owner` | `system-owner` |
| `accepted` to `withdrawn` | `system-owner` | Left out |

LC-2 permits leaving out transitions. R also records the creation of a first or reworked revision.

## 10. Activities

The identifiers, purposes, inputs, outputs, completion criteria, and dependencies come from the [activity catalogue](../process/activities.md#bootstrap-activity-catalogue). The catalogue assigns no roles. **The roles are new and are decision D1.** The catalogue asks for input products that are "available". This profile makes that precise: they satisfy `verified`.

| Activity | Responsible | Participating | Depends on | Products required by the precondition | Output |
|---|---|---|---|---|---|
| `capture-installation-context` | `bootstrap-operator` | `system-owner` | None | None | `installation-context` |
| `configure-administrator` | `bootstrap-operator` | `security-owner` | `capture-installation-context` | `installation-context` | `administrator-account` |
| `configure-identity` | `security-owner` | `bootstrap-operator` | The two above | `installation-context`, `administrator-account` | `identity-configuration` |
| `configure-system` | `bootstrap-operator` | None | The three above | `installation-context`, `administrator-account`, `identity-configuration` | `system-configuration` |
| `activate-process-baseline` | `bootstrap-operator` | `system-owner` | The four above | `installation-context`, `administrator-account`, `identity-configuration`, `system-configuration` | `process-baseline` |
| `verify-installation` | `security-owner` | `bootstrap-operator` | The five above | The five outputs above | `installation-verification-report` |

- **Precondition.** For `capture-installation-context`, it is the criterion `target-identified`. For every other activity, it is `all-of` with `activity-completed` for each activity it depends on, and `product-state` with `requires: verified` for each listed product.
- **Completion.** The completion condition is the criterion for that activity in section 8.4. In both conditions, `of` is `subject`, the activity execution.
- **Applicability.** The activities have no applicability condition. They apply to every `system-bootstrap` project.
- **Tasks.** Each activity declares the task key `perform`. Further tasks may be added with their own keys.
- **Transitions.** The responsible role triggers the transitions of executions and tasks (LC-8).

## 11. Decision points

| Decision point | Subject | Conditions |
|---|---|---|
| `installation-ready` | The current revisions of the six products | `all-of`: `product-state` with `requires: accepted` for the five products that need acceptance, `product-state` with `requires: verified` for all six, and `checks-passed` for `installation-verification-report` |
| `configuration-approved` (CF-5) | The exact new configuration revision of the system project | `configuration-valid` of the subject |
| `project-configuration-approved` (CF-11) | The exact first configuration revision of another project, or the exact successor in a recovery of another project (CF-15) | For a first configuration: `configuration-valid` of the subject. For a recovery: only the conditions that CF-15 states. The profile adds none. |
| `finding-accepted` | The exact product revision that the finding concerns | `risk-described` of the subject |

`installation-ready` asks for `accepted` and for `verified`, because only the `verified` predicate also requires that the evidence is still valid. Both are satisfied by the same accepted revision. The required product states for DP-1 are `accepted` for the five products and `verified` for the report.

`finding-accepted` is needed because a decision record always concludes the evaluation of a decision point (metamodel, section 5). Without it, the decision record that a formally accepted finding needs could not exist.

All four use the same configuration:

| Setting | Value |
|---|---|
| Role seats | One: `system-owner` of the system project |
| Approval rule | `all` |
| Rejection | `veto`, with no override authority |
| Designated voter | The one eligible assignee |
| Distinct principals across seats | Not required. There is only one seat. |
| Opening, finalization, and cancellation authority | `system-owner` for each. Finalization and cancellation are the same role. |
| Opener may be the voter | Yes |
| Opener may be the finalizer | Yes |
| Finalizer may be the voter | Yes |
| Delegation and carry-over of votes | Not used |

- Each decision record discloses every overlap that occurred.
- The evaluation can be finalized as `approved` only if the condition is `met` and the vote is `approve`. If `checks-passed` is `not-met`, `system-owner` can reject. If a product is missing or anything is `not-determined`, nothing is approved or rejected ([evaluation outcomes](../process/decision-points.md#evaluation-outcomes)).
- Every evaluation pins the effective configuration of the system project (CF-4, CF-5, CF-11).
- **Tailoring.** The role that approves tailoring is `system-owner`. It holds the seat in `configuration-approved`, and its effective `approve` vote is always needed (TA-5).
- Later configurations of another project are approved under that project's own profile (CF-5).

## 12. Obligations and tailoring

**Required and optional.** Every definition in the profile is `mandatory` (CO-2). Version 1.0 has no `default` and no `optional` element. No definition can be excluded, replaced, or weakened (TA-2).

**Supported tailoring points.** Only changes that strengthen an element are possible (CO-3, CO-6):

| Point | Permitted change |
|---|---|
| T1, review definitions | Raise the minimum class, for example to `independent` |
| T2, product definitions | Add required evidence |
| T3, conditions | Add a member to an `all-of` condition |
| T4, lifecycles | Add a guard |
| T5, roles | Add an `IndependenceConstraint` |

- Tailoring takes effect only through a new configuration that `configuration-approved` approves. The first configuration contains none (CF-10).
- Every reference must resolve after tailoring. Otherwise the configuration is invalid and cannot become effective (CF-6). A reference is therefore never broken silently.
- T1 and T5 can make a second person necessary. If that person is lost, the recovery has to assign another suitable person. The README of the profile warns about this.

## 13. Configuration authority

The metamodel leaves these to the profile (section 6, project configuration revisions):

| Transition | Who |
|---|---|
| New to `proposed` | `system-owner`, the installer for the first configuration, or the recovering person in a recovery (CF-15) |
| `proposed` to `effective` | `system-owner`, through finalization, the installer for the first configuration (CF-10, CF-13), or the recovering person in a recovery (CF-15) |
| `proposed` to `withdrawn` | `system-owner` |

For the first configuration of another project, and for its recovery, the role is `system-owner` of the system project.

## 14. Release

- The release authority for the namespace is its owner (D4). This settles the decision that metamodel section 12.1 moved to this issue.
- `draft` to `proposed`: the content is fixed, and `release.yaml` records the profile digest.
- `proposed` to `active`: the review that the namespace owner requires has passed. The required review is the one that the [Déesse development profile](../process/profiles/deesse.md) sets for High risk, for the exact commit that contains the profile. This is a choice of this proposal.
- Only the Owner records the change to `active`, `deprecated`, or `retired`. No merge, label, or AI review does.
- One event in `release.yaml` covers the profile and all definitions it contains, and lists them.
- A change to the published profile is always a new version in a new directory (ID-4). ID-7 decides whether the major number increases.

## 15. One person installs the system

P is the only human. Each row was checked for a second person and for a dead end.

| Step | P alone, no agent (`second-reviewer: none`) | P with an agent (`available`) |
|---|---|---|
| 1. First configuration | P, as the installer, assigns all three roles to P, states the attribute, and approves the revision. It contains no tailoring. The installation record changes from `unconfigured` to `configured` in the same atomic step (CF-10, CF-12, CF-13). No constraint exists that the assignments could break. | Same |
| 2. `capture-installation-context` | P prepares the product and records a review of class `self-review`. `context-review-self` is satisfied, and the product becomes `verified`. | The agent reviews. `context-review-second` is satisfied. |
| 3. `configure-administrator` | P configures and verifies. | Same |
| 4. `configure-identity` | P configures, verifies, and records a review of class `self-review`. | P configures and verifies, and the agent reviews. |
| 5. `configure-system` | P configures and verifies. | Same |
| 6. `activate-process-baseline` | P records the baseline and verifies it. | Same |
| 7. `verify-installation` | P performs the checks, writes the report, and verifies it. | Same |
| 8. Acceptance | P, as `system-owner`, accepts the five products. | Same |
| 9. `installation-ready` | P opens, votes, and finalizes. The record discloses the overlaps. | Same |

**No step needs a second person.** In the left column, the two reviews are visibly marked as self-reviews.

**When something goes wrong:**

| Situation | Way out for P alone |
|---|---|
| The agent fails for good | New configuration with `second-reviewer: none` (section 7) |
| The agent reports a Blocker or Major finding | Correct it in a new revision, or accept it through `finding-accepted`. Then repeat the review. |
| The agent's finding is wrong | Overrule the outcome with the reason why the finding is incorrect or does not apply. The review then counts as passed. |
| The agent keeps refusing after a finding was accepted | Overrule the outcome. The accepted finding is no longer open. |
| P and the only agent both prepared the product | A new revision that only one of them prepares, reviewed by the other |
| A verification fails | New revision and new verification |
| A check in the report fails | Correct the cause, repeat the verification, and evaluate `installation-ready` again |
| `installation-ready` is rejected | Correct the cause and open a new evaluation. The earlier record is kept. |
| P is permanently unavailable | The person who administers the installation outside Déesse assigns a new `system-owner` in a recovery (CF-15). The new `system-owner` then reassigns the other roles of P in a normal new configuration. Work and records stay valid. |
| Another project has lost its approver | `system-owner` of the system project approves the recovery in `project-configuration-approved`. If P is gone too, the system project is recovered first. |

## 16. Known limits

- **L1 — The statement `second-reviewer: none` is not checked by anyone else.** The person who benefits from it makes it. It is recorded with their name and a reason.
- **L2 — A claim that an approver is permanently unavailable cannot be checked.** This is a limit of CF-15, which the Owner accepted with release 1.0. The recovery is permanently visible and changes only role assignments.

## 17. Other files to update with the profile

| File | Change |
|---|---|
| [activities.md](../process/activities.md) | Role allocation, and the statements that no roles are assigned |
| [roles.md](../process/roles.md) | `bootstrap-operator` and `security-owner` become binding for this profile |
| [products.md](../process/products.md) | "Gaps for the bootstrap products" |
| [decision-points.md](../process/decision-points.md) | The statements that states and authorities for `installation-ready` are not yet defined |
| [docs/process/README.md](../process/README.md) | Links to the profile and to `namespaces.md` |
| Root [README.md](../../README.md) | The example profile becomes a link. The stable keys follow section 5.4. |

`metamodel.md`, `m3.md`, and the release record are not changed. In `activities.md`, `products.md`, `decision-points.md`, and `docs/process/README.md`, only sections outside the release change. Release 1.0 stays fixed by its digests in any case.

**Out of scope:** the validator ([Issue #14](https://github.com/heiko-jakob/deesse/issues/14)), the process kernel ([Issue #15](https://github.com/heiko-jakob/deesse/issues/15)), runtime behavior, the file format of project configurations, real people and accounts, and secrets.

## 18. Verification of the implementation

These checks are planned. None has been run on a profile, because none exists. Until the validator from Issue #14 is available, they are done by hand or with a one-time script whose output is recorded.

| No. | Check | Acceptance criterion of Issue #13 |
|---|---|---|
| 1 | The file follows section 5. Every reference has four keys, resolves, and has the right digest. | Every referenced element exists |
| 2 | References follow the layers in 5.2, and activity dependencies contain no cycle. | Dependencies are consistent |
| 3 | The profile names its version and exactly one M2 release. | Own and metamodel version |
| 4 | Every activity, role, and product exists in the catalogues. Every product transition has a role. | Lifecycle transitions are consistent |
| 5 | Every definition has an obligation, and the tailoring points are documented. | Required and optional elements, tailoring points |
| 6 | Every table in sections 6 to 13 matches the YAML and the README view. | Human-readable view |
| 7 | The walk-through in section 15 is repeated against the YAML for `none` and for `available`. | Bootstrap scenario end to end |
| 8 | The two recovery cases in section 15 are walked through against the YAML. | Bootstrap scenario end to end |
| 9 | Negative examples are found invalid: a missing `second-reviewer`, two `system-owner` assignees, a missing responsible role, a wrong digest, and a report with a failed check that is offered for approval. | Tailoring does not silently invalidate references |
| 10 | The README states that the profile is data and that no validator or engine exists. | Data is distinguished from functionality |

## 19. Findings on v8 and where they are resolved

| Finding | Resolution |
|---|---|
| ChatGPT F-01, Mistral F2, Muse F-06: wrong file path | Section 20 |
| ChatGPT F-02: literal product states | `requires` uses the eligibility predicates (5.3) |
| ChatGPT F-03, Muse F-03, Mistral F4: bare identifiers, element versions, circular digests | Full references everywhere (5.1), layers (5.2), `of` (5.3) |
| ChatGPT F-04, Muse F-02, Mistral F3: incomplete criterion for the missing reviewer | The criterion is removed. A context attribute decides (7). All criteria have their CR-1 fields (8.4). |
| ChatGPT F-05, Muse F-04: metamodel version and digest label | Release 1.0 with the digest of its release record (4). The label is `git-blob-sha256` (5.1). |
| ChatGPT F-06: a second account is not a second principal | Section 7 |
| ChatGPT F-07, Muse F-01, Mistral F1, Grok F1: where the condition stands, and both branches required | In the review definitions (8.2). Only those that apply count (9). |
| ChatGPT F-08, Mistral F5: roles attributed to the catalogue, dependencies not encoded | Section 10 |
| ChatGPT F-09, Muse F-05: review criteria not defined | Section 8.4 |
| ChatGPT F-10: first configuration | Section 15, step 1 |
| Muse F-06: CF-6 cited for two assignees and for profile validation, duplicate precondition | Sections 6, 8.4, and 10 |
| Muse F-07: checks for both branches | Section 18, checks 7 and 9 |
| Mistral F6: role of a reviewer | Section 8.2 |
| Mistral F7: namespace record | Section 3 |

Found while writing v9 and not raised by a review: the missing roles for product transitions (9) and configurations (13), the decision point for accepted findings (11), the check that a report with failures cannot support approval (8.4), the profile digest (5.2), and the level of the applicability decision (7).

**Changes from v9 to v10:** metamodel 1.0 with its digest (2, 4), P2 decided (6, 8, 11), review classes and overruling taken from the metamodel (8), the recovery (6, 11, 13, 15), and two limits removed because the metamodel now settles them (16).

## 20. Revision identity

Reviews bind to the path `docs/governance/issue-13-bootstrap-profile-proposal-v10.md`, together with the Git blob and commit named in the review request on Issue #13. The file cannot contain its own hash ([gate](../../CONTRIBUTING/BOOTSTRAP-REVIEW-GATE.md), section 3).
