# Issue #12: who formally accepts the process metamodel (proposal v1)

- **Work items:** [Issue #12](https://github.com/heiko-jakob/deesse/issues/12), related to [Issue #64](https://github.com/heiko-jakob/deesse/issues/64)
- **Proposal revision:** 1
- **Status:** Proposed. Preparation artifact only: not reviewed, not implementation, not implementation authorization, not an appointment, and not acceptance of anything.
- **Risk:** High (governance authority, [bootstrap review gate](../../CONTRIBUTING/BOOTSTRAP-REVIEW-GATE.md) section 4)

## 1. Problem

Formal product acceptance is `undefined` ([CONTRIBUTING](../../CONTRIBUTING.md#current-authority-boundaries)). The [process metamodel](../process/metamodel.md) is merged and reviewed, but it stays a proposal, and Issue #12 cannot be completed. Issue #13 builds on it.

## 2. Proposed rule

The text in this section is the proposed content of a new file, `CONTRIBUTING/BOOTSTRAP-METAMODEL-ACCEPTANCE.md`.

### 2.1 Scope

This is a temporary bootstrap rule for one product of the Déesse repository: the process metamodel specification in `docs/process/metamodel.md`. It covers no other product, no decision point, and no Project that is managed with Déesse. It creates no formal Déesse process role.

### 2.2 Acceptance authority

Heiko Jakob, repository owner and maintainer, accepts or refuses the specification.

The authority cannot be delegated. An agent or service cannot exercise it. An agent may prepare the record, and the authority posts it from their own account.

### 2.3 Conditions before a decision

All of these apply to one exact revision, named by commit and Git blob:

1. An independent review of that content ends with `REVIEW PASSED`. The reviewer is not operated or directed by the acceptance authority, and did not write the content.
2. No Blocker or Major finding is open. Each open Minor finding is listed with its disposition.
3. Each acceptance criterion of Issue #12 is assessed as met or not met, with evidence. All are met.
4. Each open design decision in the specification is listed, with whether it blocks acceptance. A decision that the specification requires before acceptance is recorded first.

### 2.4 Decision record

The decision is a comment on Issue #12 from the authority's own account. It states:

- the file, commit, and blob
- the outcome: `accepted` or `refused`
- the criteria applied and the link to the review
- the rationale and any remaining limitations
- for `refused`, the unmet criteria
- who operated the reviewer, and the authority's own relationship to the authors

A recorded decision is not edited. A correction or a withdrawal is a new comment that refers to it.

### 2.5 Effect

- `accepted` applies to that exact content only. A changed specification is a proposal again until it is accepted.
- A merge, a review, a label, a closed issue, or repository access is not acceptance.
- Changing the status text in the specification is a separate change. It does not alter the rules, and the record of section 2.4 states this limit.
- Acceptance does not authorize implementation and does not approve any decision point.

### 2.6 End of the rule

The rule ends when an accepted governance model, for example from Issue #64, names an acceptance authority for this product. Earlier records stay valid and are not rewritten.

## 3. Disclosed limitation

The acceptance authority also operates the agents that wrote most of the specification, and therefore is not independent of its authors. The safeguard is the independent review in section 2.3, point 1. It is a condition and cannot be waived by the authority.

## 4. Alternatives not proposed

| Alternative | Why not |
|---|---|
| The independent reviewer also accepts | One person would assess and decide. The reviewer has not been given project authority. |
| A second person accepts | No such person is designated in the repository. |
| Wait for the governance model of Issue #64 | Issues #12 and #13 stay blocked for an unknown time. |

## 5. Implementation after review and authorization

The later change may edit only:

1. the new file `CONTRIBUTING/BOOTSTRAP-METAMODEL-ACCEPTANCE.md`
2. the row "Formal product acceptance" in `CONTRIBUTING.md`, which then names this rule for the metamodel and keeps `undefined` for everything else
3. in `docs/process/metamodel.md`, gap 2 in section 15 and open question 4 in section 12, which then refer to this rule

Point 3 changes the specification. The review required by section 2.3 therefore has to cover the revision after this change.

Before implementation, an independent reviewer has to pass this exact proposal revision, and Heiko Jakob has to authorize its implementation.

## 6. Still open after this rule

- Question 3 of the specification: is the default of rule PR-4 for agents and services right for Déesse? The specification asks for an owner decision before acceptance.
- The release authority for definitions, which is moved to Issue #13.
- Acceptance of any other product.

## 7. Participation record

| Actor | Contribution capacity | Scope | Participation |
|---|---|---|---|
| Claude Sonnet 5.6 (Anthropic; operated by Heiko Jakob) | Developer | This proposal | Actually performed 2027-01-01 |
