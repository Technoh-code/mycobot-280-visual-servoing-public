# Hardware

Everything below is taken from the source code. It describes the configuration the
code was written for, not a validated wiring standard. Verify the active levels and
pin numbers against your own relay board and robot before applying power.

## Robot and compute

| Item | Value |
|---|---|
| Robot | Elephant Robotics myCobot 280-Pi, 6 DOF |
| Compute | Raspberry Pi running Ubuntu 20.04 (aarch64) |
| Runtime | Python 3 |
| Robot SDK | `pymycobot` (4.0.6 referenced in code comments) |

The runtime operating system version comes from the separate live evidence package
(see [EVIDENCE.md](EVIDENCE.md)); it is not encoded in the Python source.

## Serial link to the arm

| Item | Value |
|---|---|
| Device | `/dev/ttyAMA0` (also exposed as `/dev/serial0`) |
| Baud rate | 1,000,000 |
| Default in code | `SerialLink(port="/dev/ttyAMA0", baudrate=1_000_000)` |

The serial device is opened exclusively. Do not run two controllers against the same
port at the same time.

## Camera

| Item | Value |
|---|---|
| Type | USB UVC camera, MJPG |
| Stream | `ffmpeg` passthrough to HTTP on port **8080** |
| Endpoints | `/status`, `/snapshot.jpg`, `/cam` (MJPEG) |
| Typical size | 1280×720 at 15 fps |

`fastcam3.py` starts `ffmpeg` with `-c:v copy`, so the camera's native MJPG frames are
forwarded without re-encoding. The device path used on the original machine was a
`/dev/v4l/by-id/...-video-index0` symlink; use whatever stable path your system
provides.

## Suction end effector

Two relays are driven from the Raspberry Pi GPIO header, BCM numbering:

| GPIO | Function |
|---|---|
| 20 | Solenoid valve |
| 21 | Vacuum pump motor (active-LOW ON) |

The unified pipeline documents these states:

| State | GPIO 20 | GPIO 21 | Meaning |
|---|---|---|---|
| Suction ON | 1 | 0 | Solenoid sealed, pump running |
| Suction OFF | 0 | 1 | Solenoid vented, pump off (with a 2 s vent dwell) |
| Idle | 1 | 1 | Both relay coils de-energised to avoid coil heating |

The red and green pick-and-place scripts also drive the same two GPIOs. If your relay
board is active-HIGH, these levels are inverted and the code must be changed — do not
assume.

## Motion envelope assumptions

The code assumes a table-top workspace with four bins and a fixed camera mount. Bin
coordinates, HOME poses and the Z hard floor are site-specific; see
[CALIBRATION.md](CALIBRATION.md). They are not derived from a robot model and will not
transfer to another cell unchanged.
