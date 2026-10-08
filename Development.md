# Development

```bash
pio test -e native     # NDEF codec unit tests, on the host
pio run -e c3          # firmware (also c3-sh1106)
pio run -e c3 -t upload && pio device monitor
```

CI runs both on every push; tags `v*` publish a release with the binaries.

## Code layout

| File | Role |
|------|------|
| `src/main.cpp` | setup, Wi-Fi, mDNS, main loop, BOOT button |
| `src/pn532.*` | minimal PN532 I2C driver, asynchronous listening through IRQ |
| `src/nfc.*` | presence detection, identification, jobs, retries |
| `src/ndef.*` | NDEF encoder / decoder, plain C++ (unit tested) |
| `src/api.*` | REST + WebSocket API, pairing, tokens, OTA |
| `src/ui.*` | OLED screens (U8g2) |
| `src/state.*` | shared state and its lock, JSON helpers |
| `src/i18n.*` | display and job texts in English and French |
| `src/web_app.h` | the built-in web app |

## Architecture

- **One owner for the I2C bus.** The main loop is the only code talking to the PN532 and
  the display. Web handlers run in the network task: they validate requests, queue a job
  and read the shared state under a `Lock`.
- **Detection.** The PN532 runs `InListPassiveTarget` with unlimited retries; the IRQ line
  falls when a badge answers, so waiting costs no bus traffic. While a badge stays in
  place the field is cycled and the badge re-detected every 250 ms; no answer within
  500 ms means it left.
- **Jobs** run synchronously in the loop right after a detection, with the badge selected.
  RF errors trigger a field cycle, a reselect (and a re-authentication on Classic), up to
  3 attempts.
- **Events** are pushed to WebSocket clients from the loop; job results are fetched with
  `GET /jobs/{id}` to keep events small.

## Adding a language

Add a column to the tables in `src/i18n.cpp`, accept the code in `PUT /config`
(`src/api.cpp`), and add the dictionary to `I18N` in `src/web_app.h`.

## Contributing

See [CONTRIBUTING.md](https://github.com/timiliris/pn532-esp32c3-terminal/blob/main/CONTRIBUTING.md).
Protection of block 0, sector trailers and system pages stays in place; UID cloning and
key recovery are out of scope.
