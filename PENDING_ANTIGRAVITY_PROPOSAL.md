# QA Gate Verification Summary — Pair 1 (`bl-173` & `bl-174`)

- **Repository Commit (`origin/main`):** `a1c3dbd` (`bl-173` @ `0c2d56f`, `bl-174` @ `a1c3dbd`)
- **Backlog Counts (`docs/project-state.json`, UTF-8 no-BOM, LF):** `139` `done`, `1` `in_progress` (`bl-24`), `1` `todo` (`bl-175`)

## `bl-173` (`MT-173`) — Direct3D12 Verification (`4/4 PASS`)
- `MT173-T1`: `ComicHorrorToon.shader` & `PortalVistaStencilFog.shader` compiled with `0` errors, `0` warnings, and full SRP Batcher compatibility (`code=1` across all 3 passes).
- `MT173-T2`: `Mobile_Renderer.asset` `m_UseNativeRenderPass == 1`, `Mobile_RPAsset.asset` `m_AllowPostProcessAlphaOutput == 0`, `m_RequireDepthTexture == 0`, `m_RequireOpaqueTexture == 0`.
- `MT173-T3`: `RuntimeMaterialCache` configured `DarkOakWood` & `DarkOakBevel` (`WoodGrain`, `scale=14.0`, `strength=0.15`), `WroughtIron` (`HammeredIron`, `scale=22.0`, `strength=0.12`, `_SpecStrength=0.08`), and `ConfigureWatercoolerJugMaterial` (`WaterCaustics`, `_SubsurfaceWrap=0.28`).
- `MT173-T4`: Direct3D12 `256x256` GPU readback under `2.5x` directional light verified procedural grain (`oakStdDev=0.0577 > 0.012`, `ironStdDev=0.0581 > 0.012`), ACES highlight roll-off (`bright2p5x maxChannel=0.969 < 0.985`), and `0.000` corner passthrough alpha.
- Regression Gates: `RunQAGateMT158` (`3/3 PASS`), `RunQAGateMT163` (`3/3 PASS`).

## `bl-174` (`MT-174`) — Direct3D12 Verification (`4/4 PASS`)
- `MT174-T1`: `Mobile_RPAsset.asset` configured to `m_ShadowDistance == 11` (`36.1 ft`), `m_SoftShadowsSupported == 1`, `m_ShadowCascadeCount == 1`, `m_RequireDepthTexture == 0`.
- `MT174-T2`: `Resources.Load<Shader>("Shaders/MRPassthroughFloorShadowCatcher")` loaded with `0` errors/warnings, SRP Batcher `code=1`, Single-Pass Instanced Stereo macros, `Queue = AlphaTest+45`, and `Blend SrcAlpha OneMinusSrcAlpha, Zero One`.
- `MT174-T3`: `MRRoomBoundaryMeshBuilder` spawned `1` merged `MR_Floor_ShadowAndAOCatcher` `MeshRenderer` (`+0.002 m` above floor `Y`, `IgnoreRaycast`, `14 < 120` active renderers, `6.0 in` baked wall/obstacle contact-AO gradient `255 -> 0`).
- `MT174-T4`: Direct3D12 top-down readback confirmed linear floor luminance darkening (`0.238 -> 0.148` cast shadow, `0.197` wall-base contact-AO) while preserving `0.0000` framebuffer passthrough alpha across shadowed, AO, and unshadowed floor pixels.
- Regression Gates: `RunQAGateMT161` (`3/3 PASS`), `RunQAGateMT164` (`4/4 PASS`).
