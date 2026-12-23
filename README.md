# Office RFID Reader Firmware

Public firmware hosting repository for the Office RFID Reader ESP32 project.

The source code and development history remain in the private `koicheviv/test` repository. This repository contains only public OTA distribution files.

## OTA layout

- `manifest.json` — version and download metadata consumed by the ESP32.
- `Office_RFID_Reader_vX.Y.Z.bin` — ESP32 application image for OTA, not a merged/full-flash image.

## Current OTA release

The current published firmware is **0.1.25**.

- `manifest.json` points to `Office_RFID_Reader_v0.1.25.bin`.
- The published SHA-256 is `daf0514780bc1bd38593638ddd94b76d7af4fd3f5def6e19f8bd63c5313e8471`.
- The file is the ESP32 application image for OTA, not the merged/full-flash image.

Before publishing another version:
1. Upload the matching application `.bin` image to this repository's `main` branch.
2. Replace the version, firmware URL and SHA-256 in `manifest.json`.
3. Confirm that the raw manifest and firmware URLs are publicly accessible.

Do not upload `merged.bin`; OTA requires the application `.bin` file only.
