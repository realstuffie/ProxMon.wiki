# Known Issues & Planned Features

- **Legacy keyring keys**: If you configured the widget in an older version, the API token secret may be stored under a slightly different keyring key, for example because of host casing or whitespace. Legacy keys are no longer migrated automatically. If the widget shows "Missing Token Secret", open KWallet, remove any ProxMon entries, re-enter the secret in the settings and click Update Keyring.

- AppArmor class=net denial was a kernel bug fixed in 6.19.0-9.9

```bash
sudo journalctl -k -b --no-pager | grep -i 'apparmor="DENIED".*profile="plasmashell"'
```

Workaround (complain mode, which logs but does not block):

```bash
sudo aa-complain plasmashell
plasmashell --replace &
```

Revert with `sudo aa-enforce plasmashell`.

## Planned features

Nothing is planned right now. Resource usage graphs, storage monitoring and PBS backup status have all shipped. Ideas and requests are welcome as issues.