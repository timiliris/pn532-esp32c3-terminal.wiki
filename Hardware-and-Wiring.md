# Hardware and wiring

## Parts

| Part | Notes |
|------|-------|
| ESP32-C3 Super Mini | other ESP32-C3 boards work, adjust the pins |
| PN532 NFC module (red "V3" board) | 13.56 MHz, ISO 14443A |
| 0.96" OLED, SSD1306, I2C, 128x64 | 1.3" SH1106 displays: build `c3-sh1106` |
| Dupont wires | 4 shared bus wires + 1 IRQ wire |

## Wiring

The PN532 and the display share one I2C bus (addresses `0x24` and `0x3C`).

| ESP32-C3 | PN532 (4-pin header) | OLED |
|----------|----------------------|------|
| 3V3      | VCC                  | VCC  |
| GND      | GND                  | GND  |
| GPIO 2   | SDA                  | SDA  |
| GPIO 1   | SCL                  | SCL  |
| GPIO 3   | IRQ (8-pin header)   |      |

```
            ESP32-C3 Super Mini
          3V3 ─────┬───────────── VCC  PN532
                   └───────────── VCC  OLED
          GND ─────┬───────────── GND  PN532
                   └───────────── GND  OLED
       GPIO 2 ─────┬───────────── SDA  PN532
                   └───────────── SDA  OLED
       GPIO 1 ─────┬───────────── SCL  PN532
                   └───────────── SCL  OLED
       GPIO 3 ─────────────────── IRQ  PN532 (8-pin header)
```

Join the shared wires with a small breadboard, a Y-splice or lever connectors.

## PN532 mode switches

| Mode | Switch 1 | Switch 2 |
|------|----------|----------|
| HSU (serial) | OFF | OFF |
| **I2C** | **ON** | **OFF** |
| SPI | OFF | ON |

The PN532 reads the switches **only at power-on**. After changing them, unplug the USB
cable for a few seconds; a reset or a re-flash is not enough.

## Power

- Power both modules from **3V3**. Their boards carry I2C pull-up resistors to their own
  VCC; at 5 V they would pull SDA/SCL to 5 V, above what the ESP32-C3 GPIOs accept.
- Running the PN532 from 5 V gives slightly more RF range. Only do it after checking with a
  multimeter that SDA and SCL idle at 3.3 V.

## Optional pins

- **IRQ** lets the PN532 signal a badge without any bus traffic. Without it, build with
  `-DPIN_PN532_IRQ=-1`: the reader is polled every 25 ms.
- **BOOT button** (GPIO 9 on the Super Mini): hold 5 s for a factory reset.

## Antennas

Keep the ESP32-C3 ceramic antenna (the end of the board opposite USB) clear of wires,
metal and the PN532 antenna. A weak Wi-Fi signal (below -85 dBm) makes the API slow.
