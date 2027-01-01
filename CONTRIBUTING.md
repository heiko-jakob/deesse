# Contributing

This guide is the authoritative source for common repository contribution rules. Task-specific capacity guides, when available, live under `CONTRIBUTING/`. `AGENTS.md` is an entry point for automated agents and does not define additional policy. This project uses a lightweight, repository-specific workflow aligned with **V-Modell XT** concepts. Apply the documented products, activities, roles, and decision points that are relevant to the change; do not assume that the repository implements the complete V-Modell XT reference model.

## Rules

1. **Every change requires an issue and successful proposal review before implementation.** For a valid issue, committing a **proposal-only artifact** is permitted as preparation/evidence so that review can bind to an immutable revision, **provided it passes the objective scope test**: the commit adds or updates only versioned proposal/evidence files under `docs/governance/` and touches no target file, source code, configuration, tests, templates, workflows, or implementation scaffolding. Such a commit is preparation/evidence only — it is **not** implementation and does **not** authorize implementation. Any commit outside that scope is an implementation commit. Do not start implementation work or create implementation commits without an exact, successfully reviewed solution proposal and separate explicit implementation authorization. The temporary Déesse-only bootstrap procedure is defined in [BOOTSTRAP-REVIEW-GATE.md](CONTRIBUTING/BOOTSTRAP-REVIEW-GATE.md). This gate applies only to work on Déesse itself, not work performed with Déesse for other Projects.
2. **Maintain traceability.** Every contribution must reference its work item and link relevant requirements, products, verification evidence, and decisions back to it. Do not mark a work item complete merely because one staged contribution has been submitted. For this repository's GitHub pull requests, use `Refs #N` for an intermediate stage and reserve `Closes #N` for the contribution that completes all acceptance criteria. This syntax is a repository integration convention, not a general process requirement.
3. **Treat process artifacts as project products.** For process-related changes, update the relevant product, activity, role, or decision-point documentation instead of relying on undocumented conventions.
4. **Identify affected decision points.** Before requesting approval, check the required products and evidence for each affected decision point. Obtain the approval required by the documented decision point.
5. **Keep bootstrap idempotent.** Changes to bootstrap behavior must preserve safe repeated execution and include appropriate verification evidence.
6. **Do not commit secrets** or other credentials.
7. **Use English** for repository content, issues, and pull requests.

## Contribution terminology and capacities

These terms describe contribution work. They do not add to or modify the Déesse process model.

- **Actor:** A human contributor or automated agent that performs work. An account or tool may be used to publish work, but it is not necessarily the actor who authored it.
- **Contribution capacity:** The task-specific function an actor performs for a particular unit of work, such as Developer, Reviewer, Documentation Author, or Test Engineer. A capacity selects the applicable working guide and describes expected contribution responsibilities.
- **Formal process role:** A role defined by the Déesse process model, including its responsibilities, authority, accountability, participation, and constraints.
- **Process-role assignment:** The project- and scope-specific association of a person or account with a formal process role, including its validity and any replacement or revocation.

A contribution capacity is not a formal process role and does not grant process authority. A person or agent may perform one or more contribution capacities and may separately hold one or more formal process-role assignments. The concepts can coexist, but neither creates, implies, or assigns the other. Any change to formal role definitions, assignments, or authority must follow the separately governed process-model change route.

### Recording contribution capacities

For each unit of work, maintain a traceable participation record alongside the work-item record or in another maintained project record linked to it. The convention is independent of any particular tracker, source-control host, identity provider, or review mechanism.

Record, at minimum:

1. **Actor:** A stable human identity or, for an automated agent, its name and model/version plus the operating human or organization. Add an execution/session identifier only when needed to distinguish otherwise ambiguous contributions. Do not treat the publishing account alone as sufficient attribution when it obscures who or what performed the work.
2. **Capacity:** The task-specific function performed, using the guide's defined name.
3. **Scope:** The work item and the bounded responsibility, deliverable, or part of the work covered.
4. **Participation state:** Whether the capacity is planned/assigned or actually performed. A plan is not evidence that the work occurred.
5. **Traceability:** Links to the resulting or affected products, work submissions, findings, and verification evidence, as applicable.

Use a separate record entry for each actor/capacity/scope combination. This permits multiple actors to perform the same capacity and one actor to perform multiple capacities without conflating their responsibilities. Record material changes as dated, attributable events using the ISO 8601 date/time format: who changed, which capacity or scope changed, when it changed, and whether the change affects planned or actual participation. Preserve prior entries; do not silently overwrite the history. Record handovers and unfinished responsibilities explicitly.

A compact, product-neutral example:

| Actor | Capacity | Scope | Participation |
|---|---|---|---|
| Human contributor A | Developer | Implement requirement R and update product P | Planned; later record actual work and evidence |
| Agent B (name/model version; operated by A) | Developer | Prepare tests for requirement R | Actually performed; link test changes and results |
| Human contributor C | Reviewer | Review product P and the test evidence | Planned; record review outcome when performed |

This is an illustrative recording example, not a process-role assignment or responsibility matrix. If an actor changes capacity during the work, retain the earlier entry and add the new assignment/participation event. The applicable guide must be followed for each capacity actually performed.

### Contribution guide convention

Task-specific guides live under `CONTRIBUTING/` and use descriptive Markdown filenames. The [Developer guide](CONTRIBUTING/DEVELOPER.md) and [Reviewer guide](CONTRIBUTING/REVIEWER.md) are available. Each guide must state its purpose, applicability, responsibilities, expected inputs and outputs, completion checks, evidence/traceability expectations, handover, and references to relevant process documentation. The maintained [contribution-capacity process mapping](CONTRIBUTING/PROCESS-MAPPING.md) records the documented relationships and explicitly identifies gaps. Until a particular guide is available, follow the common rules in this file, record the missing guide as a gap in the work-item record, and do not invent capacity-specific requirements. Guides describe how to perform a contribution capacity; they do not identify an actor or establish process authority.

Use ordinary headings and links as the convention for now. Stable machine-readable guide identifiers or metadata are deferred until the related profile/metadata work establishes a repository-wide approach; do not invent a competing metadata schema here.

## Guidance precedence and conflicts

### Current authority boundaries

This table summarizes the currently documented state only. It does **not** grant, assign, or alter any process authority.

| Authority type | Current holder / state | Scope and basis |
|---|---|---|
| Review recommendation | Assigned `Reviewer` contribution capacity | Evaluates work and recommends an outcome; **does not** authorize implementation, accept products, or approve decision points ([Reviewer guide](CONTRIBUTING/REVIEWER.md)). |
| Bootstrap implementation authorization (Déesse itself) | `Heiko Jakob` (repository owner and maintainer) | Temporary bootstrap gate only ([BOOTSTRAP-REVIEW-GATE.md](CONTRIBUTING/BOOTSTRAP-REVIEW-GATE.md) §5); does **not** govern other Projects managed using Déesse. |
| Formal product acceptance | Process metamodel specification: `Heiko Jakob` (repository owner and maintainer). All other products: `undefined` | Temporary rule for the metamodel only ([BOOTSTRAP-METAMODEL-ACCEPTANCE.md](CONTRIBUTING/BOOTSTRAP-METAMODEL-ACCEPTANCE.md)); the wider process-model gap is tracked in Issues #12 and #64; review, PR merge, or issue closure is **not** formal product acceptance. |
| Formal decision-point approval | `system-owner` role for `installation-ready` (unassigned in repository); all other decision points `undefined` | Only `installation-ready` has a documented responsible role ([Decision points](docs/process/decision-points.md)). |

Apply the following sources according to their subject:

1. **Déesse process documentation** governs formal process semantics, formal role responsibilities and authority, decision points, required products, and approvals.
2. **This `CONTRIBUTING.md`** governs common repository contribution rules and the contribution lifecycle.
3. **The applicable capacity guide** supplies operational instructions for the contribution function being performed, within the common rules above.
4. **`AGENTS.md`** is an entry point for automated agents. It directs them to applicable guidance and does not establish a separate policy source or override any of the sources above.
5. **Task instructions** define the requested scope and acceptance expectations. They do not silently override mandatory repository rules or authority defined by the process model.

A more specific instruction, a person's seniority, an account label, a tool permission, or an automated workflow does not acquire greater authority merely by being more specific or technically enforceable. If instructions conflict, or a requested action appears to require authority not established by the process model, stop the affected work and ask for clarification. The default escalation route is the work-item author, then a repository maintainer if the author cannot resolve the conflict or is unavailable. This is a contribution-coordination convention, not a grant of Déesse process authority. Record the unresolved question and do not proceed with the affected action until clarified.

Automated agents may inspect, draft, implement, test, and prepare findings within the explicitly assigned task scope. They may create local working branches. Creating or updating a remote branch, publishing comments or reviews, making approval decisions, merging, closing work items, or otherwise changing shared project state requires explicit authorization for that action or a separately documented, applicable automation policy. Repository permissions alone do not constitute Déesse process authority.

## Contribution workflow

### 1. Initiate and plan the change

1. Open or identify an issue using the appropriate template in `.github/ISSUE_TEMPLATE/`.
2. Describe the problem or need, the intended result, and acceptance criteria. Record relevant constraints, risks, and dependencies in the issue.
3. Identify the affected requirements and project products. For a process change, identify the affected activities, roles, and decision points as well.
4. Agree on the scope in the issue before implementation. Split work into separate issues when it has independently reviewable outcomes **or when distinct work items require different issue templates**. Cross-link related issues and record their dependencies so that the overall change remains traceable.

### Issue template selection

Choose the template that matches the primary work item. Use separate, linked issues when a change has independently reviewable outcomes or requires different artifact types.

| Template | Use it for |
|---|---|
| [Activity](.github/ISSUE_TEMPLATE/activity.yml) | Defining a repeatable unit of process work, including applicability, inputs, outputs, role participation, and completion criteria. |
| [Baseline](.github/ISSUE_TEMPLATE/baseline.yml) | Identifying a controlled set of exact product versions or revisions. |
| [Change Request](.github/ISSUE_TEMPLATE/change-request.yml) | Proposing and assessing a change to requirements, products, scope, or a baseline. Record any decision only when made by the authority defined by the applicable process. |
| [Decision Point](.github/ISSUE_TEMPLATE/decision-point.yml) | Defining or recording the evaluation of a quality gate, its required products, criteria, and authorized approving roles. |
| [Inspection](.github/ISSUE_TEMPLATE/inspection.yml) | Recording a review or verification activity, its target, method, criteria, evidence, and result. An inspection result is not automatically product acceptance or decision-point approval. |
| [Problem Report](.github/ISSUE_TEMPLATE/problem-report.yml) | Reporting an observed defect, failure, or non-conformance and the expected outcome of its resolution. |
| [Product](.github/ISSUE_TEMPLATE/product.yml) | Defining or updating a product type or product description, its expected content/state, and applicable traceability. |
| [Requirement](.github/ISSUE_TEMPLATE/requirement.yml) | Capturing or changing a stakeholder, system, quality, interface, security, safety, or constraint requirement. |
| [Risk](.github/ISSUE_TEMPLATE/risk.yml) | Identifying, assessing, monitoring, or treating an uncertainty that may affect project objectives. |
| [Role](.github/ISSUE_TEMPLATE/role.yml) | Defining a formal process role and its responsibilities and authority. A role definition does not assign a person or account. |
| [Task](.github/ISSUE_TEMPLATE/task.yml) | Recording a concrete work package derived from an activity. A task is not an activity definition. |
| [Architecture Decision Record](.github/ISSUE_TEMPLATE/adr.yml) | Proposing or recording an architectural decision for the Déesse repository itself. |
| [General Contribution](.github/ISSUE_TEMPLATE/general-contribution.yml) | Ordinary repository work such as documentation-only changes, CI improvements, tooling, maintenance, or implementation that does not define a process artifact. |

Use **General Contribution** for ordinary repository work such as documentation-only changes, CI improvements, tooling, maintenance, and implementation that does not define a process artifact. This keeps the issue requirement usable without inventing a parent activity. Use the specialized forms when the primary work item is a process artifact.

For work-item instances such as tasks, risks, requirements, and baselines, the GitHub issue number is a stable reference. A separate instance identifier is optional unless the project has established an allocation convention. Identifiers for process-model definitions (such as activities, products, roles, and decision points) remain part of those definitions.

The forms are a GitHub-specific intake aid for the repository workflow; they do not define or enforce the Déesse process model. Complete fields that apply to the work and explain non-applicability where it would otherwise be ambiguous. Do not invent role assignments, approval authority, product states, or decision criteria that are not defined by the applicable process documentation.

### 2. Propose, review, and authorize before implementation

For work on Déesse itself, follow the [temporary bootstrap review gate](CONTRIBUTING/BOOTSTRAP-REVIEW-GATE.md) before creating implementation changes. The required sequence is: **valid issue → immutable proposal-only revision commit (preparation/evidence only, `docs/governance/` only) → review of that exact revision → separate explicit implementation authorization → implementation commits**. A proposal must be versioned and reviewable; the review record must identify the exact immutable revision, reviewers, independence assessment, findings, dispositions, and outcome. A successful review is not implementation authorization: a separate explicit authorization record from the owning authority is required. Material proposal changes create a new proposal revision requiring re-review and renewed authorization. No wording implies self-authorization or permits implementation before authorization. Do not infer approval or authority from issue labels, PR approvals, repository permissions, or automation. This temporary rule does not govern other Projects managed using Déesse.

### 3. Select the branch and prepare the change

This is workflow step 3 (after the proposal has passed review and implementation has been explicitly authorized). Use the branch types defined in the [README](README.md#the-branches). The branch names and rules below are Déesse's **repository-specific tailoring**; they are not branch names or mandatory Git rules prescribed by V-Modell XT.

| Branch type | Purpose | Typical source | Integration / destination | Lifetime |
|---|---|---|---|---|
| `master` | Main stable line; should ideally contain deployable code | Initial repository line or accepted release integration | Receives approved release-ready changes; release tags identify delivered baselines | Permanent |
| `feature/*` | New feature or user story | Active integration line (normally `develop`, or `master` if no `develop` exists) | Pull request to the same integration line after review and verification | Hours to a few days |
| `bugfix/*` | Normal defect correction during development | The affected integration or supported release line | Pull request to the line from which it was created; backport/forward-port separately where required | Short-lived |
| `docs/*` | Documentation, process, governance, or specification changes | Active integration line (normally `develop`, or `master` if no `develop` exists) | Pull request to the same integration line after review and verification | Hours to a few days |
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
8. **`docs/*`:** Use for documentation, process, governance, or specification changes branched from the active integration line. Keep the branch focused and merge after review and applicable link/verification checks.

Historical merged pull requests that used `fix/*`, `vibe/*`, or unprefixed branch names are pre-convention legacy practice (history is not rewritten); all new branches must use the documented branch types above.

**Branch selection procedure**

1. Select the branch type that matches the work and the project's active branching strategy.
2. Confirm the affected product version and the active source/integration line in the issue.
3. Create the work branch from that appropriate existing line. **Do not assume that `master` is always the correct starting point.**
4. Select the pull-request target to match where the change is intended to be integrated. The target is not always `master`; confirm it in the issue when unclear.
5. Keep the change focused on the issue and make progress reviewable. If a change must reach multiple lines, track each backport/forward-port explicitly.
6. Update the relevant product or design documentation before or alongside implementation when the change affects architecture, requirements, interfaces, or the process itself.

### 4. Implement and verify

1. Implement the agreed change and update all affected products.
2. Verify the result against the issue's acceptance criteria and applicable requirements.
3. Record the verification approach and its results as evidence. Link that evidence from the issue or the relevant product documentation.
4. For bootstrap changes, verify repeated execution and document the result.
5. If a decision point is affected, ensure its required products are complete and obtain the documented approval before treating that gate as passed.

### 5. Review and deliver

1. Open a pull request against the target branch selected in the branch-selection procedure under workflow step 3. Apply Rule 2 above when referencing the work item: use `Refs #N` for an intermediate stage and `Closes #N` only when the contribution completes all acceptance criteria.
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

### Available checks

#### Markdown links and local anchors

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

### Planned checks (not yet available)

The following Make targets are planned for Phase 1; they **do not exist yet** and must not be reported as run or passed:

```bash
make test
make test-bootstrap
make test-process-conformance
```

Until these targets are implemented, run only the available checks applicable to the changed files and explicitly state in the pull request or inspection record which relevant checks were not run or are not yet available and why.

## V-Modell XT references

The mapping above is a Déesse tailoring of V-Modell XT principles, not a claim that XT mandates GitFlow or specific branch names.

The current reference release is **V-Modell XT 2.4.0**. See the [release directory](https://ftp.tu-clausthal.de/pub/institute/informatik/v-modell-xt/Releases/2.4/) and the [complete process documentation (PDF)](https://ftp.tu-clausthal.de/pub/institute/informatik/v-modell-xt/Releases/2.4/Dokumentation/V-Modell-XT-Gesamt.pdf).

**Note:** V-Modell XT Bund is a specialized, tailored variant of V-Modell XT prepared for the German federal government. The links previously used in this guide pointed at Bund documentation; the standard V-Modell XT 2.4.0 release above is the appropriate reference for the principles applied here.
