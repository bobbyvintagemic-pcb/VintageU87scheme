# v5: adjusted air-gate connection (UNTESTED)

**This is an optional version. Nobody has built it yet. For a first build, use v4 (the files at the top of this repo).**

What is different from v4:
- The FET is moved closer to the capsule (about 18 mm from the turrets instead of about 24 mm).
- The gate never touches the board. The FET's middle leg, the gate end of C4 and the gate end of R7 solder to the top of a **PTFE (Teflon) post** (J6, marked **GATE POST**). The post is a Keystone 11218, the same part as the capsule turrets, pressed into a plain hole with no copper around it.
- Same circuit and parts as v4 (use the main `BOM.csv`, which lists the extra 11218 as J6). R9 and R10 stand upright, and the trimmer is turned around.

![Side view of the gate post joint](images/gate_post_side_view.png)

What is in this folder:

| I want to... | Use this |
|---|---|
| Order the bare boards | `gerbers/U87_taper_v5_air_gerbers.zip` (upload as is to OSH Park) |
| See the circuit | `U87_taper_v5_air_schematic.pdf` |
| See the board | `images/board_top.png`, `images/board_bottom.png` |
| See how the gate joint goes together | `images/gate_post_side_view.png` |
| Change the design | `kicad/` (KiCad 10) |

Step-by-step build notes for the gate post are in the main README, under "Optional v5: air-gate version".
