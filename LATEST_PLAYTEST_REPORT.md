# Board to Death MR — Annotated Playtest Witness Report (BL-253)

- **Session ID:** `3487C10J1V01VB_20261230_003323` | **App Version:** `v0.9.267` | **Device:** `3487C10J1V01VB` (`3487C10J1V01VB`)
- **Session Start (UTC):** `2026-12-30T00:33:23Z` | **Phase:** `ShoppingBreak` (Wave `1`) | **Bookmarks:** `7`
- **Local Session Folder:** `E:\Antigravity Projects\BarricadeGameQuest\builds\PlaytestReports\3487C10J1V01VB_20261230_003323`

## Overall Playtester Notes

The doorways and windows are clipping somewhat into real space doors and windows and flickering with textures coming in and out. PopUp shops take WAY too much space. They need to be converted to a small hologram that pops up on the wrist of players. During shopping phases, a small hologram of the items to purchase should appear as a floating hologram over the left wrist area of each player where they can click a holographic next, previous or buy button of the object. All the same information should be available. There is also a small holographic radio playing next to it. If the play is not looking at the wrist, they should get a off-screen target indicator telling them to look at their left wrist.

## Timestamped Witness Bookmarks (User Narrative + Engine Snapshot)

### [00:33] bm-01 — `Screenshot:VR_MenuPlusTrigger` (Wave 0 · Lobby)

**Playtester Narrative (What was happening & what felt/looked off):**
> Group fist bump menu cut straight into the controls menu. Figure out an alternative- perhaps on the left angled in towards the player.

- **In-App Screencap (Windows Path):** `E:\Antigravity Projects\BarricadeGameQuest\builds\PlaytestReports\3487C10J1V01VB_20261230_003323\bookmark_01_t00m33s.png`
- **Wall Clock (UTC):** `2026-12-30T00:33:57Z` (`+33.6 s`)
- **Perf:** `FPS=71.7` | `avg=13.87 ms` | `1%low=14.61 ms` | `max=14.85 ms` | `Mono=5.8 MB`
```text
+-10s Window (20s): AvgFPS=71.3 | MinFPS=59.6 | MaxFrame=191.31ms | >25ms=2 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off
Spatial: XROrigin=(0.000, 0.000, 0.000) yaw=0deg | roomOriginRoot=(0.000, 0.000, 0.000) inv=YES | Anchor=5CA95A241BC71B26-A747B3ADAB31AD89 | FloorOff=0m | Portals=1 | Obs=26
Managers: ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off
Belt: offsetFromHmd=(-0.023, -0.554, -0.222) | waist=34in | drop=24in | leftHanded=false
LeftHand: None (None) | PoseLock=false Curl(idx=1, mid=0)
RightHand: None (None) | PoseLock=false Curl(idx=0, mid=0)
Gaze Scene Dump (up to 8 objects):
  - [Ray] MR_WallCol_C0_E4_6 | dist=10 ft 5 in | layer=Default | col=BoxCollider | shader=None
  - [Ray] MR_PhysicsFloorSlab | dist=16 ft 5 in | layer=Default | col=BoxCollider | shader=None
  - [Near] ObstacleCrateOBB | dist=12 ft 5 in | layer=Default | col=BoxCollider | shader=None
  - [Near] ObstacleCrateOBB | dist=13 ft 3 in | layer=Default | col=BoxCollider | shader=None
  - [Near] ObstacleCrateOBB | dist=13 ft 2 in | layer=Default | col=BoxCollider | shader=None
  - [Near] ObstacleCrateOBB | dist=7 ft 2 in | layer=Default | col=BoxCollider | shader=None
  - [Near] ObstacleCrateOBB | dist=7 ft 1 in | layer=Default | col=BoxCollider | shader=None
  - [Near] Btn_CloseControllerHelp | dist=4 ft 6 in | layer=Default | col=BoxCollider | shader=Universal Render Pipeline/Unlit
```

### [01:02] bm-02 — `Screenshot:VR_MenuPlusTrigger` (Wave 0 · Lobby)

**Playtester Narrative (What was happening & what felt/looked off):**
> the mirror is clipping into one of the doors and is inaccessible. Dev mode spawned the special benches for spawning in inaccessible areas. Let's convert the dev mode panels into wrist following panels that should sit like a tablet anchored to the wrist, following the same angle as viewing a watch would. The panel should not be so large as to completely block the player from manipulating things. It should have a button to hide the panel, and another to bring it back. The item spawner, zombie spawner should be combined on to this wrist panel. The costumes and charms can still be found as part of the mirror.

- **In-App Screencap (Windows Path):** `E:\Antigravity Projects\BarricadeGameQuest\builds\PlaytestReports\3487C10J1V01VB_20261230_003323\bookmark_02_t01m02s.png`
- **Wall Clock (UTC):** `2026-12-30T00:34:26Z` (`+62.6 s`)
- **Watchdog Warnings:** `FrameSpike>25ms`
- **Perf:** `FPS=71.8` | `avg=14.07 ms` | `1%low=16.54 ms` | `max=28.67 ms` | `Mono=6.2 MB`
```text
+-10s Window (18s): AvgFPS=69.1 | MinFPS=29.7 | MaxFrame=250ms | >25ms=8 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off
Spatial: XROrigin=(1.334, -0.002, -3.948) yaw=339.6deg | roomOriginRoot=(0.000, 0.000, 0.000) inv=YES | Anchor=3CC153DEF557D9C7-D9448ABB61CC750D | FloorOff=0m | Portals=10 | Obs=27
Managers: ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off
Belt: offsetFromHmd=(-0.104, -0.594, 0.025) | waist=34in | drop=24in | leftHanded=false
LeftHand: None (None) | PoseLock=false Curl(idx=1, mid=0)
RightHand: None (None) | PoseLock=false Curl(idx=0, mid=0)
Gaze Scene Dump (up to 8 objects):
  - [Ray] MR_WallCol_C0_E4_17 | dist=8 ft 5 in | layer=Default | col=BoxCollider | shader=None
  - [Near] TopJamb | dist=6 ft 0 in | layer=Default | col=BoxCollider | shader=None
  - [Near] SideJamb_R | dist=6 ft 0 in | layer=Default | col=BoxCollider | shader=None
  - [Near] WindowOutlineBottom | dist=5 ft 10 in | layer=Default | col=BoxCollider | shader=None
  - [Near] MR_WallCol_C0_E4_18 | dist=6 ft 8 in | layer=Default | col=BoxCollider | shader=None
  - [Near] SplinterHeader | dist=7 ft 10 in | layer=Default | col=BoxCollider | shader=None
  - [Near] TopJamb | dist=7 ft 10 in | layer=Default | col=BoxCollider | shader=None
  - [Near] MR_WallCol_C0_E3_15 | dist=8 ft 1 in | layer=Default | col=BoxCollider | shader=None
```

### [01:39] bm-03 — `Screenshot:VR_MenuPlusTrigger` (Wave 0 · PrepWave1)

**Playtester Narrative (What was happening & what felt/looked off):**
> pre-wave one plank spawn is inaccessible and within the walls and i can't access them. Picking the planks up is jittery in my grip, and also seems to grab at one given location rather than any location on the plank. The planks should be appropriately weighted depending on where i grab it. Reference Boneworks for grab locations and how it affects the ease of handling the object.

- **In-App Screencap (Windows Path):** `E:\Antigravity Projects\BarricadeGameQuest\builds\PlaytestReports\3487C10J1V01VB_20261230_003323\bookmark_03_t01m39s.png`
- **Wall Clock (UTC):** `2026-12-30T00:35:03Z` (`+99.4 s`)
- **Perf:** `FPS=72` | `avg=13.9 ms` | `1%low=14.92 ms` | `max=15.23 ms` | `Mono=6.9 MB`
```text
+-10s Window (20s): AvgFPS=71.2 | MinFPS=62.3 | MaxFrame=157.58ms | >25ms=2 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off
Spatial: XROrigin=(1.334, -0.002, -3.948) yaw=339.6deg | roomOriginRoot=(0.000, 0.000, 0.000) inv=YES | Anchor=3CC153DEF557D9C7-D9448ABB61CC750D | FloorOff=0m | Portals=10 | Obs=27
Managers: ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off
Belt: offsetFromHmd=(0.250, -0.542, 0.038) | waist=34in | drop=24in | leftHanded=false
LeftHand: None (None) | PoseLock=false Curl(idx=1, mid=0)
RightHand: None (None) | PoseLock=false Curl(idx=0, mid=0)
Gaze Scene Dump (up to 8 objects):
  - [Ray] ObstacleCrateOBB | dist=5 ft 6 in | layer=Default | col=BoxCollider | shader=None
  - [Ray] MR_PhysicsFloorSlab | dist=13 ft 6 in | layer=Default | col=BoxCollider | shader=None
  - [Near] ObstacleCrateOBB | dist=10 ft 10 in | layer=Default | col=BoxCollider | shader=None
  - [Near] Starter_OakPlank_2 | dist=6 ft 6 in | layer=Default | col=BoxCollider | shader=BarricadeGameQuest/ComicHorrorToon
  - [Near] Starter_PinePlank_2 | dist=10 ft 2 in | layer=Default | col=BoxCollider | shader=BarricadeGameQuest/ComicHorrorToon
  - [Near] Starter_OakPlank_1 | dist=8 ft 1 in | layer=Default | col=BoxCollider | shader=BarricadeGameQuest/ComicHorrorToon
  - [Near] Starter_PinePlank_1 | dist=12 ft 3 in | layer=Default | col=BoxCollider | shader=BarricadeGameQuest/ComicHorrorToon
```

### [02:05] bm-04 — `Screenshot:VR_MenuPlusTrigger` (Wave 0 · PrepWave1)

**Playtester Narrative (What was happening & what felt/looked off):**
> during gameplay, there seems to be a random black bar that is not associated with a window blocking part of the gameplay space, and also clipping into the ceiling.

- **In-App Screencap (Windows Path):** `E:\Antigravity Projects\BarricadeGameQuest\builds\PlaytestReports\3487C10J1V01VB_20261230_003323\bookmark_04_t02m05s.png`
- **Wall Clock (UTC):** `2026-12-30T00:35:29Z` (`+125.1 s`)
- **Perf:** `FPS=72` | `avg=13.87 ms` | `1%low=14.78 ms` | `max=15.1 ms` | `Mono=7.3 MB`
```text
+-10s Window (20s): AvgFPS=71.4 | MinFPS=59.9 | MaxFrame=185.72ms | >25ms=1 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off
Spatial: XROrigin=(1.334, -0.002, -3.948) yaw=339.6deg | roomOriginRoot=(0.000, 0.000, 0.000) inv=YES | Anchor=3CC153DEF557D9C7-D9448ABB61CC750D | FloorOff=0m | Portals=10 | Obs=27
Managers: ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off
Belt: offsetFromHmd=(-0.324, -0.505, -0.154) | waist=34in | drop=24in | leftHanded=false
LeftHand: None (None) | PoseLock=false Curl(idx=1, mid=0)
RightHand: Prop (Starter_OakPlank_2) | PoseLock=false Curl(idx=0, mid=1)
Gaze Scene Dump (up to 8 objects):
  - [Ray] MR_WallCol_C0_E4_17 | dist=7 ft 8 in | layer=Default | col=BoxCollider | shader=None
  - [Ray] MR_PhysicsFloorSlab | dist=8 ft 6 in | layer=Default | col=BoxCollider | shader=None
  - [Near] ObstacleCrateOBB | dist=8 ft 1 in | layer=Default | col=BoxCollider | shader=None
  - [Near] MR_WallCol_C0_E4_20 | dist=8 ft 10 in | layer=Default | col=BoxCollider | shader=None
  - [Near] MR_WallCol_C0_E4_18 | dist=6 ft 11 in | layer=Default | col=BoxCollider | shader=None
  - [Near] MR_WallCol_C0_E3_16 | dist=8 ft 0 in | layer=Default | col=BoxCollider | shader=None
  - [Near] SideJamb_L | dist=7 ft 11 in | layer=Default | col=CapsuleCollider | shader=None
  - [Near] SplinterJamb_L | dist=7 ft 9 in | layer=Default | col=BoxCollider | shader=None
```

### [02:30] bm-05 — `Screenshot:VR_MenuPlusTrigger` (Wave 1 · ActiveWave)

**Playtester Narrative (What was happening & what felt/looked off):**
> Grip on flashlight is still awkward. C grip should be around the right side if i grab from the right, left side of the flashlight if i grab with my left hand.  Still can't tactical reload the nailgun.

- **In-App Screencap (Windows Path):** `E:\Antigravity Projects\BarricadeGameQuest\builds\PlaytestReports\3487C10J1V01VB_20261230_003323\bookmark_05_t02m30s.png`
- **Wall Clock (UTC):** `2026-12-30T00:35:55Z` (`+150.5 s`)
- **Perf:** `FPS=69.3` | `avg=13.87 ms` | `1%low=14.92 ms` | `max=21.21 ms` | `Mono=8.2 MB`
```text
+-10s Window (18s): AvgFPS=70.4 | MinFPS=57.9 | MaxFrame=250ms | >25ms=7 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off
Spatial: XROrigin=(1.334, -0.002, -3.948) yaw=339.6deg | roomOriginRoot=(0.000, 0.000, 0.000) inv=YES | Anchor=3CC153DEF557D9C7-D9448ABB61CC750D | FloorOff=0m | Portals=10 | Obs=27
Managers: ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off
Belt: offsetFromHmd=(0.227, -0.532, -0.171) | waist=34in | drop=24in | leftHanded=false
LeftHand: Flashlight (Starter_Flashlight) | PoseLock=true Curl(idx=0.481, mid=0.505) | Delta(p=-3.25deg, y=-67.2deg) Tilt=38deg Ammo=0/0
RightHand: NailGun (Starter_NailGun) | PoseLock=true Curl(idx=0.147, mid=0.838) | Delta(p=-37.99deg, y=-1.03deg) Tilt=38deg Ammo=20/20
Gaze Scene Dump (up to 8 objects):
  - [Ray] ObstacleCrateOBB | dist=3 ft 9 in | layer=Default | col=BoxCollider | shader=None
  - [Ray] Starter_PinePlank_1 | dist=11 ft 2 in | layer=Default | col=BoxCollider | shader=BarricadeGameQuest/ComicHorrorToon
  - [Ray] MR_PhysicsFloorSlab | dist=11 ft 6 in | layer=Default | col=BoxCollider | shader=None
  - [Near] ObstacleCrateOBB | dist=10 ft 4 in | layer=Default | col=BoxCollider | shader=None
  - [Near] Starter_OakPlank_1 | dist=9 ft 0 in | layer=Default | col=BoxCollider | shader=BarricadeGameQuest/ComicHorrorToon
  - [Near] Starter_PinePlank_2 | dist=10 ft 3 in | layer=Default | col=BoxCollider | shader=BarricadeGameQuest/ComicHorrorToon
```

### [02:58] bm-06 — `Screenshot:VR_MenuPlusTrigger` (Wave 1 · ActiveWave)

**Playtester Narrative (What was happening & what felt/looked off):**
> zombies should be hit, then blink red, have hit animation reaction, and freeze for 0.5 seconds.

- **In-App Screencap (Windows Path):** `E:\Antigravity Projects\BarricadeGameQuest\builds\PlaytestReports\3487C10J1V01VB_20261230_003323\bookmark_06_t02m58s.png`
- **Wall Clock (UTC):** `2026-12-30T00:36:22Z` (`+178.6 s`)
- **Perf:** `FPS=72` | `avg=13.88 ms` | `1%low=14.62 ms` | `max=14.91 ms` | `Mono=7.4 MB`
```text
+-10s Window (20s): AvgFPS=71 | MinFPS=59.6 | MaxFrame=184.56ms | >25ms=8 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off
Spatial: XROrigin=(1.334, -0.002, -3.948) yaw=339.6deg | roomOriginRoot=(0.000, 0.000, 0.000) inv=YES | Anchor=3CC153DEF557D9C7-D9448ABB61CC750D | FloorOff=0m | Portals=10 | Obs=27
Managers: ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off
Belt: offsetFromHmd=(0.116, -0.585, 0.052) | waist=34in | drop=24in | leftHanded=false
LeftHand: Flashlight (Starter_Flashlight) | PoseLock=true Curl(idx=0.481, mid=0.505) | Delta(p=-33.42deg, y=-18.87deg) Tilt=38deg Ammo=0/0
RightHand: NailGun (Starter_NailGun) | PoseLock=true Curl(idx=0.147, mid=0.838) | Delta(p=-37.93deg, y=-2.52deg) Tilt=38deg Ammo=19/20
Gaze Scene Dump (up to 8 objects):
  - [Ray] Head | dist=13 ft 5 in | layer=Default | col=BoxCollider | shader=None
  - [Ray] MR_WallCol_C0_E11_34 | dist=15 ft 11 in | layer=Default | col=BoxCollider | shader=None
  - [Ray] MR_WallCol_C0_E10_33 | dist=15 ft 11 in | layer=Default | col=BoxCollider | shader=None
  - [Near] SplinterJamb_R | dist=4 ft 10 in | layer=Default | col=BoxCollider | shader=None
  - [Near] SplinterHeader | dist=5 ft 2 in | layer=Default | col=BoxCollider | shader=None
  - [Near] SideJamb_L | dist=9 ft 10 in | layer=Default | col=CapsuleCollider | shader=None
  - [Near] MR_WallCol_C0_E1_5 | dist=11 ft 0 in | layer=Default | col=BoxCollider | shader=None
  - [Near] SplinterHeader | dist=11 ft 0 in | layer=Default | col=BoxCollider | shader=None
```

### [03:19] bm-07 — `Screenshot:VR_MenuPlusTrigger` (Wave 1 · ActiveWave)

**Playtester Narrative (What was happening & what felt/looked off):**
> limb deformations when ragdolling seem a bit too extreme instead of falling in place. The nail gun does not carry that kind of punch velocity to make them flip.

- **In-App Screencap (Windows Path):** `E:\Antigravity Projects\BarricadeGameQuest\builds\PlaytestReports\3487C10J1V01VB_20261230_003323\bookmark_07_t03m19s.png`
- **Wall Clock (UTC):** `2026-12-30T00:36:43Z` (`+199.9 s`)
- **Watchdog Warnings:** `FrameSpike>25ms`
- **Perf:** `FPS=37` | `avg=13.89 ms` | `1%low=14.92 ms` | `max=209.18 ms` | `Mono=7.5 MB`
```text
+-10s Window (20s): AvgFPS=70.7 | MinFPS=46.9 | MaxFrame=209.18ms | >25ms=4 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off
Spatial: XROrigin=(1.334, -0.002, -3.948) yaw=339.6deg | roomOriginRoot=(0.000, 0.000, 0.000) inv=YES | Anchor=3CC153DEF557D9C7-D9448ABB61CC750D | FloorOff=0m | Portals=10 | Obs=27
Managers: ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off
Belt: offsetFromHmd=(0.104, -0.589, 0.049) | waist=34in | drop=24in | leftHanded=false
LeftHand: Flashlight (Starter_Flashlight) | PoseLock=true Curl(idx=0.481, mid=0.505) | Delta(p=-30.7deg, y=-22.73deg) Tilt=38deg Ammo=0/0
RightHand: NailGun (Starter_NailGun) | PoseLock=true Curl(idx=0.147, mid=0.838) | Delta(p=-37.42deg, y=-7.05deg) Tilt=38deg Ammo=14/20
Gaze Scene Dump (up to 8 objects):
  - [Ray] Head | dist=14 ft 0 in | layer=Default | col=BoxCollider | shader=None
  - [Ray] ObstacleCrateOBB | dist=15 ft 9 in | layer=Default | col=BoxCollider | shader=None
  - [Ray] MR_WallCol_C0_E0_0 | dist=16 ft 9 in | layer=Default | col=BoxCollider | shader=None
  - [Near] SplinterJamb_R | dist=4 ft 10 in | layer=Default | col=BoxCollider | shader=None
  - [Near] SplinterHeader | dist=5 ft 1 in | layer=Default | col=BoxCollider | shader=None
  - [Near] SideJamb_L | dist=9 ft 9 in | layer=Default | col=CapsuleCollider | shader=None
  - [Near] MR_WallCol_C0_E1_5 | dist=11 ft 0 in | layer=Default | col=BoxCollider | shader=None
  - [Near] SplinterHeader | dist=10 ft 11 in | layer=Default | col=BoxCollider | shader=None
```

---

## Raw Flight Recorder Telemetry & Logcat Appendix

<!-- PlaytestReportMeta: deviceLabel=3487C10J1V01VB | deviceSerial=3487C10J1V01VB | appVersion=0.9.267 | pulledAt=2026-12-30T00:50:41Z | sessionId=3487C10J1V01VB_20261230_003323 -->
# Board to Death MR — Live Quest Playtest Flight Recorder

- **App Version:** `v0.9.267` (`com.dyip16.boardtodeathmr`)
- **Device:** `Oculus Quest 3S` | **OS:** `Android OS 14 / API-34 (UP1A.231005.007.A1/4183210031400610)` | **Graphics:** `Adreno (TM) 740`
- **Session Start (UTC):** `2026-12-30T00:33:23Z` | **Uptime:** `262.6 s` | **Flush Trigger:** `OnDestroy`
- **Active Phase:** `ShoppingBreak` (Wave `1`) | **Bug Markers:** `7` | **Origin Shifts:** `1` | **Warn/Err Total:** `6`
- **Spatial Lock:** `XROrigin=(1.334, -0.002, -3.948) yaw=339.6deg` | `roomOriginRoot=(0.000, 0.000, 0.000) rot=(0.0, 0.0, 0.0) (invariant=YES)` | `LockedAnchor=3CC153DEF557D9C7-D9448ABB61CC750D` | `FloorOffset=0.000 m` | `Portals=10` | `ObstacleOccluders=27`
- **Managers Now:** `ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off`

## 1. Bug Marker Snapshots

### Marker #1 (`bm-01`) — `Screenshot:VR_MenuPlusTrigger` at `00:33` (`+33.7 s`, 2026-12-30T00:33:57Z)
- **Screenshot:** `PlaytestBookmarks/bookmark_01_t00m33s.png`
- **Perf & Phase:** `FPS=71.7` | `avg=13.9 ms` | `1%low=14.6 ms` | `max=14.8 ms` | `Mono=5.8 MB` | `Phase=Lobby (W0, DevRoom=False)`
- **+-10s Local Window (20 s):** `AvgFPS=71.3` | `MinFPS=59.6` | `MaxFrame=191.3 ms` | `Frames>25ms=2` | `Managers=ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off`
- **Spatial:** `XROrigin=(0.000, 0.000, 0.000) yaw=0.0deg` | `roomOriginRoot=(0.000, 0.000, 0.000) rot=(0.0, 0.0, 0.0) (inv=YES)` | `Anchor=5CA95A241BC71B26-A747B3ADAB31AD89` | `FloorOff=0.000 m` | `Portals=1` | `ObsOcc=26` | `ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off`
- **Waist Belt:** `offsetFromHmd=(-0.023, -0.554, -0.222) m` | `waist=34 in` | `drop=24 in` | `leftHanded=False`
- **LeftHand:** `Held=None` (`None`) | `CtrlLocalEuler=(358.3, 3.1, 357.0)` `CtrlWorldEuler=(358.3, 3.1, 357.0)` | `PoseLock=False` `IndexCurl=1.00` `MidCurl=0.00`
- **RightHand:** `Held=None` (`None`) | `CtrlLocalEuler=(354.8, 347.1, 20.1)` `CtrlWorldEuler=(354.8, 347.1, 20.1)` | `PoseLock=False` `IndexCurl=0.00` `MidCurl=0.00`
- **Gaze Scene Dump:**
  - `MR_WallCol_C0_E4_6` (`Ray`, layer=`Default`, col=`BoxCollider`, shader=`None`, dist=`10 ft 5 in`)
  - `MR_PhysicsFloorSlab` (`Ray`, layer=`Default`, col=`BoxCollider`, shader=`None`, dist=`16 ft 5 in`)
  - `ObstacleCrateOBB` (`Near`, layer=`Default`, col=`BoxCollider`, shader=`None`, dist=`12 ft 5 in`)
  - `ObstacleCrateOBB` (`Near`, layer=`Default`, col=`BoxCollider`, shader=`None`, dist=`13 ft 3 in`)
  - `ObstacleCrateOBB` (`Near`, layer=`Default`, col=`BoxCollider`, shader=`None`, dist=`13 ft 2 in`)
  - `ObstacleCrateOBB` (`Near`, layer=`Default`, col=`BoxCollider`, shader=`None`, dist=`7 ft 2 in`)
  - `ObstacleCrateOBB` (`Near`, layer=`Default`, col=`BoxCollider`, shader=`None`, dist=`7 ft 1 in`)
  - `Btn_CloseControllerHelp` (`Near`, layer=`Default`, col=`BoxCollider`, shader=`Universal Render Pipeline/Unlit`, dist=`4 ft 6 in`)

### Marker #2 (`bm-02`) — `Screenshot:VR_MenuPlusTrigger` at `01:02` (`+62.6 s`, 2026-12-30T00:34:26Z)
- **Screenshot:** `PlaytestBookmarks/bookmark_02_t01m02s.png`
- **Watchdog Warnings:** `FrameSpike>25ms`
- **Perf & Phase:** `FPS=71.8` | `avg=14.1 ms` | `1%low=16.5 ms` | `max=28.7 ms` | `Mono=6.2 MB` | `Phase=Lobby (W0, DevRoom=True)`
- **+-10s Local Window (18 s):** `AvgFPS=69.1` | `MinFPS=29.7` | `MaxFrame=250.0 ms` | `Frames>25ms=8` | `Managers=ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off`
- **Spatial:** `XROrigin=(1.334, -0.002, -3.948) yaw=339.6deg` | `roomOriginRoot=(0.000, 0.000, 0.000) rot=(0.0, 0.0, 0.0) (inv=YES)` | `Anchor=3CC153DEF557D9C7-D9448ABB61CC750D` | `FloorOff=0.000 m` | `Portals=10` | `ObsOcc=27` | `ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off`
- **Waist Belt:** `offsetFromHmd=(-0.104, -0.594, 0.025) m` | `waist=34 in` | `drop=24 in` | `leftHanded=False`
- **LeftHand:** `Held=None` (`None`) | `CtrlLocalEuler=(9.4, 95.1, 353.5)` `CtrlWorldEuler=(9.4, 74.7, 353.5)` | `PoseLock=False` `IndexCurl=1.00` `MidCurl=0.00`
- **RightHand:** `Held=None` (`None`) | `CtrlLocalEuler=(329.4, 61.8, 11.3)` `CtrlWorldEuler=(329.4, 41.5, 11.3)` | `PoseLock=False` `IndexCurl=0.00` `MidCurl=0.00`
- **Gaze Scene Dump:**
  - `MR_WallCol_C0_E4_17` (`Ray`, layer=`Default`, col=`BoxCollider`, shader=`None`, dist=`8 ft 5 in`)
  - `TopJamb` (`Near`, layer=`Default`, col=`BoxCollider`, shader=`None`, dist=`6 ft 0 in`)
  - `SideJamb_R` (`Near`, layer=`Default`, col=`BoxCollider`, shader=`None`, dist=`6 ft 0 in`)
  - `WindowOutlineBottom` (`Near`, layer=`Default`, col=`BoxCollider`, shader=`None`, dist=`5 ft 10 in`)
  - `MR_WallCol_C0_E4_18` (`Near`, layer=`Default`, col=`BoxCollider`, shader=`None`, dist=`6 ft 8 in`)
  - `SplinterHeader` (`Near`, layer=`Default`, col=`BoxCollider`, shader=`None`, dist=`7 ft 10 in`)
  - `TopJamb` (`Near`, layer=`Default`, col=`BoxCollider`, shader=`None`, dist=`7 ft 10 in`)
  - `MR_WallCol_C0_E3_15` (`Near`, layer=`Default`, col=`BoxCollider`, shader=`None`, dist=`8 ft 1 in`)

### Marker #3 (`bm-03`) — `Screenshot:VR_MenuPlusTrigger` at `01:39` (`+99.4 s`, 2026-12-30T00:35:03Z)
- **Screenshot:** `PlaytestBookmarks/bookmark_03_t01m39s.png`
- **Perf & Phase:** `FPS=72.0` | `avg=13.9 ms` | `1%low=14.9 ms` | `max=15.2 ms` | `Mono=6.9 MB` | `Phase=PrepWave1 (W0, DevRoom=False)`
- **+-10s Local Window (20 s):** `AvgFPS=71.2` | `MinFPS=62.3` | `MaxFrame=157.6 ms` | `Frames>25ms=2` | `Managers=ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off`
- **Spatial:** `XROrigin=(1.334, -0.002, -3.948) yaw=339.6deg` | `roomOriginRoot=(0.000, 0.000, 0.000) rot=(0.0, 0.0, 0.0) (inv=YES)` | `Anchor=3CC153DEF557D9C7-D9448ABB61CC750D` | `FloorOff=0.000 m` | `Portals=10` | `ObsOcc=27` | `ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off`
- **Waist Belt:** `offsetFromHmd=(0.250, -0.542, 0.038) m` | `waist=34 in` | `drop=24 in` | `leftHanded=False`
- **LeftHand:** `Held=None` (`None`) | `CtrlLocalEuler=(13.8, 273.3, 0.7)` `CtrlWorldEuler=(13.8, 252.9, 0.7)` | `PoseLock=False` `IndexCurl=1.00` `MidCurl=0.00`
- **RightHand:** `Held=None` (`None`) | `CtrlLocalEuler=(10.9, 233.8, 37.2)` `CtrlWorldEuler=(10.9, 213.4, 37.2)` | `PoseLock=False` `IndexCurl=0.00` `MidCurl=0.00`
- **Gaze Scene Dump:**
  - `ObstacleCrateOBB` (`Ray`, layer=`Default`, col=`BoxCollider`, shader=`None`, dist=`5 ft 6 in`)
  - `MR_PhysicsFloorSlab` (`Ray`, layer=`Default`, col=`BoxCollider`, shader=`None`, dist=`13 ft 6 in`)
  - `ObstacleCrateOBB` (`Near`, layer=`Default`, col=`BoxCollider`, shader=`None`, dist=`10 ft 10 in`)
  - `Starter_OakPlank_2` (`Near`, layer=`Default`, col=`BoxCollider`, shader=`BarricadeGameQuest/ComicHorrorToon`, dist=`6 ft 6 in`)
  - `Starter_PinePlank_2` (`Near`, layer=`Default`, col=`BoxCollider`, shader=`BarricadeGameQuest/ComicHorrorToon`, dist=`10 ft 2 in`)
  - `Starter_OakPlank_1` (`Near`, layer=`Default`, col=`BoxCollider`, shader=`BarricadeGameQuest/ComicHorrorToon`, dist=`8 ft 1 in`)
  - `Starter_PinePlank_1` (`Near`, layer=`Default`, col=`BoxCollider`, shader=`BarricadeGameQuest/ComicHorrorToon`, dist=`12 ft 3 in`)

### Marker #4 (`bm-04`) — `Screenshot:VR_MenuPlusTrigger` at `02:05` (`+125.1 s`, 2026-12-30T00:35:29Z)
- **Screenshot:** `PlaytestBookmarks/bookmark_04_t02m05s.png`
- **Perf & Phase:** `FPS=72.0` | `avg=13.9 ms` | `1%low=14.8 ms` | `max=15.1 ms` | `Mono=7.3 MB` | `Phase=PrepWave1 (W0, DevRoom=False)`
- **+-10s Local Window (20 s):** `AvgFPS=71.4` | `MinFPS=59.9` | `MaxFrame=185.7 ms` | `Frames>25ms=1` | `Managers=ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off`
- **Spatial:** `XROrigin=(1.334, -0.002, -3.948) yaw=339.6deg` | `roomOriginRoot=(0.000, 0.000, 0.000) rot=(0.0, 0.0, 0.0) (inv=YES)` | `Anchor=3CC153DEF557D9C7-D9448ABB61CC750D` | `FloorOff=0.000 m` | `Portals=10` | `ObsOcc=27` | `ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off`
- **Waist Belt:** `offsetFromHmd=(-0.324, -0.505, -0.154) m` | `waist=34 in` | `drop=24 in` | `leftHanded=False`
- **LeftHand:** `Held=None` (`None`) | `CtrlLocalEuler=(352.4, 108.3, 346.0)` `CtrlWorldEuler=(352.4, 87.9, 346.0)` | `PoseLock=False` `IndexCurl=1.00` `MidCurl=0.00`
- **RightHand:** `Held=Prop` (`Starter_OakPlank_2`) | `CtrlLocalEuler=(294.8, 60.4, 110.2)` `CtrlWorldEuler=(294.8, 40.0, 110.2)` | `PoseLock=False` `IndexCurl=0.00` `MidCurl=1.00`
- **Gaze Scene Dump:**
  - `MR_WallCol_C0_E4_17` (`Ray`, layer=`Default`, col=`BoxCollider`, shader=`None`, dist=`7 ft 8 in`)
  - `MR_PhysicsFloorSlab` (`Ray`, layer=`Default`, col=`BoxCollider`, shader=`None`, dist=`8 ft 6 in`)
  - `ObstacleCrateOBB` (`Near`, layer=`Default`, col=`BoxCollider`, shader=`None`, dist=`8 ft 1 in`)
  - `MR_WallCol_C0_E4_20` (`Near`, layer=`Default`, col=`BoxCollider`, shader=`None`, dist=`8 ft 10 in`)
  - `MR_WallCol_C0_E4_18` (`Near`, layer=`Default`, col=`BoxCollider`, shader=`None`, dist=`6 ft 11 in`)
  - `MR_WallCol_C0_E3_16` (`Near`, layer=`Default`, col=`BoxCollider`, shader=`None`, dist=`8 ft 0 in`)
  - `SideJamb_L` (`Near`, layer=`Default`, col=`CapsuleCollider`, shader=`None`, dist=`7 ft 11 in`)
  - `SplinterJamb_L` (`Near`, layer=`Default`, col=`BoxCollider`, shader=`None`, dist=`7 ft 9 in`)

### Marker #5 (`bm-05`) — `Screenshot:VR_MenuPlusTrigger` at `02:30` (`+150.5 s`, 2026-12-30T00:35:55Z)
- **Screenshot:** `PlaytestBookmarks/bookmark_05_t02m30s.png`
- **Perf & Phase:** `FPS=69.3` | `avg=13.9 ms` | `1%low=14.9 ms` | `max=21.2 ms` | `Mono=8.2 MB` | `Phase=ActiveWave (W1, DevRoom=False)`
- **+-10s Local Window (18 s):** `AvgFPS=70.4` | `MinFPS=57.9` | `MaxFrame=250.0 ms` | `Frames>25ms=7` | `Managers=ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off`
- **Spatial:** `XROrigin=(1.334, -0.002, -3.948) yaw=339.6deg` | `roomOriginRoot=(0.000, 0.000, 0.000) rot=(0.0, 0.0, 0.0) (inv=YES)` | `Anchor=3CC153DEF557D9C7-D9448ABB61CC750D` | `FloorOff=0.000 m` | `Portals=10` | `ObsOcc=27` | `ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off`
- **Waist Belt:** `offsetFromHmd=(0.227, -0.532, -0.171) m` | `waist=34 in` | `drop=24 in` | `leftHanded=False`
- **LeftHand:** `Held=Flashlight` (`Starter_Flashlight`) | `CtrlLocalEuler=(304.3, 74.3, 245.9)` `CtrlWorldEuler=(304.3, 53.9, 245.9)` | `PoseLock=True` `IndexCurl=0.48` `MidCurl=0.50`
  - Weapon Telemetry: `WepFwdEuler=(307.6, 346.7, 0.0)` | `DeltaVsCtrl(pitch=-3.3deg, yaw=-67.2deg)` | `AttachPos=(0.029, 0.000, -0.040)` `AttachEuler=(322.0, 0.0, 0.0)` | `WristTilt=38.0deg` | `Ammo=0/0` `Reloading=False`
- **RightHand:** `Held=NailGun` (`Starter_NailGun`) | `CtrlLocalEuler=(310.8, 350.9, 358.4)` `CtrlWorldEuler=(310.8, 330.5, 358.4)` | `PoseLock=True` `IndexCurl=0.15` `MidCurl=0.84`
  - Weapon Telemetry: `WepFwdEuler=(348.8, 329.5, 0.0)` | `DeltaVsCtrl(pitch=-38.0deg, yaw=-1.0deg)` | `AttachPos=(0.000, 0.013, -0.014)` `AttachEuler=(322.0, 0.0, 0.0)` | `WristTilt=38.0deg` | `Ammo=20/20` `Reloading=False`
- **Gaze Scene Dump:**
  - `ObstacleCrateOBB` (`Ray`, layer=`Default`, col=`BoxCollider`, shader=`None`, dist=`3 ft 9 in`)
  - `Starter_PinePlank_1` (`Ray`, layer=`Default`, col=`BoxCollider`, shader=`BarricadeGameQuest/ComicHorrorToon`, dist=`11 ft 2 in`)
  - `MR_PhysicsFloorSlab` (`Ray`, layer=`Default`, col=`BoxCollider`, shader=`None`, dist=`11 ft 6 in`)
  - `ObstacleCrateOBB` (`Near`, layer=`Default`, col=`BoxCollider`, shader=`None`, dist=`10 ft 4 in`)
  - `Starter_OakPlank_1` (`Near`, layer=`Default`, col=`BoxCollider`, shader=`BarricadeGameQuest/ComicHorrorToon`, dist=`9 ft 0 in`)
  - `Starter_PinePlank_2` (`Near`, layer=`Default`, col=`BoxCollider`, shader=`BarricadeGameQuest/ComicHorrorToon`, dist=`10 ft 3 in`)

### Marker #6 (`bm-06`) — `Screenshot:VR_MenuPlusTrigger` at `02:58` (`+178.6 s`, 2026-12-30T00:36:22Z)
- **Screenshot:** `PlaytestBookmarks/bookmark_06_t02m58s.png`
- **Perf & Phase:** `FPS=72.0` | `avg=13.9 ms` | `1%low=14.6 ms` | `max=14.9 ms` | `Mono=7.4 MB` | `Phase=ActiveWave (W1, DevRoom=False)`
- **+-10s Local Window (20 s):** `AvgFPS=71.0` | `MinFPS=59.6` | `MaxFrame=184.6 ms` | `Frames>25ms=8` | `Managers=ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off`
- **Spatial:** `XROrigin=(1.334, -0.002, -3.948) yaw=339.6deg` | `roomOriginRoot=(0.000, 0.000, 0.000) rot=(0.0, 0.0, 0.0) (inv=YES)` | `Anchor=3CC153DEF557D9C7-D9448ABB61CC750D` | `FloorOff=0.000 m` | `Portals=10` | `ObsOcc=27` | `ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off`
- **Waist Belt:** `offsetFromHmd=(0.116, -0.585, 0.052) m` | `waist=34 in` | `drop=24 in` | `leftHanded=False`
- **LeftHand:** `Held=Flashlight` (`Starter_Flashlight`) | `CtrlLocalEuler=(330.4, 288.9, 328.4)` `CtrlWorldEuler=(330.4, 268.5, 328.4)` | `PoseLock=True` `IndexCurl=0.48` `MidCurl=0.50`
  - Weapon Telemetry: `WepFwdEuler=(3.8, 249.6, 0.0)` | `DeltaVsCtrl(pitch=-33.4deg, yaw=-18.9deg)` | `AttachPos=(0.029, 0.000, -0.040)` `AttachEuler=(322.0, 0.0, 0.0)` | `WristTilt=38.0deg` | `Ammo=0/0` `Reloading=False`
- **RightHand:** `Held=NailGun` (`Starter_NailGun`) | `CtrlLocalEuler=(326.0, 272.3, 355.9)` `CtrlWorldEuler=(326.0, 251.9, 355.9)` | `PoseLock=True` `IndexCurl=0.15` `MidCurl=0.84`
  - Weapon Telemetry: `WepFwdEuler=(3.9, 249.4, 0.0)` | `DeltaVsCtrl(pitch=-37.9deg, yaw=-2.5deg)` | `AttachPos=(0.000, 0.013, -0.014)` `AttachEuler=(322.0, 0.0, 0.0)` | `WristTilt=38.0deg` | `Ammo=19/20` `Reloading=False`
- **Gaze Scene Dump:**
  - `Head` (`Ray`, layer=`Default`, col=`BoxCollider`, shader=`None`, dist=`13 ft 5 in`)
  - `MR_WallCol_C0_E11_34` (`Ray`, layer=`Default`, col=`BoxCollider`, shader=`None`, dist=`15 ft 11 in`)
  - `MR_WallCol_C0_E10_33` (`Ray`, layer=`Default`, col=`BoxCollider`, shader=`None`, dist=`15 ft 11 in`)
  - `SplinterJamb_R` (`Near`, layer=`Default`, col=`BoxCollider`, shader=`None`, dist=`4 ft 10 in`)
  - `SplinterHeader` (`Near`, layer=`Default`, col=`BoxCollider`, shader=`None`, dist=`5 ft 2 in`)
  - `SideJamb_L` (`Near`, layer=`Default`, col=`CapsuleCollider`, shader=`None`, dist=`9 ft 10 in`)
  - `MR_WallCol_C0_E1_5` (`Near`, layer=`Default`, col=`BoxCollider`, shader=`None`, dist=`11 ft 0 in`)
  - `SplinterHeader` (`Near`, layer=`Default`, col=`BoxCollider`, shader=`None`, dist=`11 ft 0 in`)

### Marker #7 (`bm-07`) — `Screenshot:VR_MenuPlusTrigger` at `03:19` (`+199.9 s`, 2026-12-30T00:36:43Z)
- **Screenshot:** `PlaytestBookmarks/bookmark_07_t03m19s.png`
- **Watchdog Warnings:** `FrameSpike>25ms`
- **Perf & Phase:** `FPS=37.0` | `avg=13.9 ms` | `1%low=14.9 ms` | `max=209.2 ms` | `Mono=7.5 MB` | `Phase=ActiveWave (W1, DevRoom=False)`
- **+-10s Local Window (20 s):** `AvgFPS=70.7` | `MinFPS=46.9` | `MaxFrame=209.2 ms` | `Frames>25ms=4` | `Managers=ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off`
- **Spatial:** `XROrigin=(1.334, -0.002, -3.948) yaw=339.6deg` | `roomOriginRoot=(0.000, 0.000, 0.000) rot=(0.0, 0.0, 0.0) (inv=YES)` | `Anchor=3CC153DEF557D9C7-D9448ABB61CC750D` | `FloorOff=0.000 m` | `Portals=10` | `ObsOcc=27` | `ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off`
- **Waist Belt:** `offsetFromHmd=(0.104, -0.589, 0.049) m` | `waist=34 in` | `drop=24 in` | `leftHanded=False`
- **LeftHand:** `Held=Flashlight` (`Starter_Flashlight`) | `CtrlLocalEuler=(348.7, 284.9, 323.7)` `CtrlWorldEuler=(348.7, 264.5, 323.7)` | `PoseLock=True` `IndexCurl=0.48` `MidCurl=0.50`
  - Weapon Telemetry: `WepFwdEuler=(19.4, 241.8, 0.0)` | `DeltaVsCtrl(pitch=-30.7deg, yaw=-22.7deg)` | `AttachPos=(0.029, 0.000, -0.040)` `AttachEuler=(322.0, 0.0, 0.0)` | `WristTilt=38.0deg` | `Ammo=0/0` `Reloading=False`
- **RightHand:** `Held=NailGun` (`Starter_NailGun`) | `CtrlLocalEuler=(324.6, 275.1, 348.5)` `CtrlWorldEuler=(324.6, 254.7, 348.5)` | `PoseLock=True` `IndexCurl=0.15` `MidCurl=0.84`
  - Weapon Telemetry: `WepFwdEuler=(2.0, 247.7, 0.0)` | `DeltaVsCtrl(pitch=-37.4deg, yaw=-7.1deg)` | `AttachPos=(0.000, 0.013, -0.014)` `AttachEuler=(322.0, 0.0, 0.0)` | `WristTilt=38.0deg` | `Ammo=14/20` `Reloading=False`
- **Gaze Scene Dump:**
  - `Head` (`Ray`, layer=`Default`, col=`BoxCollider`, shader=`None`, dist=`14 ft 0 in`)
  - `ObstacleCrateOBB` (`Ray`, layer=`Default`, col=`BoxCollider`, shader=`None`, dist=`15 ft 9 in`)
  - `MR_WallCol_C0_E0_0` (`Ray`, layer=`Default`, col=`BoxCollider`, shader=`None`, dist=`16 ft 9 in`)
  - `SplinterJamb_R` (`Near`, layer=`Default`, col=`BoxCollider`, shader=`None`, dist=`4 ft 10 in`)
  - `SplinterHeader` (`Near`, layer=`Default`, col=`BoxCollider`, shader=`None`, dist=`5 ft 1 in`)
  - `SideJamb_L` (`Near`, layer=`Default`, col=`CapsuleCollider`, shader=`None`, dist=`9 ft 9 in`)
  - `MR_WallCol_C0_E1_5` (`Near`, layer=`Default`, col=`BoxCollider`, shader=`None`, dist=`11 ft 0 in`)
  - `SplinterHeader` (`Near`, layer=`Default`, col=`BoxCollider`, shader=`None`, dist=`10 ft 11 in`)

## 2. Performance & Manager Telemetry (1 Hz Rolling Window)

- **Window (255 s):** `AvgFPS=71.1` | `MinFPS=29.7` | `PeakAvgMs=33.7` | `Peak1%LowMs=250.0` | `PeakMaxMs=250.0` | `Frames>16.7ms=90` | `Frames>25ms=47` | `PeakMono=9.0 MB`

| t(s) | FPS | Avg ms | 1%Low ms | Max ms | >16.7 | >25 | Mono MB | Zom | Nail | VFX | 3DAud | Managers |
|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---|
| 233 | 72.0 | 13.9 | 14.9 | 15.0 | 0 | 0 | 6.6 | 0 | 59 | 0 | 0 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off |
| 234 | 72.0 | 13.9 | 15.1 | 15.5 | 0 | 0 | 6.8 | 0 | 59 | 0 | 0 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off |
| 235 | 72.1 | 13.9 | 14.7 | 14.8 | 0 | 0 | 7.1 | 0 | 59 | 0 | 0 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off |
| 236 | 71.8 | 13.9 | 14.9 | 15.1 | 0 | 0 | 7.3 | 0 | 59 | 0 | 0 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off |
| 237 | 72.0 | 13.9 | 15.6 | 15.8 | 0 | 0 | 6.7 | 0 | 59 | 0 | 0 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off |
| 238 | 72.0 | 13.9 | 14.8 | 14.8 | 0 | 0 | 7.0 | 0 | 59 | 0 | 0 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off |
| 239 | 72.1 | 13.9 | 15.0 | 15.3 | 0 | 0 | 7.3 | 0 | 59 | 0 | 0 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off |
| 240 | 72.1 | 13.9 | 15.0 | 15.0 | 0 | 0 | 6.7 | 0 | 59 | 0 | 0 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off |
| 241 | 72.2 | 13.8 | 14.7 | 15.0 | 0 | 0 | 6.9 | 0 | 59 | 0 | 0 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off |
| 242 | 71.8 | 13.9 | 14.7 | 14.9 | 0 | 0 | 7.2 | 0 | 59 | 0 | 0 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off |
| 243 | 72.2 | 13.9 | 15.1 | 15.4 | 0 | 0 | 6.6 | 0 | 59 | 0 | 0 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off |
| 244 | 71.9 | 13.9 | 14.8 | 14.9 | 0 | 0 | 6.8 | 0 | 59 | 0 | 0 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off |
| 245 | 71.7 | 13.9 | 15.2 | 15.3 | 0 | 0 | 7.1 | 0 | 59 | 0 | 0 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off |
| 246 | 72.2 | 13.9 | 15.2 | 15.9 | 0 | 0 | 6.8 | 0 | 59 | 0 | 0 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off |
| 247 | 72.2 | 13.8 | 14.7 | 15.0 | 0 | 0 | 7.0 | 0 | 59 | 0 | 0 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off |
| 248 | 71.8 | 13.9 | 15.0 | 15.2 | 0 | 0 | 7.3 | 0 | 59 | 0 | 0 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off |
| 249 | 71.9 | 13.9 | 14.8 | 15.0 | 0 | 0 | 6.8 | 0 | 59 | 0 | 0 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off |
| 250 | 72.1 | 13.9 | 14.6 | 15.3 | 0 | 0 | 6.9 | 0 | 59 | 0 | 0 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off |
| 251 | 71.8 | 13.9 | 14.9 | 15.0 | 0 | 0 | 7.2 | 0 | 59 | 0 | 0 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off |
| 252 | 71.9 | 13.9 | 15.3 | 15.4 | 0 | 0 | 7.4 | 0 | 59 | 0 | 0 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off |
| 253 | 72.0 | 13.9 | 15.0 | 15.3 | 0 | 0 | 6.8 | 0 | 59 | 0 | 0 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off |
| 254 | 72.3 | 13.8 | 15.6 | 15.6 | 0 | 0 | 7.1 | 0 | 59 | 0 | 0 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off |
| 255 | 71.9 | 13.9 | 14.8 | 15.0 | 0 | 0 | 7.3 | 0 | 59 | 0 | 0 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off |
| 256 | 71.9 | 13.9 | 15.8 | 16.0 | 0 | 0 | 6.8 | 0 | 59 | 0 | 1 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off |
| 257 | 72.0 | 13.9 | 14.6 | 15.4 | 0 | 0 | 7.0 | 0 | 59 | 0 | 0 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off |
| 258 | 72.0 | 13.9 | 15.1 | 15.6 | 0 | 0 | 7.2 | 0 | 59 | 0 | 0 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off |
| 259 | 72.1 | 13.9 | 15.3 | 15.4 | 0 | 0 | 7.5 | 0 | 59 | 0 | 0 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off |
| 260 | 71.9 | 13.9 | 15.1 | 15.2 | 0 | 0 | 6.9 | 0 | 59 | 0 | 0 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off |
| 261 | 71.4 | 14.0 | 16.6 | 28.6 | 1 | 1 | 7.2 | 0 | 59 | 0 | 0 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off |
| 262 | 71.8 | 13.9 | 16.1 | 16.7 | 0 | 0 | 7.3 | 0 | 59 | 0 | 0 | ARPlane=off, ARBox=off, ARMesh=off, AROcc=off, MirrorCam=off |

## 3. XROrigin Position & Yaw Shifts (>0.01 m or >0.3 deg)

| t(s) | dPos(m) | dYaw(deg) | New XROrigin | Reason | roomOriginRoot Inv | Anchor | FloorOff | Portals/Obs |
|---:|---:|---:|---|---|---|---|---:|---|
| 54.4 | 4.167 | 20.39 | (1.334, -0.002, -3.948) yaw=339.6 | `OpenXROriginReset` | YES | `3BA237E1D8F8C7A9-298BC63165CC269A` | 0.000 | 10/27 |

## 4. Discrete Gameplay & Network Events (Last 60)

- `+0.0s` **[Session]** FlightRecorder started (v0.9.267, Oculus Quest 3S, session=session_20261230_003323)
- `+0.0s` **[Spatial]** SpatialAlignmentManager.OnOriginResetViewRecenterRequested
- `+33.7s` **[BugMarker]** #1 (bm-01) [Screenshot:VR_MenuPlusTrigger] t=00:33 FPS=71.7 Photo=bookmark_01_t00m33s.png Flags=0
- `+51.3s` **[MRDevRoom]** EnterMRDevRoom: Solo sandbox active (LAN discovery stopped)
- `+51.7s` **[Mode]** Entered MR Dev Room
- `+51.7s` **[Lifecycle]** OnApplicationPause(true) — headset lifted or app backgrounded
- `+51.7s` **[Lifecycle]** OnApplicationPause(false) — resumed
- `+54.4s` **[Spatial]** SpatialAlignmentManager.OnOriginResetViewRecenterRequested
- `+54.4s` **[Spatial]** SpatialAlignmentManager.OnRoomOriginRealigned
- `+54.4s` **[Spatial]** SpatialAlignmentManager.OnOriginResetViewRecenterRequested
- `+62.6s` **[BugMarker]** #2 (bm-02) [Screenshot:VR_MenuPlusTrigger] t=01:02 FPS=71.8 Photo=bookmark_02_t01m02s.png Flags=1
- `+81.6s` **[Mode]** Exited MR Dev Room
- `+92.9s` **[Wave]** Phase Lobby (W0) -> PrepWave1 (W0)
- `+99.4s` **[BugMarker]** #3 (bm-03) [Screenshot:VR_MenuPlusTrigger] t=01:39 FPS=72.0 Photo=bookmark_03_t01m39s.png Flags=0
- `+125.1s` **[BugMarker]** #4 (bm-04) [Screenshot:VR_MenuPlusTrigger] t=02:05 FPS=72.0 Photo=bookmark_04_t02m05s.png Flags=0
- `+138.1s` **[Wave]** Phase PrepWave1 (W0) -> ActiveWave (W1)
- `+150.5s` **[BugMarker]** #5 (bm-05) [Screenshot:VR_MenuPlusTrigger] t=02:30 FPS=69.3 Photo=bookmark_05_t02m30s.png Flags=0
- `+178.6s` **[BugMarker]** #6 (bm-06) [Screenshot:VR_MenuPlusTrigger] t=02:58 FPS=72.0 Photo=bookmark_06_t02m58s.png Flags=0
- `+199.9s` **[BugMarker]** #7 (bm-07) [Screenshot:VR_MenuPlusTrigger] t=03:19 FPS=37.0 Photo=bookmark_07_t03m19s.png Flags=1
- `+230.4s` **[Wave]** Phase ActiveWave (W1) -> ShoppingBreak (W1)
- `+262.6s` **[Lifecycle]** OnApplicationPause(true) — headset lifted or app backgrounded
- `+262.6s` **[Lifecycle]** OnApplicationQuit

## 5. Deduplicated Unity Warnings, Errors & Exceptions

- **[Warning]** (x1, `+2.9s..+2.9s`) `[QuestPerformanceProfilerHUD] FPS below 72 (36.3). Throttling VFX pool to 12.`
- **[Error]** (x1, `+51.3s..+51.3s`) `Failed to request scene capture.` — `System.Reflection.RuntimeMethodInfo:Invoke(Object, BindingFlags, Binder, Object[], CultureInfo)`
- **[Warning]** (x2, `+92.8s..+92.8s`) `Setting linear velocity of a kinematic body is not supported.`
- **[Warning]** (x2, `+92.8s..+92.8s`) `Setting angular velocity of a kinematic body is not supported.`
