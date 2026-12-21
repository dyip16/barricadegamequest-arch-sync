# QA Gate MT-46 — Interactive On-Radio 'TUNE' Button & Louder Wide-Radius Main Lobby VIP Radio (`bl-46`)

**Status:** PASS — Ready for Architect / User Approval before `bl-47` (`MT-47`)  
**Timestamp:** `2026-12-20 22:50 -05:00`  
**Honest-Gate Preservation:** `bl-24` (`MT-24`), `p7-2`, `Phase 6`, and `Phase 8` remain strictly `"in_progress"` pending physical Quest 3 15-minute live hardware soak.

---

## 1. 4-Point Scope Check & Single Source of Truth
- **Single Source of Truth:**
  - `VIPRadioInteractiveTuner.cs` (`BarricadeGameQuest.Audio`) owns the diegetic 3D `"TUNE"` `World3DPushButton`, `Occluded3DText.shader` station label (`♫ <TRACK>`, `≋ FM STATIC`, `✕ SILENCE`), zero-GC cached procedural vintage FM Static `AudioClip`, owner-gate predicate support (`CanActorTunePredicate`), and `allowPlayerTuning == false` zero-button enforcement.
  - `BGMusicManager.cs` + `VIPRadioAudioProfile` (`AudioOcclusionProbe.cs`) own Lobby playlist loading (`VIPRadioPlaylistConfig` with `Lobby`/`Lobby2`/`A Zombie's Heart` fallback), louder wide-radius Main Lobby spatial rolloff (`volume = 0.68`, `minDistance = 2.20m` / `7.2 ft`, `maxDistance = 16.0m` / `52.5 ft`, `AudioRolloffMode.Custom`), Songs -> FM Static -> Silence dial stepping, and natural song-end Songs-only auto-advance.
- **Upstream Callers:** Physical VR hand poke / VR laser pointer / desktop click on `Btn_VIPRadio_TUNE` -> `VIPRadioInteractiveTuner.PressTuneButton()` -> `BGMusicManager.StepLobbyRadioDial()` -> `WaveManager.RequestTuneLobbyRadioServerRpc()` / `BroadcastLobbyRadioStopClientRpc()` when networked; `MainGameplaySceneBuilder.BuildMainGameplayScene()` wires `Lobby_VIP_Radio_LocalizedMusic` in `MainGameplay.unity`.
- **Downstream Consumers:** `AudioSource` on `Lobby_VIP_Radio_LocalizedMusic`, `VIPRadioPlaybackAnimator` (`Transmit` active during Songs & FM Static, cleanly paused at rest pose during Silence), `InteractiveStationReactiveAnimator.TriggerBounceOnly()`, `ComicAudioManager` (`radio_static_click`), `VRHapticsManager`, and upcoming `MT-47` Shop & Game Over VIP Radios.
- **Namespace & Boundary Check:** Zero `BarricadeGameQuest.Testing` imports across runtime assemblies (`prodScripts=97`, `testingImports=0`), zero unmanaged `new Material()` (`leakedMats=0`, `uncleanedLeaks=0`), zero hot-path allocations (`gcDelta120Frames=0 B`).

---

## 2. Files Added / Modified
- `unity/Assets/_Project/Scripts/Audio/VIPRadioInteractiveTuner.cs` *(NEW)*
- `unity/Assets/_Project/Scripts/Audio/AudioOcclusionProbe.cs` *(added canonical 3-profile spatial constants, `QuantizeRadiusMeters`, `BuildSmoothRolloffCurve`, and `ApplySpatialProfile` on `VIPRadioAudioProfile`)*
- `unity/Assets/_Project/Scripts/Audio/BGMusicManager.cs` *(wired `VIPRadioPlaylistConfig`, `lobbyTrack3`, louder wide-radius Lobby profile, `StepLobbyRadioDial`/`SetLobbyDialStop`, Songs-only auto-advance, and immediate `VIPRadioPlaybackAnimator` + tuner label sync)*
- `unity/Assets/_Project/Scripts/Gameplay/InteractiveStationReactiveAnimator.cs` *(added `TriggerBounceOnly` so tuner clicks bounce without double-firing audio)*
- `unity/Assets/_Project/Scripts/Gameplay/WaveManager.cs` *(added `RequestTuneLobbyRadioServerRpc` & `BroadcastLobbyRadioStopClientRpc` for shared Lobby dial sync)*
- `unity/Assets/_Project/Scripts/AI/ZombieBreachAndLimbAI.cs` *(added `_cachedNetTransform.CanCommitToTransform` guard before `NetworkTransform.Teleport` during face-latch detach)*
- `unity/Assets/_Project/Editor/MainGameplaySceneBuilder.cs` & `unity/Assets/_Project/Scenes/MainGameplay.unity` *(wired `playlistConfig`, `lobbyTrack3`, `VIPRadioInteractiveTuner`, `InteractiveStationReactiveAnimator`, and louder wide-radius Lobby profile; re-baked with `0` missing materials)*
- `unity/Assets/_Project/Editor/MT46VIPRadioTunerAndLobbyAudioVerification.cs` *(NEW — headless `QA Gate MT-46` suite)*
- `unity/Assets/_Project/Editor/HardeningBatchBQAVerification.cs` & `unity/Assets/_Project/Editor/MT19SpatialAudioAndOcclusionVerification.cs` *(aligned `HB-B4` & `MT-19` Lobby assertions with 3-track playlist & `0.68` Lobby volume, and aligned `HB-B3` mock with `HB-G8` Worn Squirts Proxy)*
- `docs/project-state.json` *(UTF-8 **without BOM**, `bl-46` marked `"done"`)* & `docs/MASTER_GDD.md`

---

## 3. Automated Verification Results (`15/15 PASS`, `0 FAIL`)
- **`QA Gate MT-46` (`MT46VIPRadioTunerAndLobbyAudioVerification.RunQAGateMT46`): `5/5 PASS (0 FAIL)`**
  - `[PASS] MT46-T1-LobbySpatialProfileAndTunerUI`: `vol=0.680`, `min=2.20m`, `max=16.00m`, `customRolloff=Custom`, `dsp=True`, `tunerBtn=True`, `leakedMats=0`, `missingSceneMats=0`
  - `[PASS] MT46-T2-TuneCycleSongsStaticSilenceWrap`: `Lobby (anim=True) -> Lobby2 -> A Zombie's Heart -> Static (play=True, anim=True, '≋ FM STATIC') -> Silence (stopped=True, animPaused=True, '✕ SILENCE') -> wrap=Lobby (play=True, anim=True)`
  - `[PASS] MT46-T3-NaturalAutoAdvanceSkipsStaticSilence`: `Lobby -> Lobby2 -> A Zombie's Heart -> Lobby (kind=Song)`
  - `[PASS] MT46-T4-LockedRadioZeroButtons`: `buttons=0`, `tuneRejected=True`
  - `[PASS] MT46-T5-ZeroAllocUpdateLoop`: `gcDelta120Frames=0 B`
- **`QA Gate HB` (`HardeningBatchBQAVerification.RunQAGateHB`): `4/4 PASS (0 FAIL)`** (`HBB1`, `HBB2`, `HBB3`, `HBB4`)
- **`MT-23` Suite 9 (`MT23ArchitectureAndPerformanceGuard.RunSuite9ArchitectureAndPerformanceGuard`): `6/6 PASS (0 FAIL)`** (`prodScripts=97`, `uncleanedLeaks=0`, `testingImports=0`, `hotPathViolations=0`, `unguardedOVR=0`, `hoverGC=0B`)

---

## 4. Next Up (Pending Approval)
- **`bl-47` (`MT-47`):** Few-Feet Localized Tunable Shop VIP Radios (`0.42` vol, `0.35m–1.65m`, owner-gated) & Very-Wide Medium-Volume Locked Game Over VIP Radio (`0.52` vol, `3.50m–28.0m`, `allowPlayerTuning = false`, `0` tune buttons).
