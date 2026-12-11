# Calibration reference

These are the values hard-coded in the original scripts. They describe one physical
cell: one camera mount, one table, four bins and one suction nozzle. They are recorded
here so a reviewer can see what the code assumes. They are **not** a general kinematic
model and have not been independently validated.

## Common pose constants

| Name | Value | Where |
|---|---|---|
| Canonical HOME joint angles | `[-4.13, -21.88, -33.22, -26.98, 1.66, 51.24]` deg | `run_*_pick_place.py`, `run_complete_rgb_sorting_pipeline.py` |
| Full camera-zone observation pose | `[-4.13, -36.00, -29.00, -43.50, 1.66, 51.24]` deg | unified pipeline |
| IBVS alignment target | `u_mid = 420.0 px`, `v_top = 423.0 px` | unified pipeline |
| Alignment deadband | `16.0 px` | unified pipeline |
| Minimum joint step | `1.65°` | red/green and unified |
| Hard Z floor | `33.0 mm` | all three motion scripts |
| Seating target | `z <= 40.5 mm` | all three motion scripts |
| Max pick attempts | `4` | unified pipeline |

`run_red_cube_pick_place.py` computes the J1 correction from a HOME affine fit:

```
dj1_affine = 29.00 - 0.0821 * du_mid + 0.015 * dv_top
```

## Suction states

From the unified pipeline:

| State | GPIO 20 | GPIO 21 | Notes |
|---|---|---|---|
| ON | 1 | 0 | Solenoid sealed, pump motor active-LOW ON |
| OFF | 0 | 1 | Solenoid vented, pump off; 2.0 s vent dwell |
| Idle | 1 | 1 | Both coils de-energised |

## Bins (as documented in the unified pipeline)

| Colour | Bin | Approximate placement |
|---|---|---|
| RED | A | `[126.4, 193.2, 78.9] mm`, J1 ≈ +73.5° |
| GREEN | C | `[245.1, -111.7, 187.2] mm`, J1 ≈ −12.0° overhead drop |
| BLUE | D | `[126.3, -193.5, 79.2] mm`, J1 ≈ −42.0° |

The actual joint targets per colour are in `CUBE_CONFIGS` in
`python/verification/run_complete_rgb_sorting_pipeline.py` (`place_high`,
`place_low`, pre-seeded J1 and retract trims). They are long and cell-specific; treat
them as measured constants, not as a design.

## Grasp-verification thresholds

| Script | Level | Value |
|---|---|---|
| `run_red_cube_pick_place.py` | `red_px` | `>= 550` |
| `run_green_cube_pick_place.py` | `green_px` | `>= 350` (the printed message still says 550) |
| `run_complete_rgb_sorting_pipeline.py` | `verify_threshold` | RED 2500, GREEN 2500, BLUE 8000 |

The unified pipeline's `verify_threshold` is not the same quantity as the per-colour
scripts' `*_px` count; do not compare them directly.

## Known internal inconsistencies

These are defects in the archived source, preserved as found:

1. `run_red_cube_pick_place.py` documents `z <= 43.5 mm` and `Z_HARD_FLOOR = 35.0 mm`
   in its docstring, but the code sets `Z_CONTACT_TARGET = 40.5` and
   `Z_HARD_FLOOR = 33.0`.
2. `run_green_cube_pick_place.py` prints `>= 550` in the success/failure messages
   while the code tests `green_px >= 350`.
3. The red/green scripts use per-colour HSV masks inline, in addition to the missing
   `config.py` used by `colour_detector.py`. The inline ranges are visible in the
   scripts and are not the same constants as `config.py` would supply.

Anyone re-running this cell must resolve those discrepancies deliberately rather than
copy one number from this document.
