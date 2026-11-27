### Hi 👋

Engineering student who likes building things where firmware, a phone app and a circuit board all have to agree with each other.

### 🔨 Working on now

**[Spotify Display](https://github.com/zyzy8969/spotify-display1)** — a keychain that shows what you're listening to on Spotify as live album art.

- **Firmware (ESP32-S3, C++ / PlatformIO):** BLE GATT peripheral, SD-card album-art cache with CRC-checked atomic writes and an in-memory index, 240×240 ST7789 LCD, 100+ animated transitions between covers, and looping GIFs held in PSRAM.
- **iOS app (Swift / SwiftUI):** Spotify PKCE sign-in, ~1 Hz now-playing polling, album art resized, dithered and packed to RGB565 on the phone, compressed with DEFLATE and streamed over BLE. GIFs from GIPHY or a few seconds of your own video. Two hand-designed themes. I develop on Windows with no Mac, so the app is built and unit-tested in GitHub Actions on a macOS runner.
- **Shared C++ transition core** compiled into both the firmware and the app, so the phone previews exactly what the keychain draws.
- **Custom V2 PCB (in progress, KiCad):** 38 × 39 mm, 4-layer, 0.8 mm board behind a 2.0" 460×460 AMOLED, built around an ESP32-S3-WROOM-2 module, with soldered-down SD NAND, a battery fuel gauge, a side button and an RGB status LED. Layout is at a first routed candidate; the first prototype run is planned as a turnkey PCBWay assembly, with a 3D-printed case.
- Next up: keychain-to-keychain features over Bluetooth / ESP-NOW.

### 🧰 Tools I use

C++ · Swift / SwiftUI · Python · ESP32 / PlatformIO · Bluetooth LE · KiCad · Fusion 360 · GitHub Actions
