# Tasmota Teleinfo build for LilyGo T-Display-S3

This repository builds the latest sources from
[`NicolasBernaerts/tasmota`](https://github.com/NicolasBernaerts/tasmota/tree/master/teleinfo)
for the LilyGo T-Display-S3 (ESP32-S3, 16 MB flash and 8 MB PSRAM), with
Tasmota's SPI and universal display drivers enabled.

Nicolas Bernaerts' current Teleinfo sources are version 16.0 and require
Tasmota 16.0.0. The workflow clones the upstream `master` branch on each build,
then builds the `esp32s3-16M` board profile and publishes the firmware.
Its partition table reserves 3 MB for the application and 12 MB for LittleFS.
A serial factory flash is required when switching from a different partition
layout.

Run **Teleinfo Extension Compilation** from the Actions tab to compile and
publish the firmware. The board's display is enabled in the firmware; configure
its display GPIOs/model in Tasmota if they are not set by your device template.
