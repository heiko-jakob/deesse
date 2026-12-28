# Contributing

All contributions must follow this guide and the repository rules in `AGENTS.md`. This project uses a lightweight, repository-specific workflow aligned with **V-Modell XT** concepts. Apply the documented products, activities, roles, and decision points that are relevant to the change; do not assume that the repository implements the complete V-Modell XT reference model.

## Rules

1. **Every change requires an issue.** Do not start implementation work or create a change commit without a valid issue in this repository.
2. **Maintain traceability.** Reference the issue from the pull request (`Closes #N`) and link relevant requirements, products, verification evidence, and decisions back to it.
3. **Treat process artifacts as project products.** For process-related changes, update the relevant product, activity, role, or decision-point documentation instead of relying on undocumented conventions.
4. **Identify affected decision points.** Before requesting approval, check the required products and evidence for each affected decision point. Obtain the approval required by the documented decision point.
5. **Keep bootstrap idempotent.** Changes to bootstrap behavior must preserve safe repeated execution and include appropriate verification evidence.
6. **Do not commit secrets** or other credentials.
7. **Use English** for repository content, issues, and pull requests.

## Contribution workflow

### 1. Initiate and plan the change

1. Open or identify an issue using the appropriate template in `.github/ISSUE_TEMPLATE/`.
2. Describe the problem or need, the intended result, and acceptance criteria. Record relevant constraints, risks, and dependencies in the issue.
3. Identify the affected requirements and project products. For a process change, identify the affected activities, roles, and decision points as well.
4. Agree on the scope in the issue before implementation. Split work into separate issues when it has independently reviewable outcomes **or when distinct work items require different issue templates**. Cross-link related issues and record their dependencies so that the overall change remains traceable.

### 2. Select the branch and prepare the change

Use the branch types defined in the [README](README.md#the-branches). The branch names and rules below are Déesse's **repository-specific tailoring**; they are not branch names or mandatory Git rules prescribed by V-Modell XT.

| Branch type | Purpose | Typical source | Integration / destination | Lifetime |
|---|---|---|---|---|
| `master` | Main stable line; should ideally contain deployable code | Initial repository line or accepted release integration | Receives approved release-ready changes; release tags identify delivered baselines | Permanent |
| `feature/*` | New feature or user story | Active integration line (normally `develop`, or `master` if no `develop` exists) | Pull request to the same integration line after review and verification | Hours to a few days |
| `bugfix/*` | Normal defect correction during development | The affected integration or supported release line | Pull request to the line from which it was created; backport/forward-port separately where required | Short-lived |
| `release/*` | Stabilisation and preparation of a specific version (e.g. `release/2.4.0`) | Integration line at the agreed feature/content freeze | Release verification and approval, then merge/tag the release baseline; propagate release fixes back to the integration line | Days to weeks |
| `hotfix/*` | Urgent correction to an already released production version | The exact deployed release tag or its corresponding supported maintenance line | Expedited but recorded review and verification; merge into the affected production line and forward-port to active development lines | Very short-lived |
| `develop` | Shared integration line for upcoming development (GitFlow) | Created from the repository's agreed initial integration point | Receives reviewed feature and development bug-fix changes; supplies release branches | Permanent while GitFlow is active |
| `maintenance/*` | Maintenance of an older supported version | The last supported release tag/line for that version | Receives approved fixes for that version; selectively backport relevant fixes from newer lines | Long-term |

**How this maps to V-Modell XT**

V-Modell XT does not prescribe Git branch names or a GitFlow branching model. Its relevant principles are configuration management, problem and change management, project-specific tailoring, traceability, and controlled product baselines. Déesse uses Git branches as a practical means of isolating and integrating changes within that tailored process:

- **Issue and change control:** Every feature, bug fix, release correction, hotfix, and maintenance change starts with an issue. The issue records the need, scope, acceptance criteria, affected version/line, risks, and decision. This provides the local traceability point for the change.
- **Configuration management:** A branch is a mutable working/integration line, not by itself an approved product baseline. Commits identify exact product versions. A release tag, together with its referenced commit and the associated verified deliverables, identifies the released configuration. Preserve access to earlier release configurations.
- **Review and verification:** A pull request is the controlled integration request. Reviewers check the change against its issue and affected requirements; applicable tests and verification evidence are recorded before integration. The repository's PR checklist is a lightweight local review gate, not a claim that every PR is a formal V-Modell XT decision point.
- **Decision points and releases:** A release branch isolates stabilisation of a candidate configuration. The release is tagged only after the required products, verification evidence, and approvals for that release are complete. Hotfix and maintenance branches preserve the same controls for already delivered versions, with an appropriately scoped and documented change.
- **Tailoring and branch selection:** The project must state which integration and supported release lines are active. Choose the source and PR target according to the affected product version and intended delivery line—not simply the branch name or the contributor's preference. Record non-obvious choices and cross-line propagation in the issue.

Apply these rules to each branch type:

1. **`master`:** Treat it as the stable product line. Integrate only changes intended for the stable line and accepted through the applicable review, verification, and release process. Use release tags to identify delivered configurations; do not use a moving branch name as the sole evidence of what was released.
2. **`feature/*`:** Create one branch for an issue or cohesive user story from the active integration line. Keep it focused, link commits and the pull request to the issue, and merge only after the acceptance criteria and applicable verification are satisfied.
3. **`bugfix/*`:** Start from the line containing the defect. Record the affected version and reproduction/verification evidence in the issue. Integrate the correction into that same line; create separately reviewed backports or forward-ports for other supported lines rather than assuming a merge reaches them automatically.
4. **`release/*`:** Create it from the selected integration line when the release scope is frozen. Limit changes to release preparation and corrections needed to meet release criteria. Record candidate verification, outstanding problems, change decisions, and release approval. After release, propagate release-only fixes to the appropriate development line.
5. **`hotfix/*`:** Branch from the exact production version that needs correction, not from the newest development head. Link the production impact and urgency to an issue. The process may be expedited, but it must still record the change, review, targeted verification, release decision, and propagation to other affected lines.
6. **`develop`:** Use it only when this branch is part of the active project strategy. It is an integration line, not automatically a releasable baseline. Accept feature and development bug-fix branches through pull requests and verification. If the repository does not currently have `develop`, do not create or assume it implicitly; use the documented active integration line.
7. **`maintenance/*`:** Keep each branch tied to a clearly identified supported release/version. Accept only changes applicable to that version, with issue traceability and verification against that line. Record whether a fix must also be propagated to newer supported lines.

**Branch selection procedure**

1. Select the branch type that matches the work and the project's active branching strategy.
2. Confirm the affected product version and the active source/integration line in the issue.
3. Create the work branch from that appropriate existing line. **Do not assume that `master` is always the correct starting point.**
4. Select the pull-request target to match where the change is intended to be integrated. The target is not always `master`; confirm it in the issue when unclear.
5. Keep the change focused on the issue and make progress reviewable. If a change must reach multiple lines, track each backport/forward-port explicitly.
6. Update the relevant product or design documentation before or alongside implementation when the change affects architecture, requirements, interfaces, or the process itself.

### 3. Implement and verify

1. Implement the agreed change and update all affected products.
2. Verify the result against the issue's acceptance criteria and applicable requirements.
3. Record the verification approach and its results as evidence. Link that evidence from the issue or the relevant product documentation.
4. For bootstrap changes, verify repeated execution and document the result.
5. If a decision point is affected, ensure its required products are complete and obtain the documented approval before treating that gate as passed.

### 4. Review and deliver

1. Open a pull request against the target branch selected in step 2 and include `Closes #N` for the issue.
2. Summarize the change, its rationale, affected products and decision points, and the verification performed.
3. Complete the V-Modell XT alignment checklist in the pull-request template.
4. Address review feedback and update the affected products and evidence.
5. Link the pull request and final verification evidence in the issue tracker. Close the issue through the pull request only when its acceptance criteria are met.

## Repository process references

- [Process documentation](docs/process/README.md)
- [Products](docs/process/products.md)
- [Decision points](docs/process/decision-points.md)
- [Issue templates](.github/ISSUE_TEMPLATE/)
- [Pull-request template](.github/PULL_REQUEST_TEMPLATE.md)

The process documentation describes the repository's currently defined products and decision points. Where a product, role, activity, or gate has not yet been defined, record the gap in the issue rather than inventing a project rule.

## Local checks

### Markdown links and local anchors

The documentation link check validates relative links and local anchors in all repository Markdown files, including Markdown files at the repository root and in subdirectories. It runs for every pull request targeting `master` and every push to `master`, so changes to non-Markdown link targets are covered as well. External HTTP(S) links are intentionally ignored so that the check does not depend on third-party network availability.

CI pins lychee to **v0.25.0**, the current stable release selected for its Markdown fragment handling and maintained CLI, and verifies the upstream release archive against its published SHA-256 digest before installation.

For Linux x86_64 contributors, install the same prebuilt binary as CI (no Rust toolchain required):

```bash
LYCHEE_VERSION=0.25.0
LYCHEE_SHA256=740b9737c542a8fb3f78e1c56542b72963b510c7183c2af15730d6f050d6481f
curl --fail --location --silent --show-error \
  --output /tmp/lychee.tar.gz \
  "https://github.com/lycheeverse/lychee/releases/download/lychee-v${LYCHEE_VERSION}/lychee-x86_64-unknown-linux-gnu.tar.gz"
echo "${LYCHEE_SHA256}  /tmp/lychee.tar.gz" | sha256sum --check --strict -
mkdir --parents /tmp/lychee "$HOME/.local/bin"
tar --extract --gzip --file=/tmp/lychee.tar.gz --directory=/tmp/lychee
LYCHEE_BINARY="$(find /tmp/lychee -type f -name lychee -print -quit)"
test -n "$LYCHEE_BINARY"
install --mode=0755 "$LYCHEE_BINARY" "$HOME/.local/bin/lychee"
rm -rf /tmp/lychee /tmp/lychee.tar.gz
```

Ensure `$HOME/.local/bin` is on your `PATH`. Contributors on other platforms can use their preferred package manager or install the same version with Cargo:

```bash
cargo install lychee --locked --version 0.25.0
```

Run the check from the repository root in Bash:

```bash
set -euo pipefail
mapfile -d '' markdown_files < <(find . -type f -name '*.md' -not -path './.git/*' -print0)
if ((${#markdown_files[@]} == 0)); then
  echo "No Markdown files found; refusing to pass an empty link check." >&2
  exit 1
fi
lychee --offline --include-fragments --no-progress --verbose "${markdown_files[@]}"
```

The check fails when a relative target or local anchor cannot be resolved, and also fails if no Markdown files are found. The `--offline` option keeps external website availability outside this quality gate. Keep the workflow's `LYCHEE_VERSION` and `LYCHEE_SHA256` values synchronized with the version and checksum in these instructions whenever upgrading lychee.

The following Make targets are planned for Phase 1; they are not yet established as available checks:

```bash
make test
make test-bootstrap
make test-process-conformance
```

Until these targets are implemented, run the checks applicable to the changed files and describe the commands and results in the pull request.

## V-Modell XT references

The mapping above is a Déesse tailoring of V-Modell XT principles, not a claim that XT mandates GitFlow or specific branch names.

The current reference release is **V-Modell XT 2.4.0**. See the [release directory](https://ftp.tu-clausthal.de/pub/institute/informatik/v-modell-xt/Releases/2.4/) and the [complete process documentation (PDF)](https://ftp.tu-clausthal.de/pub/institute/informatik/v-modell-xt/Releases/2.4/Dokumentation/V-Modell-XT-Gesamt.pdf).

**Note:** V-Modell XT Bund is a specialized, tailored variant of V-Modell XT prepared for the German federal government. The links previously used in this guide pointed at Bund documentation; the standard V-Modell XT 2.4.0 release above is the appropriate reference for the principles applied here.
