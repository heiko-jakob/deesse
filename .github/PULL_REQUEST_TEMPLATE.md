## Description

<!-- Summarize the change and its rationale. -->

## Related issue

<!-- Use Refs #N for an intermediate contribution. Use Closes #N only when this PR completes every acceptance criterion of the issue. -->
Refs #

## Bootstrap review and implementation authorization (work on Déesse itself)

<!-- Required sequence: valid issue -> immutable proposal-only revision (docs/governance/ only, verifiable via git diff --name-only) -> review -> separate explicit implementation authorization -> implementation commits. A proposal-only commit is preparation/evidence, not implementation authorization. For work not on Déesse itself, enter Not applicable. -->
- [ ] Scope is work on Déesse itself, or this gate is not applicable because the work is for another Project.
- Proposal revision (repository path, revision identifier, and immutable Git blob SHA or containing commit SHA):
- Review record and outcome for that exact revision:
- Reviewer independence assessment and risk classification/rationale:
- Separate implementation-authorization record and authority:
- Material changes since review/authorization (or None):

## Participation record

<!-- Record each actor/capacity/scope combination. Distinguish planned/assigned from actually performed participation. Preserve material changes as dated entries; do not silently overwrite history. -->
| Actor (human or agent; include agent name/model version and operating human/organization) | Contribution capacity | Scope / deliverable | Participation (planned or actually performed; date) |
|---|---|---|---|
| | | | |

## Affected products and process artifacts

<!-- List affected products, requirements, activities, roles, tasks, risks, baselines, or other artifacts. Write "None" or "Not applicable" where appropriate. -->

## Affected decision points

<!-- Identify affected decision points and their required products/evidence, or explain why none are affected. Do not claim approval unless it is recorded by the authorized role. -->

## Verification evidence

<!-- List checks performed, commands/methods, results, and links to evidence. State explicitly which relevant checks were not run and why. -->

## Checklist

- [ ] The change is within the agreed issue scope and traceable to the related issue.
- [ ] For work on Déesse itself, any pre-review commit was strictly proposal-only (passing the `docs/governance/`-only scope test via `git diff --name-only`), and implementation work/commits began only after successful review and separate explicit authorization of the exact proposal revision; evidence is linked above. Any material change was re-reviewed and re-authorized.
- [ ] Actor, contribution capacity, scope, and planned/actual participation are recorded; agent authorship includes model/version and operating human or organization.
- [ ] Material participation changes and handovers are recorded without overwriting prior entries.
- [ ] Affected products and process documentation are updated, or non-applicability is explained.
- [ ] Relevant requirements and decision points are identified.
- [ ] Verification evidence is recorded; unrun checks and limitations are disclosed.
- [ ] Documentation and examples are updated where applicable.
- [ ] If the canonical ADR template (`docs/architecture/decisions/template.md`) or its bootstrap issue form (`.github/ISSUE_TEMPLATE/adr.yml`) changed, both were compared and updated together; any intentional differences are explained.
- [ ] No secrets or credentials are committed.
