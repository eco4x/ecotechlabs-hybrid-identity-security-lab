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
- Latest `ipconfig /all` screenshot: DHCP disabled (`No`), IPv4 `10.0.2.10`, subnet mask `255.0.0.0`, default gateway `10.0.2.2`, DNS server `10.0.2.2`.
- The address is manually configured. The observed `/8` mask is too broad for the intended VirtualBox NAT `10.0.2.0/24` network; correction to `255.255.255.0` is pending.
- Earlier output showed DHCP enabled and IPv4 `10.0.2.15`; the guest's network settings were changed between observations.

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
The successful gateway and external-IP pings show that basic IP connectivity is working. The latest screenshot confirms a manually configured address (`10.0.2.10`) with an incorrect broad subnet mask (`255.0.0.0`) and DNS server `10.0.2.2`. The default lookup through `10.0.2.2` timed out, while an explicit lookup through `10.0.2.3` succeeded. The network mask must be corrected and DNS behaviour retested before AD DS deployment.

### Next actions
1. Correct the IPv4 subnet mask from `255.0.0.0` to `255.255.255.0` for the intended `10.0.2.0/24` VirtualBox NAT network.
2. Keep the static address and gateway only after verifying they are appropriate for the NAT network.
3. Configure the intended resolver based on the observed successful explicit query to `10.0.2.3`, then retest normal `nslookup google.com`.
4. Do not install/promote AD DS until the network configuration and normal DNS lookup are verified.

### Evidence
- `ipconfig /all` screenshot confirms DHCP disabled, IPv4 `10.0.2.10`, mask `255.0.0.0`, gateway and DNS `10.0.2.2` (captured in conversation; repository upload pending).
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
