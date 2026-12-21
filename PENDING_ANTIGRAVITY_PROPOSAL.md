# QA Gate MT-50 (`bl-50`) — Verification Report

- **Ticket:** `bl-50` / `MT-50` — Dashboard Release Build Manager UI & API (One-Click Build / Delete Latest Quest 3 APK & Valve Index PCVR EXE)
- **Status:** **PASS (`0` PowerShell parse errors, strictly `1` `localhost:8787` listener, `UTF-8 BOM = False`)**

## Changes Implemented
1. **Release Build Manager REST API (`scripts/start-dashboard.ps1`):**
   - Added `GET /api/builds/status` returning live Quest 3 APK (`builds/BoardToDeathMR.apk`) and Valve Index PCVR (`builds/PCVR_ValveIndex/BoardToDeathMR.exe`) existence, size (MB), last-write timestamp, cached SHA-256 (keyed by lastWriteUtc + length), `unityRunning` lock state, background job state (`idle|running|succeeded|failed`), elapsed seconds, and last 40 lines of `builds/dashboard_build.log`.
   - Added `POST /api/builds/run` (`target: "apk" | "pcvr" | "both"`) with `HTTP 409` conflict rejection if Unity Editor is open or another build is running; spawns hidden background headless Unity `6000.3.30f1` (`-batchmode -nographics -quit`) calling `QuestProjectConfigurator.BuildQuestApk` / `ValveIndexProjectConfigurator.BuildValveIndexPcvrPackage` (which also auto-sync `VIPRadioPlaylistConfig.asset` via `MT-48`).
   - Added `POST /api/builds/delete` (`target: "apk" | "pcvr" | "both"`, optional `dryRun`) with `HTTP 409` active-build guard and cache invalidation.
   - Switched `POST /api/state` writes to strict UTF-8 without BOM.
2. **Release Builds Dashboard Card (`dashboard/index.html`, `dashboard/app.js`, `dashboard/styles.css`):**
   - Added **📦 Release Builds (APK / PCVR EXE)** card on `#tab-deploy` (`Builds & Quest Deploy`) with live APK/PCVR status cards, Unity Editor lock pill, Job state pill, one-click **Build Quest APK / Build PCVR EXE / Build Both** buttons, confirmation-guarded **Delete APK / Delete PCVR Build** buttons, live 2.5s auto-polling progress banner, and collapsible 40-line `builds/dashboard_build.log` drawer.
3. **Clean Single-Listener Restart:**
   - Replaced previous listener PID `36108` with strictly `1` active `start-dashboard.ps1` listener (`PID 39800`) on `http://localhost:8787/`.

## Automated Live HTTP Verification Results
- `GET /`: `HTTP 200` (`7/7` Release Builds UI tokens present).
- `GET /api/builds/status`: `HTTP 200`, `ok=True`, `unityRunning=False`, `job=idle`, APK `154.2 MB` (`3CEC7891858D`), PCVR `372.64 MB` (`219` files, `281A43F39D60`).
- `POST /api/builds/delete` (`dryRun=true`): `HTTP 200`, non-destructive check passed with both artifacts intact.
- `POST /api/builds/delete` & `POST /api/builds/run` (`target="invalid"`): `HTTP 400`.
- `GET /previews/audio/Zombie%20Game%20Over.wav`: `HTTP 200`.
