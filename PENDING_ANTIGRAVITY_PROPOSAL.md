# QA Gate MT-67 (`bl-67`) — Verification Report

- **Ticket:** `bl-67` (`MT-67`) — Dashboard Subtask Grid `<select>` Overflow Fix & Fast `<= 450 KB` 1024px Compressed GLB 3D Previews
- **Status:** **PASS (`42/42` GLBs verified, HTTP `200`, `1` listener on port `8787`, `UTF-8 BOM = False`)**

## Implemented Changes
1. **Dashboard `+ Add Timestamped Subtask` Grid Overflow Fix (`dashboard/styles.css`):**
   - Updated `.subtask-form-grid` to `minmax(0, 1.4fr) minmax(0, 1fr) minmax(0, 1.8fr) auto`, applied `min-width: 0; max-width: 100%;` on all grid children/labels, and enforced `width: 100%; max-width: 100%; min-width: 0; overflow: hidden; text-overflow: ellipsis; white-space: nowrap;` on `<select>` and `<input>` controls so long parent task titles never clip the Assigned Role column.
2. **1024px JPEG Compressed GLB 3D Previews (`scripts/export_dashboard_glbs.py`):**
   - Downscaled diffuse textures `> 1024px` read-only into a `tempfile.TemporaryDirectory()` (never modifying `unity/Assets/` PNGs) and exported with glTF 2.0 `export_image_format="JPEG"`, `export_image_quality=85` across all `42` 3D assets (including the new `MT-66` 4-tier conical `cabin_pine_tree.fbx` at `50.7 KB` / `536` tris).

## Verification Results
- **GLB Integrity & Size Gate (`42/42 PASS`):**
  - All `42/42` `.glb` files present under `dashboard/previews/models/` with valid `0x46546C67` (`glTF`) magic bytes (`0` errors, `0` warnings).
  - `asset-FURN-Armchair.glb`: **`280.1 KB`** (`<= 450 KB`, down from `5.21 MB` — `~18.6x` smaller; all 8 `FURN_*` GLBs `235.0–290.4 KB`).
  - Largest `.glb` across all 42 assets: `asset-SPECIAL-Drop_Crate.glb` = **`617.4 KB`** (`<= 650 KB`, `0` files over `650 KB`).
- **Live Dashboard HTTP & Listener Gate:**
  - Port `8787` active listeners: **`1`**
  - `GET http://localhost:8787/styles.css` -> **`HTTP 200`**
  - `GET http://localhost:8787/previews/models/asset-FURN-Armchair.glb` -> **`HTTP 200`**
- **JSON Encoding:** `docs/project-state.json` `UTF-8 BOM = False`.
