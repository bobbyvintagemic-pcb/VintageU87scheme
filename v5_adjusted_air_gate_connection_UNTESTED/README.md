# v5: adjusted air-gate connection (UNTESTED)

**This is an optional version. Nobody has built it yet. For a first build, use v4 (the files at the top of this repo).**

What is different from v4:
- The FET is moved closer to the capsule (about 17 mm from the turrets instead of about 24 mm).
- The gate is wired **in the air**: there are no gate pads or copper. The FET's middle leg, the gate end of C4 and the gate end of R7 are soldered together above the spot marked **GATE AIR** on the board.
- Same circuit, same parts (use the main `BOM.csv`) and same body fit as v4. R9 and R10 stand upright, and the trimmer is turned around.

What is in this folder:

| I want to... | Use this |
|---|---|
| Order the bare boards | `gerbers/U87_taper_v5_air_gerbers.zip` (upload as is to OSH Park) |
| See the circuit | `U87_taper_v5_air_schematic.pdf` |
| See the board | `images/board_top.png`, `images/board_bottom.png` |
| Change the design | `kicad/` (KiCad 10) |

How to build the air-gate joint is in the main README, under "Optional v5: air-gate version".
