# Validation Plan

A wizard reporting success is not enough. Record the test, expected result, actual result, and evidence.

| ID | Area | Validation | Expected result | Status |
|---|---|---|---|---|
| V-01 | VM | Boot guest and open Server Manager | Server starts and console loads | Completed |
| V-02 | Hostname | Inspect Local Server properties | Hostname is ETL-DC01 | Completed |
| V-03 | Virtual networking | Inspect VirtualBox Adapter 1 | Enabled, NAT, cable connected | Observed |
| V-04 | IP configuration | Inspect IPv4, mask, gateway, DHCP | Values understood and documented | Pending |
| V-05 | DNS | Test name resolution | DNS behaviour suitable for AD DS | Pending |
| V-06 | AD DS role | Inspect installed roles/features | AD DS installed after network readiness | Pending |
| V-07 | Domain controller | Promote and inspect domain health | Promotion completes without unresolved critical errors | Pending |
| V-08 | Directory objects | Inspect test OUs, users, groups | Objects match documented design | Pending |
| V-09 | Authentication | Sign in as fictional domain user | Authentication behaves as expected | Pending |
| V-10 | Access control | Test allowed and denied access | Permissions produce expected outcomes | Pending |

## Evidence rules
- Capture enough of the application to identify the setting.
- Do not expose passwords, recovery secrets, tokens, or unnecessary personal identifiers.
- Redact sensitive details before public release.
- Pair each screenshot with an explanation.
- Record failures and unexpected results; do not hide them.
