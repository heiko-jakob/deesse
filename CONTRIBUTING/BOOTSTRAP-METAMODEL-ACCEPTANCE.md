# Temporary bootstrap acceptance rule for the process metamodel

**Status:** Temporary bootstrap policy  
**Owning authority:** Heiko Jakob, repository owner and maintainer  
**Basis:** [Issue #12](https://github.com/heiko-jakob/deesse/issues/12), [proposal v1](https://github.com/heiko-jakob/deesse/blob/claude/project-thread-hjwhwc/docs/governance/issue-12-metamodel-acceptance-authority-proposal-v1.md) (commit `716d6ba8d6e0723ed9fff5ff26ad208d38846fe1aeae94efbea000a5f435ed9d`)

## 1. Scope

This is a temporary bootstrap rule for one product of the Déesse repository: the process metamodel specification in `docs/process/metamodel.md`. It covers no other product, no decision point, and no Project that is managed with Déesse. It creates no formal Déesse process role.

## 2. Acceptance authority

Heiko Jakob, repository owner and maintainer, accepts or refuses the specification.

The authority cannot be delegated. An agent or service cannot exercise it. An agent may prepare the record, and the authority posts it from their own account.

## 3. Conditions before a decision

All of these apply to one exact revision, named by commit and Git blob:

1. An independent review of that content ends with `REVIEW PASSED`. The reviewer is not operated or directed by the acceptance authority, and did not write the content.
2. No Blocker or Major finding is open. Each open Minor finding is listed with its disposition.
3. Each acceptance criterion of Issue #12 is assessed as met or not met, with evidence. All are met.
4. Each open design decision in the specification is listed, with whether it blocks acceptance. A decision that the specification requires before acceptance is recorded first.

## 4. Decision record

The decision is a comment on Issue #12 from the authority's own account. It states:

- the file, commit, and blob
- the outcome: `accepted` or `refused`
- the criteria applied and the link to the review
- the rationale and any remaining limitations
- for `refused`, the unmet criteria
- who operated the reviewer, and the authority's own relationship to the authors

A recorded decision is not edited. A correction or a withdrawal is a new comment that refers to it.

## 5. Effect

- `accepted` applies to that exact content only. A changed specification is a proposal again until it is accepted.
- A merge, a review, a label, a closed issue, or repository access is not acceptance.
- Changing the status text in the specification is a separate change. It does not alter the rules, and the record of section 4 states this limit.
- Acceptance does not authorize implementation and does not approve any decision point.

## 6. End of the rule

The rule ends when an accepted governance model, for example from Issue #64, names an acceptance authority for this product. Earlier records stay valid and are not rewritten.

## 7. Disclosed limitation

The acceptance authority also operates the agents that wrote most of the specification, and therefore is not independent of its authors. The safeguard is the independent review in section 3, point 1. It is a condition and cannot be waived by the authority.
