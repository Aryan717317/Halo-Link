<div align="center">

<img src="assets/banner.png" width="600" alt="Halo Link">

<br/>

**Seamless. Secure. Instant.**
<br/>
Phone ↔ PC file transfer over your local network.

<br/>

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Go Version](https://img.shields.io/badge/Go-1.24+-00ADD8?logo=go)](https://go.dev)
[![Platform](https://img.shields.io/badge/Platform-Windows-blue?logo=windows)](https://github.com/Aryan717317/Halo-Link/releases)

</div>

---

## What is Halo Link?

Halo Link is a **high-speed, encrypted file transfer tool** that connects your PC to any device over your local Wi-Fi — no cloud, no account, no app install on the receiving device.

Launch Halo Link → Scan the QR code with your phone → Transfer files instantly.

---

## Features

| | Feature | Description |
|---|---|---|
| ⚡ | **Blazing Fast** | 40–100+ MB/s over LAN (device dependent) |
| 🔒 | **End-to-End Encrypted** | AES-256-CTR encryption. Keys never leave your devices |
| 📱 | **No App Required** | Works on any phone (iOS, Android) via the browser |
| 📎 | **Universal Clipboard** | Copy text on PC, paste on phone — and vice versa |
| 🎨 | **Modern UI** | Glassmorphism design with Mini-Mode for multitasking |
| 📦 | **Portable** | Single `.exe` — no installation required |

---

## Quick Start

1. **Launch** Halo Link on your PC.
2. **Scan** the QR code with your phone's camera.
3. **Drop files** on either device — they transfer instantly.

### Download

Go to the [Releases Page](https://github.com/Aryan717317/Halo-Link/releases) and download **`HaloLink_Setup.exe`** or the portable binary.

---

## Security

Halo Link assumes your local network is **hostile**.

| Step | What Happens |
|------|--------------|
| 🔑 **Key Generation** | A unique AES-256 session key is generated locally on every launch |
| 📷 **Optical Exchange** | The key is embedded in the QR code hash fragment — never sent over the network |
| 🔐 **E2EE** | Files are encrypted **in the browser** before they leave your phone |
| 🗑️ **No Persistence** | Keys are wiped from memory on exit. No data is stored or logged |

> **Privacy Promise:** No cloud. No tracking. No history. Your data never leaves your local network.

---

## Build From Source

### Prerequisites

- [Go 1.24+](https://go.dev/dl/)
- [Node.js 18+](https://nodejs.org/)
- [Wails CLI](https://wails.io/) — `go install github.com/wailsapp/wails/v2/cmd/wails@latest`
- *(Optional)* [NSIS](https://nsis.sourceforge.io/) for building the installer

### Commands

```powershell
# Clone
git clone https://github.com/Aryan717317/Halo-Link.git
cd Halo-Link

# Development (Hot Reload)
wails dev

# Production Build (Binary + Installer + Checksums)
.\scripts\build_release.ps1
```

---

## Architecture

| Layer | Technology |
|-------|------------|
| **Backend** | Go 1.24 |
| **Desktop Shell** | Wails v2 |
| **Frontend** | React 18 + TypeScript |
| **Styling** | Tailwind CSS + Framer Motion |
| **Encryption** | WebCrypto API (browser) + `crypto/cipher` (Go) |
| **Transport** | WebSocket + HTTP Multipart Streaming |

---

## License

MIT License — See [LICENSE](LICENSE) for details.

<div align="center">
<br/>
<b>Built for Speed. Designed for Privacy.</b>
<br/><br/>
<img src="assets/appicon.png" width="48" alt="Halo Link Icon">
</div>
