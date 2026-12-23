================================================================================
ALANTOR MATCH VISION (AMV) — THIRD-PARTY SOFTWARE NOTICES (1.0.0)
================================================================================

PACKAGE SCOPE:
- Plugin-Only ZIP: Contains ONLY AMV.Perspective.dll and amvmarker; does NOT
  bundle third-party binaries.
- Standalone ZIP & Windows-x64-Setup.exe: Bundle the unmodified official
  BepInEx 6.0.0-be.794 (Windows x64 IL2CPP) distribution and its embedded
  .NET 6.0.7 runtime.

LGPL-2.1 / LGPL-3.0 COMPLIANCE & CORRESPONDING SOURCE ARCHIVES:
AMV (AMV.Perspective.dll) is dynamically loaded as a separate plugin assembly
by BepInEx at runtime. Users remain free to inspect, modify, relink, or replace
BepInEx, UnityDoorstop, and Il2CppInterop with compatible versions.
Verbatim upstream license texts are provided in the LICENSES/ directory.
Matching corresponding source archives for the bundled LGPL components are
packaged in:
  AlantorMatchVision-1.0.0-ThirdParty-Sources.zip
(distributed alongside the official v1.0.0 GitHub Release).

--------------------------------------------------------------------------------
VERIFIED THIRD-PARTY COMPONENTS (STANDALONE ZIP & SETUP.EXE)
--------------------------------------------------------------------------------
1. BepInEx (Core, Preloader.Core, Unity.Common, Unity.IL2CPP)
   Version: 6.0.0-be.794+54792c7c5050542a8ae33ff1b4039c49a1fcf99f
   License: LGPL-2.1 (LICENSES/BepInEx-LGPL-2.1.txt)
   Copyright: Copyright (c) 2022 BepInEx Team
   Source: https://github.com/BepInEx/BepInEx/tree/54792c7c5050542a8ae33ff1b4039c49a1fcf99f

2. Il2CppInterop (Common, Generator, HarmonySupport, Runtime)
   Version: 1.6.0-ci.1191+0d422e3339dc68af78ed8c34361f551bf91717b7
   License: LGPL-3.0 (LICENSES/Il2CppInterop-LGPL-3.0.txt — includes GPL-3.0 text)
   Source: https://github.com/BepInEx/Il2CppInterop/tree/0d422e3339dc68af78ed8c34361f551bf91717b7

3. UnityDoorstop (winhttp.dll, doorstop_config.ini, .doorstop_version)
   Version: 4.3.0
   License: LGPL-2.1 (LICENSES/UnityDoorstop-LGPL-2.1.txt)
   Source: https://github.com/NeighTools/UnityDoorstop/tree/v4.3.0

4. HarmonyX (0Harmony.dll) — 2.10.2 | MIT (LICENSES/HarmonyX-MIT.txt)
   Copyright (c) BepInEx 2022 | https://github.com/BepInEx/HarmonyX

5. MonoMod (RuntimeDetour 22.07.31.01, Utils, Backports 1.1.2, ILHelpers)
   MIT (LICENSES/MonoMod-MIT.txt) | Copyright 2022-2024 0x0ade, DaNike

6. Mono.Cecil (.dll, .Mdb, .Pdb, .Rocks) — 0.11.4.0 | MIT (LICENSES/Mono.Cecil-MIT.txt)
   Copyright (c) 2008-2018 Jb Evain | https://github.com/jbevain/cecil

7. Cpp2IL Suite (Cpp2IL.Core, LibCpp2IL, StableNameDotNet, WasmDisassembler, Disarm)
   2022.1.0-development.1772+e57e5d5 | MIT (LICENSES/Cpp2IL-MIT.txt)
   Copyright (c) Samboy063 2019-2026 | https://github.com/SamboyCoding/Cpp2IL

8. AsmResolver (.dll, .DotNet, .PE, .PE.File) — 6.0.1+5aa06293 | MIT (LICENSES/AsmResolver-MIT.txt)
   Copyright (c) Washi 2016-2026 | https://github.com/Washi1337/AsmResolver

9. AssetRipper (CIL 1.3.2+eee7febc, Primitives 3.2.0+d759b3db) — MIT (LICENSES/AssetRipper-CIL-MIT.txt)
   Copyright (c) 2022-2025 ds5678 | https://github.com/AssetRipper/AssetRipper

10. Iced — 1.21.0+601c4057 | MIT (LICENSES/Iced-MIT.txt)
    Copyright (c) 2018-present iced project and contributors

11. Capstone / Gee.External.Capstone — 2.3.2+b90e380c | BSD-3-Clause / MIT (LICENSES/Capstone-BSD-3-Clause.txt)
    Copyright (c) Ahmed Garhy / Capstone Engine

12. Dobby (dobby.dll) — Apache-2.0 (LICENSES/Dobby-Apache-2.0.txt)
    https://github.com/jmpews/Dobby

13. SemanticVersioning — 2.0.2 | MIT (LICENSES/SemanticVersioning-MIT.txt)
    Copyright 2016 Adam Reeve

14. TerraFX.Interop.Windows — 10.0.22621.2+fadce5a4 | MIT (LICENSES/TerraFX-MIT.txt)
    Copyright (c) Tanner Gooding and Contributors

15. .NET Runtime (dotnet/, 187 files) — 6.0.7 (0ec02c8c) | MIT (LICENSES/DotNet-Runtime-MIT.txt)
    Copyright (c) .NET Foundation and Contributors

16. Build-Only Tool (installer stub): Inno Setup 6.7.4 — Inno Setup License (free non-commercial)

--------------------------------------------------------------------------------
UNOFFICIAL MOD DISCLAIMER
Football Manager and Sports Interactive are trademarks of Sports Interactive
Limited. AMV does not redistribute any original Football Manager or Unity files.
================================================================================
