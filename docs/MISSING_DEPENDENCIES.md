# Missing files and dependencies

This document records what the code imports or references but which is **not present**
in the archive. No replacement module has been written, and no import has been
silently removed.

## 1. `config.py` (missing)

`python/vision/colour_detector.py` contains:

```python
import config as C
```

Because this is an absolute import and the entry scripts put `python/` on
`sys.path`, the restored file belongs at **`python/config.py`** (next to
`fastcam3.py`), not inside `vision/`. The detector uses exactly these names:

| Name | Used for |
|---|---|
| `HSV_RED_LOW1`, `HSV_RED_HIGH1` | First red HSV range (low hue wrap) |
| `HSV_RED_LOW2`, `HSV_RED_HIGH2` | Second red HSV range (high hue wrap) |
| `HSV_GREEN_LOW`, `HSV_GREEN_HIGH` | Green HSV range |
| `HSV_BLUE_LOW`, `HSV_BLUE_HIGH` | Blue HSV range |
| `MORPH_KERNEL` | Odd kernel size for morphological open/close |
| `MIN_AREA` | Minimum blob area in pixels |

No threshold values are recorded anywhere in the supplied archive. They must be
recovered from the Raspberry Pi or re-calibrated for the actual lighting and cubes.
See `python/config.README.md` for the expected location.

**Impact:** `vision.colour_detector` cannot be imported, so every vision-driven script
fails at import time.

## 2. `robot/bridge_link.py` (missing)

`python/verification/physical_servo.py` contains:

```python
from robot.bridge_link import BridgeLink
```

and uses this API:

| Member | Used as |
|---|---|
| `BridgeLink(host=..., port=...)` | Constructor (TCP bridge) |
| `link.connect()` | Open the connection before motion |
| `link.backend` | Passed to `VerifiedMotionClient` |
| `link.close()` | Shut the connection down |

The companion `robot/serial_link.py` describes `BridgeLink` as talking to a
`myco_bridge2.py` process over TCP port 9000, and states that this bridge was
superseded by the direct serial link. The bridge source is not in the archive.

No stub has been added: a fake `BridgeLink` would change the safety and timing
behaviour of the servo loop.

**Impact:** `physical_servo.py` cannot be imported when the `--link serial` path is
taken, because Python evaluates the import regardless of the runtime branch.

## 3. Other referenced-but-absent items

| Item | Referenced in | Status |
|---|---|---|
| `FINDINGS.md` | Comments in `physical_servo.py`, `serial_link.py`, `tracker.py` | Absent; no copy found |
| `tests/test_physical_servo.py` | `physical_servo.py` docstring | Absent; no tests exist |
| `requirements.txt` / `pyproject.toml` | — | Never present |
| `__init__.py` in each package | — | Never present; `sys.path` insertion is used instead |
| `README` / licence | — | Never present |
| `myco_bridge2.py` | `serial_link.py` docstring | Absent |

## 4. What the search covered

A recursive search was performed across:

- the supplied project workspace;
- the sibling research folder containing `live_experimental_evidence`;
- `mycobot_modules.zip`;
- the `Mycobot 2` archive and folder.

No file named `config.py`, `bridge_link.py`, `myco_bridge2.py`, `FINDINGS.md` or
`test_physical_servo.py` was found, and no file containing the required HSV constant
names was found outside `colour_detector.py` itself.

The live evidence package explicitly registers the transmitted-command capture as
**NOT AVAILABLE** (category M02), so the exact serial frames produced through the
bridge are not recoverable from it either. See [EVIDENCE.md](EVIDENCE.md).

## 5. External dependencies referenced by the source

| Dependency | Where referenced | Notes |
|---|---|---|
| `pymycobot` | `robot/serial_link.py` | Version 4.0.6 appears in a comment; not pinned anywhere |
| `numpy` | vision and control modules | Imported directly |
| `opencv-python` (`cv2`) | vision, control, verification | Imported directly |
| `RPi.GPIO` | pipeline and pick-and-place scripts | Raspberry Pi only; import fails on other platforms |
| `ffmpeg` | `fastcam3.py` | System binary, invoked with `-f v4l2 -c:v copy` |
| `curl` | `scripts/start_fastcam.sh` | Used to poll `/status` |

A dependency manifest should be created from the environment on the robot, not guessed.
