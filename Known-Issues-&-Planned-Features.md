# Known Issues & Planned Features

## Known issues
  - Multi-host auth failures can be caused by stale or duplicate KWallet entries.                                                                                                                             
  - Token ID casing matters. VE_Monitor and VE_MONITOR become different key names.                                                                                                                            
  - If multiple keys exist for the same host/token with different casing or malformed names, ProxMon may load the wrong secret and return 401.
  - Fix by deleting old KWallet entries, standardizing on one exact token ID casing, and re-adding only the canonical key.                                                                                    
                                             
  Canonical key format:                                                                                                                                                                                       
  apiTokenSecret:<tokenId>@<lowercased-host>:<port>   

- **Legacy keyring key migration**: If configured in an older version, the API token secret may be stored under a slightly different keyring key. Newer versions auto-migrate legacy keys. If the widget shows "Missing Token Secret", re-enter the secret and click Update Keyring.

- AppArmor class=net denial was a kernel bug fixed in 6.19.0-9.9

```bash
sudo journalctl -k -b --no-pager | grep -i 'apparmor="DENIED".*profile="plasmashell"'
```

Workaround (complain mode — logs but does not block):

```bash
sudo aa-complain plasmashell
plasmashell --replace &
```

Revert with `sudo aa-enforce plasmashell`.

## Planned features

- [ ] Resource usage graphs
- [ ] Storage monitoring
- [ ] Backup status