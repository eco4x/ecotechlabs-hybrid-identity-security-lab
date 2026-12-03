# Architecture and Design

**Status:** Intended design; planned components are not yet deployed.

## Design goals
- Build a small, isolated Windows identity environment.
- Understand Active Directory dependencies on stable addressing and DNS.
- Use fictional identities and least-privilege patterns.
- Keep the environment feasible on a resource-constrained host.
- Document the boundary between on-premises AD and Microsoft Entra ID.

## Intended architecture
```text
Physical host
  └─ Oracle VirtualBox
       └─ Windows Server 2022 VM: ETL-DC01
            └─ Planned AD DS + DNS
                 └─ Planned lab forest, users, groups and policies
                      └─ Future study: Microsoft Entra ID integration
```

## Component status

| Component | Responsibility | Status |
|---|---|---|
| VirtualBox | Runs guest OS | In use |
| Windows Server 2022 | Identity services platform | Installed |
| ETL-DC01 | Intended domain controller | Renamed; not promoted |
| AD DS | Central directory and domain authentication | Planned |
| DNS | Name resolution for AD clients | To be validated/configured |
| Microsoft Entra ID | Cloud identity platform | Integration not performed |

## Network design notes

VirtualBox Adapter 1 currently uses NAT. Initial guest observations included DHCP addressing. A domain controller needs reliable name resolution and a stable network identity. Verify the actual gateway and DNS behaviour before changing IP settings or promoting the server.

A later client exercise may require an isolated internal or host-only network. Plan that boundary to avoid unintentionally exposing directory services to the physical LAN.

## Resource constraints

The host has 8 GB RAM and limited free disk space. The VM has been observed with 2 GB RAM and an approximately 29.92 GB virtual disk. Check host storage before adding VMs or services.

## Security boundaries
- Use fictional lab users only.
- Never use production credentials in the VM.
- Do not expose directory services to untrusted networks.
- Separate administrative and test-user identities.
- Check licensing and prerequisites before Entra integration.
