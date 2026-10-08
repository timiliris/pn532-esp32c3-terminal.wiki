# Configuration

## Runtime settings (Settings tab or `PUT /api/v1/config`)

| Setting | Default | Notes |
|---------|---------|-------|
| `name` | `RFID Terminal` | shown on the display and in mDNS |
| `hostname` | `rfid` | `<hostname>.local`, applied after reboot |
| `lang` | `en` | display and job messages: `en` or `fr` |
| `contrast` | `160` | display brightness, 0-255 |

Wi-Fi credentials, paired devices and the setup-network password are stored in NVS and
erased by a factory reset.

## Build flags

Defaults live in [`src/config.h`](https://github.com/timiliris/pn532-esp32c3-terminal/blob/main/src/config.h);
override them in `platformio.ini`:

```ini
[env:my-terminal]
extends = esp32
build_flags =
  ${esp32.build_flags}
  -DPIN_PN532_IRQ=-1
  -DDEFAULT_LANG=\"fr\"
  -DTZ_INFO=\"CET-1CEST,M3.5.0,M10.5.0/3\"
```

| Flag | Default | |
|------|---------|--|
| `PIN_I2C_SDA` / `PIN_I2C_SCL` | 2 / 1 | shared I2C bus |
| `PIN_PN532_IRQ` | 3 | `-1` to poll instead |
| `PIN_BOOT_BUTTON` | 9 | factory reset button |
| `I2C_FREQ` | 400000 | bus speed |
| `OLED_ADDR` | 0x3C | display address |
| `DISPLAY_SH1106` | unset | define for SH1106 displays |
| `DEFAULT_NAME`, `DEFAULT_HOSTNAME`, `DEFAULT_LANG` | | first-boot values |
| `TZ_INFO` | `UTC0` | POSIX time zone, for history timestamps |
