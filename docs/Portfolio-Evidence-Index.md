# Portfolio Evidence Index

This index maps senior infrastructure competencies to concrete repository evidence. Status labels are deliberately conservative.

## Status Definitions

- **Validated**: executed successfully in the lab with reviewed evidence.
- **Implemented, validation pending**: code or documentation exists but requires live execution.
- **Designed**: architecture or operating model exists but is not represented as implemented technology.
- **Planned**: future work only.

| Competency | Repository Evidence | Current Status | Validation Needed |
|---|---|---|---|
| Active Directory architecture | `architecture/`, `automation/DC01/` | Implemented, validation pending | Execute forest deployment and capture evidence |
| PowerShell automation | `automation/DC01/`, `automation/ADHealthAssessment/` | Implemented, validation pending | Execute against lab and review reports |
| AD operational health | `automation/ADHealthAssessment/` | Implemented, validation pending | Run against DC01/DC02 |
| High availability | `automation/DC02/` | Implemented, validation pending | Promote DC02 and perform controlled failover |
| Endpoint engineering | `endpoint-engineering/windows11-enterprise-management/` | Implemented, validation pending | Join CLIENT01, apply baseline, test drift |
| Incident response and RCA | `incident-response/ad-dns-major-incident/` | Implemented, exercise pending | Conduct controlled DNS incident exercise |
| Hybrid identity | `identity/` | Designed | Connect lab tenant and validate synchronization |
| Privileged access governance | `identity/entra-zero-trust/` | Designed plus readiness automation | Validate in licensed Entra tenant |
| Change safety | PowerShell `ShouldProcess`, validation and rollback documentation | Implemented | Exercise rollback criteria in lab |
| Disaster recovery | `operations/`, recovery documentation | Designed / partial implementation | Perform backup and recovery rehearsal |
| Engineering quality | `.github/workflows/powershell-quality.yml`, `tests/` | Implemented | Obtain passing CI run |
| Technical communication | README files, runbooks, architecture documents | Implemented | Add demonstration videos |

## Evidence Publication Standard

Before an artifact is promoted to **Validated**, preserve the command or workflow used, timestamped results, sanitized screenshots where useful, failures encountered, remediation performed, and final retest results. Never publish credentials, tokens, tenant identifiers, personal information, or sensitive recovery data.
