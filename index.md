---
layout: default
title: How to Make Herringbone Gears in Autodesk Inventor (Spur Gear Generator and Coil Method)
description: Step-by-step guide to modelling and 3D printing herringbone gears in Autodesk Inventor, including how to calculate pitch diameter, lead and centre distance for a given helix angle.
---

# How to Make Herringbone Gears in Autodesk Inventor

*Spur Gear Generator and Coil method, by Liam Morman*

I recently took up the challenge of learning to model herringbone gears in Autodesk Inventor, mainly for a 3D-printed planetary gearbox keychain. The same method works for any project that needs axially fixed gears, since the two opposing helices cancel each other's axial thrust. What I didn't expect was how much the helix angle changes the numbers: the pitch diameter, the centre distance and the coil pitch all depend on it.

![Close-up of a 3D-printed herringbone gear](herringbone-gear-closeup.jpg)

## My setup

- Printer: Creality K1 Max, PLA (a load-bearing gear would probably survive better in ABS)
- Module 1 mm. This is the smallest I could print cleanly on my printer, and it is also easy to interpret.
- Pressure angle 20°, helix angle 30°
- Software: Autodesk Inventor, using the Spur Gear generator

## 1. The maths first

In Inventor's generator the module you enter is the normal module, Mn. With a helix, the pitch diameter is no longer just module × teeth:

- Pitch diameter: Dp = Mn × N / cos β
- Lead: L = π × Dp / tan β = π × Mn × N / sin β
- Centre distance: a = Mn × (N1 + N2) / (2 cos β)

Where Dp is the pitch diameter, Mn the normal module, N the number of teeth, β the helix angle and L the lead (the axial distance a tooth advances in one full turn).

![Formulas for pitch diameter and lead of a herringbone gear](herringbone-formulas.png)

Worked example with Mn = 1 mm and β = 30°:

| Gear | Teeth N | Dp (mm) | Lead L (mm) |
|---|---|---|---|
| Sun | 24 | 27.713 | 150.796 |
| Planet | 18 | 20.785 | 113.097 |
| Ring | 60 | 69.282 | 376.991 |

Sun and planet centre distance: a = (27.713 + 20.785) / 2 = 24.249 mm.

Change the helix angle and every one of these numbers changes. Forget to recalculate and the gears will not mesh.

## 2. Set up the Spur Gear generator

1. Open a new assembly file and save it. Go to the Design tab and click Spur Gear.
2. Expand all the panels (right, down, and the "<<" button next to Cancel).
3. Set Size Type to "Module" and Design Output to "Center Distance".
4. Pressure angle 20°, helix angle 30° (or whatever suits your design), module 1 mm.
5. Gear 1: enter your tooth count. Face width is half of your final gear width (for an 8 mm gear, enter 4 mm).
6. Set the Gear 2 dropdown to "No Model". Gear 2 is only a dummy, because we are only borrowing the tooth shape of Gear 1.
7. Click Calculate.

The results panel gives the pitch diameter d. It should match the Dp formula above (27.713 mm for 24 teeth). If it does, your inputs are right.

You will probably see "Calculation indicates design failure!" every time. Because we only keep the tooth shape of one gear and discard the pair calculation, I click OK and accept it in the pop-up.

Why set the helix angle here when we build the helix ourselves later? Because it is what makes the exported tooth shape the correct transverse profile for that helix angle.

![Inventor Spur Gears Component Generator with 24 teeth, module 1 mm and 30 degree helix angle](spur-gear-generator-settings.png)

## 3. Export the tooth shape with backlash

Use the Export tooth shape tool on Gear 1 (Pinion), with a tolerance of 0.002 mm. Set the Normal backlash. I used 0.15 mm for the keychain pictured at the end. The dialog then reports a circular backlash of 0.160 mm and a tool shift of −0.219 mm. Use the normal backlash value as your main setting.

![Inventor Export tooth shape dialog with normal backlash set to 0.15 mm](export-tooth-shape-dialog.png)

Tip: print one pair of gears first and judge the fit. Too little backlash fuses the gears together when printing in place, and too much makes them rattle.

## 4. Build half the gear

After exporting the tooth shape, Inventor will automatically create a new file and extrude the new gear to the face width (half of the desired gear width), providing the new tooth profile for you to use the coil tool in the next step.

## 5. Coil the tooth profile

Use the Coil tool on the tooth profile sketch, set to cut:

- Axis: the gear's Z-axis
- Method: Pitch and Height
- Pitch: the lead L from the table (150.796 mm for the 24-tooth sun)
- Height: the face width (4 mm in my example)

The pitch is the lead, not the pitch diameter or the module. This is the step where the helix angle comes in.

![Inventor Coil dialog with pitch 150.796 mm and height 4 mm](inventor-coil-dialog.png)

## 6. Pattern the tooth

Circular pattern the coil feature around the Z-axis: count = N (24 for the sun), angle 360°.

![Inventor Circular Pattern dialog with a count of 24 teeth](inventor-circular-pattern-dialog.png)

## 7. Mirror to make the herringbone

Create a work plane on the outer face of the half-gear. This becomes the centre line of the finished herringbone gear. Mirror the extrusion, the coil and the pattern across it. The mirror reverses the helix hand, which gives the V shape.

![Mid-plane used to mirror the half gear into a herringbone gear](herringbone-mirror-midplane.png)

Repeat for every gear. Each gear needs its own lead, since the tooth count changes it.

## 8. Check the assembly

- Planetary gearboxes need N_ring = N_sun + 2 × N_planet (24 + 2 × 18 = 60).
- For equally spaced planets, (N_sun + N_ring) / (number of planets) must be a whole number: (24 + 60) / 4 = 21.
- Run Analyze → Interference at several rotation angles, not just the one you aligned by eye.
- Use Measure → Minimum Distance between facing tooth flanks. My 0.11 mm backlash model measured between 0.107 mm and 0.114 mm.

## 9. Printing notes

- Print flat, with the same face of every gear on the bed, so no supports are needed.
- A 0.2 mm × 45° chamfer around the bed-side face outline of each gear gives the first layers room to squish without fusing the gears together.
- Slicer settings I started from: first layer line width 0.42 mm, first layer and outer wall speeds of about 30 mm/s, slice gap closing radius about 0.01 mm, and a small elephant foot compensation.
- Dry your filament. Moisture-damaged PLA strings across small gaps and welds gears together.

![3D-printed herringbone planetary gearbox keychain on a backpack](planetary-keychain-backpack.png)

## Common mistakes

1. Using the spur-gear pitch diameter (module × teeth) instead of Mn × N / cos β.
2. Using the pitch diameter as the coil pitch instead of the lead.
3. Changing the helix angle without recalculating the centre distance.
4. Forgetting that the module in the generator is the normal module.
5. Checking for interference at only one rotation angle.
