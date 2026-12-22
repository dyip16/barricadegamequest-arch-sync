# QA Gate MT-130 Verification Report (`bl-130`)

- **Ticket:** `bl-130` (`MT-130`) — Dashboard Header `Restart / Stop Server` Controls, Unified `App` & `Dashboard` Version Badges, Guided 1-Click `Wi-Fi ADB` Headset Setup Wizard & In-Headset Screen-0 App Version Label
- **Date:** 2026-12-22

## Changes Verified
1. **Dashboard Header & Server Controls (`dashboard/index.html`, `dashboard/app.js`, `scripts/start-dashboard.ps1`):**
   - Added header pills `#badge-app-version` (`App v0.9.130`) and `#badge-dashboard-version` (`Dashboard v1.4.0`) driven from `docs/project-state.json`.
   - Added `Restart Server` (`POST /api/server/restart`, detached 700 ms relaunch + browser auto-reconnect polling) and `Stop Server` (`POST /api/server/stop`, confirm dialog warning if a Unity build is running + clean `HttpListener` shutdown).
2. **Guided 1-Click `Wi-Fi ADB` Headset Setup Walkthrough (`dashboard/index.html`, `dashboard/app.js`, `scripts/start-dashboard.ps1`):**
   - Added `Connect Wi-Fi ADB` button + step-by-step walkthrough card for brand-new and repeat Meta Quest headsets (Meta Horizon Developer Mode -> USB-C `Allow USB Debugging` -> 1-click `Pair USB Headset to Wi-Fi` -> 1-click `Reconnect Saved Wi-Fi Quests` + manual IPv4 input).
   - Added `POST /api/adb/pair-wifi` (runs `scripts/deploy-quests.ps1 -PairWifi`, saves discovered Quest Wi-Fi IPs into `project.savedQuestWifiIps` in `docs/project-state.json`) and `POST /api/adb/reconnect-wifi` (runs `adb connect <ip>:5555` for saved/entered IPs without USB).
3. **Unity App Version Sync & Screen-0 Badge (`DashboardTunableWatcher.cs`, `SessionLaunchGateController.cs`):**
   - `DashboardTunableWatcher.SyncAppVersionFromProjectState()` syncs `project.appVersion` (`0.9.130`) into `PlayerSettings.bundleVersion` when changed (without dirtying `OculusQuestFeature` or `stripEngineCode`).
   - `SessionLaunchGateController` displays a comic-font (`RuntimeMaterialCache.ApplyOccludedTextMaterial(tm, useDisplayFont: true)`) version badge (`"v" + Application.version`) along the bottom footer of `LaunchGateScreen.SoloOrMultiplayer`, exposed via `DisplayedAppVersionText` and `AppVersionLabel`.

## Headless Unity Verification (`RunQAGateMT130`)
- **Command:** `BarricadeGameQuest.EditorTools.DashboardTunableWatcher.RunQAGateMT130` (`-batchmode -nographics -quit`)
- **Exit Code:** `0` (`0` compile errors, `0` compile warnings)
- **Result:** **4/4 PASSED**
  - `[PASS] MT130-T1-BundleVersionSyncedFromProjectState (expected='0.9.130', actual='0.9.130')`
  - `[PASS] MT130-T2-Screen0ComicAppVersionBadge (screen=SoloOrMultiplayer, active=True, text='v0.9.130', expected='v0.9.130')`
  - `[PASS] MT130-T3-DashboardVersionBadgesAndServerControls (t3=True)`
  - `[PASS] MT130-T4-GuidedWifiAdbWalkthroughAndEndpoints (t4=True)`
