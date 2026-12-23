# Office RFID Reader Firmware

Public firmware hosting repository for the Office RFID Reader ESP32 project.

Source code and development history remain in the private  repository. This repository contains only public OTA distribution files.

## Current OTA release

**Firmware 0.1.29** — compiled successfully by GitHub Actions run [#51424698977](https://github.com/koicheviv/test/actions/runs/51424698977).

- OTA application image: 
- Size: 1,229,696 bytes
- SHA-256: 
- Build: ESP32 core 3.3.12;  partition (Minimal SPIFFS, 1.9MB APP with OTA / 128KB SPIFFS).
- Build mode: ; the public image contains no provisioning passwords.
- This build has passed CI compilation; physical-board validation is still pending.

## OTA layout

-  — version and download metadata consumed by the ESP32.
-  — ESP32 application image for OTA, not a merged/full-flash image.

The device verifies SHA-256 before finalizing the inactive OTA application partition. The manifest hash detects a damaged or mismatched download; it is not a digital signature.

## Publishing

1. Build the password-free OTA application image with .
2. Verify its SHA-256.
3. Upload the matching  to this repository's  branch.
4. Update  with the matching version, raw firmware URL, and SHA-256.

Never upload , a USB-provisioning image, , bootloader, or partition-table image.
