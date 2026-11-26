# Stage 04: Radio and link

Date: 2026-11-25

Status: in progress.

## What I did

The RadioMaster Pocket arrived. I paired it with the drone:

1. Checked the EdgeTX and ExpressLRS versions on the radio. They are in the firmware versions table in [`hardware.md`](../hardware.md#firmware-versions).
2. Calibrated the sticks.
3. Bound the radio to the drone's receiver, using `bind_rx` in the Betaflight CLI to put the receiver into bind mode.
4. Verified the stick channels in Betaflight's Receiver tab.

The receiver settings, the radio models and the stick check results are in the radio link section of [`hardware.md`](../hardware.md#radio-link).

## What failed and how it was fixed

1. **"Modules / RX version" didn't show the ELRS version.**
   It shows a status line (`100 Hz ... Err`), not the version.
   Fix: the version is at the bottom of SYS > Tools > ExpressLRS.
2. **The radio and drone can't be connected with a USB cable.**
   They only talk over ExpressLRS.
3. **After switching the radio to the POCKET model, the ExpressLRS screen stopped showing a connection.**
   Lesson: the active model matters. Stay on the model the link was set up on (`FPV DRONE`).
   Unresolved at time of writing.

## Still to do

- Confirm the arm switch (CH5) and the Angle position (CH6 at -100) in the Channels monitor.
- Props-off failsafe test: the motors must stop within about 1.5 s when the radio is switched off.
- Enable telemetry.
- Update EdgeTX and ExpressLRS later.
