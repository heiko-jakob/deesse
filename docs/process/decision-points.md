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

Each required product must be available, current for the baseline being evaluated, and supported by the evidence/acceptance criteria applicable to that product. The report must show the results of required technical, security, and process checks. Missing, stale, incomplete, or unverifiable evidence leaves the decision point pending/not evaluable. A complete report that records failed mandatory checks is evaluable but cannot support approval; the authorized role may reject readiness with a recorded rationale.

### Authority and output

- **Authorized decision role:** `system-owner`.
- **Decision-record output:** `operational-approval`.
- **Not a prerequisite:** `operational-approval` is created by the decision; it must never be required as an input to its own decision point.
- **Activity boundary:** The six technical activities are defined in [Activities](activities.md). Evaluating `installation-ready` is a decision-point action, not a seventh “approve operation” activity.
- **Role assignment:** This document identifies the process role, not the person/principal assigned to it. It does not require the approver to be a different principal from the people who prepared or submitted evidence. Any independence rule must come from an explicitly accepted policy; none is inferred here.

### Evaluation outcomes

| Situation | Decision-point interpretation | Operational effect |
|---|---|---|
| A required product is missing, stale, incomplete, or not verifiable | Pending / not yet evaluable; no approval or rejection is recorded | The system remains non-operational; complete or refresh the evidence before evaluation |
| All prerequisites are evaluable and the `system-owner` approves | Approved; create an `operational-approval` decision record with rationale and references to the assessed products, report, and baseline | The system may enter `OPERATIONAL` |
| The decision is evaluated and the `system-owner` rejects readiness | Rejected; create an `operational-approval` decision record with rationale and references to the assessed evidence | The system remains non-operational; remediation is required |

A pending/not-evaluable assessment is not a rejection. It must not be represented as an approved or rejected decision record. The absence of a decision record must not be interpreted as approval.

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

## Relationship to activities, products, and roles

- [Activities](activities.md) defines the six technical activities and their outputs.
- [Products](products.md) defines the bootstrap products, including the decision-record nature of `operational-approval`.
- [Roles](roles.md) defines role semantics and records `system-owner` as the currently documented approval role.

A task marked complete does not by itself mean that its output product has been accepted or that this decision point has passed. Product assessment, verification, and approval remain distinct.

## Status and acceptance boundary

These are documented design-stage semantics, not an implemented runtime decision engine or state machine. The repository has not yet established a formal process-role/decision-point route for accepting the process model. A positive contribution review, issue closure, or GitHub merge is not by itself formal Déesse process-model acceptance. Draft PR #52's proposed metamodel and outcome vocabulary remain unaccepted; this document does not rely on them.
