# Security Considerations and Limitations

## Identity and credentials
- Use fictional test accounts and synthetic organisational data.
- Use unique lab-only administrator credentials.
- Never commit passwords, DSRM credentials, recovery codes, API tokens, or private keys.
- Separate administrative and ordinary test identities where practical.

## Network exposure
- Current VirtualBox adapter: NAT.
- Do not expose AD DS, DNS, LDAP, or directory services to public networks.
- Plan and document any second adapter or client VM before connecting it.
- Validate DNS and addressing before domain-controller promotion.

## Resource and storage constraints
The host is resource-constrained. A dynamically allocated virtual disk can still consume physical storage as it grows. Monitor free disk space and avoid extra VMs/services until capacity is adequate.

## Licensing and evaluation
Windows Server is an Evaluation edition; follow Microsoft's applicable terms and expiry conditions. Entra capabilities depend on tenant configuration and licensing. Do not bypass licensing or claim unavailable features were tested.

## Evidence and privacy
Screenshots may reveal network topology, IP/MAC addresses, tenant identifiers, usernames, or personal details. Keep originals private and sanitise copies before public release. Never upload secrets.

## Honest claims
- Distinguish intended architecture from deployed architecture.
- Distinguish configuration from successful validation.
- Do not claim a control is effective without testing it.
- Document limitations, failures, and remediation.
- This educational lab does not establish production operational experience.
