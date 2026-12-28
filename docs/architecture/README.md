# Architecture Documentation

This directory contains the architecture documentation for Déesse.

Architecture Decision Records (ADRs) are the durable record of decisions that shape the architecture. They complement (and do not replace) the process documentation under [`docs/process/`](../process/README.md), the root [README](../../README.md), and implementation issues.

These ADRs record decisions about the Déesse repository and platform itself. They are distinct from the conceptual per-project architecture products (`projects/<project>/architecture/` and related decision products) described in the root README.


## Readability for humans and agents

This index and the ADRs under `decisions/` are written to be clear for both human readers and AI agents:

- Active decisions are listed under **Active (Accepted)**; historical ones under **Historical**.
- Status, dates, and supersession links are explicit and consistent.
- Paths stay stable so references remain valid.
- The template defines the required structure; follow it exactly.

## Structure

- [`README.md`](README.md) — this index and the ADR process
- [`decisions/`](decisions/) — individual Architecture Decision Records (all statuses)
- [`decisions/template.md`](decisions/template.md) — reusable ADR template

## Architecture Decision Records

ADRs capture significant architectural decisions. Each ADR is a short Markdown document that records the context, the decision, the rationale, the alternatives considered, and the consequences.

### Numbering and naming

ADRs use a sequential, stable number:

- `decisions/ADR-0001-short-title.md`
- `decisions/ADR-0002-another-decision.md`
- …

The number is never reused. The short title is a lowercase, hyphen-separated summary of the decision.

When selecting the next number, check both the files already present under `decisions/` **and** any open pull requests that introduce new ADRs, to avoid numbering collisions.

### Statuses

| Status | Meaning |
|--------|---------|
| **Proposed** | The decision is under discussion. |
| **Accepted** | The decision has been agreed and is in force. |
| **Rejected** | The decision was considered and not adopted. |
| **Superseded** | The decision has been replaced by a later ADR. The superseding ADR is linked. |
| **Deprecated** | The decision has been retired without a direct replacement. A short retirement ADR may be used when needed. |

### Lifecycle

1. **Propose** — Copy `decisions/template.md` to a new numbered file (for example `decisions/ADR-0001-example.md`). Set status to Proposed. Open a pull request that links the related issue.
2. **Review** — Reviewers check the context, decision, alternatives, and consequences. Address feedback in the PR.
3. **Accept / Reject** — After review and before merge, the status is set to Accepted or Rejected. The architecture index is updated to list the ADR under the appropriate section.
4. **Supersede** — An accepted ADR is never silently rewritten. To change an accepted decision, create a new ADR that supersedes it.
   - The new ADR includes `Supersedes: [ADR-NNNN](ADR-NNNN-short-title.md)`.
   - The old ADR updates its status to Superseded, adds `Superseded by: [ADR-MMMM](ADR-MMMM-short-title.md)`, and sets **Date valid until** to the date the new decision takes effect.
   - Move the superseded ADR’s entry from **Active (Accepted)** to **Historical (Superseded / Rejected / Deprecated)** in this index, and list the new ADR under **Active**.
   - Paths remain stable so existing links, issue/PR references, and git history continue to work.
5. **Deprecate** — When a decision is retired without a replacement, set its status to Deprecated and set **Date valid until** to the retirement date.
   - Move its entry from **Active (Accepted)** to **Historical (Superseded / Rejected / Deprecated)** in this index.
   - A short retirement ADR (status Accepted) may be created to record the retirement; it does not need to supersede the deprecated ADR.

### Required content

Every ADR must include:

- Title
- Status
- Date proposed, Date accepted or rejected, Date valid since, Date valid until (see template; use `TBD` / `N/A` while Proposed or Rejected)
- Context
- Decision
- Rationale
- Consequences / trade-offs
- Alternatives considered
- References / related issues
- Optional: `Supersedes` / `Superseded by` links when applicable

See the [template](decisions/template.md) for the exact structure.

### Relationship to other documentation

- ADRs record *why* an architectural choice was made.
- Process documentation describes the process model (products, activities, roles, decision points).
- Implementation issues track the work required to realize a decision.
- The root README describes the product direction.

Accepted ADRs are the authoritative source for the decisions they record. Implementation work should reference the relevant ADR.

### Approval

No formal approval role or decision-point rule for accepting ADRs has been defined yet. Per [CONTRIBUTING.md](../../CONTRIBUTING.md), this gap should be tracked in an issue rather than inventing a project rule. In the meantime, ADRs follow the repository’s existing pull-request review and merge process.

## Current ADRs

### Active (Accepted)

None yet.

### Historical (Superseded / Rejected / Deprecated)

None yet.

The process is established by this documentation. Individual decisions are tracked in separate issues and will be recorded here once they reach a final status (Accepted under Active; Rejected, Superseded, or Deprecated under Historical). All ADRs remain in `decisions/` under stable paths; Historical entries are listed separately so agents and readers can distinguish them from active decisions.

## How to add a new ADR

1. Identify the next free number (check `decisions/` and open PRs).
2. Copy `decisions/template.md` to `decisions/ADR-NNNN-short-title.md`.
3. Fill in the sections. Set status to Proposed.
4. Open a pull request that references the related issue and includes `Closes #N` when appropriate.
5. After review, update the status to Accepted or Rejected before merge. Update the “Current ADRs” list in this file under Active or Historical as appropriate. Do not mark a brand-new ADR as Superseded as part of its own initial review.

The process is intentionally lightweight so that both human contributors and AI agents can follow it.
