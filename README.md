# myCobot 280-Pi — Visual Servoing and Cube Sorting

> **Publication status: staged, not runnable as-is.**
> This repository contains the original *physical* implementation recovered from the
> myCobot 280-Pi. Two internal modules referenced by the code are missing from the
> archive, so the package does not import cleanly out of the box. Nothing here has
> been reconstructed or invented. See [Known gaps](#known-gaps) before running anything.

## What this project is

A Python visual-servoing and pick-and-place stack for an Elephant Robotics
**myCobot 280-Pi** fitted with a USB camera and a vacuum/solenoid suction
end-effector. The code covers:

- HSV colour-blob detection (red / green / blue cubes) and a nozzle-tip grasp check.
- A position/velocity tracker and monocular depth/reach gating.
- Eye-in-hand ego-motion estimation using optical flow and a RANSAC homography.
- Offline least-squares image Jacobian estimation and an online Broyden update.
- A safety-gated, single-transmission motion client around `pymycobot`, plus a
  higher-level controller with joint-limit, reachability, deadband and identity gates.
- Closed-loop image-based visual servoing (IBVS) and per-colour pick-and-place
  pipelines, including a unified RED/GREEN/BLUE sorter.
- A low-latency ffmpeg MJPEG camera server.

The **physical implementation lives in `python/`**. `matlab/` is reserved for future
simulation work and is intentionally empty: no MATLAB/Simulink model exists in the
source archive, and none has been invented here.

## Verified functionality (read from the source)

| Area | Files | What the code actually does |
|---|---|---|
| Transport | `python/robot/serial_link.py` | Opens `/dev/ttyAMA0` at 1,000,000 baud, retries, exposes measured angles and a raw backend. |
| Safety gate | `python/robot/verified_motion.py`, `python/robot/mycobot_controller.py` | Wraps motion as a single verified transmission; gates on outcome, limits and reach. |
| Vision | `python/vision/colour_detector.py`, `monocular_depth.py`, `tracker.py` | HSV blob detection, monocular depth estimate, position/velocity tracking. |
| Control | `python/control/visual_jacobian.py`, `online_jacobian.py`, `ego_motion.py` | Offline Jacobian fit, online Broyden update, optical-flow ego-motion. |
| Applications | `python/verification/*.py` | IBVS servo loop, red/green pick-and-place, unified RGB sorting pipeline. |
| Camera | `python/fastcam3.py`, `scripts/start_fastcam.sh` | ffmpeg MJPEG passthrough on HTTP port 8080. |

All Python files parse under Python 3. This is a statement about syntax only; it does
not mean the application can run without the missing modules.

## Repository layout

```
.
├─ python/
│  ├─ robot/           serial_link.py, verified_motion.py, mycobot_controller.py
│  ├─ vision/          colour_detector.py, monocular_depth.py, tracker.py
│  ├─ control/         ego_motion.py, visual_jacobian.py, online_jacobian.py
│  ├─ verification/    physical_servo.py, run_red_cube_pick_place.py,
│  │                   run_green_cube_pick_place.py,
│  │                   run_complete_rgb_sorting_pipeline.py
│  ├─ fastcam3.py      camera HTTP server
│  └─ config.README.md where the missing config.py must be restored
├─ scripts/
│  └─ start_fastcam.sh camera launcher (credential removed — see docs/SECURITY-REMEDIATION.md)
├─ matlab/             reserved for future simulation — currently empty
├─ tests/              expected tests are missing (see tests/README.md)
├─ docs/               hardware, runtime, calibration, dependencies, evidence, security
└─ media/photos/       five working photographs from the original folder
```

## Hardware and software

- **Robot:** myCobot 280-Pi, 6 DOF.
- **Compute:** Raspberry Pi running Ubuntu 20.04 (aarch64), Python 3.
- **Camera:** USB UVC MJPG camera served by `ffmpeg` on `127.0.0.1:8080`.
- **Suction:** vacuum pump + solenoid on relays wired to **GPIO 20 and GPIO 21**
  (`RPi.GPIO`, BCM numbering).
- **Serial:** `/dev/ttyAMA0` at 1,000,000 baud.
- **Dependencies (as referenced in the source):** `pymycobot` (4.0.6),
  `numpy`, `opencv-python`, `RPi.GPIO`, system `ffmpeg` and `curl`.

There is **no `requirements.txt`** in the source archive. Dependency versions appear
only in comments; one has not been invented here. See
[docs/MISSING_DEPENDENCIES.md](docs/MISSING_DEPENDENCIES.md).

## Known gaps

These are real gaps in the archived material, not unfinished staging work:

1. **`vision/config.py` is missing.** `vision/colour_detector.py` does
   `import config as C` and uses `C.HSV_*_LOW/HIGH`, `C.MIN_AREA` and
   `C.MORPH_KERNEL`. Without it the detector cannot import.
2. **`robot/bridge_link.py` is missing.** `verification/physical_servo.py` imports
   `BridgeLink` for the TCP link. The import has deliberately been left in place.
3. **`FINDINGS.md` is referenced but absent.** Code comments cite sections of it.
4. **`tests/test_physical_servo.py` is referenced but absent.** No tests exist.
5. **No `__init__.py` files** in `robot/`, `vision/`, `control/` or `verification/`;
   the scripts rely on `sys.path` insertion.
6. **No dependency manifest and no licence.**

A recursive search of the supplied workspace and the accompanying research folders,
including the `live_experimental_evidence` package and the archived zips, found no
`config.py` or `bridge_link.py`. The evidence package itself records the exact
transmitted serial frame (which `BridgeLink` would produce) as **not captured**. See
[docs/EVIDENCE.md](docs/EVIDENCE.md).

## Running (only after the gaps are closed)

The intended entry points are:

```bash
python3 python/fastcam3.py                 # camera server on :8080
python3 python/verification/physical_servo.py --link serial --port /dev/ttyAMA0
python3 python/verification/run_red_cube_pick_place.py
python3 python/verification/run_green_cube_pick_place.py
python3 python/verification/run_complete_rgb_sorting_pipeline.py --probe
```

`--probe` performs vision-only detection and does not move the arm. **Do not run the
motion scripts on hardware until `config.py` and `bridge_link.py` have been restored
and the cell calibration has been checked.** Several scripts contain site-specific
HOME poses, bin coordinates and GPIO assumptions.

Environment overrides added during staging (no behaviour change on the original Pi):

| Variable | Used by | Default |
|---|---|---|
| `MYCOBOT_HOST` | servo / unified pipeline | `127.0.0.1` |
| `MYCOBOT_STAGE_DIR` | red/green stage images | system temp dir |
| `MYCOBOT_PAUSE_SENTINEL` | unified pipeline | `~/.pause_sorter` |
| `MYCOBOT_START_FASTCAM` | unified pipeline | `scripts/start_fastcam.sh` |
| `CAM_SUDO_PASSWORD` | `scripts/start_fastcam.sh` (optional USB reset) | unset |

## Safety

- Any script in `verification/` can command physical motion. Keep the workspace clear,
  keep the emergency stop accessible and test with the arm unloaded first.
- The suction relays are driven directly from GPIO. Verify the active level for your
  relay board before energising the pump.
- The staged `scripts/start_fastcam.sh` no longer contains a password. Review
  [docs/SECURITY-REMEDIATION.md](docs/SECURITY-REMEDIATION.md) before use.

## Evidence

The only surviving runtime record is a separate `live_experimental_evidence` package
(session logs, system snapshot, stage photographs, measurement CSVs). It is **not**
vendored into this repository because it contains host identifiers and raw logs that
have not been reviewed for publication. What it does and does not cover is summarised
in [docs/EVIDENCE.md](docs/EVIDENCE.md).

## Licence

No licence has been granted. This repository is published for viewing and reference
only; no permission is granted to reuse, modify or redistribute its contents. All
rights remain with the author.
