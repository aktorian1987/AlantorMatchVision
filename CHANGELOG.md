# Changelog — Alantor Match Vision (AMV)

## [1.1.0] — The Tactical Evolution Update

### New Visual Experience
- **Alantor Solid 3D Player Markers:** Introduces volumetric 3D-shaded player discs with team-tinted dark sidewalls, perspective-compensated jersey numbers, and sculpted native two-foot direction indicators. Replaces legacy 2D marker shape and depth presets as the unified AMV marker presentation.
- **Automatic Native-Height Player Jump Animation:** Player discs automatically elevate in real time according to FM27's native 3D skeleton jump height during aerial duels and headers, accompanied by a soft circular ground shadow (automatic whenever AMV is active in Classic 2D; no artificial jumps).

### Tactical Analysis
- **Six Independent On-Pitch Live Analysis Overlays (Default Off):**
  - **Historical Heatmap (`Full Match` / `Last 45m` / `Last 30m` / `Last 15m`):** Full-match player movement density independent of highlight mode, with P98 soft normalization for clear outfield readability.
  - **Team Shape (Convex Hull):** Live geometric footprint (`m²`), team width, and team depth for active outfield players (excluding goalkeepers).
  - **Tactical Lines:** Observed defensive, midfield, and attacking line heights with block length and inter-line distances.
  - **Pitch Control:** Smooth real-time geometric territory control regions with organic boundary contours and team control percentages.
  - **Attack Direction:** Full-match Left / Centre / Right attacking corridor percentages rendered flat on the pitch plane with camera-aware text orientation.
  - **Live Open Passing Lanes:** Up to four live geometric passing corridors from the active ball carrier with dribble possession continuity.

### Customization
- **Player Marker Size (`50%`–`150%`, default `100%`, step `10%`):** Live proportional scaling of Solid discs, direction feet, jersey numbers, jump shadows, and name-label clearance.
- **Ball Size (`50%`–`200%`, default `100%`, step `10%`):** Live match-ball size customization in Classic 2D.

### User Interface
- **Native Toolbar Integration:** **Analysis / Analiz** and **AMV** buttons integrate cleanly beside FM27's native top-right match controls in Classic 2D.
- **Streamlined AMV & Analysis Panels:** Removed legacy Shape/Depth and Solid/Classic toggles; added independent on-pitch analysis panel with per-layer opacity, heatmap time window controls, and one-click defaults restoration (full TR/EN localization).

### Performance & Reliability
- Separated real-time tactical overlays from statistical sampling for smooth frame-rate-independent motion.
- Prewarmed reusable meshes and render pools with zero computation for disabled analysis overlays.
- Clean lifecycle restoration and resource cleanup across highlights, replays, pause, camera switches, and match transitions.

### Compatibility & Installation
- Continues single-DLL `Il2CppInterop.Runtime 1.5.3.0` compatibility across installer-verified `BepInEx 6.0.0-be.785`, `6.0.0-be.791`, and `6.0.0-be.794` (Windows x64 IL2CPP); clean Setup and Standalone installs bundle official `BepInEx 6.0.0-be.794`.
- Seamless upgrade from `v1.0.x` preserving existing camera/pitch preferences, shared BepInEx runtime, and third-party mods while initializing new `v1.1.0` settings safely.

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
