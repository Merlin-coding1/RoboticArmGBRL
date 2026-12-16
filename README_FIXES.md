# EdsanArmController v2.2 - what was repaired

## Why the jog buttons did nothing / "J2 (0 deg) outside [15,135]"
* The app took the arm pose from GRBL's *machine* position. A freshly powered GRBL reports
  0,0,0 and `G92` never changes that value, so every jog started from J2 = 0 and was blocked.
  The app now uses the *work* position (MPos - WCO), which is exactly what `G92` sets.
* Jogs used the last status report (up to 120 ms old) as the starting pose, so rapid clicks
  overwrote each other. Jogs now start from the last commanded target while a move is pending.
* Every jog / home line is now `G94 G90 G1 ...` so a leftover `G93` from an aborted job can
  not turn `F1200` into a 0.05 s move.
* Gripper (`M3`/`M5`) worked because it never depended on the pose.

## Other fixes
* Connect sequence waits for the GRBL banner, falls back after 4.5 s with a clear message
  instead of silently swallowing commands; queued lines survive the banner.
* `error:N` replies are explained in the log (error:9 = locked, error:22 = no feed, ...).
* A GRBL error aborts a running job *and* stops streaming the rest of it.
* Run Job asks to regenerate if the arm is not where the program was planned from.
* MockGrbl now behaves like real GRBL (G92 = work offset, WCO every ~10 reports, error codes),
  so it can no longer hide this kind of bug.
* `Â°` mojibake fixed (`/utf-8` for MSVC + explicit \u00B0), `&` in tab/group titles fixed
  ("Pick && Place Builder"), window size fits small screens.
* GoogleTest is optional in CMake; session logs go to `<exe folder>/logs/`.

## First use on the real arm (every power-up)
1. Move the arm BY HAND to the home pose (J1=0, J2=75, J3=-120).
2. Connect USB, wait for `State: Idle`.
3. Press **Set Current Pose as Known (G92)**. Now jog.
(If the state shows Alarm: press **Unlock GRBL Alarm ($X)**.)

## GRBL settings the firmware needs (send once in the G-code box, e.g. `$100=...`)
GRBL thinks X/Y/Z are millimetres, so tell it your steps per DEGREE:
* `$100,$101,$102` steps per degree = motor steps/rev * microstep * gear ratio / 360
* `$110,$111,$112` max rate in deg/min  (>= 1200; default 500 throttles every move)
* `$120,$121,$122` acceleration (deg/s^2)
* `$22=0` (no homing switches), `$20=0` (soft limits off) , `$32=0`, `$30=1000`

## Tests
`arm_tests` (kinematics/G-code) and `arm_link_tests` (SerialLink + MockGrbl + the real jog code,
incl. the exact "fresh GRBL at 0,0,0" bug and a full pick-and-place run). Run with `ctest`.
