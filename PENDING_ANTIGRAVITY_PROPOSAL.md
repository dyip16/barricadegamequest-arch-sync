# BL-298 & BL-299 Verification Summary — Paused Before BL-300 (`App v0.9.299`)

## Status
- **`bl-298`:** `done` (`commit 187ba74`, `appVersion = "0.9.298"`, `0` new `MonoBehaviour`s, `0` `.unity` scene edits, `0` APK builds)
- **`bl-299`:** `done` (`commit ffad786`, `appVersion = "0.9.299"`, `0` new `MonoBehaviour`s, `0` `.unity` scene edits, `0` APK builds, `0` `adb install` calls)
- **`bl-300`:** `todo` in `docs/project-state.json` (paused prior to implementation per operator request; `0` `BL-300` files modified)

## BL-298 Deliverables & Direct3D12 Gate Results
- **Per-Process Save Isolation:** `QuestPerformanceProfilerHUD.ResolveEffectivePersistentDataDir()` (`-coopProfileDir <absPath>` -> `BGQ_COOP_PROFILE_DIR` -> `Application.persistentDataPath`) wired across `RoomProfilePersistence.cs`, `PlayerProfilePersistence.cs`, and `QuestPerformanceProfilerHUD.FlightRecorder.cs`.
- **Single-Use Runtime Co-Op Autopilot:** `QuestPerformanceProfilerHUD.CoOpAutopilot.cs` (`CoOpAutopilotCommand` + `CoOpAutopilotResult`, CLI `-coopAutopilot` + `1 Hz` single-use `autopilot_cmd.json` consumer with immediate delete & `300 s` `issuedUnixSeconds` TTL guard, `UnityTransport.SetDebugSimulatorParameters` fault injection, and Host/Joiner `ClumsyHumanAndSlamLag` state machines).
- **Direct3D12 Adversarial Gates:**
  1. `RunBL297ChaosPlayspaceAndNetworkBatch`: **PASS** (`findings = 0`, `ExitCode = 0`) — verified clumsy biomechanics (`1.5..2.8 in` knuckle offset, `4x` trigger spam, `5.85 <-> 6.10 ft` wobble, `> 10 in` height-mismatch rejection + level retry), `160 deg` 1P camera frustum (`<= 38 deg`) + unoccluded sightline + chime/prompt transitions, `+145 deg` / `1.6 m` `8`-frame async `ARAnchor` sleep-wake lag (`0` floor-Y ping-pong, `< 0.10 in` residual), and `20%..90%` `C0/C1` overlap + `Join Co-Op -> Buy Gear -> Mid-Wave Drop -> SelectSolo() -> Role-Swap Host` conservation oracle.
  2. `RunQAGateMT213`: **PASS** (`4/4`, `ExitCode = 0`)
  3. `RunQAGateMT235`: **PASS** (`4/4`, `ExitCode = 0`)
  4. `RunQAGateMT110`: **PASS** (`5/5`, `ExitCode = 0`)

## BL-299 Deliverables & Live 2-Process UDP Referee Results
- **PlayMode Bootstrap:** `unity/Assets/_Project/Editor/CoOpBatchPlayModeBootstrap.cs` (`StartAutopilotPlayMode()`, domain-reload-safe `SessionState` `170 s` wall-clock watchdog, `ActiveBuildTarget == BuildTarget.Android` preserved).
- **Thread-Safe Burst UDP Log Handler Fix:** Caught and resolved a real production `UnityException` (`Time.unscaledTime` invoked off the main thread inside `QuestPerformanceProfilerHUD.FlightRecorder.HandleLogMessageReceived` via `Application.logMessageReceivedThreaded` from UnityTransport's Burst UDP job).
- **2-Process Localhost UDP Runner & Referee (`scripts/run-2process-coop-fuzz.ps1`):**
  - Run `coop_20270101_200209`: **PASS (`8/8` invariants, `ExitCode = 0`, `64.9 s` concurrent PlayMode runtime)**
  - Host `ExitCode = 0`, Joiner `ExitCode = 0` (`127.0.0.1:7777`, `45 ms` delay, `20 ms` jitter, `2%` drop, `ClumsyHumanAndSlamLag`)
  - Max Physical-Truth Portal Center Discrepancy: **`0.0308 m` (`1.211 in` <= `0.0457 m` / `1.80 in`, `5/5` portals, `3/3` obstacles)**
  - All invariants green on both processes: `roomOriginInvariantAtWorldZero == true`, `duplicateOwnedToolViolations == 0`, `hudStayedInViewFrustum == true`, `walkGreenDialogAcknowledged == true`, `soloPostDropClean == true`.
- **2-Quest 3S Table Autopilot & Dashboard Hook:** `scripts/run-2quest-autopilot.ps1` + `POST /api/quests/coop-autopilot` + `GET /api/quests/coop-autopilot-status` + `[Run 2-Quest Co-Op Autopilot]` in `scripts/start-dashboard.ps1`, `dashboard/index.html`, and `dashboard/app.js`.
- **`scripts/verify-dashboard.ps1`:** **PASS (`5/5`, `appVersion = 0.9.299`, `10` `.ps1` scripts AST-clean with UTF-8 BOM + 7-bit ASCII)**.
