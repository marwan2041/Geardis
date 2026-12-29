# Changelog — Geardis knob

**Latest Firmware Version:** `v0.0.8 (BETA)`  
**Product:** Geardis knob | **Author:** `marwan2041` | **Official Repository:** https://github.com/marwan2041/Geardis

All notable user-facing changes and upgrade/compatibility notices for **Geardis knob** firmware releases are documented below following the [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) format.

---

## Beta Releases (`0.0.x`)

### [0.0.8] — BETA
#### Added
- **Update through WAN (`Firmware Update` tab):** Wireless online firmware updates directly from official releases when connected to an external Wi-Fi network (automatically disabled when offline):
  - **Step-by-Step Update (Recommended):** Checks the next compatible release in the repository, updates one version at a time, and verifies stability before continuing to the next release.
  - **Update to Latest Version (Not Recommended):** Jumps directly to the newest compatible release after a backup & compatibility warning confirmation.
  - **Automatic Rollback Protection:** If a newly installed update causes repeated restarts, the knob automatically reverts to the previous stable version and prompts you to update manually.
  - **Auto-update on boot:** Optional setting (disabled by default, with warning confirmation) to automatically check and install newer compatible releases on startup.
- Direct **GitHub Releases** download link in the manual `Firmware Update (OTA)` section.
- **Cross-type layout import conversion:** Importing a Gearshift Layout into **Startup** (or a Startup into **Gearshift Layout**) now prompts to automatically convert the layout on `Apply`.

#### Changed
- **Rebranded to Geardis:** Updated the web panel title, default local Wi-Fi network name (`Geardis-Setup`), and local address (`http://geardis.local`).
- Added automatic migration from `0.0.7` to `0.0.8`: factory default Wi-Fi name `ShiftKnob-Setup` updates to `Geardis-Setup`, and `http://shiftknob.local` automatically redirects to `http://geardis.local`.

---

### [0.0.7] — BETA
#### Added
- **6 Startup transition effects:** `Fade Out` (default), `Crossfade`, `Growing Circle`, `Shrinking Circle`, `Noise`, and `Noise with Fade`, with live preview in the web panel.
- Automatic saving of Startup transition settings immediately upon change (independent of the selected layout).
- One-click **`Startup` ↔ `Gearshift Layout` copy** button on Startup and custom Gearshift tiles.
- Firmware downgrade warning dialog in the web updater when selecting an older firmware release.

#### Changed
- Improved display responsiveness and smoothness on factory `Default Gearshift Layouts`.
- Standardized layout gallery tiles to a square (`1:1`) design with uniform corner icons and a refined active-layout indicator.

#### Fixed
- Fixed a web editor issue where adding a `Color` layer could hide layers below it in the layer list.

#### Removed
- Retired automatic migration support for pre-`0.0.6` storage layouts (per the 1-version migration window).

---

### [0.0.6] — BETA
#### Added
- **5-speed & 6-speed gearbox support** in `Calibration Maps`.
- **Mask layers** with built-in brush editing tools and layer-to-mask merging.
- Movable **`Color`** fill layer, **Image/GIF scaling** with aspect-ratio lock, and quick Reset Position buttons.
- Shared **`User Images`** and **`User GIFs`** libraries with collapsible media pickers.
- Visual warning indicator in the web panel for any saved layout that triggered Safe Mode until edited and re-saved.

#### Changed
- Improved transition speed and overall display smoothness for complex multi-layer and masked layouts.
- Improved Safe Mode recovery to reset only the affected active screen (`Startup` or `Gearshift`) while keeping all saved layouts intact.
- Improved gear text alignment so the web preview closely matches the physical display.

#### Fixed
- Improved rendering stability and smoothness for complex multi-layer layouts.
- Fixed a slider interaction issue when editing Triangle points in the web editor.

---

### [0.0.5] — BETA
#### Changed
- **Storage layout update (breaking change from `0.0.4`):** Reorganized internal storage to provide significantly more space for user layouts, graphics, animations, and calibrations. Upgrading from `0.0.4` requires exporting a full backup beforehand and restoring it after updating.
- General firmware optimizations and cleanup.

#### Added
- Improved `Backup` tab usability with individual file downloads and Expand/Collapse All controls.

---

### [0.0.4] — BETA
#### Added
- Improved stability during large file uploads and smoother animated GIF playback.
- Layout collections (`Default Layouts`, `User Layouts`, custom collections) with export/import support and animated thumbnails.
- Dedicated `Memory Usage` and `Device Status` panels with session logs, plus the interactive `Backup` tab with version-check protection.

#### Fixed
- Fixed layer ordering for the gear display on the physical screen.

---

### [0.0.3] — BETA
#### Added
- Unified layered editor for both `Startup` and `Gearshift Layout` (text, shapes, images, and customizable gear styling/effects).
- `Display Settings` (brightness and screen centering), custom layer labels, automatic Safe Mode protection, and recovery commands in the web console.

---

### [0.0.2] — BETA
#### Added
- Multi-row layout gallery, Startup timing controls, image and GIF cropping tools, saved Wi-Fi network picker, and improved dialogs.

#### Fixed
- Fixed layout deletion issues.

---

### [0.0.1] — BETA
#### Added
- External Wi-Fi support alongside the local setup hotspot, password protection modes, screen centering offset, custom background image and animation support, and password reset recovery.

---

### [0.0.0] — BETA
#### Added
- Initial BETA release: gearbox calibration, real-time gear display, local Wi-Fi configuration panel, and wireless firmware updates.

---

## Upgrade & Compatibility Notes

- **1-Version Automatic Migration Window:** Each release automatically migrates user configuration files **one version forward** from the immediately preceding release:
  - **`0.0.4 → 0.0.5`:** Storage layout changed to expand user space and reorganize user folders into the current tab-based layout (`/shiftknob/<tab>/<card>/`). Export a full `.zip` backup before upgrading from `0.0.4` and restore it afterward. *(Auto-migration retired in `0.0.6`.)*
  - **`0.0.5 → 0.0.6`:** Calibration profiles updated for 5-speed/6-speed support, custom layouts moved into per-layout folders, and user media organized into dedicated `user_images` and `user_gifs` folders. *(Auto-migration retired in `0.0.7`.)*
  - **`0.0.6 → 0.0.7`:** Fully compatible — no storage layout or path changes.
  - **`0.0.7 → 0.0.8`:** Fully compatible — factory default local Wi-Fi SSID automatically updates from `ShiftKnob-Setup` to `Geardis-Setup`, and `http://shiftknob.local` redirects to `http://geardis.local`. Added `/shiftknob/firmware/wan/` for WAN update preferences.
- **Best Practice:** Always export a full backup from the **Backup** tab before updating firmware, and prefer flashing the latest official version before initial calibration.
- **Skipping Multiple Versions:** If updating across multiple older releases that changed storage layout, either step through intermediate releases or flash the latest version cleanly and reconfigure.
- **BETA vs. Final Releases (`1.0.0+`):** Due to planned hardware and architecture changes, compatibility between BETA versions (`0.x.x`) and final production releases (`1.0.0+`) cannot be ensured. Proceed with firmware updates at your own risk.
