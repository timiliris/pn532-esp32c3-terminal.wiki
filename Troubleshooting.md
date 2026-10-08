# Troubleshooting

The serial console (`pio device monitor`, 115200 baud) logs the reader status, the IP,
badges and jobs.

## "NFC reader missing" on the display

- Check the PN532 switches: **1 ON, 2 OFF** for I2C.
- **Unplug the power** after changing them: the mode is only read at power-on.
- Check SDA/SCL are not swapped and that the wires sit on the 4-pin
  `GND VCC SDA SCL` header, not on the 8-pin SPI header.
- The firmware retries every 3 seconds and recovers a stuck bus by itself.

## Nothing on the display

- Check its address (`OLED_ADDR`, usually `0x3C`) and the boot log ("No display found").
- 1.3" displays usually need the `c3-sh1106` build.

## A badge flickers between present and removed, or reads fail

The RF link is weak: the badge is on the edge of the PN532 antenna, or too small. Center
it on the antenna. Reads and writes are retried automatically, but a badge kept on the
edge can still fail with `card_removed`. Powering the PN532 from 5 V helps (see
[Hardware](Hardware-and-Wiring#power)).

## The API is slow or times out

Check the signal in **Settings** (`rssi`). Below about -85 dBm requests start timing out:
move the terminal or keep wires and metal away from the ESP32-C3 antenna. Many C3 Super
Mini boards are unstable at full TX power, so the firmware limits it to 8.5 dBm.

## `409 busy`

A job is still waiting for a badge. Present one, wait 20 s, or `DELETE /jobs/{id}`.

## Lost access (no paired device left)

Factory reset with the BOOT button, then go through [Getting started](Getting-Started).
