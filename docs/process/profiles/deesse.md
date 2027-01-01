# Déesse development profile

**Version:** 1  
**Status:** Temporary bootstrap rule  
**Owning authority:** Heiko Jakob, repository owner and maintainer  
**Basis:** [Issue #12](https://github.com/heiko-jakob/deesse/issues/12), [proposal v2](https://github.com/heiko-jakob/deesse/blob/claude/project-thread-hjwhwc/docs/governance/issue-12-pr4-and-deesse-profile-proposal-v2.md) (commit `745fa95509ecb81919007188c4a40a1d781e5e2fb92f8973796fbafc2fb746b6`)

It applies only to work that develops, changes, maintains, or governs Déesse. It is a written bootstrap rule, not a machine-readable or released profile ([Issue #13](https://github.com/heiko-jakob/deesse/issues/13)).

## Roles

| Role | Who can hold it | May |
|---|---|---|
| Owner | A human only | Authorize, accept, merge, overrule, change this profile |
| Developer | Human or AI | Propose and implement |
| Reviewer | Human or AI | Review and issue `REVIEW PASSED` or `CHANGES REQUESTED`, or give a second opinion without a formal outcome |

Current assignment of Owner: Heiko Jakob.

## Reviews required

1. High risk: three counted AI reviews from three different model families, none of them a family that contributed to the change. Lower risk: one counted AI review from a family that did not contribute.
2. An AI review is counted if it assesses the exact commit, states everything in point 5, ends with `REVIEW PASSED` or `CHANGES REQUESTED`, and its family is eligible (point 6). A second opinion without a formal outcome is not counted. Several reviews from one family count once; if they disagree, every `CHANGES REQUESTED` among them still needs point 3.
3. The requirement is met when the counted reviews end with `REVIEW PASSED`, or the Owner has overruled each other outcome with a recorded reason. The Owner can also overrule a `REVIEW PASSED` and refuse.
4. **Replacement.** When fewer AI reviews can be counted than point 1 requires, one recorded review by the Owner replaces all missing ones. The record names how many are missing and why. The requirement can therefore be met with no AI review at all. If the Owner also wrote the change, the record calls it self-review.

## Rules for every AI review

5. It states the service, operator, model and version (or that it is not known), model family, exact commit, rules version, and conflicts, and whether an automatic service ran it under fixed rules or a person directed it. It is recorded as not independent of the Owner if the Owner operates it.
6. **Model family** is the organisation that trained the base model. A fine-tuned, distilled, or renamed model belongs to the family of its base model. An AI reviews only work from another family. Work written only by a human may be reviewed by any family. The pull request or proposal states each authoring family. If an AI wrote a change and its family is not stated, or a reviewer's family is not known, that AI review is not counted.
7. A new commit makes a review outdated. An unavailable AI reviewer, or one that finds no rules, gives "no review": neither a pass nor a refusal.
8. An AI review never accepts, authorizes, or merges. A GitHub "Approve" by an AI records a review outcome only, even if branch protection counts it toward a merge.
9. A change to this profile needs the Owner's own review and acceptance. An AI review alone is not enough.
