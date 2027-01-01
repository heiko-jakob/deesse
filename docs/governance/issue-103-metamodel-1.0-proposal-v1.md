# Issue #103 — Process metamodel release 1.0: solution proposal v1

**Work item:** [Issue #103](https://github.com/heiko-jakob/deesse/issues/103)
**Revision:** v1 (this file, together with the candidate files in section 3)
**Status:** `solution-proposed`. Not reviewed. Not authorized.
**Baseline:** `master` at commit `c23e0750d50c0368505e5e3ce53167b41c4f5d371ba6e1f963dc88343d189471`
**Author:** Claude Opus 5.6 (model family Anthropic), Developer capacity, operated by the Owner.
**Authoring families:** Anthropic and OpenAI. This proposal and its changes were written by an Anthropic model. The release as a whole also contains text from the first metamodel draft, which ChatGPT (OpenAI) wrote ([PR #52](https://github.com/heiko-jakob/deesse/pull/52)). The reviews are also meant to cover the accepted content, so both families count as authors, as in the acceptance under Issue #12. The normative sections of the other four files come from Anthropic models only, according to the commit history. Older parts of those files, such as the bootstrap catalogues, have no recorded model family. They do not belong to the release and are not changed here.
**Risk:** High. The change affects who may approve configurations, what overrules a review, and what the acceptance rule covers ([gate](../../CONTRIBUTING/BOOTSTRAP-REVIEW-GATE.md), section 4).
**Reviews needed:** three counted AI reviews from three model families other than Anthropic and OpenAI ([Déesse development profile](../process/profiles/deesse.md), points 1 to 4).

## 1. Goal

The metamodel accepted under Issue #12 has no version and cannot be named completely by a profile. This proposal closes six gaps and prepares release 1.0. The Owner decided on 2027-01-01 to give the number only after these fixes.

## 2. Changes

| No. | Gap | Change | Where |
|---|---|---|---|
| G1 | No M3 release exists, although CF-2 and the modelling levels require one. | A small M3 release of its own, without reference to a MOF edition. This settles design decision 1. | `m3.md`, metamodel section 12 |
| G2 | The metamodel has no identity, and the acceptance covers one file, although binding rules stand in four others. | New rule ID-14 and a release record with the identity, the M3 release, and the digest of five files. The acceptance rule covers the whole release. | Metamodel ID-14, `process-metamodel-1.0.md`, acceptance rule |
| G3 | PR-4 permits overruling an agent's review, but no rule states the effect. | An overrule is a linked event with one of two effects. It cannot set aside a correct finding. | `decision-points.md`, "Overruling a review outcome"; `products.md`, evidence rules; PR-4 |
| G4 | `second-opinion` and `self-review` are not defined. | Three definitions and their order | `decision-points.md`, "Independence dimensions and aggregation" |
| G5 | [Issue #102](https://github.com/heiko-jakob/deesse/issues/102): a cycle can open or resume although a seat that TA-5 requires is vacant. | Such a seat must have a designated voter under every rule. | `decision-points.md`, opening and changes during a cycle |
| G6 | Nobody can take over if all approvers are permanently gone. | New rule CF-15: a limited, recorded recovery that changes only role assignments | Metamodel CF-15, CF-5, CF-12, configuration lifecycle |

PR-4 also changes from "a human named by the profile" to "a human who holds the role that the profile names", because a profile names roles and no persons (LV-5).

**G6 was a choice of the Owner.** On 2027-01-01, the Owner chose to allow a limited recovery instead of stating that none exists.

Everything else in the rules is unchanged. The version is 1.0 because no earlier version exists. ID-7 therefore does not apply to these changes.

## 3. Exact text

The candidate files contain the complete new text. They are proposal evidence and have no effect where they stand. After authorization, each is copied byte for byte to its target, so the reviewed blob and the final blob are the same. Links in them are written for the target location.

| Candidate in `issue-103-metamodel-1.0-candidate/` | Target | Blob |
|---|---|---|
| `metamodel.md` | `docs/process/metamodel.md` | `26501f4e145d541bf75f6d8b1b9ed0b7d7a4e1592514628b0531735fe7d51bb0` |
| `README.md` | `docs/process/README.md` | `1ce7c881308d2e3156f6073c0cce3714425b6cbe40def33888d108e587091b4a` |
| `activities.md` | `docs/process/activities.md` | `8a06db7ed495d348893defd684fb547f947e5200e9b2c5e675f19e4161cca810` |
| `products.md` | `docs/process/products.md` | `7b77a7c2b1722daed06831a18c30bf03f9009f7525f59c197404d8f6ff04ae1b` |
| `decision-points.md` | `docs/process/decision-points.md` | `30abcbf4d8c6bc4b95607c8caf762af1bc1ffc152718dbb03b43b3de8fd62e67` |
| `m3.md` | `docs/process/m3.md` | `91b4ee594d1babcf255c579e71ea4050658275b1bd967a4657ec8b7444df64b1` |
| `process-metamodel-1.0.md` | `docs/process/releases/process-metamodel-1.0.md` | `09db2fbf7460fe23e180617214e20405af783e8d292efbf15cfb5352f41f7063` |
| `releases-README.md` | `docs/process/releases/README.md` | `98255cc269357409f11155d715476d7c4e2c11749f284ad867765168ffd35ec0` |
| `BOOTSTRAP-METAMODEL-ACCEPTANCE.md` | `CONTRIBUTING/BOOTSTRAP-METAMODEL-ACCEPTANCE.md` | `98f4e67bd7918dfd37eea808e883b7e1affec73105cff7d9257eba3158dbc6dd` |

To see the changes, compare each candidate with its target at the baseline. For example: `git diff c23e075:docs/process/metamodel.md <commit>:docs/governance/issue-103-metamodel-1.0-candidate/metamodel.md`

Two sentences outside these files also change:

- `CONTRIBUTING.md`, row "Formal product acceptance": "Process metamodel specification" becomes "Process metamodel releases".
- Root `README.md`, "Metamodel status": the sentence on the accepted revision becomes a link to `docs/process/releases/README.md`.

## 4. Steps after the reviews

1. The Owner authorizes the implementation on Issue #103.
2. A pull request copies the files and changes the two sentences. The blobs are compared with section 3.
3. The Owner accepts the release in a comment on Issue #103, under the changed acceptance rule. The reviews of this proposal assessed the same blobs, so they are reviews of the accepted content.
4. The index in `docs/process/releases/README.md` gets the status "Accepted" and a link to that comment.
5. Issue #102 is closed. Issue #13 continues with the release record as its M2 reference.

If a candidate has to change, a new revision and new reviews are needed.

## 5. Limits and points left open

- Design decisions 2 (phases) and 5 (project lifecycle) stay open. They affect later profiles only.
- The metamodel cannot check whether an approver is really unavailable (note to CF-15).
- The M3 vocabulary is deliberately small. Issue #93 refers to a shared M3 foundation and can use this release. Its own metamodel is not decided here.
- Some wording differences remain, for example `not-evaluable` for an open evaluation in `products.md`. They change no result.
- Nothing here is implemented as software.

## 6. Verification

| Check | State |
|---|---|
| Every link and anchor in the candidates resolves at the target location | Done for this revision, with a script |
| The digests in the release record match the candidates | Done for this revision, with a script |
| The merged files have the blobs of section 3 | After the merge |
| The acceptance criteria of Issue #103 | Assessed by the reviews and in the acceptance decision |

## 7. Revision identity

Reviews bind to the commit named in the review request, to the blob of this file, and to the blobs in section 3.
