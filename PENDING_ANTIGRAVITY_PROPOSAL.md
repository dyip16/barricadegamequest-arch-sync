# QA Gate `MT-35` (`bl-35`) — Single-Pod Lobby UI Deduplication, Single Active Headset Controller Card & High-Contrast Readability

- **Timestamp:** `2026-12-20 20:45 -05:00`
- **Status:** **`29/29 PASS`** (`QA Gate MT-35` `5/5 PASS` + `MT-23` Suite 9 `6/6 PASS` + `MT-21` `14/14 PASS` + `QA Gate MT-34` Regression `4/4 PASS`), `0` CS errors, `0` warnings.

## Changes Implemented
1. **Eliminated Duplicate Legacy Lobby Pods (`MainGameplaySceneBuilder.cs`, `LobbyInteractivePanelsController.cs`, `MainGameplay.unity`):**
   - Removed legacy `LobbyPod_Host_4ft` and `LobbyPod_Player2_4ft` from `MainGameplaySceneBuilder.cs` and deleted `-453` lines of duplicate pod construction/refresh code from `LobbyInteractivePanelsController.cs`.
   - `LobbyInteractivePanelsController` now manages strictly the 3 Cozy Cabin wall stations (`Host_Control_Board`, `Shared_FullBody_Mirror`, and `ZToken_Unlock_Kiosk`).
   - Cleanly re-baked `MainGameplay.unity` (preserving `OpenXR Package Settings.asset` `OculusQuestFeature Android m_enabled: 0`).
2. **Single Active Headset Controller Diagram & Unified High-Contrast Framed Pod (`LobbyFloatingPodManager.cs`):**
   - `LobbyFloatingPodManager` is the sole owner of per-player floating pods and headset-matched controller diagrams (`ValveIndexKnuckles` vs `MetaQuest3Touch`, including Windows Editor/Player PCVR fallback when `!IsPassthroughSupported`).
   - Replaced the 3-slab pod (`SettingsPopupPanel` + floating `CosmeticsControlsPanel` + empty `PersonalMirrorPanel`) with ONE unified `0.96m × 0.88m` opaque dark-slate framed center pod with crisp border trim so rear wall stations never bleed through.
   - Rendered all 4 sub-tabs (`CONTROLS`, `ACCESS`, `AUDIO`, `Z-TOKENS`) directly inside the center pod face above a clean divider bar and Host/Ready footer buttons (`0` overlapping colliders).
   - Upgraded `HeadsetControllerDiagram` to a `0.92m × 0.72m` framed opaque card positioned cleanly beside the center pod (`x = +1.00m`), with `FitTextMeshWithinWidth(...)` guaranteeing generous margins on `'VALVE INDEX KNUCKLES'`, `'THUMBSTICK'`, `'A/B + TRACKPAD'`, `'ANALOG TRIGGER'`, and `'CAPACITIVE GRIP'` (`0` margin overflows across `55` checked `TextMesh`es; `0` unmanaged `new Material()` leaks).

## Headless Verification Output (`29/29 PASS`)
- **`QA Gate MT-35` (`MT35_EXIT=0`, `builds/qa_mt35.log`) — `5/5 PASS`:**
  - `[PASS] Test1_LegacyDuplicatePodsRemoved`: `FindHostNull=True, FindP2Null=True, anyInactiveLegacy=False, wallStationsWired=True`
  - `[PASS] Test2_SoloValveIndexSinglePodAndSingleDiagram`: `ActivePodCount=1, questDiag=0(scene=0), knucklesDiag=1(scene=1), zeroSideSlabs=True`
  - `[PASS] Test3_ZeroTextMarginOverflowAcrossPodAndControllerCard`: `textChecked=55, overflows=0, requiredIndexLabels=True`
  - `[PASS] Test4_ZeroOverlappingPodColliders`: `overlappingColliderPairs=0`
  - `[PASS] Test5_Quest3SingleDiagramParity`: `ActivePodCount=1, questDiag=1, knucklesDiag=0, diagTexts=5, overflows=0`
- **`MT-23` Suite 9 (`MT23_EXIT=0`, `builds/qa_mt35_mt23.log`) — `6/6 PASS`** (`uncleanedLeaks=0, testingImports=0, hotPathViolations=0, unguardedOVR=0, hoverGC=0B`)
- **`MT-21` Verification (`MT21_EXIT=0`, `builds/qa_mt35_mt21.log`) — `14/14 PASS`**
- **`QA Gate MT-34` Regression (`MT34_REG_EXIT=0`, `builds/qa_mt35_mt34.log`) — `4/4 PASS`**

## Next Recommended Backlog Items
- `bl-36` (`MT-36`): Tactical Glove Isolated-Finger Vertex Weight Cleanup in Blender 5.3
- `bl-37` (`MT-37`): Unstick Exterior Cabin Lobby Zombies from Pine Trees & Add 3D Carved Timber Mirror/Station Frames *(now unblocked!)*
- `bl-39` (`MT-39`): Shared Blender 5.3 Constructive Carpentry Kit & Cycles 2048px Master Furniture Atlas
