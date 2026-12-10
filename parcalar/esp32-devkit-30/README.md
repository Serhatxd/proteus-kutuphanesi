# ESP32 DevKit (30 pin)

Proteus 8 için **ESP32-WROOM-32 DevKit (30 pin)** şema sembolü.
Pin adları kart üzerindeki yazılarla aynıdır (D2, D4, D5, D18 …).

![ESP32-DEVKIT-30 sembolü](sembol.jpg)

> Sadece şema çizimi içindir: simülasyon modeli ve PCB kılıfı yoktur.

## Kurulum

1. `ESP32.LIB` dosyasını indirin: [doğrudan indir](https://github.com/Serhatxd/proteus-kutuphanesi/releases/latest/download/ESP32.LIB)
2. Proteus'u kapatın, dosyayı `...\Proteus 8 Professional\DATA\LIBRARY\` klasörüne kopyalayın.
3. Proteus'u açın, **P** tuşuna basın, **ESP32-DEVKIT** yazın, **ESP32-DEVKIT-30** parçasını seçin.

## Pinler

Sol sıra 1–15, sağ sıra 16–30 (kartın üstten görünüşü).

| Pin | Ad | | Pin | Ad |
|---|---|---|---|---|
| 1 | EN | | 30 | D23 |
| 2 | VP | | 29 | D22 |
| 3 | VN | | 28 | TX0 |
| 4 | D34 | | 27 | RX0 |
| 5 | D35 | | 26 | D21 |
| 6 | D32 | | 25 | D19 |
| 7 | D33 | | 24 | D18 |
| 8 | D25 | | 23 | D5 |
| 9 | D26 | | 22 | D17/TX2 |
| 10 | D27 | | 21 | D16/RX2 |
| 11 | D14 | | 20 | D4 |
| 12 | D12 | | 19 | D2 |
| 13 | D13 | | 18 | D15 |
| 14 | GND | | 17 | GND |
| 15 | VIN | | 16 | 3V3 |

---

**English:** Proteus 8 schematic symbol for the ESP32-WROOM-32 DevKit (30-pin) with board-style pin names.
Download `ESP32.LIB`, copy it into `...\Proteus 8 Professional\DATA\LIBRARY\`, restart Proteus,
press **P** and search **ESP32-DEVKIT**. Schematic only (no simulation model, no PCB footprint).

## Lisans

Serbest kullanım (public domain) — bkz. [LICENSE](../../LICENSE).
