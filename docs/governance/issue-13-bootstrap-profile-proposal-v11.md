# Issue #13 — Machine-readable `bootstrap-minimal` profile: solution proposal v11

**Work item:** [Issue #13](https://github.com/heiko-jakob/deesse/issues/13) — Create a versioned, machine-readable bootstrap process profile
**Revision:** v11 (this file). Supersedes [v10](https://github.com/heiko-jakob/deesse/blob/50e5392858bb25f63c58fe0af614a2be8e54eddfa0752db8fef98f140f3d33d9/docs/governance/issue-13-bootstrap-profile-proposal-v10.md). Section 19 answers the reviews of v10. Reviews of earlier versions do not apply to v11.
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
| D3, B | Each product has its own evidence. `identity-configuration` needs a second-opinion review and no exception. An independent review is only recommended. Decision F, made later, limits this to installations in which another person, service, or agent is available. | 8, 9 |
| D4 | Only the Owner releases versions of the profile | 14 |
| D5 | `system-owner` runs `installation-ready`, with one approval | 11 |
| D6 | Two decision points approve configurations, both held by `system-owner` | 11 |
| E1 | `system-owner` approves tailoring | 11, 12 |
| E2 | `system-owner` accepts the five products that need acceptance | 9 |
| E3 | One seat for each decision point. A rejection blocks. The person who opens an evaluation may also finalize it. | 11 |
| F | For someone who installs alone, with no agent and no other person, their own recorded review is enough, also for `identity-configuration`. It is marked as not independent. This is the only case in which D3 does not ask for a second opinion. | 7, 8 |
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
| Sources (XR-4) | No external standard. Four catalogues of this repository, listed below. |

The profile lists each source with these values (XR-1, XR-3). The owner is the repository owner, the source type is `technical specification`, the edition is the baseline commit, and the date of reading is 2027-01-02.

| Source in `docs/process/` | Used for | Digest |
|---|---|---|
| `activities.md` | Activities | `git-blob-sha256:8a06db7ed495d348893defd684fb547f947e5200e9b2c5e675f19e4161cca810` |
| `decision-points.md` | `installation-ready` | `git-blob-sha256:4126ba581d5bea6d091d7253de29117bf56e4e9386b1dfe280a0ebb070d95743` |
| `products.md` | Product types | `git-blob-sha256:c28be8d532fb69726a23853f256f6e1b123a9f3321d4ac67f24769722a805a11` |
| `roles.md` | Role identifiers | `git-blob-sha256:b673fa4fa6ca164b57bb189b78ff4392e0c04640431685831d76513d360bf3a5` |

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
| `git-blob-sha256` | The M2 release and the sources | The Git blob of the release record (ID-14) or of the source file. The repository uses the SHA-256 object format. |

- **Succession.** A definition that replaces a different concept carries `supersedes` with a reference (ID-3). Version 1.0 has none. A `CompatibilityDeclaration` has the keys `from`, `to` (references), `result` (`compatible` or `incompatible`), `reason`, `principal`, and `authority` (ID-6).

### 5.2 No circular digests

A definition never contains its own digest. References point only to a lower layer, or from one activity to another that it depends on. The activity dependencies contain no cycle (section 10), so all digests can be computed from the bottom up.

| Layer | Definitions | Refers to |
|---|---|---|
| 1 | `RoleDefinition`, `Criterion` | Nothing |
| 2 | `LifecycleDefinition`, `ReviewDefinition`, `VerificationDefinition`, `IndependenceConstraint` | Layer 1 |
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
- **`of`** names the exact subject. Only `evidence` and `criterion` have this field. It is either the word `subject`, for the subject of the record that is being evaluated, or a mapping with the key `product`, for the current revision of that product.

An evaluation records what CR-6 requires: the condition version, the exact inputs, each partial result, the principal for each judgement, and the time. The version of a condition is the version of the definition that contains it.

### 5.4 Keys of generated records (ID-10, ID-11, ID-13)

| Record | Written form | Example |
|---|---|---|
| Activity execution | `<project>:<activity>:v<version>:<occurrence>` | `system-bootstrap:configure-identity:v1.0:1` |
| Task | `<activity execution>:<task key>` | `system-bootstrap:configure-identity:v1.0:1:perform` |
| Product instance | `<project>:<product>:<occurrence>` | `system-bootstrap:identity-configuration:1` |

Nothing in version 1.0 is repeatable, so the occurrence is always `1` (ID-11). A record that succeeds another one has the key of its predecessor, followed by `~` and its position in the chain, starting with `~2` (ID-13). The root README shows the shorter example `system-bootstrap:configure-identity:v1`. It is updated with the profile.

### 5.5 Structure of the files

`profile.yaml` has exactly two keys: `profile`, and `definitions`. `definitions` has one key for each kind in the table below, with a list of definitions. `state` has the same values as `requires` in 5.3. An unknown key is an error. A key marked `?` is optional and is left out if it has no value. Every other key is required. "List" means at least one entry. "Reference" has the form in 5.1, and "condition" the form in 5.3.

**Every definition** has `namespace`, `id`, `version`, `name` (string), `description` (string), and `supersedes?` (reference), and in addition:

| Kind and key in `definitions` | Keys |
|---|---|
| `RoleDefinition`, `roles` | `responsibilities` (list of strings), `authority?` (list of strings), `held-by` (list of `human`, `service`, `agent`), `minimum-humans` (number), `maximum-assignees?` (number) |
| `Criterion`, `criteria` | `class` (name of an M2 class), `mode` (`rule` or `judgement`), `inputs` (list of strings), `statement` (list of strings, one for each part) |
| `LifecycleDefinition`, `lifecycles` | `class` (name of an M2 class), `creation-recorded-by` (role reference), `transitions` (list of `from`, `to`, `triggered-by` (role reference), `guard?` (condition)). The standard guards always apply. `guard` only adds one. |
| `ReviewDefinition`, `reviews` | `applicability?` (condition), `minimum-classification` (`independent`, `second-opinion`, or `self-review`), `severities-to-close` (list of `blocker`, `major`, `minor`, `nit`), `criteria` (list of references) |
| `VerificationDefinition`, `verifications` | `applicability?` (condition), `criteria` (list of references) |
| `IndependenceConstraint`, `independence-constraints?` | `duties` (two strings), `separation` (`different-principals`, `different-accountable-persons`, or `different-organizations`), `exception-role?` (role reference). Version 1.0 contains none. The form exists for tailoring point T5. |
| `ProductDefinition`, `products` | `type` (string), `required-content` (list of strings), `lifecycle` (reference), `required-evidence` (list of mappings with the one key `review` or `verification` and a reference), `acceptance` (mapping with `required` (boolean) and, only if it is `true`, `authority` (role reference) and `criteria` (list of references)) |
| `ActivityDefinition`, `activities` | `applicability?` (condition), `responsible-role` (reference), `participating-roles?` (list of references), `depends-on?` (list of activity references), `inputs` (list of strings), `requires?` (list of `product` (reference) and `state`), `produces` (list of product references), `precondition` (condition), `completion` (condition), `tasks` (list of `key` and `description`), `repeatable` (boolean) |
| `DecisionPointDefinition`, `decision-points` | `subject` (`class` and `description`), `required-products?` (list of `product` (reference) and `state`), `required-evidence?` (as for products), `condition` (condition), `role-seats` (list of role references), `voting-rule` (`all`, `any`, or `quorum`), `quorum-count?` (number, only for `quorum`), `rejection` (`mode`: `veto` or `no-veto`, `override-authority?`: role reference), `designated-voter` (`only-assignee`), `distinct-principals` (boolean), `opening-authority`, `finalization-authority`, `cancellation-authority` (role references), `overlaps` (`opener-may-vote`, `opener-may-finalize`, `finalizer-may-vote`: booleans), `delegation` (boolean), `vote-carry-over` (boolean), `used-for-recovery` (boolean) |

**`profile`** has the keys that every definition has, and in addition:

| Key | Value |
|---|---|
| `type` | `platform-baseline` |
| `applies-to` | `system-bootstrap` |
| `m2-release` | Reference |
| `sources` | List of `owner`, `source-type`, `id` (path), `edition`, `read-on`, `digest` |
| `context-attributes` | List of `id`, `description`, and `values` (list of `value` and `meaning`) |
| `authorities` | `tailoring` (TA-5), `overrule` (PR-4), `risk-acceptance`, and `configuration-withdrawal`: one role reference each |
| `service-and-agent-permissions` | List of `work`, `verification`, `review`, `open-evaluation` (PR-4). Version 1.0 lists the first three. |
| `configuration-decision-points` | `own-project` (CF-5) and `other-projects` (CF-11): one reference each |
| `includes` | List of `kind` (an M2 class), `definition` (reference), and `obligation` (`mandatory`, `default`, or `optional`) |
| `tailoring-points` | List of `id`, `kind` (list of M2 classes), and `permitted-change` (string) |

`release.yaml` has the keys `namespace`, `id`, `version`, `digest` (of the profile), and `events`. Each event has `from?`, `to`, `elements` (list of references, including the profile), `principal`, `authority`, `time` (UTC, ISO 8601), and `reason` (LC-4).

### 5.6 Examples

One example for each kind that version 1.0 uses. To keep them short, `<digest>` stands for a full digest, and some lists show only their first entries. Everything else is as it would be written.

```yaml
profile:
  namespace: deesse.process-profiles
  id: bootstrap-minimal
  version: "1.0"
  name: Minimal bootstrap
  description: Installs and approves the first Déesse system.
  type: platform-baseline
  applies-to: system-bootstrap
  m2-release: {namespace: deesse.process-metamodel, id: process-metamodel, version: "1.0", digest: "git-blob-sha256:820b35e8ea1114a433a9905ef4251cee4b2e2a303d0d395fd38b79233832d4b4"}
  sources:
    - {owner: Heiko Jakob, source-type: technical specification, id: docs/process/roles.md, edition: dd7febf713b9e7fdf9baf09e763414cf28a2e79383bab9187813d579e500bb3d, read-on: "2027-01-02", digest: "git-blob-sha256:b673fa4fa6ca164b57bb189b78ff4392e0c04640431685831d76513d360bf3a5"}
  context-attributes:
    - id: second-reviewer
      description: Whether someone other than the installer can perform the reviews.
      values:
        - {value: available, meaning: At least one other principal can review.}
        - {value: none, meaning: One human installs alone.}
  authorities:
    tailoring: {namespace: deesse.process-profiles, id: system-owner, version: "1.0", digest: <digest>}
    overrule: {namespace: deesse.process-profiles, id: system-owner, version: "1.0", digest: <digest>}
    risk-acceptance: {namespace: deesse.process-profiles, id: system-owner, version: "1.0", digest: <digest>}
    configuration-withdrawal: {namespace: deesse.process-profiles, id: system-owner, version: "1.0", digest: <digest>}
  service-and-agent-permissions: [work, verification, review]
  configuration-decision-points:
    own-project: {namespace: deesse.process-profiles, id: configuration-approved, version: "1.0", digest: <digest>}
    other-projects: {namespace: deesse.process-profiles, id: project-configuration-approved, version: "1.0", digest: <digest>}
  includes:
    - kind: RoleDefinition
      definition: {namespace: deesse.process-profiles, id: system-owner, version: "1.0", digest: <digest>}
      obligation: mandatory
  tailoring-points:
    - {id: T1, kind: [ReviewDefinition], permitted-change: Raise the minimum class.}
definitions:
  roles:
    - namespace: deesse.process-profiles
      id: system-owner
      version: "1.0"
      name: System owner
      description: Accountable for the system.
      responsibilities: [Decide whether the system may operate.]
      authority: [Approve configurations., Accept products.]
      held-by: [human]
      minimum-humans: 1
      maximum-assignees: 1
  criteria:
    - namespace: deesse.process-profiles
      id: target-identified
      version: "1.0"
      name: Target identified
      description: Precondition of the first activity.
      class: ActivityExecution
      mode: judgement
      inputs: [Deployment and environment information]
      statement: [The deployment target can be identified.]
  lifecycles:
    - namespace: deesse.process-profiles
      id: report-product
      version: "1.0"
      name: Report lifecycle
      description: For a product without separate acceptance.
      class: ProductRevision
      creation-recorded-by: {namespace: deesse.process-profiles, id: security-owner, version: "1.0", digest: <digest>}
      transitions:
        - from: planned
          to: in-progress
          triggered-by: {namespace: deesse.process-profiles, id: security-owner, version: "1.0", digest: <digest>}
  reviews:
    - namespace: deesse.process-profiles
      id: identity-review-self
      version: "1.0"
      name: Self-review of the identity configuration
      description: For someone who installs alone.
      applicability:
        context-attribute: {attribute: second-reviewer, equals: none}
      minimum-classification: self-review
      severities-to-close: [blocker, major]
      criteria:
        - {namespace: deesse.process-profiles, id: identity-reviewed, version: "1.0", digest: <digest>}
  verifications:
    - namespace: deesse.process-profiles
      id: identity-verified
      version: "1.0"
      name: Verification of the identity configuration
      description: Tests of authentication, permissions, and audit events.
      criteria:
        - {namespace: deesse.process-profiles, id: identity-verified, version: "1.0", digest: <digest>}
  products:
    - namespace: deesse.process-profiles
      id: installation-context
      version: "1.0"
      name: Installation context
      description: The target installation and its environment.
      type: configuration
      required-content: [Installation context and deployment characteristics]
      lifecycle: {namespace: deesse.process-profiles, id: operator-product, version: "1.0", digest: <digest>}
      required-evidence:
        - review: {namespace: deesse.process-profiles, id: context-review-second, version: "1.0", digest: <digest>}
        - review: {namespace: deesse.process-profiles, id: context-review-self, version: "1.0", digest: <digest>}
      acceptance:
        required: true
        authority: {namespace: deesse.process-profiles, id: system-owner, version: "1.0", digest: <digest>}
        criteria:
          - {namespace: deesse.process-profiles, id: product-acceptable, version: "1.0", digest: <digest>}
  activities:
    - namespace: deesse.process-profiles
      id: capture-installation-context
      version: "1.0"
      name: Capture installation context
      description: Describe the target installation and its environment.
      responsible-role: {namespace: deesse.process-profiles, id: bootstrap-operator, version: "1.0", digest: <digest>}
      participating-roles:
        - {namespace: deesse.process-profiles, id: system-owner, version: "1.0", digest: <digest>}
      inputs: [Deployment and environment information]
      produces:
        - {namespace: deesse.process-profiles, id: installation-context, version: "1.0", digest: <digest>}
      precondition:
        criterion:
          criterion: {namespace: deesse.process-profiles, id: target-identified, version: "1.0", digest: <digest>}
          of: subject
      completion:
        criterion:
          criterion: {namespace: deesse.process-profiles, id: context-completed, version: "1.0", digest: <digest>}
          of: subject
      tasks:
        - {key: perform, description: Perform the activity.}
      repeatable: false
  decision-points:
    - namespace: deesse.process-profiles
      id: project-configuration-approved
      version: "1.0"
      name: Configuration of another project approved
      description: Approves a first configuration (CF-11) or a recovery (CF-15).
      subject: {class: ProjectConfiguration, description: The exact new configuration revision of another project.}
      condition:
        criterion:
          criterion: {namespace: deesse.process-profiles, id: configuration-valid, version: "1.0", digest: <digest>}
          of: subject
      role-seats:
        - {namespace: deesse.process-profiles, id: system-owner, version: "1.0", digest: <digest>}
      voting-rule: all
      rejection: {mode: veto}
      designated-voter: only-assignee
      distinct-principals: false
      opening-authority: {namespace: deesse.process-profiles, id: system-owner, version: "1.0", digest: <digest>}
      finalization-authority: {namespace: deesse.process-profiles, id: system-owner, version: "1.0", digest: <digest>}
      cancellation-authority: {namespace: deesse.process-profiles, id: system-owner, version: "1.0", digest: <digest>}
      overlaps: {opener-may-vote: true, opener-may-finalize: true, finalizer-may-vote: true}
      delegation: false
      vote-carry-over: false
      used-for-recovery: true
```

`used-for-recovery: true` means that the decision point also approves recoveries. In that case, the conditions of CF-15 apply instead of `condition`. Only the decision point for other projects has this value.

## 6. Roles

| Role | Who can hold it | Responsibility and authority |
|---|---|---|
| `system-owner` | Exactly one human | Accountable for the system. Holds the one seat and is the opening, finalization, and cancellation authority in every decision point (section 11). Accepts products (section 9). Approves tailoring (TA-5). Proposes, withdraws, and activates configurations (section 13). Is the role that may overrule the review outcome of a service or agent with a recorded reason (PR-4). Is the risk-accepting authority for review findings (section 8). |
| `bootstrap-operator` | At least one human. Services and agents may hold it in addition. | Responsible for `capture-installation-context`, `configure-administrator`, `configure-system`, and `activate-process-baseline`. Approves and accepts nothing. |
| `security-owner` | At least one human. Services and agents may hold it in addition. | Responsible for `configure-identity` and `verify-installation`. Approves and accepts nothing. |

- **Several roles.** One human may hold all three roles. The profile contains no `IndependenceConstraint`. The same person may prepare and approve (D1b). They may also verify and accept. D1b does not name these two, but someone who installs alone has to do all four, and no rule of the metamodel forbids it. The records show this, because each one names the principal and the role assignment (PR-3).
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
- If the situation changes, for example because an agent fails for good, `system-owner` approves a new configuration with the other value. They can do this alone. This is a new determination and not tailoring (TA-6). No rule for existing products changes except the minimum class of two reviews. The decision record therefore states for all earlier evidence, review, verification, and acceptance records whether they are still valid, with the reason (CF-8). One statement may cover all of them. Records that it does not cover are stale and have to be created again.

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
- **Changing between the two.** The two definitions of a pair have the same criterion. A valid review record made under one of them therefore also satisfies the other, if its class is the same as the minimum there or stronger. After a change to `none`, an earlier `second-opinion` still counts. After a change to `available`, an earlier `self-review` is not enough, and a second opinion is needed before the product satisfies `verified` again.
- **Non-independent review.** The profile states explicitly that a review that is not independent is enough for these two products, as [products.md](../process/products.md#evidence-for-the-verified-state) requires.
- **Role.** These reviews require no role. The review record says so and names the reviewer as a principal (PR-1, PR-3).
- **Findings.** Blocker and Major findings must be closed or formally dispositioned. Minor and Nit findings are recorded.
- **Accepting a finding.** A Blocker or Major finding can be `accepted-as-is` only through the decision point `finding-accepted` (section 11). This provides the decision record that [Findings and outcomes](../process/decision-points.md#findings-and-outcomes) requires. The finding is then no longer open. A new review record with the outcome `passed` follows. If a service or agent still does not give that outcome, `system-owner` can overrule it.
- **Overruling.** `system-owner` can overrule the outcome of a service or agent, with the effects that [Overruling a review outcome](../process/decision-points.md#overruling-a-review-outcome) defines. A record that counts as passed satisfies the requirement if it meets the minimum class. No new review is needed. A correct finding cannot be set aside in this way. It is corrected or accepted.
- **Recommendation.** For `identity-configuration`, an `independent` review is recommended as a later step. It is not required.

- **Declaration in the configuration.** The metamodel requires that the configuration (M1b) declares the minimum class and the severities for each required review. The configuration resolves exactly one profile release (CF-2), so it declares the values of the applicable review definition without repeating them. Only tailoring point T1 can change a value, and only to a stronger class. The tailoring record then states the new value, and that value applies. The severities cannot be changed. No other way to set or weaken these values exists.

### 8.3 Verification definitions

There are five: `administrator-verified`, `identity-verified`, `system-verified`, `baseline-verified`, and `report-verified`. Each uses the criterion with the same name. `installation-context` has none, because it is reviewed and not verified.

### 8.4 Criteria (CR-1)

Every criterion is version `1.0`. For a statement with several parts, the record gives a result for each part (CR-6). Evidence contains no secret values.

| Criterion | Class | Mode | Inputs | Statement |
|---|---|---|---|---|
| `target-identified` | `ActivityExecution` | `judgement` | Deployment and environment information | The deployment target can be identified. |
| `context-completed` | `ActivityExecution` | `judgement` | The output revision | The context identifies the target instance, deployment/environment characteristics, selected profile baseline, and required service dependencies sufficiently for subsequent configuration and verification. |
| `administrator-completed` | `ActivityExecution` | `judgement` | The output revision and its evidence | The initial administrator account exists, can authenticate, has only the intended administrative authority, and any temporary credential has been replaced or securely handled. No default password is permitted. |
| `identity-completed` | `ActivityExecution` | `judgement` | The output revision and its evidence | Required authentication and authorization settings are configured; the administrator can authenticate; permissions behave according to the approved configuration; and audit events are generated for relevant security actions. |
| `system-completed` | `ActivityExecution` | `judgement` | The output revision and its evidence | Required system settings are present and syntactically valid; persistence and required services are configured; and the configuration is consistent with the selected installation context. |
| `baseline-completed` | `ActivityExecution` | `judgement` | The output revision and its evidence | The selected profile is validated, its version and tailoring are recorded, and the resulting baseline is identifiable and available to the bootstrap project. |
| `report-completed` | `ActivityExecution` | `judgement` | The output revision and its evidence | The report records the checks performed, their results, the product/baseline versions assessed, identified deviations, and references to supporting evidence. The report must clearly identify failed, incomplete, or not-performed checks; it must not represent an incomplete verification as successful. |
| `context-reviewed` | `ProductRevision` | `judgement` | The revision and the sources it names | (a) The target instance, environment, profile version, and required services are identified. (b) Each statement names its source. (c) No secret value is included. |
| `identity-reviewed` | `ProductRevision` | `judgement` | The revision and the intended configuration | (a) Authentication and authorization match the intended configuration. (b) No account has more authority than intended. (c) Security actions are audited. (d) No default password and no secret value is included. |
| `administrator-verified` | `ProductRevision` | `rule` | Authentication result, account authority, credential status | (a) The account can authenticate. (b) Its authority is exactly the intended one. (c) No default or temporary password is in use. |
| `identity-verified` | `ProductRevision` | `rule` | Authentication test, permission checks, audit events | (a) The administrator can authenticate. (b) Permitted actions succeed and forbidden ones are refused. (c) The tested security actions create audit events. |
| `system-verified` | `ProductRevision` | `rule` | Configuration, migration and persistence results, service checks | (a) All required settings are present and valid. (b) Migrations and persistence work. (c) Required services can be reached. |
| `baseline-verified` | `ProductRevision` | `rule` | The revision, the effective configuration, the profile | (a) The named profile version and digest are those of the effective configuration. (b) The named configuration revision is the effective one. (c) Its tailoring is recorded, or the baseline states that there is none. |
| `report-verified` | `ProductRevision` | `rule` | The report, the records it cites, the five assessed revisions | (a) Every check listed for `verify-installation` has a result, or is marked as not performed. (b) The report names the exact revisions it assessed, and they are current. (c) Each result matches the cited record. |
| `checks-passed` | `ProductRevision` | `rule` | The results in the report | Every technical, security, and process check listed for `verify-installation` has passed. A failed check gives `not-met`. A missing or not performed check gives `not-determined`. |
| `product-acceptable` | `ProductRevision` | `judgement` | The revision and its passed reviews and verifications | The verified revision is suitable for this installation, and its open findings and limitations are acceptable. |
| `configuration-valid` | `ProjectConfiguration` | `rule` | The new configuration revision, the profile it resolves, and its predecessor: the configuration that is now effective in the same project, or the word `none` if it has none | (a) Every check of CF-6 passes. (b) CF-14 is satisfied. (c) The role assignments follow the profile that the revision resolves. (d) If the predecessor is `none`, it contains no tailoring records (CF-10, CF-11). |
| `risk-described` | `ProductRevision` | `judgement` | The review record, and the identifier of the finding in it | The review record and the finding in it, the exact revision, the reason for accepting it, and the remaining risk are stated. |

The statements of the six completion criteria are copied word for word, each as one part, from the field "Completion criteria" in the [activity catalogue](../process/activities.md#bootstrap-activity-catalogue) at the baseline.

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
- **Completion.** The completion condition is the criterion for that activity in section 8.4. Where a condition is a criterion, `of` is `subject`, the activity execution.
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
- T3 applies to conditions whose outermost key is `all-of`. A tailored version of an `IndependenceConstraint` (T5) has the form in section 5.5.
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
| The agent fails for good | New configuration with `second-reviewer: none` (section 7). Its decision record states that the existing records stay valid, with the reason. Products that are already verified or accepted stay so. Missing reviews are then self-reviews (decision F). |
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
| 1 | The files follow section 5, including the keys in 5.5. Every reference has four keys, resolves, and has the right digest. | Every referenced element exists |
| 2 | References follow the layers in 5.2, and activity dependencies contain no cycle. | Dependencies are consistent |
| 3 | The profile names its version and exactly one M2 release. | Own and metamodel version |
| 4 | `namespaces.md` exists and names one owner and the release authority for `deesse.process-profiles`, `deesse.process-metamodel`, and `deesse.meta-metamodel`, as their release records do. Every activity, role, and product exists in the catalogues. Every product transition has a role. | Lifecycle transitions are consistent |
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

### Findings on v10

Four counted reviews assessed v10: [Muse](https://github.com/heiko-jakob/deesse/issues/13#issuecomment-8294412411) and [Grok](https://github.com/heiko-jakob/deesse/issues/13#issuecomment-8294417151) (`REVIEW PASSED`), and [ChatGPT](https://github.com/heiko-jakob/deesse/issues/13#issuecomment-8294468438) and [Mistral](https://github.com/heiko-jakob/deesse/issues/13#issuecomment-8294475948) (`CHANGES REQUESTED`).

| Finding | Severity | Answer |
|---|---|---|
| ChatGPT F-01: D3 and F contradict each other | Major | The wording was unclear, and the rules were not. F is the later decision of the Owner and is an exception for someone who installs alone. Section 1 now says so in both rows. |
| ChatGPT F-02: the syntax does not define the structure of the definitions | Major | Correct. Section 5.5 defines every key, and 5.6 gives one example for each kind. |
| ChatGPT F-03: the configuration does not declare the minimum class and severities | Major | Correct. Section 8.2 states how they are declared and who can change them. |
| ChatGPT F-04: unclear input of `configuration-valid` | Major | Correct. The input is the predecessor in the same project, or `none` (8.4). |
| ChatGPT F-05: only reviews mentioned for CF-8 | Minor | Corrected in sections 7 and 15. |
| ChatGPT F-06, Mistral F2: completion criteria not written out | Minor, Nit | Corrected in section 8.4. |
| ChatGPT F-07: sources without digests | Minor | Corrected in section 4. |
| ChatGPT F-08: D1b cited too broadly | Minor | Corrected in section 6. |
| ChatGPT F-09: no check of the namespace file | Nit | Corrected in section 18, check 4. |
| Mistral F1: the commit follows a change outside `docs/governance/` that had no authorization on the issue | Major | Correct for the earlier commit `92e83332842291e2c67ba19baf972f857fb23934726810b220aa2be7b724cb22`, which updates the releases index. It is not part of this proposal. The Owner decides about it on Issue #103. |
| Mistral F3: `of` in conditions that do not have it | Nit | Corrected in sections 5.3 and 10. |
| Mistral F4: no form for `IndependenceConstraint` | Nit | Added in section 5.5. |
| Found by the author: whether a review still counts after `second-reviewer` changes | Major | Added in section 8.2. |
| Muse (Minor), Mistral F5 (Nit): `risk-described` has to name the finding | Minor | Corrected in section 8.4. |
| Muse: the `evidence` condition is not used | Nit | It stays, because ID-12 requires a form for every basic condition. |

## 20. Revision identity

Reviews bind to the path `docs/governance/issue-13-bootstrap-profile-proposal-v11.md`, together with the Git blob and commit named in the review request on Issue #13. The file cannot contain its own hash ([gate](../../CONTRIBUTING/BOOTSTRAP-REVIEW-GATE.md), section 3).
