# Line follower tray: design

A one-unit-high tray that the HiWonder 8-channel line follower snaps into.

## Measurements, constraints and history

These are the notes the designer kept at the top of the source, as written. They quote what was asked for.

`src/hwline_case.scad`:

```text
FIRST DRAFT (2026-12-08): HWLine, a LEGO tray for the HiWonder 8-channel line
follower (LineFollower_8CH v1.0).

The user: a tray to plop the board in, snapping in, one LEGO unit, with a
7-hole LEGO section beside the through holes on the tab, the holes
alternating vertical and horizontal, the centre one horizontal; it goes on the
front of a robot. The LEDs along the front edge must stay visible.

One print. The board drops in from above, LEDs up and sensors down through
windows in the floor: the tab's rear corners go under two fixed lips, then
the front edge presses down past two clips on the front wall. The clips
stand in the two places the front edge has no LED. The front wall is free of
the floor for clip_span round each clip, so it bends along its layers.

Coordinates: the robot's: x to the right, y forward, z up, seen from above with
the LEDs up and the button on the right. x = 0 the board's centre line, y = 0
the board's front (sensor) edge, z = 0 the tray's underside (the bed).
Prints as modelled: no supports.
```

## How the files are made

Every STL is exported from the source with the settings in the `model` blocks of `system488.yaml`:

```bash
uv run https://system488.org/tools/render.py parts/line-follower-tray
```

## Prompts

The prompts were not saved separately. What was asked for is in the notes above.

Moved here from [League-Robotics/cad-cam-models](https://github.com/League-Robotics/cad-cam-models) on 23 December 2026.
