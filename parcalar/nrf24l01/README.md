# NRF24L01 modül (8 pin)

Proteus 8 için **nRF24L01 2.4 GHz kablosuz modül (8 pin)** şema sembolü ve PCB kılıfı.

![NRF24L01-MODULE sembolü](sembol.jpg)

> PCB kılıfı vardır, simülasyon modeli yoktur.

## Kurulum

> Tüm parçaları tek dosyada indirmek için: [proteus-kutuphanesi.zip](https://github.com/Serhatxd/proteus-kutuphanesi/releases/latest/download/proteus-kutuphanesi.zip)

1. İki dosyayı da indirin:
   - Sembol: [NRF24L01.LIB](https://github.com/Serhatxd/proteus-kutuphanesi/releases/latest/download/NRF24L01.LIB)
   - PCB kılıfı: [NRF24L01-PKG.LIB](https://github.com/Serhatxd/proteus-kutuphanesi/releases/latest/download/NRF24L01-PKG.LIB)
2. Proteus'u kapatın, iki dosyayı da `...\Proteus 8 Professional\DATA\LIBRARY\` klasörüne kopyalayın.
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

## PCB kılıfı (`NRF24L01-MODULE`)

- 2 × 4 delikli ped, aralık **2,54 mm** (100 th), delik çapı yaklaşık **1,0 mm**
- Ped numaraları modüldeki pin numaralarıyla aynıdır: 1-2, 3-4, 5-6, 7-8 yan yana
  (GND–VCC, CE–CSN, SCK–MOSI, MISO–IRQ)
- Baskı (silkscreen) dış hattı **15,2 × 29,2 mm**; konnektör kartın bir ucunda

> Modülü sipariş etmeden önce elinizdeki kartın ölçülerini kontrol edin.

---

**English:** Proteus 8 schematic symbol for the nRF24L01 2.4 GHz wireless module (8-pin).
Download `NRF24L01.LIB`, copy it into `...\Proteus 8 Professional\DATA\LIBRARY\`, restart Proteus,
press **P** and search **NRF24L01**. VCC is 3.3 V. Also copy `NRF24L01-PKG.LIB` for the PCB footprint
(2×4, 2.54 mm, pad numbers match the module pins). No simulation model.

## Lisans

Serbest kullanım (public domain) — bkz. [LICENSE](../../LICENSE).
