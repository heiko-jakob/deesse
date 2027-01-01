# Issue #12: rework PR-4 and add a profile for Déesse (proposal v2)

- **Status:** Proposed. Preparation artifact only: not reviewed, not implementation authorization, and not implemented.
- **Supersedes:** v1, commit `8562c219705202ffd5d58175011fc385fe167ae65cd5cb94c2ff739fb622074c`, review [CHANGES REQUESTED](https://github.com/heiko-jakob/deesse/issues/12#issuecomment-8283041702).
- **Risk:** High (authority and review rules).
- **Source of direction:** Owner, 2027-01-01. Rework PR-4 to avoid a lockout, add a profile for Déesse, let AIs review, keep the human's final word.

## 1. Where a lockout can come from

PR-4 as written does not forbid AI reviews. Reviewing is not in its list. The risk is elsewhere:

- The bootstrap gate and the acceptance rule require a reviewer that the owner does not operate. Without a second person, High-risk work stops.
- The metamodel does not require that somebody can still approve a configuration change. A configuration with an unsatisfiable rule could never be changed again.

## 2. Metamodel changes (`docs/process/metamodel.md`)

**PR-4, new text:**

> A service or agent principal MAY perform work, verification, and review where the profile permits it, and a review by it MAY satisfy a required review. Issuing a review outcome is not finalizing an evaluation. A service or agent principal MUST NOT vote, finalize an evaluation, accept a product, or approve tailoring, and no profile can permit it. It MAY open an evaluation only if the profile permits it and names an accountable human. A human named by the profile can overrule any review outcome of a service or agent, with a recorded reason. The absence or failure of a service or agent MUST NOT prevent a human from performing any function.

**New rule CF-14:**

> Every configuration MUST leave at least one human principal able to approve its successor. A configuration is invalid (CF-6) if its assigned human principals cannot satisfy the decision point for new configurations, including its voting rule and independence constraints. No permission for a service or agent and no independence constraint can remove this.

Open question 3 of section 12 then refers to PR-4 as decided.

**Stricter than today:** today a profile could let an AI vote, finalize, or accept. The new text never does.

## 3. New profile (`docs/process/profiles/deesse.md`)

**Déesse development profile, version 1.** It applies only to work that develops, changes, maintains, or governs Déesse. It is a written bootstrap rule, not a machine-readable or released profile (Issue #13).

| Role | Who can hold it | May |
|---|---|---|
| Owner | A human only | Authorize, accept, merge, overrule, change this profile |
| Developer | Human or AI | Propose and implement |
| Reviewer | Human or AI | Review and issue `REVIEW PASSED` or `CHANGES REQUESTED`, or give a second opinion without a formal outcome |

Current assignment of Owner: Heiko Jakob.

**Reviews required**

1. High risk: three counted AI reviews from three different model families, none of them a family that contributed to the change. Lower risk: one counted AI review from a family that did not contribute.
2. An AI review is counted if it assesses the exact commit, states everything in point 5, ends with `REVIEW PASSED` or `CHANGES REQUESTED`, and its family is eligible (point 6). A second opinion without a formal outcome is not counted. Several reviews from one family count once; if they disagree, every `CHANGES REQUESTED` among them still needs point 3.
3. The requirement is met when the counted reviews end with `REVIEW PASSED`, or the Owner has overruled each other outcome with a recorded reason. The Owner can also overrule a `REVIEW PASSED` and refuse.
4. **Replacement.** When fewer AI reviews can be counted than point 1 requires, one recorded review by the Owner replaces all missing ones. The record names how many are missing and why. The requirement can therefore be met with no AI review at all. If the Owner also wrote the change, the record calls it self-review.

**Rules for every AI review**

5. It states the service, operator, model and version (or that it is not known), model family, exact commit, rules version, and conflicts, and whether an automatic service ran it under fixed rules or a person directed it. It is recorded as not independent of the Owner if the Owner operates it.
6. **Model family** is the organisation that trained the base model. A fine-tuned, distilled, or renamed model belongs to the family of its base model. An AI reviews only work from another family. Work written only by a human may be reviewed by any family. The pull request or proposal states each authoring family. If an AI wrote a change and its family is not stated, or a reviewer's family is not known, that AI review is not counted.
7. A new commit makes a review outdated. An unavailable AI reviewer, or one that finds no rules, gives "no review": neither a pass nor a refusal.
8. An AI review never accepts, authorizes, or merges. A GitHub "Approve" by an AI records a review outcome only, even if branch protection counts it toward a merge.
9. A change to this profile needs the Owner's own review and acceptance. An AI review alone is not enough.

## 4. Rules that must change with it

"Profile" links to `docs/process/profiles/deesse.md`.

**`CONTRIBUTING/BOOTSTRAP-REVIEW-GATE.md` section 4, subsection "Independence and risk".** The new subsection replaces the whole old one, including "implementation is blocked" and the paragraph on lower-risk second opinions:

> ### Reviewers and risk
>
> The Déesse development profile sets who reviews and how many reviews are needed. Self-review must be recorded as self-review and must never be represented as independent. A review by an AI that the owning authority operates is recorded as not independent and counts as the profile sets out. High-risk includes at least security or trust boundaries, authorization, safety, irreversible data changes, material architecture decisions, and changes to governance authority. Where fewer AI reviews can be counted than the profile requires, one recorded review of the owning authority replaces the missing ones, and implementation is not blocked. For `review-passed`, every counted review ends with `REVIEW PASSED` or has been overruled by the owning authority with a recorded reason.

In "Risk classification", the last sentence becomes: "A lower-risk classification must not be used to avoid the review requirements for High risk."

**`CONTRIBUTING/REVIEWER.md`, bootstrap section.** The third and fourth bullets become:

> - Disclose operating relationships, conflicts, model family, and independence limitations.
> - Apply the Déesse development profile to decide whether a review counts. Do not refuse to recommend proceeding only because a review that counts under the profile is not independent of the owning authority.

**`CONTRIBUTING/DEVELOPER.md`, point 5 of the implementation conditions.** The last sentence becomes: "High-risk work requires the reviews that the Déesse development profile sets out."

**`CONTRIBUTING/BOOTSTRAP-METAMODEL-ACCEPTANCE.md`.** Section 3, point 1, becomes: "The reviews that the Déesse development profile requires for High risk are recorded for that content." In section 7, the last two sentences become: "The safeguard is the review requirement in section 3, point 1. The authority's own replacement review and overruling follow the profile." The Owner still accepts personally.

## 5. What you give up

For High-risk work, no second person has to look any more. Where AI reviewers are unavailable, your review alone is enough, also for your own work. That avoids a lockout and removes any outside check in that case.

## 6. Order of adoption

This change is judged under the **current** rules. It therefore needs one more review by a reviewer you do not operate, and then your authorization. After that, AI reviews count.

## 7. Limits

- One human Owner remains a single point of failure, for example after a lost account. Naming a second human would remove it. This proposal appoints nobody.
- A tool that does not say which model it used cannot give a counted AI review.
- A machine-readable list of permitted reviewers, triggers, and blocking severities is left to Issue #13.

## 8. Findings of the v1 review

| Finding (Major) | Correction |
|---|---|
| A permitted AI could finalize an evaluation and so approve | PR-4 forbids voting and finalizing in every profile |
| Family mapping and replacement rule were not determinate | Section 3: definition of family, counting rules, one Owner review replaces all missing ones (Owner decision) |
| Old High-risk rules still blocked | Section 4 gives the exact replacement text, also for the Developer guide, which the review did not name |

Owner decisions of 2027-01-01 in this text: let AIs review with the human's final word; AI reviews only another family's work; at least three AI reviews from other families for High risk; three different families; human replacement; one Owner review covers all missing ones. Several points on review statements and outcomes come from the Reviewer project.

## 9. Participation

| Actor | Capacity | Scope | Participation |
|---|---|---|---|
| Claude Sonnet 5.6 (operated by Heiko Jakob) | Developer | Proposal v1 and v2 | Actually performed 2027-01-01 |
| GitHub Copilot, Auto mode (operated by Maximilian Gerhard Jakob) | Reviewer | Proposal v1 | Actually performed 2027-01-01 |
