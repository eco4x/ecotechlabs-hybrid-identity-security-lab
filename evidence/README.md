# Evidence Directory

Store sanitised screenshots and supporting evidence safe to commit. Keep original screenshots private if they reveal unnecessary network, tenant, account, or personal information.

## Naming convention

Use `<PHASE>-<NUMBER>-<short-description>.<extension>`.

## Evidence register

| Filename | What it demonstrates | Upload status |
|---|---|---|
| WS-03-server-manager-dashboard.png | Windows Server installed and Server Manager opened | Not uploaded |
| WS-04-server-hostname.png | Server renamed to ETL-DC01 | Not uploaded |
| NET-01-virtualbox-adapter-nat.png | VirtualBox Adapter 1 uses NAT | Not uploaded |
| NET-02-ipconfig-guest-network.jpg | Guest network adapter configuration and IP details | Captured; upload pending |
| NET-03-dns-lookup-timeout.jpg | DNS lookup timeout against 10.0.2.2 | **Uploaded** |
| NET-04-ip-connectivity-tests.jpg | Successful external IP connectivity test | Captured; upload pending |
| NET-05-gateway-ping-success.jpg | Successful ping to NAT gateway | Captured; upload pending |

## Current finding

The guest demonstrated successful IP connectivity to the NAT gateway and an external IP address, while DNS lookup through the configured DNS server timed out. Preserve both successful and failed test evidence; do not represent the network as fully validated until DNS is resolved and retested.

The DNS failure screenshot is committed in this directory. Other screenshots are still pending upload.
