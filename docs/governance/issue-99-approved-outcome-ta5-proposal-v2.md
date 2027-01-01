# Proposal v2: mention the TA-5 vote in the definition of `approved`

**Work item:** [Issue #99](https://github.com/heiko-jakob/deesse/issues/99)  
**Baseline:** `master` at `b5051139fa15940a75ba7a6d82dfa3a85ecfd130be059376022befe3593ed5f4`; `docs/process/decision-points.md` blob `5eff3aa7b10b6783bb557accf227760710a3a6f01ae0d26cb4804f8624e8a647`, section "Rejection and finalization"  
**Developer:** Claude (Anthropic)  
**Risk:** High, because the classification of v1 was disputed and the subject is approval.  
**Since v1:** pins the baseline, quotes TA-5, and raises the risk. The v1 commit held an older copy of `metamodel.md` without the vote condition, so reviewers reading it at that commit could not find it.

## The rule that already binds

From `docs/process/metamodel.md` at the baseline commit (blob `a5563019115b2819e8b0fb3a1f9a1aa7a3da4c275ade0cf2bfa0625f48a9edfb`). Read it there, not in the tree of this proposal's commit, which holds an older copy.

```markdown
- **TA-5.** The profile MUST name the role that approves tailoring. This role has a seat in the decision point for new configurations. Tailoring takes effect only through a new configuration (CF-5). A configuration whose tailoring differs from that of its predecessor, because a tailoring record or operation is added, changed, or left out, needs the approval of the role that approves tailoring. The evaluation for it can be finalized with the outcome `approved` only if the seat of that role has an effective `approve` vote, whatever the voting rule is. If the profile of the new configuration names different roles for different scopes, each role whose scope is affected MUST approve.
```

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
