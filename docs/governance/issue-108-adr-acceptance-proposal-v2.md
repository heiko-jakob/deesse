# Issue #108: ADR acceptance during bootstrap, solution proposal v2

**Work item:** [Issue #108](https://github.com/heiko-jakob/deesse/issues/108)
**Version:** v2, this file together with `issue-108-adr-acceptance-v2.patch`. It replaces v1 at commit `f4be679d17b9e16fa5eab75c52282547d232f21cc99b84dbeb4bbdd752dccbc0`. Section 9 answers the reviews of v1.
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
| `docs/architecture/README.md` | Replaces the section "Approval" with "Acceptance", and adapts the other passages that describe the same steps, including the status Deprecated. |
| `CONTRIBUTING.md` | Adds the row "ADR acceptance (Déesse itself)" to the authority table. |
| `.github/ISSUE_TEMPLATE/adr.yml` | Changes the numbering hint to "all ADR issues (open and closed)". |

`docs/architecture/decisions/template.md` does not change. It contains no numbering hint, so the template and the form stay synchronized.

## 3. How it works

1. The complete ADR is written as a proposal file in `docs/governance/`.
2. The reviews that the profile requires assess that exact file.
3. The Owner posts one comment on the ADR issue with two separate records: the decision on the ADR, and the implementation authorization for recording it. Both name the commit and the blob.
4. A pull request copies the ADR to its place. Only the status, the dates, and the targets of relative links may differ.

This solves both problems of section 1. The proposal file passes the scope test of the gate. The Owner decides and authorizes while the reviews are current, and the later commit only records the decision.

## 4. Design decisions

| Decision | Reason | Alternative not chosen |
|---|---|---|
| The Owner accepts. | The profile already gives the Owner this power, and only a human can be Owner. | Acceptance by merge. Section 5 of the gate says that merge permission is not authorization. |
| The rule is part of the architecture documentation. | The ADR lifecycle is already there, so the steps are described in one place. | A separate file, as for the metamodel. |
| One comment contains the decision and the authorization as two separate records. | Section 5 of the gate requires an authorization that is separate from the review, and this is one. It does not require a comment of its own. The acceptance alone authorizes nothing. On Issue #103, a missing authorization for such a step needed a later correction. | Two comments for each ADR. |
| One report can cover several ADRs. | The Owner passes the prompts to the reviewers by hand. | One report for each ADR. |
| One decision per ADR. | A part that is rejected must not block a part that is accepted. Example: a portability requirement and the choice of a product. | Accepting parts of an ADR. |
| A closed ADR issue keeps its number. | The lifecycle says that a number is never reused, but its check covers open issues only. | No change. |
| Retiring an ADR needs a retirement ADR. | Ending a decision is also an architecture decision. Until now, the retirement ADR was optional. | The Owner changes the status without a review. |

## 5. Relation to other work

- **The 23 existing ADRs (Issues #19 to #41):** none is accepted or changed. The text of an issue is input for the ADR. Comments on these issues that do not name an exact commit are not counted reviews (profile, point 2). There is no need to process all 23 together. An ADR is written when its decision is needed.
- **Issue #93, proposal v7:** the file and the issue text say "not authorized", because they were written before the authorization. The Owner authorized v7 afterwards, on 2026-12-31, in [this comment](https://github.com/heiko-jakob/deesse/issues/93#issuecomment-8264303455). Section 12 of v7 still lists questions that have to be resolved before implementation. Some of them depend on ADR-0014 (#32) and ADR-0017 (#35). This rule makes it possible to decide these two ADRs. It does not start the migration of v7. If an ADR is accepted before the migration, its status as a source is preserved (v7, section 11). A successor that the migration creates starts as Proposed (v7, section 9.1, step 8).
- **Issue #64:** this rule ends when an accepted governance model names an authority for ADRs.
- **Process metamodel:** this rule is not a decision point and defines no formal process role. The metamodel and its releases do not change.

## 6. Checks done

- The patch applies to the baseline.
- The link check of the repository (lychee 0.25.0, same options as CI) passes with the patch.
- A dry run with dummy ADRs in a local copy covers these cases: accept an ADR; supersede it with a second ADR while another file links to it; reject an ADR from the same commit; leave an ADR from the same commit undecided. The link check passes after each step, no proposal file remains, and the reviewed commit stays reachable from `master`.

## 7. Limitation

The Owner may operate the agents that write and review an ADR. The rule discloses this. The safeguards are the reviews that the profile requires and the recorded reasons. They do not guarantee a review by another model family: under point 4 of the profile, one recorded review by the Owner can replace all missing AI reviews.

## 8. Steps after the review

1. The Owner authorizes this exact version in a comment on Issue #108.
2. A pull request applies the patch and removes the files of v1 and v2 from `docs/governance/`. They stay in the Git history.
3. The Owner merges the pull request. The rule applies from the merge.

## 9. Answers to the reviews of v1

Reviews: [ChatGPT](https://github.com/heiko-jakob/deesse/issues/108#issuecomment-8307083258), [Grok](https://github.com/heiko-jakob/deesse/issues/108#issuecomment-8307086846), [Muse](https://github.com/heiko-jakob/deesse/issues/108#issuecomment-8307092851), [Mistral](https://github.com/heiko-jakob/deesse/issues/108#issuecomment-8307125384), [Copilot](https://github.com/heiko-jakob/deesse/issues/108#issuecomment-8307191233), [Gemini](https://github.com/heiko-jakob/deesse/issues/108#issuecomment-8307382469). The Copilot review names no model family, so it is not counted (profile, point 6). Its finding is answered anyway.

| Finding | Severity | Answer |
|---|---|---|
| ChatGPT F-01, Copilot F-108-01: the decision comment is also the authorization | Major | Changed. The comment now contains two separate records, and record 2 has every item that section 5 of the gate requires. The acceptance authorizes nothing. We do not agree that the gate requires two comments. It says that the authorization is "distinct from review outcome" and sets no rule about other records in the same comment. Also, the pull request that records an ADR does not change `CONTRIBUTING.md` or the issue form. Only the pull request for this proposal does. |
| Grok F-01, Muse F-01: "the Owner authorized" Issue #93 v7 | Major, Minor | Clarified in section 5, with a link to the authorization. The statement was correct. The cited file and issue text are older than the authorization. |
| Mistral F-1, Gemini F-01: the status table says that a retirement ADR is optional | Major, Minor | Corrected. The row Deprecated now requires it while the rule applies. |
| Gemini F-02: changes when an ADR is superseded or retired | Major | Corrected in step 7. It applies only to an accepted ADR and names the index entry and the links in other files. |
| Gemini F-03: the comment does not state the authorized scope | Major | Corrected. Record 2 states the scope, and step 6 covers accepted and rejected ADRs. |
| Gemini F-04: rejecting after `CHANGES REQUESTED` | Minor | Corrected in step 5. The reason for overruling can be that the Owner agrees with the findings and rejects the ADR. |
| Gemini F-05: several ADRs in one commit with different outcomes | Minor | Corrected in step 7. |
| Mistral F-2: the safeguards are overstated | Minor | Corrected in section 7 and in the rule. |
| Mistral F-3: closing an issue without a pull request | Nit | Corrected in step 8. The issue is closed as not planned, which does not complete it. |
| Mistral F-4: one report and the count of model families | Nit | Corrected in step 4. |
| Mistral F-5: where a rejected ADR is listed | Nit | Corrected in step 7. |
| Gemini F-06: successors in the migration of Issue #93 | Nit | Added in section 5. |
