# Geardis knob — User Guide & Official Releases

**Author:** `marwan2041` | **Contact:** marwan2000@wp.pl  
**Official Repository:** https://github.com/marwan2041/Geardis

Welcome to the official **Geardis** repository — the home for official firmware releases, user guides, and configuration resources for the **Geardis knob**.  
The **Geardis knob** is an electronic round-display shift knob that detects lever position, stores your gearbox calibration, and displays the active gear in real time. It includes a built-in Wi-Fi web panel for customizing Startup screens, transitions, and Gearshift Layouts, as well as configuration backups and wireless firmware updates.

---

## Contents of This Repository

- **`README.md`** — Quick start guide, recovery basics, and license overview.
- **`LAYOUT_GUIDE.md`** — Complete guide and copy-paste templates for authoring custom layouts on a computer.
- **`CHANGELOG.md`** — User-facing release history and compatibility notes.
- **`LICENSE.md`** — Full **Geardis Proprietary End-User Firmware License (All Rights Reserved)**.
- **`THIRD_PARTY_LICENSES.md`** — Required open-source third-party notices for BETA builds.
- *(This repository distributes **official compiled firmware releases only** via GitHub Releases, along with documentation and user resources. Source files are not published here.)*

---

## Quick Start & Basic Usage

1. **Power On & Connect:**
   - Power the **Geardis knob** and connect to its local setup Wi-Fi network **`Geardis-Setup`**.
   - Open **`http://geardis.local`** (or **`http://192.168.4.1`**) in your browser. *(Legacy `http://shiftknob.local` redirects automatically to `http://geardis.local`.)*
2. **Initial Password Setup:**
   - Choose either **Web Access Password** (recommended — protects the web panel) or **Wi-Fi Network Password (WPA2)**.
3. **Gearbox Calibration (`Calibration Maps` tab):**
   - Select your gearbox type (**5-Speed** or **6-Speed**), start calibration, and **follow the instructions displayed on the knob screen**.
   - You can store multiple calibration profiles and export or import them directly through the web panel.
4. **Customize Your Display (`Setup` tab):**
   - **Startup:** Select or design your startup screen, choose a transition effect, and adjust timing. Transition settings save automatically.
   - **Gearshift Layout:** Choose a factory default layout or build your own custom layout using the built-in editor (text, shapes, colors, images, animations, masks, and gear display). Want to create or edit layouts directly on your computer? See **[`LAYOUT_GUIDE.md`](LAYOUT_GUIDE.md)**.
   - **Display Settings:** Adjust display brightness and screen centering alignment.
5. **Backups & Updates (`Backup` & `Firmware Update` tabs):**
   - Use the **Backup** tab to export or restore full configuration backups (`.zip`), or manage individual saved configuration folders.
   - Use the **Firmware Update** tab to install official firmware releases wirelessly — either directly over **WAN** (Step-by-Step with automatic rollback protection, Latest, or optional Auto-update on boot when connected to an external Wi-Fi network) or manually via a downloaded `.bin` file from GitHub Releases. Always review [`CHANGELOG.md`](CHANGELOG.md) before upgrading across multiple versions.

---

## Safe Mode & Recovery

- **Automatic Safe Mode:** If a custom Startup or Gearshift Layout fails to load properly, the knob automatically switches the active screen back to factory defaults while keeping all your saved layouts, media, and calibrations intact.
- **Recovery Commands:** Basic recovery commands (`pass reset` to clear the access password, or restoring default settings) are available in the **Device Status** console (type `help` to view available recovery options).
- **Firmware Downgrades:** Downgrading to an older firmware version is **not officially supported** and is performed at your own risk.

---

## License & Development Note

The **Geardis knob** firmware is proprietary software (**All Rights Reserved**, Copyright © 2026 `marwan2041`) governed by Polish law — full terms, hardware/anti-clone/anti-reverse-engineering restrictions, and personal re-housing rules are defined in **[`LICENSE.md`](LICENSE.md)**. Copyright claims apply solely to original Geardis application code; separate open-source libraries are disclosed in **[`THIRD_PARTY_LICENSES.md`](THIRD_PARTY_LICENSES.md)**. You are freely permitted to create, edit, and share your own custom layouts, configuration setups, and backup archives (third-party backups are used at your own risk).

*Development Note:* **Geardis knob** is an independent, one-person hardware project. AI coding assistants (**Google Gemini** and **Antigravity**) were used as development tools to help write and refactor parts of the code and documentation — all product design, firmware architecture, features, and hardware testing are directed and authored by `marwan2041`. Under Google's applicable Terms of Service, Google claims no ownership over generated output, and all rights to the resulting Geardis firmware and project remain with the author.
