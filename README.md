# Office RFID Reader Firmware

Public firmware hosting repository for the Office RFID Reader ESP32 project.

The source code and development history remain in the private `koicheviv/test` repository. This repository contains only public OTA distribution files.

## OTA layout

- `manifest.json` — version and download metadata consumed by the ESP32.
- `Office_RFID_Reader_vX.Y.Z.bin` — ESP32 application image for OTA, not a merged/full-flash image.

## Current migration

The first firmware build configured to use this public repository will be **0.1.3**. Firmware 0.1.2 still validates the old private repository URL and cannot use this host as its OTA source.

The 0.1.3 firmware must be installed once over USB. After that, later firmware versions can be delivered through OTA.

Before activating a manifest:
1. Upload the matching `.bin` application image to this repository's `main` branch.
2. Replace the placeholder SHA-256 in `manifest.json` with the actual SHA-256 of that exact file.
3. Confirm that the raw manifest and firmware URLs are publicly accessible.

Do not upload `merged.bin`; OTA requires the application `.bin` file only.
