# Proteus Parça Kütüphanesi

Proteus 8 için hazır parça sembolleri ve PCB kılıfları. Kütüphane dosyalarını indirip Proteus'a
kurduktan sonra parçayı **P** (Pick Devices) ile arayıp kendi projenize ekleyebilirsiniz.

| Parça | Proteus'ta arama | İndir | Ayrıntı |
|---|---|---|---|
| ESP32-WROOM-32 DevKit (30 pin) | `ESP32-DEVKIT` | [esp32-devkit-30.zip](https://github.com/Serhatxd/proteus-kutuphanesi/releases/latest/download/esp32-devkit-30.zip) | [sayfa](parcalar/esp32-devkit-30/) |
| NRF24L01 2.4 GHz modül (8 pin) | `NRF24L01` | [nrf24l01.zip](https://github.com/Serhatxd/proteus-kutuphanesi/releases/latest/download/nrf24l01.zip) | [sayfa](parcalar/nrf24l01/) |
| **Hepsi** | | [proteus-kutuphanesi.zip](https://github.com/Serhatxd/proteus-kutuphanesi/releases/latest/download/proteus-kutuphanesi.zip) | |

## Kurulum

1. **İndirin:** Yukarıdaki tablodan istediğiniz parçanın ZIP'ini ya da hepsini birden indirin.
   Her parçanın ZIP'inde iki dosya vardır: sembol (`.LIB`) ve PCB kılıfı (`-PKG.LIB`).
2. Proteus'u kapatın, ZIP'i bir klasöre çıkarın.
3. İçindeki `.LIB` dosyalarının hepsini Proteus'un kütüphane klasörüne kopyalayın (yönetici izni isteyebilir):
   - Genelde: `C:\Program Files (x86)\Labcenter Electronics\Proteus 8 Professional\DATA\LIBRARY\`
   - Bazı kurulumlarda: `C:\ProgramData\Labcenter Electronics\Proteus 8 Professional\LIBRARY\`
4. Proteus'u açın, şemada **P** tuşuna basın, parçanın adını yazın (örn. `ESP32-DEVKIT`), **OK**.

> Proteus 8.17 ile hazırlandı. Proteus 8 sürümlerinde çalışması beklenir; Proteus 7'de açılmaz.
> Parçalarda PCB kılıfı vardır, simülasyon modeli yoktur. Kartları sipariş etmeden önce
> elinizdeki modülün ölçülerini kontrol edin (klon kartlarda farklılık olabilir).

## English

Free schematic symbols with PCB footprints for **Proteus 8** that are missing from the built-in
libraries: **ESP32 DevKit (30-pin)** and **NRF24L01** module. Download a part's ZIP from the table
above (or `proteus-kutuphanesi.zip` for all parts), extract it and copy all `.LIB` files into
`...\Proteus 8 Professional\DATA\LIBRARY\`, restart Proteus, press **P** (Pick Devices) and search
`ESP32-DEVKIT` or `NRF24L01`.

## Lisans

Serbest kullanım (public domain) — bkz. [LICENSE](LICENSE).
