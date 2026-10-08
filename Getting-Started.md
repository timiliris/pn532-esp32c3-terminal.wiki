# Getting started

## 1. Flash the firmware

**From a release (no toolchain).** Download `factory-c3.bin` (or `factory-c3-sh1106.bin`
for SH1106 displays) from the [releases](https://github.com/timiliris/pn532-esp32c3-terminal/releases)
and flash it at offset `0x0`:

- in the browser with [ESP Web Flasher](https://espressif.github.io/esptool-js/) (Chrome / Edge), or
- `esptool --chip esp32c3 write-flash 0x0 factory-c3.bin`

If the board is not detected, hold BOOT while plugging USB in.

**From source.** With [PlatformIO](https://platformio.org/):

```bash
git clone https://github.com/timiliris/pn532-esp32c3-terminal
cd pn532-esp32c3-terminal
pio run -e c3 -t upload && pio device monitor
```

## 2. Connect it to Wi-Fi

On first start there is no saved network, so the terminal opens a **setup network**. The
display shows its name (`RFID-XXXX`) and a password generated for this device (also
printed on the serial console).

1. Join that network and open `http://192.168.4.1`.
2. Click **Show a code on the terminal**, type the 6-digit code from the display and
   **Pair**.
3. Go to **Settings > Wi-Fi**, scan, pick your network, **Save and reboot**.

The terminal joins your network and shows its IP on the display. It is also reachable at
`http://rfid.local` (change the name in Settings).

## 3. Pair your devices

Each browser or app pairs once with a code shown on the display. Paired devices are
listed (and revocable) in **Settings > Paired devices**. Pairing again from the setup
network is not needed: the browser you paired with keeps its token.

## 4. Use it

Open the web app, click **Read the badge** and place a badge on the terminal. See
[Web app](Web-App) and, to integrate it into your own software, the
[API integration guide](API-Integration-Guide).
