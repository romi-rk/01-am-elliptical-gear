# 01 · Elliptical gear set for additive manufacturing (parametric Lua script)

This was my part of a group case study at TH Deggendorf (Cyber Physical Production Systems using Additive Manufacturing, SS 2026, Group 30, 7 people). The group designed a pair of non circular (elliptical) gears with the rotation axis in the focus of the ellipse and a sine shaped tooth profile instead of the usual involute. I wrote the parametric script that generates the gear geometry and exports a printable STL.

Gears that are not round were new to me, so a lot of this was learning by trial and error.

`Lua` `Parametric CAD` `Additive Manufacturing` `Gear Design`

🎥 [Educational video made by the group (unlisted)](https://youtu.be/KgX8YWpbNac)

![printed elliptical gear set](printed%20gear.jpeg)

*The printed demonstrator: the gear pair on its base plate. The right gear turns on an axle that sits off its centre, in the focus of the ellipse, which is what makes the transmission ratio change during each turn.*

## What is in this repo

* `printed gear.jpeg`: photo of the printed demonstrator.
* `EllipticalGearGenerator.lua`: my script, written for IceSL, the Lua based modelling tool we used in the course. It only contains the generation logic, not the slicer or print settings.
* `elliptical_gear_set.stl`: the gear pair the script produces.
* `elevator-pitch.pdf`: the group's hand drawn pitch slides. The idea was a quieter, smoother gear drive with a built in variable transmission ratio, for example for robot arms on a production line.

## How the script works

You give it two values: the centre distance between the shafts and the range of the transmission ratio (`i_max / i_min`). From that it works out the rest:

1. **Ellipse:** semi major axis and eccentricity from centre distance and ratio range, then the pitch curve with the rotation axis in the focus. Because the axis is not in the middle, the transmission ratio changes continuously during one turn.
2. **Interference check:** the smallest radius of curvature of the ellipse limits module, tooth number and addendum, so the teeth do not cut into each other where the ellipse is most curved.
3. **Sine teeth:** the tooth flank follows a sine wave along the pitch curve. The script calculates a "sine flank slope angle" (similar to a pressure angle) and limits the addendum so the flanks do not get too steep to print or to mesh.
4. **Second gear:** placed at the centre distance with the right phase angle, so the pair meshes over a full turn.
5. **Output:** the 2D profile is extruded to the face width, and a short summary (module, tooth numbers, min and max ratio, flank angle) is printed to the console so I could check the result.

## What changed during the project

My first version used the semi major axis and the eccentricity directly as inputs, and it had no interference check. After feedback from the professor and the other students, I changed the inputs to centre distance and ratio range, because that is what a customer would actually specify, and added the curvature check. Only the final version is in this repo.

## What I learned

* Writing geometry as code forces you to understand every formula, because nothing can just be drawn by hand.
* For non circular gears the hard part is not the tooth shape but keeping the two gears in mesh over the whole turn.
* Feedback from people who would use the tool changed the inputs more than any technical problem did.

## Context

Group project with 7 members. I wrote the gear generation script. My teammates did the print submission, the pitch slides and the video. Their names are in `elevator-pitch.pdf`.

## License / use

Course project, shared here as part of my portfolio.
