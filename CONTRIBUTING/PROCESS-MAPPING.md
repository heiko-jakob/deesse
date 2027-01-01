# Contribution-capacity process mapping

## Purpose and status

This document maintains the relationship between the repository's contribution capacities and the Déesse process documentation. It is a navigation and traceability aid; it does not define or amend the process model.

The mapping is intentionally conservative. It identifies documented relationships where the current process documents provide them and marks gaps where they do not. A contribution capacity is a task-specific working function, not a formal Déesse process role. A mapping entry does not assign a formal role, establish authority, create a decision point, or define acceptance criteria.

The mapping is maintained in the repository so that work submissions can reference a stable source rather than carrying the only copy of the relationship in a transient description.

## Current mapping

| Contribution capacity | Working responsibilities | Relevant documented activities | Relevant products / outputs | Evidence and completion support | Formal roles / decision points |
|---|---|---|---|---|---|
| Developer | Understand scope and inputs; implement or maintain agreed products; update affected documentation and tests; self-verify; maintain traceability; hand over reviewable work. See [Developer guide](DEVELOPER.md). | The activity model describes the general execution pattern in [Activities](../docs/process/activities.md#execution-and-completion), but no repository-development activity definition or activity identifier is currently specified. | Work-item-specific implementation and updated artifacts. Where applicable, these may include the documented `requirement` and `architecture` product types in [Products](../docs/process/products.md), as well as configuration, tests, or process documentation. The catalog does not define a general repository-change or source-code product type; domain-specific artifacts are represented according to the multi-domain mapping in the [README](../README.md). | Acceptance-criteria checks, tests, static/documentation checks, analysis, and recorded results as applicable. These are contribution handover evidence; the process model does not currently define a universal Developer evidence product or completion criterion. | Developer is not a formal process role. No general Developer role assignment or repository-development decision point is defined. The documented `system-owner` responsibility applies to the `installation-ready` decision point only; it must not be generalized to ordinary repository changes. |
| Reviewer | Assess the submitted result against scope, acceptance criteria, applicable requirements, affected products, and evidence; record findings and a review report; verify corrections; maintain traceability and hand over the outcome. See [Reviewer guide](REVIEWER.md). | The activity model describes review as a general execution step in [Activities](../docs/process/activities.md#execution-and-completion), but no repository-review activity definition or activity identifier is currently specified. | Reviewed work-item-specific artifacts and a contribution review report with linked findings. The current [Products](../docs/process/products.md) catalog does not define a universal review-report or finding product type. | Review criteria, finding records, correction/re-review results, and supporting test or analysis evidence. These support the contribution review; the process model does not define a universal Reviewer evidence product or completion criterion. | Reviewer is not a formal process role. No general Reviewer role assignment or repository-review decision point is defined. Review recommendations do not accept products or approve decision points. The documented `system-owner` responsibility applies only to `installation-ready` and must not be generalized to repository changes. |

## Interpretation rules

1. **Use documented identifiers only.** Do not create activity, role, product, or decision-point identifiers in this mapping unless they are added through the separately governed process-model documentation.
2. **Distinguish repository workflow from process-model definition.** The common contribution workflow requires an issue, traceability, implementation, verification, and review. Those repository rules do not automatically constitute formal process activity definitions.
3. **Treat outputs and evidence according to their actual status.** A code or documentation change and its test results can be linked as work products and evidence for a contribution. Do not claim that the current product catalog has formally typed every such artifact.
4. **Do not infer authority.** Performing a contribution capacity, owning a file, publishing through an account, or having tool permissions does not create a formal process-role assignment or approval authority. See [Current authority boundaries](../CONTRIBUTING.md#current-authority-boundaries) for the currently documented state.
5. **Record gaps explicitly.** Where an activity, product type, responsibility, assignment, or decision criterion is not defined, record the gap in the work item or a separate process proposal. Do not resolve it by treating this mapping as a normative process definition.

## Maintenance

Update this document when a contribution guide is introduced or materially changed, or when the process documentation is separately changed in a way that affects the mapping. Keep each row aligned with the actual guide and current process documents. The Developer and Reviewer rows are maintained against their respective guides. Update them when either guide or the process documentation changes.

## Sources

- [Activities](../docs/process/activities.md)
- [Roles](../docs/process/roles.md)
- [Products](../docs/process/products.md)
- [Decision points](../docs/process/decision-points.md)
- [Common contribution rules](../CONTRIBUTING.md)
