# Decision Points (Entscheidungspunkte)

A **decision point** is a process gate that evaluates whether its prerequisites are available and suitable for a decision, and whether the authorized role has recorded the required outcome. It is distinct from the activities that produce its input products.

The examples below describe intended process semantics. They do not imply that decision-point evaluation, approval enforcement, product-state management, or runtime transitions have been implemented.

## Installation readiness

The `installation-ready` decision point evaluates whether the `system-bootstrap` project may enter regular operation.

### Prerequisites

All six technical bootstrap products are individually required:

1. `installation-context`
2. `administrator-account`
3. `identity-configuration`
4. `system-configuration`
5. `process-baseline`
6. `installation-verification-report`

The first five products are the direct outputs of the first five technical activities. The verification report is an additional product produced by `verify-installation`; it records the results and evidence for the five configuration/baseline products and the related technical, security, and process-readiness checks. **The report does not replace, absorb, or waive the requirement for any of the five configuration/baseline products.**

Each decision-point definition must declare the state that each required product has to reach, using the [product states](products.md#product-states-and-eligibility). Only the current revision of a product can satisfy a prerequisite. The `bootstrap-minimal` example does not yet declare these states for `installation-ready`. That is a gap for the profile work ([Issue #13](https://github.com/heiko-jakob/deesse/issues/13)), and this document does not choose them.

Each required product must be available, current for the baseline being evaluated, and supported by the evidence/acceptance criteria applicable to that product. The report must show the results of required technical, security, and process checks. Missing, stale, incomplete, or unverifiable evidence leaves the decision point pending/not evaluable. A complete report that records failed mandatory checks is evaluable but cannot support approval; the authorized role may reject readiness with a recorded rationale.

### Authority and output

- **Authorized decision role:** `system-owner`.
- **Decision-record output:** `operational-approval`.
- **Not a prerequisite:** `operational-approval` is created by the decision; it must never be required as an input to its own decision point.
- **Activity boundary:** The six technical activities are defined in [Activities](activities.md). Evaluating `installation-ready` is a decision-point action, not a seventh “approve operation” activity.
- **Role assignment:** This document identifies the process role, not the person/principal assigned to it. It does not require the approver to be a different principal from the people who prepared or submitted evidence. Any independence rule must come from an explicitly accepted policy; none is inferred here.
- **Configuration not yet defined:** The rules under [Approval by several roles](#approval-by-several-roles) also apply to a decision point with one approving role. They require the profile or project configuration to name the opening, finalization, and cancellation authorities, the approval rule, and the permitted overlaps. None of these is defined yet for `installation-ready`, and this document does not assign them.

### Evaluation outcomes

| Situation | Decision-point interpretation | Operational effect |
|---|---|---|
| A required product is missing, stale, incomplete, or not verifiable | Pending / not yet evaluable; no approval or rejection is recorded | The system remains non-operational; complete or refresh the evidence before evaluation |
| All prerequisites are evaluable and the `system-owner` approves | Approved; create an `operational-approval` decision record with rationale and references to the assessed products, report, and baseline | The system may enter `OPERATIONAL` |
| The decision is evaluated and the `system-owner` rejects readiness | Rejected; create an `operational-approval` decision record with rationale and references to the assessed evidence | The system remains non-operational; remediation is required |

A pending/not-evaluable assessment is not a rejection. It must not be represented as an approved or rejected decision record. A decision record with the outcome `not-evaluable` is not an `operational-approval`. The absence of a decision record must not be interpreted as approval.

### Re-evaluation and history

After remediation or evidence refresh, the decision point may be evaluated again. Each actual approved or rejected decision creates a new `operational-approval` record linked to the evidence and process baseline assessed. A new evaluation must preserve and reference prior decision records rather than overwrite them. This preserves the history of rejected decisions, remediation, and subsequent approval.

### Worked re-evaluation example

The following pair illustrates the information that should remain traceable when an initial rejection is followed by a successful re-evaluation. The identifiers and field names are explanatory only; this is **not** a normative decision-record schema.

```yaml
# First evaluation: mandatory verification evidence shows an unresolved failure.
decision_records:
  - id: operational-approval-001
    decision_point: installation-ready
    outcome: rejected
    rationale: "A mandatory security verification check failed."
    assessed_products:
      - identity-configuration
      - installation-verification-report
    evidence:
      - security-verification-report-001

  # After remediation, a new evaluation is recorded; the first record is retained.
  - id: operational-approval-002
    decision_point: installation-ready
    outcome: approved
    rationale: "The previous deviation was remediated and all required checks passed."
    assessed_products:
      - installation-context
      - administrator-account
      - identity-configuration
      - system-configuration
      - process-baseline
      - installation-verification-report
    evidence:
      - security-verification-report-002
    prior_decision: operational-approval-001
```

The second record does not modify or erase the first. It references the earlier decision, records the new assessment and its evidence, and is the decision that permits operational activation. The example does not define identifier formats, mandatory fields, or lifecycle transitions.

### Illustrative decision-point structure

The following YAML is a documentation example, not an accepted machine-readable schema:

```yaml
decision_point:
  id: installation-ready
  project_id: system-bootstrap
  status: pending
  required_products:
    - installation-context
    - administrator-account
    - identity-configuration
    - system-configuration
    - process-baseline
    - installation-verification-report
  required_approvals:
    - system-owner
  blocking_tasks:
    - capture-installation-context
    - configure-administrator
    - configure-identity
    - configure-system
    - activate-process-baseline
    - verify-installation
  produces:
    - operational-approval
```

The `operational-approval` product is deliberately absent from `required_products` and appears only as an output.

## Approval by several roles

These rules are part of the process metamodel. [Metamodel releases](releases/README.md) states which release is accepted. They describe no implemented behavior. **MUST** and **MUST NOT** state what a conforming model has to satisfy.

The levels M1a, M1b, and M0 are explained in [Modelling levels](README.md#modelling-levels). A **cycle** is one evaluation of a decision point, from opening to finalization or cancellation.

### Role seats and votes

The ballot unit is one required role seat in the electorate snapshot. Each distinct role identifier in `required_approvals` creates exactly one role seat and therefore exactly one counted ballot. Multiple principals assigned to the same role are alternative eligible voters for that one role seat; they do not create multiple votes.

Each role seat has exactly one **designated voter** for the cycle, selected when the cycle opens (see [Opening a cycle](#opening-a-cycle-and-designating-voters)). Only the designated voter can cast the vote of that seat: `approve`, `reject`, or `abstain`.

- A seat has at most one effective vote. Until finalization, the designated voter may replace it with an explicit vote event that refers to the earlier one.
- A vote attempt by any other principal, including another assignee of the same role, has no effect on the count. It MUST be rejected and the attempt retained in the history.
- Another assignee who objects can record a finding or comment. It is not a vote or a veto, but the finalizer MUST address it in the rationale.
- All vote events of a cycle form one append-only sequence with unique, increasing sequence numbers. The effective vote of a seat is its valid vote event with the highest number. Timestamps do not decide the order. Finalization takes the next number, and later vote events are invalid.
- A designated voter's authority MUST be valid both when voting and at finalization.

### Approval rules and abstention

The M1b decision-point configuration MUST select exactly one rule:

- `all`: every role seat in the electorate snapshot must have an effective `approve` vote.
- `any`: at least one role seat must have an effective `approve` vote.
- `quorum`: at least `quorum_count` distinct role seats must have effective `approve` votes.

The default, where a profile explicitly permits a default, is `all`. A missing or invalid rule is a configuration error, not an implicit approval.

For `quorum`, the denominator is the number of role seats in the immutable electorate snapshot, not the number of voters who have voted, not the number of non-abstaining voters, and not the number of currently active principals. `quorum_count` MUST be an integer with `1 <= quorum_count <= electorate_role_count`. Abstentions do not count as approvals and do not reduce the denominator. Under `all`, any abstention prevents approval. Under `any` and `quorum`, abstention neither approves nor rejects; it can leave the cycle pending if the threshold is not reached.

### Opening a cycle and designating voters

The M1b configuration MUST explicitly select whether distinct principals are required across role seats. If they are, one principal can be the designated voter of at most one seat and cannot vote for any other seat, even one whose role is also assigned to that principal. If they are not, one principal may be designated for several seats and votes separately for each.

M1b MUST name an `opening_authority` role for each decision-point definition. Only a principal with a currently valid assignment to that role may open a cycle, and the authority basis MUST be recorded. M1b MUST state whether the opener may also be a designated voter or the finalizer. Where overlap is allowed, the DecisionRecord MUST disclose it.

The designated voter of each seat is determined as follows:

1. If M1b names a voter for the seat, that principal is designated, provided that the principal is eligible.
2. Otherwise, if exactly one eligible assignee exists, that principal is designated.
3. Otherwise, the selection rule declared in M1b decides. The rule MUST give the same single result for the same snapshot, for example a fixed order of assignees.

If M1b declares no selection rule and step 3 is needed, this is a configuration error and the cycle MUST NOT open. The opener records the result and MUST NOT choose a voter at discretion. If a voter named in M1b is not eligible, steps 2 and 3 do not apply and the seat is vacant.

Where distinct principals are required, the selection rule MUST be applied to all seats together and MUST produce a designation that passes the viability test below whenever one exists (a maximum matching). A seat whose only eligible assignees are designated for other seats is treated as vacant.

The designation MUST be recorded before the cycle opens and MUST NOT be changed afterwards. A seat without an eligible assignee is vacant. It remains in the electorate and in the quorum denominator.

At evaluation open, the system or the opener MUST validate electorate viability against the actual snapshotted role assignments and authority evidence. It MUST calculate whether the selected rule can be satisfied by the designated voters:

- For `all`, every role seat must have a designated voter.
- For `any`, at least one role seat must have a designated voter.
- For `quorum`, at least `quorum_count` role seats must have a designated voter.
- Under every rule, each role seat whose `approve` vote [TA-5](metamodel.md#82-tailoring-and-applicability) requires must have a designated voter.

If the designation does not pass, the evaluation MUST NOT open. It MUST be marked `invalid-electorate` with the failed roles/constraints recorded. The system MUST NOT lower the quorum, silently drop a role, count one principal twice, or treat an empty electorate as satisfied. This is a configuration/authority failure, not a rejection of the underlying proposal or product.

### Changes during a cycle

Opening a cycle snapshots the required role seats, eligible principals, their role assignments, authority basis, designated voters, vacant seats, decision rule, quorum count, and the exact baseline/product/evidence revision being evaluated.

- **Vacancy:** Under `all`, a vacant seat at open fails the viability test. Under `any` and `quorum`, the cycle can open if enough designated voters remain and no seat that TA-5 requires is vacant.
- **Delegation:** A delegate is eligible only if a valid, explicit delegation record exists at open, identifies the delegating authority, delegate, role seat, scope, effective period, and permitted decision, and is included in the snapshot. Informal substitution is invalid.
- **Authority revoked before finalization:** A revoked, expired, or otherwise invalidated assignment/delegation cannot support a final vote. Its vote becomes ineffective for finalization, but the vote event and revocation evidence remain in history. The cycle MUST be paused and viability recalculated. If the threshold is still reachable and the seat is not one whose `approve` vote TA-5 requires, the cycle resumes with that seat vacant. Otherwise, the cycle MUST be cancelled or remain blocked; it MUST NOT finalize. The voter of a seat is never replaced within a cycle.
- **Assignment changes after open:** New assignments do not silently enter the snapshot. The current cycle must be cancelled by an authorized actor and a new cycle opened if the electorate must change.
- **Cancellation authority:** M1b MUST name a `cancellation_authority` role for each decision-point definition. It may be the same role as `finalization_authority`, but this must be stated. "Authorized actor" in this section means a principal with a currently valid assignment to that role.
- **Carry-over:** Votes do not carry over to a new cycle by default. A profile MAY permit carry-over only if it explicitly specifies the same role seat, unchanged decision subject revision and pinned tuple, continuing authority of the same principal, and a verifiable prior vote; each carried vote must be revalidated and linked. No vote carries across a changed product revision, baseline, electorate, or decision rule.

A new cycle MUST reference the prior cycle and the cancellation/reopening rationale. Historical votes, assignments, delegations, and decisions MUST NOT be deleted or overwritten.

### Rejection and finalization

The M1b configuration MUST explicitly declare rejection semantics. The default is `veto`: any effective `reject` vote blocks approval under `all`, `any`, and `quorum`. An override is permitted only where M1b explicitly names an override authority, its scope, the permitted override condition, and the required record. Without that declaration, rejection is a veto.

The evaluation result is not finalized merely because a mathematical threshold is reached. The pinned decision-point definition (M1a, as resolved in M1b) MUST name a `finalization_authority` role and the applicable authority basis. A finalization event MUST be performed by an identified principal whose active assignment/delegation to that role is valid at the time of finalization. The finalizer MUST record the exact electorate snapshot, effective votes, revocations, evidence, calculation, outcome, rationale, and authority basis in an immutable DecisionRecord.

M1b MUST explicitly state whether the finalizer may also be a designated voter in the same cycle. There is no default, and a missing statement is a configuration error. Where overlap is allowed, the DecisionRecord MUST disclose it. This permits a decision point with a single approving role, without hiding that one principal performed both functions.

The finalizer may finalize only one of these outcomes:

- `approved`: the configured threshold is met, no effective veto remains, all required prerequisites are evaluable, and the finalizer has valid authority. For a configuration whose tailoring differs from that of its predecessor, every `approve` vote that [TA-5](metamodel.md#82-tailoring-and-applicability) requires must also be effective.
- `rejected`: an effective veto applies or the authorized decision-maker records a rejection within the declared authority.
- `not-evaluable`: required evidence or authority is missing, stale (see [Products](products.md#evidence-for-the-verified-state)), invalid, or unverifiable. This is not an approval or rejection and MUST NOT be converted to one.

If no valid finalization authority is assigned, no DecisionRecord may be finalized. Reaching a numerical threshold alone MUST NOT create approval. Revocation after finalization does not rewrite the finalized DecisionRecord; it requires a new linked evaluation and DecisionRecord under the applicable authority.

## Review records

A `ReviewRecord` is one reviewer's assessment of exactly one subject revision under one review scope and one pinned metamodel tuple. It MUST identify exactly one reviewer actor and exactly one reviewed subject revision. It MUST NOT combine multiple reviewers or multiple subject revisions in a single record.

Where several reviewers assess the same revision, each reviewer creates a separate ReviewRecord. Records MAY be linked by a common review-campaign identifier, but that grouping does not merge their identities, outcomes, independence assessments, or findings. A re-review of a corrected revision creates a new ReviewRecord linked to the prior record; it does not overwrite the earlier review.

### Required attributes

Each ReviewRecord MUST include:

- Stable record identifier, creation timestamp, and immutable record/content identity.
- One reviewer actor identity; for an agent, the agent name and model/version plus the operating human/organization. The agent and operator MUST NOT be counted as two independent reviewers merely because both are named.
- Contribution capacity and/or applicable assigned role, plus qualification evidence where the profile requires it.
- One exact subject identity and immutable revision identity (for example, repository, path, Git blob/commit, or versioned product revision), and the complete pinned metamodel tuple.
- Review scope, criteria and exact criteria/profile revision, evidence examined, limitations, and areas not examined.
- Reviewer-specific operating relationship, conflict disclosures, and independence dimensions.
- Zero or more individually identified findings, each with severity, affected subject location, requirement/criterion, evidence, impact, expected resolution, disposition, disposition authority where applicable, and links to correction/re-review evidence.
- One explicit outcome and rationale, plus residual risks and conditions.

### Independence dimensions and aggregation

Independence is assessed per reviewer and MUST NOT be stored only as a ReviewRecord-level label. Each ReviewRecord MUST separately record for its reviewer:

1. **Operating relationship:** who operates or directs the reviewer and for whom.
2. **Conflict status:** none disclosed, disclosed and assessed, or unresolved; include the conflict and disposition.
3. **Review independence classification:** `independent`, `second-opinion`, or `self-review`, as defined below.
4. **Applicable independence/qualification standard:** exact profile or standard and mapped tier, if any.

The classifications are, from strongest to weakest:

| Classification | The reviewer |
|---|---|
| `independent` | did not prepare the subject revision, has a different accountable person from every principal who prepared it (PR-6), and has no unresolved conflict |
| `second-opinion` | did not prepare the subject revision, but does not meet every condition for `independent`. An agent of the person who prepared it belongs here. |
| `self-review` | took part in preparing the subject revision |

To prepare a revision means to do work that contributes to its content. Two accounts of one human are one principal. A review satisfies a required minimum if its classification is the same or stronger.

A mapped standard tier MUST NOT upgrade a `second-opinion` or `self-review` classification to `independent`. Independence cannot be inferred from model count, account count, tool count, or agent/human distinction.

A review campaign with multiple ReviewRecords MUST preserve each reviewer's classification. Campaign-level conclusions MUST state the aggregation rule and MUST NOT describe the campaign as independent if any review relied upon to satisfy an independent-review requirement is not independently qualified and disclosed. Whether a review counts toward the High-risk requirement of the [bootstrap review gate](../../CONTRIBUTING/BOOTSTRAP-REVIEW-GATE.md) is set by the [Déesse development profile](profiles/deesse.md). Counting a review does not change its independence classification. The profile's `REVIEW PASSED` is the outcome `passed`, and `CHANGES REQUESTED` is `changes-requested`.

### Findings and outcomes

Finding dispositions MUST be explicit: open, corrected-awaiting-re-review, verified-closed, accepted-as-is, or not-applicable. `accepted-as-is` requires a named authorized risk-accepting authority, rationale, and linked decision record; a Reviewer cannot accept their own finding as-is unless the applicable authority explicitly grants that authority.

The outcome vocabulary and its mapping to the [bootstrap review gate](../../CONTRIBUTING/BOOTSTRAP-REVIEW-GATE.md) ("the Gate") are normative. The mapping applies only to work on Déesse itself:

| ReviewRecord outcome | Meaning | Gate status (section 2) |
|---|---|---|
| `passed` | The exact subject revision meets the review criteria; no blocking finding remains unresolved. | May support `review-passed`, subject to the review requirements of the Déesse development profile and complete evidence under section 4 of the Gate. |
| `passed-with-conditions` | Review is otherwise positive but one or more explicit conditions remain. | Does **not** by itself satisfy `review-passed`. Conditions must be met or formally dispositioned by an authorized risk-accepting authority; a new immutable ReviewRecord must then record the resulting `passed` outcome for the exact revision. |
| `changes-requested` | Correction or further evidence is required. | Maps to `changes-requested`; implementation remains blocked. |
| `rejected` | The submission is not acceptable under the stated criteria or is invalid for the proposed purpose. | Maps to `changes-requested`; implementation remains blocked. |

No unresolved Blocker or Major finding may coexist with a `passed` outcome unless the finding has been formally dispositioned by an authorized risk-accepting authority in accordance with the Gate. A Reviewer recommendation is not product acceptance, decision-point approval, risk acceptance, or implementation authorization.

### Overruling a review outcome

PR-4 lets a human with the role that the profile names overrule the review outcome of a service or agent. Under PR-4, the review outcome of a human cannot be overruled.

- An overrule is an immutable event that is linked to one ReviewRecord. It names the human, the role assignment, the time, the reason, and one of two effects. The ReviewRecord keeps its original outcome and its independence classification.
- **Counts as passed:** the record satisfies the review requirement for which it was made, if it also meets the minimum classification and every other evidence rule. For each open Blocker and Major finding, the event MUST state why the finding is incorrect or does not apply. A correct finding cannot be set aside in this way. It is corrected, or it is `accepted-as-is` under the rules above.
- **Does not count:** the record satisfies no review requirement. If it was already used as evidence, it is stale and EV-6 applies. A product revision that is already `verified` keeps its state, but it satisfies the `verified` predicate again only when new passing evidence is recorded.
- A result that relies on an overrule MUST be described as such.
- An overrule is not a verification, a product acceptance, or a decision-point approval.

### Immutability and distinction from other records

A ReviewRecord MUST be append-only after publication. Corrections, clarifications, finding disposition, or re-review results MUST be recorded as linked immutable events or new ReviewRecords; the original record MUST remain retrievable with its original content identity. A ReviewRecord references VerificationRecords and EvidenceRecords it examined; it does not own, silently rewrite, or become the producer of those records.

ReviewRecord, VerificationRecord, AcceptanceRecord, and DecisionRecord are distinct M2 metaclasses with distinct purposes. A ReviewRecord records assessment; a VerificationRecord records execution and results of defined checks; an AcceptanceRecord records formal acceptance of a product revision; a DecisionRecord records an authorized decision-point outcome. None substitutes for another.

## Relationship to activities, products, and roles

- [Activities](activities.md) defines the six technical activities and their outputs.
- [Products](products.md) defines the bootstrap products, including the decision-record nature of `operational-approval`.
- [Roles](roles.md) defines role semantics and records `system-owner` as the currently documented approval role.

A task marked complete does not by itself mean that its output product has been accepted or that this decision point has passed. Product assessment, verification, and approval remain distinct.

## Status and acceptance boundary

These are documented design-stage semantics, not an implemented runtime decision engine or state machine. Only the sections that the release record names belong to a release of the process metamodel. [Metamodel releases](releases/README.md) states which release is accepted and under which rule. A positive contribution review, issue closure, or GitHub merge is not by itself formal Déesse process-model acceptance.
