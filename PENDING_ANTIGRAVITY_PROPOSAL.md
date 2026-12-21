# QA Gate MT-51 (`bl-51`) — Verification Report

- **Ticket:** `bl-51` / `MT-51` — Procedural Multi-Room Real-Time Cast Shadows (Directional Key Shadow Map, Wall-Shell Umbra Bypass & Toon Floor Contrast)
- **Status:** **PASS on Direct3D12 (RTX 3060) (`MT-51` `6/6` + `MT-31` `10/10` + `QuestBudgetAuditor` `82/82` + `MT-23` Suite 9 `6/6`, `0` CS errors, `0` CS warnings, `UTF-8 BOM = False`)**

## Changes Implemented
1. **`MainGameplaySceneBuilder.cs` & `MainGameplay.unity`:**
   - Configured primary `Directional Light` to `shadows = LightShadows.Soft`, `shadowStrength = 0.82f`, `shadowBias = 0.035f`, `shadowNormalBias = 0.35f`, `Euler(68f, -34f, 0f)`, warm interior key color `(1.0, 0.84, 0.68)`, `intensity = 1.20f`, and re-baked `MainGameplay.unity`.
2. **`ProceduralVRRoomGenerator.cs` (Wall-Shell Umbra Bypass):**
   - Set `Combined_InteriorCeilings` and `Combined_Walls` to `ShadowCastingMode.Off` (`Combined_Walls` & `Combined_InteriorFloors` keep `receiveShadows = true`) so 9 ft enclosed walls never blanket floors in solid umbra, while `Combined_TrimAndFrames`, `Combined_SillsAndCrowns`, `Combined_ThemeDetails`, exterior trunks/canopies, `FURN_*` furniture, nailed planks, and zombies cast real directional shadows.
3. **`ComicHorrorToon.shader`:**
   - Added crisp cast-shadow cel contrast on lit surfaces (`castShadowColor` tuned to `0.33h` linear multiplier with `_ShadowColor` chroma blend), producing a **36%–40% sRGB floor luminance drop** inside cast shadows while keeping shadowed floors readable (`>= 0.16`).
   - Updated `ShadowCaster` pass to `Cull Off` so thin `4.5 cm` barricade planks cast solid, peter-pan-free shadows.
4. **`Mobile_RPAsset.asset` & `PC_RPAsset.asset`:**
   - Tightened `m_ShadowDistance` from `50 -> 26` meters (`85 ft`) on both RP assets while keeping `Mobile_RPAsset.asset` strictly at `m_MainLightShadowsSupported: 1`, `1024` shadow map, `1` cascade, and `m_AdditionalLightShadowsSupported: 0`.
5. **`MT51ProceduralShadowsQAVerification.cs` (`RunQAGateMT51`):**
   - Added GPU pixel-readback verification (`-batchmode -quit` without `-nographics`) sampling floor shadow luminance directly beneath `FURN_Dining_Table`, `Plank_Pine`, and `Zombie_Tracksuit` vs. adjacent lit floor `0.75 m` (`2.5 ft`) away.

## GPU & Headless QA Gate Results
- **`QA Gate MT-51` (Direct3D12 RTX 3060):** `6/6 PASS`
  - Furniture shadow: `ratio = 0.602` (`39.8%` drop), `shadowLum = 0.274 (>= 0.16)`, `litLum = 0.455`
  - Nailed plank shadow: `ratio = 0.638` (`36.2%` drop), `shadowLum = 0.274 (>= 0.16)`, `litLum = 0.429`
  - Zombie shadow: `ratio = 0.613` (`38.7%` drop), `shadowLum = 0.274 (>= 0.16)`, `litLum = 0.447`
- **`QA Gate MT-31`:** `10/10 PASS` (`27,744` tris verified, `0` inverted, Power Outage `1.20 -> 0.10 -> 1.20`).
- **`QuestBudgetAuditor`:** `82/82 PASS` (`OverBudget = 0`, `MissingMats = 0`).
- **`MT-23` Suite 9:** `6/6 PASS` (`uncleanedLeaks = 0`, `testingImports = 0`, `hotPathViolations = 0`, `unguardedOVR = 0`).
