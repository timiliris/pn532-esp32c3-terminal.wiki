# Web app

The terminal serves a web app at `/` (English and French, from the browser language;
switch it at the bottom of Settings). It is a plain client of the
[API](API-Integration-Guide): anything it does, your app can do.

## Badge tab

- **Badge**: live type, UID and capacity of the badge on the reader.
- **Read**: dumps the badge. NTAG / Ultralight: pages + decoded NDEF records. MIFARE
  Classic: every sector the given key A opens (`FFFFFFFFFFFF` when empty).
- **Write a message (NDEF)**: one or more URL / text records, readable by any phone.
- **Raw write**: one Classic block (16 bytes) or NTAG page (4 bytes), as text or hex.
- **Erase**: clears the user area; NTAG badges go back to their factory state.

Each action waits up to 20 s for a badge; the banner shows progress and can cancel.

## History tab

The last 20 badges seen, with time (once the clock is synchronized over NTP).

## Settings tab

- **Terminal**: name, network name (`name.local`, applied after reboot), display language,
  display brightness, plus status (firmware, reader, display, network, signal).
- **Message on the display**: shows a text for a number of seconds.
- **Wi-Fi**: scan and save a network.
- **Paired devices**: revoke access, forget this browser.
- **Maintenance**: firmware update from a `.bin`, reboot, factory reset.
