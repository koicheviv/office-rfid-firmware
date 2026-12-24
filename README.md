# Office RFID Reader Firmware

Public firmware hosting repository for the Office RFID Reader ESP32 project.

The authoritative, hardware-tested source is maintained in the private repository `koicheviv/office-rfid-reader`.

## Latest validated source

**Firmware 0.1.34** is the current validated source version. It connects to Wi-Fi and reads RFID tags, as confirmed on the target hardware. Its password-free OTA build completed successfully in GitHub Actions.

- Source repository: [koicheviv/office-rfid-reader](https://github.com/koicheviv/office-rfid-reader)
- Build run: [GitHub Actions run #12](https://github.com/koicheviv/office-rfid-reader/actions/runs/51463014515)
- OTA image size: 1,236,400 bytes
- OTA image SHA-256: `daa41352a33faf1c569a709a9f7f9ea3212205afa05cb4afda94000047984ee4`

## Current public OTA status

**The public OTA feed is still on firmware 0.1.29.** Version 0.1.34 is not yet published for device updates: the matching binary must first be uploaded to this repository and verified at its public download URL. The `manifest.json` is intentionally left unchanged until that upload is complete, so devices are not directed to a missing or unverified file.

## OTA layout

- `manifest.json` — version and download metadata consumed by the ESP32.
- `Office_RFID_Reader_vX.Y.Z.bin` — ESP32 application image for OTA, not a merged/full-flash image.

The device verifies SHA-256 before finalizing the inactive OTA application partition. The manifest hash detects a damaged or mismatched download; it is not a digital signature.

## Publishing checklist

1. Build the password-free OTA application image with `RFID_OTA_BUILD=1`.
2. Verify its SHA-256.
3. Upload the matching `.bin` to this repository's `main` branch.
4. Verify the public raw download URL and downloaded file hash.
5. Update `manifest.json` with the matching version, raw firmware URL, and SHA-256.

Never upload `secrets.h`, a USB-provisioning image, `merged.bin`, bootloader, or partition-table image.
