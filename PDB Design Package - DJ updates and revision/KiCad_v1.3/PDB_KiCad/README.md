# PDB KiCad project, v1.3 (EDC v1.3)

Open `PDB.kicad_pro` in KiCad 10. All files are saved in KiCad 10 format.

## Status (checked in KiCad 10.0, 2026-12-02)
- **ERC:** 0 errors, 0 warnings.
- **Update PCB from Schematic:** no changes left to apply. The only notes are the barrel jack's two mounting tabs, which have no net (normal).
- **DRC with schematic parity:** 0 errors, 0 warnings, 0 unconnected pads, 0 parity issues (ground zone refilled before the check).
- **Footprints:** KiCad 10 library versions, updated from the library with 0 errors.
- **Stackup:** 2 layers, 2 oz (0.07 mm) copper both sides, 1.6 mm total.
- **3D models:** every part has one except the regulator placeholders and mounting holes (intended). Two are close substitutes; see below.

## What changed in v1.3
| Change | Why |
|---|---|
| **Variable rail and its trimmer removed.** Two rails left: 12 V and 24 V | No load needs a variable rail; the regulator's output is set inside its own design |
| Loads set from the team power sheet: **12 V = cooling fan + LiDAR, 24 V = PoE injector (WiFi Bullet)** | The Jetson is powered from the battery board, not this PDB. Board peak about 1.5–2 A, designed for 3 A |
| Fuses: **main 5 A, both rails 2 A** (all in the plain Keystone 3568 holder) | Sized for the real loads. The main stays at 5 A so a rail fault blows only that rail's fuse |
| **XT60 now vertical** (Amass XT60PB-M) | Requested |
| **Every power track 1.0 mm** (0.8 mm short stubs), gate 0.4 mm, LED 0.3 mm | 1 mm on 2 oz copper carries the 5 A fuse current at about 17 °C rise; real current is under half that |
| **Board 145 × 72 mm** (was 154.8 × 110), holes moved to the new corners | Two regulator rows instead of three. About 46 % smaller than last year's board |
| C1 220 µF → **100 µF** (same part as the rail electrolytics) | A 3 A board needs less bulk capacitance |
| L201 (24 V input filter) SRP1265A → **SRP7028A-100M** (same 10 µH, 7.3 mm instead of 13.5 mm) | The old part was rated 10 A for a 1 A rail |
| Rail order: 24 V row on top, 12 V row below; J201/J101 on the right edge, J102 and the barrel jack on the bottom edge | Fits the smaller outline |
| 3D models added for the fuses, L201 and the test points (`PDB.3dshapes/`) | The KiCad library has none for these parts |

Unchanged: the circuit of each stage (P-FET reverse protection, TVS, LC filters on 24 V only, LEDs, test points), the 2 oz stackup, the solid bottom ground plane with nothing routed on it.

## What's here
| File | What it is |
|---|---|
| `PDB.kicad_pro` | Project file: open this one |
| `PDB.kicad_sch` | Schematic: input stage + 12 V and 24 V rails |
| `PDB.kicad_pcb` | Board, routed, ground zone filled |
| `PDB.kicad_sym`, `PDB.pretty/`, `PDB.3dshapes/` | Project libraries: P-FET with PowerPAK pinout, regulator-area placeholders, 3D models |
| `PDB_BOM_v1.3.csv` | Bill of materials with manufacturers and part numbers |
| `PDB_schematic_v1.3.pdf` | Schematic for review |
| `PDB_v1.3_3D_real_models.png` | 3D view of the board |

## 3D models: what is exact and what is approximate
| Part | Model used | Exact? |
|---|---|---|
| Fuse holders F1, F101, F201 (Keystone 3568) | KiCad library model of the 3568 | Yes |
| Fuses inside the holders | Simple shape at the real mini blade size, in the standard colours (5 A tan, 2 A grey) | Approximate (no public mini-fuse model) |
| L201 (Bourns SRP7028A) | KiCad model of the Bourns SRP5030T (same 2.8 mm height and style), stretched to 7.3 × 6.6 mm | Approximate |
| Test points (Keystone 5000) | KiCad model of the Keystone 5005, scaled to 80 % | Approximate (renders blue; real parts are red) |
| XT60 vertical, FETs, everything else | KiCad library / project models | Yes |

KiCad ignores the stretch and scale settings when it exports a STEP file of the whole board, so in a board STEP export L201 and the test points show at their original size. That only matters for mechanical CAD. For exact models, download the free STEP files from SnapMagic (snapeda.com) or the Bourns / Keystone product pages, put them in `PDB.3dshapes/`, and point the footprints at them (Footprint Properties → 3D Models).

## Regulator areas (U101 = 12 V, U201 = 24 V)
Placeholders: 50 × 25 mm outline plus 2 mm keep-clear, pads VIN, GND, VOUT, GND. U101 will be the LT8648SJV#PBF; the 24 V part (a boost) is still open.
To drop in the regulator team's design blocks: place each block as a sheet with *Place as Group*, update the PCB (F8), delete the placeholder, then *Apply Design Block Layout*.
The regulator input/output nets are not labelled in the schematic yet (KiCad calls them `Net-(D101-K)`, `Net-(U201-VIN)`, `Net-(U201-VOUT)`). Add labels `12V_REG_IN`, `24V_REG_IN`, `24V_REG_OUT` before the design blocks go in, so the block nets match by name.
If a regulator ends up larger than 50 × 25 mm, its row has to grow.

## To do (for Dylan / the team)
1. **Review the fuse values:** 5 A main, 2 A on each rail. If the 24 V load grows past about 0.75 A, or 12 V past about 1.5 A, that rail's fuse has to go up.
2. **Add the cooling fan to the power sheet.** It is the only load without a number.
3. **Check the XT60:** pad 1 is `+` (marked on silkscreen). Check that against the battery-board cable, and check that a vertical XT60 suits the cable route in the box.
4. **Decide the outputs:** two 12 V screw terminals plus a barrel jack, and one 24 V terminal. Removing any unused one frees space.
5. **Regulator team:** 24 V regulator part, both board sizes, switching frequency, design blocks (net names above).
6. **Optional:** swap L202 (XAL7030-222, 7 × 7 mm) for the XAL5030-222 (5 × 5 mm, same value); exact STEP models for L201 and the test points.
7. **Before ordering:** after the design blocks are in, rerun ERC, F8 and DRC with parity; order 2 oz copper.

Full reasoning for every value: *PDB Electrical Design Criteria v1.3* and *PDB Design Decisions v1.3*.
