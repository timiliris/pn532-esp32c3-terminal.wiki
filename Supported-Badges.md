# Supported badges

All badges are 13.56 MHz ISO 14443A. 125 kHz badges (EM4100, HID Prox) are not readable
by a PN532.

| Badge | Detected as | Read | Write | Erase |
|-------|-------------|------|-------|-------|
| NTAG213 / 215 / 216 | `type2` | all pages + NDEF | NDEF, pages 4..last user page | yes |
| MIFARE Ultralight | `type2` | all pages + NDEF | NDEF, pages 4-15 | yes |
| MIFARE Classic 1K / 4K / Mini | `mifare_classic` | sectors opened by key A | data blocks | data blocks |
| DESFire, bank cards, phones (ISO 14443-4) | `unsupported` | UID only | no | no |

## Protected areas (never written)

- **MIFARE Classic block 0**: manufacturer block holding the UID.
- **Sector trailers** (last block of each sector): keys and access bits. A wrong write can
  lock a sector forever.
- **Type 2 pages 0-3** (UID, lock bits, capability container) and the configuration pages
  after the user area.

Write and erase keep the factory Lock Control TLV of NTAG badges, so an erased badge is
identical to a new one.

## Out of scope

The firmware does not clone UIDs, write "magic" cards, or try to recover unknown keys.
