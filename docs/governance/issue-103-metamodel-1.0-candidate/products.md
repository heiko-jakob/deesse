# Products (Produkte)

A product is a result or artifact that must reach a defined state before it can be accepted or used as an input to a decision point. The states are defined under [Product states and eligibility](#product-states-and-eligibility). The examples below describe the intended process model; they do not imply that product management is implemented.

## Example Product Types

| ID | Type | Description | Example |
|----|------|-------------|---------|
| installation-context | configuration | Installation context and deployment characteristics | Bootstrap |
| administrator-account | identity | Initial administrator account and its non-secret verification evidence | Bootstrap |
| identity-configuration | security-configuration | Identity and permission configuration | Bootstrap |
| system-configuration | configuration | System parameters, persistence, and required service configuration | Bootstrap |
| process-baseline | process-baseline | Versioned and activated process profile baseline | Bootstrap |
| installation-verification-report | verification-evidence | Results of technical, security, and process-readiness checks against the five configuration/baseline prerequisite products | Bootstrap |
| requirement | requirement | Stakeholder or system requirement | Regular project |
| architecture | architecture | Architecture description | Regular project |

## Bootstrap decision-record semantics

`operational-approval` is an output of the `installation-ready` decision point, not one of its prerequisite products. It records an actual approved or rejected decision made by the `system-owner` role. It should identify the decision outcome, rationale, the five configuration/baseline products and verification report assessed, and the process baseline/version considered.

If evidence is missing, stale, incomplete, or not verifiable, the decision point remains pending/not evaluable; that condition is not an approval or rejection and must not be represented as an `operational-approval` decision. After remediation, a new actual decision produces a new record linked to prior decisions. Historical records are retained rather than overwritten.

The six required input products are individually required. The `installation-verification-report` is additional verification evidence and does not subsume or replace the installation context, administrator account, identity configuration, system configuration, or process baseline.

Domain-specific artifacts (source code, schematics, CAD models, Gerber, BOM, simulation results, etc.) are represented as products or evidence according to the multi-domain mapping in the README.

## Product instances and revisions

These rules are part of the process metamodel. [Metamodel releases](releases/README.md) states which release is accepted. They describe no implemented behavior. **MUST** and **MUST NOT** state what a conforming model has to satisfy.

The levels M1b, M2, and M0 are explained in [Modelling levels](README.md#modelling-levels).

A `ProductInstance` is the project-scoped identity/lineage for one product obligation. It has one or more `ProductRevision` records. Lifecycle state applies to one specific ProductRevision, never to the lineage.

Creating a revision is an event on the ProductInstance. It is not a state transition of an existing revision:

| Creation event | Initial state of the new revision | Effect on existing revisions |
|---|---|---|
| Initial creation: the obligation is scheduled | `planned` | None exist |
| Rework: a change to a `produced`, `verified`, `accepted`, or `baselined` revision is needed | `in-progress` | None. Every existing revision keeps its state. |

A rework event MUST record the actor, time, reason, and source revision. At most one revision of a ProductInstance may be `planned` or `in-progress` at a time. If rework is caused by a defect, the defect MUST be recorded against the source revision and the validity of that revision's evidence MUST be reassessed ([evidence rules](#evidence-for-the-verified-state)).

A revision's content and identifier MUST be immutable once it is `produced`. Immutability applies to content, not to lifecycle metadata, which may advance only through [state transitions](#state-transitions).

## Product states and eligibility

The canonical M2 state vocabulary is:

- `planned`: a revision is scheduled; production has not started.
- `in-progress`: work on the revision is active.
- `produced`: the producer has submitted a specific immutable revision for assessment.
- `verified`: all M1b-declared required review and verification evidence for that exact revision has passed and is recorded.
- `accepted`: a separately required, authorized product acceptance has been recorded for that exact revision.
- `baselined`: the exact revision has been included in a controlled product baseline.
- `superseded`: the revision has been replaced by a later revision; it remains retained and traceable.
- `withdrawn`: the revision has been cancelled or declared non-applicable through an authorized, recorded decision; it remains retained and traceable.

`rejected` is not a ProductRevision state. A rejection is recorded by the record that judged the revision: a ReviewRecord (`changes-requested` or `rejected`), a VerificationRecord (`failed`), an AcceptanceRecord (`refused`), or a DecisionRecord (`rejected`).

Eligibility MUST be evaluated with these predicates and not with an assumed ordering of states:

| A prerequisite requires | It is satisfied by the current revision if its state is |
|---|---|
| `produced` | `produced`, `verified`, `accepted`, or `baselined` |
| `verified` | `verified`, `accepted`, or `baselined`, with evidence that is still valid for the evaluated baseline |
| `accepted` | `accepted`, or `baselined` with an AcceptanceRecord with outcome `accepted` for that exact revision |
| `baselined` | `baselined` |

Only the **current revision** ([replacement rules](#current-revision-and-replacement)) can satisfy a prerequisite.

## State transitions

Only the transitions below are permitted. An unlisted transition is invalid. Every transition MUST record the actor and authority, time, revision, source and target state, and guard evidence.

| From | To | Guard and required record |
|---|---|---|
| `planned` | `in-progress` | Work is authorized to start under the pinned M1b configuration. |
| `in-progress` | `produced` | The producer submits an immutable revision with required provenance and declared assessment scope. |
| `produced` | `verified` | Every evidence requirement declared under [evidence rules](#evidence-for-the-verified-state) is met for this exact revision. |
| `verified` | `accepted` | M1b requires separate acceptance, and an authorized AcceptanceRecord with outcome `accepted` exists for this exact revision. |
| `verified` | `baselined` | M1b explicitly declares that separate acceptance is not required, and controlled baseline inclusion is recorded. |
| `accepted` | `baselined` | Controlled baseline inclusion of this exact revision is recorded. |
| `produced`, `verified`, `accepted` | `superseded` | A replacement event ([replacement rules](#current-revision-and-replacement)) takes effect. |
| `baselined` | `superseded` | A replacement event takes effect together with a recorded baseline change that names the successor. |
| `planned`, `in-progress`, `produced`, `verified`, `accepted` | `withdrawn` | An authorized tailoring/change decision records cancellation or non-applicability and the rationale. |
| `baselined` | `withdrawn` | An authorized baseline-change decision removes the revision from the baseline and records the rationale. |

`superseded` and `withdrawn` are terminal. There is no transition back to `in-progress`, because rework creates a new revision ([Creation of revisions](#product-instances-and-revisions)). A `planned` or `in-progress` revision cannot be superseded, because [Creation of revisions](#product-instances-and-revisions) permits no later revision while it is open. It is completed or withdrawn.

## Current revision and replacement

Each ProductInstance has at most one **current revision**, recorded as an explicit pointer. The pointer MUST NOT be inferred from timestamps, version numbers, or the latest file.

- The first revision becomes current when it is created.
- A revision created by rework is not current until a replacement event takes effect.
- A **replacement event** makes a later revision current. It requires that the later revision satisfies, under the [eligibility rules](#product-states-and-eligibility), the predicate for the state of the current revision. For example, a `verified` revision can be replaced only by one that satisfies `verified`. A `baselined` revision can be replaced only by one that becomes `baselined` in the same recorded baseline change.
- The event atomically moves the pointer and changes every earlier non-terminal revision of that ProductInstance to `superseded`. If any part cannot be recorded, none of it takes effect.
- Until then the earlier revision remains current and keeps its state. It is not silently demoted while a successor is being authored.
- If a successor is withdrawn, the pointer does not move.
- If the current revision is withdrawn and another non-terminal revision exists, the withdrawal decision MUST either name that revision as current or withdraw it as well. The named revision MUST be non-terminal and keeps its actual state, which may be lower than that of the withdrawn revision. It satisfies only the prerequisites that its own state satisfies under [eligibility rules](#product-states-and-eligibility). Any open evaluation that relied on the withdrawn revision becomes `not-evaluable` and must be cancelled or evaluated in a new cycle. If none remains, the ProductInstance has no current revision and cannot satisfy any prerequisite. Resuming the obligation requires an authorized decision and a new revision created as `planned`, which becomes current.

**Example.** Revision 1 is `accepted` and current. Rework creates revision 2 as `in-progress`. Revision 2 becomes `verified`, but acceptance is refused, so revision 3 is created and reaches `accepted`. Until then, revision 1 is current. The replacement event makes revision 3 current and supersedes revisions 1 and 2.

## Acceptance record

An `AcceptanceRecord` is an M2 metaclass whose M0 records capture the formal acceptance or refusal of one exact ProductRevision. It MUST identify the revision, criteria and their version, supporting evidence, principal and role assignment, authority basis, outcome, rationale, and time. It is distinct from a ReviewRecord, a VerificationRecord, and a DecisionRecord.

The outcome is exactly one of:

- `accepted`: permits the transition `verified` to `accepted`.
- `refused`: permits no transition. The revision stays `verified`, and the record MUST state the unmet criteria or other reason.

Both outcomes can be recorded only for a revision that is `verified`. A refusal does not create a rework revision by itself. The responsible role decides whether to start rework ([Creation of revisions](#product-instances-and-revisions)) or to withdraw the revision. A refused revision can later be accepted only through a new AcceptanceRecord that refers to the refusal and states what changed in the evidence, criteria, or circumstances. If its content must change, a new revision is required. AcceptanceRecords are never edited or deleted.

M1b MUST name the acceptance authority for every product type that requires separate acceptance. Without one, no revision of that type can become `accepted`. No such authority is currently defined for Déesse itself. This gap is tracked in [Issue #12](https://github.com/heiko-jakob/deesse/issues/12).

## Evidence for the verified state

A ProductRevision MUST NOT enter `verified` unless its pinned M1b configuration declares the required evidence types for that product type and revision context.

For each product type, the M1b configuration MUST declare a non-empty set of required evidence types, with each type classified as one of:

- `review`: a passing ReviewRecord, or one that counts as passed after an overrule, bound to the exact ProductRevision;
- `verification`: a passing VerificationRecord bound to the exact ProductRevision;
- `other-evidence`: a defined evidence type with an explicit acceptance predicate and exact subject binding.

The required set MUST contain at least one evidence type. An empty set, absent declaration, unresolved type, or rule that can be satisfied by “no evidence required” is invalid for a product type that can reach `verified`. A profile that does not require verification for a product MUST define a different permitted lifecycle path and MUST NOT label the product `verified` by vacuity.

Every required evidence item MUST be present, attributable, current, integrity-verifiable, and bound to the exact product revision and pinned metamodel tuple. All required evidence predicates MUST pass. An optional evidence item cannot substitute for a missing required item. A review of one revision or verification of another cannot be combined to satisfy a single revision's requirement.

For each `review` requirement, M1b MUST also declare the minimum independence classification (`independent`, `second-opinion`, or `self-review`) and the finding severities that must be closed or formally dispositioned. A profile MAY allow a non-independent review for a product type, but it MUST say so explicitly, and the result MUST NOT be described as independently reviewed. Only a ReviewRecord with outcome `passed`, or one that counts as passed after an [overrule](decision-points.md#overruling-a-review-outcome), satisfies a `review` requirement. A ReviewRecord that was overruled as not counting satisfies none.

Evidence is **stale** if at least one of the following holds:

- It is bound to a different product revision or to a pinned tuple that is not valid for the evaluated baseline.
- A later assessment of the same subject and criteria has failed, or has invalidated it.
- A validity period declared in M1b has expired.
- A recorded defect invalidates its result.

A ReviewRecord is assessment evidence, not a VerificationRecord; a VerificationRecord is not a ReviewRecord. M1b MUST explicitly state which of these evidence types is required. “Review(s) and/or verification(s)” without a declared, non-empty requirement set is not a valid rule.

## Gaps for the bootstrap products

The `bootstrap-minimal` example does not yet declare evidence requirements, review independence, or whether separate acceptance is required for its products. Until a profile declares them, no bootstrap product can be reported as `verified` under these rules. The gap must be closed in the profile work ([Issue #13](https://github.com/heiko-jakob/deesse/issues/13)). This document does not choose values.
