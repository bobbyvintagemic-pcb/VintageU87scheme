# U87-style DIY mic board for the tapered "TLYS 87" body

A free, open 2-layer board for building a vintage-style U87 FET condenser mic (cardioid only) in the tapered 87-style body sold on Alibaba as [**"TLYS 87 DIY Mic Body Housing Shell case with XLR"**](https://www.alibaba.com/product-detail/TLYS-87-Microphone-Body-Housing-Shell_1601967082024.html) (the seller's photo gives 58 mm wide x 210 mm tall, with 117 mm frame rails).

![Board top](images/board_top.png)

## Which files do I need?

| I want to... | Use this | What to do with it |
|---|---|---|
| **Order the bare boards** | `gerbers/U87_taper_v5_gerbers.zip` | Upload the zip **as is** (don't unzip it) to a board maker. OSH Park is easiest: go to oshpark.com, drag the zip in, keep the default options (2-layer, 1.6 mm), and order. You get 3 boards for roughly $25 to $30. |
| **Buy the parts** | `BOM.csv` | Opens in Excel, Numbers or Google Sheets. Every part, its value, and an example Mouser part number you can paste into Mouser's search. |
| **Build it** | This README (build notes below), `U87_taper_v5_schematic.pdf`, and the pictures in `images/` | Follow the build notes. Each part's name and value is printed on the board next to it. |
| **Hear what it sounds like** | `samples/` | WAV recordings from the finished mic. |
| **Change the design** | `kicad/` folder | Only needed if you want to edit the board. Open `U87_taper.kicad_pro` in KiCad 10 (free). |

**If you only want to build one, you need just three things:** the gerbers zip (to order boards), `BOM.csv` (to order parts) and this README (to build). You can ignore the `kicad/` folder.

### Quick start
1. **Check your body.** Make sure it is the TLYS 87 frame (see "Will it fit my body?" below).
2. **Order boards** with the gerbers zip.
3. **Order parts** from `BOM.csv`, plus the capsule, transformer and polystyrene caps listed under "What I used".
4. **Build** using the build notes. Build the input (posts, C4, R6, R7, FET) last.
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

Recordings from the finished mic (v3 board, same circuit) are in [`samples/`](samples/).

## Status

- **This is v5.** An earlier version of this board (v3) was built and works: clear, detailed sound, cardioid pattern confirmed, voltages on target. The sound samples are from that mic.
- v5 keeps the same circuit and part values, fixes v3's fit problems in this body, and takes the whole high-impedance input off the board (see "What's new in v5").
- **v5 itself has not been built yet.** It passes all design checks, but if you build one, please share how it went.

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

## What's new in v5

**Fit fixes for this body** (from building v3):
- No solder joints over the frame rails, so the board sits flat without spacers.
- Tall parts kept within 10 mm of the centerline. On v3, C12 and C14 pressed against the body tube, and that caused **crackle and fuzz on low notes** until they were bent inward.
- Several resistors stand up to free up room. Plastic parts are at least 6 mm from the capsule post, so soldering the capsule wire won't heat the polystyrene caps.

**The input is in the air.** The capsule side of C4 and the FET gate are both about 1 gigaohm. At that level, a tiny leak across the board (flux, dust, humidity) can show up as noise or crackle. So v5 keeps them off the board completely:
- **J1 (RED DIAPH)** and **J6 (GATE POST)** are PTFE (Teflon) turrets in plain holes, with no copper around them. Press them in and **do not solder their bottom pins**.
- The capsule's red wire, R6 and C4 solder to the top of J1. C4, R7 and the FET's middle (gate) leg solder to the top of J6. C4 hangs in the air between the two post tops, not touching the board.
- **The black capsule wire (BLK BACK) goes in a plain plated hole,** like the transformer wires. The backplate side is about 1,000 times less sensitive, so it doesn't need a post.
- High-voltage parts are at least 6 mm from the input. KiCad's design rule check shows 0 errors.

**Easier parts:** C11 and C13 are small radial caps laid on their side, instead of axial ones, which are hard to find.

## Circuit

The vintage U87 circuit, simplified to cardioid only: no pad, no low cut, no pattern switch.
- Capsule: **Arienne K87 V3 single-sided**, 2 wires: red = front diaphragm (RED DIAPH post), black = backplate (BLK BACK hole). Other single-sided 2-wire K87 types should work the same way.
- FET: 2N3819. Supply: 56K + 24 V zener from phantom power. Output: AMI T13-style transformer.
- Schematic: `U87_taper_v5_schematic.pdf` (parts are connected by net labels). KiCad 10 files are in `kicad/`.
- Parts list with example Mouser numbers: `BOM.csv`.
- Polystyrene caps C4 (470 pF) and C6 (220 pF) are hard to find new. We used Dany's polystyrene cap kit from microphonediy.com. It has more caps than this board needs.

## Ordering

`gerbers/U87_taper_v5_gerbers.zip` is ready for OSH Park (standard 2-layer, 1.6 mm). Upload it as is. Other board houses should accept it too. The screw slots are milled slots.

## Build notes

1. **Solder everything except the input first:** all parts other than J1, J6, C4, R6, R7 and Q1.
2. **Build the input** (see the picture below). Handle the 1G resistors by the leads only, and don't touch these joints with your fingers.

   ![Side view of the input](images/input_side_view.png)

   1. Press both PTFE posts (J1 at RED DIAPH, J6 at GATE POST) straight down until the flange sits on the board. Do not solder their bottom pins.
   2. Solder R6's bottom lead in its pad. Stand R7 in its pad next to J6. Put only the FET's two outer legs (D and S) through the board, flat side toward the capsule end, left leg in the square D pad, and solder them.
   3. **Clean the whole board with 99% IPA now** and let it dry fully. C4 goes in after this, because alcohol is hard on polystyrene caps.
   4. Hang C4 in the air between the two post tops, using its own leads. Trim each lead so it just reaches its post. C4 should not touch the board or anything else.
   5. Bend R6's top lead to the top of J1, and R7's top lead and the FET's middle (gate) leg to the top of J6.
   6. Solder the J6 joint (C4, R7, gate leg), then the J1 joint (C4, R6), each quickly, with a heat sink clip on C4's lead between the post and its body.
   7. Check that nothing on these joints touches the board or any other part. If a joint needs cleaning, use a cotton swab barely damp with IPA on the joint only, and keep it off C4.
3. **Capsule wires:** tin each wire first and solder quickly (2 to 3 s). Red goes to the top of J1 (keep the heat sink clip on C4's lead). Black goes through the BLK BACK hole and is soldered on the back.
4. **Set the bias** with 48 V phantom on, using the test pads: adjust RV1 until **DRN is about halfway between SRC and V21** (C10 +). Example: SRC 3.9 V, V21 20.1 V, DRN 12 V. SRC should be under 5 V. You can replace RV1 with a fixed resistor (R11) afterward.
5. **Polarity:** find which wire of each transformer pair is "A" with a 1.5 V battery test and tape it. In our build, taped black to BLK A and taped yellow to **YEL A** came out inverted, so use **YEL B** for the taped yellow wire. Check with a plosive "P" test: the first swing should go up.
6. Slide the body on and make sure nothing presses hard against it.

## Sound notes

The K87-style capsule is bright, and the vintage circuit keeps some of that. If "s" sounds are too strong, the usual fix builders mention is a slightly bigger C6 (de-emphasis cap), for example 270 to 330 pF instead of 220 pF. That change is untested on this board.

Expected self-noise is about 18 to 19 dB-A (a calculated estimate, not measured), similar to a vintage U87.

## License and credits

Board layout: free to use, change and share under CC BY-SA 4.0.

Based on the published vintage Neumann U87 circuit. This board is an independent layout and is not affiliated with or endorsed by Neumann. "U87" is used only to describe the circuit style. Thanks to the DIY mic community, whose published notes and builds made this possible. If you want a full kit with support, consider buying from the people who make them.
