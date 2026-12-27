# Déesse

**Démarche d’Évolution et d’Excellence pour des Systèmes Sûrs et Évolutifs**  
*An Integrated Approach to the Continuous Evolution and Excellence of Safe and Evolvable Systems*

Déesse brings DevOps practices to engineering beyond software, unifying workflows across software, electronics, and mechanical design.

---

## What It Is

Déesse is a DevOps suite for engineering as a whole — not only for software, but for electronics and mechanics as well.

It is a software suite for the continuous development, assurance, verification, and evolution of safe and evolvable software, electronics, and mechanics systems.

The suite models key concepts of the **V-Model XT**, including:

- Projects
- Roles
- Products
- Activities
- Decision points
- Evidence
- Traceability
- Project-specific tailoring

Installation is not completed by a separate, permanently independent process. Instead, the minimal system kernel creates an internal project that manages the remaining configuration and approval of the installation using a simple process model.

---

## Objectives

The suite helps organizations:

- Capture and evolve requirements in a structured way
- Document architecture and design decisions
- Manage risks, safety requirements, and dependencies
- Model development, verification, and approval processes
- Link evidence and artifacts across the system lifecycle
- Maintain traceability across changes
- Configure project-specific process models
- Continuously evolve safe and adaptable systems

The system is not merely a documentation tool for the V-Model XT. Its core process elements are **executable**.

---

## Guiding Principles

### Process as an Executable Model
Roles, products, activities, dependencies, and decision points are stored as structured models. Concrete tasks and validations are derived from these models.

### Bootstrap as an Internal Project
The installation is represented as a special internal project with the fixed identifier `system-bootstrap`.

The minimal system kernel creates this project. The project then creates and manages the tasks required to complete the installation.

### Idempotency
Deployment, migrations, and bootstrap operations must be safely repeatable. Repeated execution must not create duplicate projects, tasks, roles, or configuration entries.

### Traceability
Every change should be traceable to its related requirements, risks, decisions, tests, and approvals.

### Secure Defaults
Incomplete or insecure configurations must not silently be considered operational.

### Evolvability
Process models, project profiles, and domain objects should be versioned and extensible without requiring unnecessary changes to the system kernel.

---

## Architecture Overview

The suite consists of three logically separated layers:

```
┌─────────────────────────────────────────────────────────────┐
│ Project Instances                                           │
│                                                             │
│  System Bootstrap Project                                   │
│  User Projects                                              │
│  Process Profiles and Project-Specific Configuration        │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│ Process and Domain Model                                    │
│                                                             │
│  Roles                                                      │
│  Products                                                   │
│  Activities                                                 │
│  Decision Points                                            │
│  Dependencies                                               │
│  Evidence                                                   │
│  Tailoring Rules                                            │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│ Minimal System Kernel                                       │
│                                                             │
│  Database Migrations                                        │
│  Instance Detection                                         │
│  Bootstrap Project Creation                                 │
│  Profile Initialization                                     │
│  Readiness Validation                                       │
└─────────────────────────────────────────────────────────────┘
```

The system kernel should remain as small as possible. Business capabilities such as task management, process execution, traceability, and reporting belong in the regular application layer.

---

## Bootstrap Concept

### Bootstrap Flow

```
Deployment
    │
    ▼
Initialize database schema
    │
    ▼
Detect system instance
    │
    ▼
Create or reuse bootstrap project
    │
    ▼
Load bootstrap process profile
    │
    ▼
Create missing bootstrap tasks
    │
    ▼
Configure installation
    │
    ▼
Verify installation
    │
    ▼
Decision point: "Installation Operational"
    │
    ▼
Regular system operation
```

### Bootstrap Project

The bootstrap project is a protected internal project instance:

```yaml
project:
  id: system-bootstrap
  kind: system-internal
  profile: bootstrap-minimal
  lifecycle: controlled-completion
  deletable: false
```

The project must not be deletable and must be discoverable after every startup or deployment.

### Bootstrap Process

The minimal process model contains only the elements required for operational readiness:

| Activity                              | Result                    | Blocking |
|---------------------------------------|---------------------------|----------|
| Capture installation context          | Installation context      | Yes      |
| Configure administrator account       | Administrator account     | Yes      |
| Configure identity and permissions    | Identity configuration    | Yes      |
| Configure system parameters           | System configuration      | Yes      |
| Activate process profile              | Process baseline          | Yes      |
| Verify installation                   | Verification report       | Yes      |
| Approve operation                     | Operational approval      | Yes      |

### Example Bootstrap Profile

```yaml
profile:
  id: bootstrap-minimal
  version: "1.0"

roles:
  - id: bootstrap-operator
    name: Bootstrap Operator

  - id: system-owner
    name: System Owner

  - id: security-owner
    name: Security Owner

products:
  - id: installation-context
    type: configuration

  - id: administrator-account
    type: identity

  - id: identity-configuration
    type: security-configuration

  - id: system-configuration
    type: configuration

  - id: process-baseline
    type: process-baseline

  - id: installation-verification-report
    type: verification-evidence

  - id: operational-approval
    type: decision-record

activities:
  - id: capture-installation-context
    produces:
      - installation-context

  - id: configure-administrator
    produces:
      - administrator-account

  - id: configure-identity
    produces:
      - identity-configuration

  - id: configure-system
    produces:
      - system-configuration

  - id: activate-process-baseline
    produces:
      - process-baseline

  - id: verify-installation
    produces:
      - installation-verification-report

decision_points:
  - id: installation-ready
    requires:
      - installation-context
      - administrator-account
      - identity-configuration
      - system-configuration
      - process-baseline
      - installation-verification-report
      - operational-approval
```

---

## Repository Structure

```
deesee/
├── README.md
├── LICENSE
├── CONTRIBUTING.md
├── AGENTS.md
├── SECURITY.md
├── CODEOWNERS
├── CHANGELOG.md
│
├── bootstrap/
│   ├── kernel/
│   │   ├── migrations/
│   │   ├── instance-detection/
│   │   ├── seed-bootstrap-project/
│   │   └── readiness/
│   ├── profile/
│   │   ├── process.yaml
│   │   ├── roles.yaml
│   │   ├── products.yaml
│   │   ├── activities.yaml
│   │   └── decision-points.yaml
│   └── validators/
│       ├── configuration/
│       ├── security/
│       ├── persistence/
│       └── readiness/
│
├── model/
│   ├── metamodel/
│   │   ├── role.schema.json
│   │   ├── product.schema.json
│   │   ├── activity.schema.json
│   │   ├── decision-point.schema.json
│   │   ├── requirement.schema.json
│   │   └── trace.schema.json
│   ├── v-model-xt/
│   │   ├── roles/
│   │   ├── products/
│   │   ├── activities/
│   │   ├── decision-points/
│   │   └── strategies/
│   └── profiles/
│       ├── bootstrap-minimal/
│       ├── agile/
│       ├── safety-critical/
│       └── small-project/
│
├── apps/
│   ├── control-plane/
│   ├── project-portal/
│   ├── task-console/
│   ├── process-designer/
│   ├── requirements-manager/
│   ├── risk-manager/
│   └── verification-dashboard/
│
├── packages/
│   ├── domain/
│   ├── process-engine/
│   ├── task-engine/
│   ├── state-machine/
│   ├── traceability-engine/
│   ├── rules-engine/
│   ├── evidence-engine/
│   ├── configuration-management/
│   ├── audit-log/
│   └── shared-types/
│
├── services/
│   ├── project-service/
│   ├── identity-service/
│   ├── audit-service/
│   ├── notification-service/
│   └── reporting-service/
│
├── projects/
│   ├── system-bootstrap/
│   │   ├── project.yaml
│   │   ├── requirements/
│   │   ├── configuration/
│   │   ├── verification/
│   │   ├── decisions/
│   │   └── evidence/
│   └── example-project/
│       ├── project.yaml
│       ├── requirements/
│       ├── architecture/
│       ├── risks/
│       ├── tests/
│       ├── decisions/
│       ├── baselines/
│       └── evidence/
│
├── tests/
│   ├── unit/
│   ├── integration/
│   ├── contract/
│   ├── bootstrap/
│   ├── process-conformance/
│   ├── security/
│   └── migration/
│
├── infrastructure/
│   ├── kubernetes/
│   ├── terraform/
│   └── observability/
│
└── .github/
    ├── workflows/
    │   ├── build.yml
    │   ├── test.yml
    │   ├── bootstrap-validate.yml
    │   ├── process-conformance.yml
    │   └── release.yml
    ├── ISSUE_TEMPLATE/
    ├── pull_request_template.md
    └── CODEOWNERS
```

---

## Domain Model

The central domain objects are:

```
Project
 ├── ProcessProfile
 ├── RoleAssignment
 ├── Requirement
 ├── Product
 ├── Activity
 ├── Task
 ├── Risk
 ├── DecisionPoint
 ├── Evidence
 ├── Baseline
 └── TraceLink
```

### Project

A project is a concrete instance of a process profile:

```yaml
project:
  id: example-project
  name: Example Project
  profile: safety-critical
  strategy: incremental
  status: active
```

### Task

A task is created from an activity within a project:

```yaml
task:
  id: system-bootstrap:configure-identity:v1
  project_id: system-bootstrap
  activity_id: configure-identity
  status: open
  blocking: true
  required_products:
    - identity-configuration
  acceptance:
    - identity-provider-reachable
    - test-login-successful
    - audit-event-created
```

### Decision Point

A decision point verifies whether the required products, evidence, and approvals are available:

```yaml
decision_point:
  id: installation-ready
  project_id: system-bootstrap
  status: pending
  required_products:
    - installation-verification-report
  required_approvals:
    - system-owner
  blocking_tasks:
    - configure-administrator
    - configure-identity
    - configure-system
    - verify-installation
```

---

## State Model

### Project States

```
INITIALIZING
    │
    ▼
CONFIGURATION_REQUIRED
    │
    ▼
VALIDATION_PENDING
    │
    ├──► BLOCKED
    │       │
    │       └──► CONFIGURATION_REQUIRED
    │
    ▼
OPERATIONAL
    │
    ▼
MAINTENANCE
    │
    ▼
RETIRED
```

### Bootstrap States

```
NOT_INITIALIZED
    │
    ▼
PROJECT_CREATED
    │
    ▼
TASKS_MATERIALIZED
    │
    ▼
CONFIGURATION_IN_PROGRESS
    │
    ▼
VERIFICATION_PENDING
    │
    ▼
READY_FOR_APPROVAL
    │
    ▼
OPERATIONAL
```

The `OPERATIONAL` state may only be reached when all blocking tasks are complete and all required evidence has been validated.

---

## Idempotency and Versioning

Every automatically generated bootstrap resource requires a stable key:

```
system-bootstrap:configure-administrator:v1
system-bootstrap:configure-identity:v1
system-bootstrap:configure-system:v1
system-bootstrap:verify-installation:v1
```

The bootstrap process must correctly handle:

- First-time installation
- Restart after an interrupted deployment
- Repeated execution of a failed migration
- Upgrade to a new bootstrap profile version
- Restoration from backup
- Concurrent startup attempts by multiple instances

Project and task creation must be transactional or protected by suitable locking mechanisms.

---

## Security Requirements

The bootstrap process has extensive privileges and must therefore be protected carefully.

At minimum, the system should provide:

- No default passwords
- Secure creation of the first administrator account
- Mandatory replacement of temporary credentials
- Role-based access control
- Auditing of all bootstrap actions
- Protection of the internal project against deletion
- Validation of security-relevant configuration
- Prevention of operational activation when evidence is missing
- Secure handling of secrets
- Explicit approval by an accountable role

**Secrets must not be stored in the repository, process profiles, or generated tasks.**

---

## GitHub Integration

GitHub can be integrated as a development and evidence platform.

| GitHub Object   | Domain Object                              |
|-----------------|--------------------------------------------|
| Issue           | Task, requirement, risk, or problem        |
| Pull Request    | Change with review                         |
| Branch          | Development branch                         |
| Tag             | Baseline or release                        |
| Workflow Run    | Verification evidence                      |
| Check           | Automated acceptance test                  |
| CODEOWNERS      | Role and responsibility assignment         |
| Release         | Approved delivery baseline                 |

The GitHub integration should be implemented through an adapter:

```
Process Engine
      │
      ▼
Task Engine
      │
      ▼
GitHub Adapter
      │
      ▼
Issues, Pull Requests, Checks, Releases
```

The domain process logic must not depend directly on GitHub. This keeps the suite usable with other issue trackers or entirely without an external issue tracker.

---

## Verification

Verification takes place at several levels.

### Technical Verification

- Database is reachable
- Migrations are complete
- Required services are available
- Configuration is syntactically valid
- Persistence is operational
- Audit logging is enabled

### Security Verification

- Administrator account exists
- Roles are assigned correctly
- Authentication succeeds
- Permissions are tested
- Secrets are not exposed
- Audit events are generated

### Process Verification

- Bootstrap project exists
- Process profile is loaded
- Required tasks are created
- Task dependencies are correct
- Blocking tasks are detected
- Decision point status is calculated correctly

### Application Verification

- A user can sign in
- A user can work on bootstrap tasks
- Evidence can be attached
- Approval can be granted
- The system transitions to the operational state

---

## Local Development

### Prerequisites

- Git
- A Kubernetes cluster (e.g. [kind](https://kind.sigs.k8s.io/), [minikube](https://minikube.sigs.k8s.io/), or k3s)
- [kubectl](https://kubernetes.io/docs/tasks/tools/install-kubectl/)
- The runtime environment required by the services
- The database defined by the development profile

### Clone the Repository

```bash
git clone https://github.com/heiko-jakob/deesse
cd deesee
```

### Deploy to a Kubernetes Cluster

```bash
kubectl apply -f infrastructure/kubernetes/
```

### Run Migrations

```bash
make migrate
```

### Run Bootstrap

```bash
make bootstrap
```

The bootstrap command must be repeatable:

```bash
make bootstrap
make bootstrap
```

The second invocation must not create duplicate projects or tasks.

### Run Tests

```bash
make test
```

### Validate Process Conformance

```bash
make test-process-conformance
```

---

## Bootstrap Definition of Done

The bootstrap is complete when:

- The internal project `system-bootstrap` exists
- The `bootstrap-minimal` profile has been loaded
- All required tasks have been materialized
- No duplicate tasks exist
- An administrator account has been configured
- Identity and permissions have been verified
- System configuration has been validated
- The verification report exists
- All blocking tasks are complete
- The `installation-ready` decision point has been approved
- The system status is `OPERATIONAL`
- All relevant actions are recorded in the audit log

---

## Regular Projects

After successful bootstrap, additional projects can be created using their own profiles:

```yaml
project:
  id: safe-system-development
  name: Safe System Development
  profile: safety-critical
  strategy: incremental
```

Possible profiles include:

- `bootstrap-minimal`
- `small-project`
- `agile`
- `incremental`
- `safety-critical`
- `regulated`
- `research`
- `continuous-evolution`

Each profile may define its own roles, products, activities, decision points, evidence requirements, and tailoring rules.

---

## Roadmap

### Phase 1: Minimal Kernel

- Database schema
- Instance detection
- Migration framework
- Bootstrap project creation
- Bootstrap profile loading
- Idempotent task generation
- Readiness state calculation

### Phase 2: Bootstrap User Experience

- Administrator setup
- Configuration tasks
- Task status management
- Evidence management
- Verification report
- Operational approval

### Phase 3: Process Engine

- Process metamodel
- Role and responsibility management
- Product definitions
- Activity execution
- Decision points
- Traceability
- Audit logging

### Phase 4: Project Management

- Project creation
- Project profiles
- Tailoring
- Baselines
- Requirements management
- Risk management
- Verification management

### Phase 5: External Integrations

- GitHub
- GitLab
- Issue trackers
- Identity providers
- CI/CD systems
- Artifact repositories
- Monitoring and observability platforms

---

## Contributing

Contributions should preserve the following properties:

- Bootstrap remains idempotent
- The system remains usable with the minimal profile
- Process behavior is represented by models where practical
- Security-relevant changes include verification evidence
- Changes to process profiles are versioned
- Domain logic remains independent of external integrations
- New features include automated tests

Before submitting a pull request, run:

```bash
make test
make test-bootstrap
make test-process-conformance
```

### The Branches

| Branch         | Purpose                                              | Lifetime          |
|----------------|------------------------------------------------------|-------------------|
| `master`       | Main stable branch; should ideally always contain deployable code | Permanent         |
| `feature/*`    | Development of a new feature or user story           | Hours to a few days |
| `bugfix/*`     | Fixing a normal bug during development               | Short-lived       |
| `release/*`    | Preparing a specific version (e.g. `release/2.4.0`)  | Days to weeks     |
| `hotfix/*`     | Urgent fix for a production issue                    | Very short-lived  |
| `develop`      | Integration branch for upcoming development (GitFlow) | Permanent         |
| `maintenance/*`| Maintaining older supported versions                 | Long-term         |

---

## License

Apache License Version 2.0  
See the [LICENSE](LICENSE) file for details.
