# Office RFID Reader Firmware

Public firmware hosting repository for the Office RFID Reader ESP32 project.

Source code and development history remain in the private `koicheviv/test` repository. This repository contains only public OTA distribution files.

## Current OTA release

**Firmware 0.1.29** — compiled successfully by GitHub Actions run [#51424698977](https://github.com/koicheviv/test/actions/runs/51424698977).

- OTA application image: `Office_RFID_Reader_v0.1.29.bin`
- Size: 1,229,696 bytes
- SHA-256: `8395e2a27a7fe546004499b387fe20f81d9e00318cb132c8529f83e7e08c0beb`
- Build: ESP32 core 3.3.12; `min_spiffs` partition (Minimal SPIFFS, 1.9MB APP with OTA / 128KB SPIFFS).
- Build mode: `RFID_OTA_BUILD=1`; the public image contains no provisioning passwords.
- This build has passed CI compilation; physical-board validation is still pending.

## OTA layout

- `manifest.json` — version and download metadata consumed by the ESP32.
- `Office_RFID_Reader_vX.Y.Z.bin` — ESP32 application image for OTA, not a merged/full-flash image.

The device verifies SHA-256 before finalizing the inactive OTA application partition. The manifest hash detects a damaged or mismatched download; it is not a digital signature.

## Publishing

1. Build the password-free OTA application image with `RFID_OTA_BUILD=1`.
2. Verify its SHA-256.
3. Upload the matching `.bin` to this repository's `main` branch.
4. Update `manifest.json` with the matching version, raw firmware URL, and SHA-256.

Never upload `secrets.h`, a USB-provisioning image, `merged.bin`, bootloader, or partition-table image.
