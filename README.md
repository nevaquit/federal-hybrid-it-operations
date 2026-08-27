# Federal Hybrid IT Operations Portfolio

![Portfolio Status](https://img.shields.io/badge/Portfolio-v1.0-blue)
![Current Phase](https://img.shields.io/badge/Current%20Phase-Live%20Validation-orange)
![Last Updated](https://img.shields.io/badge/Last%20Updated-August%2027%2C%202026-brightgreen)

Enterprise infrastructure engineering portfolio demonstrating Windows Server, Active Directory, DNS, Group Policy, Microsoft Entra ID, PowerShell automation, endpoint engineering, monitoring, resilience, incident response, recovery, and production-oriented technical documentation.

## 60-Second Portfolio Overview

This repository presents one cohesive fictional enterprise environment rather than disconnected labs. The engineering model progresses from architecture and automated deployment through health validation, endpoint integration, redundancy, controlled failure, incident response, recovery, and hybrid identity security.

**Recruiters and hiring managers:** start with the [Recruiter Quickstart](career/Recruiter-Quickstart.md) and [Portfolio Evidence Index](docs/Portfolio-Evidence-Index.md).

**Current engineering priority:** convert implemented automation into live, sanitized operational evidence beginning with DC01 deployment.

## Evidence Standard

Portfolio status is deliberately conservative:

- **Validated** means the capability was executed successfully in the lab and supporting evidence was reviewed.
- **Implemented, validation pending** means code and documentation exist but live execution remains outstanding.
- **Designed** means the architecture or operating model is documented but should not be represented as a live implementation.
- **Planned** means future work only.

## Featured Engineering Work

| Capability | Evidence | Status |
|---|---|---|
| DC01 automated forest deployment | [DC01 Automation](automation/DC01/README.md) | Implemented, live execution pending |
| Active Directory health assessment | [AD Health Toolkit](automation/ADHealthAssessment/README.md) | Implemented, live validation pending |
| DC02 redundancy and failover | `automation/DC02/` | Implemented, live validation pending |
| Windows 11 endpoint engineering | `endpoint-engineering/windows11-enterprise-management/` | Implemented, live validation pending |
| AD/DNS major incident RCA | `incident-response/ad-dns-major-incident/` | Implemented, exercise pending |
| Entra Zero Trust privileged access | [Entra Zero Trust](identity/entra-zero-trust/README.md) | Design and readiness automation implemented, tenant validation pending |
| PowerShell engineering quality gates | `.github/workflows/powershell-quality.yml` and `tests/` | Implemented, CI validation pending |

## Architecture Story

```mermaid
flowchart LR
    Users[Enterprise Users] --> Client[CLIENT01 Windows 11]
    Client --> DC1[DC01 AD DS + DNS]
    Client --> DC2[DC02 AD DS + DNS]
    DC1 <--> DC2
    DC1 --> Entra[Microsoft Entra ID]
    DC2 --> Entra
    Entra --> ZeroTrust[Conditional Access + Privileged Access]
    DC1 --> Monitor[Health + Security Monitoring]
    DC2 --> Monitor
    Monitor --> IR[Incident Response]
    IR --> Recovery[Recovery + Corrective Action]
```

## Engineering Progression

```mermaid
flowchart LR
    A[Architecture] --> B[PowerShell Automation]
    B --> C[DC01 Live Validation]
    C --> D[CLIENT01 Integration]
    D --> E[DC02 Redundancy]
    E --> F[Controlled Failover]
    F --> G[Incident and Recovery]
    G --> H[Endpoint Compliance]
    H --> I[Hybrid Identity]
    I --> J[Zero Trust Privileged Access]
```

## Current Validation Sequence

1. Execute DC01 deployment in the isolated Hyper-V lab.
2. Validate the forest with `Test-DC01Deployment.ps1`.
3. Run the Active Directory Health Assessment Toolkit and preserve sanitized HTML/JSON evidence.
4. Join and validate CLIENT01.
5. Promote DC02 and validate AD/DNS replication.
6. Perform controlled DC01 failover and recovery.
7. Conduct the AD/DNS incident exercise and publish the root-cause analysis.
8. Validate endpoint compliance and controlled configuration-drift remediation.
9. Validate hybrid identity and privileged-access controls when an appropriate Microsoft Entra tenant and licensing are available.

## Repository Map

- `architecture/` - current-state, target-state, local-lab, and data-flow designs
- `automation/` - PowerShell deployment, health, validation, resilience, and reporting tooling
- `identity/` - Active Directory, hybrid identity, access-control, and Entra privileged-access design
- `endpoint-engineering/` - Windows 11 enterprise baseline, patching, compliance, and drift management
- `incident-response/` - operational incident playbooks, evidence collection, and root-cause analysis
- `operations/` - build roadmap, monitoring, backup, patching, vulnerability management, and recovery
- `change-management/` - implementation, impact assessment, validation, and rollback
- `career/` - recruiter-facing positioning and evidence navigation
- `video/` - demonstration and portfolio walkthrough scripts
- `docs/` - evidence index, release notes, lessons learned, and progress records

## Core Engineering Principles

1. Protect service availability.
2. Apply least privilege and separation of duties.
3. Automate repeatable administrative work.
4. Use dry-run and change-safety controls where practical.
5. Validate changes with objective evidence.
6. Define rollback criteria before implementation.
7. Monitor health, security, and capacity.
8. Test recovery rather than assuming backups are sufficient.
9. Preserve failures, remediation, and retest results as engineering evidence.
10. Separate lab proof from production recommendations.

## Portfolio v1.0

Read the [v1.0 Release Notes](docs/Portfolio-v1.0-Release-Notes.md), use the [Evidence Index](docs/Portfolio-Evidence-Index.md) to trace claims to artifacts, and use the [Five-Minute Walkthrough Script](video/Portfolio-Walkthrough-Script.md) for the recruiter-facing demonstration.

## Security Notice

This is a fictional lab environment. Do not commit passwords, API keys, tokens, tenant secrets, recovery credentials, personally identifiable information, or unsanitized operational reports. Scripts must be reviewed and tested in a non-production environment before use.

## Author

Henry Jenkins  
Senior IT Operations | Cybersecurity | Infrastructure Engineering
