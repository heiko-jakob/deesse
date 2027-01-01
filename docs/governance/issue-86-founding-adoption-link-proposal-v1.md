# Issue #86 — Add founding adoption record to gate Related records (proposal v1)

**Work item:** [#86](https://github.com/heiko-jakob/deesse/issues/86)  
**Proposal revision:** 1  
**Status:** Proposal v1 — preparation artifact only (not implementation and not implementation authorization)  
**Base commit:** `8fc0a54` (`master`)

## Problem / Scope

In `CONTRIBUTING/BOOTSTRAP-REVIEW-GATE.md`, the `## Related records` section currently links:
- Issue #66
- Implementation authorization (comment `8215419679`)
- Proposal v1 (comment `8215357599`)
- Proposal review (comment `8215396353`)

It omits the **founding adoption decision** (comment `8215349855`), which is the authority basis for adopting the temporary bootstrap review gate.

Out of scope:
- Modifying any substantive rule, role, authority, or text outside `## Related records`.
- Changes proposed under `#82` or `#84` (handled in separate proposal files).

## Proposed exact changes

In `CONTRIBUTING/BOOTSTRAP-REVIEW-GATE.md` under `## Related records`, add the missing bullet linking comment `8215349855`:

```markdown
## Related records

- [Issue #66 — bootstrap review gate](https://github.com/heiko-jakob/deesse/issues/66)
- [Founding adoption decision](https://github.com/heiko-jakob/deesse/issues/66#issuecomment-8215349855)
- [Implementation authorization](https://github.com/heiko-jakob/deesse/issues/66#issuecomment-8215419679)
- [Proposal v1](https://github.com/heiko-jakob/deesse/issues/66#issuecomment-8215357599)
- [Proposal review](https://github.com/heiko-jakob/deesse/issues/66#issuecomment-8215396353)
```

## Acceptance criteria coverage

- **#86 AC 1** (*Fixed, or explicitly accepted as-is with rationale*): Satisfied once the link is added to `## Related records`.
- **#86 AC 2** (*Implementation follows #66 gate where it changes Déesse itself*): Satisfied by reviewing this exact Proposal v1 revision and recording separate explicit implementation authorization prior to editing `CONTRIBUTING/BOOTSTRAP-REVIEW-GATE.md`.

## Risk classification and rationale

**Initial classification (Developer):** **Lower-risk**

Rationale:
- Adds a single traceability hyperlink to an already-recorded historical decision comment on Issue #66.
- Does not change rules, governance authority, security/trust boundaries, or behavior.
- The Reviewer may assess or challenge this classification.

## Verification plan

1. Confirm comment ID `8215349855` resolves to the founding adoption decision comment on Issue #66.
2. Run the documentation-links check (`lychee --offline --include-fragments`) across repository Markdown files (external URLs are ignored by `--offline`).
3. Confirm via `git diff` that only the single bullet in `## Related records` changed.

## Participation record

| Actor | Contribution capacity | Scope | Participation |
|---|---|---|---|
| Antigravity (Gemini, operated by Heiko Jakob) | Developer | Draft Proposal v1 artifact for Issue #86 (preparation only; target file unchanged) | Actually performed 2026-12-30 |
