# Proposal v1: record the metamodel acceptance in the status text

**Work item:** [Issue #12](https://github.com/heiko-jakob/deesse/issues/12)  
**Baseline:** `master` at `c691f1d45598367a6e00f0c782bae28bc9626a1c919b41eb505e0902ce43220d`  
**Decision recorded:** [acceptance comment](https://github.com/heiko-jakob/deesse/issues/12#issuecomment-8290687087)  
**Developer:** Claude (Anthropic)  
**Risk:** Lower. Only status wording changes. No rule, identifier, table, or authority changes.

## Limit

The acceptance applies to blob `08bdbe930c52a0992598de56c46b6735769ccceb71a96508a87c861d9734f800` of `docs/process/metamodel.md`. Editing the status text makes a new blob, which is not itself accepted (acceptance rule section 5). The new text therefore names the accepted revision.

## Changes

### `docs/process/metamodel.md`

1. Title: `# Déesse Process Metamodel — Proposal` becomes `# Déesse Process Metamodel`.
2. The whole status block under the title becomes:

```markdown
> **Status: Accepted at an earlier revision.**
>
> Heiko Jakob [accepted](https://github.com/heiko-jakob/deesse/issues/12#issuecomment-8290687087) the content of blob `08bdbe930c52a0992598de56c46b6735769ccceb71a96508a87c861d9734f800` (commit `c691f1d45598367a6e00f0c782bae28bc9626a1c919b41eb505e0902ce43220d`). This file differs from it only in status wording, and this wording is not itself accepted. The specification is not a machine-readable schema or evidence that the described capabilities are implemented. Open design decisions are listed in section 12.
```

3. Section 1: `This proposal specifies a generic process metamodel.` becomes `This document specifies a generic process metamodel.`
4. Section 3, introduction: `are the proposed normative text of this document` becomes `are the normative text of this document`, and `Until the metamodel is accepted, all of them are proposals.` becomes `The status at the top states which revision is accepted.`
5. Section 14: `This document is a conceptual proposal only.` becomes `This document is a conceptual specification only.`

### `docs/process/README.md`

6. The list entry becomes `- [Process metamodel](metamodel.md) — conceptual metamodel; its status states the accepted revision`.
7. `The metamodel document is explicitly a proposal until reviewed and accepted.` becomes `The metamodel document states which revision of it is accepted.`

### `README.md`

8. The "Metamodel status" paragraph becomes:

```markdown
**Metamodel status:** The [process metamodel](docs/process/metamodel.md) is accepted at the revision named in its status ([Issue #12](https://github.com/heiko-jakob/deesse/issues/12)). The `model/metamodel/` layout shown below does not exist yet and is not covered by that acceptance.
```

9. The list entry becomes `- [Process metamodel](docs/process/metamodel.md) *(accepted at the revision named in its status)*`.

## Not changed

The statements in `products.md`, `decision-points.md`, and `activities.md` that their own rules are not an accepted metamodel stay, because the decision covers `metamodel.md` only.

## Verification after implementation

The diff contains only these changes, and the link check passes.
