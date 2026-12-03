# EcoTechLabs Hybrid Identity & Security Lab

> A hands-on, evidence-led project exploring Windows Server identity infrastructure, Active Directory, and Microsoft Entra ID concepts.

**Status:** In progress — Windows Server installed; network preparation underway  
**Environment:** Oracle VirtualBox · Windows Server 2022 Standard Evaluation (Desktop Experience)  
**Project owner:** EcoTechLabs

## Purpose

This repository documents the design, implementation, validation, and security review of a small hybrid-identity learning environment. The aim is to understand why identity infrastructure is configured in particular ways, how controls are tested, and how findings are documented.

This is a learning lab, not a production deployment. All identities and organisational data created in the lab will be fictional.

## Learning objectives

- Understand virtual networking, IP addressing, routing, and DNS dependencies.
- Install and configure Active Directory Domain Services (AD DS).
- Create and manage test users, groups, organisational units, and computer accounts.
- Explore authentication, authorisation, least privilege, and Group Policy.
- Understand the relationship between on-premises Active Directory and Microsoft Entra ID.
- Validate configurations, troubleshoot failures, and document evidence.
- Assess security risks and record remediation and retest results.

## Lab environment — observed so far

| Component | Observed state |
|---|---|
| Hypervisor | Oracle VirtualBox |
| Guest OS | Windows Server 2022 Standard Evaluation, Desktop Experience |
| Server hostname | `ETL-DC01` |
| Virtual network | Adapter 1 enabled; NAT; virtual cable connected |
| Initial guest IPv4 | `10.0.2.15` (DHCP) |
| Initial gateway | `10.0.2.2` |
| Initial DNS reported | `192.168.137.1` — requires investigation |
| VM memory shown in Server Manager | 2 GB |
| VM virtual disk shown in Server Manager | Approximately 29.92 GB |
| AD DS role | Not yet verified as installed |

These are initial observations, not a final recommended configuration. Network and DNS settings must be validated before domain-controller promotion.

## Intended architecture

The diagram describes the intended learning design. It does not imply that all components are already deployed.

```text
Physical host
    |
Oracle VirtualBox
    |
Windows Server 2022 VM — ETL-DC01
    |
Planned: Active Directory Domain Services + DNS
    |
Test domain, users, groups and policies
    |
Future study: Entra ID relationship / integration
```

Any Entra integration will be considered only after the local domain is healthy and prerequisites, connectivity, licensing, and supported methods have been checked.

## Repository map

- `docs/architecture.md` — intended design and component responsibilities.
- `docs/lab-journal.md` — chronological record of completed work and observations.
- `docs/validation-plan.md` — tests and expected evidence.
- `docs/security-considerations.md` — risks, safeguards, and limitations.
- `evidence/README.md` — screenshot naming and handling rules.

## Project phases

- [x] Initial Windows Server VM installation.
- [x] Rename server to `ETL-DC01`.
- [x] Inspect VirtualBox Adapter 1 and confirm NAT mode.
- [ ] Validate network configuration and choose a stable addressing approach.
- [ ] Install AD DS and DNS.
- [ ] Promote server to a new lab forest and validate domain health.
- [ ] Create fictional organisational units, users, and security groups.
- [ ] Test authentication and group-based access.
- [ ] Explore Group Policy and selected security controls.
- [ ] Consider a separate client VM if host resources permit.
- [ ] Study Entra integration prerequisites and document a safe approach.
- [ ] Complete security review, remediation, and retesting.

## Evidence standard

Each screenshot should have a clear filename, phase, date, explanation, expected result, actual result, and any limitation. Screenshots are evidence of a particular observed state; they do not by themselves prove that a control is effective.

Never commit passwords, recovery codes, tokens, private keys, personal data, real employee information, or sensitive tenant details. Redact identifiers and network details that are not necessary for public demonstration. Keep original evidence private and publish sanitised copies only if the repository is made public.

## Current progress

Windows Server 2022 Standard Evaluation with Desktop Experience has been installed in VirtualBox. The server has been renamed `ETL-DC01`. Server Manager has been opened, and the VM's first network adapter has been observed using NAT. The guest initially received an address through DHCP. Network validation is the next task; AD DS deployment has not yet been recorded as complete.

## Honest reporting

This repository distinguishes completed work from planned work. No production deployment, successful hybrid synchronisation, or security-control effectiveness is claimed unless it is implemented and tested with evidence.

**EcoTechLabs** — *For a Smart and Safer Future.*
