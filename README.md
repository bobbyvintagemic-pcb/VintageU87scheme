# U87-style DIY mic board for the tapered "TLYS 87" body

A free, open 2-layer board for building a vintage-style U87 FET condenser mic (cardioid only) in the tapered 87-style body sold on Alibaba as [**"TLYS 87 DIY Mic Body Housing Shell case with XLR"**](https://www.alibaba.com/product-detail/TLYS-87-Microphone-Body-Housing-Shell_1601967082024.html) (the seller's photo gives 58 mm wide x 210 mm tall, with 117 mm frame rails).

![Board top](images/board_top.png)

## Which files do I need?

| I want to... | Use this | What to do with it |
|---|---|---|
| **Order the bare boards** | `gerbers/U87_taper_v4_gerbers.zip` | Upload the zip **as is** (don't unzip it) to a board maker. OSH Park is easiest: go to oshpark.com, drag the zip in, keep the default options (2-layer, 1.6 mm), and order. You get 3 boards for roughly $25 to $30. |
| **Buy the parts** | `BOM.csv` | Opens in Excel, Numbers or Google Sheets. Every part, its value, and an example Mouser part number you can paste into Mouser's search. |
| **Build it** | This README (build notes below), `U87_taper_v4_schematic.pdf`, and the pictures in `images/` | Follow the build notes. Each part's name and value is printed on the board next to it. |
| **Hear what it sounds like** | `samples/` | WAV recordings from the finished mic. |
| **Try the air-gate version (optional, untested)** | the `v5_adjusted_air_gate_connection_UNTESTED/` folder | Same circuit and parts as v4, with the whole high-impedance input (capsule to FET gate) on insulated PTFE posts instead of the board. See "Optional v5: air-gate version" below. If this is your first build, use v4. |
| **Change the design** | `kicad/` folder | Only needed if you want to edit the board. Open `U87_taper.kicad_pro` in KiCad 10 (free). |

**If you only want to build one, you need just three things:** the gerbers zip (to order boards), `BOM.csv` (to order parts) and this README (to build). You can ignore the `kicad/` folder.

### Quick start
1. **Check your body.** Make sure it is the TLYS 87 frame (see "Will it fit my body?" below).
2. **Order boards** with the gerbers zip.
3. **Order parts** from `BOM.csv`, plus the capsule, transformer and polystyrene caps listed under "What I used".
4. **Build** using the build notes. Solder the FET last.
5. **Set the bias** with a multimeter and phantom power (build note 4).

### Tools you will need
- Soldering iron (fine tip) and solder
- Multimeter (DC volts), for setting the bias
- 99% isopropyl alcohol and a small brush, for cleaning flux
- Flush cutters
- Something that supplies 48 V phantom power (any interface or preamp with phantom)

## What I used

| Part | What I used |
|---|---|
| Body | ["TLYS 87" DIY mic body with XLR, from Alibaba](https://www.alibaba.com/product-detail/TLYS-87-Microphone-Body-Housing-Shell_1601967082024.html) |
| Capsule | Arienne Audio K87 V3 single-sided (2 wires) |
| Transformer | AMI T13-style open-frame output transformer |
| FET | 2N3819 |
| Polystyrene caps (C4, C6) | Dany's polystyrene cap kit (microphonediy.com) |
| Everything else | Mouser, see `BOM.csv` |
| Boards | OSH Park, standard 2-layer purple |

## Sound samples

Recordings from the finished mic (v3 board) are in [`samples/`](samples/).

## Status

- **This is v4.** The earlier version (v3) was built and works: clear, detailed sound, cardioid pattern confirmed, voltages on target.
- v3 had **fit problems in this body**, so v4 moves parts around to fix them (see "What changed in v4"). The circuit and part values are the same.
- **v4 itself has not been built yet.** The changes are small and the board passes design checks, so it should work, but nobody has built one yet. If you build it, please share how it went.

## Will it fit my body?

The outline and screw slots are made for the TLYS 87 frame:
- Board 80 mm long, starts 2 mm below the head plate. 42 mm wide, tapering to 37 mm.
- Screw slots (3.2 x 5.5 mm, for M2.5) at 30 mm and 70 mm below the head plate, 35.5 mm apart (top pair) and 31 mm apart (lower pair).

**Measure your frame before ordering.** Other 87-style bodies may differ.

The seller's frame measurements: screw holes 35.5 mm apart (top pair) and 31 mm apart (lower pair), with 40 mm between the pairs:

<img src="images/body_listing_photo.png" alt="Seller photo of the TLYS 87 frame with measurements" width="250">

*(Photo from the seller.)*

Alibaba listings move around, but the actual sellers seem to use the same product photos. If the link above stops working, search Alibaba for "TLYS 87 microphone body" or "V87 DIY mic shell" and look for this photo:

<img src="images/body_listing_main.png" alt="Seller's main listing photo: V87 DIY mic shell with parts and dimensions" width="400">

*(Main photo from the seller's listing.)*

## What changed in v4

- No solder joints over the frame rails, so the board sits flat without spacers.
- Tall parts (film caps, tantalums, C12, C14, trimmer, FET, standing resistors) kept within 10 mm of the centerline. On v3, C12 and C14 pressed against the body tube, and that caused **crackle and fuzz on low notes** until they were bent inward and taped.
- Six resistors stand up (R11, R12, R14, R15, R16, R17) to free up room.
- Plastic parts at least 6 mm from the capsule turrets, so soldering the capsule wires won't heat the polystyrene caps.
- Wire pads 3.9 mm apart.
- All high-impedance spacing kept equal to v3 or better (high-voltage nets at least 6 mm from the FET gate copper, 1 mm keep-out around the gate).

## Optional v5: air-gate version (untested)

After I shared v4, builders on GroupDIY suggested keeping the high-impedance input off the board (the capsule side of C4 and the FET gate are both about 1 gigaohm). Bare fiberglass, flux and humidity can leak a tiny current into those points, which shows up as noise or crackle. v5 takes the whole input off the board:

- **Two PTFE (Teflon) posts in plain holes, with no copper around them:**
  - **J1 (red capsule turret):** the capsule's red wire, the FD end of R6 and the FD end of C4 solder to its top.
  - **J6 (gate post, marked GATE POST):** the other end of C4, the gate end of R7 and the FET's middle leg solder to its top.
  - Both are Keystone 11218, the same part as the black capsule turret. Press them in and **do not solder their bottom pins**.
  - **The black capsule turret (J2) stays the same as v4:** plated hole, and you still bridge solder from the pad over the Teflon to the brass pin on the back. The backplate side feeds the capsule its polarizing voltage through a 1M resistor and the feedback parts, so it is about 1,000 times less sensitive than the red side and doesn't need isolation. The turret there is just a sturdy post for the thin capsule wire.
- **C4 lies flat between the two posts,** so the path from capsule to gate never touches the board.
- **C11 and C13 are small radial caps laid on their side** (4 to 5 mm diameter) instead of axial ones, which are harder to find.
- R7, R9 and R10 stand upright, and the trimmer is turned around. Same circuit and values as v4.
- The FET sits about 23 mm from the capsule turrets, about the same as v4. C4 has to stay 6 mm from the red turret so soldering the capsule wire won't melt it, and that sets the spacing. Instead of moving the FET closer, v5 takes the input off the board completely.
- Passes the same checks as v4: no joints over the frame rails, tall parts within 10 mm of center, plastic parts at least 6 mm from the turrets, high-voltage parts at least 6 mm from the input, 0 errors in KiCad's design rule check.
- **Nobody has built v5 yet.** v4 is the safer first build.

![v5 board top](v5_adjusted_air_gate_connection_UNTESTED/images/board_top.png)

All v5 files are in their own folder, `v5_adjusted_air_gate_connection_UNTESTED/`, so they don't get mixed up with v4: `gerbers/U87_taper_v5_air_gerbers.zip` (order boards), `U87_taper_v5_air_schematic.pdf`, `kicad/` (KiCad files) and `images/`. Use the same `BOM.csv` (see the v5 notes on J1, J6, C11 and C13).

**Building the v5 input** (do this last, after everything else is soldered and cleaned):

![Side view of the v5 input](v5_adjusted_air_gate_connection_UNTESTED/images/input_side_view.png)

1. Press both PTFE posts (J1 at RED DIAPH, J6 at GATE POST) straight down into their holes until the flange sits on the board. Do not solder their bottom pins. (The black turret J2 is different: bridge-solder it on the back like v4.)
2. Solder R6's bottom lead (ground) in its pad, and bend its top lead over to the top of J1. Stand R7 in its ground pad next to J6 and bend its top lead over to J6.
3. Lay C4 flat between the two posts and bend its leads up to the post tops.
4. Put only the FET's two outer legs (D and S) through the board, flat side toward the turrets. Bend the middle (gate) leg back to J6.
5. Solder the J6 joint (C4, R7, gate leg), then the J1 joint (C4, R6), each quickly, with a heat sink clip on C4's lead between the post and its body. Solder the capsule's red wire to J1 last, again with the clip on C4's lead.
6. Nothing on these joints should touch the board or any other part. Clean them with 99% IPA and don't touch them with your fingers.

## Circuit

The vintage U87 circuit, simplified to cardioid only: no pad, no low cut, no pattern switch.
- Capsule: **Arienne K87 V3 single-sided**, 2 wires: red = front diaphragm (RED DIAPH turret), black = backplate (BLK BACK turret). Other single-sided 2-wire K87 types should work the same way.
- FET: 2N3819. Supply: 56K + 24 V zener from phantom power. Output: AMI T13-style transformer.
- Schematic: `U87_taper_v4_schematic.pdf` (parts are connected by net labels). KiCad 10 files are in `kicad/`.
- Parts list with example Mouser numbers: `BOM.csv`.
- Polystyrene caps C4 (470 pF) and C6 (220 pF) are hard to find new. We used Dany's polystyrene cap kit from microphonediy.com. It has more caps than this board needs.

## Ordering

`gerbers/U87_taper_v4_gerbers.zip` is ready for OSH Park (standard 2-layer, 1.6 mm). Upload it as is. Other board houses should accept it too. The screw slots are milled slots.

## Build notes

1. **The FET goes in the Q1 footprint** (marked Q1 with D G S letters), not in the GND / SRC / DRN test pads below it. Flat side toward the turrets, left leg in the square D pad. Solder it last.
2. Clean the high-impedance area (C4, R6, R7, FET, turrets, marked CLEAN WELL) very well with 99% IPA and let it dry fully. Handle the 1G resistors by the leads only.
3. **Capsule turrets (J1, J2):** the Keystone 11218 turret's brass pin sits inside a Teflon sleeve, so it is insulated from the board. Pushing it in does not connect it. Press it in until it sits flush, then on the back, solder from the copper pad over the Teflon to the brass pin, so the solder bridges the two. Check with a meter that each turret connects to its pad.
   Capsule wires: tin the wire first, solder quickly (2 to 3 s).
4. **Set the bias** with 48 V phantom on, using the test pads: adjust RV1 until **DRN is about halfway between SRC and V21** (C10 +). Example: SRC 3.9 V, V21 20.1 V, DRN 12 V. SRC should be under 5 V. You can replace RV1 with a fixed resistor (R11) afterward.
5. **Polarity:** find which wire of each transformer pair is "A" with a 1.5 V battery test and tape it. In our build, taped black to BLK A and taped yellow to **YEL A** came out inverted, so use **YEL B** for the taped yellow wire. Check with a plosive "P" test: the first swing should go up.
6. Slide the body on and make sure nothing presses hard against it.

## Sound notes

The K87-style capsule is bright, and the vintage circuit keeps some of that. If "s" sounds are too strong, the usual fix builders mention is a slightly bigger C6 (de-emphasis cap), for example 270 to 330 pF instead of 220 pF. That change is untested on this board.

Expected self-noise is about 18 to 19 dB-A (a calculated estimate, not measured), similar to a vintage U87.

## License and credits

Board layout: free to use, change and share under CC BY-SA 4.0.

Based on the published vintage Neumann U87 circuit. This board is an independent layout and is not affiliated with or endorsed by Neumann. "U87" is used only to describe the circuit style. Thanks to the DIY mic community, whose published notes and builds made this possible. If you want a full kit with support, consider buying from the people who make them.
