# Issue #12: MOF-aligned revision of the process metamodel candidate (proposal v1)

- **Work item:** [Issue #12](https://github.com/heiko-jakob/deesse/issues/12)
- **Target of the proposed change:** `docs/process/metamodel.md` in [draft PR #52](https://github.com/heiko-jakob/deesse/pull/52), at commit `ca39de6dc204a25b7f5067d73b0d2bec636383e451e4614156b84d5761ed2fb8`
- **Proposal revision:** 1
- **Status:** Proposed. Preparation artifact only: not reviewed, not implementation, not implementation authorization, and not acceptance of the process metamodel.
- **Risk:** High (material architecture decision and governance semantics, Gate §4)
- **Direction:** On 2027-01-01 Heiko Jakob chose a MOF-style M3 foundation over JSON Schema and asked for PR #52 to be revised accordingly. That choice sets the direction of this proposal. It is not the review or the implementation authorization required by the [bootstrap review gate](../../CONTRIBUTING/BOOTSTRAP-REVIEW-GATE.md).

## 1. Purpose

Draft PR #52 describes four conceptual layers but does not relate them to the MOF levels used by Issue #83 and Issue #93. This proposal states how the candidate should be revised so that all three use one layering, and gives the replacement text for review. It also proposes a correction for the Major findings recorded against PR #52, because several of them concern the same sections.

`docs/process/metamodel.md` is not changed by this proposal.

## 2. Inputs and their status

| Input | Exact revision | Status | Use here |
|---|---|---|---|
| PR #52 candidate | commit `ca39de6d…` (full SHA above) | Draft, unaccepted. Three reviews: two "accept with non-blocking findings", one "request changes" with seven Major findings. | Baseline being revised |
| Issue #83 proposal v3 | commit `fc241daa3fd39a6e90cb38e18090c35feda06261e9e004e1ac725beb41e1f8d6`, blob `7631c3fdba1ccfdb22a424f6818a8600a9876923218dad68bd12d9aa56e71e86` | Not independently reviewed. Two second-opinion reviews disagree: one passed, one requested changes (`V3-MAJOR-1`, `V3-MAJOR-2`). | Source of the M3/M2/M1a/M1b/M0 layering and of `ReviewRecord` |
| Issue #93 proposal v7 | blob `8e6ca49a0f2767c48c064d8ece98713e0ece44a5d7a93019c0b4f1256e4a5f1e` | Independently reviewed (`REVIEW PASSED`) and [authorized](https://github.com/heiko-jakob/deesse/issues/93#issuecomment-8264303455). It keeps its architecture M2 and the shared M3 provisional. | Source of the meanings of `instantiates`, `conforms-to`, `specializes`, and `refines` |

Issue #93 v7 is not changed by this proposal. Issue #83 v3 remains the owner of product states, multi-approver rules, and `ReviewRecord` details. This proposal refers to them and does not restate them, so the unresolved `V3-MAJOR-1` (state transitions) and `V3-MAJOR-2` (votes within a role seat) are not settled or bypassed here.

## 3. Design decisions

### D1. Four levels, with M1 divided in two

The candidate adopts M3, M2, M1, and M0. M1 is divided into M1a (reusable definitions and profiles) and M1b (resolved project configuration), as in Issue #83 v3 §2.1. This is four levels, not five: M1a and M1b are both models that conform to the same M2.

### D2. MOF-aligned, without a claim of MOF compliance

The candidate uses the MOF concepts of class, property, multiplicity, generalization, and constraint to express M2. It does not claim compliance with the OMG MOF specification, and it does not require XMI, EMF, or any other tool. A compliance claim would need a pinned specification edition and a conformance assessment, neither of which exists. This preserves the technology independence stated in PR #52 §1.

### D3. Typing and definition reference are separate relationships

This is the main semantic point of the revision and needs particular reviewer attention.

An M0 activity execution has two different relationships that are easily confused:

- Its *kind* is the M2 class `ActivityExecution`, which fixes its attributes and constraints.
- The *definition it follows* is a specific M1a element, for example `configure-identity`.

If a single relationship expressed both, either M0 records would skip M1, or records with no reusable definition (such as an evidence record or a trace link) could not be typed at all. The revision therefore uses:

- **`typed-by`**: every M1 or M0 element has exactly one M2 class.
- **`instantiates`**: an M0 occurrence follows exactly one M1 definition revision. This matches the "level N to level N+1" rule in Issue #93 v7 §5. It applies only to the pairs listed in the replacement text.

`typed-by` is new terminology and is not defined in Issue #93 v7. If reviewers prefer one term, the two meanings must still be kept apart.

### D4. Profile types are not levels

The platform baseline, engineering project profile, and execution policy profile are three kinds of M1a profile. They compose within M1a and do not add levels. The names follow [Issue #22](https://github.com/heiko-jakob/deesse/issues/22), which proposes them and is itself not an accepted decision.

## 4. Proposed replacement text

Each subsection names the part of the candidate it replaces or extends. Text not mentioned is unchanged, apart from the consistency edits in §4.8.

### 4.1 Replace §3 "Conceptual layers" (keep §3.1)

> The metamodel uses four modelling levels aligned with the OMG Meta-Object Facility (MOF). The alignment is conceptual. It does not claim MOF compliance and does not prescribe a tool, schema language, or serialization format.
>
> | Level | Contents | Conforms to or is typed by |
> |---|---|---|
> | **M3: Meta-metamodel** | The modelling concepts used to define M2: class, property, multiplicity, generalization, constraint, identity, and version. M3 is described in its own terms, so no M4 is needed. | Itself |
> | **M2: Process metamodel** | The element kinds defined in this document, with their attributes, relationships, constraints, and lifecycle semantics. | One exact M3 release |
> | **M1a: Definitions and profiles** | Reusable, versioned process definitions and composed profile releases. | One exact M2 release |
> | **M1b: Project configuration** | One project's resolved profile, tailoring decisions, and role assignments, as an immutable configuration revision. | The same M2 release as the M1a profile release it resolves |
> | **M0: Execution and evidence** | Project records: activity executions, tasks, product instances, reviews, verifications, evidence, acceptances, and decisions. | Each record is typed by one M2 class and pins one M1b configuration revision |
>
> M1a and M1b are two parts of level M1, not separate levels. The levels describe modelling relationships. They do not describe importance, authority, risk, or a software deployment architecture.
>
> The M3 foundation is a proposed choice. Its exact specification edition and release identity remain open (see section 12).

### 4.2 Add §3.2 "Relationships between levels"

> | Relationship | From | To | Cardinality and meaning |
> |---|---|---|---|
> | `conforms-to` | A whole model revision | The metamodel revision that defines its language | Exactly one target. M1 conforms to M2, and M2 conforms to M3. It is not a claim about an external standard. |
> | `typed-by` | An M1 or M0 element | An M2 class | Exactly one. It determines which attributes and constraints apply. |
> | `instantiates` | An M0 occurrence | An M1 definition revision | Exactly one for the occurrence kinds listed in section 4.0. It is a structural link and does not assert that the occurrence is valid, complete, or accepted. |
> | `specializes` | An M2 class | An M2 class | At most one direct parent in the initial model. |
> | `refines` | A model revision | A model revision on the same level | Adds detail without weakening any mandatory constraint of the target. |
>
> M2 must not refer to individual M0 records. Every M0 record must be traceable to exact M1b, M1a, M2, and M3 revisions. A new release on any level must not change the meaning of existing records.

### 4.3 Add §4.0 "Element kinds and levels"

> Every element kind below is an M2 class. The second column states the level at which its elements exist.
>
> | M2 class | Elements exist at | M0 occurrence `instantiates` |
> |---|---|---|
> | `ProcessDefinition`, `ProcessProfile` | M1a | n/a |
> | `ActivityDefinition`, `RoleDefinition`, `ProductDefinition`, `ReviewDefinition`, `VerificationDefinition`, `DecisionPointDefinition` | M1a | n/a |
> | `ProjectConfiguration`, `RoleAssignment`, `TailoringRecord` | M1b | n/a |
> | `ActivityExecution` | M0 | One `ActivityDefinition` revision |
> | `ProductInstance` | M0 | One `ProductDefinition` revision |
> | `ReviewRecord` | M0 | One `ReviewDefinition` revision, where the profile defines one |
> | `VerificationRecord` | M0 | One `VerificationDefinition` revision |
> | `DecisionPointEvaluation` | M0 | One `DecisionPointDefinition` revision |
> | `Project`, `Task`, `EvidenceRecord`, `AcceptanceRecord`, `DecisionRecord` | M0 | None. They are typed by their M2 class and linked to their context. |
> | `TraceLink` | M1 or M0 | None |
>
> Activity, task, product, evidence, review, verification, acceptance, and decision are separate classes. None of them may stand in for another.

`ReviewDefinition` and `ReviewRecord` are defined in Issue #83. The candidate should name them and refer to that definition once it has been reviewed.

### 4.4 Add `ProjectConfiguration` to §4.3 "Project"

> A **project configuration** is the immutable M1b record of what a project has selected. It contains:
> - A stable identifier and configuration revision.
> - Exactly one resolved M1a profile release, with its M2 and M3 revisions.
> - The source profiles and composition result.
> - References to tailoring records and role assignments.
> - Status, effective date, and the revision it supersedes.
>
> A project has exactly one effective configuration at a time. A change creates a new revision, and earlier revisions remain resolvable. The configuration is different from a product baseline, which is an M0 record of a controlled set of product revisions.

Where the candidate says "resolved profile baseline" or "project profile baseline", use "project configuration".

### 4.5 Add `AcceptanceRecord` to §4.7 and `DecisionPointEvaluation` to §4.10

> An **acceptance record** captures the formal acceptance or rejection of one exact product revision. It identifies the revision, the criteria and their version, the supporting evidence, the principal and role assignment, the outcome, the rationale, and the time. It is not a verification record and not a decision-point approval. The role authorized to accept a product must come from the applicable process. This model does not assign one.

> A **decision-point evaluation** is one evaluation cycle of a decision-point definition for one project configuration. Each cycle produces at most one finalized decision record. Reopening a decision point creates a new evaluation linked to the previous one, and earlier records are not changed.
>
> A decision-point definition states required product definitions and their required states. The evaluation checks those requirements against product instances.

### 4.6 Changes to §5 "Candidate relationships and cardinalities"

Replace the corresponding rows, and add the last four:

> | Source | Relationship | Target | Candidate cardinality / constraint |
> |---|---|---|---|
> | Project | selects | Project configuration | Exactly one effective revision at a time. Earlier revisions remain traceable. |
> | Project configuration | resolves | Process profile release | Exactly one, which may itself be a composed release. |
> | Activity execution | instantiates | Activity definition revision | Exactly one. A definition revision may have any number of executions. |
> | Activity execution | contains | Tasks | Zero or more while planned, and at least one once started. Each task belongs to exactly one execution. |
> | Product instance | instantiates | Product definition revision | Exactly one. |
> | Product instance | has | Review, verification, evidence, and acceptance records | Zero or more. Each record identifies the exact product revision. |
> | Decision-point evaluation | instantiates | Decision-point definition revision | Exactly one. |
> | Decision record | concludes | Decision-point evaluation | Exactly one. An evaluation has at most one finalized decision record. |
> | Activity execution, task | performed under | Role assignment | Zero or more. The reference is to the assignment, not only to the role definition. |
> | Process profile (resolved) | includes | Element definitions | At least one. |

Add to §4.5 "Task":

> A task's identity must be derivable in a repeatable way from its project, its activity execution, and the activity definition revision, so that materializing the same plan again does not create duplicates. The identifier syntax remains open.

### 4.7 Replace the profile list in §8

> A profile has one of three proposed types, following Issue #22:
> - **Platform baseline:** mandatory controls for operating Déesse.
> - **Engineering project profile:** lifecycle, domain, and assurance requirements for the developed system.
> - **Execution policy profile:** constraints on agents, models, tools, and data handling.
>
> All three are M1a profiles that compose into one resolved profile release. They are not additional modelling levels. The engineering project profile and the execution policy profile must not weaken a mandatory constraint of the platform baseline. Precedence between those two, and the conflict-resolution rules, remain open (see section 12).

### 4.8 Consistency edits

- **§2:** add glossary entries for acceptance record, project configuration, decision-point evaluation, review record, and the five relationships in §3.2. State that *Principal* corresponds to *Actor* in `CONTRIBUTING.md`.
- **§6.2:** use "project configuration" in place of "project baseline".
- **§6.4:** describe product maturity only. Record verification outcomes on verification records. Refer to Issue #83 for the state vocabulary.
- **§11:** state the level of each element in the bootstrap example. Map `operational-approval` to the decision record that concludes the `installation-ready` evaluation. `docs/process/products.md` currently lists it as a product type, so record that difference as a follow-up and do not change `products.md` here.
- **§12:** close question 5 (task cardinality) and the first part of question 7 (acceptance is a separate record). Add the open questions in section 7 below.
- **New short section:** list the three process-model gaps recorded in Issue #12, without filling them.
- **Status banner:** unchanged. The document stays marked as proposed.

## 5. Disposition of the Major findings on PR #52

The identifiers are from the [review that requested changes](https://github.com/heiko-jakob/deesse/pull/52#issuecomment-8163741480). "Proposed" means that text exists here. It does not mean that the finding is closed, which requires re-review.

| Finding | Subject | Disposition |
|---|---|---|
| M-01 | No entity for the resolved baseline | Proposed in §4.4 |
| M-02 | Acceptance and review records used but undefined | Acceptance proposed in §4.5. Review depends on Issue #83. |
| M-03 | Decision-point instance undefined | Proposed in §§4.5 and 4.6 |
| M-04 | Executions and tasks not linked to role assignments | Proposed in §4.6 |
| M-05 | Three profile layers unsupported and underspecified | Partly proposed in §4.7. The layers are described in Issue #22, but as a proposal. Full precedence rules remain open. |
| M-06 | Task identity not repeatable | Proposed in §4.6 |
| M-07 | Bootstrap example differs from existing documents | Partly proposed in §4.8. The root `README.md` now states that "Approve operation" is a decision-point evaluation and not an activity, which settles one part. Project kind and protection attributes, and embedded versus referenced definitions, remain open. |

The Minor and Nit findings are outside this revision except where §4.8 addresses them. They remain open on PR #52.

## 6. Dependencies and sequence

1. Issue #83 must settle product states, review records, and approval rules. A later #83 revision that changes the M1a/M1b division would require a new revision of this proposal.
2. This exact revision needs a successful review by a qualified reviewer who is independent of Heiko Jakob.
3. Heiko Jakob must then record a separate implementation authorization for this exact revision.
4. Only then may `docs/process/metamodel.md` be changed on the PR #52 branch. The authorized scope would be that file, plus its index entry in `docs/process/README.md` if the description changes.

Merging any of these changes would not accept the process metamodel. The acceptance authority remains undefined.

## 7. Open questions for reviewers

1. Is the distinction between `typed-by` and `instantiates` (D3) correct, and should Issue #93 adopt the same terms?
2. Which MOF edition should M3 refer to, and is the EMOF subset sufficient?
3. Are role assignments correctly placed at M1b, given that they can be revoked while work is in progress? Each change would create a new configuration revision.
4. Should tailoring records be M1b elements, or M0 records of a decision that M1b refers to?
5. Is a product baseline an M0 class of its own, or a kind of product instance?

## 8. Verification

Checks for this proposal:

- The commit changes only this file under `docs/governance/` (Gate §3 scope test).
- The repository's offline link and anchor check passes.

Checks for a later implementation:

- Every element kind in `metamodel.md` appears in the §4.0 table with exactly one level, except `TraceLink`.
- No M2 definition refers to an individual M0 record.
- The terms "project baseline" and "resolved profile baseline" no longer occur with the old meaning.
- Every Major finding in section 5 is re-reviewed against the new revision.

These are document inspections. No executable model or validator exists.

## 9. Participation record

| Actor | Contribution capacity | Scope | Participation |
|---|---|---|---|
| Claude Opus 5.6 (Anthropic; operated by Heiko Jakob) | Developer | Draft this proposal. No process document, pull request, or issue was changed. | Actually performed 2027-01-01 |

The author is operated by the repository owner. A review by this or any other tool operated by Heiko Jakob is second-opinion evidence and does not meet the independent-review requirement.
