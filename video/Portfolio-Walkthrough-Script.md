# Five-Minute Enterprise Infrastructure Portfolio Walkthrough

## 0:00 to 0:40 | Opening

This portfolio demonstrates how I approach Microsoft enterprise infrastructure as an engineering system rather than a collection of isolated servers. The environment combines Windows Server, Active Directory, DNS, Group Policy, PowerShell automation, endpoint engineering, operational health, resilience, recovery, and hybrid identity design.

## 0:40 to 1:30 | Architecture

The core lab begins with DC01 providing Active Directory Domain Services and DNS for the `corp.hjfb.lab` forest. CLIENT01 represents a managed Windows 11 enterprise endpoint. DC02 extends the design for redundant directory and DNS services. The architecture is deliberately documented with the lab limitations separated from production recommendations.

## 1:30 to 2:20 | Automation

The PowerShell portfolio includes phased deployment, prerequisite validation, secure runtime handling of sensitive values, `ShouldProcess` and `-WhatIf` change controls, health assessment, structured logging, and HTML and JSON reporting. The objective is repeatability and operational evidence, not simply reducing keystrokes.

## 2:20 to 3:10 | Operations and Resilience

The operational layer validates Active Directory services, DNS, replication, SYSVOL, NETLOGON, time synchronization, and event health. The DC02 package is designed to prove that directory and authentication services remain available during a controlled DC01 outage and that replication converges correctly after recovery.

## 3:10 to 4:00 | Security and Incident Response

The portfolio includes an evidence-driven AD and DNS incident case study and a Microsoft Entra Zero Trust privileged-access design. The incident workflow moves from baseline to detection, evidence collection, root-cause analysis, remediation, retesting, and permanent corrective action. The Entra design addresses Conditional Access, strong authentication, just-in-time privilege, emergency access, monitoring, and access reviews.

## 4:00 to 4:40 | Evidence Standard

I separate documented design, implemented automation, and live-validated capability. A project is not marked validated until I have executed it in the lab, preserved sanitized evidence, documented failures and remediation, and completed a successful retest. That evidence model makes the repository auditable and keeps portfolio claims defensible in an interview.

## 4:40 to 5:00 | Close

The current validation sequence is DC01, Active Directory health, CLIENT01, DC02 redundancy, controlled failover, incident response, and endpoint compliance. The goal is to demonstrate that I can design, automate, troubleshoot, secure, recover, and communicate enterprise infrastructure from architecture through operations.
