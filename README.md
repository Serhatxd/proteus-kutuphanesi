# Proteus Parça Kütüphanesi

Proteus 8 için hazır parça sembolleri ve PCB kılıfları. Kütüphane dosyalarını indirip Proteus'a
kurduktan sonra parçayı **P** (Pick Devices) ile arayıp kendi projenize ekleyebilirsiniz.

| Parça | Proteus'ta arama | Klasör |
|---|---|---|
| ESP32-WROOM-32 DevKit (30 pin) | `ESP32-DEVKIT` | [parcalar/esp32-devkit-30](parcalar/esp32-devkit-30/) |
| NRF24L01 2.4 GHz modül (8 pin) | `NRF24L01` | [parcalar/nrf24l01](parcalar/nrf24l01/) |

## Kurulum

1. **İndirin:** Tüm parçalar tek dosyada:
   **[proteus-kutuphanesi.zip](https://github.com/Serhatxd/proteus-kutuphanesi/releases/latest/download/proteus-kutuphanesi.zip)**
   (Yalnız bir parça istiyorsanız parçanın klasöründeki linklerden iki `.LIB` dosyasını ayrı ayrı indirebilirsiniz.)
2. Proteus'u kapatın, ZIP'i bir klasöre çıkarın.
3. İçindeki tüm `.LIB` dosyalarını Proteus'un kütüphane klasörüne kopyalayın (yönetici izni isteyebilir):
   - Genelde: `C:\Program Files (x86)\Labcenter Electronics\Proteus 8 Professional\DATA\LIBRARY\`
   - Bazı kurulumlarda: `C:\ProgramData\Labcenter Electronics\Proteus 8 Professional\LIBRARY\`
4. Proteus'u açın, şemada **P** tuşuna basın, parçanın adını yazın (örn. `ESP32-DEVKIT`), **OK**.

> Proteus 8.17 ile hazırlandı. Proteus 8 sürümlerinde çalışması beklenir; Proteus 7'de açılmaz.
> Parçalarda PCB kılıfı vardır, simülasyon modeli yoktur. Kartları sipariş etmeden önce
> elinizdeki modülün ölçülerini kontrol edin (klon kartlarda farklılık olabilir).

## English

Free schematic symbols with PCB footprints for **Proteus 8** that are missing from the built-in
libraries: **ESP32 DevKit (30-pin)** and **NRF24L01** module. Download
[proteus-kutuphanesi.zip](https://github.com/Serhatxd/proteus-kutuphanesi/releases/latest/download/proteus-kutuphanesi.zip)
(all parts), extract it and copy all `.LIB` files into
`...\Proteus 8 Professional\DATA\LIBRARY\`, restart Proteus, press **P** (Pick Devices) and search
`ESP32-DEVKIT` or `NRF24L01`.

## Lisans

Serbest kullanım (public domain) — bkz. [LICENSE](LICENSE).
