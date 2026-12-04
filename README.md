# Proxmark3 RDV4.01 + SIM/SAM Reader Case

A 3D-printed PETG case that holds a **bare Proxmark3 RDV4.01 board** (factory shell removed) and the **RRG SIM/SAM extension** (the smart-card reader) side by side, connected and ready to use.

![Exploded view: case body, top plate and antenna cover](images/exploded.png)

- The **card reader's slot stays open**, so cards push straight in.
- The **antenna sits under a slide-off cover.** With the cover off, a card lies flat on the antenna, centred and held between two guide rails and a stop, so it lands in the same place every time.
- The **button** is reachable through the top plate, and the **USB port** is open on the side.
- The reader's **flat strip is routed inside** to the Proxmark's SIM slot, with a channel in the floor for the spare length.
- **Two sliding lids** lock with hook clips: a top plate over the electronics and the reader, and a cover over the antenna.

Outside size: **108.9 × 94.5 × 14.4 mm**.

## Check your hardware first

This case was designed and test-fitted around **one specific combination**. It is a close fit: the clearances are 0.25–1.3 mm. A different board, antenna or reader will probably not fit.

| Part | Exactly what this case fits |
|---|---|
| **Proxmark** | **Proxmark3 RDV4.01** by RRG (Rfid Research Group), **bare board**: the factory shell is removed and the board is screwed directly to the case through its mounting holes (Ø3.65 mm) |
| **Antenna** | **Iceman Collection × Proxgrind "Dual Pocket ANT V6.2"** (HF 2.3 µH), an aftermarket antenna, measured at **50.60 mm wide**. **The stock RDV4.01 antenna has not been tested in this case** |
| **Card reader** | **RRG SIM/SAM extension**, the one bundled with the RDV4.01. Measured: clear card clip 57.97 × 28.53 × 6.90 mm; strip 10.02 mm wide; 123.64 mm from the clip's edge to the end of the SIM tip |

**Will not fit without changes:**
- the Proxmark3 RDV4.01 **in its factory shell**
- older RDV4.0 boards, the Proxmark3 Easy, RDV2, or third-party and clone boards
- the stock antenna (untested)
- the **BlueShark** Bluetooth/battery add-on, which has no space in this case

The card rests on the antenna, so its height matters. Its position matters too: the guide rails and the stop foot place a standard card centred across the antenna, with its far edge flush with the antenna's far edge. The case assumes the antenna's top is **3.7 mm above the board**. If a card doesn't lie flat on yours, check this first. The STEP files are included so you can adjust the case to your hardware.

## Parts

| File | Part | Print orientation |
|---|---|---|
| `stl/Case_body.stl` | Case body, with breakaway supports built in (see *Printing*) | Flat on its back, with the nut pockets on the plate |
| `stl/Top_plate.stl` | Top plate: covers the electronics and the reader; has the button hole (shortened in v3) | Upside down, top face on the plate |
| `stl/Cover.stl` | Antenna cover (wider and longer in v3, with channels over the rails and the stop) | Upside down, top face on the plate |
| `step/*.step` | The same three parts as exact solids, for editing in any CAD program | |

The STL files are in assembly position: turn the two lids over before printing.

## Hardware

- **2 × M3 × 8 mm screws**, button or pan head
- **2 × M3 hex nuts** (5.5 mm across the flats, 2.4 mm thick)

The board's third mounting hole sits on a locating pin, so it needs no screw.

## Printing

Printed on a Bambu Lab P1S, 0.4 mm nozzle, **Bambu PETG Basic**. **Leave slicer supports off:** the case has its own breakaway supports built in.

| Setting | Value | Why |
|---|---|---|
| Layer height | 0.20 mm | |
| Nozzle / bed | 250 °C / 70 °C | Bambu's PETG Basic profile, with the nozzle 5 °C cooler against stringing |
| Wall loops | 4 | Most walls are 1.2–2.5 mm, so they print solid |
| Wall generator | **Arachne** | The clip catch walls are 0.7 mm, thinner than two lines; the classic generator can drop them |
| Bottom shell layers | 5 | |
| Infill | Gyroid, 15 % | |
| Avoid crossing walls | On | Fewer strings inside the pockets |
| Plate | Textured PEI | |

The case alone takes about 1 h 10 min (38 g); all three parts on one plate take about 1 h 45 min (65 g).

**Built-in supports.** The card slot and the USB opening have flat ceilings that print over air, and without help they string. The case body includes thin **breakaway ribs** (0.6 mm, about one line) that stand on each opening's floor and stop one layer (0.2 mm) under the ceiling, so the ceiling prints as short bridges:
- **8 ribs in the card slot** (left wall), about 6.9 mm apart.
- **2 ribs in the USB opening** (right wall).

**After printing, remove them** before assembly. Push each rib sideways with a small screwdriver or flush cutters: it snaps at the floor. Trim any nub left on the floor with a knife, so the card and the USB plug slide in freely.

**Dry your PETG first.** Damp filament is the main cause of stringing. The nut-pocket ceilings print as short bridges (5.8 mm), which PETG handles cleanly.

## Assembly

1. **Snap out the support ribs** in the card slot and the USB opening (see *Printing*).
2. **Remove the factory shell** from the Proxmark3 RDV4.01, leaving the bare board with the antenna on it.
3. **Nuts:** press an M3 nut into each hex pocket on the back of the case.
4. **Board:** set the board on its posts, with the third hole over the locating pin and the USB port toward the side opening. Drive the two M3 × 8 screws down through the board into the nuts. Snug them; don't overtighten.
5. **Card reader:** drop the clear clip into its pocket at the bottom end and slide it under the roof, so its card slot lines up with the opening in the side wall.
6. **Strip:**
   - Run the reader's strip through the gap in the wall between the reader and the board.
   - Fold the spare length into the channel in the floor under the board.
   - Plug the SIM tip into the Proxmark's SIM slot.
7. **Lids:** slide the **top plate** in along the side grooves from the bottom end, and the **antenna cover** in from the top end. Each clicks home over a hook.

**Opening a lid:** lift its end slightly with a fingernail at the small notch beside the clip, then slide it out. The clips have square faces, so a lid can't be pulled out without lifting it. That keeps it shut in a bag.

## Version history

Versions 2, 2.2, 2.3, 2.4 and 3 were printed and fitted to the hardware above; v2.5 adds only the support ribs. Each fault a print showed was fixed in the next version.

- **v3** (current): repeatable card access.
  - The card now lies on the antenna, centred across it, with its far edge flush with the antenna's far edge.
  - The right wall moved out 14.9 mm. Two guide rails (0.5 mm clearance to the card on each side) and one stop foot hold the card in place.
  - The top plate is shorter (36.4 mm long) and the antenna cover is wider and longer, with channels over the rails and the stop foot. The cover is only 1.2 mm thick over the stop foot.
  - The new edges are rounded (r1.5 on the extension, r0.3 on the rail tops), and the far-end bottom edge has no seam between the old and new parts.
  - Printed and fitted: the card sits well and both lids slide, lock and release.
  - Not measured: the RF read performance at this card height and position.
- **v2.5**: breakaway support ribs built into the card slot and the USB opening, whose ceilings strung on the v2.4 print.
- **v2.4:**
  - The card slot's lower edge is 1.5 mm lower, so cards enter cleanly.
  - The floor is 1 mm thicker, so the M3 nuts now sit in hex pockets in the back.
  - The screws now go in from the top. The countersunk screws from the back are gone.
- **v2.3:** the case and cover are 1 mm longer at the antenna end. The antenna was touching the end wall and wouldn't lie flat.
- **v2.2:**
  - hook clips that lock both lids
  - a closed antenna end
  - a bigger USB opening, for the plug's overmould
  - a wider strip route
  - all exposed edges rounded
- **v2.1:**
  - a groove under the top plate to clear the button
  - the roof over the card reader trimmed so it slides in
  - the cross piece over the strip removed
  - the divider wall cut back
- **v2:** the first printed version.

## Design notes

- **Clearances:**
  - The card has 0.5 mm of clearance to each guide rail.
  - The lids slide in a groove with 0.25 mm of clearance on each side and 0.2 mm above and below.
  - There is 1.3 mm of room past the antenna's end.
  - A standard ID-1 card (85.6 mm) fits between the guide rails with 0.5 mm to spare each side.
- **Clips:** the lids release with a lift of about 0.8 mm at the end. The estimated release force is 2–3 N.
- **Modelled** in Plasticity. Every fit was checked on the meshes before printing: the lids sliding and locking, the screw paths, and the reader going in.

## Not affiliated

Proxmark3 RDV4 and the SIM/SAM extension are products of RRG (Rfid Research Group). The Dual Pocket antenna is from Iceman Collection × Proxgrind. This is an independent, unofficial case design.
