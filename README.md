<p align="center"><img src="desktop-client/assets/clipsync.png" width="112" alt="Everything Clipboard rounded icon"></p>

<h1 align="center">Everything Clipboard</h1>

<p align="center">Cross-platform clipboard sync for text and high-res images up to 16 MB.<br>End-to-end encrypted with AES-256-GCM and self-hostable on your own relay.</p>

<p align="center">
  <a href="https://github.com/barnabe-jouanard/Everything-Clipboard/releases"><img src="https://img.shields.io/badge/version-v2.0.1-2563EB" alt="Version v2.0.1"></a>
  <img src="https://img.shields.io/badge/platforms-Android%20%7C%20Windows%20%7C%20macOS%20%7C%20Linux%20%7C%20iOS-0D9488" alt="Platforms">
  <img src="https://img.shields.io/badge/encryption-AES--256--GCM-D97706" alt="AES-256-GCM encryption">
  <img src="https://img.shields.io/badge/license-MIT-blue" alt="MIT license">
  <a href="https://buymeacoffee.com/clascheur" rel="nofollow"><img src="https://img.shields.io/badge/Buy_Me_A_Coffee-clascheur-ffdd00?logo=buymeacoffee&amp;logoColor=000" alt="Buy Me A Coffee"></a>
</p>

<p align="center"><a href="#what-it-does">Features</a> · <a href="#get-started">Get started</a> · <a href="#how-it-works">How it works</a> · <a href="#self-host-the-relay">Self-host</a> · <a href="#build-from-source">Build</a> · <a href="#license">License</a></p>

> **Latest release (`v2.0.1`):** Migrates the desktop in-app updater to `barnabe-jouanard/Everything-Clipboard` alongside the v2.0 16 MB image sync, `cs_chunk:v1` chunking protocol, and Host Mode relay. See [GitHub Releases](https://github.com/barnabe-jouanard/Everything-Clipboard/releases) or [everything-clipboard.com](https://www.everything-clipboard.com/).

## What it does

- **Sync clipboard text and 16 MB images** across Android, Windows, macOS, Linux, and iOS in milliseconds.
- **Stream large payloads reliably** using 512 KiB `cs_chunk:v1` WebSocket chunks with out-of-order SHA-256 verification.
- **Encrypt everything client-side** with AES-256-GCM and a PBKDF2-derived 256-bit key (200,000 HMAC-SHA256 iterations).
- **Turn any desktop into the relay** with one-click Host Mode for zero-config local LAN syncing.
- **Protect mobile data** with the Wi-Fi-only image sync toggle and Android sensitive-clipboard flagging.
- **Broadcast effortlessly on Android** via Quick Settings Tile, persistent notification action, or floating bubble.
- **Update standalone desktop builds in-app** with SHA-256 verification from GitHub Releases (Stable and Preview channels).

| Component | Distribution | Status |
| :--- | :--- | :--- |
| **Windows** | [Microsoft Store](https://apps.microsoft.com/detail/9NM290667HZM) · portable `ClipSync.zip` | Stable (`v2.0.1`) |
| **macOS** | `ClipSync.dmg` (universal2) | Stable (`v2.0.1`) |
| **Linux** | `ClipSync-linux.deb` · portable `ClipSync-linux.tar.gz` | Source / release |
| **Android** | [Google Play](https://play.google.com/store/apps/details?id=com.clipsync) · `ClipSync.apk` | Stable (`targetSdk 35`) |
| **iOS** | `ClipSync-ios.ipa` (AltStore / Sideloadly / TrollStore) | Source build |
| **Relay Server** | FastAPI WebSocket server (`server-standalone/`) | Self-hostable |

## Get started

1. Download installers from **[everything-clipboard.com](https://www.everything-clipboard.com/)** or [GitHub Releases](https://github.com/barnabe-jouanard/Everything-Clipboard/releases).
2. On desktop, open **Preferences** from the system tray / menu bar and enter your **Server URL** (e.g. `wss://relay.everything-clipboard.online` or `ws://<lan-ip>:8000`), **Room ID**, and **Encryption Passphrase**.
3. Alternatively, enable **Host Mode** on one desktop client and connect your other devices to `ws://<host-ip>:8000`.
4. On Android, enter the same credentials, tap **Connect**, enable **Run in Background**, and broadcast via the Quick Settings tile, notification button, or floating bubble.

## How it works

```mermaid
flowchart LR
  A["Device A (Copy)"] --> B["PBKDF2 + AES-256-GCM"]
  B --> C["512 KiB Chunks (cs_chunk:v1)"]
  C --> D["Oblivious Relay (SHA-256 Room Hash)"]
  D --> E["Device B (Verify & Decrypt)"]
```

The relay only routes opaque encrypted frames by SHA-256 room hash — it never holds your passphrase and cannot read or persist clip contents.

## Self-host the relay

```bash
cd server-standalone
pip install -r requirements.txt
uvicorn main:app --host 0.0.0.0 --port 8000
```

Or run with Docker:

```bash
cd server-standalone
docker build -t everything-clipboard-server .
docker run -d -p 8000:8000 everything-clipboard-server
```

*For 16 MB image sync, configure WebSocket frame limits to 32 MiB (`ws_max_size=33554432`).*

## Build from source

1. **Desktop (Windows, macOS, Linux)** — Python 3.9+ and PyInstaller:
   ```bash
   cd desktop-client
   pip install -r requirements.txt
   build_windows.bat                 # Windows zip + manifest
   ./build_macos.sh && ./build_dmg.sh # macOS universal2 app + DMG
   ./build_linux.sh                  # Linux .tar.gz + .deb
   ```
   On Debian/Ubuntu, install `python3-tk` (and `wl-clipboard` on pure Wayland) when running from source.

2. **Android** — JDK 17+ and Android SDK (`compileSdk 35`, `targetSdk 35`):
   ```bash
   cd android-app
   ./gradlew assembleRelease   # signed APK
   ./gradlew bundleRelease     # Play Store AAB
   ```

3. **iOS** — macOS and XcodeGen:
   ```bash
   cd ios-app
   xcodegen generate
   xcodebuild -project ClipSync.xcodeproj -scheme ClipSync -configuration Release
   ```

| Read more | Purpose |
| :--- | :--- |
| [ROADMAP.md](ROADMAP.md) | Planned improvements and open milestones |
| [RELEASE_RC6.md](RELEASE_RC6.md) | Desktop updater and Preferences save/close notes |
| [RELEASE_RC4.md](RELEASE_RC4.md) | Privacy, relay, and security hardening notes |
| [ios-app/README.md](ios-app/README.md) | iOS companion build and sideloading notes |

## License

Released under the **MIT License**.
