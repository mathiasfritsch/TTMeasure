# Project Context: Table Tennis Ball Measurement for Return-Board Control

## Goal
Measure the speed, direction and spin of a table tennis ball fast enough to drive a servo on a return board.
The servo tilts the board along one axis:
- Strong topspin and/or high speed: the board angle is set so that the ball returns **lower**.
- Less topspin and/or lower speed: the board angle is set so that the ball returns **higher**.

## Constraints and Inputs (given by user)
- Platform: a smartphone app (**iPhone 13**, high-speed camera). If heavy computation is needed, it may call an API on a powerful machine.
- Latency: the measurement must be fast, because the result drives the servo before the ball reaches the board.
- Balls: **Spinsight balls** (commercial, 40+ mm, 3-star, with a patented dot pattern). No self-made stencil balls. The dot layout (count, positions, color) is not published.
- Lateral corridor: the return board is **40 cm wide**, so the ball moves sideways only within a small area.
- Direction: only the **vertical component (z axis / height)** matters. Sideways direction is irrelevant.
- Spin: the ball **always has topspin**.

## Repositories in Workspace
- `spindoe/`: spin estimation from dotted balls (SpinDOE, Apache-2.0).
- `tabletennis-spin-impacts/`: EKF trajectory and spin model with impact (bounce) model (MIT).
- `UpliftingTableTennis/`: monocular 3D trajectory and spin from broadcast-style video (GPL-3.0).

## Validation Results
- **spindoe is the core for spin.** It works on 60x60 ball crops (lightweight), needs at least 4 valid frames. Its dot detector and geohasher are built for spindoe's own stencil pattern (`spindoe/cad/ref_pattern.csv`). With Spinsight balls, the reference pattern has to be replaced with the 3D dot positions of the Spinsight ball, and the dot detector probably needs retraining.
- **Spinsight proves feasibility:** its own app measures up to 150 rev/s with an iPhone 13 and these balls (processing in its datacenter). It has no API or data export, and it needs a standard table setup, so it cannot drive the servo. It is still useful as a reference measurement for validation.
- **tabletennis-spin-impacts is optional.** Use it only if the ball bounces on the table between the measurement area and the board (bounce model).
- **UpliftingTableTennis is not needed.** It is heavy, processes whole rallies offline, and is GPL-3.0.
- **No repo measures speed or vertical angle.** That part must be added: background subtraction or color threshold, then a line/parabola fit.

## Derived Design Decisions
- **Camera:** side view, looking along the lateral axis. The topspin axis points toward the camera, and the vertical plane of flight is visible.
- **Capture:** custom AVFoundation app, 240 fps at 1080p, fixed short exposure (about 1/2000 to 1/4000 s), strong lighting.
- **Scale:** with about 1 m field of view, the ball is about 75 px wide, and about 16 frames are captured over 1 m at 15 m/s.
- **Vertical angle:** the ratio of vertical to horizontal velocity, so no depth correction is needed. Absolute speed needs correction from the ball's apparent size in the image.
- **Spin:** only the topspin component (around the lateral axis) is needed. Sidespin is ignored.
- **Spin direction known (always topspin):**
  - The unwrap direction in `spin_regressor.py` can be fixed instead of estimated, which allows up to almost 360° per frame (about 240 rev/s theoretical at 240 fps).
  - Backspin or near-zero results are outliers.
- **Simpler alternative to spindoe:** 2D in-plane dot rotation tracking. Validate it against spindoe. It needs no reference pattern, so it works with Spinsight balls without mapping their dot layout. This makes it a strong first choice.
- **Control:** servo angle = f(horizontal speed, vertical angle, amount of topspin), as a calibrated lookup table. Pre-position the servo using the previous ball.
- **Transport:** phone to ESP32 (servo) via BLE or Wi-Fi UDP.

## Pipeline Phases
1. Phone detects and crops the ball and computes speed and vertical angle. It sends small crops (a few KB) to a server running spindoe.
2. Port the dot detector to CoreML and port the geohasher and spin regression to Swift for fully on-device processing.

## Time Budget
| Step | Time |
|---|---|
| Ball flight to the board | about 150-300 ms |
| Observation (0.5-1 m) | about 40-70 ms |
| Compute | about 10-30 ms |
| Transmission | about 10-30 ms |
| Servo movement (about 15°) | about 25-40 ms |

## Known Gaps in spindoe
- Pattern mismatch: `ref_pattern.csv` and the trained `spindoe.ckpt` are for spindoe's stencil, not for Spinsight balls. A Spinsight reference pattern (3D dot positions on the unit sphere) must be measured, for example from photos of a ball in several known orientations.
- The dot detector likely needs fine-tuning on iPhone images (`train_dotdetector.py`).
- Hard-coded relative path `../cad/ref_pattern.csv`. `SpinDOE` forces `use_gpu=True`, which requires CUDA.
- It has a folder-based image input. An API wrapper around `SpinDOE.estimate(t, imgs)` is needed.
- The spin sign hack in `spin_regressor.py` must be verified once during calibration.
