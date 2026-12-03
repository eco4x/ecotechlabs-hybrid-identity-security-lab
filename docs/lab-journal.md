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

## Entry 003 — Virtual network inspection

**Status:** Observed

- VirtualBox Adapter 1 enabled.
- Attached-to mode: NAT.
- Virtual cable connected.
- Initial guest IPv4 reported earlier: `10.0.2.15`.
- Latest screenshot: guest IPv4 `10.0.2.10`, subnet mask `255.255.255.0`.
- Default gateway: `10.0.2.2`.
- DNS server configured in latest screenshot: `10.0.2.2`.
- DHCP/static state and reason for address change remain to be verified.

## Entry 004 — Connectivity and DNS troubleshooting

**Status:** In progress

### Objective
Separate basic IP connectivity from DNS name-resolution behaviour before installing AD DS.

### Tests and results

| Test | Result | Observation |
|---|---|---|
| `ping 10.0.2.2` | Pass | 4 sent, 4 received, 0% loss |
| `ping 8.8.8.8` | Pass | 4 sent, 4 received, 0% loss |
| `nslookup google.com` | Fail | DNS server shown as Unknown at `10.0.2.2`; repeated DNS request timeouts |
| `nslookup google.com 10.0.2.3` | Pass | Explicit query to `10.0.2.3` returned a non-authoritative answer for `google.com` (IPv4 `192.178.54.174` and an IPv6 address) |

### Interpretation
The successful gateway and external-IP pings show that basic IP connectivity is working. The default lookup through `10.0.2.2` timed out, while an explicit lookup through `10.0.2.3` succeeded. This confirms that DNS resolution is possible through `10.0.2.3`; it does not yet establish why the guest received `10.0.2.2` as its configured DNS server or whether `10.0.2.3` is the correct long-term resolver for this VM.

### Next actions
1. Verify whether the guest is using DHCP or a manually assigned address.
2. Confirm the intended DNS configuration for this VirtualBox NAT setup and why the configured resolver differs from the working explicit resolver.
3. Apply only a justified configuration change, then retest normal `nslookup google.com` without specifying a server.
4. Do not install/promote AD DS until the DNS plan is understood.

### Evidence
- Latest network and DNS test screenshot: `NET-03-ip-connectivity-and-dns-test.png` (captured in conversation; repository upload still pending).
- Earlier successful gateway ping screenshot: `NET-04-gateway-connectivity.png` (captured in conversation; repository upload still pending).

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
