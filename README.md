![Alantor Match Vision — Classic 2D. Reimagined.](images/cover.png)

# Alantor Match Vision (AMV)

**v1.0.1**

Fixed an issue where certain native Classic 2D zoom levels could prevent AMV from activating or returning after match highlights, causing both the 2.5D perspective and the AMV settings button to disappear.

Close FM27 and check the download against `SHA256SUMS.txt`. For an existing Setup installation, run the 1.0.1 installer and confirm the same FM27 folder. For a manual installation, copy the two files from the PluginOnly ZIP's `BepInEx/plugins/AMV/` folder into the matching folder. Keep your settings and existing BepInEx files. Use Standalone only for a clean installation without BepInEx.


### **Classic 2D. Reimagined.**

**[Download Latest Release (`v1.0.1`)](https://github.com/aktorian1987/AlantorMatchVision/releases/latest)** · [Report an Issue](https://github.com/aktorian1987/AlantorMatchVision/issues)

*English | [Türkçe](README_TR.md)*

**Alantor Match Vision (AMV)** is a free, closed-source visual mod for **Football Manager 27** (Windows x64) that transforms the Classic 2D match camera into an angled 2.5D stadium perspective with volumetric player markers, automatic kit-based player and substitute colors, broadcast-style pitch visuals, and a live in-game settings panel.

> **Visual-Only Mod:** AMV only modifies rendering and presentation in Classic 2D. It does **not** alter match engine calculations, player positions, tactics, simulation outcomes, save files, or 3D / Tactical views.

---

## Before & After

![Alantor Match Vision Before and After Comparison](images/before-after.png)

---

## Key Features

- **Angled 2.5D Stadium Camera (`20°`–`90°`):** Adjustable camera tilt (default `35°`), **Perspective** and **Orthographic** projections, **Original** and **Opposite** sideline views, and automatic pitch framing with roof-clip protection.
- **Volumetric Player Markers & Automatic Kit-Based Colors:** Choose **Original**, **Balanced**, or **Circular** marker shapes with **Flat** or **Strong** depth shading. Outfield players, goalkeepers, and bench substitutes automatically adopt their active match kit colors with clash protection and readable number contrast — no extra settings or manual configuration required. Referees, managers, and medical staff retain native FM27 colors.
- **Broadcast-Style Pitch Appearance:** Switch between **Original** and **Broadcast** grass visuals while preserving native FM27 pitch lines.
- **Automatic Visual Alignment:** Built-in stadium crowd visibility alignment, dugout / technical area alignment, and refined visual ground & aerial ball alignment in Classic 2D.
- **Non-Modal In-Game Settings Panel (EN / TR):** Adjust all settings live during a match with auto-save, one-click **Restore Defaults**, and automatic game-language detection (Turkish → TR; English and all other languages → EN).
- **Clean Native Restoration:** Disabling AMV or switching to 3D / Tactical views cleanly restores native FM27 rendering.

---

## In-Game Settings Panel

![Alantor Match Vision In-Game Settings Panel](images/settings.png)

---

## Visual Detail Comparison

![Alantor Match Vision Visual Detail Comparison](images/visual-details.png)

---

## Download Options (`v1.0.1`)

All official release packages are provided on the [Releases (`v1.0.1`)](https://github.com/aktorian1987/AlantorMatchVision/releases/tag/v1.0.1) page (`Alantor Match Vision 1.0.1`):

| Package | Best For | Contents |
|---|---|---|
| `AlantorMatchVision-1.0.1-Windows-x64-Setup.exe` | **Recommended for most users** | Branded Windows Installer (EN/TR) with automatic FM27 & BepInEx detection, transaction rollback, and config-preserving uninstaller |
| `AlantorMatchVision-1.0.1-Windows-x64-Standalone.zip` | Portable manual install (no BepInEx yet) | AMV plugin + `BepInEx 6.0.0-be.794` (Windows x64 IL2CPP) + documentation & licenses |
| `AlantorMatchVision-1.0.1-Windows-x64-PluginOnly.zip` | Users who already have compatible BepInEx | AMV plugin files only (`AMV.Perspective.dll`, `amvmarker`) + documentation |
| `AlantorMatchVision-1.0.1-ThirdParty-Sources.zip` | LGPL compliance / open-source verification | Matching corresponding source archives for bundled LGPL components (`BepInEx`, `Il2CppInterop`, `UnityDoorstop`) |
| `SHA256SUMS.txt` | Integrity verification | Official SHA-256 checksums for all `v1.0.1` release files |

---

## Installation & Uninstallation

### Option 1 — Windows Installer (Recommended)
1. Close Football Manager 27 if it is running.
2. Run `AlantorMatchVision-1.0.1-Windows-x64-Setup.exe`.
3. Follow the installer wizard (automatically detects FM27 and existing BepInEx, or lets you choose your FM27 folder manually).
4. Launch FM27, enter a match in **Classic 2D**, and click the **AMV** button in the top-right corner to adjust settings.

### Option 2 — Portable ZIP (`Standalone` or `PluginOnly`)
1. Close Football Manager 27.
2. **Do not** extract `Standalone ZIP` directly over an existing BepInEx installation. If you already have compatible `BepInEx 6.0.0-be.794` installed, use **`PluginOnly ZIP`** instead.
3. Extract the chosen ZIP archive directly into your Football Manager 27 installation directory (where `fm.exe` is located).
4. Launch FM27 and switch to **Classic 2D**.

### Uninstallation
- **Installer:** Uninstall via Windows *Apps & Features* (`Alantor Match Vision 1.0.1`). Your settings file (`com.alantor.matchvision.perspective.cfg`), FM27 files, shared BepInEx runtime, and other mods are preserved by default. Deleting your configuration file is an explicit, opt-in second step.
- **Manual ZIP:** Remove only the `BepInEx\plugins\AMV\` folder. Keep the shared `BepInEx` infrastructure, other mods, and configuration files intact.

For full controls, keyboard shortcuts, and troubleshooting, see the [User Guide (EN)](docs/USER_GUIDE_EN.md) or [Kullanım Kılavuzu (TR)](docs/USER_GUIDE_TR.md).

---

## Verified Compatibility

- **Verified Environment:** **Windows 11 x64** — **Epic Games Football Manager 27** (`BepInEx 6.0.0-be.794` IL2CPP x64, Direct3D 11, `1920×1080` `16:9`).
- **Not Live-Tested:**
  - **Operating Systems / Storefronts:** Windows 10 x64, Steam Windows x64.
  - **Display Resolutions:** `1440p` and `4K` displays.
  - **Aspect Ratios:** Non-`16:9` aspect ratios (e.g., `21:9` ultrawide).
  - **Other Configurations:** Simultaneous live use alongside FMAE, and `125%`/`150%` Windows DPI scaling.
  - No guaranteed compatibility claim is made for untested environments.
- **Unsupported Platforms:** macOS, Linux, and Steam Deck are not supported.

---

## Known Limitations

- `Strong` volumetric marker shading requires the bundled `amvmarker` AssetBundle; if missing or unreadable, AMV safely falls back to `Flat` shading.
- `BallPreview` alignment applies in `Balanced` marker shape mode (`GroundBall` visual grounding applies across all shapes).
- Player click-selection correction is scoped to the pitch rectangle; clicks outside the pitch are passed through unmodified.
- Live testing covered Epic Games Windows x64 at 1920×1080; edge cases on untested display resolutions, custom stadium geometries, or other storefronts may vary.

---

## Support & Bug Reports

If you encounter a bug or visual issue, please report it via [GitHub Issues](https://github.com/aktorian1987/AlantorMatchVision/issues) and include:

- **FM27 version and storefront** (e.g., Epic Games or Steam).
- **AMV version** (shown in the bottom-left of the in-game AMV panel).
- **Description of the issue and steps to reproduce**.
- **Relevant screenshot** and a **sanitized excerpt of `BepInEx\LogOutput.log`** (with any personal paths or usernames removed), if applicable.

---

## License & Third-Party Notices

- **Alantor Match Vision** is **Copyright © 2026 Alantor**. Free closed-source software with no DRM or obfuscation.
- Screenshots, videos, and livestreams featuring AMV (including monetized and sponsored content) are explicitly permitted. Unauthorized resale, repackaging, mirroring, or distribution of modified AMV binaries is prohibited. See [LICENSE](LICENSE) for full terms.
- Bundled open-source components (`BepInEx`, `Il2CppInterop`, `UnityDoorstop`, `HarmonyX`, `MonoMod`, and runtime libraries) remain governed by their respective open-source licenses. See [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md) and `AlantorMatchVision-1.0.1-ThirdParty-Sources.zip` in the `v1.0.1` Release.

---

## Disclaimer

Alantor Match Vision is an independent, unofficial community modification. It is **not** developed by, affiliated with, endorsed by, or connected to **Sports Interactive Limited**, **SEGA**, or **Unity Technologies**. *Football Manager* and *Sports Interactive* are trademarks of Sports Interactive Limited. No original Football Manager game files are distributed in this repository or its releases.
