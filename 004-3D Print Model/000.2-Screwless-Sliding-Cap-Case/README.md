# Slim screwless case with a sliding cap

> **Prototype: nobody has printed it yet.** Test the printed parts empty before you put a battery in or wear it. See [Known problems](#known-problems).

A CheeseCake case that needs no screws, nuts or hex spacers, with nothing sticking out but the switch button. The cap closes with one slide and a click. A ribbed peg grips each of the board's two holes, and springs on the battery cover push the board up against the cap, so it is meant to sit without play. Both pegs are part of the case body. Nothing they stand on rests on the battery.

A fork on a thin spring inside the switch button moves the switch lever. The case, not the lever, is meant to stop the button when it is pushed hard.

![The case from four sides, cuts through it, and both pegs from above](preview.png)

## Files

| File | Part | Print notes |
|---|---|---|
| `case_body.stl` | Body with the two pegs | 4 walls, 30% infill |
| `battery_cover.stl` | Battery cover with the board springs | 4 walls, 100% infill |
| `switch_slider.stl` | Switch button with a spring fork | 4 walls, 100% infill, 0.16 mm layers |
| `sliding_cap.stl` | Cap, top face on the bed | 4 walls, 100% infill |
| `cheesecake_screwless_case.3mf` | All four parts, laid out with these settings for a Bambu Lab bed | |
| `cheesecake_screwless_case.step` | Editable assembly, with board and battery models | Not for printing |

Designed for PETG and a 0.4 mm nozzle, with no supports. It uses about 20 g.

## What fits

- **Size:** 56.4 x 34.4 x 20.5 mm.
- **Boards:** ICM-42688 RareCheese and ICM-45686 SnowCake, by their Gerber and placement files. The board must be 1.0 mm thick. Other boards haven't been checked.
- **Battery:** 3.7 V (4.2 V full) Li-po, 800 mAh or more, up to 8 mm thick, with its own protection board. An 803035 fits best. Use an 803040 only if it measures 40 x 30 mm or less with its protection board and tilts in easily. Never use a swollen or dented one.
- **Holders:** the clamp and slide holders in this repo seat in the model as they do on the original case.
- **Charging docks:** not supported. Charge by cable.

## Assembly

1. Clean the printed parts. The spring arms on the battery cover must bend freely. Leave the four thin ribs on each peg as they are. The fork inside the switch button should spring about 1 mm to both sides.
2. Put everything together without a battery first. The switch should snap over each way when you slide the button. The first closing is stiff, because the board's holes shave the peg ribs to size. Open it, wipe away any shavings and close it again. Remember how stiff it feels now.
   - If a firm thumb push doesn't close it, stop. Make "Peg grip" 0.08 mm smaller in the design and print the body again.
   - If the board wiggles to the side, make "Peg grip" 0.08 mm larger and print the body again.
   - If it rattles up and down, raise "Squeeze of the board springs" by 0.2 mm and print the battery cover again.
   - If the cap opens under about 20 N (a 2 kg pull), print the cap and body again.
3. Solder the battery wires from the underside of the board. Match + and -, do one wire at a time, and trim each joint to 1 mm or less. No bare wire may show. Don't fit a pin header.
4. Connect USB with the battery connected, load the firmware, then switch off and unplug.
5. Put tape 0.3 mm thick or less on the floor near the AUX end. Tilt the battery in, its wires toward the AUX end and that end under the corner plate first. Don't bend or squeeze it. If it doesn't go in easily, use an 803035.
6. Tilt the battery cover in, the wedge on its spring arm under the rim at the USB end first. Bring the wires up through its open corner.
7. Lay the + wire outside the small fence on the cover, away from the - joint. The wires must not cross.
8. Drop the switch button in, grooves outside and fork up, and slide it to the USB end. It must slide freely by hand.
9. Set the switch lever toward the USB end. Hold the board level by its long edges and lower it, so that its two holes go over the pegs and the lever drops into the fork. If it stops early, lift it and try again. Never push on it near the switch. It stays up to 1 mm high until the cap presses it down.
10. Lay the cap on 5 mm back from the USB end and slide it toward the USB end until it clicks. **Stop if it is stiffer than it was empty,** and look for a trapped wire or a long joint.
11. Watch the first charge. Unplug it if the battery gets hot or swells.

To open it, unplug it and push the cap back with your thumb at the cut-out above the USB socket. Don't pry it with a tool, because the battery is under the board. Lift the board by its long edges, the USB end first, never by the switch. Check that both pegs are still whole. If one has broken, take its piece out of the board and print the body again. To take the battery out, lift its USB end first.

## Known problems

- **Print fit decides how well the cap holds.** By calculation it takes about 50 N to open on a usual print, but only about 16 N on a loose one.
- **A strap can break the switch button.** The button misses its strength target when something pulls it straight out with 20 N. Lead the strap so that it can't catch on the button.
- **A hard knock on the switch button** could crack the thin wall below it. The estimate for that wall alone is about 30 N.
- **The pegs can break.** By calculation that takes about 32 N sideways on a usual print, but only about 11 N on a poor one. The case walls should then limit the board to about 0.25 mm of movement.
- **The board can still move slightly under load.** By calculation it moves about 0.1 mm with a 20 N push or pull on the USB plug, or a 10 N sideways tug.
- **The first closing is stiff.** On a tight print it can take up to about 77 N, which could overload the cap's hooks. Do it empty, and don't force it.
- **Don't kneel, land or lie on the case.** A person's full weight could crack it and press on the battery. If it has been crushed, stop using that battery.
- **Keep it away from children.** The cap opens without a tool.
- **It isn't sweatproof.**
- **Forces are calculated, not measured,** and can be off by half. Some part heights on the board are typical values.

Have someone qualified check the design before it is used.
