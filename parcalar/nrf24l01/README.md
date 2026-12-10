# NRF24L01 modül (8 pin)

Proteus 8 için **nRF24L01 2.4 GHz kablosuz modül (8 pin)** şema sembolü.

![NRF24L01-MODULE sembolü](sembol.jpg)

> Sadece şema çizimi içindir: simülasyon modeli ve PCB kılıfı yoktur.

## Kurulum

1. `NRF24L01.LIB` dosyasını indirin: [doğrudan indir](https://github.com/Serhatxd/proteus-kutuphanesi/releases/latest/download/NRF24L01.LIB)
2. Proteus'u kapatın, dosyayı `...\Proteus 8 Professional\DATA\LIBRARY\` klasörüne kopyalayın.
3. Proteus'u açın, **P** tuşuna basın, **NRF24L01** yazın, **NRF24L01-MODULE** parçasını seçin.

## Pinler

| Pin | Ad | Açıklama |
|---|---|---|
| 1 | GND | Toprak |
| 2 | VCC | Besleme — **3.3 V** (5 V verilmez) |
| 3 | CE | Chip Enable |
| 4 | CSN | SPI Chip Select |
| 5 | SCK | SPI saat |
| 6 | MOSI | SPI veri girişi |
| 7 | MISO | SPI veri çıkışı |
| 8 | IRQ | Kesme çıkışı (isteğe bağlı) |

---

**English:** Proteus 8 schematic symbol for the nRF24L01 2.4 GHz wireless module (8-pin).
Download `NRF24L01.LIB`, copy it into `...\Proteus 8 Professional\DATA\LIBRARY\`, restart Proteus,
press **P** and search **NRF24L01**. VCC is 3.3 V. Schematic only (no simulation model, no PCB footprint).

## Lisans

Serbest kullanım (public domain) — bkz. [LICENSE](../../LICENSE).
