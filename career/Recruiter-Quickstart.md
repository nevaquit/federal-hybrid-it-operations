# Recruiter Quickstart

## Senior Infrastructure Engineering Profile

This portfolio demonstrates the design, automation, validation, security, monitoring, and recovery of Microsoft enterprise infrastructure using Windows Server, Active Directory, DNS, Group Policy, PowerShell, Hyper-V, Microsoft Entra ID, and operational engineering practices.

## What I Engineer

- Active Directory and DNS infrastructure
- Windows Server deployment and validation
- High-availability and recovery designs
- Windows 11 enterprise endpoint standards
- Hybrid identity and privileged access architectures

## What I Automate

- Server prerequisite and deployment workflows
- Active Directory health assessments
- Repeatable readiness and compliance checks
- Evidence collection and structured reporting
- Failover, incident, and endpoint validation workflows

## What I Troubleshoot

- Active Directory and DNS dependencies
- Replication and service health
- Authentication and Group Policy issues
- Configuration drift and endpoint compliance
- Infrastructure incidents using evidence-driven root-cause analysis

## What I Secure

- Least-privilege administration
- PowerShell change safety and secret handling
- Microsoft Entra privileged access design
- Conditional Access and emergency-access procedures
- Security logging and operational evidence handling

## Evidence Map

| Capability | Evidence | Status |
|---|---|---|
| AD health engineering | `automation/ADHealthAssessment/` | Implemented, live validation pending |
| DC01 deployment | `automation/DC01/` | Implemented, live execution pending |
| DC02 resilience | `automation/DC02/` | Implemented, live validation pending |
| Windows 11 endpoint engineering | `endpoint-engineering/windows11-enterprise-management/` | Implemented, live validation pending |
| Major incident RCA | `incident-response/ad-dns-major-incident/` | Implemented, exercise pending |
| Entra Zero Trust privileged access | `identity/entra-zero-trust/` | Design and readiness automation implemented, tenant validation pending |
| PowerShell quality gates | `.github/workflows/powershell-quality.yml` | Implemented, CI validation pending |

## Interview Positioning

The portfolio is intentionally evidence based. A capability is not marked validated until it has been executed in the lab and the resulting evidence has been reviewed and sanitized. The current focus is converting implemented automation into live operational proof, beginning with DC01, CLIENT01, and DC02.
