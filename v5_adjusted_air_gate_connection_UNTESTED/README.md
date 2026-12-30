# v5: adjusted air-gate connection (UNTESTED)

**This is an optional version. Nobody has built it yet. For a first build, use v4 (the files at the top of this repo).**

What is different from v4:
- The whole high-impedance input is off the board. The red capsule turret (J1) and a new gate post (J6) are Keystone 11218 PTFE turrets in plain holes with no copper. C4 lies flat between them. R6, C4 and the capsule's red wire solder to the top of J1. C4, R7 and the FET's middle leg solder to the top of J6.
- The black capsule turret (J2) is the same as v4: plated hole, and you bridge solder from the pad over the Teflon to the pin on the back. The backplate side is much less sensitive, so it doesn't need isolation.
- C11 and C13 are small radial caps laid on their side instead of axial ones.
- R7, R9 and R10 stand upright, and the trimmer is turned around. Same circuit and values as v4 (use the main `BOM.csv`, which has v5 notes for J1, J6, C11 and C13).

![Side view of the v5 input](images/input_side_view.png)

What is in this folder:

| I want to... | Use this |
|---|---|
| Order the bare boards | `gerbers/U87_taper_v5_air_gerbers.zip` (upload as is to OSH Park) |
| See the circuit | `U87_taper_v5_air_schematic.pdf` |
| See the board | `images/board_top.png`, `images/board_bottom.png` |
| See how the input goes together | `images/input_side_view.png` |
| Change the design | `kicad/` (KiCad 10) |

Step-by-step build notes are in the main README, under "Optional v5: air-gate version".
