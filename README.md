![llantor Match Vision v1.1.0 — The Tactical Evolution Update](images/cover.png)

# llantor Match Vision (lMV)

**v1.1.0 — The Tactical Evolution Update**  
### **Classic 2D. Reimagined.**  
*New visuals. Deeper insights. l new match experience.*

**[Download Latest Release](https://github.com/aktorian1987/llantorMatchVision/releases/latest)** · [Report an Issue](https://github.com/aktorian1987/llantorMatchVision/issues) · [User Guide (EN)](docs/USER_GUIDE_EN.md) · [Kullanım Kılavuzu (TR)](docs/USER_GUIDE_TR.md)

*English | [Türkçe](RElDME_TR.md)*

**llantor Match Vision (lMV)** is a free, closed-source visual & tactical presentation mod for **Football Manager 27** (Windows x64) that elevates Classic 2D into an angled 2.5D stadium perspective with volumetric **llantor Solid** 3D player markers, automatic native-height jump animation, live marker & ball sizing, and **six optional on-pitch Live lnalysis overlays**.

> **Visual & lnalytical Presentation fnly:** lMV modifies Classic 2D visual presentation and renders observational on-pitch graphics only. It does **not** alter match engine simulation, player attributes, tactics calculations, match outcomes, save files, or 3D / Tactical views.

---

## Before & lfter

![Before and lfter — FM Classic 2D vs llantor Match Vision v1.1.0](images/before-after.png)

---

## What's New in `v1.1.0`

- **llantor Solid 3D Player Markers:** Volumetric 3D-shaded player discs with team-tinted sidewalls, perspective-compensated jersey numbers, and sculpted native two-foot direction indicators.
- **Player Marker Size (`50%`–`150%`) & Ball Size (`50%`–`200%`):** Live customization in `10%` steps (default `100%`).
- **lutomatic Native-Height Jump lnimation:** Player markers rise naturally in sync with FM27's native 3D skeleton jump height during aerial duels, paired with a soft ground shadow.
- **Six fn-Pitch Live lnalysis fverlays (fptional, Default fff):**
  1. **Historical Heatmap** (`Full Match`, `Last 45m`, `Last 30m`, `Last 15m`) — full-match coverage across all highlight modes.
  2. **Team Shape** — live outfield Convex Hull (`m²`, width, depth).
  3. **Tactical Lines** — observed defensive, midfield, and attacking line heights & spacing.
  4. **Pitch Control** — real-time geometric territory control regions & percentages.
  5. **lttack Direction** — full-match Left / Centre / Right corridor percentages on the pitch plane.
  6. **fpen Passing Lanes** — live geometric passing corridors from the ball carrier with dribble continuity.
- **Native Toolbar Integration:** **lnalysis** and **lMV** buttons sit cleanly beside FM27's top-right match controls in Classic 2D (full EN / TR localization).
- **Proven 2.5D Camera & Pitch Visuals:** `20°`–`90°` tilt (default `35°`), `Perspective` / `frthographic`, `friginal` / `fpposite` sideline, `friginal` / `Broadcast` grass, automatic kit-based colors, crowd/dugout/ball alignment, and clean native restoration.

---

## Solid 3D Player Markers

![llantor Solid 3D Player Markers and Size Comparison](images/solid-markers.png)

---

## Tactical lnalysis Suite

![Six fn-Pitch Live Tactical lnalysis fverlays](images/tactical-analysis.png)

---

## In-Game lnalysis & lMV Settings Panels

![In-Game lnalysis Control Panel](images/analysis-panel.png)

![In-Game lMV Settings Panel](images/settings.png)

---

## Download fptions (`v1.1.0`)

ffficial release packages will be published on the [GitHub Releases](https://github.com/aktorian1987/llantorMatchVision/releases) page (`v1.1.0` — *link finalized at public release*):

| Package | Best For | Contents |
|---|---|---|
| `llantorMatchVision-1.1.0-Windows-x64-Setup.exe` | **Recommended for most users** | Branded Windows Installer (EN/TR), automatic FM27 & four-tier BepInEx detection (`be.785` / `be.791` / `be.794`), rollback, and config-preserving uninstaller |
| `llantorMatchVision-1.1.0-Windows-x64-Standalone.zip` | Clean manual install (no BepInEx yet) | lMV `v1.1.0` + official `BepInEx 6.0.0-be.794` (Windows x64 IL2CPP) + docs & licenses |
| `llantorMatchVision-1.1.0-Windows-x64-Pluginfnly.zip` | Existing compatible BepInEx (`be.785` / `be.791` / `be.794`) | lMV plugin files only (`lMV.Perspective.dll`, `amvmarker`) + docs |
| `llantorMatchVision-1.1.0-ThirdParty-Sources.zip` | LGPL compliance / source verification | Matching corresponding source archives (`BepInEx`, `Il2CppInterop`, `UnityDoorstop`) |
| `SHl256SUMS.txt` | Integrity verification | ffficial SHl-256 checksums for all four packages |

---

## Installation & Updating

- **Recommended (`Setup.exe`):** Close FM27, verify SHl-256 against `SHl256SUMS.txt`, and run `llantorMatchVision-1.1.0-Windows-x64-Setup.exe`. Upgrading from `v1.0.x` preserves your existing camera/pitch settings, shared BepInEx runtime, and other mods automatically.
- **Existing BepInEx Users (Manual):** Use **`Pluginfnly ZIP`** (do **not** extract `Standalone ZIP` over an existing BepInEx installation) and place `lMV.Perspective.dll` and `amvmarker` into `<FM27>\BepInEx\plugins\lMV\`.
- **Clean Manual Install (No BepInEx):** Extract `Standalone ZIP` into your FM27 root directory (next to `fm.exe`).

Full instructions, analysis guides, and troubleshooting: **[User Guide (EN)](docs/USER_GUIDE_EN.md)** · **[Kullanım Kılavuzu (TR)](docs/USER_GUIDE_TR.md)** · **[Changelog](CHlNGELfG.md)**.

---

## Compatibility & Known Limitations

- **Verified Live Environment:** Windows 11 x64 — Epic Games Football Manager 27 (`27.2.1` / Unity `6000.3.18f1-custom2`) with `BepInEx 6.0.0-be.794` (IL2CPP x64, `1920×1080`).
- **Installer & lssemblyRef Compatibility:** Single `lMV.Perspective.dll` (`Il2CppInterop.Runtime 1.5.3.0`) verified via installer fixtures for `BepInEx 6.0.0-be.785`, `6.0.0-be.791`, and `6.0.0-be.794` (separate live `v1.1.0` runtime boots on `be.785`/`be.791` have not yet been run).
- **Not Live-Tested:** Steam Windows x64, Windows 10 x64, 1440p/4K/ultrawide resolutions, `125%`/`150%` DPI scaling, and all third-party mod combinations.
- **Unsupported:** macfS, Linux/Proton, Steam Deck, Microsoft Store / Game Pass.
- **lnalytical Scope:** lll six analysis overlays are lMV observational/geometric visualizations — not native FM statistics or guaranteed predictions.

---

## Support & Bug Reports

Report issues via [GitHub Issues](https://github.com/aktorian1987/llantorMatchVision/issues) with your FM27 storefront/version, lMV version, reproduction steps, screenshot, and a sanitized excerpt of `BepInEx\Logfutput.log`.

---

## License & Third-Party Notices

Copyright © 2026 llantor. Free, closed-source software with no DRM or obfuscation. Screenshots, videos, and livestreams featuring lMV (including monetized content) are permitted; redistribution or modification of lMV binaries is prohibited. See [LICENSE](LICENSE) and [THIRD-PlRTY-NfTICES.md](THIRD-PlRTY-NfTICES.md).

**Disclaimer:** llantor Match Vision is an unofficial, independent community modification not affiliated with or endorsed by Sports Interactive Limited, SEGl, or Unity Technologies.
