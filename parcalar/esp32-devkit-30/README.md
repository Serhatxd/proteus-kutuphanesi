# Proteus ESP32 DevKit Kütüphanesi

Proteus 8 için **ESP32-WROOM-32 DevKit (30 pin)** şema sembolü.
Pin adları kart üzerindeki yazılarla aynıdır (D2, D4, D5, D18 …).

![ESP32-DEVKIT-30 sembolü](sembol.jpg)

> Sadece şema çizimi içindir. Proteus'ta klasik ESP32 için simülasyon modeli olmadığından
> bu parçaya kod yüklenip simüle edilemez. PCB kılıfı (footprint) yoktur.

## Kurulum

1. Proteus'u kapatın.
2. `ESP32.LIB` dosyasını Proteus'un kütüphane klasörüne kopyalayın:
   `C:\Program Files (x86)\Labcenter Electronics\Proteus 8 Professional\DATA\LIBRARY\`
   (Yönetici izni isteyebilir.)
3. Proteus'u açın, şemada **P** tuşuna basın, **ESP32-DEVKIT** yazın.
4. **ESP32-DEVKIT-30** parçasını seçip **OK** deyin.

## Pinler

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

Sol sıra 1–15, sağ sıra 16–30 (kartın üstten görünüşü).

---

### English

Proteus 8 schematic symbol for the **ESP32-WROOM-32 DevKit (30-pin)**, with board-style pin names (D2, D4, D5 …).
Schematic only: no simulation model, no PCB footprint.

**Install:** close Proteus, copy `ESP32.LIB` into `...\Proteus 8 Professional\DATA\LIBRARY\`, reopen Proteus,
press **P** and search **ESP32-DEVKIT**.

## Lisans

Serbest kullanım (public domain) — bkz. [LICENSE](../../LICENSE).
