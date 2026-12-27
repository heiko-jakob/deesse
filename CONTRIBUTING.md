# Contributing

All contributions must follow the rules in `AGENTS.md` and the V-Modell XT aligned process.

## Rules

1. **Every change requires an issue.** No work and no commit without a valid issue ticket.
2. Link the issue in the pull request (`Closes #N`).
3. Prefer process-model changes (products, activities, decision points) over ad-hoc code when the change is process-related.
4. Keep bootstrap idempotent.
5. Do not commit secrets.
6. English Only. 

## Workflow

1. Open an issue using one of the templates in `.github/ISSUE_TEMPLATE/`.
2. Create a feature branch from `master`.
3. Make the change.
4. Open a pull request that references the issue.
5. Ensure the decision-point relevant products (documentation, tests, evidence, pull request) are updated and linked in a comment in the issue tracker.


## Local checks

```bash
make test
make test-bootstrap
make test-process-conformance
```

(These targets are planned for Phase 1.)
