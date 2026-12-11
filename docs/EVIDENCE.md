# Live evidence package

A separate evidence set, `live_experimental_evidence`, was captured from the deployed
Raspberry Pi on 2026-11-26. It is held with the research materials and is **not**
vendored into this repository. This document records what it contains and how far it
can support the claims made by this code.

## What the package contains

- A system snapshot (OS, kernel, services, devices, listeners).
- The systemd unit and journal for the deployed sorting daemon.
- Raw controller logs for historical and live runs.
- Live RED and GREEN single-pass logs.
- Stage photographs and per-run logs from the deployed pipelines.
- Measurement CSVs for joint/feature observations, actuator response, frame timing and
  frame age.
- A `bundle.tgz` of the Pi-side `tmp/` and log/data directories.

## What it does **not** contain

No Python source. A recursive search of the package found no `.py` or `.sh` files and
no `config.py`, `bridge_link.py`, `myco_bridge2.py`, `FINDINGS.md` or test file. The
`bundle.tgz` contains only runtime output (photographs, logs, CSVs), not the
application tree.

## Evidence register

The package's own register records these statuses:

| ID | Category | Status |
|---|---|---|
| M01 | Jacobian observations | Partially recovered (6 of ≥7 excitation directions) |
| M02 | Transmitted commands | **Not available** — no serial write interception |
| M03 | Broyden / Mode A | Not applicable to the active Mode B controller |
| M04 | Frame timing | Partially recovered |
| M05 | Frame age | Captured live |
| M06 | Grasp ground truth | **Not available** — no independent observation |
| M07 | Repeated trials | Partially recovered (2 trials, not the ≥20 requested) |
| M08 | Actuator response | Partially recovered |
| M09 | Tool displacement | Additional hardware required |
| M10 | Vacuum measurement | Additional hardware required |
| M11 | Source captures for prediction data | Partially recovered (1 of 6) |
| M12 | Joint trajectories | Partially recovered |

## What the live run records

The acquisition report records two sequential single-pass runs, each holding
`/dev/ttyAMA0` exclusively:

- RED: exit code 0, pump ON/OFF, `[VERIFY SUCCESS]`, placed in Bin A.
- GREEN: exit code 0, `[VERIFY SUCCESS]`, placed in Bin C.

These are the controller's own logs. The acquisition report explicitly notes that
grasp verification is the wrist camera's own optical detection, **not independent
ground truth**, and that controller stdout has no per-event timestamps.

## Consequence for this repository

- The code's existence and deployed behaviour are supported by the evidence.
- The **contents** of the missing `config.py` and `bridge_link.py` are not recoverable
  from it. They must come from the Pi or from the author.
- Any numerical result published from this work should cite the evidence category and
  state its limitation (for example: M06 is not available, so grasp success is
  self-reported by the vision system).

## Why it is not in the repository

The package contains raw host and session identifiers, full system snapshots and
unreviewed logs. Publishing it wholesale would leak environment details and would mix
evidence with source. It should be reviewed, redacted and published separately if
desired.
