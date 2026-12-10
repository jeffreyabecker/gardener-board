# Shared libraries

One set of libraries for every board in this folder, so a part pulled in once is the same part
everywhere. Each board's `fp-lib-table` and `sym-lib-table` reach them as `${KIPRJMOD}/../libs/…`,
which resolves from any board folder; nothing is vendored twice.

## Espressif

Two files, taken from [espressif/kicad-libraries](https://github.com/espressif/kicad-libraries) at
commit `d5b68fd9269c639b3a60681e00b91df33b4db4a3`:

- `Espressif.kicad_sym` — the `ESP32-C3-MINI-1` symbol, extracted from `symbols/Espressif.kicad_sym`.
- `Espressif.pretty/ESP32-C3-MINI-1.kicad_mod` — the footprint, unchanged except for the 3D model
  path, which now points at `${KIPRJMOD}/../libs/Espressif.3dshapes/ESP32-C3-MINI-1.STEP`.

Licensed CC BY-SA 4.0, the same terms as KiCad's own libraries: designs made with them are not
derivative works, by the waiver in the license. The notice is at
[the repository's LICENSE.md](https://github.com/espressif/kicad-libraries/blob/main/LICENSE.md).

The STEP model is not vendored — it is 7.5 MB. Drop `ESP32-C3-MINI-1.STEP` into
`Espressif.3dshapes/` to see the module in the 3D viewer.

## EasyEDA

`EasyEDA.kicad_sym` and `EasyEDA.pretty` are converted from the EasyEDA library data with
[easyeda2kicad](https://github.com/uPesy/easyeda2kicad) 1.0.1 in one call over the parts below, then
upgraded with `kicad-cli fp upgrade`:

| LCSC | Part | Symbol | Footprint | Board |
| --- | --- | --- | --- | --- |
| C22388669 | WF100E1BGS6DA0.2N4.7AT, air-pressure sensor | `WF100E1BGS6DA0.2N4.7AT` | `SOP-6_L7.0-W7.0-P2.54-LS10.3-TL-CW` | headless |
| C393939 | TYPE-C16PIN, Type-C socket | `TYPE-C16PIN` | `USB-C-SMD_TYPE-C16PIN` | both |
| C146125 | XH-2P, pump and valve headers | — | `CONN-SMD_2P-P2.54_XH2.54-2AB` | headless |
| C2829293 | XH-3PLTPZ, the 1×3 power header | — | `CONN-SMD_3P-P2.50_DEALON_XH-3PS` | both |
| C5203674 | 1.0T-6P, the 1×6 data and status header | — | `CONN-SMD_6P-P1.001.0T-6P` | superseded by C2974722 |
| C2974722 | 1.0T-4PLTPZ, the 1×4 data header | — | `CONN-SMD_4P-P1.00-V-M_AFC10-S04PCC-00` | all three |
| C145959 | 1.0T-2PVertical welding, SH data header | — | `CONN-SMD_SMD-1X2PW-1MM-4X5.35` | superseded |
| C191023 | 1N5819WS, Schottky diode | — | `SOD-323_L1.8-W1.3-LS2.5-RD` | simple power |
| C64658 | PH-2PVertical welding, the 1S pack header | — | `CONN-SMD_PH2.0-1X2PW` | power battery |
| C64659 | PH-6PVertical welding, the power and USB inlet | — | `CONN-SMD_6P-P2.0-L14.0-W5.4` | headless_integrated |
| C601965 | 321008MG0CBK00A03, 2.54 mm 1×8 header | — | `CONN-SMD_8P-P2.54_321008MG0CBK00A03` | headless |
| C429962 | 321010SG0ABK00A01, 2.54 mm 2×5 IDC header, through-hole | — | `IDC-TH_10P-P2.54-V-R2-C5-S2.54` | headless and power battery |
| C2316 | XH-3A, 2.5 mm 1×3 header, through-hole | — | `CONN-TH_XH-3A` | — |
| C7433427 | HCZZ0032-6, 1 mm 1×6 SH header, right angle | — | `CONN-SMD_6P-P1.00` | — |
| C46550232 | IP5356M_LBZ_CB, power-bank SoC | `IP5356M_LBZ_CB` | `QFN-40_L6.0-W6.0-P0.50-TL-EP4.5` | power battery |
| C41348272 | SY8088A, buck | `SY8088A` | `SOT-23-5_L2.9-W1.6-P0.95-LS2.8-BL` | power battery |
| C135262 | SMNR4020-2.2UH, the buck's inductor | — | `IND-SMD_L4.0-W4.0_LQH44PN2R2MP0L` | power battery |
| C1121889 | TS-1102US-B-F, right-angle tact switch | — | `SW-SMD_TS-1102US-B-F` | superseded by C2885134 |
| C2885134 | TS-1102US-C-I, right-angle tact switch | — | `SW-SMD_TS-1102US-C-I` | headless and power battery |

Two power-battery parts need their own symbols, because no standard KiCad library carries an IP5356M
or a SY8088A, and the sensor and socket need theirs for the same reason. The seven headers are wired
to KiCad's own `Connector_Generic` symbols, the two diodes to `Device:D_Schottky` and the buck's
inductor to `Device:L`, so only their land patterns are vendored, and the anchors those parts carry
stay off the net: pads 3 and 4 on the XH-2 pattern, pads 4 and 5 on the XH-3 pattern, pads 3 and 4
on the SH pattern, pads 3 and 4 on the PH pattern, pads 5 and 6 on the 1.0 mm four-way pattern and
pads 7 and 8 on the 1.0 mm six-way pattern.

The generator's IC symbols arrive with every pin `unspecified` except where it guessed — the
IP5356M's QFN-40 land pattern included, whose 41st pad is the exposed pad and takes the ground net
like any other.

Everything else on the boards takes both its symbol and its land pattern from KiCad's own
libraries: the tact switches (`Switch:SW_Push` and `Button_Switch_SMD:SW_SPST_TS-1088-xR020`), the
MOSFETs (`Transistor_FET:AO3400A` and `Package_TO_SOT_SMD:SOT-23`), the flyback diodes
(`Device:D_Schottky` and `Diode_SMD:D_SOD-323`), and the passives. The AO3400A, the TPUSBLC6-4SC6
and the PH-6P were vendored once and are gone, because the standard libraries carry an equivalent or
the part left the design.

The generator declares every pin `unspecified`, which makes ERC report every connection it makes.
The symbol pins carry their real electrical types instead: `power_in` on the sensor's VDD and GND,
`output` on its SO and `no_connect` on its three NC pins; `passive` on the socket.

The names are the generator's, which spell out the geometry. The sensor's land pattern is 2.54 mm
pitch in a 7 × 7 mm body, which is why no standard KiCad `SO-6` fits it. The diode's is 1.0 × 0.7 mm
pads on a 2.34 mm pitch, the generator's reading of SOD-323; `Diode_SMD:D_SOD-323` is the
alternative if a future build would rather not carry the extra number, and the headless board
already uses it.

Adding a part does not mean regenerating the library. The generator merges into an existing
library rather than replacing it, so a new part comes in by running the converter over that part's
LCSC number alone: it appends the symbol and the footprint and leaves every other file as it
stands, hand-edits included. A new footprint still arrives in the legacy `(module ...)` syntax and
takes `kicad-cli fp upgrade` like the rest. Emptying `EasyEDA.kicad_sym` and `EasyEDA.pretty/` and
running the converter over the full list is the rebuild from scratch, and it is what throws away
the hand-edits above — the real pin electrical types on the sensor and the socket — and puts every
footprint back in legacy syntax; reserve it for a wholesale change such as moving to a new converter
version, not for adding a part.

The footprints are stored in KiCad 10's own format: the generator writes them in the legacy
`(module ...)` syntax, so `kicad-cli fp upgrade` rewrote them once after conversion. Their model
paths point into `EasyEDA.3dshapes/` and `Espressif.3dshapes/`, neither of which is vendored, so the
3D viewer shows nothing for these parts until a model is dropped in there.

## Enclosure

`Enclosure.pretty` holds the two EasyEnclosure board templates, `board-outline-base` and
`board-outline-lid`. They are not parts: each is the board's shape, an outline on `Edge.Cuts` with
1.00 mm of clearance from the enclosure wall and 1.00 mm corner radii, four 2 mm mounting holes in
the corners as unnumbered through-hole pads with a 0.25 mm annular ring and as 3 mm circles on
`Dwgs.User`, and a `Cmts.User` text naming the size and the generator. The base is 46.00 × 96.00 mm
and the lid 41.92 × 91.92 mm.

Both carry `board_only`, `exclude_from_pos_files` and `exclude_from_bom`, so a board takes one for
its outline without the template appearing in the assembly. The generator wrote them in KiCad 7's
format, so `kicad-cli fp upgrade` rewrote them once on the way in, as it did for the EasyEDA
footprints.

## Panelization

`Panelization.pretty` is the one library here that is checked out rather than copied in: a git
submodule of [madworm/Panelization.pretty](https://github.com/madworm/Panelization.pretty), pinned at
commit `3839b22ce1f193f576d41dd2671ccb90c2013311`. A clone therefore needs
`git clone --recurse-submodules`, or `git submodule update --init` afterwards, before KiCad can load
the library.

It holds five mouse-bite footprints — `mouse-bite-1mm-slot`, `-2mm-slot`, `-2.54mm-slot`,
`-3mm-slot` and `-5mm-slot`. Each is a cluster of 0.5 mm non-plated drills straddling its origin,
half circles on the silkscreen marking where the panel's `Edge.Cuts` runs through it, and a
zero-length line on `Eco1.User` at each end of that cut whose width is the number in the name — 1, 2,
2.54, 3 or 5 mm — which is the cut width, and so the pitch an array of them is placed on.

The upstream files are KiCad's legacy `(module …)` format, which KiCad 10 reads and upgrades on load,
and they stay in that form: the submodule is not ours to rewrite, so `kicad-cli fp upgrade` is not
run over it as it is over `EasyEDA.pretty` and `Enclosure.pretty`. The repository carries no licence
file, so the terms the footprints come under are whatever the upstream author has left them as.
