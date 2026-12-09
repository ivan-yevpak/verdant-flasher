# Verdant flasher

Browser flasher for the Verdant plant synth (ESP32-S3, Chrome/Edge WebSerial): https://ivan-yevpak.github.io/verdant-flasher/

Firmware checksums: [SHA256SUMS](SHA256SUMS) — check a downloaded `.bin` with `shasum -a 256 -c SHA256SUMS`.

The page loads code only from the pinned esp-web-tools 10.1.1 build (Content-Security-Policy + SRI) and talks to no server besides this one; flashing happens locally over USB.
