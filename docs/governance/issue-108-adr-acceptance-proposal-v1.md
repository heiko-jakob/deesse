# Issue #108: ADR acceptance during bootstrap, solution proposal v1

**Work item:** [Issue #108](https://github.com/heiko-jakob/deesse/issues/108)
**Version:** v1, this file together with `issue-108-adr-acceptance.patch`
**Status:** `solution-proposed`. Not reviewed. Not authorized.
**Baseline:** `master` at commit `56aac803e0c9920981489bf21dccc22ca0c4823dbdd7f658982447af80b1205d`
**Author:** Claude Opus 5.6, Developer capacity, operated by the Owner
**Authoring model families:** Anthropic
**Risk:** High. The change defines who has the authority to accept architecture decisions (bootstrap review gate, section 4).

## 1. Problem

The ADR lifecycle exists, but no document says consistently who accepts an ADR:

| Document on `master` | What it says |
|---|---|
| `docs/architecture/README.md`, "Approval" | No approval role is defined. ADRs follow the pull-request review and merge process. |
| `docs/process/profiles/deesse.md`, "Roles" | The Owner may accept. |
| `CONTRIBUTING.md`, "Current authority boundaries" | Formal product acceptance is defined for process metamodel releases only. |

Two more problems follow from the lifecycle text:

1. It puts a Proposed ADR into `docs/architecture/decisions/`. Under section 3 of the gate, a commit outside `docs/governance/` is an implementation commit and needs a prior review and authorization. Followed literally, each ADR would need two review rounds.
2. It changes the status to Accepted after the review. Under point 7 of the profile, a new commit makes a review outdated.

## 2. Change

The patch changes three files. It is the complete and exact change.

| File | Change |
|---|---|
| `docs/architecture/README.md` | Replaces the section "Approval" with "Acceptance", and adapts the other passages that describe the same steps. |
| `CONTRIBUTING.md` | Adds the row "ADR acceptance (Déesse itself)" to the authority table. |
| `.github/ISSUE_TEMPLATE/adr.yml` | Changes the numbering hint to "all ADR issues (open and closed)". |

`docs/architecture/decisions/template.md` does not change. It contains no numbering hint, so the template and the form stay synchronized.

## 3. How it works

1. The complete ADR is written as a proposal file in `docs/governance/`.
2. The reviews that the profile requires assess that exact file.
3. The Owner accepts or rejects it in one comment on the ADR issue. The comment names the commit and the blob.
4. One pull request copies the ADR to its place. Only the status, the dates, and the targets of relative links may differ.

This solves both problems of section 1. The proposal file passes the scope test of the gate. The Owner decides while the reviews are current, and the later commit only records the decision.

## 4. Design decisions

| Decision | Reason | Alternative not chosen |
|---|---|---|
| The Owner accepts. | The profile already gives the Owner this power, and only a human can be Owner. | Acceptance by merge. Section 5 of the gate says that merge permission is not authorization. |
| The rule is part of the architecture documentation. | The ADR lifecycle is already there, so the steps are described in one place. | A separate file, as for the metamodel. |
| The decision comment also authorizes the recording. | The recording is a copy that anyone can check. On Issue #103, a missing authorization for such a step needed a later correction. | A second authorization comment for each ADR. |
| One report can cover several ADRs. | The Owner passes the prompts to the reviewers by hand. | One report for each ADR. |
| One decision per ADR. | A part that is rejected must not block a part that is accepted. Example: a portability requirement and the choice of a product. | Accepting parts of an ADR. |
| A closed ADR issue keeps its number. | The lifecycle says that a number is never reused, but its check covers open issues only. | No change. |
| Retiring an ADR needs a retirement ADR. | Ending a decision is also an architecture decision. Until now, the retirement ADR was optional. | The Owner changes the status without a review. |

## 5. Relation to other work

- **The 23 existing ADRs (Issues #19 to #41):** none is accepted or changed. The text of an issue is input for the ADR. Comments on these issues that do not name an exact commit are not counted reviews (profile, point 2). There is no need to process all 23 together. An ADR is written when its decision is needed.
- **Issue #93, proposal v7:** the Owner authorized it, but its section 12 lists questions that have to be resolved before implementation. Some of them depend on ADR-0014 (#32) and ADR-0017 (#35). This rule makes it possible to decide these two ADRs. It does not start the migration of v7. If an ADR is accepted before the migration, the migration has to keep that status, because v7 requires that source statuses are preserved (section 11).
- **Issue #64:** this rule ends when an accepted governance model names an authority for ADRs.
- **Process metamodel:** this rule is not a decision point and defines no formal process role. The metamodel and its releases do not change.

## 6. Checks done

- The patch applies to the baseline.
- The link check of the repository (lychee 0.25.0, same options as CI) passes with the patch.
- A dry run with a dummy ADR in a local copy: the proposal commit changes only `docs/governance/`. The recorded ADR differs from the reviewed text only in the status, the dates, and one relative link target. The link check passes after the recording.

## 7. Limitation

The Owner may operate the agents that write and review an ADR. The rule discloses this. The safeguards are the required reviews from other model families and the recorded reasons.

## 8. Steps after the review

1. The Owner authorizes this exact version in a comment on Issue #108.
2. A pull request applies the patch and removes this proposal and the patch file from `docs/governance/`. Both stay in the Git history.
3. The Owner merges the pull request. The rule applies from the merge.
