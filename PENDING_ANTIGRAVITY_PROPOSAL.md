# QA Gate MT-158 (`bl-158`) — Direct3D12 Verification Report

## Summary
Completed **`MT-158` (`bl-158`) — Portal-Bounded `10 ft`-Opaque Exterior Vistas: Moody Grey Foggy Pines (Doors/Windows) & Demonic Purple/Red-Cloud/Bent-Alien-Architecture/Pink-Fog (Breach Portals)**.

## Architectural & Rendering Changes
1. **Single-Pass Instanced Stereo URP Stencil & Depth-Fog Shader (`PortalVistaStencilFog.shader`):**
   - Authored `Shader "BarricadeGameQuest/PortalVistaStencilFog"` with full Quest 3S Single-Pass Instanced Stereo macros (`UNITY_VERTEX_INPUT_INSTANCE_ID`, `UNITY_VERTEX_OUTPUT_STEREO`, `UNITY_INITIALIZE_VERTEX_OUTPUT_STEREO`, `UNITY_SETUP_STEREO_EYE_INDEX_POST_VERTEX`) and registered it in `ProjectSettings/GraphicsSettings.asset` (`m_AlwaysIncludedShaders`).
   - Mode A (`Queue = Geometry - 10`, `ColorMask 0`, `ZWrite Off`): writes `StencilRef = 17` (Windows/Doors) or `StencilRef = 18` (Breach Portals) strictly across the open inner aperture without writing depth or touching indoor MR Passthrough RGBA `(0,0,0,0)`.
   - Mode B (`Queue = Geometry - 8`, `Stencil Comp Equal`, `ZWrite On`): renders the recessed `3.35 m` (`11.0 ft`) exterior vista pocket with `10.0 ft` (`3.05 m`) `98.5%`-opaque depth fog (`smoothstep(0.35, 3.05, depthPastPortalMeters) * 0.985`) plus Mode C (`Queue = Transparent - 20`) 3-layer combined mist curtains at `1.20 m`, `2.10 m`, and `2.95 m`.
2. **Two Distinct Combined-Mesh Exterior Worlds & Frame Draw-Call Batching (`PortalArchitecturalFrameBuilder.cs`, `RoomPortalManager.cs`, `ProceduralVRRoomGenerator.cs`):**
   - **Windows & Exterior Doors (`StencilRef = 17`):** Moody overcast slate-grey sky gradient (`#565E66 -> #778089`), single combined mesh of `6` 4-tier conical pine tree silhouettes flanking the zombie approach lane, and `98.5%`-opaque `10 ft` slate-grey fog (`#6E757D`).
   - **Breach Portals (`StencilRef = 18`):** Demonic deep-purple void sky (`#210536 -> #4B0E6E`) with drifting crimson-red cloud bands (`#C41E3D`), single combined mesh of `7` bent (`18°–44°`) non-Euclidean alien monoliths, canted arches, and floating portal ribs, and `98.5%`-opaque `10 ft` neon-pink fog (`#DF3B9F`).
   - **`PortalKind.InteriorPassage`:** Skips exterior vista pockets (`0` pockets spawned) so indoor room-to-room doorways remain 100% open.
   - Batched procedural portal trim, crown/sill accents, and splintered timber/shard meshes into single combined draw calls per material (`71` total active renderers across a `9`-portal arena, `< 120` Quest 3S budget).

## Direct3D12 Automated QA Gate Results
- `MT158PortalExteriorVistasAndFogQAVerification.RunQAGateMT158` (Direct3D12, without `-nographics`): **3/3 PASSED** (`EXIT_CODE=0`)
  - `MT158-T1-ShaderCompileZeroErrorsAndStereoInstancing`: `found=True, zeroErrors=True, stereoMacros=True, alwaysIncluded=True`
  - `MT158-T2-StencilRefs10FtFogInteriorSkipAndBudget`: `win17=True (fog10ft=0.985), door17=True, rift18=True (fog10ft=0.985), passageZeroPocket=True, activeRenderers=71 (<120)`
  - `MT158-T3-D3D12WitnessChromaticSignatureAndZeroIndoorLeak`: `gpu=Direct3D12, winCenter=(0.39,0.42,0.44) [greyOk=True], riftCenter=(0.87,0.23,0.62) riftSky=(0.81,0.21,0.56) [breachOk=True], winIndoorBeside=(0.000,0.000,0.000,0.000), riftIndoorBeside=(0.000,0.000,0.000,0.000) [zeroLeak=True]`
- `QuestBudgetAuditor.RunQuestBudgetAudit`: **PASS** (`EXIT_CODE=0`)
- `MT157MREraserWindowFacesAndDraggablePodsQAVerification.RunQAGateMT157`: **3/3 PASSED** (`EXIT_CODE=0`)
