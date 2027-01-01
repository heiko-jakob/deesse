# Proposal v1: mention the TA-5 vote in the definition of `approved`

**Work item:** [Issue #99](https://github.com/heiko-jakob/deesse/issues/99)  
**Baseline:** `master`, file `docs/process/decision-points.md`, section "Rejection and finalization"  
**Developer:** Claude (Anthropic)  
**Risk:** Lower. It adds a reference to a rule that already binds (TA-5 in `metamodel.md`). It changes no rule, vote, role, or authority. Because the subject is approval, a reviewer is asked to challenge this classification.

## Change

One list item is replaced. Nothing else changes.

Before:

```markdown
- `approved`: the configured threshold is met, no effective veto remains, all required prerequisites are evaluable, and the finalizer has valid authority.
```

After (the link is relative to `docs/process/`):

```markdown
- `approved`: the configured threshold is met, no effective veto remains, all required prerequisites are evaluable, and the finalizer has valid authority. For a configuration whose tailoring differs from that of its predecessor, every `approve` vote that [TA-5](metamodel.md#82-tailoring-and-applicability) requires must also be effective.
```

## Effect on the accepted metamodel

`docs/process/metamodel.md` is not edited.

## Verification after implementation

The diff contains only this line, and the link check passes.
