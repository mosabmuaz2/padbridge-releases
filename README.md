<div align="center">

<img src="assets/app_icon.png" alt="PadBridge Icon" width="112" height="112" />

# PadBridge

**Ultra-Responsive Windows 11 Controller Bridge & Dual-Engine Remapper**  
*DirectInput / WinMM → Virtual Xbox 360 & DualShock 4 (ViGEmBus)*

[![Release](https://img.shields.io/badge/Release-v1.0.0-0A84FF?style=for-the-badge)](https://github.com/mosabmuaz2/padbridge-releases/releases/latest)
[![Platform](https://img.shields.io/badge/Platform-Windows%2010%20%2F%2011%20(x64)-1E222B?style=for-the-badge)](https://github.com/mosabmuaz2/padbridge-releases/releases/latest)
[![License](https://img.shields.io/badge/License-Personal%20Use%20Only%20%E2%80%A2%20All%20Rights%20Reserved-FF453A?style=for-the-badge)](#license--usage-terms-personal-use-only--all-rights-reserved)

<br />

<img src="assets/showcase_main.png" alt="PadBridge Main Studio View" width="880" />

</div>

---

## Visual Showcase

| Calibration, Deadzones & Response Curves | Engine, ViGEmBus, HidHide & Performance |
| :---: | :---: |
| <img src="assets/showcase_calibration.png" alt="PadBridge Calibration View" width="430" /> | <img src="assets/showcase_settings.png" alt="PadBridge Engine & Performance Settings" width="430" /> |

---

## Key Highlights

- **Ultra-Low-Latency Controller Bridging (`DirectInput` / `WinMM` → `ViGEmBus`)**  
  Bridges DualShock 4, DualSense, generic USB/Bluetooth gamepads, and DirectInput controllers into a native virtual **Xbox 360 (`XInput`)** or **DualShock 4** controller with configurable polling up to **500 Hz**.
- **Dual-Mode Engine: Studio Mode vs. Ghost Mode (`< 1%` Background CPU)**  
  - **Studio Mode** delivers a 60 FPS interactive vector canvas, real-time input telemetry, and smooth spring-driven animations while the window is focused.
  - **Ghost Mode** activates automatically when minimized or hidden to the system tray — completely suspending UI rendering and timers while keeping the background input bridge running at `< 1%` CPU.
- **2.5D Cinematic Camera Rig & Interactive Auto-Configure Wizard**  
  Click any vector button on the controller canvas to bind immediately, or run the 25-step **Auto-Configure Wizard** featuring dynamic 2.5D camera pan/tilt/zoom and directional stick arrows (`←`, `→`, `↑`, `↓`).
- **Dedicated PS4 Touchpad Click Mapping**  
  Includes a dedicated interactive **Touchpad** surface on the PlayStation layout with full click remapping and DS4 virtual output support.
- **RGB Lightbar, Dual-Motor Rumble & Controller Audio Control**  
  Customize DualShock 4 / DualSense RGB Lightbar presets, test physical rumble feedback, and manage controller speaker/microphone volume and mute states directly from the Calibration sheet.
- **Warm Musical UI Sounds & Tactile Controller Haptics**  
  Subtle synthesized polyphonic UI audio cues paired with synchronized micro-haptic pulses on your connected controller (with instant top-bar mute toggle).
- **Native 5-Language Support (`AR`, `EN`, `DE`, `FR`, `ES`)**  
  Instant live language switching between **Arabic (RTL)**, **English**, **German**, **French**, and **Spanish** with zero restart required.
- **Built-In `HidHide` Integration (Double-Input Prevention)**  
  Automatically hides the underlying physical controller from games so titles only see the clean virtual ViGEmBus controller, and safely unhides all devices on exit.

---

## How to Download & Run (`PadBridge.exe`)

### 1. Download the Standalone Executable
1. Go to the [**Latest GitHub Release (`v1.0.0`)**](https://github.com/mosabmuaz2/padbridge-releases/releases/latest).
2. Under **Assets**, download **`PadBridge.exe`** (self-contained single-file Windows `x64` executable — no `.NET` installation required).

### 2. Install ViGEmBus Driver (Required for Virtual Controller Output)
- PadBridge uses the **ViGEmBus** kernel driver to emulate virtual Xbox 360 and DualShock 4 controllers.
- If **ViGEmBus** is not yet installed on your PC, download and install `ViGEmBus_1.22.0_x64_x86_arm64.exe` from the [official ViGEmBus Releases page](https://github.com/nefarius/ViGEmBus/releases/latest).
- *(Optional)* To prevent double-input in games, install [HidHide](https://github.com/nefarius/HidHide/releases/latest) and enable it in **Settings → Engine & Performance**.

### 3. First Launch & Windows SmartScreen Notice
Because `PadBridge.exe` is an independent personal-use binary release, Windows Defender SmartScreen may show an *"unrecognized app"* prompt on first launch:
1. Click **More info** (`مزيد من المعلومات`) on the SmartScreen dialog.
2. Click **Run anyway** (`التشغيل على أي حال`).

---

## License & Usage Terms (Personal Use Only — All Rights Reserved)

**Copyright © 2026 Mosab Hamad El-Nil Muhamad. All Rights Reserved.**

**PadBridge** is proprietary software released under a **Personal-Use-Only / No-Commercial-Sale / No-Redistribution License** ([`LICENSE`](LICENSE)):

- **Permitted Use:** Free **personal, non-commercial use** on personal and portable Windows devices owned or controlled by you.
- **Strictly Prohibited Without Prior Written Permission:**
  - Selling, renting, leasing, sublicensing, or charging any fee for PadBridge;
  - Using PadBridge for any commercial, business, or revenue-generating purpose;
  - Redistributing, re-hosting, mirroring, or uploading `PadBridge.exe` or its assets to third-party websites, download portals, software directories, or marketplaces;
  - Creating or distributing modified builds, unauthorized derivatives, or competing distributions.

See [`LICENSE`](LICENSE) for full legal terms.
