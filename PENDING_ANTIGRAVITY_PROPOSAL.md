# QA Gate `Seed-BL31-38` — Playtest Upgrade Backlog Seeding (`bl-31` / `MT-31` – `bl-38` / `MT-38`)

- **Date:** `2026-12-20 19:35 -05:00`
- **Private Repo Commit:** `bd248a3` (`main` @ `https://github.com/dyip16/BarricadeGameQuest`)
- **Scope:** Read-only on Unity assets/code (`0` Unity launches, `0` recompiles, `0` edits outside `docs/project-state.json`).

## Seeder Verification Gate Results (`PASS`)

1. **JSON Validity & Encoding:**
   - `docs/project-state.json` parses cleanly via PowerShell `ConvertFrom-Json`.
   - `UTF8_BOM = False` (strict UTF-8 without BOM).
   - Zero data loss vs. `8b53240`: `Assets = 45/45`, `Phases = 9/9` (`0` status/task-count regressions), `SfxEntries = 139/139`, `project.title = "Board to Death MR"`.
2. **Honest-Gate Lock Integrity:**
   - `backlog[id="bl-24"]` (`MT-24`): **`in_progress`** (intact).
   - `Phase 6`: **`in_progress`** (intact).
   - `Phase 8`: **`in_progress`** (intact).
   - `Phase 8 -> p7-2`: **`in_progress`** (intact).
3. **Seeded Upgrade Backlog (`9` Total Cards: `bl-24` + `bl-31`..`bl-38` in Dependency Order):**
   - `bl-24` (`in_progress`, `Gameplay`, `medium`, `large`) — `MT-24`: Standalone Quest 3 & Valve Index Soak Test + Release Packaging
   - `bl-31` (`todo`, `XR`, `high`, `medium`) — `MT-31`: Full-VR Multi-Room Interior Lighting, Ceiling Shadow Fix & Generator Wiring *(Depends On: `QA Gate TC-RB05`)*
   - `bl-32` (`todo`, `Gameplay`, `high`, `medium`) — `MT-32`: Flush Full-VR/MR Door & Window Barricading + MR Non-Blocking 'FRAGILE' Caution System *(Depends On: `MT-31`)*
   - `bl-33` (`todo`, `Gameplay`, `high`, `medium`) — `MT-33`: Universal 'Barricade Anywhere' Backing & Multi-Room Interior Archway Zombie Breach/Flank AI *(Depends On: `MT-32`)*
   - `bl-34` (`todo`, `XR`, `high`, `medium`) — `MT-34`: Theatrical Pre-Lobby Overhead Spotlight, Movement/Teleport Lock & Smooth Widening Cabin Reveal *(Depends On: `MT-31`)*
   - `bl-35` (`todo`, `UI`, `high`, `medium`) — `MT-35`: Single-Pod Lobby UI Deduplication, Single Active Headset Controller Card & High-Contrast Readability *(Depends On: `MT-34`)*
   - `bl-36` (`todo`, `Art`, `high`, `medium`) — `MT-36`: Tactical Glove Isolated-Finger Vertex Weight Cleanup in Blender 5.3 *(Depends On: `QA Gate TC-RB05`)*
   - `bl-37` (`todo`, `Art`, `medium`, `small`) — `MT-37`: Unstick Exterior Cabin Lobby Zombies from Pine Trees & Add 3D Carved Timber Mirror/Station Frames *(Depends On: `MT-35`)*
   - `bl-38` (`todo`, `XR`, `medium`, `small`) — `MT-38`: Cross-Platform VR Screenshot Chord (Valve Index & Quest 3 + F12) & Fresh Release Package Rebuild *(Depends On: `MT-31`..`MT-37`)*
4. **Live Dashboard & Mirror Sync:**
   - Live Dashboard API (`http://localhost:8787/api/state`) confirmed `backlog.Count = 9`.
   - Synced live to public architect mirror `https://github.com/dyip16/barricadegamequest-arch-sync` via `scripts/sync-gemini-spec.ps1`.

## Status
**Ready for sequential execution starting with `bl-31` (`MT-31`) or `bl-36` (`MT-36`) upon user command.**
