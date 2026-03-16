# Known Issues & Planned Features

## Known issues

- **Legacy keyring key migration**: If configured in an older version, the API token secret may be stored under a slightly different keyring key. Newer versions auto-migrate legacy keys. If the widget shows "Missing Token Secret", re-enter the secret and click Update Keyring.

- **Fedora/openSUSE install banner**: The completion banner on first install may be hidden above the prompt due to package manager output. The install completes successfully — run `systemctl --user status proxmox-plasmoid-rebuild.path` to confirm, or re-run with `--no-deps`.

- **Graceful node failure handling in single-host mode**: When a node in a Proxmox cluster goes offline, the single-host error handling does not recover gracefully. A logic refactor is required to mirror the partial failure behaviour already implemented in multi-host mode, where data from online nodes continues to display while unreachable nodes are skipped.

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
- [ ] KDE Plasma 5 compatible version