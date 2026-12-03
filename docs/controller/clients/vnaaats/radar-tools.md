# Radar and separation tools

The vNAAATS plugin adds a row of tools to the top of the EuroScope radar screen. They help you check separation, but they are aids only. They do not change the rules in the [SOPs](../../sops/general/chap2.md), and you are still responsible for applying the correct separation standard for each aircraft pair.

## Tool buttons

| Button | What it does |
| :----- | :----------- |
| **Halo** | Draws a circle around every aircraft. The label shows the radius in nautical miles (Halo 5, Halo 10, and so on). |
| **PTL** | Draws a predicted track line ahead of every aircraft. The label shows how many minutes ahead it looks (PTL 5, PTL 10, and so on). |
| **Sep** | Predicts the closest approach between two aircraft you pick. |
| **RBL** | Range and bearing line between two aircraft you pick, based on where they are now. |
| **PIV** | Path Intercept Vector. Shows the route, estimates and levels of two aircraft you pick. |
| **QDM** | Measures range and bearing between two points on the screen. |

!!! note
    The **Rings** and **Grid** buttons are greyed out in this version and do nothing.

## Halo and PTL

Left-click the button to turn it on or off. **Right-click** it to step through the sizes.

- **Halo:** 5, 10, 15, 20, 25, 30, 60, 100 NM (100 needs plugin 2.9.8 or newer). Orange means you are tracking the aircraft, blue means someone else is.
- **PTL:** 5, 10, 15, 20, 25, 30, 60 minutes.

A halo is a quick visual check, for example a 15 NM halo for ADS-B pairs that need 15 NM longitudinal. It is not a separation standard in itself. For aircraft that are not ADS-B equipped the minima are in minutes (see [Chapter 2](../../sops/general/chap2.md)), so use PTL or Sep instead.

## Sep, RBL and PIV

Turn the tool on, then click the first aircraft and then the second. Switching to another of these three tools clears the selection, and pressing PIV again clears the old PIV.

### Sep

Sep looks ahead, 30 seconds at a time, until the two aircraft stop getting closer. It then draws a line between them at their **closest approach**. The line colour shows the status: orange is normal, yellow is a warning, red is critical.

The label reads **distance (time) / level difference**:

- distance in nautical miles;
- time in minutes, calculated from the aircraft's ground speed;
- level difference in feet.

For example, `12(1)/2000` means 12 NM apart, about 1 minute, 2000 ft vertical difference.

Remember the vertical difference when judging an apparent loss of lateral or longitudinal separation. If the aircraft are properly vertically separated, the horizontal figure does not matter.

### RBL

RBL draws the line between the two aircraft **as they are now**, with the same label as Sep. Use it to check current spacing, for example when a pair is close to a crossing point.

### PIV

PIV draws the remaining route of both aircraft, with each fix, its estimate and flight level, so you can see where the two routes meet and compare the times. The colour of the result shows the separation status in the same way.

## QDM

Turn on QDM, click a start point on the radar and move the cursor. A line shows the range and bearing from the start point.

## Quick look

For a pair of aircraft, a typical check is: turn on **Sep**, click the two aircraft, read the distance, time and level difference, and decide whether you need to act. If the Sep line is yellow or red, look at vertical separation first. As the SOPs say, vertical separation is the only practical way to intervene late.
