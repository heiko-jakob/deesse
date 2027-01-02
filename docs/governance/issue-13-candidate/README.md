# Process profile `bootstrap-minimal` 1.0

This profile describes how a Déesse system is installed and approved for regular operation: six activities, six products, three roles, and four decision points. One person can perform all of it alone.

The profile is **data**. It describes the process and does not perform it. No validator, process engine, or other program that uses it exists yet.

| File | Content |
|---|---|
| [profile.yaml](profile.yaml) | The profile and all its definitions. This file is binding. |
| `release.yaml` | The digest of the profile, and every change of its state. It says whether the profile is `active`. |
| `README.md` | This view for human readers. The tables were generated from `profile.yaml`. If they differ, `profile.yaml` applies. |

**Identity:** namespace `deesse.process-profiles`, identifier `bootstrap-minimal`, version `1.0`, digest `sha256:54191cefeef7751edada27da3a8835d8137150a0f08b36f646607eab715fd076`.

**Metamodel:** exactly one release, [process metamodel 1.0](https://github.com/heiko-jakob/deesse/blob/master/docs/process/releases/process-metamodel-1.0.md), digest `git-blob-sha256:820b35e8ea1114a433a9905ef4251cee4b2e2a303d0d395fd38b79233832d4b4`. Codes such as CF-15 in this text are rules of the [metamodel](https://github.com/heiko-jakob/deesse/blob/master/docs/process/metamodel.md).

## Who does what

| Role | Who can hold it | What it may decide |
|---|---|---|
| `system-owner` | Exactly one human | Hold the one seat in every decision point, and open, finalize, and cancel its evaluations. Accept products. Approve tailoring. Propose, activate, and withdraw configurations. Overrule the review outcome of a service or agent, with a recorded reason. Accept a review finding as it is, with a recorded reason. |
| `bootstrap-operator` | At least one human. Services and agents may hold it in addition. | Nothing |
| `security-owner` | At least one human. Services and agents may hold it in addition. | Nothing |

One human may hold all three roles. The records show it when one person does several things. Services and agents may work, verify, and review. They can never vote, finalize, accept a product, or approve tailoring, and this profile does not let them open an evaluation.

## Is a second reviewer available?

The configuration of the installation states the context attribute `second-reviewer`:

| Value | Meaning |
|---|---|
| `available` | Besides the person who installs, at least one other human, service, or agent can perform the reviews. |
| `none` | One human installs alone, and no other human, service, or agent can perform the reviews. |

A second account of the same human does not count. If the situation changes, `system-owner` approves a new configuration with the other value. They can do this alone.

## Activities

| Activity | Responsible | Participating | Depends on | Needs these products as `verified` | Output |
|---|---|---|---|---|---|
| `capture-installation-context` | `bootstrap-operator` | `system-owner` | None | None | `installation-context` |
| `configure-administrator` | `bootstrap-operator` | `security-owner` | `capture-installation-context` | `installation-context` | `administrator-account` |
| `configure-identity` | `security-owner` | `bootstrap-operator` | `capture-installation-context`, `configure-administrator` | `installation-context`, `administrator-account` | `identity-configuration` |
| `configure-system` | `bootstrap-operator` | None | `capture-installation-context`, `configure-administrator`, `configure-identity` | `installation-context`, `administrator-account`, `identity-configuration` | `system-configuration` |
| `activate-process-baseline` | `bootstrap-operator` | `system-owner` | `capture-installation-context`, `configure-administrator`, `configure-identity`, `configure-system` | `installation-context`, `administrator-account`, `identity-configuration`, `system-configuration` | `process-baseline` |
| `verify-installation` | `security-owner` | `bootstrap-operator` | `capture-installation-context`, `configure-administrator`, `configure-identity`, `configure-system`, `activate-process-baseline` | `installation-context`, `administrator-account`, `identity-configuration`, `system-configuration`, `process-baseline` | `installation-verification-report` |

## Products

| Product | Type | Evidence | Accepted by | Lifecycle |
|---|---|---|---|---|
| `installation-context` | `configuration` | review `context-review-second`, review `context-review-self` | `system-owner` | `operator-product` |
| `administrator-account` | `identity` | verification `administrator-verified` | `system-owner` | `operator-product` |
| `identity-configuration` | `security-configuration` | review `identity-review-second`, review `identity-review-self`, verification `identity-verified` | `system-owner` | `security-product` |
| `system-configuration` | `configuration` | verification `system-verified` | `system-owner` | `operator-product` |
| `process-baseline` | `process-baseline` | verification `baseline-verified` | `system-owner` | `operator-product` |
| `installation-verification-report` | `verification-evidence` | verification `report-verified` | No separate acceptance | `report-product` |

A product is `verified` when all its evidence that applies has passed for the exact revision.

Who may trigger each change of state:

| From | To | `operator-product` | `security-product` | `report-product` |
|---|---|---|---|---|
| `planned` | `in-progress` | `bootstrap-operator` | `security-owner` | `security-owner` |
| `in-progress` | `produced` | `bootstrap-operator` | `security-owner` | `security-owner` |
| `produced` | `verified` | `bootstrap-operator` | `security-owner` | `security-owner` |
| `verified` | `accepted` | `system-owner` | `system-owner` | Not possible |
| `accepted` | `baselined` | `system-owner` | `system-owner` | Not possible |
| `produced` | `superseded` | `bootstrap-operator` | `security-owner` | `security-owner` |
| `verified` | `superseded` | `bootstrap-operator` | `security-owner` | `security-owner` |
| `accepted` | `superseded` | `bootstrap-operator` | `security-owner` | Not possible |
| `baselined` | `superseded` | `system-owner` | `system-owner` | `system-owner` |
| `planned` | `withdrawn` | `system-owner` | `system-owner` | `system-owner` |
| `in-progress` | `withdrawn` | `system-owner` | `system-owner` | `system-owner` |
| `produced` | `withdrawn` | `system-owner` | `system-owner` | `system-owner` |
| `verified` | `withdrawn` | `system-owner` | `system-owner` | `system-owner` |
| `accepted` | `withdrawn` | `system-owner` | `system-owner` | Not possible |
| `baselined` | `withdrawn` | `system-owner` | `system-owner` | `system-owner` |
| `verified` | `baselined` | Not possible | Not possible | `system-owner` |

The guards of the [standard transitions](https://github.com/heiko-jakob/deesse/blob/master/docs/process/products.md#state-transitions) always apply.

## Reviews and verifications

| Review | Applies if | Minimum class | Criterion |
|---|---|---|---|
| `context-review-second` | `second-reviewer` has any other value | `second-opinion` | `context-reviewed` |
| `context-review-self` | One person installs alone (`second-reviewer` is `none`) | `self-review` | `context-reviewed` |
| `identity-review-second` | `second-reviewer` has any other value | `second-opinion` | `identity-reviewed` |
| `identity-review-self` | One person installs alone (`second-reviewer` is `none`) | `self-review` | `identity-reviewed` |

Exactly one review of each pair applies. Blocker and Major findings must be closed or formally accepted. A `second-opinion` or `self-review` is never described as independent. For `identity-configuration`, an `independent` review is recommended as a later step and is not required.

| Verification | Criterion |
|---|---|
| `administrator-verified` | `administrator-verified` |
| `identity-verified` | `identity-verified` |
| `system-verified` | `system-verified` |
| `baseline-verified` | `baseline-verified` |
| `report-verified` | `report-verified` |

## Criteria

If a statement has several parts, all of them must be met. They are combined like the members of `all-of` (CR-4). Evidence contains no secret values.

| Criterion | Applies to | Mode | Inputs | Statement |
|---|---|---|---|---|
| `target-identified` | `ActivityExecution` | `judgement` | Deployment and environment information | The deployment target can be identified. |
| `context-completed` | `ActivityExecution` | `judgement` | The output revision | The context identifies the target instance, deployment/environment characteristics, selected profile baseline, and required service dependencies sufficiently for subsequent configuration and verification. |
| `administrator-completed` | `ActivityExecution` | `judgement` | The output revision; Its evidence | The initial administrator account exists, can authenticate, has only the intended administrative authority, and any temporary credential has been replaced or securely handled. No default password is permitted. |
| `identity-completed` | `ActivityExecution` | `judgement` | The output revision; Its evidence | Required authentication and authorization settings are configured; the administrator can authenticate; permissions behave according to the approved configuration; and audit events are generated for relevant security actions. |
| `system-completed` | `ActivityExecution` | `judgement` | The output revision; Its evidence | Required system settings are present and syntactically valid; persistence and required services are configured; and the configuration is consistent with the selected installation context. |
| `baseline-completed` | `ActivityExecution` | `judgement` | The output revision; Its evidence | The selected profile is validated, its version and tailoring are recorded, and the resulting baseline is identifiable and available to the bootstrap project. |
| `report-completed` | `ActivityExecution` | `judgement` | The output revision; Its evidence | The report records the checks performed, their results, the product/baseline versions assessed, identified deviations, and references to supporting evidence. The report must clearly identify failed, incomplete, or not-performed checks; it must not represent an incomplete verification as successful. |
| `context-reviewed` | `ProductRevision` | `judgement` | The revision; The sources that it names | (a) The target instance, environment, profile version, and required services are identified. (b) Each statement names its source. (c) No secret value is included. |
| `identity-reviewed` | `ProductRevision` | `judgement` | The revision; The intended identity and authorization configuration | (a) Authentication and authorization match the intended configuration. (b) No account has more authority than intended. (c) Security actions are audited. (d) No default password and no secret value is included. |
| `administrator-verified` | `ProductRevision` | `rule` | Authentication result; Authority of the account; Status of the credentials | (a) The account can authenticate. (b) Its authority is exactly the intended one. (c) No default or temporary password is in use. |
| `identity-verified` | `ProductRevision` | `rule` | Authentication test; Permission checks; Audit events | (a) The administrator can authenticate. (b) Permitted actions succeed, and forbidden ones are refused. (c) The tested security actions create audit events. |
| `system-verified` | `ProductRevision` | `rule` | The configuration; Migration and persistence results; Service checks | (a) All required settings are present and valid. (b) Migrations and persistence work. (c) Required services can be reached. |
| `baseline-verified` | `ProductRevision` | `rule` | The revision; The effective configuration; The profile | (a) The named profile version and digest are those of the effective configuration. (b) The named configuration revision is the effective one. (c) Its tailoring is recorded, or the baseline states that there is none. |
| `report-verified` | `ProductRevision` | `rule` | The report; The records that it cites; The five assessed revisions | (a) Every check that the criterion checks-passed names has a result, or is marked as not performed. (b) The report names the exact revisions that it assessed, and they are current. (c) Each result matches the cited record. |
| `checks-passed` | `ProductRevision` | `rule` | The results in the report | (a) Technical: the database check has passed. (b) Technical: the migration check has passed. (c) Technical: the check of required services has passed. (d) Technical: the configuration check has passed. (e) Security: the authentication check has passed. (f) Security: the permission check has passed. (g) Security: the check of secret handling has passed. (h) Security: the audit event check has passed. (i) Process: the check of the profile and the baseline has passed. (j) Process: the check that required work and evidence are available has passed. |
| `product-acceptable` | `ProductRevision` | `judgement` | The revision; Its passed reviews and verifications | (a) The verified revision is suitable for this installation. (b) Its open findings and limitations are acceptable. |
| `configuration-valid` | `ProjectConfiguration` | `rule` | The new configuration revision; The profile that it resolves; Its predecessor, which is the configuration that is now effective in the same project, or the word none if there is none | (a) Every check of CF-6 passes. (b) CF-14 is satisfied. (c) The role assignments follow the profile that the revision resolves. (d) If the predecessor is none, the revision contains no tailoring records (CF-10, CF-11). |
| `risk-described` | `ProductRevision` | `judgement` | The review record; The identifier of the finding in it | (a) The review record and the finding in it are named. (b) The exact revision is named. (c) The reason for accepting the finding is stated. (d) The remaining risk is stated. |

## Decision points

| Decision point | Purpose | Subject | Condition |
|---|---|---|---|
| `installation-ready` | Decides whether the system may start regular operation. The decision record is the operational approval. | The current revisions of the six products. | All of: `accepted`: `installation-context`, `administrator-account`, `identity-configuration`, `system-configuration`, `process-baseline`. `verified`: `installation-context`, `administrator-account`, `identity-configuration`, `system-configuration`, `process-baseline`, `installation-verification-report`. Criterion `checks-passed` for `installation-verification-report` |
| `configuration-approved` | Approves a later configuration of the system project (CF-5). | The exact new configuration revision of the system project. | Criterion `configuration-valid` for the subject |
| `project-configuration-approved` | Approves the first configuration of another project (CF-11) or its recovery (CF-15). For a recovery, only the conditions that CF-15 states apply, and not the condition of this definition. | The exact first configuration revision of another project, or the exact successor in its recovery. | Criterion `configuration-valid` for the subject |
| `finding-accepted` | Accepts an open Blocker or Major review finding as it is. The decision record is the one that the disposition accepted-as-is needs. | The exact product revision that the finding concerns. | Criterion `risk-described` for the subject |

All four use the same rules. `system-owner` holds the one seat and opens, finalizes, and cancels evaluations. Every seat must approve, and a rejection blocks without an override. The same person may open, vote, and finalize, and the decision record says so. Votes are not delegated and do not carry over.

`system-owner` also proposes, activates, and withdraws configurations, approves tailoring, overrules reviews of services and agents, and accepts findings. For the first configuration or the recovery of another project, this is the `system-owner` of the system project. The person who installs the system approves the very first configuration (CF-10).

## Required, optional, and adaptable

Every definition is `mandatory`. This version has no `default` and no `optional` element. A project may only make rules stronger, at these points:

| Point | Applies to | Permitted change |
|---|---|---|
| `t1` | `ReviewDefinition` | Raise minimum-classification to a stronger class. |
| `t2` | `ProductDefinition` | Add an entry to required-evidence. |
| `t3` | `ActivityDefinition`, `DecisionPointDefinition` | Add a member to a precondition or condition whose outermost key is all-of. |
| `t4` | `LifecycleDefinition` | Add a guard to a transition. |

- A change takes effect only through a new configuration that `configuration-approved` approves. The first configuration contains none.
- Every reference must still resolve. Otherwise the configuration is invalid (CF-6).
- **Warning:** a stronger rule can make a second person necessary, for example an `independent` review. If that person is lost, `system-owner` approves a new configuration without this change. They can do that alone, because no tailoring point changes the conditions of `configuration-approved`.

## If nobody can approve any more

If the only `system-owner` is permanently unavailable, the person who administers the installation outside Déesse assigns a new one (CF-15). For another project, the `system-owner` of the system project approves the recovery. A recovery changes only role assignments and stays permanently visible.

## How to read `profile.yaml`

- The key `profile` describes the package. The key `definitions` contains the definitions, one list for each kind.
- A reference always has `namespace`, `id`, `version`, and `digest`. The digest is the SHA-256 value of the canonical JSON (RFC 8785) of the definition.
- A condition has exactly one key, such as `all-of`, `product-state`, or `criterion`.
- `requires: verified` means that the product satisfies the predicate `verified`. An `accepted` product does so too, if its evidence is still valid.

## How to change the profile

- A published version is never edited (ID-4). Every change is a new version in a new directory next to this one.
- A breaking change increases the major number (ID-5, ID-7).
- A claim that two versions are compatible needs a `CompatibilityDeclaration` in `release.yaml` of the newer version (ID-6).
- All digests are computed again from the bottom up: roles and criteria first, the profile last.
- Only the repository owner makes a version `active`, `deprecated`, or `retired`. No merge, label, or AI review does.
