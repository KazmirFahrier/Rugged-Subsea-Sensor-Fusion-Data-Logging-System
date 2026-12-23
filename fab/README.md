# subsea-logger fabrication and assembly data

Data issue 5, generated on 2026-12-22 with KiCad 10.0.6 from `subsea-logger.kicad_pcb` and `subsea-logger.kicad_sch` in this repository.

The board is ready to fabricate, not yet built or tested.

## Ordering

**Bare boards.** Upload [`subsea-logger-fabrication.zip`](subsea-logger-fabrication.zip) as it is. It holds the Gerber and drill files, the netlist, and the fabrication notes as text and as a drawing.

On the order form, choose:

| Option | Value |
|---|---|
| Layers | 4 |
| Size | 100 mm x 55 mm |
| Thickness | 1.6 mm |
| Material | FR-4, Tg 150 C or higher |
| Copper | 35 um (1 oz) outer, 15 um (0.5 oz) inner |
| Smallest track and gap | 0.20 mm, 0.15 mm |
| Smallest hole | 0.3 mm |
| Via process | Tented on both sides. 4 holes under U5 and 4 of the 8 under U1 are open on the top, tented on the bottom and not filled |
| Surface finish | ENIG |
| Solder mask, legend | green, white |
| Impedance control | No |
| Electrical test | 100 % |

If the form has a remark field, write "See subsea-logger-fab-notes.txt in the archive".

**Assembly.** Send [`subsea-logger-assembly.zip`](subsea-logger-assembly.zip) as well. It holds the BOM, the placement files, the paste layers, the assembly drawing and the assembly notes. Ask for the board to be washed after soldering: section 7 of the assembly notes says why.

## Contents

`fabrication/` holds the 18 files of the fabrication archive. `assembly/` holds 5 of the 8 files of the assembly archive; the other three, the two paste files and the board outline, are the same files as in `fabrication/`.

| Path | Content |
|---|---|
| `fabrication/subsea-logger-*_Cu.*` | The four copper layers. `.gtl` is the top, `.g1` layer 2, `.g2` layer 3, `.gbl` the bottom |
| `fabrication/subsea-logger-*_Mask.*`, `subsea-logger-*_Silkscreen.*`, `subsea-logger-*_Paste.*` | Solder mask openings, legend and paste, top and bottom |
| `fabrication/subsea-logger-Edge_Cuts.gm1` | Board outline |
| `fabrication/subsea-logger-PTH.drl`, `subsea-logger-NPTH.drl` | Plated and non-plated holes |
| `fabrication/subsea-logger-drill-report.txt` | Hole counts by size |
| `fabrication/subsea-logger.d356` | IPC-D-356 netlist for the electrical test |
| `fabrication/subsea-logger-job.gbrjob` | Gerber job file: layer list and stackup |
| `fabrication/subsea-logger-fab-notes.txt` | **Fabrication notes**: requirements, stackup, holes, answers to the usual questions |
| `fabrication/subsea-logger-fab-drawing.pdf` | The notes and the drill maps as a drawing |
| `assembly/subsea-logger-bom.csv` | Bill of materials: 52 lines, 134 parts, each with a manufacturer part number |
| `assembly/subsea-logger-top-pos.csv`, `subsea-logger-bottom-pos.csv` | Component placement |
| `assembly/subsea-logger-assembly-notes.txt` | Assembly notes |
| `assembly/subsea-logger-assembly-drawing.pdf` | Reference designators and the notes |

The Gerber files are RS-274X in mm. Their attributes are written as comments, so the files hold no X2 commands. Gerber, drill and placement files share one origin, the bottom left corner of the board.

## How the data was checked

**1. Design rules.** KiCad 10.0.6 with the zones refilled: 0 errors, 0 unconnected items, 20 warnings (listed in the main README), 0 differences between board and schematic. A second refill leaves the board file unchanged.

**2. The Gerber files carry the netlist.** The nets were rebuilt from the four copper Gerber files and the plated drill file alone, with a Gerber reader that is independent of KiCad, and compared with the IPC-D-356 netlist: 707 test points on 100 nets.

- Split nets: none.
- Joined nets: GND and GNDA, at NT1. No others. The schematic intends one joint, GND to GNDA at NT1.
- Plated holes without copper on every layer: none.
- Copper that belongs to no net: none.

**3. Checks a fabricator runs on incoming data**, made on the Gerber and drill files at 0.01 mm per pixel.

| Check | Result |
|---|---|
| Gap between different nets | none under 0.13 mm |
| Copper width | none under 0.16 mm |
| Annular ring | none under 0.08 mm; under 0.13 mm only the four 0.30 mm vias in the pad of U5, drawn with 0.10 mm |
| Hole wall to copper of another net | 0.295 mm or more |
| Non-plated hole to copper | 0.59 mm (figure of KiCad's rule checker) |
| Hole to hole, wall to wall | 0.45 mm or more |
| Copper to board edge | none under 0.45 mm |
| Solder mask | no opening exposes two nets; narrowest web 0.14 mm |
| Legend | none on a mask opening, none outside the board |
| Paste | none off copper, none outside the mask openings |

**4. Plot variants.** Plotted without aperture macros and compared as images: the same image on all 11 layers. Plotted with X2 attributes and compared line for line: the same drawing commands in all 11 files.

## Against a published capability table

The limits are those JLCPCB publishes for multilayer boards with 1 oz outer copper ([capabilities page](https://jlcpcb.com/capabilities/pcb-capabilities), read from the page itself on 2026-12-22). The figures of this board come from KiCad's rule checker and from the Gerber files.

| Feature | Published limit | This board |
|---|---|---|
| Track, 1 oz | 0.09 mm | 0.20 mm |
| Gap, 1 oz | 0.09 mm | 0.15 mm |
| Via hole | 0.15 mm or more | 0.30 mm |
| Via pad | 0.1 mm larger than the hole or more | 0.2 mm or more |
| Via hole to hole | 0.2 mm | 0.45 mm |
| Pad hole to hole | 0.45 mm | 1.00 mm |
| Hole wall to copper of another net | 0.2 mm, component holes 0.28 mm | vias 0.30 mm, component holes 0.40 mm |
| Non-plated hole to copper | 0.2 mm | 0.59 mm |
| Smallest non-plated hole | 0.5 mm | 3.2 mm |
| Copper to routed edge | 0.2 mm, 0.4 mm to a V-cut | 0.50 mm |
| Pad to track | 0.1 mm | 0.15 mm |
| SMD pad to pad | 0.15 mm | 0.15 mm (U7) |
| Smallest SMD pad | 0.25 mm x 0.25 mm | 0.25 mm x 0.875 mm (U5) |
| Tracks of one net side by side | 0.25 mm | None closer, GND and GNDA included |
| Hole of a component pad to copper, inner layers | 0.30 mm | 0.40 mm |
| Annular ring of component holes | 0.15 mm, 0.2 mm recommended | 0.35 mm; the 8 holes in the pad of U1, which the drill file lists as component holes, 0.15 mm on layer 3 |
| Solder mask opening to neighbouring track | 0.09 mm | 0.15 mm to tracks of other nets. **0.03 to 0.08 mm to a track of the pad's own net at five pads** (U5.14, U1.6, U5.25, R18.1, R47.1) |
| Mask web | 0.10 mm | 0.15 mm (U7) |
| Legend | lines 0.15 mm, text 1.0 mm high | text 0.15 mm lines, 1.0 mm high; **part outlines 0.12 mm lines** |
| Legend to pad | 0.15 mm | 0.17 mm, measured on the Gerber files at 0.008 mm per pixel. KiCad does not compare the graphics of a footprint with its own pads |

Two things are finer than the table. The part outlines on the legend are 0.12 mm lines, as in the KiCad library. The fabrication notes let the fabricator widen them, and it affects the print only, not the function. At five pads on layer 1, a track of the pad's own net passes 0.03 to 0.08 mm from the solder mask opening. If a track is exposed there, nothing is shorted, because pad and track are the same net. The openings equal the pads, except at the three fiducials (1.0 mm copper, 2.0 mm opening) and at the exposed pad of U1 (opening 2.6 mm x 3.1 mm, smaller than the copper). Four things are exactly on a limit, with no margin: the pads of U7, a 0.65 mm pitch package, are 0.15 mm apart; the pads of U5 are 0.25 mm wide; the ring of the 8 holes in the pad of U1 is 0.15 mm; and the legend text is 1.0 mm high with 0.15 mm lines. The next smallest margins are about 0.02 mm (legend to pad) and 0.05 mm (mask web, pad to track, ring of the four vias under U5).
