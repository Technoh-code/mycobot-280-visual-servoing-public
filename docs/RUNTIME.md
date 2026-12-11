# Runtime and deployment

## Intended runtime

- Linux on a Raspberry Pi (the captured live system was Ubuntu 20.04.4 LTS, aarch64).
- Python 3.
- System `ffmpeg` and `curl` available on `PATH`.
- A user with access to `/dev/ttyAMA0` (normally the `dialout` group) and the GPIO
  header.

No virtual environment, container or dependency lock was present in the source
archive. See [MISSING_DEPENDENCIES.md](MISSING_DEPENDENCIES.md).

## Process model

The stack runs as independent processes:

1. **Camera server** — `python/fastcam3.py` (or `scripts/start_fastcam.sh`) exposes
   MJPEG on port 8080.
2. **Controller** — one of the scripts in `python/verification/`, holding
   `/dev/ttyAMA0` exclusively.

The deployed system also ran `run_complete_rgb_sorting_pipeline.py --daemon` as a
systemd service, with the camera server as a separate process. The service unit is
recorded in the live evidence package but is not reproduced here because it contains
a machine-specific absolute path.

## Startup order

1. Power the arm and let it complete its own boot self-check.
2. Start the camera server and confirm `http://127.0.0.1:8080/status` returns OK.
3. Confirm the camera image and the colour detector (use `--probe` where available).
4. Only then start a motion script.

## Environment variables used by the staged code

| Variable | Effect | Default |
|---|---|---|
| `MYCOBOT_HOST` | Host used for the camera snapshot and servo default | `127.0.0.1` |
| `MYCOBOT_STAGE_DIR` | Directory for red/green diagnostic stage images | system temp dir |
| `MYCOBOT_PAUSE_SENTINEL` | File whose presence pauses the unified daemon | `~/.pause_sorter` |
| `MYCOBOT_START_FASTCAM` | Launcher invoked if the camera stream is not ready | `scripts/start_fastcam.sh` |
| `CAM_SUDO_PASSWORD` | Optional password for the USB-controller reset in the launcher | unset |

These variables were introduced during staging so that no absolute home directory or
lab IP address is compiled into the source. On a machine that already matches the
original layout they fall back to the same behaviour.

## Shutdown

The unified pipeline handles SIGINT, releases the pump and closes the serial link. If
a run is killed hard, de-energise the pump relays and power-cycle the arm before the
next run.
