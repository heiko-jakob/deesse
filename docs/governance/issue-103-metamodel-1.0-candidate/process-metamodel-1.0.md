# Process metamodel release 1.0

This is the release record of one M2 release ([ID-14](../metamodel.md#7-identity-versions-and-compatibility)). The digest of this file, type `git-blob-sha256`, is the content digest of the release.

| Field | Value |
|---|---|
| Namespace | `deesse.process-metamodel` |
| Identifier | `process-metamodel` |
| Version | `1.0` |
| Namespace owner | The repository owner, Heiko Jakob |
| M3 release | `deesse.meta-metamodel`, `meta-metamodel`, version `1.0`, digest `git-blob-sha256:0a09c42f6725c227962b40f52988d6e5d8168835930a558de9975fb4da1e3606` |
| Earlier releases | None. The content accepted under [Issue #12](https://github.com/heiko-jakob/deesse/issues/12) had no version. |

## Content

Only the named sections belong to the release. Other sections of these files, such as the bootstrap catalogues, and other files, such as `roles.md`, do not. Words such as "must" in them state conventions of this repository. They are not rules of the metamodel, and a profile that names this release does not take them over. A later edit to a file on `master` does not change this release.

| File in `docs/process/` | Normative sections | Digest of the file |
|---|---|---|
| `metamodel.md` | 3 to 8. Sections 1, 2, and 9 to 12 explain them. | `git-blob-sha256:53f75e881c5916dc06c8ade14eb73a970a07f6c177b74d315e4ad42536d99eb5` |
| `README.md` | "Modelling levels" | `git-blob-sha256:1ce7c881308d2e3156f6073c0cce3714425b6cbe40def33888d108e587091b4a` |
| `activities.md` | "Definitions, executions, and tasks" | `git-blob-sha256:8a06db7ed495d348893defd684fb547f947e5200e9b2c5e675f19e4161cca810` |
| `products.md` | From "Product instances and revisions" to "Evidence for the verified state" | `git-blob-sha256:c28be8d532fb69726a23853f256f6e1b123a9f3321d4ac67f24769722a805a11` |
| `decision-points.md` | "Approval by several roles" and "Review records" | `git-blob-sha256:4126ba581d5bea6d091d7253de29117bf56e4e9386b1dfe280a0ebb070d95743` |

If two of these sections contradict each other, `metamodel.md` applies.

This record does not say whether the release is accepted. [Metamodel releases](README.md) does.
