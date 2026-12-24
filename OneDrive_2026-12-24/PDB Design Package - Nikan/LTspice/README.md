# PDB LTspice files (EDC v0.9)

Three single-file schematics. They use only standard LTspice parts, and the models are written on each schematic, so there are no extra library or symbol files.

| File | What it shows | What to plot | Result |
|---|---|---|---|
| PDB_board.asc | The whole board (12 V, 24 V, variable) at full load, 13 V battery, repeated at 200, 300 and 400 kHz | V(reg12) and V(out12); V(bus); V(in12) | Output ripple 2.9 / 1.3 / 0.7 mV (100 mV at the regulator); bus ripple 0.3 mV or less; lowest regulator input 12.54 V; total input 11.6 A

## How to use
1. Open a file and press Run.
2. Click a labelled wire on the schematic (for example `reg12`, then `out12`) to plot its voltage. The board file draws three curves per signal, one for each switching frequency.
3. The measured numbers are under View > SPICE Output Log. In the board file, step 1 is 200 kHz, step 2 is 300 kHz and step 3 is 400 kHz.

## How the board schematic is drawn
- One row per rail: fuse, P-FET reverse protection, input filter, regulator area, output filter, LED, load.
- The regulator is treated as a box with an input and an output. `Ireg` is a current source that stands in for its input (average current plus pulses at the switching frequency), and `Vreg` is a voltage source that stands in for its output (DC plus 100 mV of ripple). No capacitor is assumed inside the regulator.
- The switching frequency is the parameter `fsw`. To try other values, edit the line `.step param fsw list 200k 300k 400k`.
- Inductors and electrolytic capacitors include their series resistance (right-click a part to see Rser).
- The battery is set to 13 V, the worst case.

Older versions are in `_old`.
