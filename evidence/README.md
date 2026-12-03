# Evidence Directory

Store only sanitised screenshots and supporting evidence safe to commit. Keep original screenshots private if they reveal unnecessary network, tenant, account, or personal information.

## Naming convention

Use `<PHASE>-<NUMBER>-<short-description>.png` (or the correct original image extension).

## Evidence register

| Filename | What it demonstrates | Upload status |
|---|---|---|
| WS-03-server-manager-dashboard.png | Windows Server installed and Server Manager opened | Not uploaded |
| WS-04-server-hostname.png | Server renamed to ETL-DC01 | Not uploaded |
| NET-01-virtualbox-adapter-nat.png | VirtualBox Adapter 1 uses NAT | Not uploaded |
| NET-02-guest-ip-configuration-redacted.png | Guest network settings | Not uploaded |
| NET-03-ip-connectivity-and-dns-test.png | Current guest IP details and nslookup timeout against 10.0.2.2 | Captured in conversation; not uploaded |
| NET-04-gateway-connectivity.png | Successful ping to NAT gateway | Captured in conversation; not uploaded |

## Current finding

The guest has demonstrated successful IP connectivity to its NAT gateway and to an external IP address, while DNS lookup through the configured DNS server timed out. Preserve both successful and failed test evidence; do not represent the network as fully validated until DNS is resolved and retested.

Do not mark an image uploaded until it exists in this repository.
