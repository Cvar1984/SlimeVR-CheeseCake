# Slim screwless case with a sliding cap

> **Prototype: nobody has printed it yet.** Test the printed parts empty before you put a battery in or wear it. See [Known problems](#known-problems).

A CheeseCake case that needs no screws, nuts or hex spacers, with nothing sticking out but the switch button. The cap closes with one slide and a click. Two spring wedges on the battery cover push the board into fixed seats, so it is meant to sit without play. A small peg through the board's hole beside the USB socket is a backup that limits sideways movement.

A fork on a thin spring inside the switch button moves the switch lever. The case, not the lever, is meant to stop the button when it is pushed hard.

![The case from four sides, and four cuts through it](preview.png)

## Files

| File | Part | Print notes |
|---|---|---|
| `case_body.stl` | Body | 4 walls, 30% infill |
| `battery_cover.stl` | Battery cover with the two spring wedges and the peg | 4 walls, 100% infill |
| `switch_slider.stl` | Switch button with a spring fork | 4 walls, 100% infill, 0.16 mm layers |
| `sliding_cap.stl` | Cap, top face on the bed | 4 walls, 100% infill |
| `cheesecake_screwless_case.3mf` | All four parts, laid out with these settings for a Bambu Lab bed | |
| `cheesecake_screwless_case.step` | Editable assembly, with board and battery models | Not for printing |

Designed for PETG and a 0.4 mm nozzle, with no supports. It uses about 20 g.

## What fits

- **Size:** 56.4 x 34.4 x 20.5 mm.
- **Boards:** ICM-42688 RareCheese and ICM-45686 SnowCake, by their Gerber and placement files. The board must be 1.0 mm thick. Other boards haven't been checked.
- **Battery:** 3.7 V (4.2 V full) Li-po, 800 mAh or more, up to 8 mm thick, with its own protection board. An 803035 fits best. Use an 803040 only if it measures 40 x 30 mm or less with its protection board. Never use a swollen or dented one.
- **Holders:** the clamp and slide holders in this repo seat in the model as they do on the original case.
- **Charging docks:** not supported. Charge by cable.

## Assembly

1. Clean the printed parts. The spring arms on the battery cover must bend freely. Take care not to break the small peg beside them. The fork inside the switch button should spring about 1 mm to both sides.
2. Put everything together without a battery first. The switch should snap over each way when you slide the button. If the board shakes, raise "Squeeze of the board springs" by 0.2 mm in the design and print the battery cover again. Remember how stiff the cap feels. If it opens under about 20 N (a 2 kg pull), print the cap and body again.
3. Solder the battery wires from the underside of the board. Match + and -, do one wire at a time, and trim each joint to 1 mm or less. No bare wire may show. Don't fit a pin header.
4. Connect USB with the battery connected, load the firmware, then switch off and unplug.
5. Fix the battery to the floor with tape 0.3 mm thick or less, its wires toward the AUX end.
6. Tilt the battery cover in, spring arms under the rim at the USB end first. Bring the wires up through its open corner.
7. Lay the + wire outside the small fence on the cover, away from the - joint. The wires must not cross.
8. Drop the switch button in, grooves outside and fork up, and slide it to the USB end. It must slide freely by hand.
9. Set the switch lever toward the USB end. Hold the board level by its long edges and lower it, so that its hole beside the USB socket goes over the peg and the lever drops into the fork. If it stops early, lift it and try again. Never push on it near the switch.
10. Lay the cap on 5 mm back from the USB end and slide it toward the USB end until it clicks. **Stop if it is stiffer than it was empty,** and look for a trapped wire or a long joint.
11. Watch the first charge. Unplug it if the battery gets hot or swells.

To open it, unplug it and push the cap back with your thumb at the cut-out above the USB socket. Don't pry it with a tool, because the battery is under the board. Lift the board by its edges, never by the switch.

## Known problems

- **Print fit decides how well the cap holds.** By calculation it takes about 50 N to open on a usual print, but only about 16 N on a loose one.
- **A strap can break the switch button.** The button misses its strength target when something pulls it straight out with 20 N. Lead the strap so that it can't catch on the button.
- **A hard knock on the switch button** could crack the thin wall below it. The estimate for that wall alone is about 30 N.
- **The peg is delicate.** It is a backup only, and could break at about 9 N sideways on a poor print.
- **Pulling the USB plug** should not move the board. By calculation, a loose print with worn springs holds about 21 N, which leaves almost nothing spare over a 20 N pull.
- **Don't kneel, land or lie on the case.** A person's full weight could crack it and press on the battery. If it has been crushed, stop using that battery.
- **Keep it away from children.** The cap opens without a tool.
- **It isn't sweatproof.**
- **Forces are calculated, not measured,** and can be off by half. Some part heights on the board are typical values.

Have someone qualified check the design before it is used.
