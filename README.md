# Usagi Taskbar Island

![Liquid Glass Popup Player](./screenshots/2.png)

A modular **Liquid Glass** & **Fluent Design** island for the **Windows 11 taskbar**, combining a customizable **Media Bar**, **Full-View Popup Player**, real-time **WASAPI Audio Visualizer**, **WireGuard / AmneziaWG VPN Toggle**, and a standalone **Usagi Island Studio** window with live preview.

> 📦 Built for [Windhawk](https://windhawk.net/)

---

## Visual Showcase

| Style | Preview |
|---|---|
| **Liquid Glass** (Unified Pill) | ![Liquid Glass Taskbar](./screenshots/1.png) |
| **Dynamic Contrast** (Unified Pill) | ![Dynamic Contrast](./screenshots/3.png) |
| **Separate Capsules** (Media & VPN Apart) | ![Separate Capsules](./screenshots/5.png) |
| **Minimal Solid Popup** | ![Minimal Solid Popup](./screenshots/6.png) |

---

## Repository Contents

- [`usagi-taskbar-island.wh.cpp`](./usagi-taskbar-island.wh.cpp) — Main taskbar island mod (`@include explorer.exe` only) with built-in **Usagi Island Studio**.
- [`vk-music-bridge.user.js`](./vk-music-bridge.user.js) — Optional browser userscript (Violentmonkey / Tampermonkey) that bridges Shuffle, Repeat, and Add/Remove from Library with VK Music (`vk.com`, `vk.ru`, `music.vk.com`) using a shared secret token.
- [`wireguard-split-tunneling.wh.cpp`](./wireguard-split-tunneling.wh.cpp) — Standalone companion Windhawk mod for per-app **Split Tunneling** (32-bit & 64-bit apps).

---

## Key Features

- **Standalone Customization Studio (`Usagi Island Studio`):**
  - Native Windows 11 Mica XAML window accented with your Windows system color, featuring 5 one-click visual presets, live sliders, color swatches, and an in-app **English / Russian** language switch.
  - Open anytime via **Right-Click** on the island (`Island Settings...`), via the sliders icon inside the Popup Player, or by toggling **Open Customization Studio window on Save** in Windhawk mod settings.
  - Changes apply **live in real time** and auto-save to `%AppData%\UsagiTaskbarIsland\settings.json`.
- **Distinct Surface Materials & Presets:**
  - **Liquid Glass** — Persistent multi-monitor `CompositionHostBackdropBrush` + `ACCENT_ENABLE_HOSTBACKDROP`, diagonal specular rim highlights, subtle glass sheen, WIC cover-art dominant color extraction, GPU `DropShadow` seek glow, and an optional nested frosted glass sub-card.
  - **Transparent Borderless** — Zero background and zero borders on the taskbar: displays only cover art & track text at rest, smoothly revealing transport controls on hover.
  - **Pure Blur**, **Fluent Acrylic**, **Frosted Glass**, **Dynamic Contrast**, and **Minimal Solid**.
- **Hover-Reveal Controls, Module Order & Spring Physics:**
  - Taskbar playback buttons can be **Always Visible**, **Reveal on Hover** (on the **Left** of cover art or **Right** of text, with configurable hover activation delay and smart VPN hover latch), or **Hidden**.
  - Swap **Media → VPN** or **VPN → Media** order, adjust symmetric or independent left/right inner paddings, and choose cover-art click action (**Open Popup Player** or **Play / Pause**).
  - Independent popup open animation (`Immersive Spring`, `Fluent Smooth`, `Snappy`, `Disabled`).
- **Real-Time Audio Visualizer (WASAPI Loopback):**
  - 512-pt radix-2 FFT loopback spectrum analyzer with **0% CPU usage** when paused or disabled.
  - Independent styles (**Mirrored Center**, **Spectrum Bars**, **Smooth Wave**) and placements for the **Taskbar** (`Inline`, `Capsule Background` full/text width, `Cover Beat Aura`) and **Popup Player** (`Below Cover Art`, `Inside Cover Art` with Bottom/Center/Full alignment, `Sub-Card Background`).

---

## Setup Guide

### 1. Install the Mod
1. Install [Windhawk](https://windhawk.net/).
2. Create or install the mod using [`usagi-taskbar-island.wh.cpp`](./usagi-taskbar-island.wh.cpp) and compile.
3. Right-click the island on the taskbar → **`Island Settings...`** to open **Usagi Island Studio**.

### 2. WireGuard / AmneziaWG VPN *(Optional)*
1. In Windhawk **Mod Settings → VPN & VK Bridge Paths**, set **Path to `wireguard.exe`** and **Path to WireGuard `.conf` file**.
2. *(Optional Passwordless Toggle)* Right-click the VPN button → **"Setup / update passwordless toggle (1 time)"** (`WindhawkVPN_Start` / `WindhawkVPN_Stop`). To remove them later, right-click the VPN button → **"Remove passwordless tasks (cleanup)"**.

### 3. VK Music Bridge *(Optional — Off by Default)*
1. In Windhawk **Mod Settings → VPN & VK Bridge Paths**, enable **Enable VK Music HTTP Bridge**, enter a random **VK Bridge secret token**, and click **Save settings**.
2. Install [`vk-music-bridge.user.js`](./vk-music-bridge.user.js) in Violentmonkey / Tampermonkey.
3. On a VK tab, open the userscript menu → click **`Set VK Bridge token`** → paste the exact same secret token → refresh VK tabs (`F5`).

---

## License

[MIT License](https://opensource.org/licenses/MIT)
