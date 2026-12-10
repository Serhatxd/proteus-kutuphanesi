# Proteus Parça Kütüphanesi

Proteus 8 için hazır parça sembolleri. Kütüphane dosyasını indirip Proteus'a kurduktan sonra
parçayı **P** (Pick Devices) ile arayıp kendi projenize ekleyebilirsiniz.

| Parça | Proteus'ta arama | Klasör |
|---|---|---|
| ESP32-WROOM-32 DevKit (30 pin) | `ESP32-DEVKIT` | [parcalar/esp32-devkit-30](parcalar/esp32-devkit-30/) |
| NRF24L01 2.4 GHz modül (8 pin) | `NRF24L01` | [parcalar/nrf24l01](parcalar/nrf24l01/) |

## Kurulum

1. **İndirin:** Sağ taraftaki **Releases** bölümünden en son sürümü açın ve parçanın `.LIB`
   dosyasına tıklayın. Doğrudan link: [son sürüm](https://github.com/Serhatxd/proteus-kutuphanesi/releases/latest)
2. Proteus'u kapatın.
3. `.LIB` dosyasını Proteus'un kütüphane klasörüne kopyalayın (yönetici izni isteyebilir):
   - Genelde: `C:\Program Files (x86)\Labcenter Electronics\Proteus 8 Professional\DATA\LIBRARY\`
   - Bazı kurulumlarda: `C:\ProgramData\Labcenter Electronics\Proteus 8 Professional\LIBRARY\`
4. Proteus'u açın, şemada **P** tuşuna basın, parçanın adını yazın (örn. `ESP32-DEVKIT`), **OK**.

> Proteus 8.17 ile hazırlandı. Proteus 8 sürümlerinde çalışması beklenir; Proteus 7'de açılmaz.
> Parçalar yalnız şema çizimi içindir: simülasyon modeli ve PCB kılıfı yoktur.

## English

Free schematic symbols for **Proteus 8 (ISIS)** that are missing from the built-in libraries:
**ESP32 DevKit (30-pin)** and **NRF24L01** module. Download the `.LIB` files from the
[latest release](https://github.com/Serhatxd/proteus-kutuphanesi/releases/latest), copy them into
`...\Proteus 8 Professional\DATA\LIBRARY\`, restart Proteus, press **P** (Pick Devices) and search
`ESP32-DEVKIT` or `NRF24L01`.

## Lisans

Serbest kullanım (public domain) — bkz. [LICENSE](LICENSE).
