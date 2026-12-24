# QA Gate MT-155 Verification Report (`bl-155`)

- **Ticket:** `bl-155` (`MT-155`) — Visible Protruding 3D Nails on Planks, Surfaces & Zombies (`96`-Nail Non-Barricade Cap), Pre-Game Decal/Debris Purge & Global Portal-Independent Spawn Rate
- **Files Modified / Added:**
  - `unity/Assets/_Project/Scripts/Gameplay/NailVisualPool.cs`
  - `unity/Assets/_Project/Scripts/Gameplay/NailableObject.cs`
  - `unity/Assets/_Project/Scripts/Gameplay/Weapons/VRWeaponInstance.cs`
  - `unity/Assets/_Project/Scripts/Gameplay/MainGameplayMatchController.cs`
  - `unity/Assets/_Project/Editor/MT155VisibleNailsCleanupAndGlobalSpawnQAVerification.cs`
  - `docs/project-state.json`
- **Headless Unity QA Gate Results (`0` errors):**
  - `BarricadeGameQuest.EditorTools.MT155VisibleNailsCleanupAndGlobalSpawnQAVerification.RunQAGateMT155`: **4/4 PASS** (`EXIT_CODE=0`)
    - `MT-155 T1`: Driven structural plank nails protrude `0.98 in` (`0.025 m`), non-barricade wall & zombie bone impact nails protrude `1.65 in` (`0.042 m`), and zombie-embedded nails follow bone motion (`boneTrackErr = 0.00000 m`).
    - `MT-155 T2`: Firing `130` non-barricade wall/zombie nails caps `ActiveNonBarricadeImpactNailCount == 96` while keeping `3/3` structural plank nails `100%` intact.
    - `MT-155 T3`: `PurgeAllArenaDecalsDebrisAndNails()` resets `ActiveDecalCount == 0`, `LoosePartCapManager.ActiveRegisteredCount == 0`, `ActiveNonBarricadeImpactNailCount == 0`, and `NailVisualPool.CountActive == 0`.
    - `MT-155 T4`: Simulated `18.0 s` active wave window (`baseSpawnIntervalSeconds = 6.0f`) spawned `3` zombies with `2` doors and `3` zombies with `4` doors (`100%` portal-count-independent).
  - `BarricadeGameQuest.EditorTools.MT107SurfaceDecalTransparencyQAVerification.RunQAGateMT107`: **4/4 PASS** (`EXIT_CODE=0`)
