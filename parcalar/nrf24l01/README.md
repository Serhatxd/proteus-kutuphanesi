# NRF24L01 Modül

Proteus 8 için **nRF24L01 2.4 GHz kablosuz modül (8 pin)** şema sembolü.

![NRF24L01-MODULE sembolü](sembol.jpg)

> Sadece şema çizimi içindir: simülasyon modeli ve PCB kılıfı yoktur.

## Kurulum

1. `NRF24L01.LIB` dosyasını indirin ([son sürüm](https://github.com/Serhatxd/proteus-kutuphanesi/releases/latest)).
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

## Lisans

Serbest kullanım (public domain) — bkz. [LICENSE](../../LICENSE).
