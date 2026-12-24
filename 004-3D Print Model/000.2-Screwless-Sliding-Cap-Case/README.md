# Screwless case with a sliding cap

> **Prototype: do not wear or use it with a battery yet.** Nobody has printed it. See [Known problems](#known-problems).

A CheeseCake case that needs no screws, nuts or hex spacers. A spring tray pushes the board up against the cap and end to end against the body, so the board is meant to sit without play.

![Case from four sides](preview.png)

## Files

| File | Part | Print notes |
|---|---|---|
| `case_body.stl` | Body | 4 walls, 30% infill |
| `spring_tray.stl` | Spring tray that holds the board | 4 walls, 100% infill |
| `switch_slider.stl` | Button over the switch lever | 4 walls, 100% infill, 0.16 mm layers |
| `sliding_cap.stl` | Cap, top face on the bed | 4 walls, 100% infill |
| `cheesecake_screwless_case.3mf` | All four parts, laid out with these settings | |
| `cheesecake_screwless_case.step` | Editable assembly, with board and battery models | Not for printing |

Designed for PETG and a 0.4 mm nozzle, with no supports. It uses about 27 g.

## What fits

- **Boards:** ICM-42688 RareCheese and ICM-45686 SnowCake, by their Gerber and placement files. Other boards haven't been checked.
- **Board thickness:** 1.0 mm only. The cap can't close over a 1.6 mm board.
- **Battery:** 803035, 903035, 803040 and 103040 Li-po cells by their listed sizes. Use only a 3.7 V (4.2 V full) cell with its own protection board, and never a swollen or dented one.
- **Holders:** the clamp and slide holders in this repo seat in the model as they do on the original case.
- **Charging docks:** it doesn't fit them. It is 27.4 mm tall, so charge by cable.

## Assembly

1. Try the parts and the board together without a battery first.
2. Solder the battery wires to the pads from the underside of the board. Don't fit a pin header, because it would hit the tray.
3. Lay the battery on the floor of the body. Any tape under it should be 0.3 mm or thinner. Put the tray over it.
4. Lower the board straight down without tilting it. Bring the wires up through the open corner.
5. Drop the switch slider over the lever from above.
6. Set the cap down 7 mm back from the USB-C end, press it, and slide it toward USB-C until it clicks.

To open it, press the grooved end and slide the cap back.

## Known problems

- **The cap can slide open while worn.** A press of about 0.6 kg on the grooved end, together with a drag, can release it and expose the battery. It needs a separate latch.
- **A 10 mm cell is tight.** With 1 mm tape under it, only about 0.3 mm is left while the cap clicks shut.
- **The case has no battery label.** Nothing on the printed parts says which cells are suitable.
- **A hard fall or a person's full weight could crack the case** and press on the battery. Stop using that battery if this happens.
- **Forces are calculated, not measured,** and can be off by half. Some part heights on the board are typical values.

Have someone qualified check the design before it is used.
