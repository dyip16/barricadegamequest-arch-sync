# QA Gate MT-57 (`bl-57`) — Pre-Lobby Theatrical Spotlight Blackout & Real-Time Cast Shadows

**Status:** `PASS` (`19/19` combined checks across `MT-57`, `MT-34`, `MT-51`, `QuestBudgetAuditor`, and `MT-23` Suite 9; `0` CS errors/warnings; `0` shader errors)

## Changes Implemented
1. **`ComicHorrorToon.shader` (`BarricadeGameQuest/ComicHorrorToon`):**
   - Added global `float _GlobalTheatricalDarkness;` (defaults to `0.0` when unset) scaling `_AmbientLift`, unlit self-shadow base, rim/crease ink, and `ComicInkOutline` pass by `(1.0 - saturate(_GlobalTheatricalDarkness))` so unlit Cabin surfaces outside the pre-lobby spotlight cone render at true `0.00000` pitch black while normal Lobby & Wave 1..N gameplay (`_GlobalTheatricalDarkness == 0`) remains 100% untouched.
   - Upgraded `_ADDITIONAL_LIGHTS` loops (Mode 0/1 Comic/Smooth and Mode 2 Gritty) to URP 17.3 Forward+ / Forward unified `LIGHT_LOOP_BEGIN` / `LIGHT_LOOP_END` (`#pragma multi_compile _ _FORWARD_PLUS`) using the 3-argument `GetAdditionalLight(lightIndex, IN.positionWS, half4(1,1,1,1))` so real-time spotlight `shadowAttenuation` renders crisply on both Quest 3 Forward (`Mobile_Renderer`) and Valve Index PCVR Forward+ (`PC_Renderer`), clamping attenuated light color (`addLight.color * addAtten`) to `_MaxLightIntensity` so spotlight/point intensities propagate accurately across distance.
   - Added `#pragma multi_compile_vertex _ _CASTING_PUNCTUAL_LIGHT_SHADOW` and `_LightPosition` bias handling in `ShadowCaster` pass for accurate punctual spotlight shadow maps.
2. **`SessionLaunchGateController.cs`:**
   - Sets `_GlobalTheatricalDarkness = 1f`, `AmbientMode.Flat`, `ambientLight = Color.black`, `ambientIntensity = 0f`, `reflectionIntensity = 0f`, `skybox = null`, and hides distant Cabin emissives/outdoor yard props (`ExteriorYard_BeyondReach`, `GlowingEmbers`, `LanternGlow`) during `Screen 0..4`.
   - Positions `GateTheatricalSpotlight` cleanly below `Cabin_Rafter` (`y = 3.15m`) above and in front of the 3D Title Card (`ShadowCastingMode.On` on all diorama renderers) with `LightShadows.Soft`, `shadowStrength = 0.92f`, `shadowNearPlane = 0.15f`, `shadowBias = 0.02f`, `shadowNormalBias = 0.25f`.
   - Smoothly lerps `_GlobalTheatricalDarkness` `1f -> 0f` across `CabinRevealDurationSeconds` (`1.80s`) and forces `GateTheatricalSpotlight.shadows = LightShadows.None`, `enabled = false`, and `_GlobalTheatricalDarkness = 0f` upon completion, MR handoff, `OnDisable`, `OnDestroy`, and `ResetStaticState` (`0` active additional shadow casters in Lobby or Wave 1..N).
3. **`Mobile_RPAsset.asset`:**
   - Enabled `m_AdditionalLightShadowsSupported: 1` (`512` medium tier) and `m_PrefilteringModeAdditionalLightShadows: 2` strictly for the pre-lobby spotlight while `SessionLaunchGateController`, `MT-51`, and `MT-57` enforce `0` active additional shadow-casting lights in Lobby & Wave 1..N gameplay.
4. **Verification Suites (`MT57PreLobbySpotlightShadowAndBlackoutQAVerification.cs`, `MT34`, `MT51`):**
   - Added GPU `RunQAGateMT57` and aligned `MT-34` / `MT-51` additional-light shadow assertions.

## Verification Results
- **`QA Gate MT-57` (GPU Direct3D12 RTX 3060, without `-nographics`):** `3/3 PASS`
  - `MT57_1_Screen0PitchBlackCabinBackgroundOutsideCone`: `darknessGlobal=1.00`, `bgMeanLum=0.00000 (<=0.008)`, `bgMaxLum=0.00000 (<=0.025)`
  - `MT57_2_Screen0TitleCardSpotlightCastShadow`: `shadowFloorPos=(-0.02,-0.60)`, `shadowLum=0.0000`, `litLum=0.1945 (>=0.14)`, `drop=100.0% (>=35%)`
  - `MT57_3_PostCabinRevealRestorationAndZeroGameplayAddShadowCasters`: `screen=Completed`, `darknessAfter=0.00`, `spotCleanedUp=True`, `activeAddShadowCasters=0`, `restoredBgMeanLum=0.3494 (>=0.10, max=0.734)`
- **`QA Gate MT-34`:** `4/4 PASS`
- **`QA Gate MT-51` (GPU Direct3D12):** `6/6 PASS` (`mobileAddShadows=True(medTier=512)`, `activeGameplayAddShadowCasters=0`, Furniture `39.8%`, Plank `36.2%`, Zombie `38.7%`)
- **`QuestBudgetAuditor`:** `82/82 PASS` (`OverBudget=0, MissingMats=0`)
- **`MT-23` Suite 9:** `6/6 PASS` (`uncleanedLeaks=0, testingImports=0, hotPathViolations=0, unguardedOVR=0`)

## Next Queued Backlog Items
- `bl-58` (`MT-58`): Game Over Scoreboard Proud Wall-Mount Clearance Fix
- `bl-59` (`MT-59`): Automated 13-Shot 1920x1080 GPU Visual Proof Screencap Suite
- `bl-24` (`MT-24`) + `p7-2` remain `in_progress` pending physical Meta Quest 3 15-minute live hardware soak.
