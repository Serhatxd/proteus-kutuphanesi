# Proteus Parça Kütüphanesi

Proteus 8 için hazır parça sembolleri ve PCB kılıfları. Kütüphane dosyalarını indirip Proteus'a
kurduktan sonra parçayı **P** (Pick Devices) ile arayıp kendi projenize ekleyebilirsiniz.

| Parça | Proteus'ta arama | Klasör |
|---|---|---|
| ESP32-WROOM-32 DevKit (30 pin) | `ESP32-DEVKIT` | [parcalar/esp32-devkit-30](parcalar/esp32-devkit-30/) |
| NRF24L01 2.4 GHz modül (8 pin) | `NRF24L01` | [parcalar/nrf24l01](parcalar/nrf24l01/) |

## Kurulum

1. **İndirin:** Sağ taraftaki **Releases** bölümünden en son sürümü açın ve parçanın iki `.LIB`
   dosyasını indirin (sembol + kılıf, örn. `ESP32.LIB` ve `ESP32-PKG.LIB`). Doğrudan link: [son sürüm](https://github.com/Serhatxd/proteus-kutuphanesi/releases/latest)
2. Proteus'u kapatın.
3. İki `.LIB` dosyasını da Proteus'un kütüphane klasörüne kopyalayın (yönetici izni isteyebilir):
   - Genelde: `C:\Program Files (x86)\Labcenter Electronics\Proteus 8 Professional\DATA\LIBRARY\`
   - Bazı kurulumlarda: `C:\ProgramData\Labcenter Electronics\Proteus 8 Professional\LIBRARY\`
4. Proteus'u açın, şemada **P** tuşuna basın, parçanın adını yazın (örn. `ESP32-DEVKIT`), **OK**.

> Proteus 8.17 ile hazırlandı. Proteus 8 sürümlerinde çalışması beklenir; Proteus 7'de açılmaz.
> Parçalarda PCB kılıfı vardır, simülasyon modeli yoktur. Kartları sipariş etmeden önce
> elinizdeki modülün ölçülerini kontrol edin (klon kartlarda farklılık olabilir).

## English

Free schematic symbols with PCB footprints for **Proteus 8** that are missing from the built-in
libraries: **ESP32 DevKit (30-pin)** and **NRF24L01** module. Download both `.LIB` files of a part
(symbol + `-PKG` footprint) from the
[latest release](https://github.com/Serhatxd/proteus-kutuphanesi/releases/latest), copy them into
`...\Proteus 8 Professional\DATA\LIBRARY\`, restart Proteus, press **P** (Pick Devices) and search
`ESP32-DEVKIT` or `NRF24L01`.

## Lisans

Serbest kullanım (public domain) — bkz. [LICENSE](LICENSE).
