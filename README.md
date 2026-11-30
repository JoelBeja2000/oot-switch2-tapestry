# The Legend of Zelda: Ocarina of Time (Switch 2) — High-Resolution Tapestry & Layers

Extracted and reconstructed directly from the original Nintendo Switch 2 game files by **JoelBeja2000**.

> ### ✨ [Launch Live Interactive 3D PBR Tapestry Viewer (Real-Time Spotlight)](https://joelbeja2000.github.io/oot-switch2-tapestry/)
> Rotate the tapestry freely in 3D and move a real-time spotlight over all 8 original Switch 2 PBR maps (Albedo, Normal, Roughness, Metallic gold thread, Cavity, and 1:1 woven threads) right in your browser!

This repository contains the complete Challenge Menu Tapestry at maximum detail (`6144 × 12288` px, 75.5 MP), all **21 individual quest/story elements as separate transparent layers**, the **native raw game textures**, the **PBR maps** (Normal, Roughness, Metallic, Cavity, Detail weave), and a **300 DPI print-ready desk mat version (`120 × 60 cm`)**.

> **Zero AI upscaling or hallucinated details:** Every woven thread and embroidery ridge in the `6144 × 12288` renders is produced exclusively from the game's original assets — combining the native `1536 × 3072` albedo & normal maps with the game's own tileable `768 × 768` fabric weave (`Detail_Alb`, `Detail_AO`, and `Detail_Nrm`) at 1:1 native thread resolution.

---

## Preview

<p align="center">
  <img src="Print_and_Preview/Tapestry_Complete_6144x12288_Reddit.jpg" alt="Ocarina of Time Switch 2 Complete Tapestry" width="420" />
</p>

---

## Direct Downloads (Full Ultra-HD & 300 DPI Desk Mat)

Because the full lossless Ultra-HD PNGs are ~97–130 MB each, they are hosted in **[Releases (`v1.0`)](https://github.com/JoelBeja2000/oot-switch2-tapestry/releases/tag/v1.0)** for fast, unlimited direct downloads:

- **[Tapestry_Complete_6144x12288.png](https://github.com/JoelBeja2000/oot-switch2-tapestry/releases/download/v1.0/Tapestry_Complete_6144x12288.png)** (`6144 × 12288` px, 98.6 MB) — Complete Tapestry with 1:1 woven threads & neutral studio relief
- **[Tapestry_Complete_6144x12288_Lit.png](https://github.com/JoelBeja2000/oot-switch2-tapestry/releases/download/v1.0/Tapestry_Complete_6144x12288_Lit.png)** (`6144 × 12288` px, 140.2 MB) — Complete Tapestry with full PBR Temple of Time warm lighting, metallic gold sheen & ACES Filmic tone mapping
- **[Tapestry_InProgress_6144x12288.png](https://github.com/JoelBeja2000/oot-switch2-tapestry/releases/download/v1.0/Tapestry_InProgress_6144x12288.png)** (`6144 × 12288` px, 96.7 MB) — In-Progress / Silhouettes version
- **[Tapestry_Base_6144x12288.png](https://github.com/JoelBeja2000/oot-switch2-tapestry/releases/download/v1.0/Tapestry_Base_6144x12288.png)** (`6144 × 12288` px, 97.8 MB) — Empty Base Tapestry
- **[DeskMat_120x60cm_300DPI_14173x7087.png](https://github.com/JoelBeja2000/oot-switch2-tapestry/releases/download/v1.0/DeskMat_120x60cm_300DPI_14173x7087.png)** (`14173 × 7087` px, 129.8 MB) — Horizontal `120 × 60 cm` (`1200 × 600 mm`) print-ready desk mat at exact **300 DPI**

All 62 individual layers, native originals, PBR maps, and the Reddit preview are included directly in the repository folders below.

---

## Folder Structure

| Folder | Files | Resolution | Description |
|---|---:|---|---|
| [`Full/`](Full/) | 4 | `6144 × 12288` (`3456 × 1536` ED) | Full tapestry renders (Complete, In-Progress, Empty Base, and Ending closeup) with 1:1 native woven thread detail and 3D normal-map relief |
| [`Lit_Versions/`](Lit_Versions/) | 195 (+1 in Releases) | `1536 × 3072` & `6144 × 12288` | Full PBR lit collections for **3 lighting presets** (`TempleOfTime_Warm/`, `Museum_Daylight/`, `Moonlight_GanonFire/`), each containing `Full/` (`Complete`, `InProgress`, `Base`), `Layers_Complete/` (21), `Layers_Cropped/` (21), and `Layers_InProgress/` (20) — plus the `6144 × 12288` Temple of Time Lit PNG in Releases |
| [`Layers_Complete/`](Layers_Complete/) | 21 | `6144 × 12288` RGBA | All 21 individual completed story/quest elements on a full aligned canvas with exact feathered transparency — ready to stack directly over `Tapestry_Base_6144x12288.png` in Photoshop, GIMP, or Figma |
| [`Layers_Cropped/`](Layers_Cropped/) | 21 | Up to `6002 × 1159` RGBA | The same 21 completed elements tightly cropped to each piece's exact bounding box (transparent PNG) |
| [`Layers_InProgress/`](Layers_InProgress/) | 20 | `6144 × 12288` RGBA | All 20 unlocked/in-progress silhouette layers on a full aligned canvas with feathered transparency |
| [`Print_and_Preview/`](Print_and_Preview/) | 2 | `14173 × 7087` & `6144 × 12288` | Horizontal `120 × 60 cm` (`1200 × 600 mm`) desk mat version at exact **300 DPI** (Great Deku Tree on the left → Ganon on the right) + `< 20 MB` high-quality JPEG preview |
| [`Gobelin_Tapestry_Pattern/`](Gobelin_Tapestry_Pattern/) | 4 | `1000 × 800` vertical stitches (`1:2.5`) | **Authentic 1:1 Game-Weave Gobelin Tapestry Pattern** (164-page A4 vector PDF with exact `1:2.5` vertical stitch cells matching `Detail_Alb`'s 100×40 weave geometry, **90 real DMC colors**, 800,000 stitches, `4000 × 8000` vertical-thread mockup, `1000 × 800` Jacquard loom file, and `DMC_Shopping_List_Gobelin_1000x800.csv`) |
| [`Native_Originals/`](Native_Originals/) | 4 | `1536 × 3072` (`864 × 384` ED) | Untouched raw albedo textures extracted directly from mip 0 of the `.bntx.zs` files (unlit, no scaling) |
| [`PBR_Maps/`](PBR_Maps/) | 16 | Native max | All original PBR textures (`_Nrm`, `_Rgh`, `_Mtl`, `_Cav`, and tileable `_Detail_*` weave maps) |

---

## Included Individual Layers (21)

Every layer mask was extracted directly from the game's `.bfres.zs` meshes (`romfs/Model/Obj_TapestryChallengeMenu.*.bfres.zs`), rasterizing the exact UV geometry and per-vertex alpha feathering:

1. `Meet_DekuTree`
2. `Get_StoneOfForest`
3. `Goto_HyruleCastle`
4. `Get_StoneOfFire`
5. `Get_StoneOfWater`
6. `DoorOfTime`
7. `AllSage`
8. `SageOfForest`
9. `SageOfFire`
10. `SageOfWater`
11. `SageOfShadow`
12. `SageOfSpirit`
13. `Meet_GreatFairy`
14. `Get_Epona`
15. `SubEvent_GetStormSong`
16. `SubEvent_MaskSalesman`
17. `SubEvent_GetScarecrow`
18. `SubEvent_GetSwordBigGoron`
19. `SubEvent_GetMelodySun`
20. `Defeat_Ganon`
21. `GameClear_Complete`

---

## How It Was Extracted & Reconstructed

For anyone in the community who wants to understand (or reproduce) the exact pipeline used to extract Switch 2 textures and layers:

### 1. Streaming target files from the `.nup` package
Instead of unpacking the full ~25 GB `.nup` dump, the TOC (`NUP\x01` / `TOC\x01`) was read directly in Python using the `Nup` reader from [`ItsNotRexed/Hookshot`](https://github.com/ItsNotRexed/Hookshot) (`nx2/nup.py`) to extract only:
- `romfs/Pack/ZsDic.pack.zs` (SARC archive containing the game's Zstandard dictionaries)
- `romfs/Tex/Cloth_TapestryChallengeMenu*.bntx.zs` (20 texture archives)
- `romfs/Model/Obj_TapestryChallengeMenu.*.bfres.zs` (41 individual quest/element layer meshes)

### 2. Zstandard decompression
Each `.zs` file was decompressed with `zstandard`, automatically matching its Zstd frame `dict_id` against the dictionaries unpacked from `ZsDic.pack.zs` (`zs.zsdic`, `pack.zsdic`, `bcett.byml.zsdic`, `bkprb.zsdic`).

### 3. Switch 2 (`Ounc`) BNTX parsing & GOB unswizzling
Switch 2 BNTX files use the `Ounc` container magic and a **different 64×8 GOB sector layout** than Switch 1 (Tegra X1). Using standard Tegra X1 deswizzling produces a 4×2 checkerboard artifact; instead, each 512-byte GOB was unswizzled using the exact Switch 2 (Ampere/Orin) sector order from Hookshot's `gpu/vk/texture_tiles.h`:
- Within each 64-byte × 8-row GOB (`line = 0..7`), `row = (line & 3) * 16 + (line >> 2) * 128`, with the four 16-byte sectors at offsets `+0`, `+64`, `+256`, and `+320`.
- Mip 0 was then decoded with `texture2ddecoder` according to each BRTI header format:
  - `0x3206` → `ASTC 8×5 sRGB` (`Complete_Alb`, `Alb`, `Base_Alb` at `1536 × 3072`; `ED_Alb` at `864 × 384`)
  - `0x2f01` → `ASTC 5×5 UNORM` LA-packed (`comp_sel = (R, A, 0, 1)` for `_Nrm` normal maps)
  - `0x1d01` → `BC4 UNORM` (`_Rgh`, `_Cav`, `ED_Mtl`)
  - `0x3806` / `0x3201` / `0x3101` / `0x3301` → `ASTC 10×10` / `8×5` / `6×6` / `8×6` (`Detail_*` & `Base_Mtl`)

### 4. Extracting all 21 individual layers from `.bfres.zs` meshes
Each story/quest element on the tapestry is rendered in-game as its own `.bfres.zs` polygon mesh (`FMDL` / `FVTX` / `FSHP`) layered on top of `Base_Alb`:
- Vertex buffer (`FVTX`, stride 28 bytes): `_u0` (`unorm16 × 2`) provides exact UV coordinates into the `1536 × 3072` tapestry, and `_c0` (`unorm8 × 4`) stores **per-vertex alpha** (`255` inside, `0` on the outer border) for soft feathered blending.
- Index buffer (`FSHP`, `uint16` triangles): every triangle was rasterized in UV space with barycentric alpha interpolation to generate pixel-accurate transparent RGBA layers.

### 5. Ultra-HD `6144 × 12288` (75.5 MP) thread reconstruction (zero AI)
- The native `1536 × 3072` albedo was scaled ×4 with Lanczos (`6144 × 12288`), and `768 × 768` tileable weave maps (`Detail_Alb`, `Detail_AO`, `Detail_Nrm`) were tiled **8 × 16** at **1:1 native pixel scale** (zero blur on the woven fibers).
- Macro embroidery normals (`Complete_Nrm`, unpacked from `R`/`A` channels) were blended with `Detail_Nrm` in tangent space and shaded in linear RGB space before converting back to sRGB.
- The `120 × 60 cm` desk mat (`14173 × 7087` px at exact **300 DPI**) was rendered with the same 1:1 weave pipeline and rotated 90° CCW.

### 6. Authentic 1:1 Gobelin Tapestry Pattern (`1000 × 800`, `1:2.5` vertical weave, 90 DMC colors)
- 2D FFT analysis showed `Detail_Alb` (`768 × 768`) contains **100 vertical stitches × 40 horizontal rows** per tile (`1 : 2.5` vertical Gobelin stitch geometry), and `Complete_Alb` (`1536 × 3072`) has **800 baked-in horizontal weave rows** (3.84 px/row).
- Matching that exact geometry (`10 × 20` tiles) yields **`1000` vertical stitches wide × `800` horizontal rows tall** (`800,000` stitches; `1000×1 : 800×2.5 = 1 : 2` exact tapestry proportion). Every stitch was matched in perceptual **CIELAB** color space to the official 454-color **DMC** catalog (top 90 real DMC colors) and exported as a printable 164-page A4 vector PDF with exact `1:2.5` vertical cells (`1.76 × 4.40 mm`), 2-stitch overlap, a `4000 × 8000` vertical-thread mockup, and a `1000 × 800` Jacquard loom file.

### Print & weaving dimensions summary
- `6144 × 12288` px → **52 × 104 cm at 300 DPI** (or **104 × 208 cm at 150 DPI**)
- `DeskMat_120x60cm_300DPI_14173x7087.png` → **120 × 60 cm at 300 DPI**
- `Gobelin 1000 × 800 (1:2.5)` → **100 × 200 cm on a 10×4/cm Jacquard loom** / **66.7 × 133.3 cm on a 15×6/cm fine loom**

---

## Custom Lighting Guide (Create Your Own Lit Renders)

Because this repository includes **all original PBR maps** (`Native_Originals/` + `PBR_Maps/`), you can easily relight the tapestry in **Blender** (free & open-source) or any 3D/2D editor to match any mood — warm Temple of Time torchlight, bright gallery daylight, or dramatic moonlight.

### Option A: Interactive 3D Lighting in Blender (2 Minutes)
1. **Create the canvas:** Press `Shift + A → Mesh → Plane` and set Scale to `X = 1.0`, `Y = 2.0` (exact `1:2` tapestry ratio).
2. **Connect the PBR maps** in the **Shader Editor** (`Principled BSDF`):
   - **Base Color:** `Native_Originals/Cloth_TapestryChallengeMenu_Complete_Alb.png` (`Color Space: sRGB`)
   - **Roughness:** `PBR_Maps/Cloth_TapestryChallengeMenu_Complete_Rgh.png` (`Color Space: Non-Color`)
   - **Metallic:** `PBR_Maps/Cloth_TapestryChallengeMenu_Base_Mtl.png` (`Color Space: Non-Color`) — makes the Triforce, Medallions, and gold border gleam like real metallic thread!
   - **Normal Map (Important Switch 2 Detail):** Nintendo packs Switch 2 normal maps in **LA format (`Red = X`, `Alpha = Y`)**. Load `PBR_Maps/Cloth_TapestryChallengeMenu_Complete_Nrm.png` (`Color Space: Non-Color`) → connect `Color` to a **Separate Color** node (`R → X`) and `Alpha → Y` into a **Combine Color** node (with `B = 1.0`) → **Normal Map** node → `Principled BSDF Normal`.
   - *(Optional 1:1 woven threads):* Load `PBR_Maps/Cloth_TapestryChallengeMenu_Detail_AO.png` and `Detail_Alb.png` with a **Texture Coordinate → Mapping** node (`Scale X = 8, Y = 16`) and multiply them gently into `Base Color` (and blend `Detail_Nrm.png` the same LA way).
3. **Choose your lighting preset** (in Render Properties → Color Management, use **AgX** or **Filmic**):
   - **Temple of Time (Warm Candlelight / In-Game Look):** Place a warm **Area Light** (`#FFD29D`, ~3200K) slightly above and to the left of the tapestry, with a dim warm dark-brown World background.
   - **Bright Museum Gallery (Neutral):** Place a large neutral white **Area Light** (`#FFFFFF`, 5500K) centered in front of the tapestry with soft ambient fill.
   - **Dramatic Ganon / Boss Mood:** Place a deep fiery orange **Point/Area Light** (`#FF5A2A`) near the bottom and a cool moonlight **Area Light** (`#6E9BFF`) from the top-right.

### Option B: Quick Lighting in Photoshop / GIMP (No 3D Required)
1. Open `Full/Tapestry_Complete_6144x12288.png` (or `Tapestry_Complete_6144x12288_Lit.png`).
2. Add `PBR_Maps/Cloth_TapestryChallengeMenu_Cav.png` on top set to **Multiply** (`20–40%` opacity) to deepen cloth folds and crevices.
3. Use `PBR_Maps/Cloth_TapestryChallengeMenu_Base_Mtl.png` as a **layer mask** on a **Curves / Hue-Saturation** adjustment layer to boost golden brightness and metallic contrast on the Triforce and borders.
4. Add a subtle radial **Gradient / Vignette** layer (`Multiply` or `Soft Light`) tinted warm amber (`#3B2410`) or cool night blue (`#0F1A33`) to set the atmosphere.

---

## Credits

- **Extraction, reconstruction & packaging:** **JoelBeja2000**
- **Original artwork & assets:** Nintendo (*The Legend of Zelda: Ocarina of Time* — Nintendo Switch 2)
