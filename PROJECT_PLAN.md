# Project Plan: Table Tennis Ball Measurement for Return-Board Control

See [PROJECT_CONTEXT.md](PROJECT_CONTEXT.md) for requirements and design decisions.

Approach: remove the biggest risks first (image quality, spin accuracy) **offline on a PC**. Build the real-time app only once the measurement works.

## Phase 0: Prerequisites
- [ ] Mac with Xcode plus a free Apple ID (enough for your own iPhone; the app must be reinstalled every 7 days). Only needed from Phase 6, or in Phase 1 if no existing app is good enough.
- [ ] PC or server with an NVIDIA GPU for spindoe (or adapt spindoe to run on CPU).
- [ ] Python environment for spindoe: torch, pytorch-lightning, opencv, scipy, numpy.
- [ ] Buy Spinsight balls (3-pack 10 EUR, 24-pack 65 EUR at spinsight.com/shop). Optional: the Spinsight app as a reference spin measurement.
- [ ] Hardware: ESP32 board, a fast digital servo (about 0.05-0.1 s per 60°), power supply, a mount for the board.
- [ ] Lighting: LED floodlights (target: several thousand lux on the flight area).

## Phase 1: Capture Feasibility (highest risk)
**Question:** are the dots sharp enough at 240 fps on the iPhone 13?
- [ ] Record with existing apps first:
  - built-in Camera app in Slo-mo mode (240 fps, automatic exposure only) under very strong light;
  - Blackmagic Camera (free, manual shutter, but at most 120 fps) to test how sharp the dots get with a fixed short exposure.
- [ ] If neither is good enough: build a minimal AVFoundation test app (1080p at 240 fps, fixed exposure 1/2000-1/4000 s, fixed focus, recording to file).
- [ ] Mount the camera at the side of the flight corridor, about 1 m field of view, with a static background.
- [ ] Record about 50 topspin shots at different speeds and amounts of spin.
- [ ] Check: ball about 60-80 px wide, dots visible, little blur, at least 8 frames per shot.

**Exit:** dots clearly visible in at least 80% of the frames. If not, add more light, shorten the exposure, or move the camera closer.

## Phase 2: Offline Spin Measurement
- [ ] Make spindoe usable:
  - make the GPU optional;
  - fix the relative path `../cad/ref_pattern.csv`;
  - add a function that takes a list of (timestamp, crop) pairs.
- [ ] Write a script that reads a video, finds the ball, crops 60x60 around it and stores the timestamps.
- [ ] Build the 2D in-plane dot rotation tracker first (it needs no reference pattern).
- [ ] For spindoe: map the Spinsight dot layout into a new `ref_pattern.csv` (photograph a ball in several known orientations), and retrain or fine-tune the dot detector on Spinsight crops.
- [ ] Run spindoe on the recorded shots. Check the success rate per frame and per shot.
- [ ] If the success rate is low: label about 200-500 crops and fine-tune the dot detector (`train_dotdetector.py`).
- [ ] Fix the unwrap direction to topspin in `spin_regressor.py`. Verify the spin sign once.
- [ ] Build a reference value: count the rotation of the ball logo by hand over several frames for about 20 shots, and/or measure the same shots with the Spinsight app.
- [ ] Compare the 2D tracker against spindoe and the reference.

**Exit:** topspin error within ±10% of the reference, and a valid result for at least 90% of shots. Decide: spindoe or the 2D tracker.

## Phase 3: Offline Speed and Vertical Angle
- [ ] Camera calibration: lens parameters (checkerboard) and the pixel-to-metre scale in the flight plane (a marker of known size).
- [ ] Ball detection: background subtraction or color threshold, then centroid and diameter.
- [ ] Fit a parabola (or a line) per shot to get horizontal speed, vertical speed and vertical angle.
- [ ] Correct for distance from the camera using the ball's apparent diameter (the board allows ±20 cm sideways).
- [ ] Validate by rolling or dropping balls with known speed, or by comparing with a manual measurement on video.

**Exit:** speed error within ±5%, vertical angle error within ±2°.

## Phase 4: Servo Hardware and Latency
- [ ] Mount the servo on the return board, one tilt axis, with a defined zero angle.
- [ ] ESP32 firmware: receive a target angle over BLE or UDP and drive the servo with PWM.
- [ ] Measure latency: from sending the command to the board reaching its position (use the 240 fps camera as a timer).
- [ ] Define the angle range and limits mechanically and in software.

**Exit:** command-to-position time of 50 ms or less for a typical 15° move.

## Phase 5: Building the Control Lookup
- [ ] Use the offline pipeline to measure (speed, vertical angle, topspin) for a range of shots.
- [ ] Set the board angle by hand for each shot class until the ball returns to the target height.
- [ ] Fill a lookup table or fit a simple formula: servo angle = f(speed, vertical angle, topspin).
- [ ] Optional: check against a physics model, or use the bounce model from tabletennis-spin-impacts if the ball bounces before the board.

**Exit:** with the angle set offline from the table, returns hit the target in at least 80% of cases.

## Phase 6: Real-Time Pipeline (hybrid)
- [ ] iPhone app:
  - live 240 fps capture;
  - ball detection on the phone, limited to the corridor area;
  - crops plus timestamps;
  - speed and vertical angle on the phone.
- [ ] Server: spindoe (or the 2D tracker) behind a small HTTP or UDP API on the local network.
- [ ] Trigger: start measuring when the ball enters the field of view. Send as soon as N valid frames are available (start with N = 8).
- [ ] Control: the phone or server computes the servo angle and sends it to the ESP32.
- [ ] Log every shot (timestamps, values, angle) for tuning.
- [ ] Measure end-to-end latency from the ball entering the view to the servo reaching its position.

**Exit:** end-to-end time of 120 ms or less, with the servo in position before the ball reaches the board.

## Phase 7: Optimization (only if latency is too high)
- [ ] Convert the dot detector to CoreML. Port the geohasher and spin regression (or the 2D tracker) to Swift.
- [ ] Pre-position the servo using the previous shot or a running average.
- [ ] Reduce the number of frames needed (send results earlier, refine later).
- [ ] Look at the iPhone 13 capture pipeline delay (buffer size, processing on a dedicated queue).

## Phase 8: Integration and Tuning
- [ ] Long sessions with several players or speeds. Check robustness to lighting, ball wear and missing frames.
- [ ] Fallback when a measurement fails: keep the last angle or use a default angle.
- [ ] Simple UI on the phone: live values, servo angle, calibration mode.

## Risks and Mitigations
| Risk | Impact | Mitigation |
|---|---|---|
| Motion blur or too little light | Spin cannot be measured | Floodlights, shorter exposure, dots with high contrast |
| Dot detector does not generalize to iPhone images | Low success rate | Fine-tune with your own labeled crops; fall back to the 2D tracker |
| Total latency too high | Servo too late | Hybrid, then on-device processing; pre-position the servo; faster servo |
| Spin over about 240 rev/s (or 120 rev/s without the fixed direction) | Wrong spin values | Fixed topspin direction; check the measured range in Phase 2 |
| iOS live capture adds delay | Less time budget | Measure in Phase 6; process frames in the capture callback, no recording |
| Spinsight dot layout unknown or hard to map | spindoe unusable without retraining | Use the 2D tracker; map the layout from photos only if spindoe is needed |
| Ball bounces before the board | Spin and speed change | Measure after the bounce, or use the bounce model |

## Milestones
1. **M1:** sharp dotted-ball frames at 240 fps (end of Phase 1).
2. **M2:** offline measurement of spin, speed and angle validated (end of Phases 2-3).
3. **M3:** servo plus lookup table working with offline values (end of Phases 4-5).
4. **M4:** closed loop in real time (end of Phase 6).
5. **M5:** robust everyday use (Phases 7-8).
