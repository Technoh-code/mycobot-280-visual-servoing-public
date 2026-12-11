# MATLAB / simulation area — intentionally empty

This directory is reserved for the **future MATLAB/Simulink simulation** of the
myCobot 280-Pi visual-servoing work, so that the physical implementation and any
simulation model stay separate.

## Status: no simulation exists yet

The supplied archive contains no `.m`, `.mlx`, `.slx`, `.mat`, `.fig` or Simulink
files. Nothing has been created here, because a simulation model invented during
staging would misrepresent the delivered work.

## When adding simulation work

- Put the model or scripts in this directory.
- Do not place robot credentials, IP addresses or captured logs here.
- Record which measured constants came from the physical cell and which are simulated.
- Keep the physical implementation under `python/` unchanged; simulation code must not
  import from a hidden copy of the robot modules.
