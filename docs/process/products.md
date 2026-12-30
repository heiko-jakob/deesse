# Products (Produkte)

A product is a result or artifact that must reach a defined state before it can be accepted or used as an input to a decision point. The examples below describe the intended process model; they do not imply that product management is implemented.

## Example Product Types

| ID | Type | Description | Example |
|----|------|-------------|---------|
| installation-context | configuration | Installation context and deployment characteristics | Bootstrap |
| administrator-account | identity | Initial administrator account and its non-secret verification evidence | Bootstrap |
| identity-configuration | security-configuration | Identity and permission configuration | Bootstrap |
| system-configuration | configuration | System parameters, persistence, and required service configuration | Bootstrap |
| process-baseline | process-baseline | Versioned and activated process profile baseline | Bootstrap |
| installation-verification-report | verification-evidence | Results of technical, security, and process-readiness checks against the five configuration/baseline prerequisite products | Bootstrap |
| operational-approval | decision-record | Authorized approved or rejected outcome of the installation-ready decision point, with rationale and evidence/baseline references | Bootstrap |
| requirement | requirement | Stakeholder or system requirement | Regular project |
| architecture | architecture | Architecture description | Regular project |

## Bootstrap decision-record semantics

`operational-approval` is an output of the `installation-ready` decision point, not one of its prerequisite products. It records an actual approved or rejected decision made by the `system-owner` role. It should identify the decision outcome, rationale, the five configuration/baseline products and verification report assessed, and the process baseline/version considered.

If evidence is missing, stale, incomplete, or not verifiable, the decision point remains pending/not evaluable; that condition is not an approval or rejection and must not be represented as an `operational-approval` decision. After remediation, a new actual decision produces a new record linked to prior decisions. Historical records are retained rather than overwritten.

The six required input products are individually required. The `installation-verification-report` is additional verification evidence and does not subsume or replace the installation context, administrator account, identity configuration, system configuration, or process baseline.

Domain-specific artifacts (source code, schematics, CAD models, Gerber, BOM, simulation results, etc.) are represented as products or evidence according to the multi-domain mapping in the README.
