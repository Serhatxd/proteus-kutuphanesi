# ESP32 DevKit (30 pin)

Proteus 8 için **ESP32-WROOM-32 DevKit (30 pin)** şema sembolü ve PCB kılıfı.
Pin adları kart üzerindeki yazılarla aynıdır (D2, D4, D5, D18 …).

![ESP32-DEVKIT-30 sembolü](sembol.jpg)

> PCB kılıfı vardır, simülasyon modeli yoktur.

## Kurulum

> Tüm parçaları tek dosyada indirmek için: [proteus-kutuphanesi.zip](https://github.com/Serhatxd/proteus-kutuphanesi/releases/latest/download/proteus-kutuphanesi.zip)

1. İki dosyayı da indirin:
   - Sembol: [ESP32.LIB](https://github.com/Serhatxd/proteus-kutuphanesi/releases/latest/download/ESP32.LIB)
   - PCB kılıfı: [ESP32-PKG.LIB](https://github.com/Serhatxd/proteus-kutuphanesi/releases/latest/download/ESP32-PKG.LIB)
2. Proteus'u kapatın, iki dosyayı da `...\Proteus 8 Professional\DATA\LIBRARY\` klasörüne kopyalayın.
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

## PCB kılıfı (`ESP32-DEVKIT-30`)

- 2 × 15 delikli ped, pin aralığı **2,54 mm** (100 th), iki sıra arası **25,4 mm** (1000 th)
- Delik çapı yaklaşık **1,0 mm**, ped çapı yaklaşık **2,3 mm**
- Baskı (silkscreen) dış hattı **27,9 × 50,8 mm**; ped 1 (EN) sol üst köşede, anten tarafında
- Ped numaraları sembol pinleriyle birebir aynıdır (ped 1 = EN … ped 30 = D23)

> Bazı klon kartlarda sıra aralığı farklıdır (örn. 22,86 mm). Kartı sipariş etmeden önce
> elinizdeki modülü ölçün.

---

**English:** Proteus 8 schematic symbol for the ESP32-WROOM-32 DevKit (30-pin) with board-style pin names.
Download `ESP32.LIB`, copy it into `...\Proteus 8 Professional\DATA\LIBRARY\`, restart Proteus,
press **P** and search **ESP32-DEVKIT**. Also copy `ESP32-PKG.LIB` for the PCB footprint
(2×15, 2.54 mm pitch, 25.4 mm row spacing, 1.0 mm drill). No simulation model. Measure your board first:
some clones use a different row spacing.

## Lisans

Serbest kullanım (public domain) — bkz. [LICENSE](../../LICENSE).
