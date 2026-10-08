# PN532 ESP32-C3 Terminal (français)

Borne NFC passive (ESP32-C3 Super Mini + PN532 + écran OLED) pilotée depuis le réseau local
par une API REST + WebSocket. Le wiki détaillé est en anglais ; l'essentiel en français :

## Câblage

| ESP32-C3 | PN532 (connecteur 4 broches) | OLED |
|----------|------------------------------|------|
| 3V3 | VCC | VCC |
| GND | GND | GND |
| GPIO 2 | SDA | SDA |
| GPIO 1 | SCL | SCL |
| GPIO 3 | IRQ (connecteur 8 broches) | |

PN532 en mode I2C : interrupteur 1 sur ON, 2 sur OFF, **puis couper l'alimentation**.

## Démarrage

1. Flasher `factory-c3.bin` (release) à l'adresse `0x0`, ou `pio run -e c3 -t upload`.
2. L'écran affiche un réseau `RFID-XXXX` et son mot de passe : s'y connecter, ouvrir
   `http://192.168.4.1`.
3. « Afficher un code sur la borne », saisir le code de l'écran, puis Réglages > Wi-Fi.
4. Ensuite : `http://rfid.local`. Langue de l'écran : Réglages > Borne.

## Intégrer la borne dans une app

Voir le [guide d'intégration de l'API](API-Integration-Guide) (en anglais) : appairage
par code, création d'opérations (`/read`, `/write/ndef`, `/write/raw`, `/erase`),
événements WebSocket, codes de résultat.

## Problèmes fréquents

- **« Lecteur RFID absent »** : interrupteurs en I2C et alimentation coupée puis remise.
- **Badge qui « clignote »** (posé / retiré) : le centrer sur l'antenne.
- **Wi-Fi lent** : regarder le RSSI dans Réglages ; garder l'antenne de l'ESP32-C3 dégagée.
