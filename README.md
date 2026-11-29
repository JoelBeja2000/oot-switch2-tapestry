# The Legend of Zelda: Ocarina of Time (Switch 2) — High-Resolution Tapestry & Layers

Extracted and reconstructed directly from the original Nintendo Switch 2 game files by **JoelBeja2000**.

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

- **[Tapestry_Complete_6144x12288.png](https://github.com/JoelBeja2000/oot-switch2-tapestry/releases/download/v1.0/Tapestry_Complete_6144x12288.png)** (`6144 × 12288` px, 98.6 MB) — Complete Tapestry with 1:1 woven threads & 3D relief
- **[Tapestry_InProgress_6144x12288.png](https://github.com/JoelBeja2000/oot-switch2-tapestry/releases/download/v1.0/Tapestry_InProgress_6144x12288.png)** (`6144 × 12288` px, 96.7 MB) — In-Progress / Silhouettes version
- **[Tapestry_Base_6144x12288.png](https://github.com/JoelBeja2000/oot-switch2-tapestry/releases/download/v1.0/Tapestry_Base_6144x12288.png)** (`6144 × 12288` px, 97.8 MB) — Empty Base Tapestry
- **[DeskMat_120x60cm_300DPI_14173x7087.png](https://github.com/JoelBeja2000/oot-switch2-tapestry/releases/download/v1.0/DeskMat_120x60cm_300DPI_14173x7087.png)** (`14173 × 7087` px, 129.8 MB) — Horizontal `120 × 60 cm` (`1200 × 600 mm`) print-ready desk mat at exact **300 DPI**

All 62 individual layers, native originals, PBR maps, and the Reddit preview are included directly in the repository folders below.

---

## Folder Structure

| Folder | Files | Resolution | Description |
|---|---:|---|---|
| [`Full/`](Full/) | 4 | `6144 × 12288` (`3456 × 1536` ED) | Full tapestry renders (Complete, In-Progress, Empty Base, and Ending closeup) with 1:1 native woven thread detail and 3D normal-map relief |
| [`Layers_Complete/`](Layers_Complete/) | 21 | `6144 × 12288` RGBA | All 21 individual completed story/quest elements on a full aligned canvas with exact feathered transparency — ready to stack directly over `Tapestry_Base_6144x12288.png` in Photoshop, GIMP, or Figma |
| [`Layers_Cropped/`](Layers_Cropped/) | 21 | Up to `6002 × 1159` RGBA | The same 21 completed elements tightly cropped to each piece's exact bounding box (transparent PNG) |
| [`Layers_InProgress/`](Layers_InProgress/) | 20 | `6144 × 12288` RGBA | All 20 unlocked/in-progress silhouette layers on a full aligned canvas with feathered transparency |
| [`Print_and_Preview/`](Print_and_Preview/) | 2 | `14173 × 7087` & `6144 × 12288` | Horizontal `120 × 60 cm` (`1200 × 600 mm`) desk mat version at exact **300 DPI** (Great Deku Tree on the left → Ganon on the right) + `< 20 MB` high-quality JPEG preview |
| [`Gobelin_Tapestry_Pattern/`](Gobelin_Tapestry_Pattern/) | 4 | `1000 × 800` vertical stitches (`1:2.5`) | **Authentic 1:1 Game-Weave Gobelin Tapestry Pattern** (164-page A4 vector PDF with exact `1:2.5` vertical stitch cells matching `Detail_Alb`'s 100×40 weave geometry, **90 real DMC colors**, 800,000 stitches, `4000 × 8000` vertical-thread mockup, `1000 × 800` Jacquard loom file, and `DMC_Shopping_List_Gobelin_1000x800.csv`) |
| [`CrossStitch_Pattern/`](CrossStitch_Pattern/) | 8 | `300 × 600` & `400 × 800` square stitches | Two printable A4 vector PDF square cross-stitch patterns for standard Aida fabric (**Standard `300 × 600`, 46 DMC colors, 43 pages** and **Exact-Row `400 × 800`, 85 DMC colors, 84 pages**) with mockups, 1px-per-stitch PNGs, and shopping list CSVs |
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

### 6. Exact-Weave Cross-Stitch Pattern (`400 × 800`, 85 DMC colors)
- 2D FFT analysis showed `Detail_Alb` (`768 × 768`) contains **100 vertical stitches × 40 horizontal rows** per tile, and `Complete_Alb` (`1536 × 3072`) has **800 baked-in horizontal weave rows** (3.84 px/row).
- The **Exact-Weave** pattern (`400 × 800` square stitches = 320,000 stitches) matches those 800 rows 1:1, mapping every stitch in perceptual **CIELAB** color space to the official 454-color **DMC embroidery floss** catalog (selecting the top 85 DMC colors for Exact-Weave, and 46 DMC colors for the `300 × 600` Standard version), then generating printable vector A4 PDF charts via ReportLab with 10×10 bold grids and 3-stitch page overlap.

### Print dimensions summary
- `6144 × 12288` px → **52 × 104 cm at 300 DPI** (or **104 × 208 cm at 150 DPI**)
- `DeskMat_120x60cm_300DPI_14173x7087.png` → **120 × 60 cm at 300 DPI**
- `CrossStitch 400 × 800` → **72.6 × 145.1 cm on 14ct Aida** / **40.6 × 81.3 cm on 25ct Evenweave**

---

## Credits

- **Extraction, reconstruction & packaging:** **JoelBeja2000**
- **Original artwork & assets:** Nintendo (*The Legend of Zelda: Ocarina of Time* — Nintendo Switch 2)
