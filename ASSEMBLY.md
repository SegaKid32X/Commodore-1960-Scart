# Assembly guide (v5.1)

![Assembly drawing, top view](images/scart1960_v5.1_assembly.png)

All parts go on the top side, the side with the white part labels. Each part's value is printed on the board next to it. Red marks in the drawing show pin 1 and polarity. Blue parts are optional or depend on your build choices. The full parts list is in [BOM.csv](BOM.csv).

## Before you start
- **Fit check before ordering.** Print the board at 100% and press your SCART socket, HD15 and PJ-307 onto it (see the README).
- **Tools:**
  - Soldering iron with a fine tip (for U1 and the USB-C connector)
  - Flux and solder wick
  - Multimeter
  - Scope or logic probe for the sync check (optional but very useful)

## Decide your build options first
- **Sync buffer U2 (74HCT125). Choose one:**
  - Fit U2 (a DIP-14 socket is recommended) and leave JP1 and JP2 open, **or**
  - Leave U2 out and bridge **both** JP1 and JP2 with solder.
  - Never do both. With U2 fitted and JP1/JP2 bridged, the buffer's outputs fight the LM1881's outputs and you lose sync.
  - It must be a 74**HCT**125, not a 74HC125. The LM1881's high level is only guaranteed to reach 2.4 V, which an HC part may not read as high.
- **Audio (optional).** Fit J4 (PJ-307) for stereo out. Skip it if you don't need audio; video doesn't depend on it.
- **JP3 MONO.** Leave it open unless your console puts mono sound on only one channel. Never bridge it with a stereo source, because that shorts the two outputs together.

## Soldering order
Low parts first, connectors last.

1. **U1 LM1881M (SOIC-8).** Pin 1 (the dot or bevelled edge on the chip) goes to the top-left corner, next to the small triangle on the silkscreen. Tack one corner pin, check that all 8 pins sit on their pads, then solder the rest. Clear any bridges with wick.
2. **J2 USB-C (GCT USB4125).** Solder the 6 small pads first and check them for bridges. Then solder the 4 shell legs through the board; they take the plugging force, so use plenty of heat and solder.
3. **F1 PTC fuse (1206).** No polarity.
4. **Solder bridges.** Bridge JP1 and JP2 only if U2 is left out. Bridge JP3 only for a mono console.
5. **Resistors.** No polarity. Check each one with a meter if you're unsure of the color bands.

   | Ref | Value | 4-band (5%) | 5-band (1%) |
   |---|---|---|---|
   | R1 | 75 Ω | violet green black gold | violet green black gold brown |
   | R2 | 620 Ω | blue red brown gold | blue red black black brown |
   | R3 | 680 kΩ | blue grey yellow gold | blue grey black orange brown |
   | R4, R5 | 5.1 kΩ | green brown red gold | green brown black brown brown |
   | R6, R7 | 47 Ω | yellow violet black gold | yellow violet black gold brown |

6. **Ceramic capacitors.** No polarity.
   - C1: 510 pF, usually marked "511"
   - C2, C3, C4, C5: 100 nF, usually marked "104"
7. **U2 74HCT125 (optional).** Solder the DIP-14 socket with its notch toward the top (toward the SCART socket). Then insert the chip the same way: notch up, pin 1 at the square pad on the top-left.
8. **C6 10 µF electrolytic (polarized).** The long (+) lead goes in the square pad on the left, which is marked "+". The stripe on the can (−) faces right.
9. **Connectors:**
   - **J3 SCART:** push the two pegs into the large holes and seat the socket flat at the top edge before soldering. Solder all pins and both pegs.
   - **J1 HD15:** seat it flat at the bottom edge. Solder all pins and both mounting legs.
   - **J4 PJ-307 (optional):** its 5 plastic pegs go into the 5 round holes, with the plug opening over the right edge. Solder all 5 pins.

## Checks before applying power
- Look over U1 and J2 closely for solder bridges.
- With a meter, check 5 V to GND across C6's pads and USB VBUS to GND. Neither may read as a dead short.
- **If U2 is left out:** check continuity across both JP1 and JP2.
- **If U2 is fitted:** check that JP1 and JP2 are open.
- JP3 must be open unless you're building for a mono console.

## First power-up
Follow the bring-up procedure in the [README](README.md#bring-up-procedure). In short:
1. **Power from USB only.** C6 should read 4.75–5.25 V, and the board should draw no more than tens of mA.
2. **Check sync before connecting the monitor.** Connect the console, then probe R6's and R7's right-hand pads. R6 should show csync at about 15.7 kHz. R7 should show low pulses about 230 µs wide at 50/60 Hz.
3. **Connect the 1960** with its Mono/Color switch set to color. Adjust H phase and width as needed.

## Troubleshooting
| Symptom | Check |
|---|---|
| No picture lock at all | The JP1/JP2 vs U2 choice. U1 orientation. The cable must carry composite, luma or 75 Ω csync on SCART pin 20, not TTL csync. |
| Picture rolls vertically | V sync path: U1 pin 3 → U2 or JP2 → R7 → VGA pin 14 |
| Top few lines bent | Normal with composite sync on the H pin. Adjust H hold/phase. |
| Colors missing or wrong | The SCART cable's RGB wiring, and the 1960's Mono/Color switch |
| Left and right swapped | Your PJ-307 clone is mirrored. Harmless: swap the speakers. |
| Sound on one side only | A mono console: bridge JP3 |
