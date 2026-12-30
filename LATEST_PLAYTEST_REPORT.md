# Board to Death MR — Annotated Playtest Witness Report (BL-253)

- **Headset:** `Quest 3S - Daniel` | **Wi-Fi IP:** `192.168.1.214:5555` | **Serial:** `3487C10J1V01VB`
- **Session ID:** `192_168_1_214_5555_20261230_233008` | **App Version:** `v0.9.273` | **Device:** `Quest 3S - Daniel` (`3487C10J1V01VB`)
- **Session Start (UTC):** `2026-12-30T23:30:08Z` | **Phase:** `Lobby` (Wave `0`) | **Bookmarks:** `2`
- **Local Session Folder:** `E:\Antigravity Projects\BarricadeGameQuest\builds\PlaytestReports\192_168_1_214_5555_20261230_233008`
- **Active Live Watchdogs at Pull:** `FrameSpike>25ms, BeltDrift>3.5in`

## Overall Playtester Notes

MR Edit mode and scanning seems glitchy and laggy still. Better than before, but still having problems.

## Timestamped Witness Bookmarks (User Narrative + Engine Snapshot)

### [00:15] bm-01 — `Screenshot:VR_MenuPlusTrigger` (Wave 0 · Lobby)

**Playtester Narrative (What was happening & what felt/looked off):**
> The Board to Death written text should be overlapped by the Board to Death MR Title Card as it is redundant and taking unncessary vertical space.

- **In-App Screencap (Windows Path):** `E:\Antigravity Projects\BarricadeGameQuest\builds\PlaytestReports\192_168_1_214_5555_20261230_233008\bookmark_01_t00m15s.png`
- **Wall Clock (UTC):** `2026-12-30T23:30:23Z` (`+15.1 s`)
- **Perf:** `FPS=72.1` | `avg=13.88 ms` | `1%low=14.95 ms` | `max=15.3 ms` | `Mono=5.2 MB`
```text
+-10s Window (19s): AvgFPS=70.7 | MinFPS=55.8 | MaxFrame=250ms | >25ms=3 | ARPlane=ON, ARBox=ON, ARMesh=ON, AROcc=off, MirrorCam=off
Spatial: XROrigin=(0.000, 0.000, 0.000) yaw=0deg | roomOriginRoot=(0.000, 0.000, 0.000) inv=YES | Anchor=Invalid | FloorOff=0m | Portals=10 | Obs=0
Managers: ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off
Belt: offsetFromHmd=(-0.487, -0.833, 1.970) | waist=34in | drop=24in | leftHanded=false
LeftHand: None (None) | PoseLock=false Curl(idx=1, mid=0)
RightHand: None (None) | PoseLock=false Curl(idx=0, mid=0)
Gaze Scene Dump (up to 8 objects):
  - [Ray] TitleCard_MRBadge_SecretTrigger | dist=3 ft 10 in | layer=Default | col=BoxCollider | shader=Universal Render Pipeline/Unlit
  - [Near] Btn_LoginNameChip_SURVIVOR | dist=4 ft 5 in | layer=Default | col=BoxCollider | shader=Universal Render Pipeline/Unlit
  - [Near] Btn_LoginNewPlayer | dist=4 ft 6 in | layer=Default | col=BoxCollider | shader=Universal Render Pipeline/Unlit
  - [Near] Btn_Solo | dist=4 ft 6 in | layer=Default | col=BoxCollider | shader=Universal Render Pipeline/Unlit
  - [Near] Btn_Multiplayer | dist=4 ft 7 in | layer=Default | col=BoxCollider | shader=Universal Render Pipeline/Unlit
  - [Near] Btn_ToggleControllerHelp | dist=4 ft 9 in | layer=Default | col=BoxCollider | shader=Universal Render Pipeline/Unlit
```

### [01:21] bm-02 — `Screenshot:VR_MenuPlusTrigger` (Wave 0 · Lobby)

**Playtester Narrative (What was happening & what felt/looked off):**
> Upon initial Solo clicking- the MR space is not mapping correctly. The windows to the left were missing and so were the two doors to the front. When I tried to rescan and edit, and canceled without saving anything, this space showed up with the host menu way in the ceiling, and the windows and doors in the right place.

- **In-App Screencap (Windows Path):** `E:\Antigravity Projects\BarricadeGameQuest\builds\PlaytestReports\192_168_1_214_5555_20261230_233008\bookmark_02_t01m21s.png`
- **Wall Clock (UTC):** `2026-12-30T23:31:30Z` (`+81.9 s`)
- **Watchdog Warnings:** `BeltDrift>3.5in`
- **Perf:** `FPS=72.3` | `avg=13.86 ms` | `1%low=15.77 ms` | `max=16.56 ms` | `Mono=6 MB`
```text
+-10s Window (20s): AvgFPS=71.2 | MinFPS=64.6 | MaxFrame=130.49ms | >25ms=5 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off
Spatial: XROrigin=(0.506, -1.629, -2.017) yaw=141.2deg | roomOriginRoot=(0.000, 0.000, 0.000) inv=YES | Anchor=78868BD61ECBA984-9046D46DA0A10096 | FloorOff=0m | Portals=10 | Obs=27
Managers: ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off
Belt: offsetFromHmd=(0.054, 0.960, 0.012) | waist=34in | drop=24in | leftHanded=false
LeftHand: None (None) | PoseLock=false Curl(idx=1, mid=0)
RightHand: None (None) | PoseLock=false Curl(idx=0, mid=0)
Gaze Scene Dump (up to 8 objects):
  - [Ray] MR_WallCol_C0_E4_17 | dist=14 ft 0 in | layer=Default | col=BoxCollider | shader=None
  - [Near] TitleCard_MRBadge_SecretTrigger | dist=7 ft 7 in | layer=Default | col=BoxCollider | shader=Universal Render Pipeline/Unlit
  - [Near] Btn_Sub_CycleGrab | dist=6 ft 0 in | layer=Default | col=BoxCollider | shader=Universal Render Pipeline/Unlit
  - [Near] Btn_Sub_ToggleBeltHand | dist=5 ft 10 in | layer=Default | col=BoxCollider | shader=Universal Render Pipeline/Unlit
  - [Near] Btn_GroupFistBumpSync | dist=5 ft 5 in | layer=Default | col=BoxCollider | shader=Universal Render Pipeline/Unlit
  - [Near] Btn_EditMRSpace | dist=5 ft 7 in | layer=Default | col=BoxCollider | shader=Universal Render Pipeline/Unlit
  - [Near] Btn_FrameStyle | dist=5 ft 8 in | layer=Default | col=BoxCollider | shader=Universal Render Pipeline/Unlit
  - [Near] Btn_LaunchGame | dist=5 ft 4 in | layer=Default | col=BoxCollider | shader=Universal Render Pipeline/Unlit
```

---

## Raw Flight Recorder Telemetry & Logcat Appendix

<!-- PlaytestReportMeta: deviceLabel=192.168.1.214:5555 | deviceSerial=192.168.1.214:5555 | appVersion=0.9.273 | pulledAt=2026-12-30T23:32:43Z | sessionId=192_168_1_214_5555_20261230_233008 -->
# Board to Death MR — Live Quest Playtest Flight Recorder

- **App Version:** `v0.9.273` (`com.dyip16.boardtodeathmr`)
- **Device:** `Oculus Quest 3S` | **OS:** `Android OS 14 / API-34 (UP1A.231005.007.A1/4183210031400610)` | **Graphics:** `Adreno (TM) 740`
- **Session Start (UTC):** `2026-12-30T23:30:08Z` | **Uptime:** `97.8 s` | **Flush Trigger:** `OnDestroy`
- **Active Phase:** `Lobby` (Wave `0`) | **Bug Markers:** `2` | **Origin Shifts:** `3` | **Warn/Err Total:** `1`
- **Spatial Lock:** `XROrigin=(0.506, -1.629, -2.017) yaw=141.2deg` | `roomOriginRoot=(0.000, 0.000, 0.000) rot=(0.0, 0.0, 0.0) (invariant=YES)` | `LockedAnchor=78868BD61ECBA984-9046D46DA0A10096` | `FloorOffset=0.000 m` | `Portals=10` | `ObstacleOccluders=27`
- **Managers Now:** `ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off`

## 1. Bug Marker Snapshots

### Marker #1 (`bm-01`) — `Screenshot:VR_MenuPlusTrigger` at `00:15` (`+15.1 s`, 2026-12-30T23:30:23Z)
- **Screenshot:** `PlaytestBookmarks/bookmark_01_t00m15s.png`
- **Perf & Phase:** `FPS=72.1` | `avg=13.9 ms` | `1%low=14.9 ms` | `max=15.3 ms` | `Mono=5.2 MB` | `Phase=Lobby (W0, DevRoom=False)`
- **+-10s Local Window (19 s):** `AvgFPS=70.7` | `MinFPS=55.8` | `MaxFrame=250.0 ms` | `Frames>25ms=3` | `Managers=ARPlane=ON, ARBox=ON, ARMesh=ON, AROcc=off, MirrorCam=off`
- **Spatial:** `XROrigin=(0.000, 0.000, 0.000) yaw=0.0deg` | `roomOriginRoot=(0.000, 0.000, 0.000) rot=(0.0, 0.0, 0.0) (inv=YES)` | `Anchor=Invalid` | `FloorOff=0.000 m` | `Portals=10` | `ObsOcc=0` | `ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off`
- **Waist Belt:** `offsetFromHmd=(-0.487, -0.833, 1.970) m` | `waist=34 in` | `drop=24 in` | `leftHanded=False`
- **LeftHand:** `Held=None` (`None`) | `CtrlLocalEuler=(357.9, 141.3, 343.1)` `CtrlWorldEuler=(357.9, 141.3, 343.1)` | `PoseLock=False` `IndexCurl=1.00` `MidCurl=0.00`
- **RightHand:** `Held=None` (`None`) | `CtrlLocalEuler=(9.1, 158.8, 34.1)` `CtrlWorldEuler=(9.1, 158.8, 34.1)` | `PoseLock=False` `IndexCurl=0.00` `MidCurl=0.00`
- **Gaze Scene Dump:**
  - `TitleCard_MRBadge_SecretTrigger` (`Ray`, layer=`Default`, col=`BoxCollider`, shader=`Universal Render Pipeline/Unlit`, dist=`3 ft 10 in`)
  - `Btn_LoginNameChip_SURVIVOR` (`Near`, layer=`Default`, col=`BoxCollider`, shader=`Universal Render Pipeline/Unlit`, dist=`4 ft 5 in`)
  - `Btn_LoginNewPlayer` (`Near`, layer=`Default`, col=`BoxCollider`, shader=`Universal Render Pipeline/Unlit`, dist=`4 ft 6 in`)
  - `Btn_Solo` (`Near`, layer=`Default`, col=`BoxCollider`, shader=`Universal Render Pipeline/Unlit`, dist=`4 ft 6 in`)
  - `Btn_Multiplayer` (`Near`, layer=`Default`, col=`BoxCollider`, shader=`Universal Render Pipeline/Unlit`, dist=`4 ft 7 in`)
  - `Btn_ToggleControllerHelp` (`Near`, layer=`Default`, col=`BoxCollider`, shader=`Universal Render Pipeline/Unlit`, dist=`4 ft 9 in`)

### Marker #2 (`bm-02`) — `Screenshot:VR_MenuPlusTrigger` at `01:21` (`+81.9 s`, 2026-12-30T23:31:30Z)
- **Screenshot:** `PlaytestBookmarks/bookmark_02_t01m21s.png`
- **Watchdog Warnings:** `BeltDrift>3.5in`
- **Perf & Phase:** `FPS=72.3` | `avg=13.9 ms` | `1%low=15.8 ms` | `max=16.6 ms` | `Mono=6.0 MB` | `Phase=Lobby (W0, DevRoom=False)`
- **+-10s Local Window (20 s):** `AvgFPS=71.2` | `MinFPS=64.6` | `MaxFrame=130.5 ms` | `Frames>25ms=5` | `Managers=ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off`
- **Spatial:** `XROrigin=(0.506, -1.629, -2.017) yaw=141.2deg` | `roomOriginRoot=(0.000, 0.000, 0.000) rot=(0.0, 0.0, 0.0) (inv=YES)` | `Anchor=78868BD61ECBA984-9046D46DA0A10096` | `FloorOff=0.000 m` | `Portals=10` | `ObsOcc=27` | `ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off`
- **Waist Belt:** `offsetFromHmd=(0.054, 0.960, 0.012) m` | `waist=34 in` | `drop=24 in` | `leftHanded=False`
- **LeftHand:** `Held=None` (`None`) | `CtrlLocalEuler=(347.0, 116.2, 342.5)` `CtrlWorldEuler=(347.0, 257.3, 342.5)` | `PoseLock=False` `IndexCurl=1.00` `MidCurl=0.00`
- **RightHand:** `Held=None` (`None`) | `CtrlLocalEuler=(291.4, 77.2, 20.4)` `CtrlWorldEuler=(291.4, 218.4, 20.4)` | `PoseLock=False` `IndexCurl=0.00` `MidCurl=0.00`
- **Gaze Scene Dump:**
  - `MR_WallCol_C0_E4_17` (`Ray`, layer=`Default`, col=`BoxCollider`, shader=`None`, dist=`14 ft 0 in`)
  - `TitleCard_MRBadge_SecretTrigger` (`Near`, layer=`Default`, col=`BoxCollider`, shader=`Universal Render Pipeline/Unlit`, dist=`7 ft 7 in`)
  - `Btn_Sub_CycleGrab` (`Near`, layer=`Default`, col=`BoxCollider`, shader=`Universal Render Pipeline/Unlit`, dist=`6 ft 0 in`)
  - `Btn_Sub_ToggleBeltHand` (`Near`, layer=`Default`, col=`BoxCollider`, shader=`Universal Render Pipeline/Unlit`, dist=`5 ft 10 in`)
  - `Btn_GroupFistBumpSync` (`Near`, layer=`Default`, col=`BoxCollider`, shader=`Universal Render Pipeline/Unlit`, dist=`5 ft 5 in`)
  - `Btn_EditMRSpace` (`Near`, layer=`Default`, col=`BoxCollider`, shader=`Universal Render Pipeline/Unlit`, dist=`5 ft 7 in`)
  - `Btn_FrameStyle` (`Near`, layer=`Default`, col=`BoxCollider`, shader=`Universal Render Pipeline/Unlit`, dist=`5 ft 8 in`)
  - `Btn_LaunchGame` (`Near`, layer=`Default`, col=`BoxCollider`, shader=`Universal Render Pipeline/Unlit`, dist=`5 ft 4 in`)

## 2. Performance & Manager Telemetry (1 Hz Rolling Window)

- **Window (79 s):** `AvgFPS=70.0` | `MinFPS=31.4` | `PeakAvgMs=31.9` | `Peak1%LowMs=249.5` | `PeakMaxMs=250.0` | `Frames>16.7ms=48` | `Frames>25ms=30` | `PeakMono=11.6 MB`

| t(s) | FPS | Avg ms | 1%Low ms | Max ms | >16.7 | >25 | Mono MB | Zom | Nail | VFX | 3DAud | Managers |
|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---|
| 58 | 63.8 | 15.7 | 15.6 | 139.8 | 1 | 1 | 9.2 | 0 | 0 | 0 | 1 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off |
| 59 | 72.0 | 13.9 | 15.5 | 15.9 | 0 | 0 | 9.2 | 0 | 0 | 0 | 0 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off |
| 60 | 71.9 | 13.9 | 15.5 | 15.6 | 0 | 0 | 9.2 | 0 | 0 | 0 | 0 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off |
| 71 | 40.9 | 24.5 | 70.7 | 250.0 | 7 | 7 | 11.6 | 0 | 0 | 0 | 1 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off |
| 72 | 64.7 | 15.5 | 40.7 | 81.3 | 5 | 3 | 6.6 | 0 | 0 | 0 | 0 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off |
| 73 | 72.1 | 13.9 | 14.6 | 14.9 | 0 | 0 | 6.1 | 0 | 0 | 0 | 0 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off |
| 74 | 71.5 | 14.0 | 15.5 | 15.6 | 0 | 0 | 6.1 | 0 | 0 | 0 | 0 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off |
| 75 | 71.3 | 14.0 | 15.4 | 27.9 | 1 | 1 | 6.1 | 0 | 0 | 0 | 0 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off |
| 76 | 72.4 | 13.8 | 15.1 | 15.1 | 0 | 0 | 5.7 | 0 | 0 | 0 | 0 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off |
| 77 | 71.9 | 13.9 | 15.3 | 16.8 | 1 | 0 | 5.7 | 0 | 0 | 0 | 0 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off |
| 78 | 71.9 | 13.9 | 16.1 | 16.2 | 0 | 0 | 5.8 | 0 | 0 | 0 | 0 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off |
| 79 | 72.1 | 13.9 | 15.3 | 15.5 | 0 | 0 | 6.0 | 0 | 0 | 0 | 0 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off |
| 80 | 72.0 | 13.9 | 15.3 | 15.6 | 0 | 0 | 6.1 | 0 | 0 | 0 | 0 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off |
| 81 | 72.2 | 13.9 | 15.8 | 16.6 | 0 | 0 | 5.7 | 0 | 0 | 0 | 0 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off |
| 82 | 64.6 | 15.5 | 15.3 | 130.5 | 1 | 1 | 5.9 | 0 | 0 | 0 | 0 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off |
| 83 | 70.9 | 14.1 | 15.8 | 24.5 | 1 | 0 | 6.0 | 0 | 0 | 0 | 0 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off |
| 84 | 71.5 | 14.0 | 15.5 | 15.9 | 0 | 0 | 6.1 | 0 | 0 | 0 | 0 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off |
| 85 | 72.8 | 13.7 | 14.8 | 14.9 | 0 | 0 | 6.3 | 0 | 0 | 0 | 0 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off |
| 86 | 72.0 | 13.9 | 15.1 | 15.3 | 0 | 0 | 5.8 | 0 | 0 | 0 | 0 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off |
| 88 | 71.8 | 13.9 | 15.2 | 15.5 | 0 | 0 | 5.9 | 0 | 0 | 0 | 0 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off |
| 89 | 71.7 | 13.9 | 15.2 | 15.3 | 0 | 0 | 6.0 | 0 | 0 | 0 | 0 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off |
| 90 | 72.4 | 13.8 | 15.1 | 15.1 | 0 | 0 | 6.2 | 0 | 0 | 0 | 0 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off |
| 91 | 71.9 | 13.9 | 15.5 | 16.4 | 0 | 0 | 6.3 | 0 | 0 | 0 | 0 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off |
| 92 | 71.8 | 13.9 | 17.1 | 17.9 | 2 | 0 | 5.8 | 0 | 0 | 0 | 0 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off |
| 93 | 72.2 | 13.9 | 15.3 | 16.4 | 0 | 0 | 5.8 | 0 | 0 | 0 | 0 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off |
| 94 | 72.0 | 13.9 | 15.0 | 15.7 | 0 | 0 | 5.7 | 0 | 0 | 0 | 0 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off |
| 95 | 72.0 | 13.9 | 15.2 | 15.4 | 0 | 0 | 5.7 | 0 | 0 | 0 | 0 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off |
| 96 | 72.0 | 13.9 | 15.0 | 15.2 | 0 | 0 | 5.7 | 0 | 0 | 0 | 0 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off |
| 97 | 72.0 | 13.9 | 15.1 | 15.1 | 0 | 0 | 5.7 | 0 | 0 | 0 | 0 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off |
| 98 | 72.1 | 13.9 | 15.2 | 15.4 | 0 | 0 | 5.7 | 0 | 0 | 0 | 0 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off |

## 3. XROrigin Position & Yaw Shifts (>0.01 m or >0.3 deg)

| t(s) | dPos(m) | dYaw(deg) | New XROrigin | Reason | roomOriginRoot Inv | Anchor | FloorOff | Portals/Obs |
|---:|---:|---:|---|---|---|---|---:|---|
| 34.6 | 1.651 | 0.01 | (0.000, -1.651, -0.001) yaw=360.0 | `OpenXROriginReset` | YES | `9E37BA9A8C273E8B-30575AED3FC633E2` | 0.000 | 5/27 |
| 34.6 | 2.666 | 141.18 | (0.506, 0.020, -2.017) yaw=141.2 | `RoomOriginRealigned` | YES | `9E37BA9A8C273E8B-30575AED3FC633E2` | 0.000 | 5/27 |
| 71.5 | 1.649 | 0.01 | (0.506, -1.629, -2.017) yaw=141.2 | `OpenXROriginReset` | YES | `947C31AF90BF32CA-70237304499E11F3` | 0.000 | 3/27 |

## 4. Discrete Gameplay & Network Events (Last 60)

- `+0.0s` **[Session]** FlightRecorder started (v0.9.273, Oculus Quest 3S, session=session_20261230_233008)
- `+0.0s` **[Spatial]** SpatialAlignmentManager.OnOriginResetViewRecenterRequested
- `+15.1s` **[BugMarker]** #1 (bm-01) [Screenshot:VR_MenuPlusTrigger] t=00:15 FPS=72.1 Photo=bookmark_01_t00m15s.png Flags=0
- `+28.0s` **[Lifecycle]** OnApplicationPause(true) — headset lifted or app backgrounded
- `+28.0s` **[Lifecycle]** OnApplicationPause(false) — resumed
- `+34.6s` **[Spatial]** SpatialAlignmentManager.OnOriginResetViewRecenterRequested
- `+34.6s` **[Spatial]** SpatialAlignmentManager.OnRoomOriginRealigned
- `+34.6s` **[Spatial]** SpatialAlignmentManager.OnOriginResetViewRecenterRequested
- `+34.6s` **[Spatial]** SpatialAlignmentManager.OnRoomOriginRealigned
- `+61.0s` **[Lifecycle]** OnApplicationPause(true) — headset lifted or app backgrounded
- `+61.0s` **[Lifecycle]** OnApplicationPause(false) — resumed
- `+71.5s` **[Spatial]** SpatialAlignmentManager.OnOriginResetViewRecenterRequested
- `+71.5s` **[Spatial]** SpatialAlignmentManager.OnRoomOriginRealigned
- `+71.5s` **[Spatial]** SpatialAlignmentManager.OnOriginResetViewRecenterRequested
- `+81.9s` **[BugMarker]** #2 (bm-02) [Screenshot:VR_MenuPlusTrigger] t=01:21 FPS=72.3 Photo=bookmark_02_t01m21s.png Flags=1
- `+97.8s` **[Lifecycle]** OnApplicationPause(true) — headset lifted or app backgrounded
- `+97.8s` **[Lifecycle]** OnApplicationQuit

## 5. Deduplicated Unity Warnings, Errors & Exceptions

- **[Warning]** (x1, `+3.2s..+3.2s`) `[QuestPerformanceProfilerHUD] FPS below 72 (71.8). Throttling VFX pool to 12.`
