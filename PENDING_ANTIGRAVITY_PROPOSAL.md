# QA Gate MT-145 Verification Report (`bl-145`)

- **Ticket:** `bl-145` (`MT-145` — Multi-Room Native Quest Mesh Extractor & Host-to-Joiner Shared Quest Mesh NGO Sync)
- **Result:** **4/4 PASSED** (`EXIT_CODE=0`, `0` compile errors, `0` warnings)
- **Status:** Marked `done` in `docs/project-state.json` (UTF-8 without BOM)

## Files Changed
- `unity/Assets/_Project/Scripts/XR/RoomProfilePersistence.cs` — Added `RoomAnchorProfile.scannedObstacles` persistence & defaults normalization.
- `unity/Assets/_Project/Scripts/XR/PassthroughAndDepthBootstrap.cs` — Extended `MRScannedObstacleKind` (`Chair = 5`, `TV = 6`, preserving `0..4`); added `TryExtractMultiRoomProfileFromQuestScan` (up to `6` rooms, per-room ceiling heights, shared-wall `DoorFrame -> MRInteriorPassageData` vs. non-overlapping exterior `Window`/`Door`, raw `ARMesh` normal-slicing fallback); added `SetNativeMeshWireframePreviewVisible`, `SetLocalARMeshCollidersEnabled`, and `CollectLocalARMeshSources`.
- `unity/Assets/_Project/Scripts/Networking/MRRoomLayoutNetworkSync.cs` — Added `NetScannedObstacleEntry[]` in `NetRoomLayoutPayload` and quantized (`int16`, `0.5 cm`) decimated (`<= 4,500` tris) portal-clipped `<= 12 KB` chunked Host-to-Joiner Shared Quest Mesh broadcast (`BroadcastSharedQuestMeshToClients`, `SendCachedSharedQuestMeshToClient` late-join catch-up, `ReceiveSharedQuestMeshChunkClientRpc`, `ApplySharedQuestMeshChunkLocal`) reconstructing `HostSharedQuestMeshRoot`.
- `unity/Assets/_Project/Scripts/Testing/EditorMRPlaytestSimulator.cs` — Upgraded `EditorMockRoomScanProvider` to 3 rooms (`Living Room 16'x13' @ 9'`, `Hallway 10'x4' @ 8'`, `Family Room 12'x11' @ 10'`), `2` shared interior doorways, `4` exterior windows, `1` exterior door, `Couch`, `Chair`, `Coffee Table`, wall-mounted `65 in TV`, and subdivided procedural `MockSurfaceMesh`.
- `unity/Assets/_Project/Editor/MT145MultiRoomNativeMeshAndSharedSyncQAVerification.cs` — Automated QA Gate `RunQAGateMT145`.

## Verbatim QA Gate Output
```text
EXIT_CODE=0
[MT-145] PASS | MT145-T1-MultiRoom3CellAndCeilingHeights | extracted=True, cells=3 (extra=2), cell0H=9.00ft, has8ftHallway=True, has10ftFamily=True
[MT-145] PASS | MT145-T2-InteriorPassagesExteriorPortalsAndChairTVObstacles | passages=2, exteriorWindows=4, exteriorDoors=1, enumOK=True, obstacles=4 (Couch=True,Table=True,Chair=True,TV=True)
[MT-145] PASS | MT145-T3-RawARMeshNormalSliceFallbackAndWireframe | rawExtracted=True, rawCorners=4, rawWallH=2.74m, wireOn=True, wireOff=True
[MT-145] PASS | MT145-T4-HostToJoinerChunkedSharedQuestMeshAndOpenCutout | obstaclesSynced=True, collected=1, encodedBytes=7692, chunks=1 (<=12KB=True), tris=706, clippedRemoved=326, joinerCol=True, windowBlocked=False
[MT-145] === QA GATE MT-145 SUMMARY: 4/4 PASSED ===
```
