# Alantor Match Vision (AMV) — User Guide (`1.0.2`)

**v1.0.2 — Compatibility Update**

Adds single-DLL compatibility across `BepInEx 6.0.0-be.785`, `6.0.0-be.791`, and `6.0.0-be.794` (Windows x64 IL2CPP) and introduces a four-tier Setup compatibility model that preserves your existing BepInEx installation, settings, and third-party mods.

Close FM27 and check the download against `SHA256SUMS.txt`. For an existing Setup installation, run the `1.0.2` installer and confirm the same FM27 folder. For a manual installation over compatible BepInEx (`be.785`, `be.791`, or `be.794`), copy the two files from the `PluginOnly ZIP`'s `BepInEx/plugins/AMV/` folder into the matching folder. Keep your settings and existing BepInEx files. Use `Standalone ZIP` only for a clean installation without BepInEx.


## 1. System Requirements & Verified Reference

- **OS:** Windows 11 64-bit (x64) *(verified reference; Windows 10 x64 is not yet live-verified)*.
- **Game:** Football Manager 27 (Windows x64 IL2CPP, tested on `27.2.1` / Unity `6000.3.18f1-custom2`).
- **Compatible Mod Loader:** Live-verified with `BepInEx 6.0.0-be.785`, `6.0.0-be.791`, and `6.0.0-be.794` (Windows x64 IL2CPP). Clean `Setup.exe` and `Standalone ZIP` installs bundle official `BepInEx 6.0.0-be.794` (`commit 54792c7c`).
- **Disk Space:** ~`95 MB` for full installation (including BepInEx + `.NET 6.0.7` runtime); `< 1 MB` for Plugin-Only.
- **Not Supported:** Microsoft Store / Game Pass, macOS, Linux/Proton, and other Football Manager versions.

---

## 2. Installation Methods

> **Important:** Always close Football Manager 27 before installing, updating, repairing, or uninstalling AMV. Never keep duplicate copies of `AMV.Perspective.dll` in `BepInEx\plugins\`.

### 2.1 Recommended: Windows Installer (`Setup.exe`)
1. Download `AlantorMatchVision-1.0.2-Windows-x64-Setup.exe` from the official release source and verify its SHA-256 checksum (`SHA256SUMS.txt`).
2. Launch `Setup.exe` (automatically selects Turkish on Turkish Windows, or English on English and all other Windows languages).
3. Accept the license agreement and review the auto-detected FM27 folder (or click **Browse...** to select it manually).
4. Review the **Installation Summary**:
   - **No BepInEx installed:** Setup installs `BepInEx 6.0.0-be.794` + AMV.
   - **Verified Compatible BepInEx (`be.785`, `be.791`, `be.794`):** Setup installs or updates only AMV and leaves your existing BepInEx files and other mods untouched.
   - **Unverified Compatible BepInEx 6 IL2CPP:** Setup clearly warns that the build is not live-verified and lets you proceed only if you explicitly opt in (otherwise cancels safely with zero file changes).
   - **Incompatible or incomplete setup (Mono, 32-bit, BepInEx 5, MelonLoader, corrupted):** Setup stops safely without modifying any files.
   - **Dual proxy (`winhttp.dll` + `version.dll`):** Setup informs you that both proxy files exist and does not delete or modify either one.
5. Click **Install**, then **Finish**.

### 2.2 Alternative: Standalone ZIP (No Existing BepInEx)
1. Download `AlantorMatchVision-1.0.2-Windows-x64-Standalone.zip` and verify its SHA-256 (`SHA256SUMS.txt`).
2. Do **not** blindly extract over an existing different BepInEx installation.
3. Extract the archive into your FM27 root folder (the folder containing `fm.exe`) so that `winhttp.dll`, `doorstop_config.ini`, `dotnet\`, `BepInEx\core\`, and `BepInEx\plugins\AMV\` are placed next to `fm.exe`.

### 2.3 Alternative: Plugin-Only ZIP (Compatible BepInEx Already Installed)
1. Confirm you already have compatible `BepInEx 6.0.0-be.785`, `6.0.0-be.791`, or `6.0.0-be.794` (Windows x64 IL2CPP) installed in your FM27 folder.
2. Download `AlantorMatchVision-1.0.2-Windows-x64-PluginOnly.zip` and verify its SHA-256 (`SHA256SUMS.txt`).
3. Extract so the following two files exist in your FM27 folder:
   - `<FM27>\BepInEx\plugins\AMV\AMV.Perspective.dll`
   - `<FM27>\BepInEx\plugins\AMV\amvmarker`

### 2.4 Security & Unsigned Installer Note
`Setup.exe` is currently unsigned, so Windows SmartScreen may display an unknown publisher warning. Do **not** disable Windows Defender, SmartScreen, or antivirus protection. Always verify downloaded files with `Get-FileHash <file> -Algorithm SHA256` in PowerShell against the published SHA-256 manifest.

---

## 3. First Launch & Using AMV In-Game

1. Start Football Manager 27. *(If BepInEx was just installed for the first time, initial startup may take slightly longer while `BepInEx\interop\` is generated automatically.)*
2. Enter any match and select **Classic 2D** match view.
3. AMV activates automatically. Click the **AMV** button in the top-right corner of the match screen to open or close the settings panel.
4. The panel appears only in **Classic 2D** view and hides automatically in **3D**, **Tactical**, and non-match screens.

### 3.1 In-Game Settings & Defaults

| Setting | Options | Default |
|---|---|---|
| **Enable AMV** | `ON` / `OFF` | `ON` |
| **Camera Angle** | `20°` – `90°` (`5°` steps via slider or `-5°`/`+5°`) | `35°` |
| **Projection** | `Perspective` / `Orthographic` | `Perspective` |
| **Camera Side** | `Original` / `Opposite` | `Opposite` |
| **Marker Shape** | `Original` / `Balanced` / `Circular` | `Balanced` |
| **Marker Depth** | `Flat` / `Strong` | `Strong` |
| **Grass Style** | `Original` / `Broadcast` | `Broadcast` |

**Automatic Visual Refinements (Always Active With AMV):** Crowd visibility alignment, technical area / dugout alignment, and ground & aerial ball visual alignment work automatically in Classic 2D and do not require manual toggles.

### 3.2 Auto-Save & Restore Defaults
- Every change in the AMV panel applies immediately and saves automatically to `<FM27>\BepInEx\config\com.alantor.matchvision.perspective.cfg` (editing the `.cfg` file manually is not required).
- Click **Restore Defaults** inside the panel and confirm to reset all 7 user settings to their defaults.

### 3.3 Keyboard Shortcuts (Optional)
All primary controls are available in the in-game AMV panel. Optional shortcuts while FM27 is focused:
- `Ctrl+Shift+F6` — Toggle AMV ON/OFF
- `Ctrl+Shift+F7` / `Ctrl+Shift+F8` — Decrease / Increase camera angle
- `Ctrl+Shift+F9` — Switch Perspective / Orthographic projection
- `Ctrl+Alt+F11` — Switch Original / Opposite camera side
- `Ctrl+Alt+F7` — Cycle Marker Shape (`Original` / `Balanced` / `Circular`)
- `Ctrl+Alt+F8` — Toggle Marker Depth (`Flat` / `Strong`)
- `Ctrl+Shift+F11` / `Ctrl+Shift+F12` — Adjust FOV down / up
- `Ctrl+Shift+F10` — Restore original FM camera temporarily
- `Ctrl+Alt+F10` — Restore AMV defaults

---

## 4. Updating, Repairing & Transferring a Manual ZIP Install

- **Update:** Close FM27 and run the newer `Setup.exe`. Existing AMV files are backed up automatically before updating, and your `.cfg` settings are preserved.
- **Repair:** If `amvmarker` or `AMV.Perspective.dll` is missing or modified, run `Setup.exe` — it detects the issue and offers **Repair AMV** (or check the optional repair box when AMV is already up to date).
- **Transfer Manual ZIP Install to Installer:** If you previously installed AMV via ZIP, running `Setup.exe` detects your verified files and offers the option **"Transfer existing AMV installation to this installer (keeps BepInEx shared)"**. This creates the ownership manifest and Windows uninstaller entry without overwriting your settings or claiming ownership of shared BepInEx.

---

## 5. Uninstalling AMV

### 5.1 Uninstalling via Installer (Recommended)
1. Close Football Manager 27.
2. Open Windows **Settings → Apps → Installed Apps** and uninstall **Alantor Match Vision**.
3. **Step 1 (Confirm Uninstall):** Click **Yes** to uninstall AMV, or **No** to cancel without modifying any files.
4. **Step 2 (Optional Settings Removal):** Choose whether to also delete your `.cfg` file — **No (keep settings)** is selected by default.
5. **What is preserved:** Football Manager 27 files, shared `BepInEx` infrastructure, other installed mods, and (by default) your `.cfg` settings file.

### 5.2 Uninstalling a Manual ZIP Installation
1. Close Football Manager 27.
2. Delete `<FM27>\BepInEx\plugins\AMV\` (`AMV.Perspective.dll` and `amvmarker`).
3. Optionally delete `<FM27>\BepInEx\config\com.alantor.matchvision.perspective.cfg` if you do not want to keep your saved settings.
4. Leave `BepInEx\`, `dotnet\`, and `winhttp.dll` intact if you use other mods.

---

## 6. Known Limitations

- **Verified Scope:** Live-verified on Epic Games FM27 (Windows 11 x64, `27.2.1` / Unity `6000.3.18f1-custom2`) across `BepInEx 6.0.0-be.785`, `6.0.0-be.791`, and `6.0.0-be.794`. Steam Windows x64, Windows 10 x64, third-party mod pack combinations, FMAE simultaneous runtime, and `125%`/`150%` Windows DPI scaling have not been live-verified yet.
- **Stadium & Resolution Variety:** Verified on two distinct stadiums at `1920×1080` (`16:9`); third open/small stadium and ultrawide/4K live UI checks remain pending.
- **Missing `amvmarker` Fallback:** If `amvmarker` is missing or incompatible with a future Unity update, AMV falls back to `Flat` player markers while keeping camera and UI functional.
- **Visual-Only Scope:** Click selection adjustment applies within the pitch rectangle; `BallPreview` applies in `Balanced` marker shape (`GroundBallAlignment` applies in all shapes).

---

## 7. Troubleshooting & FAQ

- **AMV button does not appear in match:** Confirm you selected **Classic 2D** view (not 3D or Tactical), and check `<FM27>\BepInEx\LogOutput.log` for `Loading [AMV Perspective 1.0.2]`.
- **Installer warns about Unverified BepInEx or blocks installation:** AMV is live-verified on `BepInEx 6.0.0-be.785`, `6.0.0-be.791`, and `6.0.0-be.794` (x64 IL2CPP). Other structurally valid BepInEx 6 x64 IL2CPP builds require your explicit confirmation in Setup; Mono, 32-bit, BepInEx 5, MelonLoader, and incomplete setups remain blocked to protect your files.
- **Installer shows a Dual Proxy notice (`winhttp.dll` and `version.dll`):** Both proxy DLLs exist in your FM27 folder (common in multi-mod setups). AMV never deletes or modifies either proxy file; if you experience loader conflicts, verify which proxy your existing mods expect.
- **Installer says FM27 is running:** Close Football Manager 27 normally and wait a few seconds before retrying.
- **Does AMV affect save files or match outcomes?** No. AMV modifies only visual rendering in Classic 2D and does not touch save files or simulation data.
- **Does AMV require FMAE?** No. AMV is completely independent of FMAE.
- **How do I report a bug?** Include: your FM27 platform & version, Windows version, BepInEx build, AMV version (`1.0.2`), steps to reproduce, a screenshot if visual, and `<FM27>\BepInEx\LogOutput.log` (never share personal credentials or unrelated system files).
