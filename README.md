# SCART → Commodore 1960 sync adapter (v5.1)

![Top and bottom renders of the board, made from the Gerber files](images/scart1960_v5.1_preview.png)

Console RGB from a right-angle SCART socket passes straight through to the Commodore 1960's VGA input. An LM1881M takes sync off the composite video on SCART pin 20 and outputs csync on VGA pin 13 (H) and V sync on VGA pin 14. An optional 74HCT125 buffers both sync lines. Console stereo audio comes out on a PJ-307 3.5 mm jack, since the 1960 has no audio. The jack is optional; see "Video without the audio jack" below.

## Repository layout
- `gerbers/scart1960_v5.1_gerbers.zip`: fab files (Gerber X2 + Excellon). This is the only file a board house needs.
- `kicad/`: KiCad 7 board and project, plus `scart1960.pretty` (the SCART and PJ-307 footprints) and `fp-lib-table`.
- `BOM.csv`: parts list.
- `ASSEMBLY.md`: step-by-step assembly guide with a labelled assembly drawing (part placement, pin 1 and polarity, build options, checks before power).
- `images/`: the assembly drawing, plus top, bottom and combined renders made from the Gerbers.

There is no schematic file: the board was generated directly. The circuit is documented in the netlist and electrical review below.

## Fab settings
- 60 × 70 mm, 2 layers, 1.6 mm FR-4, 1 oz copper. Any color and surface finish.
- Upload `gerbers/scart1960_v5.1_gerbers.zip` as-is.
- Checked against both JLCPCB's and PCBWay's published minimums:
  - Annular ring ≥ 0.15 mm
  - Drill ≥ 0.3 mm
  - Hole-to-hole (different nets) ≥ 0.70 mm
  - Track width 0.25 mm, clearance 0.2 mm
  - Silk text ≥ 1.0 mm tall with ≥ 0.15 mm stroke
  - Solder mask expansion 0.05 mm
- Plated slots, all at least 2:1 length to width:
  - USB-C: 0.6 × 1.2 mm
  - J4 pin row: 0.9 × 1.9 mm
  - J4 sleeve: 1.1 × 2.3 mm
- J4 peg holes: 1.5 mm non-plated, at least 0.9 mm from the board edge

## What changed in v5.1
- **Component values are printed on the top silkscreen.**
  - Resistor values sit inside each resistor outline, with the reference just past the end pad.
  - The capacitors, LM1881, 74HCT125 and fuse have their value beside or inside the part.
  - Every label was checked against the pads (at least 0.15 mm clear of each solder-mask opening), the holes, the other silkscreen and the board edge.
- **Only the silkscreen changed.** The copper, solder mask, paste, outline and drill files are identical to v5 apart from timestamps, so every v5 electrical and connectivity check still applies.

## What changed in v5
- **J4 is now a PJ-307, the common 5-pin through-hole 3.5 mm stereo jack** sold cheaply on AliExpress. It replaces the CUI SJ1-3533NG.
  - It's 12 mm wide, so it sits on the right edge with the plug opening facing right.
  - Its front face sits 0.6 mm inside the edge, so the nose overhangs and any plug's molded body clears the board.
- **Wiring (XKB pin numbers: 1 sleeve, 2 tip, 3 ring, 4 tip switch, 5 ring switch):**
  - Sleeve (1) → ground (SCART 4)
  - Tip (2) and tip switch (4) → left (SCART 6)
  - Ring (3) and ring switch (5) → right (SCART 2)
  - Each switch pin is tied to its own contact. Audio therefore works with or without a plug, and on clones whose spring and switch pins are swapped. Nothing depends on the jack's internal switches.
- **Footprint verified against 28 published PJ-307 footprints.** These include LCSC/EasyEDA library data for the XKB PJ-307N5 (LCSC C692542) and PJ307C, plus 26 independent KiCad footprints (BOOMELE PJ-307C based, QingPu WQP-PJ3070 based, Tayda, and others). All share the same pin and peg pattern:
  - Every reference pin lands within 0.01 mm of a slot center, and every peg within 0.10 mm of a peg-hole center.
  - Holes are deliberately generous. A 1.2 × 0.5 mm blade pin still clears every slot after allowing for plating tolerance.
  - The sleeve slot covers both reported sleeve-pin positions (5.0 and 5.3 mm from the pin row).
  - A 3-pin "PJ-307-3" (no switches) also fits.
- **Tip side.** Tip is the pin of the 4-pin row nearest JP3; ring is the one nearest the bottom edge.
  - This follows LCSC's XKB PJ-307N5 data, and 15 of the 17 references that label tip/ring agree. Two are mirrored.
  - If your particular jack turns out mirrored, left and right swap. That's harmless: just swap your speakers.

## Video without the audio jack
J4 and JP3 are optional. Video, sync and power don't pass through them. This was tested on copies of the finished board:
1. **J4 and JP3 deleted, copper included:** all 18 video, sync, power and ground nets stay fully connected. The only open items are the AUD_L/AUD_R stubs.
2. **The whole audio branch deleted** (J4, JP3 and every audio track and via): zero unconnected items.

Both cases pass KiCad's connectivity check and an independent check run on the exported Gerbers.

With J4 not fitted, SCART pins 6 and 2 just end at empty pads. Nothing is loaded or shorted.

## Netlist
Taken from the board file. Every pad was also checked against a separately written netlist, and the copper was checked for opens and shorts directly on the Gerbers.

| Net | Pads | What it is |
|---|---|---|
| VIDEO_IN | J3-20, R1-1, R2-1 | SCART 20 sync source into the 75 Ω termination and 620 Ω filter |
| VID_FILT | R2-2, C1-1, C2-1 | 620 Ω / 510 pF chroma filter node |
| LM_IN | C2-2, U1-2 | 100 nF coupling into the LM1881 video input |
| RSET | U1-6, R3-1, C3-1 | 680 kΩ and 100 nF to ground |
| CSYNC_RAW | U1-1, U2-2, JP1-1 | LM1881 csync out → 74HCT125 1A |
| VSYNC_RAW | U1-3, U2-5, JP2-1 | LM1881 vsync out → 74HCT125 2A |
| CSYNC_BUF | U2-3, JP1-2, R6-1 | 1Y → 47 Ω. JP1 bridges RAW to BUF when U2 is left out. |
| VSYNC_BUF | U2-6, JP2-2, R7-1 | 2Y → 47 Ω. JP2 bridges RAW to BUF when U2 is left out. |
| HSYNC | R6-2, J1-13 | To the 1960's H sync input (carries csync) |
| VSYNC | R7-2, J1-14 | To the 1960's V sync input |
| RED, GREEN, BLUE | J3-15 → J1-1, J3-11 → J1-2, J3-7 → J1-3 | Straight through |
| AUD_L | J3-6, J4-2, J4-4, JP3-1 | Left audio → jack tip and tip switch |
| AUD_R | J3-2, J4-3, J4-5, JP3-2 | Right audio → jack ring and ring switch |
| VBUS | J2-A9, J2-B9, F1-1 | USB-C VBUS into the PTC fuse |
| +5V | F1-2, U1-8, U2-14, C4-1, C5-1, C6-1 | Board supply |
| CC1, CC2 | J2-A5 → R4-1, J2-B5 → R5-1 | 5.1 kΩ pull-downs to ground |
| GND | J3-4/5/9/13/14/17/18/21, J1-5/6/7/8/10 and shell, J2-A12/B12/shield, J4-1, R1-2, R3-2, R4-2, R5-2, C1-2, C3-2, C4-2, C5-2, C6-2, U1-4, U2-1/4/7/9/10/12/13 | Pour on both layers. U2's enable pins and unused gate inputs are tied low. |

Unconnected on purpose: SCART 1, 3, 8, 10, 12, 16, 19 and its mounting pegs; U1-5 (burst) and U1-7 (odd/even); U2-8 and U2-11 (unused outputs); VGA 4, 9, 11, 12, 15.

## Electrical review
| Node | Design | Check |
|---|---|---|
| SCART 20 → LM1881 | 75 Ω termination, 620 Ω + 510 pF filter, 100 nF coupling | TI's recommended chroma filter (500 kHz corner). 1 Vp-p terminated video is inside the LM1881's 0.5–2 Vp-p input range. |
| LM1881 | 680 kΩ + 100 nF on pin 6, 100 nF decoupling | TI's reference values. Its "default vertical" mode exists specifically for non-standard 240p game/computer video. |
| Sync out | LM1881 → (74HCT125) → 47 Ω → VGA 13/14 | LM1881 high ≥ 2.4 V at 1.6 mA, so it's TTL-valid even without U2. The 1960 accepts TTL sync of either polarity. |
| RGB | SCART 15/11/7 → VGA 1/2/3 directly | 0.7 Vp-p into the 1960's 75 Ω, which is what its manual specifies. No extra termination on the board, so nothing is double-terminated. |
| Grounds | SCART 4, 5, 9, 13, 14, 17, 18, 21 and VGA 5–8, 10 → GND pour | Unused SCART pins (1, 3, 8, 10, 12, 16, 19) are isolated. 16 (blanking) only tells a TV to switch to RGB, and the 1960 is always RGB. |
| Audio | SCART 6 → tip + tip switch, SCART 2 → ring + ring switch, SCART 4 → sleeve | Straight line-level pass-through, separate from the sync and RGB paths. Optional: video is verified to work without J4/JP3. |
| VGA ID pins | 4, 9, 11, 12, 15 unconnected | The 1960's cable ties its own ID pins. Nothing is driven onto pin 9. |
| Power | USB-C, 5.1 kΩ CC pull-downs, F1, 10 µF | No USB-PD/QC negotiation, so a charger can only give 5 V. Total draw is well under F1's 100 mA hold current. |

## Cable requirements (important)
- **Sync sources on pin 20 that work:**
  - Composite video (CVBS)
  - Luma (sync on luma)
  - 75 Ω-level csync, the usual csync cable with a 330–470 Ω resistor. That gives about 0.7–0.9 Vp-p, inside the LM1881's 0.5–2 Vp-p range.
- **Do not use a "TTL csync" cable.** R1 terminates pin 20 at 75 Ω, so an unbuffered 5 V sync output would be heavily loaded. It would also exceed the LM1881's 3 Vp-p maximum input at 5 V.
- **PAL SNES warning.** A PAL SNES has 12 V on the multi-out pin that csync cables use. A csync cable on a PAL SNES would put 12 V on pin 20 and burn R1. Standard composite cables are fine.

## SCART footprint (J3): pin orientation and spacing verified
The pin field was compared against three independent right-angle female SCART footprints from published KiCad projects:
- Kycon K-SCARTX-022, with a "Board Edge" marker
- Tinkerplunk SCART-F-RA, used on a working EuroSCART↔JP21 converter that maps different pins on each side, so a mirrored footprint would break it
- hkzlab SCART_SyncSplitter

All four agree:
- 3.81 mm pitch, 5.08 mm row spacing, 38.10 mm / 34.29 mm row spans
- The even row (2–20) is nearest the opening
- With the opening facing up, viewed from the component side, pin 1 is at the left end of the back row

That is exactly how J3 is laid out. What varies between socket models is the pegs and how far the pins sit from the board edge. J3 uses the pegs and edge offset from the rgbmux14_B_90deg board (2.7 mm pegs 39.2 mm apart).

## Before ordering: 1:1 fit check
Print the board top view at 100% scale and press your actual parts onto it:
- The SCART socket's pegs
- The HD15
- The PJ-307: its 5 pins should drop into the slots and its 5 plastic pegs into the 1.5 mm holes

## Bring-up procedure
1. Assemble the board following [ASSEMBLY.md](ASSEMBLY.md): SMD parts first (U1, J2, F1), then the through-hole parts, then the connectors. J4 and JP3 can be left off. Video doesn't need them.
2. Choose how to run the sync: fit U2 and leave JP1/JP2 open, or leave U2 off and bridge both JP1 and JP2.
3. Before applying power, check 5 V to GND with a meter. It must not read as a dead short.
4. Power from USB only, with nothing else connected. Expect 4.75–5.25 V across C6 and a draw in the tens of mA at most. Anything near 100 mA means a fault, and F1 trips at about 250 mA.
5. Connect the console (no monitor yet) and scope R6's and R7's right-hand pads:
   - R6: csync at about 15.7 kHz
   - R7: low pulses about 230 µs wide at 50/60 Hz
6. Set the 1960's Mono/Color switch to color, then connect it. Center with Horiz. Phase and set the height with Vert. Size; 240p comes up tall on the 1960 (see [Setting up the 1960](ASSEMBLY.md#setting-up-the-1960)).
7. Plug powered speakers or an amp into J4. If left and right come out swapped (a mirrored clone), swap the speakers; nothing is wrong electrically. For a mono console with sound on only one side, bridge JP3.

## Only confirmable on real hardware
This design has not been built and tested yet.
- **Composite sync on the H pin.** The 1960's service manual specifies separate H/V sync, and its schematic takes vertical sync only from pin 14, so this board drives pin 14 separately. Pin 13 carries csync into the 1960's TDA2595, a sync chip designed for composite sync. If the top few lines bend, that's the vertical-interval serrations; adjust H hold/phase.
- **RGB black level.** The 1960's schematic shows its RGB inputs AC-coupled into an LM1203 preamp that clamps the black level every line, so AC-coupled console cables should be fine.
- **Picture height and sync polarity at 15 kHz.** The 1960's 15 kHz preset is calibrated for CGA's 200 lines and was set up with positive sync. This board outputs negative sync, which the manual allows. Expect to turn Vert. Size down; [Setting up the 1960](ASSEMBLY.md#setting-up-the-1960) has the details and a socket-only polarity fix.
- **Fit of your specific SCART socket, HD15 and PJ-307** (see the 1:1 check above).
- **LM1881 supply.** USB can sit at 4.75 V, just under the LM1881's 5 V rated minimum. It works at USB voltages in practice, but use a decent charger and cable. A suspect LM1881M is the first thing to swap if there's no sync at all.

## Earlier revisions
- **v4:** added stereo audio out and **JP3 MONO**, an open solder bridge between left and right. Bridge it only for a mono console that drives one channel, so both sides play. Never bridge it with a stereo source, because that shorts the two outputs together. The right-hand M3 hole moved up to (155.5, 124).
- **v3 (design review):** added F1, a 100 mA PTC resettable fuse on USB VBUS, so a solder bridge or wrong part between 5 V and GND trips at about 250 mA instead of letting a 2–3 A charger cook a trace. SCART pin holes became 1.3 mm (from 1.2 mm), matching Kycon's recommended Ø1.3 and all three reference footprints. Silkscreen and solder mask were brought up to fab minimums.
