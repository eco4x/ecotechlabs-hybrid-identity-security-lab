# Lab Journal

Chronological record. Add results only after the activity has actually occurred.

## Entry 001 — Windows Server installation

**Status:** Completed  
**Platform:** Oracle VirtualBox  
**Guest:** Windows Server 2022 Standard Evaluation (Desktop Experience)

### Work performed
- Selected Standard Evaluation with Desktop Experience.
- Chose the custom installation path for a fresh VM.
- Completed installation and opened Server Manager.

### Result
Windows Server booted successfully and Server Manager opened.

### Evidence
Suggested filename: `WS-03-server-manager-dashboard.png`

## Entry 002 — Server rename

**Status:** Completed  
**Hostname:** `ETL-DC01`

Renamed the Windows Server guest and restarted it. The Local Server view showed the new computer name.

Suggested evidence filename: `WS-04-server-hostname.png`

## Entry 003 — Initial network inspection

**Status:** Observed; not finalised

- VirtualBox Adapter 1 enabled.
- Attached-to mode: NAT.
- Virtual cable connected.
- Initial guest IPv4: `10.0.2.15` (DHCP).
- Initial gateway: `10.0.2.2`.
- Initial DNS reported: `192.168.137.1` — requires investigation.

NAT provides outbound connectivity through the host. The DNS value must be investigated before AD DS deployment.

### Next action
Verify the network mode and understand DHCP, gateway, and DNS behaviour before assigning a stable configuration.

## Entry template

### Entry N — [Task]
- Date:
- Status: Planned / In progress / Completed / Blocked
- Objective:
- Actions performed:
- Expected result:
- Actual result:
- Validation performed:
- Evidence filenames:
- Issues and resolution:
- Security considerations:
- Next step:
