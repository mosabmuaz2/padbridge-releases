<div align="center">

<img src="assets/app_icon.png" alt="PadBridge Icon" width="110" />

# PadBridge

**Ultra-low-latency Windows 10/11 controller bridge & 2.5D studio remapper for Xbox 360 and DualShock 4 emulation.**

[![Platform: Windows 10 / 11 (x64)](https://img.shields.io/badge/Platform-Windows%2010%20%2F%2011%20(x64)-0A84FF?style=flat-square)](../../releases/latest)
[![Background CPU: < 1% (Ghost Mode)](https://img.shields.io/badge/Background%20CPU-%3C%201%25%20(Ghost%20Mode)-30D158?style=flat-square)](#feature-highlights)
[![Languages: EN • AR • DE • FR • ES](https://img.shields.io/badge/Languages-EN%20%E2%80%A2%20AR%20%E2%80%A2%20DE%20%E2%80%A2%20FR%20%E2%80%A2%20ES-5E5CE6?style=flat-square)](#feature-highlights)
[![License: Personal Use Only](https://img.shields.io/badge/License-Personal%20Use%20Only-FF453A?style=flat-square)](#license--terms)

<br />

[![Download Latest Release (PadBridge.exe)](https://img.shields.io/badge/%E2%AC%87%20Download%20Latest%20Release%20(PadBridge.exe)-v1.0.0%20%E2%80%A2%20Standalone%20x64-0A84FF?style=for-the-badge)](../../releases/latest)

<p>
  <a href="../../releases/latest"><strong>Download Latest Release (<code>PadBridge.exe</code>)</strong></a> — Standalone single-file Windows x64 executable (no .NET install required)
</p>

</div>

---

## Visual Showcase

<div align="center">

<img src="assets/preview-main.png" alt="PadBridge Main Studio Window" width="880" />
<p><em><strong>Main Studio View:</strong> Interactive 2.5D controller canvas, live analog &amp; button telemetry panel, and quick-action bottom toolbar.</em></p>

<br />

<img src="assets/preview-settings.png" alt="PadBridge Settings Sheet" width="880" />
<p><em><strong>Settings Sheet:</strong> Streamlined 4-tab layout (General, Engine, Experience, Profiles) with instant 5-language switching.</em></p>

</div>

---

## Feature Highlights

| Feature | Description |
| :--- | :--- |
| **Zero-Lag Bridging** | Bridges `DirectInput` / `WinMM` controllers directly to a virtual **Xbox 360** or **DualShock 4** via **ViGEmBus** with configurable polling up to **500 Hz**. |
| **Studio & Ghost Mode** | Smooth **60 FPS** 2.5D cinematic camera while open; automatically drops to **`< 1% CPU`** & **`0% GPU`** when minimized to the system tray. |
| **Cinematic Auto-Configure** | Guided 2.5D camera zoom, directional stick arrows (`←`, `→`, `↑`, `↓`), click-any-button binding, and native **PS4 Touchpad** click-for-map support. |
| **RGB Lightbar, Rumble & Warm Audio** | Custom DualShock 4 / DualSense RGB Lightbar colors (plus dynamic battery color mode), dual-motor Force Feedback, and soft musical UI feedback. |
| **5 Built-In Languages** | Instant live switching between **English**, **Arabic (RTL)**, **German**, **French**, and **Spanish** with zero restart required. |
| **Double-Input Protection** | Built-in **`HidHide`** integration to cloak physical gamepads from games alongside strict ghost-device filtering. |

---

## Quick Start

1. **Download `PadBridge.exe`** from the [**Latest Release**](../../releases/latest) page (portable single-file executable).
2. **Install ViGEmBus** from the [**official ViGEmBus Releases**](https://github.com/nefarius/ViGEmBus/releases/latest) (`ViGEmBus_1.22.0_x64_x86_arm64.exe`) so Windows can create virtual Xbox 360 and DualShock 4 controllers.
3. **Run `PadBridge.exe`**, connect your controller via USB or Bluetooth, and start playing.

<details>
<summary><strong>Windows SmartScreen Notice (First Launch)</strong></summary>

<br />

Because `PadBridge.exe` is distributed as an independent standalone binary, Windows Defender SmartScreen may display an *"Windows protected your PC"* prompt on first launch:

1. Click **More info** on the SmartScreen dialog.
2. Click **Run anyway** to launch PadBridge.

</details>

---

## License & Terms

**All Rights Reserved — Personal Non-Commercial Use Only**  
**Copyright © 2026 Mosab Hamad El-Nil Muhamad. All Rights Reserved.**

- **Free for Personal & Portable Use:** You may freely download and run `PadBridge.exe` for your own personal, non-commercial use on personal and portable Windows PCs that you own or control.
- **Strictly Prohibited:** Commercial sale, rental, bundling, redistribution, mirroring, re-hosting of `PadBridge.exe` or its assets on third-party sites/stores, or creating modified/derivative distributions is strictly prohibited without prior written permission from the copyright holder.

See [`LICENSE`](LICENSE) for complete legal terms.
