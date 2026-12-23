# HuskyLens tray: design

A tray for the DFRobot HuskyLens AI camera. The board drops in and two M3 screws hold it.

## Measurements, constraints and history

These are the notes the designer kept at the top of the source, as written. They quote what was asked for.

`src/huskylens_case.scad`:

```text
FIRST DRAFT (2026-11-14): a LEGO tray for the DFRobot HuskyLens (SEN0305).

The user: drop the HuskyLens in, screw it down through the two holes in its
bottom tab, leave the USB and UART ports and the buttons on the top free,
the camera looks out of the back, and the screen and the camera sides stay
clear, so the pin holes go on a part that reaches out past the board.

One print. The board drops in screen up between two columns (5 cells each,
their holes alternating: front to back in cells 1, 3, 5, two blind ones in
from the side in cells 2, 4) and lies camera down on two ledges and the neck
behind its tab, where two M3 screws hold it. Below the tab, between the two
cables, a 3 x 2 foot carries the bottom holes: all six from underneath, to
stand the camera upright on a plate (the user, 2026-11-14: "all six of them
... straight down"; side mounts use the columns). The floor is a thin plate behind the board with a notch for
the camera and stops below the two buttons; the columns stand beside them.

Coordinates: as you look at the screen with the tab down, x to the right,
y up, origin on the board's centre line (y = 0 is the STEP model's, 4 below
the middle of the board's main rectangle), z = 0 the case's back face (the
bed), z up towards you. The STEP model (scad/models/huskylens, from GrabCAD,
someone's drawing, not checked against the real board) is turned over into
this frame by board_place().
Prints as modelled, back face down: pocket open upward, no supports.
```

## How the files are made

Every STL is exported from the source with the settings in the `model` blocks of `system488.yaml`:

```bash
uv run https://system488.org/tools/render.py parts/huskylens-tray
```

The source can also show the camera board in the tray. That model is someone else's, so it is not in this repository, and `part = "board"` and `"clash"` don't work here. The prints don't use it.

## Prompts

The prompts were not saved separately. What was asked for is in the notes above.

Moved here from [League-Robotics/cad-cam-models](https://github.com/League-Robotics/cad-cam-models) on 23 December 2026.
