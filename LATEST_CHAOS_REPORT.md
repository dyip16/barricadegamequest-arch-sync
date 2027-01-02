# Board to Death MR - Chaos Audit Report for Gemini Architect

## Run Header
- **Run ID:** `run_20270102_141124_seed987043`
- **Preset / Mode:** `deep_fuzz` (Deep Multi-Seed Fuzz (Stage 1 Multi-Seed Direct3D12 Solo + Stage 2 Multi-Pass 2-Process UDP Co-Op))
- **Base Seed:** `987043`
- **Planned / Elapsed Duration:** `600 s (10 m)` / `771.4 s` *(Completed)*
- **Unique Consolidated Findings:** `1` (from `1` total raw occurrences)
- **Stage 2 2-Process UDP Co-Op Verdict:** `FAIL` (`0/8` invariants, passes `0/1`, max portal discrepancy `39330.709 in`)

## Consolidated Findings (CRITICAL -> ERROR -> WARNING, Highest Repeats First)

### 1. [CRITICAL] 2-Process Localhost UDP Co-Op Referee Failed (ProcessesExitedZero, BothResultsPresentAndPass, RoomOriginInvariantWorldZero, ZeroDuplicateOwnedTools, HudStayedInViewFrustum, WalkGreenDialogAcknowledged, SoloPostDropClean, PortalTruthWithin1p80In) *(Repeated 1x)*
- **Recommended Antigravity Model:** **Carbon**
- **Category / Scenario:** `Network` / `2process_udp_coop_referee`
- **Suspected Script & Target Symbols:** `QuestPerformanceProfilerHUD.CoOpAutopilot.cs / MRRoomLayoutNetworkSync.cs`
- **Failing Assertion:** `8/8 2-Process Localhost UDP Co-Op Referee invariants pass across Host and Joiner OS processes`
- **Imperial Telemetry:** `PassedInvariants=0/8 | MaxPortalErr=39330.709 in (<= 1.80 in) | Passes=0/1`
- **Structured Diagnostic Dump:**
```text
Pass coop_20270102_191751 (127.0.0.1:7777): hostExit=-1 reason='none' | joinerExit=-1 reason='none' | maxPortalErr=39330.709in
--- Host Log Tail ---
	GenerateScriptTypeHashes: 4.720ms
	Untracked: 23994.594ms

Application.AssetDatabase Initial Refresh End
Scanning for USB devices : 13.189ms
Initializing Unity extensions:
[MODES] ModeService[none].Initialize
[MODES] ModeService[none].LoadModes
[MODES] Loading mode Default (0) for mode-current-id-Board to Death MR
[Licensing::Client] Successfully resolved entitlement details
--- Joiner Log Tail ---
	GenerateScriptTypeHashes: 2.549ms
	Untracked: 53657.530ms

Application.AssetDatabase Initial Refresh End
Scanning for USB devices : 13.877ms
Initializing Unity extensions:
[MODES] ModeService[none].Initialize
[MODES] ModeService[none].LoadModes
[MODES] Loading mode Default (0) for mode-current-id-Board to Death MR
[Licensing::Client] Successfully resolved entitlement details
```

## Stage 2 - 2-Process Localhost UDP Co-Op Referee (FAIL)
- **Referee Verdict:** **FAIL** (`0/8` invariants across `0/1` pass(es), `239.8 s`)
- **Adversary Profile:** `ClumsyHumanAndSlamLag` over `127.0.0.1:7777` (`45ms` delay, `20ms` jitter, `2%` drop)
- **Max Physical-Truth Portal Center Discrepancy:** `999 m` (`39330.709 in` <= `0.0457 m` / `1.80 in`)

### 8-Invariant Co-Op Referee Checklist
- [FAIL] `ProcessesExitedZero`
- [FAIL] `BothResultsPresentAndPass`
- [FAIL] `RoomOriginInvariantWorldZero`
- [FAIL] `ZeroDuplicateOwnedTools`
- [FAIL] `HudStayedInViewFrustum`
- [FAIL] `WalkGreenDialogAcknowledged`
- [FAIL] `SoloPostDropClean`
- [FAIL] `PortalTruthWithin1p80In`

### Side-by-Side Host vs Joiner Process Telemetry (Latest Pass: `coop_20270102_191751`)
| Metric | Host Process | Joiner Process |
|---|---|---|
| Exit Code | `-1` | `-1` |
| `pass` | `missing` | `missing` |
| `failureReason` | `none` | `none` |
| `minFps / avgFps` | `n/a` | `n/a` |
| `roomOriginInvariantAtWorldZero` | `n/a` | `n/a` |
| `originResetRealignCount / anchorAutoSnapCount` | `n/a` | `n/a` |
| `activePortalCount / activeObstacleCount` | `n/a` | `n/a` |
| `ownedHolsterToolCount / duplicateOwnedToolViolations` | `n/a` | `n/a` |
| `hudStayedInViewFrustum` | `n/a` | `n/a` |
| `walkGreenDialogAcknowledged` | `n/a` | `n/a` |
| `soloPostDropClean` | `n/a` | `n/a` |

### Stage 2 Failure Diagnostics
```text
Pass coop_20270102_191751 (127.0.0.1:7777): hostExit=-1 reason='none' | joinerExit=-1 reason='none' | maxPortalErr=39330.709in
--- Host Log Tail ---
	GenerateScriptTypeHashes: 4.720ms
	Untracked: 23994.594ms

Application.AssetDatabase Initial Refresh End
Scanning for USB devices : 13.189ms
Initializing Unity extensions:
[MODES] ModeService[none].Initialize
[MODES] ModeService[none].LoadModes
[MODES] Loading mode Default (0) for mode-current-id-Board to Death MR
[Licensing::Client] Successfully resolved entitlement details
--- Joiner Log Tail ---
	GenerateScriptTypeHashes: 2.549ms
	Untracked: 53657.530ms

Application.AssetDatabase Initial Refresh End
Scanning for USB devices : 13.877ms
Initializing Unity extensions:
[MODES] ModeService[none].Initialize
[MODES] ModeService[none].LoadModes
[MODES] Loading mode Default (0) for mode-current-id-Board to Death MR
[Licensing::Client] Successfully resolved entitlement details
```

## Stage 1 & Unified Category Pass & Telemetry Summary
- **1. Space & Multi-Room Geometry:** Executed 226 seed pass(es) (replayed=1, 1130 space permutations across 7'x8' office @ 6.5 ft ceiling, 16'x3.5' hallway, L-reflex, 35 deg wedge @ 14.0 ft, plus 3-room native Quest scan house), 3.3 ft seated & 6.4 ft tall eye heights, 4 Immovable Heavy Game Crates (1/2 batches), MT-143 held pushback & MT-140 Guardian suppression.
- **2. Native Quest Mesh Setup & Occluder Boxes:** Executed 156 seed pass(es) (replayed=1, 936 3-Choice/Walk-Adjust/Eraser permutations: MT-160 Mandatory Meta Space Setup w/ 0 Quick-Box bypass, 1-Click 3-room build, cyan ARMesh wireframe, 2 shared-wall InteriorPassages, < 12.0 in overlap rejection, +3.0 in stick resize, 65 in TV & crate stamps, 3.0 ft wall walk-through, MT-157 Eraser & <= 2 batched crate draw calls). || Executed 14 seed pass(es) (replayed=1) across 168/168 Quest Space Setup variety permutations (max wall twist 0.000 deg < 0.25 deg, roomOrigin drift 0.000 in, 308 Immovable Heavy Game Crates in <= 1/3 batches, 322/322 windows w/ cross-beams, <= 2 boot clicks) + 6 AI Lobby Explorer Bots walked 17629.5 ft at 3.8-4.8 ft/s (12 crate orbits, 112 crate rays blocked, 84 windows triggered within 10.0 in, 0 visual/crate breaches).
- **3. Players & Co-Located Passthrough MR:** Executed 14 seed pass(es) (replayed=1, 41 tier simulations across 2/3/6P staggered MR Lobby joins & 2-Huddle GROUP FIST-BUMP SYNC: min huddle spacing 2.35 ft >= 1.60 ft, max 30.0 ft co-location drift 0.000 in < 1.80 in, mid-huddle Host/Joiner + simultaneous/rolling 6-headset +135/-165 deg Meta Origin Resets 0.0001 in / 0.0000 deg, waist belt drift 0.00 in <= 3.00 in, 51/120 batches, 53,478/250k tris). || Executed 264 seed pass(es) (replayed=1, 264 recenters cycling 6P/1P/2P/3P + Spectator, MT-160 Incompatible-Device boot & NGO lockout dialog, MT-161 OpenXR Origin-Reset roomOriginRoot re-snap w/ 0.00 in XROrigin shift, 1x <= 12 KB shared mesh chunks, 747 tris, Red/Amber/Green gauge, 2.8 ft reject, 8.2 ft lock, 1.5 in rug leveling, 1.8 s lock-in shimmer, Guest RAM wipe & CellarStone frames).
- **4. Network Jitter, Drop/Reconnect & Quorum:** Executed 2203 seed pass(es) (replayed=1, simulated 40..150 ms packet jitter), mid-wave drop while gripping shared weapon (released cleanly), name-keyed reconnect (`name:KADEN` restored $275 cash, 52 Z-Tokens & 1 shared mesh chunks), and Shopping Break 4th-player drop READY quorum recovery (3/4 @ 120s -> 3/3 clamped to 5.0s).
- **5. Weapons, Waist Belts, Friendly Fire & Revive:** BL-247 Reload/Curl/QuickMenu: 610 pass(es), 2440 reload-loop checks, 3660 6-kind hand-curl checks, Quick-Menu modal gating & Solo Pause verified.
- **6. Barricade Nailing, MR Windows & Furniture Shatter:** BL-247 Fire/Extinguish: 770 pass(es) verified plank-to-plank spread (<= 1.50 m), burnout breach gap detection, PlayerFireStatus ignition, and FireExtinguisherTool full extinguishment.
- **7. Zombies, Multi-Room Pathing & 150x NGO Pools:** Executed 71 seed pass(es) (replayed=6) across all 5 NGO zombie prefabs (100% full-body anatomy at 30.0 ft, Watercooler 1.44 ft/s & >= 2.40 s attack spacing, Brutee single-head, Pinata 0-capsule phantoms, Squirts >= 11.0 in gap & face-latch), AI Combat Bot 4-detector kinematics audit, 150x NGO pool cycles, 2-vs-6 spawn invariance (3 == 3), plus 2x End-to-End Wave 1->8 Match & ReturnToLobby Leak Soak cycle(s) (16 waves, 5 purple wall/crate Breach Portals, 0 mesh/portal leaks).
- **8. Pop-Up Shop, Profiles, Mirror Zone & Quest Budgets:** BL-247 UI/DevRoom/ZTokens/Audio: 140 pass(es), 80360 UI buttons scanned (<= 1.15x width, 3.2 ft clear ray), MR Dev Room 0-leak isolation, Z-Token OBB clearance, bounded 3D audio pool & VIP Radio Song->Static->Silence verified.
- **Stage 2 - 2-Process Localhost UDP Co-Op Referee:** FAIL (0/8 invariants, 0/1 pass(es), max portal discrepancy 39330.709 in <= 1.80 in, 239.8s)
