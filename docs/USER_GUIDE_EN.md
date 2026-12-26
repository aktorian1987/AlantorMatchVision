# Alantor Match Vision (AMV) — User Guide (`1.1.0`)

**v1.1.0 — The Tactical Evolution Update**  
*Classic 2D. Reimagined.* — *New visuals. Deeper insights. A new match experience.*

Alantor Match Vision `v1.1.0` introduces volumetric **Alantor Solid** 3D player markers, live **Player Marker Size** (`50%`–`150%`) and **Ball Size** (`50%`–`200%`) controls, automatic native-height **Player Jump Animation** with soft ground shadows, native top-right toolbar integration, and **six optional on-pitch Live Analysis overlays**.

> **Visual & Analytical Presentation Only:** AMV modifies Classic 2D visual presentation and renders observational on-pitch graphics only. It does **not** alter match engine simulation, player attributes, tactics calculations, match outcomes, or save files.

---

## 1. System Requirements & Verified Compatibility

- **Operating System:** Windows 11 64-bit (`x64`) *(verified live reference; Windows 10 `x64` has not been live-tested)*.
- **Game:** Football Manager 27 (`Windows x64` IL2CPP, tested on Epic Games `27.2.1` / Unity `6000.3.18f1-custom2`).
- **Mod Loader (`BepInEx 6` IL2CPP x64):**
  - **Installer VerifiedCompatible Builds:** `BepInEx 6.0.0-be.785`, `6.0.0-be.791`, and `6.0.0-be.794` (Windows x64 IL2CPP). Clean `Setup.exe` and `Standalone ZIP` installs bundle official `BepInEx 6.0.0-be.794` (`commit 54792c7c`).
  - **Compile & AssemblyRef Compatibility:** `AMV.Perspective.dll` targets pinned `Il2CppInterop.Runtime 1.5.3.0` references.
  - **Live vs. Fixture Distinction:** Final `v1.1.0` Setup upgrade and `v1.1.0-rc.1` (behaviorally identical) live match runtime have been verified on **Epic Games FM27 (Windows 11 x64) with `BepInEx 6.0.0-be.794`**. `be.785` and `be.791` compatibility for `v1.1.0` is verified via installer fixtures and pinned `AssemblyRef` checks (and previously live-verified in `v1.0.2`), not yet separately live-booted with the `v1.1.0` binary.
  - **Not Live-Tested:** Steam Windows x64, Windows 10 x64, ultrawide/1440p/4K resolutions, `125%`/`150%` DPI scaling, and all third-party mod combinations.
- **Unsupported Platforms:** macOS, Linux/Proton, Steam Deck, Microsoft Store / Game Pass, and other Football Manager versions.
- **Disk Space:** ~`95 MB` for clean Standalone/Setup install (including BepInEx + `.NET 6.0.7` runtime); `< 1 MB` for Plugin-Only.

---

## 2. Installation, Updating & Uninstallation

> **Important:** Always close Football Manager 27 completely before installing, updating, repairing, or uninstalling AMV. Never leave duplicate copies of `AMV.Perspective.dll` inside `BepInEx\plugins\`.

### 2.1 Recommended: Windows Installer (`Setup.exe`)
1. Close Football Manager 27.
2. Obtain `AlantorMatchVision-1.1.0-Windows-x64-Setup.exe` from the official release page and verify its SHA-256 hash against `SHA256SUMS.txt`.
3. Run `Setup.exe` (automatically launches in Turkish on Turkish Windows, or English on English and other languages).
4. Review the auto-detected FM27 directory (Epic Games / Steam detection supported; or click **Browse...** to choose manually).
5. Review the **Installation Summary**:
   - **No BepInEx installed:** Installs official `BepInEx 6.0.0-be.794` + AMV `v1.1.0`.
   - **Verified Compatible BepInEx (`be.785`, `be.791`, `be.794`):** Installs or updates **only AMV**; existing BepInEx files, `.cfg` settings, and third-party mods remain untouched.
   - **Unverified BepInEx 6 IL2CPP:** Displays a clear warning and requires explicit opt-in confirmation (cancels safely by default).
   - **Incompatible or incomplete loader (Mono, 32-bit, BepInEx 5, MelonLoader, corrupted):** Safely blocked with zero file changes.
   - **Dual proxy (`winhttp.dll` + `version.dll`):** Displays an advisory without modifying or deleting either file.
6. Click **Install**, then **Finish**.

### 2.2 Alternative: Standalone ZIP (Clean Install Without BepInEx)
1. Download `AlantorMatchVision-1.1.0-Windows-x64-Standalone.zip` and verify its SHA-256 hash (`SHA256SUMS.txt`).
2. **Do not** extract `Standalone ZIP` over an existing BepInEx installation — use `PluginOnly ZIP` or `Setup.exe` instead.
3. Extract into your FM27 root directory (next to `fm.exe`) so that `winhttp.dll`, `doorstop_config.ini`, `dotnet\`, `BepInEx\core\`, and `BepInEx\plugins\AMV\` sit alongside `fm.exe`.

### 2.3 Alternative: Plugin-Only ZIP (Compatible BepInEx Already Installed)
1. Confirm compatible `BepInEx 6.0.0-be.785`, `6.0.0-be.791`, or `6.0.0-be.794` (Windows x64 IL2CPP) is already installed.
2. Download `AlantorMatchVision-1.1.0-Windows-x64-PluginOnly.zip` and verify its SHA-256 hash (`SHA256SUMS.txt`).
3. Extract so these two files are placed at:
   - `<FM27>\BepInEx\plugins\AMV\AMV.Perspective.dll`
   - `<FM27>\BepInEx\plugins\AMV\amvmarker`

### 2.4 Updating From Earlier AMV Versions (`v1.0.0` / `v1.0.1` / `v1.0.2`)
- Close FM27 and run `AlantorMatchVision-1.1.0-Windows-x64-Setup.exe` (or replace the two files in `BepInEx\plugins\AMV\` from `PluginOnly ZIP`).
- Your existing camera angle, projection, camera side, grass style, and AMV enabled state are preserved automatically.
- New `v1.1.0` settings initialize safely to their defaults (`Player Marker Size: 100%`, `Ball Size: 100%`, all six analysis overlays `Off`). Legacy `Shape` and `Depth` keys no longer affect the new Solid markers.

### 2.5 SHA-256 Verification & Unsigned Installer Note
`Setup.exe` is not digitally signed, so Windows SmartScreen may show an unknown publisher prompt. Do **not** disable Windows Defender or SmartScreen. Always verify downloaded files in PowerShell:
```powershell
Get-FileHash .\AlantorMatchVision-1.1.0-Windows-x64-Setup.exe -Algorithm SHA256
```
Compare the output against `SHA256SUMS.txt`.

### 2.6 Uninstallation
- **Via Installer (Recommended):** Open Windows **Settings → Apps → Installed Apps → Alantor Match Vision** → **Uninstall**. Confirm uninstall; deleting your `.cfg` file is a separate opt-in prompt (**No / Keep settings** by default). FM27 files, shared BepInEx, and other mods are never removed.
- **Manual ZIP:** Delete `<FM27>\BepInEx\plugins\AMV\`. Leave shared `BepInEx\`, `dotnet\`, and `winhttp.dll` intact if you use other mods.

---

## 3. AMV Settings Panel

In Classic 2D match view, two native-styled buttons appear beside FM27's top-right match controls: **Analysis** and **AMV**. Both hide automatically in 3D, Tactical, and non-match screens.

| Setting | Range / Options | Default |
|---|---|---|
| **Enable AMV** | `ON` / `OFF` | `ON` |
| **Camera Angle** | `20°` – `90°` (`5°` steps) | `35°` |
| **Projection** | `Perspective` / `Orthographic` | `Perspective` |
| **Camera Side** | `Original` / `Opposite` | `Opposite` |
| **Player Marker Size** | `50%` – `150%` (`10%` steps, 11 steps) | `100%` |
| **Ball Size** | `50%` – `200%` (`10%` steps) | `100%` |
| **Grass Style** | `Original` / `Broadcast` | `Broadcast` |

### Automatic Features (No Toggle Needed)
- **Alantor Solid 3D Player Markers:** Volumetric 3D discs with team-tinted dark sidewalls, perspective-compensated jersey numbers, and sculpted native two-foot direction indicators are active automatically whenever AMV is enabled.
- **Automatic Kit-Based Colors:** Outfield players, goalkeepers, and bench substitutes automatically match their active match kits with clash protection and readable number contrast. Referees and staff keep native FM27 colors.
- **Automatic Native-Height Jump Animation:** Player discs elevate in real time according to FM27's native 3D skeleton jump height during aerial duels and headers, accompanied by a soft circular ground shadow. No artificial jumps are generated.
- **Automatic Visual Alignments:** Crowd visibility alignment, dugout / technical area alignment, and ground & aerial ball alignment operate automatically.

### Auto-Save & Restore Defaults
- Every adjustment applies live during the match and saves automatically to `<FM27>\BepInEx\config\com.alantor.matchvision.perspective.cfg`.
- Click **Restore Defaults** inside the AMV panel to reset all AMV visual settings to their defaults.

---

## 4. On-Pitch Live Analysis Panel

Click **Analysis** on the top-right match toolbar to open the independent Live Analysis panel. All six overlays default to **Off**, can be toggled independently, include per-layer **Opacity** controls, and can be reset via **Restore Analysis Defaults**.

> **Important Analytical Note:** All six layers are observational or geometric visualizations computed by AMV from live/historical FM27 match coordinates and commentary events. They are **not** official Football Manager native statistics, hidden tactical instructions, or guaranteed outcome predictions, and never read future match simulation data.

### 4.1 Historical Heatmap (`Full Match` / `Last 45m` / `Last 30m` / `Last 15m`)
- **What it shows:** Cumulative on-pitch player presence density for Home, Away, or Both teams, rendered directly on the pitch using P98 soft normalization so goalkeeper density does not wash out outfield movement zones.
- **Data scope:** Captures **full match history** from kickoff to the current revealed match clock regardless of highlight mode (Key, Extended, Comprehensive, or Full Match) — even if the overlay is opened mid-match.
- **Time window:** Switch between **Full Match** (default), **Last 45m**, **Last 30m**, and **Last 15m** (measured in match minutes). Early in a match or when data is still accumulating, available elapsed minutes are shown transparently.

### 4.2 Team Shape (Convex Hull)
- **What it shows:** The live geometric polygon enclosing each team's active outfield players (goalkeepers, substitutes, referees, and staff excluded), with live enclosed area (`m²`), width, and depth.
- **How to read it:** Shows team compactness and spread in real time. It represents geometric player footprint — not possession or territory control.

### 4.3 Tactical Lines
- **What it shows:** Live observed defensive, midfield, and attacking line heights perpendicular to attacking direction, along with overall team block length and inter-line distances.
- **How to read it:** Dynamically groups players by current pitch coordinates without forcing fixed formations (like 4-4-2 or 4-3-3). Represents observed positional lines, not hidden FM tactical instructions.

### 4.4 Pitch Control
- **What it shows:** Smooth real-time geometric territory control regions for Home (warm red) and Away (cool blue/cyan) with organic boundary contours, cross-hatching, and live control percentages.
- **How to read it:** Estimates which team's players are geometrically closer/better positioned to control each pitch zone at the current moment.

### 4.5 Attack Direction
- **What it shows:** Full-match Left / Centre / Right attacking corridor percentages rendered flat on the pitch plane with subtle dashed direction arrows.
- **Data scope:** Uses revealed FM27 match commentary events combined with historical ball positions and half-time direction normalization across all highlight modes. If insufficient attacking samples have occurred early in a match, a compact waiting indicator is shown instead of misleading percentages.

### 4.6 Live Open Passing Lanes
- **What it shows:** Up to four live geometric passing corridors from the current ball carrier to open teammates, with dribble possession continuity so lines remain stable while carrying the ball.
- **How to read it:** Visualizes geometric lane openness based on opponent proximity to each pass segment. It is **not** a pass-success probability or an FM match-engine decision predictor; lines hide automatically when the ball is loose, in flight, out of play, or contested.

---

## 5. Troubleshooting

- **AMV or Analysis button does not appear:** Confirm you are inside a match using **Classic 2D** view (not 3D or Tactical), and verify `BepInEx\plugins\AMV\AMV.Perspective.dll` exists only once.
- **Wrong match view:** Switch the in-match camera selector to **Classic 2D**.
- **Incompatible or missing BepInEx:** Run `Setup.exe` to inspect your FM27 folder; install official `BepInEx 6.0.0-be.794` on a clean game or verify you are on `be.785` / `be.791` / `be.794` x64 IL2CPP.
- **Potential conflicts with other mods:** AMV does not modify other plugins or shared BepInEx files. If another visual/UI mod conflicts, test temporarily with only AMV enabled to isolate the cause.
- **Analysis layer shows no data yet:** Early in a match (e.g., before the first attacking event or during kickoff), Attack Direction or Historical Heatmap may briefly wait for sufficient revealed match data.
- **Performance sensitivity:** Each of the six analysis overlays is independent and performs zero computation when disabled. If your system experiences frame drops, turn off unused analysis overlays individually.
- **Safe reinstall or repair:** Close FM27 and run `Setup.exe` again to repair or verify `AMV.Perspective.dll` and `amvmarker` without losing settings.
- **Reporting an issue:** Open an issue on [GitHub Issues](https://github.com/aktorian1987/AlantorMatchVision/issues) with your FM27 version/storefront, AMV version, steps to reproduce, screenshot, and a sanitized excerpt of `BepInEx\LogOutput.log` (personal paths removed).
