# Architecture Documentation

This directory contains the architecture documentation for Déesse.

Architecture Decision Records (ADRs) are the durable record of decisions that shape the architecture. They complement (and do not replace) the process documentation under [`docs/process/`](../process/README.md), the root [README](../../README.md), and implementation issues.

## Structure

- [`README.md`](README.md) — this index and the ADR process
- [`decisions/`](decisions/) — individual Architecture Decision Records
- [`decisions/template.md`](decisions/template.md) — reusable ADR template

## Architecture Decision Records

ADRs capture significant architectural decisions. Each ADR is a short Markdown document that records the context, the decision, the rationale, the alternatives considered, and the consequences.

### Numbering and naming

ADRs use a sequential, stable number:

- `ADR-0001-short-title.md`
- `ADR-0002-another-decision.md`
- …

The number is never reused. The short title is a lowercase, hyphen-separated summary of the decision.

### Statuses

| Status | Meaning |
|--------|---------|
| **Proposed** | The decision is under discussion. |
| **Accepted** | The decision has been agreed and is in force. |
| **Rejected** | The decision was considered and not adopted. |
| **Superseded** | The decision has been replaced by a later ADR. The superseding ADR is linked. |

### Lifecycle

1. **Propose** — Copy `decisions/template.md` to a new numbered file (for example `ADR-0001-example.md`). Set status to Proposed. Open a pull request that links the related issue.
2. **Review** — Reviewers check the context, decision, alternatives, and consequences. Address feedback in the PR.
3. **Accept / Reject** — On merge, the status is set to Accepted or Rejected. The architecture index is updated to list the ADR.
4. **Supersede** — An accepted ADR is never silently rewritten. To change an accepted decision, create a new ADR that supersedes it. The old ADR’s status is changed to Superseded and a link is added to the new ADR.

### Required content

Every ADR must include:

- Title
- Status
- Date
- Context
- Decision
- Rationale
- Consequences / trade-offs
- Alternatives considered
- References / related issues

See the [template](decisions/template.md) for the exact structure.

### Relationship to other documentation

- ADRs record *why* an architectural choice was made.
- Process documentation describes the process model (products, activities, roles, decision points).
- Implementation issues track the work required to realize a decision.
- The root README describes the product direction.

Accepted ADRs are the authoritative source for the decisions they record. Implementation work should reference the relevant ADR.

## Current ADRs

None yet. The process is established by this documentation. Individual decisions are tracked in separate issues and will be recorded here once accepted.

## How to add a new ADR

1. Identify the next free number.
2. Copy `decisions/template.md` to `decisions/ADR-NNNN-short-title.md`.
3. Fill in the sections. Set status to Proposed.
4. Update the “Current ADRs” list in this file.
5. Open a pull request that references the related issue and includes `Closes #N` when appropriate.
6. After review and acceptance, update the status to Accepted (or Rejected / Superseded as appropriate).

The process is intentionally lightweight so that both human contributors and AI agents can follow it.
