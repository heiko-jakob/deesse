# Architecture Documentation

This directory contains the architecture documentation for Déesse.

Architecture Decision Records (ADRs) are the durable record of decisions that shape the architecture. They complement (and do not replace) the process documentation under [`docs/process/`](../process/README.md), the root [README](../../README.md), and implementation issues.

These ADRs record decisions about the Déesse repository and platform itself. They are distinct from the conceptual per-project architecture products (`projects/<project>/architecture/` and related decision products) described in the root README.

Only Proposed and Accepted ADRs live in `decisions/`. Superseded, Rejected, and Deprecated ADRs are moved to `decisions/historical/` so that scanning `decisions/` shows only current decisions. Status, dates, and supersession links are explicit. When an ADR is moved, relative links are updated in the same change.

Write ADRs in clear, precise, and unambiguous language, with the intended readers in mind. The drafting guidance in [ISO/IEC Directives, Part 2](https://www.iec.ch/standards-development/isoiec-directives-part-2) is a useful reference; see also [ISO foreword supplementary information](https://www.iso.org/foreword-supplementary-information.html).

## Structure

- [`README.md`](README.md) — this index and the ADR process
- [`decisions/`](decisions/) — **active** Architecture Decision Records (Proposed and Accepted only)
- [`decisions/historical/`](decisions/historical/) — superseded, rejected, and deprecated ADRs (moved here so they do not clutter agent context when scanning `decisions/`)
- [`decisions/template.md`](decisions/template.md) — canonical ADR template and source for the bootstrap GitHub issue form (`.github/ISSUE_TEMPLATE/adr.yml`)

## Architecture Decision Records

ADRs capture significant architectural decisions. Each ADR is a short Markdown document that records the context, the decision, the rationale, the alternatives considered, and the consequences.

### Numbering and naming

ADRs use a sequential, stable number:

- `decisions/ADR-0001-short-title.md`
- `decisions/ADR-0002-another-decision.md`
- …

The number is never reused. The short title is a lowercase, hyphen-separated summary of the decision.

When selecting the next number, check the files under both `decisions/` and `decisions/historical/`, **open ADR issues**, and any open pull requests that introduce new ADRs. An open proposal issue reserves its number even before an ADR document or pull request exists; do not allocate the same number to another proposal.

### Statuses

| Status | Meaning |
|--------|---------|
| **Proposed** | The decision is under discussion. |
| **Accepted** | The decision has been agreed and is in force. |
| **Rejected** | The decision was considered and not adopted. |
| **Superseded** | The decision has been replaced by a later ADR. The superseding ADR is linked. |
| **Deprecated** | The decision has been retired without a direct replacement. A short retirement ADR may be used when needed. |

### Lifecycle

1. **Propose** — During bootstrap, create the decision issue using the [Architecture Decision Record GitHub issue template](../../.github/ISSUE_TEMPLATE/adr.yml). It is a GitHub-form adaptation of `decisions/template.md`; the Markdown file remains canonical. Keep both synchronized whenever either changes, and use the synchronization checklist in the pull-request template. New proposals start with status Proposed. Once Déesse is self-hosted and provides its own ADR workflow, transition to that workflow and retire the GitHub copy as the active entry point.
2. **Review** — Reviewers check the context, decision, alternatives, and consequences. Address feedback in the issue and the ADR pull request.
3. **Record and accept / reject** — Copy the proposal into a numbered ADR Markdown file using `decisions/template.md`. The ADR document is the durable architectural record. After review and before merge, set its status to Accepted or Rejected. The architecture index is updated to list the ADR under the appropriate section. If the ADR is **Rejected**, move the file from `decisions/` to `decisions/historical/` and update any relative links.
4. **Supersede** — An accepted ADR is never silently rewritten. To change an accepted decision, create a new ADR that supersedes it.
   - The new ADR includes `Supersedes: [ADR-NNNN](historical/ADR-NNNN-short-title.md)` (or the correct relative path after the move).
   - The old ADR updates its status to Superseded, adds `Superseded by: [ADR-MMMM](../ADR-MMMM-short-title.md)`, and sets **Date valid until** to the date the new decision takes effect.
   - Move the old ADR file from `decisions/` to `decisions/historical/` and update any relative links that pointed to it.
   - Move the superseded ADR’s entry from **Active (Accepted)** to **Historical** in this index, and list the new ADR under **Active**.
5. **Deprecate** — When a decision is retired without a replacement, set its status to Deprecated and set **Date valid until** to the retirement date.
   - Move the ADR file from `decisions/` to `decisions/historical/` and update any relative links that pointed to it.
   - Move its entry from **Active (Accepted)** to **Historical** in this index.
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
- [Integration contracts specification](integration-contracts.md) defines the provider-neutral capability contract model (Issue #61).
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

The process is established by this documentation. Individual decisions are tracked in separate issues and will be recorded here once they reach a final status (Accepted under Active; Rejected, Superseded, or Deprecated under Historical). Historical ADRs are moved to `decisions/historical/` so agents scanning `decisions/` only see current decisions. They are listed in the Historical section of this index.

## How to add a new ADR

1. During bootstrap, create an issue using the [ADR issue template](../../.github/ISSUE_TEMPLATE/adr.yml). Keep it synchronized with the canonical [ADR document template](decisions/template.md), following the pull-request synchronization checklist. After Déesse is self-hosted, use Déesse's own ADR workflow instead.
2. Identify the next free number (check `decisions/`, `decisions/historical/`, open ADR issues, and open PRs). An open ADR issue reserves its number.
3. Copy `decisions/template.md` to `decisions/ADR-NNNN-short-title.md`.
4. Fill in the sections. Set status to Proposed.
5. Open a pull request that references the related issue and includes `Closes #N` when appropriate.
6. After review, update the status to Accepted or Rejected before merge. Update the “Current ADRs” list in this file under Active or Historical as appropriate. If the ADR is Rejected, move the file to `decisions/historical/`. Do not mark a brand-new ADR as Superseded as part of its own initial review.

The process is intentionally lightweight so that both human contributors and AI agents can follow it.
