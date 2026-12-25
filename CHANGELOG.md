# Changelog — Alantor Match Vision (AMV)

## [1.0.2] — Compatibility Update

### Cross-Version BepInEx Compatibility (Single DLL)
- **Single Plugin DLL Across BepInEx 6 IL2CPP Builds:** `AMV.Perspective.dll` now targets pinned `Il2CppInterop.Runtime 1.5.3.0` compile-time references with SHA-256 build verification, enabling a single AMV DLL to load cleanly on `BepInEx 6.0.0-be.785`, `6.0.0-be.791`, and `6.0.0-be.794` (Windows x64 IL2CPP) without modifying existing BepInEx runtime files.

### Four-Tier Installer Compatibility & Mod Preservation
- **Verified Compatible (`be.785`, `be.791`, `be.794`):** Setup automatically recognizes verified official BepInEx 6 IL2CPP builds and installs or updates only AMV while keeping your existing BepInEx files, configuration, and third-party mods untouched.
- **Unverified Compatible Opt-In:** For other structurally valid BepInEx 6 x64 IL2CPP builds meeting the runtime prerequisites, Setup displays a clear warning and allows proceeding only with explicit user confirmation (defaulting to cancel).
- **Safe Blocking:** Mono, 32-bit, BepInEx 5, MelonLoader, and incomplete/corrupted installations remain blocked without touching game files.
- **Dual Proxy Advisory:** Detects when both `winhttp.dll` and `version.dll` are present and informs the user without deleting or modifying either file.
- **Clean Install Default Unchanged:** Clean `Setup.exe` and `Standalone ZIP` installs continue to bundle official `BepInEx 6.0.0-be.794`.

### Verified Platform Scope
- Live-verified on **Windows 11 x64 — Epic Games Football Manager 27** (`27.2.1` / Unity `6000.3.18f1-custom2`) across `BepInEx 6.0.0-be.785`, `6.0.0-be.791`, and `6.0.0-be.794`.
- Steam Windows x64, Windows 10 x64, and third-party mod pack combinations have not been live-tested in this release.

## [1.0.1] — Hotfix

Fixed an issue where certain native Classic 2D zoom levels could prevent AMV from activating or returning after match highlights, causing both the 2.5D perspective and the AMV settings button to disappear.

## [1.0.0] — 2026-12-23

**Classic 2D. Reimagined.** — First public release of **Alantor Match Vision** for **Football Manager 27** (Windows x64).

### Highlights
- **Angled 2.5D Classic 2D Camera:** Adjustable `20°`–`90°` tilt (default `35°`), `Perspective` and `Orthographic` projections, `Original` and `Opposite` sideline views, and automatic pitch framing with roof-clip protection.
- **Volumetric Player Markers & Automatic Kit-Based Colors:** `Original`, `Balanced`, and `Circular` marker shapes with `Flat` and `Strong` depth shading (`AMV/Marker` URP shader). Automatic kit-based colors for player and substitute markers (outfield players, goalkeepers, and bench substitutes automatically match their active match kits with deterministic clash protection and WCAG number contrast; no new setting or user action required). Referees, managers, and medical staff retain native FM27 colors.
- **Broadcast-Style Pitch Visuals:** Switchable `Original` and `Broadcast` grass appearance with original FM27 pitch lines preserved.
- **Automatic Visual Alignment:** Automatic crowd visibility alignment, technical area / dugout alignment, and ground & aerial ball visual alignment in Classic 2D. Full render-only `Begin → End` restoration when AMV is disabled or switching to 3D / Tactical views.
- **Branded In-Game Settings Panel (TR / EN):** Live in-match **AMV** panel with embedded horizontal Alantor Match Vision logo, 7 user controls, automatic config saving, one-click Restore Defaults, and automatic game-language detection (Turkish → TR; English and all other languages → EN).
- **Distribution Packages:**
  - Windows Installer (`AlantorMatchVision-1.0.0-Windows-x64-Setup.exe`) with branded dark TR/EN wizard, automatic FM27/BepInEx detection, transaction rollback, file ownership manifest, and config-preserving uninstaller.
  - Portable `Standalone ZIP`, `Plugin-Only ZIP`, and matching `ThirdParty-Sources.zip`.

### Verified Platform
- Verified on **Windows x64 — Epic Games Football Manager 27** (Unity `6000.3.18f1-custom2`, `BepInEx 6.0.0-be.794` IL2CPP).
- Steam Windows x64, FMAE simultaneous use, 125%/150% DPI, and non-16:9 displays have not been live-tested in this release.

---

## [1.0.0-rc.3] — 2026-12-23

- Added automatic kit-based colors for player and substitute markers (no new setting or user action required).
- Completed H.6 final release validation (`RC2 → RC3` upgrade, isolated Standalone & PluginOnly verification, uninstaller ownership safety, multi-match live validation with `0` AMV errors).

## [1.0.0-rc.2] — 2026-12-22

- Integrated the approved horizontal Alantor Match Vision logo into the in-game AMV settings panel header via embedded PNG resource with transparent alpha and automatic typographic fallback.
- Integrated approved Alantor Match Vision artwork and multi-resolution `AMV_Icon.ico` into the Windows Setup and Uninstall wizards (TR/EN) and fixed localized uninstaller dialog title.

## [1.0.0-rc.1] — 2026-12-22

- Initial release candidate with single version authority, portable ZIP packages, Windows Inno Setup installer/uninstaller, TR/EN documentation, and third-party license notices.
