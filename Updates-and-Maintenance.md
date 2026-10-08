# Updates and maintenance

## Firmware update over Wi-Fi

Each [release](https://github.com/timiliris/pn532-esp32c3-terminal/releases) ships:

| File | Use |
|------|-----|
| `firmware-c3.bin` / `firmware-c3-sh1106.bin` | over-the-air update |
| `factory-c3.bin` / `factory-c3-sh1106.bin` | first flash of a blank board, offset `0x0` |

Update from **Settings > Maintenance**, or:

```bash
curl -H "Authorization: Bearer $TOKEN" -F firmware=@firmware-c3.bin http://rfid.local/api/v1/update
```

The display shows "Updating..."; the terminal reboots on success. Settings and paired
devices are kept. A failed upload leaves the current firmware running.

## Factory reset

Erases Wi-Fi, paired devices, settings and the setup-network password (a new one is
generated):

- hold the **BOOT** button 5 s (the display counts down; release to cancel), or
- `POST /api/v1/factory-reset`, or **Settings > Maintenance > Factory reset**.

## Versions

The firmware version comes from the git tag (`git describe`), shown in `GET /info`, the
web app and at boot. Releases are built by GitHub Actions when a `v*` tag is pushed.
