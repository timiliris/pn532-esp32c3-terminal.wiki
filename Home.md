# PN532 ESP32-C3 Terminal

A passive NFC badge terminal (ESP32-C3 Super Mini + PN532 + OLED) that apps drive over the
local network through a REST + WebSocket API. *[Page en français](Accueil)*

## Pages

- [Hardware and wiring](Hardware-and-Wiring): parts, wiring, PN532 switches, power
- [Getting started](Getting-Started): flashing, Wi-Fi setup, pairing
- [Web app](Web-App): the app served by the terminal
- [API integration guide](API-Integration-Guide): pairing, jobs, events, error codes, examples
- [Supported badges](Supported-Badges): what can be read and written, protected areas
- [Configuration](Configuration): runtime settings and build flags
- [Updates and maintenance](Updates-and-Maintenance): OTA, factory reset, releases
- [Troubleshooting](Troubleshooting): reader not found, weak RF link, Wi-Fi issues
- [Development](Development): code layout, architecture, tests, contributing

The full API specification is [`docs/openapi.yaml`](https://github.com/timiliris/pn532-esp32c3-terminal/blob/main/docs/openapi.yaml).
