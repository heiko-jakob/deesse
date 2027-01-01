# Déesse

**Démarche d’Évolution et d’Excellence pour des Systèmes Sûrs et Évolutifs**  
*An Integrated Approach to the Continuous Evolution and Excellence of Safe and Evolvable Systems*

Déesse brings agentic DevOps practices to engineering beyond software, unifying workflows across software, electronics, and mechanical design.

---

## What It Is

Déesse is being designed as a process-driven engineering suite for software, electronics, and mechanical systems.

Its intended purpose is to support the continuous development, assurance, verification, and evolution of safe and evolvable systems across those domains.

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

The design goal is to go beyond documentation: core process elements are intended to become **executable**. This is a target capability, not a claim that a process engine is currently implemented.

---

## Documentation

- [Process documentation](docs/process/README.md) — process concepts, products, activities, roles, and decision points
- [Architecture documentation](docs/architecture/README.md) — architecture index and Architecture Decision Records (ADRs)
- [Contributing guide](CONTRIBUTING.md) — contribution workflow aligned with V-Modell XT concepts

---

## Domains and Profiles

In both this table and the [Standards](#standards) table below, **Implemented & supported** reports the status of Déesse's own capability or profile support:

- **Yes** — Déesse implements the listed domain/profile capability or standards-related process support, and recorded verification evidence demonstrates that the Déesse capability works as described. It does not by itself assert formal conformance to any standard, legal or regulatory conformity, certification, or validation of a user's product.
- **No** — The entry is considered as a design objective or intended capability only and is not yet implemented or verified.

| Category | Name                    | Type / Scope                      | Implemented & supported | Since version |
|----------|-------------------------|-----------------------------------|-------------------------|---------------|
| Domain   | Software                | Primary domain                    | No                      | —             |
| Domain   | Electronics             | Primary domain                    | No                      | —             |
| Domain   | Mechanics               | Primary domain                    | No                      | —             |
| Profile  | bootstrap-minimal       | Installation / system bootstrap   | No                      | —             |
| Profile  | small-project           | Lightweight projects              | No                      | —             |
| Profile  | agile                   | Agile / Scrum-oriented            | No                      | —             |
| Profile  | incremental             | Incremental development           | No                      | —             |
| Profile  | safety-critical         | High-integrity / safety processes | No                      | —             |
| Profile  | regulated               | Regulated environments            | No                      | —             |
| Profile  | research                | Research-oriented                 | No                      | —             |
| Profile  | continuous-evolution    | Continuous evolution focus        | No                      | —             |

---

## Standards

Déesse is designed as a standards-independent process engine: its design objective is to represent the *process* aspects of the following standards and related references (lifecycle, evidence, traceability, roles, decision points) through composable, versioned declarative definitions and configuration—not hardcoded workflow logic in the engine.

None of the entries below is currently implemented or verified in Déesse (see the shared definition of **Implemented & supported** under [Domains and Profiles](#domains-and-profiles)). Listing or supporting a process profile does not by itself confer product certification or establish legal or regulatory conformity.

The names, edition years, publication status, and grouping in this table are preliminary design references and are **not** verified or endorsed by this status table. Source-edition verification, provenance, and classification of regulations, frameworks, protocols, and other non-standard entries are tracked separately under [Issue #31](https://github.com/heiko-jakob/deesse/issues/31) (ADR-0013) and [Issue #38](https://github.com/heiko-jakob/deesse/issues/38) (ADR-0020).

| Standard                              | Scope / Focus                          | Implemented & supported | Since version |
|---------------------------------------|----------------------------------------|-------------------------|---------------|
| ISO/IEC/IEEE 12207:2026               | Software life cycle processes          | No                      | —             |
| ISO/IEC/IEEE 15288:2023               | System life cycle processes            | No                      | —             |
| ISO/IEC/IEEE 29148:2018               | Requirements engineering               | No                      | —             |
| ISO 9001:2026                         | Quality management                     | No                      | —             |
| V-Modell XT                           | Process model (reference)              | No                      | —             |
| ISO/IEC 25010:2023                    | Product quality model                  | No                      | —             |
| IEC 61508                             | Functional safety                      | No                      | —             |
| ISO 26262                             | Automotive functional safety           | No                      | —             |
| DO-178C / DO-254 / DO-330             | Airborne software / hardware / tools   | No                      | —             |
| IEC 62304                             | Medical device software                | No                      | —             |
| ISO/SAE 21434                         | Automotive cybersecurity               | No                      | —             |
| IEC 62443                             | Industrial automation security         | No                      | —             |
| EU AI Act + Digital Omnibus           | AI risk management                     | No                      | —             |
| Machinery Regulation (EU) 2023/1230   | Machinery safety (from 2027)           | No                      | —             |
| NIST SSDF / OWASP ASVS / SAMM         | Secure development                     | No                      | —             |
| ISO/IEC 27001:2022                    | Information security management        | No                      | —             |
| ISO/IEC 42001:2023                    | AI management system                   | No                      | —             |
| Agile Manifesto                       | Values and principles for Agile        | No                      | —             |
| Scrum Guide                           | Scrum framework                        | No                      | —             |
| UML                                   | Structural and behavioral modeling     | No                      | —             |
| EN 50716:2023                         | Railway software development           | No                      | —             |
| ISO 21448:2022                        | Safety of the intended functionality   | No                      | —             |
| MISRA C / MISRA C++                   | Coding guidelines                      | No                      | —             |
| SEI CERT C                            | Secure coding guidance                 | No                      | —             |
| ISO 12100:2010                        | Machinery safety principles            | No                      | —             |
| ISO 13849-1:2023                      | Safety-related parts of control systems| No                      | —             |
| IEC 62061                             | Functional safety of machinery         | No                      | —             |
| SPDX / CycloneDX / OpenVEX / SLSA     | Supply-chain and provenance            | No                      | —             |
| OWASP Top 10 for LLM Applications     | LLM application security risks         | No                      | —             |
| Model Context Protocol                | AI tool and data source connectivity   | No                      | —             |
| NIS2 Directive (EU) 2022/2555         | Cybersecurity risk management          | No                      | —             |
| DORA (EU) 2022/2554                   | Digital operational resilience         | No                      | —             |
| EU Cyber Resilience Act (EU) 2024/2847| Cybersecurity for digital products     | No                      | —             |
| GDPR (EU) 2016/679                    | Data protection                        | No                      | —             |
| NIST AI Risk Management Framework     | AI governance and risk management      | No                      | —             |
| EBA Guidelines on ICT and security    | ICT and security risk management       | No                      | —             |
| IEC 61511                             | Functional safety for SIS              | No                      | —             |
| ISO/IEC/IEEE 24765:2017               | Vocabulary for systems and software    | No                      | —             |
| ISO/IEC/IEEE 29119 series             | Software testing                       | No                      | —             |

---

## Guiding Principles

### Process as an Executable Model
Roles, products, activities, dependencies, and decision points are intended to be stored as structured models. Concrete tasks and validations are intended to be derived from those models.

### Bootstrap as an Internal Project
The installation is represented as a special internal project with the fixed identifier `system-bootstrap`.

The intended minimal system kernel creates this project. The project then manages the tasks required to complete the installation.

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

The following is a **target architecture**, not a description of currently implemented components. It separates the intended system into three logical layers:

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
Create or reuse the six technical bootstrap tasks
    │
    ▼
Configure installation and activate process baseline
    │
    ▼
Verify installation and produce installation-verification-report
    │
    ▼
Evaluate decision point: installation-ready
    │
    ├── Missing or stale prerequisites ──► Remain pending; collect evidence
    │
    ├── Rejected ────────────────────────► Record rejection; remediate and re-evaluate
    │
    └── Approved ───────────────────────► Regular system operation
```

The six technical activities are defined in [Activities](docs/process/activities.md). The final evaluation is a decision point, not a seventh activity. Only an approved `installation-ready` decision permits operational activation.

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

The six technical activities and the final decision point are separate process elements. Stable activity IDs map to the display labels below.

| Element | Stable ID | Display name | Result | Blocking |
|---------|------------|--------------|--------|----------|
| Activity | `capture-installation-context` | Capture installation context | Installation context | Yes |
| Activity | `configure-administrator` | Configure administrator account | Administrator account | Yes |
| Activity | `configure-identity` | Configure identity and permissions | Identity configuration | Yes |
| Activity | `configure-system` | Configure system parameters | System configuration | Yes |
| Activity | `activate-process-baseline` | Activate process baseline | Process baseline | Yes |
| Activity | `verify-installation` | Verify installation | Installation verification report | Yes |
| Decision point | `installation-ready` | Evaluate installation readiness | Operational approval decision record (approved or rejected) | Yes |

“Approve operation” is the decision-point evaluation represented by `installation-ready`; it is not an activity and does not create a separate task.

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
    required_approvals:
      - system-owner
    produces:
      - operational-approval
```

The role entries above identify reusable role concepts only. This example does not assign responsible or participating roles to the six activities; the activity responsibility matrix remains undefined. The `system-owner` role is the only bootstrap role with a currently documented binding responsibility: approval of `installation-ready`.

**Profile versus instance terminology:** In a process-profile definition, `requires` declares the product types/identifiers that a decision-point definition depends on. In a project decision-point instance, `required_products` lists the concrete required products for that instance. These names describe different model levels; they are not interchangeable aliases. The profile's `required_approvals` and `produces` likewise describe the decision-point definition and its output contract.

---

## Target Repository Structure

The following tree is a proposed target structure. Directories and components shown here are not necessarily present in the current repository.

**Metamodel status:** The process metamodel referenced below (`model/metamodel/`) is currently **proposed and unaccepted** ([Issue #12](https://github.com/heiko-jakob/deesse/issues/12), [draft PR #52](https://github.com/heiko-jakob/deesse/pull/52)). No accepted metamodel specification exists under `docs/process/` yet.

```
deesse/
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

The intended domain model treats a project as a concrete instance of a process profile:

```yaml
project:
  id: example-project
  name: Example Project
  profile: safety-critical
  strategy: incremental
  status: active
```

### Task

The intended model creates a task from an activity within a project:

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
    - installation-context
    - administrator-account
    - identity-configuration
    - system-configuration
    - process-baseline
    - installation-verification-report
  required_approvals:
    - system-owner
  blocking_tasks:
    - capture-installation-context
    - configure-administrator
    - configure-identity
    - configure-system
    - activate-process-baseline
    - verify-installation
  produces:
    - operational-approval
```

### Multi-Domain Artifacts

Déesse treats design and verification artifacts from software, electronics, and mechanical engineering as first-class products and evidence inside the same process model.

**Example**  
Requirement: “Housing must provide IP65 protection”  
- Linked products: mechanical CAD model, electronics enclosure interface drawing  
- Evidence: sealing simulation result, prototype water-ingress test report  
- Decision point: design baseline approved

| Concept              | Software              | Electronics                  | Mechanical                     | Typical role in Déesse      |
|----------------------|-----------------------|------------------------------|--------------------------------|-----------------------------|
| Source artifact      | Source code           | Schematics, HDL              | CAD models, drawings           | Product (design)            |
| Build artifact       | Object / binary       | Gerber, drill files          | STEP, toolpaths, STL           | Product (build)             |
| Dependency list      | Link / SBOM           | BOM                          | Parts / material list          | Product (configuration)     |
| Verification result  | Test results          | Simulation / SI/PI results   | FEA / CFD / test results       | Evidence (verification)     |

The complete domain mapping table and rules belong in the process documentation (e.g. `model/profiles/domain-mapping.md` or equivalent), corresponding to V-Modell XT process documentation / Arbeitshilfe rather than a Requirement or Decision product.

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

The following is a conceptual progression, not an implemented state machine:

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
    ├── prerequisites missing or stale ──► remain pending / not evaluable
    │
    ├── evaluated and rejected ──────────► remediation and a new evaluation
    │
    └── evaluated and approved ──────────► OPERATIONAL
```

The `installation-ready` decision is not evaluable while any required product is missing, stale, or not available for assessment. That condition is pending, not an approval or rejection. Once evaluable, the `system-owner` role records an approved or rejected outcome with its rationale.

A rejected outcome does not activate the system. After remediation, a new evaluation is recorded and linked to the prior decision; historical decision records are retained and never overwritten. The system may reach `OPERATIONAL` only after an approved decision and validation of all required evidence.

These outcome descriptions define intended process semantics only. They do not introduce an implemented task-state model or runtime transition rules.

## Idempotency and Versioning

Every automatically generated bootstrap task requires a stable key. The key must be stable across retries for the same logical resource and profile version:

```
system-bootstrap:capture-installation-context:v1
system-bootstrap:configure-administrator:v1
system-bootstrap:configure-identity:v1
system-bootstrap:configure-system:v1
system-bootstrap:activate-process-baseline:v1
system-bootstrap:verify-installation:v1
```

The decision record is a separate output of the `installation-ready` evaluation. Re-evaluation creates a new record linked to the prior decision; it must not overwrite the historical record.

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
- Explicit approval by the `system-owner` role at the `installation-ready` decision point
- No operational activation while any of the six required products is missing, stale, or unvalidated, or while a mandatory verification check has failed
- Rejected decisions retain their rationale and require remediation followed by a new evaluation

**Secrets must not be stored in the repository, process profiles, or generated tasks.**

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
- The `system-owner` can record an authorized approved or rejected `installation-ready` decision
- A rejected or not-yet-evaluable decision cannot activate the system
- Only an approved decision allows transition to the operational state

---

## Development Status

This repository is currently at the process-model and documentation foundation stage. The process concepts and target architecture are being defined, but the application runtime, database migrations, bootstrap kernel, process/task engines, Kubernetes deployment, and automated conformance checks are not yet implemented.

The deployment, bootstrap, state, and verification descriptions elsewhere in this README express intended behavior and acceptance goals. Treat them as design material until corresponding code, tests, and operational evidence exist. The bootstrap activity definitions and decision-point semantics are documented design-stage baselines, not formal process-model acceptance or implemented runtime capability.

## Bootstrap Definition of Done

The bootstrap is complete when:

- The internal project `system-bootstrap` exists
- The `bootstrap-minimal` profile has been loaded
- All required tasks have been materialized
- No duplicate tasks exist
- An administrator account has been configured
- Identity and permissions have been verified
- System configuration has been validated
- The installation context, administrator account, identity configuration, system configuration, and process baseline products exist and are current
- The verification report exists and confirms the required technical, security, and process checks
- All six technical bootstrap tasks are complete
- The `installation-ready` decision point has an approved decision recorded by the `system-owner` role
- Any prior rejected decision remains in the decision history and is linked to the subsequent approved evaluation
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

Possible profiles include those listed in the Domains and Profiles table above.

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

- Process metamodel *(proposed/unaccepted — [Issue #12](https://github.com/heiko-jakob/deesse/issues/12), [draft PR #52](https://github.com/heiko-jakob/deesse/pull/52))*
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

No standard build, test, or Make targets are established yet. Until executable checks are added, verify the changed documentation and links, and describe the checks actually performed in the pull request. See [CONTRIBUTING](CONTRIBUTING.md#local-checks).

### The Branches

| Branch         | Purpose                                              | Lifetime          |
|----------------|------------------------------------------------------|-------------------|
| `master`       | Main stable branch; should ideally always contain deployable code | Permanent         |
| `feature/*`    | Development of a new feature or user story           | Hours to a few days |
| `bugfix/*`     | Fixing a normal bug during development               | Short-lived       |
| `docs/*`       | Documentation, process, governance, or specification changes | Hours to a few days |
| `release/*`    | Preparing a specific version (e.g. `release/2.4.0`)  | Days to weeks     |
| `hotfix/*`     | Urgent fix for a production issue                    | Very short-lived  |
| `develop`      | Optional integration branch when GitFlow is explicitly selected | Only while that strategy is active |
| `maintenance/*`| Maintaining older supported versions                 | Long-term         |

Historical merged pull requests that used `fix/*`, `vibe/*`, or unprefixed branch names are pre-convention legacy practice (history is not rewritten); all new branches must use the documented branch types above.

---

## License

Apache License Version 2.0  
See the [LICENSE](LICENSE) file for details.
