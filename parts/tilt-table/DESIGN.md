# Camera tilt table: design

A small hinged stand that clicks to the angle you set by hand. One shape, printed twice and snapped together.

## Measurements, constraints and history

These are the notes the designer kept at the top of the source, as written. They quote what was asked for.

`src/tilt_table.scad`:

```text
A friction tilt table for small cameras (Raspberry Pi / Arduino camera
boards): two 5 x 5 LEGO plates joined by a hinge of triangles, set to any
angle by hand and held there by friction (2026-11-01).

One print, made twice. Each plate stands triangles up on its two hinge
edges (x = +-), its top rounded about the hinge axis:
  fork (+x)    two tines with a slot between, a hole through each tine on the axis
  tongue (-x)  one triangle where the slot would be, a button on each face
Turned over (180 deg about y through the axis), a second copy's tongue
lands in the first's fork and the first's tongue in its fork. Each fork
clamps a tongue: the tines spring apart over the buttons, which snap into
the holes and are the pivot; the click teeth (below) hold the angle.
(Second print, 2026-11-03: shallow 0.4 bumps in 0.5 divots and a tongue
0.2 over the slot did not lock: the tines bowed out over the extra
material and the bumps never seated, so it popped apart. Now the buttons
stand 1.2 proud into through holes (you can see them seat), the tongue is
the slot's width (squeeze 0), and the teeth are deeper and sharper.)
(A first draft had one ear inside and one
outside on each plate: the copy then sat to one side of the other on both
edges, nothing clamped, and it slid apart sideways.)

Clicks (2026-11-01, after the first print): radial teeth round the axis on
the faces that meet, raised on the tongue's faces and the same teeth sunk
into the tines' faces, `clicks` round, 360 / clicks apart (flat is one). At
a click every ridge sits in a groove; between clicks the ridges ride up
out of the grooves and spread the tines, so the table snaps to the next
click. The flanks are click_flank off the face at every radius (Hirth-like:
the teeth grow with the radius, 0.2 high inside to 0.4 outside; the second
print's 0.2 teeth came out as a texture, the third's 35 deg teeth, 0.4 to
0.8, snapped well but locked: it could barely be turned, and not back from
the limit without pliers, so v4 halves them), and the grooves are click_clear
deeper than the ridges so printed crests bottom out nowhere. The buttons
stand taller than the teeth, so they stay in the holes while clicking. The teeth stay
inside the apex circle, which the tongue and tines always share, so all of
them are engaged at every angle. clicks = 0 is the smooth table.

The triangles' outline (2026-11-01, the user's fit and finish): the room
the other plate leaves as it tilts, less roll_gap. Its underside is always
axis_z - plate_t from the axis, so it rolls round an arc of that radius over
the top, and at the limits (+-tilt_max, where the plates' edges meet) it
lies along the triangle's straight sides: tilted all the way, the other
plate sits parallel to the triangle's edge. (The first print had a small
r 6 apex and the sides from the plate's corners.)

Assembly: put one plate on the other, each tongue over a fork, and push
(chamfered tine and tongue edges lead in). Tilt by hand.

The faces that face the bed (each plate's outer face: the bottom plate's
underside, the top plate's camera face) are the mounting faces; their pin
holes have Part Designer's taper. The holes in the two columns under the
triangles are blind from the outer face, 8 deep (half a 2L pin); the middle
three columns go through.

Datum: the plate's bed face at z = 0, centred in x and y; the hinge axis is
along x through y = 0, z = axis_z. The plates are on the 8 mm grid when
flat: `pitch` units apart, so the pair is a 5 x 5 x (pitch + 1) block.
```

## How the files are made

Every STL is exported from the source with the settings in the `model` blocks of `system488.yaml`:

```bash
uv run https://system488.org/tools/render.py parts/tilt-table
```

## Prompts

The prompts were not saved separately. What was asked for is in the notes above.

Moved here from [League-Robotics/cad-cam-models](https://github.com/League-Robotics/cad-cam-models) on 23 December 2026.
