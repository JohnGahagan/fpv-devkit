# Stage 04: Radio and link

Date: 2026-11-25

Status: in progress.

## What I did

The RadioMaster Pocket arrived. I paired it with the drone:

1. Checked the EdgeTX and ExpressLRS versions on the radio. They are in the firmware versions table in [`hardware.md`](../hardware.md#firmware-versions).
2. Calibrated the sticks.
3. Bound the radio to the drone's receiver: `bind_rx` in the Betaflight CLI, then [Bind] on the radio.
4. Verified the stick channels in Betaflight's Receiver tab.

The receiver settings, the radio models and the stick check results are in the radio link section of [`hardware.md`](../hardware.md#radio-link).

## What I learned

- **There's more than one way to bind.**
  A receiver can be paired by power-cycling it three times and pressing Bind on the radio, by a binding phrase set on both sides, or from Betaflight's CLI.
  I used `bind_rx` in the CLI and then pressed [Bind] on the radio, and that's what worked.
- **Binding only happens once.**
  The receiver saves the radio's ID ("Bind Storage: Persistent"), so after a power-off it reconnects on its own.
  It doesn't pair again; it just recognizes the same radio.
- **The radio's controls.**
  In Mode 2 the left stick is throttle (up/down) and yaw (left/right), and the right stick is pitch (up/down) and roll (left/right).
  The switches on top send channels 5 to 8, which the drone uses for arm, flight mode, turtle mode and the beeper (see the [AUX switches](../hardware.md#aux-switches) table).
  The Channels monitor shows which switch moves which channel.
- **There are a lot of safety features.**
  - Throttle has to be all the way down before it will arm.
  - It won't arm while it's plugged into the PC. Betaflight keeps a list of reasons it refuses to arm ("arming disable flags"), shown by `status` in the CLI. (To check: which flag shows up on USB.)
  - I thought it had to be sitting level to arm, but BetaFPV's manual says this drone is set to arm at any angle, so it must never be armed in my hand. (To check: `get small_angle` in the CLI.)
- **The battery has a holder under the frame,** so it sits snug and centered instead of hanging by its wire, which would make the drone tip.
- **The battery is one of the heaviest parts.**
  The drone is about 21 g without it. My 480 mAh battery stores about 1.8 Wh (0.48 Ah x ~3.8 V).
  A bigger battery stores more energy but adds weight, and the motors then spend more power just holding that weight up, so flight time grows slower than battery size.
  That trade-off between capacity, weight and current is one of the main limits in small drone design.

## What failed and how it was fixed

1. **"Modules / RX version" didn't show the ExpressLRS version.**
   It showed a status line (`100 Hz ... Err`), not the version.
   Fix: the version is at the bottom of SYS > Tools > ExpressLRS. The radio is on 3.3.1.
2. **I tried to connect the radio to the drone with a USB-C cable.**
   That doesn't work. They only talk to each other over the air with ExpressLRS.
   USB is for connecting each one to a computer.
3. **Switching radio models broke the connection.**
   The link worked on the `FPV DRONE` model. After switching to `POCKET`, the ExpressLRS screen got stuck on "Loading..." and then stopped showing a connection.
   The active model controls whether the radio's ExpressLRS module is even on.
   Lesson: stay on the model the link was set up on.
   Unresolved at time of writing (see the questions below).

## Still to do

- Confirm the arm switch (CH5) and the Angle position (CH6 at -100) in the Channels monitor.
- Props-off failsafe test: the motors must stop within about 1.5 s when the radio is switched off.
- Enable telemetry.
- Update EdgeTX and ExpressLRS later.

## Questions I still have

- What does `get small_angle` return, and why did BetaFPV set it that way?
- Which arming disable flag blocks arming over USB?
- Why did the POCKET model lose the connection when the pairing is stored in the module, not the model?
- What ExpressLRS version is the drone's receiver on?
- What exactly happens in a failsafe, and how fast do the motors stop?
