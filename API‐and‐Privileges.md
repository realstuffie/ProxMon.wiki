# API & Privileges

## Token setup

ProxMon uses Proxmox API tokens for authentication. Format: `user@realm!tokenname`

Example: `root@pam!plasma-monitor`

## Privilege separation

If a token is created with privilege separation enabled (`-privsep 1`), it does not automatically inherit the user's ACLs. Effective permissions are the intersection of user and token permissions.
```bash
# Create token with separated privileges
pveum user token add joe@pve monitoring -privsep 1

# Grant read-only role to token
pveum acl modify /vms -token 'joe@pve!monitoring' -role PVEAuditor
```

## Recommended pattern

- **Monitoring token**: `Sys.Audit` + `VM.Audit` (read-only)
- **Actions token**: `VM.PowerMgmt` at minimum scope needed

Proxmox built-in roles: `PVEAuditor` (read-only), `PVEVMUser` (includes `VM.PowerMgmt`).