# Aiming moving heads with a webcam: NOT yet tried on grandMA3

The method worked on grandMA2 (one rig, 14 spots). The geometry and the camera part do not depend on the console, only the sending does.

## Method (same on both consoles)
1. Take a position preset in which all heads meet on one floor point, and the pan value at which each head points "straight" (pan0).
2. Place of each head, in units of its height above the floor: r = tan(-tilt), x = r sin(pan - pan0), y = r cos(pan - pan0).
3. New target = the same point shifted by (dx, dy); height z of the target: divide x and y by (1 - z). Back to angles: pan = atan2(x, y) + pan0, tilt = -atan(hypot(x, y)). Keep the pan turn nearest to the start value and never flip silently (next point).
   **The move must look right too:** same tilt direction for all heads of a truss (the patch's pan / tilt invert exists for this), no head swinging 180-360 in pan or going over the top while the others move a little. Report the exceptions to the user before storing.
4. Move ONE head by a known shift, photograph, learn the picture direction and scale. Then all heads.
5. One photo per head, lit minus dark, shows who misses. Correct those alone.
6. White, no CTO, gobos open, narrow beam, dimmer 40-60 % (20 % was invisible under stage light). Wait about 3 s before a photo.

## To probe on MA3 before the first use
- Sending over OSC: `Fixture n`, then `Attribute "Pan" At x`. Check that x is taken as degrees (readout) and not as percent; `GetProgPhaser` reads percent (`presets.md`).
- OSC commands run as the OSC user (`osc.md`): the values and the Store must come from the same user, and that user needs the rights.
- Reading pan / tilt per fixture out of a preset with Lua.
- If the patch has true 3D positions, the angles can be calculated straight from them, without the converging preset (deduction).
