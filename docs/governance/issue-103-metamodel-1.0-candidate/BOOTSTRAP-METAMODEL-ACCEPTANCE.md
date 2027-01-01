# Temporary bootstrap acceptance rule for the process metamodel

**Status:** Temporary bootstrap policy  
**Owning authority:** Heiko Jakob, repository owner and maintainer  
**Basis:** [Issue #12](https://github.com/heiko-jakob/deesse/issues/12), [proposal v1](https://github.com/heiko-jakob/deesse/blob/claude/project-thread-hjwhwc/docs/governance/issue-12-metamodel-acceptance-authority-proposal-v1.md) (commit `716d6ba8d6e0723ed9fff5ff26ad208d38846fe1aeae94efbea000a5f435ed9d`)

## 1. Scope

This is a temporary bootstrap rule for one product of the Déesse repository: the process metamodel. A release of it consists of the content that its release record in `docs/process/releases/` names, together with the M3 release that the record names. It covers no other product, no decision point, and no Project that is managed with Déesse. It creates no formal Déesse process role.

## 2. Acceptance authority

Heiko Jakob, repository owner and maintainer, accepts or refuses the specification.

The authority cannot be delegated. An agent or service cannot exercise it. An agent may prepare the record, and the authority posts it from their own account.

## 3. Conditions before a decision

All of these apply to one exact release, named by the commit and the Git blobs of its release record and of its M3 release. The blobs in the release record fix the remaining content:

1. The reviews that the [Déesse development profile](../docs/process/profiles/deesse.md) requires for High risk are recorded for that content. A review of a proposal counts here if the accepted files have exactly the blobs that it assessed. A later commit that only copies these files does not make it outdated.
2. No Blocker or Major finding is open. Each open Minor finding is listed with its disposition.
3. Each acceptance criterion of the issue under which the release is prepared is assessed as met or not met, with evidence. All are met.
4. Each open design decision in the specification is listed, with whether it blocks acceptance. A decision that the specification requires before acceptance is recorded first.

## 4. Decision record

The decision is a comment on that issue from the authority's own account. It states:

- the release, the commit, and the blobs of the release record and of the M3 release
- the outcome: `accepted` or `refused`
- the criteria applied and the link to the review
- the rationale and any remaining limitations
- for `refused`, the unmet criteria
- who operated the reviewer, and the authority's own relationship to the authors

A recorded decision is not edited. A correction or a withdrawal is a new comment that refers to it.

## 5. Effect

- `accepted` applies to that exact content only. A changed specification is a proposal again until it is accepted in a new release.
- A merge, a review, a label, a closed issue, or repository access is not acceptance.
- After an acceptance, `docs/process/releases/README.md` is updated with a link to the decision. That file is an index and not part of a release.
- Acceptance does not authorize implementation and does not approve any decision point.

## 6. End of the rule

The rule ends when an accepted governance model, for example from Issue #64, names an acceptance authority for this product. Earlier records stay valid and are not rewritten.

## 7. Disclosed limitation

The acceptance authority also operates the agents that wrote most of the specification, and therefore is not independent of its authors. The safeguard is the review requirement in section 3, point 1. The authority's own replacement review and overruling follow the profile.
