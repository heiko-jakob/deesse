# Issue #103 — Process metamodel release 1.0: solution proposal v3

**Work item:** [Issue #103](https://github.com/heiko-jakob/deesse/issues/103)
**Revision:** v3 (this file, together with the candidate files in section 3). It replaces v2 at commit `3439ccd767cf3b12807387e289ecd82f1e944a873d476419853b238efc28e29b`. Sections 8 and 9 answer the reviews of v1 and v2. Compared with v2, only four rules of the metamodel (CF-11, CF-15, LC-7, ID-12) and the digests change.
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

### All other changes to normative text

- **PR-4:** "a human named by the profile" becomes "a human who holds the role that the profile names", because decision points name roles and never principals (CF-11).
- **CF-11, CF-13, and LC-7:** all three now take the recovery into account. This is part of G6.
- **ID-12:** the written syntax also has to express ID-14. This is part of G2.
- **Status sentences** at the start of the normative sections in `README.md`, `activities.md`, `products.md`, and `decision-points.md`, and in section 3 of the metamodel: "not an accepted process metamodel" becomes a link to the releases index. This is part of G2.
- **`README.md`, "Modelling levels":** M2 pins its M3 release "in its release record (ID-14)". This is part of G2.
- **Precedence:** the release record says that `metamodel.md` applies if two normative sections contradict each other. This is part of G2.
- **Acceptance rule:** it names a release instead of one file, and its conditions and the content of the decision record are adapted to that. It also says when a review of a proposal counts for the accepted files. This is part of G2.
- **`products.md`, "Acceptance record":** two sentences are removed. They said that Déesse has no acceptance authority for its own products. That is a fact about this repository, not a rule of the metamodel, and `CONTRIBUTING.md` already states it.
- **`products.md`, stale evidence:** a review that was overruled as not counting is stale. This is part of G3.

**G6 was a choice of the Owner.** On 2027-01-01, the Owner chose to allow a limited recovery instead of stating that none exists.

Everything else in the normative sections is unchanged. The version is 1.0 because no earlier version exists. ID-7 therefore does not apply to these changes.

## 3. Exact text

The candidate files contain the complete new text. They are proposal evidence and have no effect where they stand. After authorization, each is copied byte for byte to its target, so the reviewed blob and the final blob are the same. Links in them are written for the target location.

| Candidate in `issue-103-metamodel-1.0-candidate/` | Target | Blob |
|---|---|---|
| `metamodel.md` | `docs/process/metamodel.md` | `aaf124d22d406eb4967b1e8d5e62a7cff99d8edf8a12de7bb29dbe91506fccd8` |
| `README.md` | `docs/process/README.md` | `1ce7c881308d2e3156f6073c0cce3714425b6cbe40def33888d108e587091b4a` |
| `activities.md` | `docs/process/activities.md` | `8a06db7ed495d348893defd684fb547f947e5200e9b2c5e675f19e4161cca810` |
| `products.md` | `docs/process/products.md` | `c28be8d532fb69726a23853f256f6e1b123a9f3321d4ac67f24769722a805a11` |
| `decision-points.md` | `docs/process/decision-points.md` | `4126ba581d5bea6d091d7253de29117bf56e4e9386b1dfe280a0ebb070d95743` |
| `m3.md` | `docs/process/m3.md` | `0a09c42f6725c227962b40f52988d6e5d8168835930a558de9975fb4da1e3606` |
| `process-metamodel-1.0.md` | `docs/process/releases/process-metamodel-1.0.md` | `820b35e8ea1114a433a9905ef4251cee4b2e2a303d0d395fd38b79233832d4b4` |
| `releases-README.md` | `docs/process/releases/README.md` | `98255cc269357409f11155d715476d7c4e2c11749f284ad867765168ffd35ec0` |
| `BOOTSTRAP-METAMODEL-ACCEPTANCE.md` | `CONTRIBUTING/BOOTSTRAP-METAMODEL-ACCEPTANCE.md` | `1dcdc4ae0a36cf912cac6bae7be602624d98b3be7298dc6a914107e9e54d2261` |

To see the changes, compare each candidate with its target at the baseline. For example: `git diff c23e075:docs/process/metamodel.md <commit>:docs/governance/issue-103-metamodel-1.0-candidate/metamodel.md`

Three lines outside these files also change. They are not part of the release:

- `CONTRIBUTING.md`, row "Formal product acceptance": "Process metamodel specification" becomes "Process metamodel releases".
- Root `README.md`, "Metamodel status": the first sentence becomes `[Metamodel releases](docs/process/releases/README.md) states which release of the [process metamodel](docs/process/metamodel.md) is accepted.` In the second sentence, "is not covered by that acceptance" becomes "is not part of any release".
- Root `README.md`, list of documents: `*(accepted at the revision named in its status)*` after the link to the process metamodel becomes `*([releases](docs/process/releases/README.md))*`.

## 4. Steps after the reviews

1. The Owner authorizes the implementation on Issue #103.
2. A pull request copies the files and changes the three lines. The blobs are compared with section 3.
3. The Owner accepts the release in a comment on Issue #103, under the changed acceptance rule. The reviews of this proposal assessed the same blobs, so they are reviews of the accepted content.
4. The index in `docs/process/releases/README.md` gets the status "Accepted" and a link to that comment.
5. Issue #102 is closed. Issue #13 continues with the release record as its M2 reference.

If a candidate has to change, a new revision and new reviews are needed.

## 5. Limits and points left open

- Design decisions 2 (phases) and 5 (project lifecycle) stay open. They affect later profiles only.
- The metamodel cannot check whether an approver is really unavailable (note to CF-15). Whoever administers the installation could claim it falsely. The Owner's choice of a limited recovery accepts this. The act is permanently visible and changes only role assignments.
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

## 8. Answers to the reviews of v1

Three counted reviews assessed v1: [Grok](https://github.com/heiko-jakob/deesse/issues/103#issuecomment-8293301887) (`REVIEW PASSED`), [Mistral](https://github.com/heiko-jakob/deesse/issues/103#issuecomment-8293341314) (`REVIEW PASSED`), and [Muse](https://github.com/heiko-jakob/deesse/issues/103#issuecomment-8293358335) (`CHANGES REQUESTED`).

| Finding | Severity | Answer |
|---|---|---|
| Muse F-01: old status text in `decision-points.md` | Major | Correct. The text is replaced. A similar sentence in `products.md` is removed. |
| Muse F-02: recovery of other projects cannot be carried out as written | Major | Correct. CF-15 now states the subject, the conditions, and the seats, and that the system project is recovered first. |
| Muse F-03: a false claim of unavailability is possible | Minor | Accepted as a limit (section 5). A mandatory waiting period would add no check that the metamodel can rely on. |
| Muse F-04, Mistral F3: owner of the M3 namespace, type of the digest, precedence | Minor | Corrected in `m3.md`, the release record, and section 2. |
| Muse F-05: effect of an overrule on a `verified` product | Minor | Corrected in `decision-points.md` and `products.md`. |
| Muse F-06: later steps are still open | Minor | No change needed. The index says "Proposed" until the acceptance. |
| Mistral F1: list of changes is incomplete | Minor | Corrected in section 2. |
| Mistral F2: CF-13 does not mention the recovery | Minor | Corrected. |
| Mistral F4: changes outside the candidates are not exact | Minor | Corrected in section 3, with the third line. |
| Mistral F5: "must" in sections outside the release | Minor | The release record now says that these sentences are repository conventions. |
| Mistral F6: wrong rule cited | Nit | Corrected to CF-11. |
| Mistral F7: scope of "cannot be overruled" | Nit | Corrected. |
| Mistral F8: a new commit makes a review outdated | Nit | The acceptance rule now covers the copy of unchanged files. |
| Found by the author while correcting F-02: v1 permitted a recovery only if all needed approvers were gone, and only the lost project's own roles could prepare it for another project | Major | Corrected in CF-15 and the configuration lifecycle. The loss of one needed approver is enough, and a role of the system project can prepare the recovery. |
| Grok F1: unavailability cannot be checked | Nit | No change requested. |

## 9. Answers to the reviews of v2

Three counted reviews assessed v2: [Grok](https://github.com/heiko-jakob/deesse/issues/103#issuecomment-8293465101) (`REVIEW PASSED`), [Muse](https://github.com/heiko-jakob/deesse/issues/103#issuecomment-8293465319) (`CHANGES REQUESTED`), and [Mistral](https://github.com/heiko-jakob/deesse/issues/103#issuecomment-8293477476) (`REVIEW PASSED`).

| Finding | Severity | Answer |
|---|---|---|
| Muse F-01: CF-11 forbids tailoring records in every configuration that its decision point approves, so a tailored project could not be recovered | Major | Correct. The sentence now applies to the first configuration only. A recovered configuration keeps the tailoring records unchanged. |
| Muse F-02: ID-12 does not list ID-14 | Minor | Corrected. |
| Mistral F1: the acceptance rule and point 7 of the development profile | Nit | No change to the text. The acceptance decision will state that the reviews bind to the blobs. |
| Grok F1: unavailability cannot be checked | Nit | No change requested. |
| Found by the author: LC-7 requires the approval of the tailoring role to keep a `retired` version, and that role may be the one that is lost | Major | Corrected. A recovery keeps the versions of its predecessor without this approval. |

After these corrections, the author compared CF-15 with every rule that restricts a new configuration: CF-2, CF-5 to CF-8, CF-10 to CF-14, LC-3, LC-4, LC-7, PR-2 to PR-5, TA-1 to TA-5, ID-9, and the viability rules in `decision-points.md`. No other conflict was found.
