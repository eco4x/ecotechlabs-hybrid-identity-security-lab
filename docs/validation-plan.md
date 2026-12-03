# Validation Plan

A wizard reporting success is not enough. Record the test, expected result, actual result, and evidence.

| ID | Area | Validation | Expected result | Status |
|---|---|---|---|---|
| V-01 | VM | Boot guest and open Server Manager | Server starts and console loads | Completed |
| V-02 | Hostname | Inspect Local Server properties | Hostname is ETL-DC01 | Completed |
| V-03 | Virtual networking | Inspect VirtualBox Adapter 1 | Enabled, NAT, cable connected | Observed |
| V-04 | Gateway | Ping configured NAT gateway | Replies received | Passed: 4/4 |
| V-05 | External IP | Ping 8.8.8.8 | Replies received | Passed: 4/4 |
| V-06 | DNS via configured resolver | Run `nslookup google.com` | Configured DNS server resolves query | Failed: timed out at 10.0.2.2 |
| V-06a | Explicit DNS resolver test | Run `nslookup google.com 10.0.2.3` | Explicit resolver returns DNS records | Passed: non-authoritative answer returned |
| V-07 | IP configuration | Verify address, mask, gateway, DHCP state | Static `10.0.2.10`, `/24` mask, intended gateway; DHCP state documented | Failed/in progress: DHCP disabled; observed mask is `255.0.0.0` and requires correction |
| V-08 | DNS readiness | Resolve `google.com` using the guest's normal configured resolver after investigation | DNS behaves as required before AD DS | Pending |
| V-09 | AD DS role | Inspect installed roles/features | AD DS installed after network readiness | Pending |
| V-10 | Domain controller | Promote and inspect domain health | Promotion completes without unresolved critical errors | Pending |
| V-11 | Directory objects | Inspect test OUs, users, groups | Objects match documented design | Pending |
| V-12 | Authentication | Sign in as fictional domain user | Authentication behaves as expected | Pending |
| V-13 | Access control | Test allowed and denied access | Permissions produce expected outcomes | Pending |

## Evidence rules
- Capture enough of the application to identify the setting.
- Do not expose passwords, recovery secrets, tokens, or unnecessary personal identifiers.
- Redact sensitive details before public release.
- Pair each screenshot with an explanation.
- Record failures and unexpected results; do not hide them.
