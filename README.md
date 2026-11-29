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
| [`CrossStitch_Pattern/`](CrossStitch_Pattern/) | 8 | `300 × 600` & `400 × 800` stitches | **Two printable A4 vector PDF cross-stitch patterns** with real DMC floss codes, symbol charts, 3-stitch page overlap, finished size tables, mockups, 1px-per-stitch import PNGs, and shopping list CSVs: **Standard (`300 × 600`, 46 DMC colors, 43 pages)** and **Exact-Weave (`400 × 800`, 85 DMC colors, 84 pages — matched 1:1 to the game's 800 horizontal weave rows)** |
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

## Technical Details

- **Source assets:** `romfs/Tex/Cloth_TapestryChallengeMenu_*.bntx.zs` and `romfs/Model/Obj_TapestryChallengeMenu.*.bfres.zs`
- **Native texture format:** Switch 2 (`Ounc`) BNTX, `ASTC 8×5 sRGB` (`0x3206`) for albedos, `ASTC 5×5 UNORM` LA-packed (`0x2f01`) for normal maps, `BC4 UNORM` (`0x1d01`) for roughness/cavity, unswizzled using Switch 2 64×8 GOB block-linear layout.
- **Ultra-HD thread reconstruction:** The `768 × 768` tileable fabric weave (`Detail_Alb`, `Detail_AO`, `Detail_Nrm`) is tiled at 1:1 native pixel resolution across `6144 × 12288` (8 × 16 tiles) and combined with the macro embroidery normal map (`Complete_Nrm`) using tangent-space normal blending and linear-space shading.
- **Print dimensions:**
  - `6144 × 12288` px → **52 × 104 cm at 300 DPI** (or **104 × 208 cm at 150 DPI**)
  - `DeskMat_120x60cm_300DPI_14173x7087.png` → **120 × 60 cm at 300 DPI**

---

## Credits

- **Extraction, reconstruction & packaging:** **JoelBeja2000**
- **Original artwork & assets:** Nintendo (*The Legend of Zelda: Ocarina of Time* — Nintendo Switch 2)
