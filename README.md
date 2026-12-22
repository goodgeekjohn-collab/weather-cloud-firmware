# Weather Cloud firmware releases

This repository hosts over-the-air (OTA) firmware releases for the Weather Cloud ESP32 controllers.

- `latest.json` tells each cloud the newest version, where to download it, and its SHA-256 checksum.
- `releases/` holds the compiled firmware binaries (`.ino.bin`).
- `SHA256SUMS.txt` lists checksums for the files in this repository.

Clouds read `latest.json` from the `main` branch, download the binary it points to, and install it only if the SHA-256 matches.
