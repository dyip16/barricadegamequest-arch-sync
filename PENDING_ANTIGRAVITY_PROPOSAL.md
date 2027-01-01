# BL-301 Verification Summary (`App v0.9.301`)

## Status
- **`bl-301`:** `done` (`appVersion = "0.9.301"`, `0` runtime `MonoBehaviour` edits/additions, `0` `.unity` scene edits, `0` new QA gate files, `0` APK build)

## BL-301 Deliverables
1. **Outcome Referees & All 4 Stale Chaos Findings Resolved:**
   - `unity/Assets/_Project/Editor/ChaosCombatPhysicsAndWaveScenarios.cs` (`ChaosCombatAndGearScenario`): replaced pre-`BL-296` hardcoded `0.28 m` (`11.0 in`) belt-capture constants with live runtime constants (`VRHandGrabber.psychicRange` / `DefaultPrecisionGrabRangeMeters`, `VRHandGrabber.HipHolsterTuckDrawRadiusMeters`, `VRWaistToolbeltHolsterSystem.HipSocketTuckDrawRadiusMeters`, and `VRWaistToolbeltHolsterSystem.MinHeadToBeltVerticalDropMeters`) and verified gameplay outcomes: (a) aiming the `3.0 ft` yellow precision grab laser at a floor item highlights and picks up `CurrentTargetedGrabItem` `1:1` without grabbing an adjacent distractor plank, (b) tucking inside a hip socket (`<= 0.15 m`) draws the holstered tool in Lobby and ActiveWave while untucked hands outside `0.15 m` are suppressed, and (c) `beltWorldY <= headWorldPos.y - MinHeadToBeltVerticalDropMeters` (`0.40 m`) holds across upright, `80 deg` look-down, and crouched poses.
   - `unity/Assets/_Project/Editor/ChaosGameplayBlindspotsAndUXScenarios.cs`: replaced EditMode `GameObject.SendMessage` calls with active-guarded EditMode reflection lifecycle helpers (`0` `ShouldRunBehaviour()` Unity Console assertions).
   - `unity/Assets/_Project/Editor/ChaosEndToEndWaveMatchLeakSoakRunner.cs` & `ChaosCombatPhysicsAndWaveScenarios.cs`: updated odd-wave toolbelt draw check to tuck inside the live `HipHolsterTuckDrawRadiusMeters` (`<= 0.15 m`) and deduplicated the `Wave 1..8 -> ReturnToLobby` match leak soak so it executes strictly once per Chaos run inside `ZombiesAndWaves` (`LeakedMeshes == 0`, `LeakedPortals == 0`, `FinalMeshDelta == 0`).
   - `unity/Assets/_Project/Scripts/Testing/ChaosArtifactWatchdog.cs` & `unity/Assets/_Project/Editor/ChaosAuditRunner.cs`: added always-on passive outcome referees (`EvaluatePassiveSoloOutcomeReferees` + `VerifyCanonicalFiveHumanoidZombiePrefabs` + `RunUnifiedSoloFullMatchJourneyHeadless`) enforcing eye-facing world/wrist UI (`Dot > 0`), `0` `World3DPushButton` text overflow, dorsal upper-hemisphere wrist hover, `(0,0,0,0)` passthrough camera alpha, `0%` Lobby darkness leak (`CurrentDimmingAlpha == 0f` and `_GlobalBlackoutDim01 == 0f`), World-Zero `roomOriginRoot` (`(0,0,0)` / `Quaternion.identity`), `<= 1` permanent personal tool per `(clientId, slot)`, and `5/5` Humanoid zombie rigs.
2. **Unity `BarricadeGameQuest/5. QA and Testing` Menu Decluttered to 5 Top-Level Rows:**
   - Preserved `100%` of C# class names and static method names across `unity/Assets/_Project/Editor/*.cs` while re-prefixing `156` historical menu items under `BarricadeGameQuest/5. QA and Testing/Legacy Archive/...`, leaving strictly `5` top-level rows:
     1. `BarricadeGameQuest/5. QA and Testing/1. Run Solo MR & Full-Wave Journey (Direct3D12)`
     2. `BarricadeGameQuest/5. QA and Testing/2. Run Adversarial Co-Op & Space Suite (Direct3D12)`
     3. `BarricadeGameQuest/5. QA and Testing/3. Watch Unified Chaos Journey Live in Play Mode`
     4. `BarricadeGameQuest/5. QA and Testing/4. Run Pre-Build Serialization & Humanoid Guard (MT-110)`
     5. `BarricadeGameQuest/5. QA and Testing/Legacy Archive`

## BL-301 QA Gate Results
1. `ChaosAuditRunner.RunUnifiedSoloFullMatchJourneyHeadless` (Direct3D12, no `-nographics`): **PASS (`Findings = 0`, `8/8` `1920x1080` hero PNGs, `ExitCode = 0`)**
2. `ChaosAuditRunner.RunHeadlessChaosFromConfig` (Direct3D12 16s 8-category config, no `-nographics`): **PASS (`Findings = 0`, `8/8` `1920x1080` hero PNGs, `ExitCode = 0`)**
3. `MT110QuestLevel0SerializationQAVerification.RunQAGateMT110`: **PASS (`5/5`, `ExitCode = 0`)**
4. `scripts/verify-dashboard.ps1`: **PASS (`5/5`, `appVersion = 0.9.301`)**
