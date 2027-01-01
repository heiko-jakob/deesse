# Issue #12: corrections from the metamodel reviews (proposal v2)

- **Status:** Proposed. Preparation artifact only: not reviewed, not implementation authorization, and not implemented.
- **Supersedes:** v1, commit `c3fb1ad8535a0c0161cb0a658390609a9383bfccbf4d5ce6cfd201051be6135c`: Muse and Grok passed it; ChatGPT, Mistral, and Kimi requested changes.
- **Reviewed content:** commit `291b2f8540e849fbbffc21e22f707f8a3a85ec4a9c91dd992716bcb1bbb624b0`, `docs/process/metamodel.md` blob `f948ea65b2848f8b3177b31837d7ed1d6ad05ec8445f3eef8a2e5bc74ea587b7`
- **Reviews on [Issue #12](https://github.com/heiko-jakob/deesse/issues/12):** Muse (Meta) passed; Mistral and Kimi (Moonshot AI) requested changes.
- **Risk:** High (authority, review rules, metamodel semantics).

## 1. Corrections for the Major findings

**1. Result words of reviews and verifications** (Kimi F-01)

LC-10 becomes:

```markdown
- **LC-10.** A verification or review record is created when the assessment is finished. The progress of the assessment is the state of the task that performs it. A verification record has a result for each subject (EV-4). A review record has one outcome from [Review records](decision-points.md#review-records).
```

In `products.md`, the sentence "Rejection is an outcome of a ReviewRecord, VerificationRecord, AcceptanceRecord, or DecisionRecord." becomes:

> A rejection is recorded by the record that judged the revision: a ReviewRecord (`changes-requested` or `rejected`), a VerificationRecord (`failed`), an AcceptanceRecord (`refused`), or a DecisionRecord (`rejected`).

**2. Old independence rule** (Kimi F-02), in `decision-points.md`

The sentence beginning "An owner-operated second opinion is evidence only" becomes:

```markdown
Whether a review counts toward the High-risk requirement of the [bootstrap review gate](../../CONTRIBUTING/BOOTSTRAP-REVIEW-GATE.md) is set by the [Déesse development profile](profiles/deesse.md). Counting a review does not change its independence classification. The profile's `REVIEW PASSED` is the outcome `passed`, and `CHANGES REQUESTED` is `changes-requested`.
```

In the `passed` row of the outcome table, "subject to the High-risk independent-review requirement and complete evidence under section 4 of the Gate" becomes "subject to the review requirements of the Déesse development profile and complete evidence under section 4 of the Gate".

**3. Tailoring approval can be outvoted or skipped** (Kimi F-03; v1 findings Kimi M-01 and M-02). Added to TA-5:

> A configuration whose tailoring differs from that of its predecessor, because a tailoring record or operation is added, changed, or left out, needs the approval of the role that approves tailoring. The evaluation for it can be finalized with the outcome `approved` only if the seat of that role has an effective `approve` vote, whatever the voting rule is. If the profile of the new configuration names different roles for different scopes, each role whose scope is affected MUST approve.

Added to CF-11, so that a first configuration never needs a seat that the system project does not have:

> The configuration that it approves contains no tailoring records. Tailoring needs a later revision under CF-5.

**4. Project lifecycle status without states** (Kimi F-05)

In CF-1, "context attributes, and a lifecycle status" becomes "and context attributes", and this is added:

> This version of the metamodel defines no project lifecycle. Whether a project can have M0 records follows from CF-3.

New open design decision: "Does a project need its own lifecycle?", affected rules CF-1 and LC-1, needed before a profile uses project states. The project states in the root README stay an illustration of the target model.

**5. Missing table row** (Mistral F-1). Added to the table in section 5:

> | Review record | instantiates | Review definition version | 0..1; 1 if the configuration requires the review | 0..* |

## 2. Required products of a decision point (Kimi F-04)

v1 called this a wording problem. ChatGPT, Mistral, and Kimi showed that it is not. The cardinality changes.

In the table of section 5, the row "Decision-point definition | requires | …" becomes:

> | Decision-point definition | requires | Product definition with a required state, or evidence type | 0..* | 0..* |

DP-1 becomes:

> - **DP-1.** A `DecisionPointDefinition` contains its conditions, the required state of each required product definition, the required evidence types, the role seats, and the voting rule. It has at least one condition, required product definition, or required evidence type. It names definitions and never project records.

## 3. Minor findings and Nits

| Finding | Disposition |
|---|---|
| `operational-approval` listed as a product type (Kimi F-06, Mistral F-3) | Remove the row from the product type table in `products.md`. In section 11.1, replace `, but [Products](products.md) still lists it as a product type. Changing that is a follow-up.` with `.` |
| Cycle resolution names no operation (Kimi F-07; v1 findings of Kimi, ChatGPT, and Mistral) | See below the table |
| Decided items listed as open (Kimi F-08, Mistral F-2) | Rows 3 and 4 move, with their numbers, to a separate table "Decided" in section 12. The new open decision of item 4 is appended to the open table as row 5: `| 5 | Does a project need its own lifecycle? | CF-1, LC-1 | Before a profile uses project states |` |
| Missing full stops in the glossary (Muse, Mistral F-4) | Add them |
| Origin of a review or verification record (Mistral F-5) | No change: a task belongs to an activity execution, and the execution results in the record |
| Bootstrap activities have no responsible role (Muse) | No change here: the metamodel states this, and Issue #13 assigns the role |

**Cycle resolution.** In CO-3, the effect of `adapt` "The named attributes change, and the identifier is kept" becomes "The named attributes or declared relationships change, and the identifier is kept". In CO-5, the resolution "Remove a dependency" becomes "Remove a dependency with an `adapt` operation. If CO-3 does not permit it, composition fails (CO-7)."

## 4. Implementation scope

Only `docs/process/metamodel.md`, `docs/process/products.md`, and `docs/process/decision-points.md`, as stated above. A change of the metamodel needs a new review of the new revision before any acceptance.

## 5. Order

Under the [Déesse development profile](../process/profiles/deesse.md): three counted AI reviews from families other than Anthropic (for example Meta, Mistral, Moonshot AI, xAI, and OpenAI), then the Owner's authorization.

## 6. Participation

| Actor | Capacity | Scope | Participation |
|---|---|---|---|
| Claude Sonnet 5.6 (Anthropic; operated by Heiko Jakob) | Developer | Proposal v1 and v2; all wording | Actually performed 2027-01-01 |
| Muse Spark (Meta); Mistral `mistral-5-0-nano`; Kimi K3.2 Flash (Moonshot AI); Grok 4.7 (xAI); ChatGPT GPT-6 (OpenAI) | Reviewer | Reviews of the metamodel (first three) and of v1 (all five); their suggested fixes informed this proposal | Actually performed 2027-01-01 |
