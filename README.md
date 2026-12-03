# EcoTechLabs Hybrid Identity & Security Lab

> A hands-on, evidence-led project exploring Windows Server identity infrastructure, Active Directory, and Microsoft Entra ID concepts.

**Status:** In progress — Windows Server installed; network troubleshooting underway  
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
| Current guest IPv4 (latest screenshot) | `10.0.2.10` |
| Subnet mask (observed) | `255.0.0.0` — incorrect for the intended VirtualBox NAT `/24` network; correction pending |
| Default gateway | `10.0.2.2` |
| DNS server configured | `10.0.2.2` — default lookup timed out; correction/verification pending |
| Gateway connectivity | Successful: 4/4 replies to `10.0.2.2` |
| External IP connectivity | Successful: 4/4 replies to `8.8.8.8` |
| DNS lookup via configured server | Failed: `nslookup google.com` timed out against `10.0.2.2` |
| Explicit DNS test | Passed: `nslookup google.com 10.0.2.3` returned a non-authoritative answer (IPv4 `192.178.54.174` plus an IPv6 address) |
| VM memory shown in Server Manager | 2 GB |
| VM virtual disk shown in Server Manager | Approximately 29.92 GB |
| AD DS role | Not yet verified as installed |

Earlier network inspection showed `10.0.2.15`; the latest screenshot shows `10.0.2.10`. The reason for the address change and the DHCP/static state still need to be verified. Do not treat either address as a final static assignment yet.

## Network troubleshooting finding

The VM can reach its NAT gateway and an external IP address. The latest `ipconfig /all` output shows DHCP disabled, IPv4 `10.0.2.10`, subnet mask `255.0.0.0`, gateway `10.0.2.2`, and DNS `10.0.2.2`. The subnet mask is not appropriate for the intended VirtualBox NAT `/24` network and needs correction to `255.255.255.0`. A normal `nslookup google.com` request timed out against `10.0.2.2`, while an explicit query to `10.0.2.3` returned records. After correcting the mask, set and verify the intended DNS resolver; do not proceed to AD DS until ordinary name resolution is reliable.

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
- [x] Confirm NAT gateway reachability from the guest.
- [x] Confirm external IP reachability from the guest.
- [ ] Resolve DNS lookup timeout and verify DNS behaviour.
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

## Honest reporting

This repository distinguishes completed work from planned work. No production deployment, successful hybrid synchronisation, or security-control effectiveness is claimed unless it is implemented and tested with evidence.

**EcoTechLabs** — *For a Smart and Safer Future.*
