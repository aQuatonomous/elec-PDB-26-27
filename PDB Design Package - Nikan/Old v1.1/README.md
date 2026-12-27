# PDB KiCad project (EDC v1.1)

Open `PDB.kicad_pro` in KiCad 10. All files are saved in KiCad 10 format.

## Status (checked in KiCad 10.0, 2026-11-22)
- **ERC:** 0 errors, 0 warnings.
- **DRC:** 0 errors, 0 warnings, 0 unconnected pads (zones refilled before the check).
- **Schematic ↔ PCB:** all 61 footprints are linked to their symbols, and every pad is on the same net as in the schematic.
- **Footprints:** KiCad 10 library versions.
- **Stackup:** 2 layers, 2 oz (0.07 mm) copper both sides, 1.44 mm FR4 core, 1.6 mm total.
- **3D models:** every part has one except the regulator placeholders and mounting holes (intended).

## What changed in v1.1
| Change | Why |
|---|---|
| TVS D1: SMCJ18A → **SMAJ18CA** (SMA package) | Chosen from the team's SMAJ kit. Same 18 V standoff and 29.2 V clamp. |
| 12 V rail: input LC filter (L101) and output LC filter (L102, C103, C104, TP102) **removed** | The 12 V regulator is the LT8648S. It has its input caps built in and its own ripple is under 10 mV, which the Jetson, LiDAR and pump don't need filtered further. The 22 µF + 100 µF bulk caps stay at its input. |
| 24 V output inductor L202: 1 µH → **2.2 µH** (Coilcraft XAL7030-222) | The 24 V regulator must be a boost (24 V from a 13–16.8 V battery), and boost outputs are noisier. Filtering is now focused on this rail. |
| 3D models for J1 (XT60PW-M) and L201/L301 (SRP1265A) | KiCad's library has none for these parts. Simple, dimensionally accurate models are in `PDB.3dshapes/`. |
| Label positions, 2 oz stackup | Built into the files; silkscreen DRC is clean. |

## What's here
| File | What it is |
|---|---|
| `PDB.kicad_sch` | Schematic: input stage + 12 V, 24 V and variable rails |
| `PDB.kicad_pcb` | Board, 154 × 110 mm, placed, routed, zones filled |
| `PDB.kicad_sym`, `PDB.pretty/`, `PDB.3dshapes/` | Project libraries: P-FET with PowerPAK pinout, regulator-area placeholders, the two 3D models |
| `PDB_BOM_v1.1.csv` | Bill of materials with manufacturer part numbers |
| `PDB_schematic_v1.1.pdf` | Schematic for review |

## Regulator areas (U101, U201, U301)
Placeholders: 50 × 25 mm outline plus 2 mm keep-clear, pads VIN, GND, VOUT, GND; U301 also has trimmer pads TRIM1 / W / TRIM3. U101 will be the LT8648SJV#PBF.
To drop in the regulator team's design blocks: place each block as a sheet with *Place as Group*, update the PCB (F8), delete the placeholder, then *Apply Design Block Layout*. Nets: `12V_REG_IN` → `+12V` (no output filter on 12 V), `24V_REG_IN` / `24V_REG_OUT`, `VAR_REG_IN` / `VAR_REG_OUT`.
If a regulator ends up larger than 50 × 25 mm, its row has to grow. 

## Still to confirm before ordering
- **Jetson:** if it moves onto the 12 V rail, raise F101 (7.5 A) and recheck the 20 A total. The LT8648S itself is rated 15 A.
- **TVS direction:** the SMAJ18CA is bidirectional, so a reversed battery no longer blows the main fuse. The battery board's own reverse protection and the per-rail P-FETs still protect the rails, but C1 (220 µF electrolytic) would see the reversed voltage.
- **XT60 polarity:** pad 1 is `+` (marked on silkscreen). Check against the battery-board cable.
- **Main fuse holder:** BOM uses Keystone 3568-20 (listed at 30 A) for the 25 A fuse. Confirm the rating.
- **Trimmer value** is a placeholder until the regulator team gives the feedback divider.
- **3D models** for J1 and the 10 µH inductors are simplified (correct size and pin positions). Swap in the manufacturers' STEP files if you need exact detail for the enclosure.
