# Office RFID Reader Firmware Hosting

## Legacy public OTA retired

As of 2026-12-24, this repository no longer hosts public firmware binaries or a public OTA manifest.

Firmware updates are managed by the **Office RFID Server**. The server administrator prepares and signs a firmware version, assigns it to a specific reader, and the reader downloads it from the server after validating the signature.

Do not publish `.bin` files or restore a public `manifest.json` here.

The authoritative firmware source and deployment process are maintained in the private project repositories. The public GitHub manifest-based updater is retired.

A historical snapshot of the former public OTA files is preserved in the branch:

`archive-public-ota-before-removal-2026-12-24`
