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
4. Agree on the scope in the issue before implementation. Split work into separate issues when it has independently reviewable outcomes.

### 2. Select the branch and prepare the change

Use the branch types defined in the [README](README.md#the-branches):

| Branch type | Purpose | Lifetime |
|---|---|---|
| `master` | Main stable branch; should ideally always contain deployable code | Permanent |
| `feature/*` | New feature or user story | Hours to a few days |
| `bugfix/*` | Normal bug fix during development | Short-lived |
| `release/*` | Preparation of a specific version | Days to weeks |
| `hotfix/*` | Urgent production fix | Very short-lived |
| `develop` | Integration branch for upcoming development (GitFlow) | Permanent |
| `maintenance/*` | Maintenance of older supported versions | Long-term |

1. Select the branch type that matches the work and the project's active branching strategy. Use the corresponding prefix for short-lived work branches.
2. Create the work branch from the appropriate existing integration, release, or maintenance branch. **Do not assume that `master` is always the correct starting point.**
3. Before opening a pull request, select the target branch that matches where the change is intended to be integrated. The target is not always `master`; check the active branching strategy and confirm the target in the issue when it is not clear.
4. Keep the change focused on the issue and make progress reviewable.
5. Update the relevant product or design documentation before or alongside implementation when the change affects architecture, requirements, interfaces, or the process itself.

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

The following Make targets are planned for Phase 1; they are not yet established as available checks:

```bash
make test
make test-bootstrap
make test-process-conformance
```

Until these targets are implemented, run the checks applicable to the changed files and describe the commands and results in the pull request.
