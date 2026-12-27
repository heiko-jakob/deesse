# Activities (Aktivitäten)

An activity is a process element that produces one or more products. In Déesse, activities are part of the executable process model: they define what work is performed, under which conditions, by which roles, and which products and evidence result.

Activities are tailored per project. A project’s selected process profile determines which activities are available. Concrete work is carried out as tasks derived from activities.

## Relationship to other process elements

- **Projects and process profiles**: A project selects a process profile (tailoring). Only activities included in that profile are active.
- **Roles**: Each activity has a responsible role and may have participating roles. The responsible role is accountable for the activity and its produced products.
- **Products**: An activity produces one or more products. Required input products (or other artifacts) must be available before the activity can start.
- **Tasks**: Tasks are concrete, actionable work packages derived from an activity. A task has a lifecycle (e.g. open, in progress, done) and is linked back to its parent activity and issue.
- **Decision points**: Decision points assess the state of products produced by activities. Passing a decision point requires the relevant products to be in the finished state and the responsible roles to approve.
- **Traceability**: Activities, their tasks, produced products, and verification evidence are linked to the originating issue, related requirements, risks, and change requests.

## Preconditions, dependencies, and completion

- **Preconditions**: Required input products or prior decisions must be satisfied.
- **Dependencies**: An activity may depend on other activities or products. These are expressed in the process model.
- **Completion criteria**: The activity is complete when its produced products reach the required state and applicable verification evidence is recorded.
- **Verification evidence**: Results of checks, reviews, or tests that demonstrate the products meet their acceptance criteria. Evidence is linked to the products and the activity.

## Example (conceptual — bootstrap)

The following example is conceptual. It illustrates how the elements fit together using identifiers already present in the repository documentation. It does not describe implemented functionality.

| Element | Identifier / description |
|---------|--------------------------|
| Activity | `configure-identity` |
| Responsible role | `bootstrap-operator` |
| Participating roles | `system-owner` (review) |
| Input products | `installation-context` |
| Produced products | `administrator-account`, `identity-configuration` |
| Related decision point | `installation-ready` |
| Traceability | Linked to the bootstrap issue and the installation-verification-report |

A task derived from this activity would record the concrete steps taken to create the first administrator account and would be closed only after the produced products are verified.

## Relation to V-Modell XT

V-Modell XT is the reference process model. Déesse documents its own explicit, lightweight tailoring. The activity concept above is Déesse’s representation of work that produces products; it is not a claim that V-Modell XT requires these exact identifiers or this Git-based workflow.

See the [V-Modell XT 2.4.0 release](https://ftp.tu-clausthal.de/pub/institute/informatik/v-modell-xt/Releases/2.4/) and the [complete process documentation (PDF)](https://ftp.tu-clausthal.de/pub/institute/informatik/v-modell-xt/Releases/2.4/Dokumentation/V-Modell-XT-Gesamt.pdf) for the reference model.
