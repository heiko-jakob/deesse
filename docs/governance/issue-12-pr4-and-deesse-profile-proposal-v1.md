# Issue #12: rework PR-4 and add a profile for Déesse (proposal v1)

- **Status:** Proposed. The Owner accepted the text as a proposal on 2027-01-01. Preparation artifact only: not reviewed, not implementation authorization, and not implemented.
- **Risk:** High (authority and review rules).
- **Source of direction:** Owner, 2027-01-01. Rework PR-4 to avoid a lockout, add a profile for Déesse, let AIs review, keep the human's final word.

## 1. Where a lockout can come from

PR-4 as written does not forbid AI reviews. Reviewing is not in its list. The risk is elsewhere:

- The bootstrap gate and the acceptance rule require a reviewer that the owner does not operate. Without a second person, High-risk work stops.
- The metamodel does not require that somebody can still approve a configuration change. A configuration with an unsatisfiable rule could never be changed again.

## 2. Metamodel changes (`docs/process/metamodel.md`)

**PR-4, new text:**

> A service or agent principal MAY perform work, verification, and review where the profile permits it, and a review by it MAY satisfy a required review. Issuing a review outcome is not finalizing an evaluation. It MUST NOT vote, accept a product, or approve tailoring. It MUST NOT open or finalize an evaluation unless the profile permits it for that exact function and names an accountable human. A human named by the profile can overrule any outcome of a service or agent, with a recorded reason. The absence or failure of a service or agent MUST NOT prevent a human from performing the function.

**New rule CF-14:**

> Every configuration MUST leave at least one human principal able to approve its successor. A configuration is invalid (CF-6) if its assigned human principals cannot satisfy the decision point for new configurations, including its voting rule and independence constraints. No permission for a service or agent and no independence constraint can remove this.

Open question 3 of section 12 then refers to PR-4 as decided.

**Stricter than today:** today a profile could let an AI vote or accept. The new text never does.

## 3. New profile (`docs/process/profiles/deesse.md`)

**Déesse development profile, version 1.** It applies only to work that develops, changes, maintains, or governs Déesse. It is a written bootstrap rule, not a machine-readable or released profile (Issue #13).

| Role | Who can hold it | May |
|---|---|---|
| Owner | A human only | Authorize, accept, merge, overrule, change this profile |
| Developer | Human or AI | Propose and implement |
| Reviewer | Human or AI | Review and issue `REVIEW PASSED` or `CHANGES REQUESTED`, or give a second opinion without a formal outcome |

Current assignment of Owner: Heiko Jakob.

1. An AI review can satisfy a required review, including High risk, also if the Owner operates the AI. An AI reviews only work from another model family (Owner decision, point 9). For High risk, at least three AI reviews from model families other than the contributor's are required, and a human has the last word (Owner decision). The three come from three different families. A human review can replace a missing one. The record says that it is not independent of the Owner.
2. An AI review never accepts, authorizes, or merges. The Owner reads the outcome and decides.
3. Every AI review states the service, operator, model and version (or that it is not known), exact commit, rules version, and conflicts. It states whether an automatic service ran it under fixed rules or a person directed it.
4. A new commit makes a review outdated.
5. If an AI reviewer is unavailable or finds no rules, the result is "no review". It is not a pass and not a refusal. A human review can always replace an AI review.
6. The Owner can overrule any AI outcome with a recorded reason.
7. A GitHub "Approve" by an AI records a review outcome only, even if branch protection counts it toward a merge. It is never acceptance or authorization.
8. A change to this profile needs the Owner's own review and acceptance. An AI review alone is not enough.
9. **Model families** (the first sentence is the Owner's decision of 2027-01-01):
   - An AI reviews only work from another model family.
   - Work written only by a human may be reviewed by any permitted AI.
   - If several model families wrote a change, the reviewer comes from none of them.
   - The pull request states the authoring model. If an AI wrote a change and its family is not stated, or the reviewer's family is not known, the result is "no review".
   - This profile lists which models belong to which family. The list is still to be written.

## 4. Rules that must change with it

- `CONTRIBUTING/BOOTSTRAP-REVIEW-GATE.md` section 4: owner-operated AI review satisfies High-risk review as set out in the profile. Review by the author's model family does not count.
- `CONTRIBUTING/BOOTSTRAP-METAMODEL-ACCEPTANCE.md` section 3, point 1, and section 7: the same. The Owner still accepts personally.
- `CONTRIBUTING/REVIEWER.md`: point to the profile where it speaks of independence.

## 5. What you give up

For High-risk work, no second person has to look any more. The safeguards are three AI reviews from other model families and your last word.

Three different families must be available besides the contributor's. Where they are not, a human review replaces the missing AI review, so the work does not stop.

## 6. Order of adoption

This change is judged under the **current** rules. It therefore needs one more review by a reviewer you do not operate, and then your authorization. After that, AI reviews count.

## 7. Limits

- One human Owner remains a single point of failure, for example after a lost account. Naming a second human would remove it. This proposal appoints nobody.
- A machine-readable list of permitted reviewers, triggers, and blocking severities is left to Issue #13.

## 8. Origin of the points

From the Reviewer project: two kinds of output, review never accepts, overrule with reason, required review statements, outdated on new commit, automatic service versus directed agent, "no review" on failure, human acceptance for profile changes, and most of the first and last sentences of PR-4. Not taken over yet: the machine-readable file. Added here: CF-14, the ban on AI votes and acceptance in every profile, and keeping "open or finalize an evaluation".

Four further points of the Reviewer project, on the wording above (its view, not an Owner decision):

1. Is a review outcome the finalizing of an evaluation? Answered "no" in PR-4. In the metamodel, an evaluation belongs to a decision point.
2. "The authoring session" is narrow. Replaced by the Owner's model-family rule in section 3, point 9.
3. High risk: human review or two different models. Replaced by the Owner's decision of three AI reviews in section 3, point 1.
4. A GitHub "Approve" is not acceptance. Taken into section 3, point 7.

## 9. Participation

| Actor | Capacity | Scope | Participation |
|---|---|---|---|
| Claude Sonnet 5.6 (operated by Heiko Jakob) | Developer | This draft | Actually performed 2027-01-01 |
