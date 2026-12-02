# ESP32-C2 Arduino IoT Edition

Independent custom SDK project for ESP32-C2 (ESP8684) with a 26 MHz crystal and NimBLE support.

## v1.0.5 Rev5

| Configuration | Value |
|---|---|
| Arduino ESP32 core | 3.3.12 |
| ESP-IDF | 5.5.5 |
| Crystal | 26 MHz |
| Minimum chip revision | 1 |
| Bluetooth | NimBLE |
| Tested host | Windows 10 Enterprise LTSC 2019 (1809) |
| Build host | KICKPI K2B v2, Linux AArch64 |

Installation, rollback, compilation and flashing were tested on the author's Windows 10 system using the JKBMS Classic sketch. Broader compatibility and long-duration testing are not established.

## Release status

Rev5 is the frozen technical baseline, published on 2 December 2026.

- [Release v1.0.5-rev5](https://github.com/kolafedyryc-hash/esp32-c2-arduino-iot-edition/releases/tag/v1.0.5-rev5)
- [Download rev5-final.zip](https://github.com/kolafedyryc-hash/esp32-c2-arduino-iot-edition/releases/download/v1.0.5-rev5/rev5-final.zip) (28,631,992 bytes)
- ZIP SHA-256: `96f92fe5b61fb0d73c4883444562eedada8be3db106c7faa67c81258f2523e21`

Install Arduino-ESP32 3.3.12 first, close Arduino IDE, extract the ZIP and follow its installation instructions. A separate SDK build is not required. Review the included notices and [LICENSING.md](LICENSING.md); third-party notice and redistribution checks remain incomplete.

## Licensing

Third-party SDK components retain their respective licenses. The project's installer scripts are intended to be distributed under MIT; this does not relicense the SDK. This is an independent project, not an official Espressif release.

Upstream: [Arduino ESP32](https://github.com/espressif/arduino-esp32), [Arduino Lib Builder](https://github.com/espressif/esp32-arduino-lib-builder), [ESP-IDF](https://github.com/espressif/esp-idf).

## Русский

Независимый проект SDK для ESP32-C2 с кварцем 26 МГц и NimBLE. Версия Rev5 проверена на Windows 10 LTSC 2019: установка, восстановление, компиляция и прошивка. [Готовый архив SDK и установщика](https://github.com/kolafedyryc-hash/esp32-c2-arduino-iot-edition/releases/tag/v1.0.5-rev5) опубликован. Самостоятельная сборка SDK не требуется. Лицензионная проверка не завершена; см. [LICENSING.md](LICENSING.md).
