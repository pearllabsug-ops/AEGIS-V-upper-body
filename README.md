# AEGIS-V upper body: 2-piece printable shell

An open-bottom car body that drops over the printed bed, the motors, the wheels and all the electronics, then screws to the bed. It is split at mid-length into a **FRONT** and a **REAR** half so each half fits a 220 × 220 mm printer.

## Files (`cad/`)

| File | What it is |
|---|---|
| `AEGIS-V_ASSEMBLY.step` | Full assembly: front half, rear half, reference bed and wheels (the bed and wheels are for checking fit only, don't print them) |
| `AEGIS-V_body_FRONT.step` / `AEGIS-V_body_REAR.step` | Each half as a CAD solid, in assembly position (open in Fusion, SolidWorks, FreeCAD or Onshape) |
| `AEGIS-V_body_FRONT_print.stl` / `AEGIS-V_body_REAR_print.stl` | Ready to slice, already turned to the print orientation |
| `preview_*.png` | Rendered views |
| `aegis_v_body.py` | Parametric source. Change the numbers and run it again |

## Key dimensions

* Assembled body: **270 L × 214 W × 105 H mm**
* Front half print: **104 × 214 × 147 mm** (lies split-face down, nose up)
* Rear half print: **105 × 214 × 135 mm** (lies split-face down, tail up)
* Wall: 2.4 mm. Inside clear height: about 100 mm under the roof and about 58–64 mm under the bonnet and boot. That is room for the standoffs, the second deck, the breadboard, the ESP32 / Arduino, the L298N, the 2×18650 holder and the HC-05.

## Features (from the AEGIS-V deck)

* **Front face:** two Ø17 mm openings for the HC-SR04 transducers (26 mm apart, centred 18 mm above the bed) and a Ø11 mm window for the ESP32-CAM lens at 38 mm.
* **Roof vents:** 5 slots over the cabin, for the MQ-3 alcohol / gas sensor (the drunk-driver feature) and for heat.
* **Side vents:** behind the front wheels, to cool the motor driver.
* **Rear face:** a 13 × 8.5 mm slot for the power switch and a 14 × 9 mm opening for USB / charging.
* **Wheel arches:** 6 mm clearance around Ø70 mm tyres. The CAD check gives 0 mm³ of overlap with the wheels.
* **Mounting:** 8 slotted M3 tabs on the bed line, at X = ±25 mm and ±120 mm, Y = ±67 mm (±4 mm of slot). They sit clear of the wheels.
* **Split joint:** the front half has a 12 mm sleeve that slides inside the rear half with 0.25 mm clearance. The halves are joined with 5 × M3 screws: 2 through each side and 1 through the roof. Add CA glue or epoxy for a permanent joint.

## Hardware

* 8 × M3 × 10 screws and nuts to fix the body to the bed. If the bed holes don't line up, drill through the bed under the slots.
* 5 × M3 × 8 screws and nuts for the joint between the halves.

## Print settings (PLA / PETG)

0.2 mm layers, 4–6 walls, 15–20 % infill, brim recommended. Print each half with the flat split face on the bed (the STLs are already oriented this way). On the front half, the sleeve prints first and then steps out by 2.25 mm, a small overhang that prints fine without support. Add tree supports only under the wheel-arch tops if your slicer flags them.

## ⚠️ Measure your bed before printing

The reference sizes below are the common 4WD TT-motor chassis seen in the prototype photo. Measure your own printed bed, update these values at the top of `aegis_v_body.py`, and run it again:

```
BED_L, BED_W      260 x 152      bed plate size (measured)
WHEEL_D, WHEEL_W  70 x 27        tyre size (70 measured, 27 assumed)
WHEEL_X = 72                     axle distance from body centre (front/back)
WHEEL_Y = BED_W/2 + 3 + WHEEL_W/2 tyre mid-plane (3 mm outside the bed edge)
WHEEL_Z = -14                    axle height relative to the TOP of the bed
TAB_X, TAB_HOLE_Y                where your bed's screw holes are
```

To regenerate (needs `pip install cadquery matplotlib`):

```
python aegis_v_body.py
python render_previews.py
```
