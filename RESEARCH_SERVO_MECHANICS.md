# Research: Servos and Mechanics to Tilt the Return Board

Question (issue #5): which servos and mechanics can tilt the **return board** about 15° in 25-40 ms? Compare fast digital servos with the torque the board needs, direct drive against a linkage, and ESP32 PWM output.

## Short Answer

- A **40x40 cm, 300 g board pivoted at its edge cannot be moved in time** by any hobby servo. It needs about 10-19 Nm, while the strongest fast servos give about 2.5-3 Nm.
- **Make the board light and pivot it at its centre (its centre of mass).** The board's moment of inertia sets the torque, so its height (the dimension across the tilt axis) and mass are the design parameters. Height counts squared.
- With a **40x25 cm, ~150 g board pivoted at the centre**, several brushless HV servos reach 15° in about 22-30 ms in the model below:
  - Savox SB-2271SG+ at 8.4 V, direct drive;
  - Savox SB-2267SG+ at 8.4 V, direct drive;
  - Savox SB-2272MG+ at 8.4 V with a 2:1 linkage.
- A full **40x40 cm board** works only if it weighs about 150 g, is pivoted at the centre, and uses the strongest servo (SB-2267SG+ or SB-2271SG+ at 8.4 V) with a small linkage reduction. The model then gives about 30 ms, with no margin.
- **Drive the servo at 333 Hz (the Savox spec allows 50-360 Hz), not 50 Hz.** At 50 Hz, waiting for the next pulse adds up to 20 ms. At 333 Hz it adds at most 3 ms.
- The ESP32 LEDC peripheral can produce this signal with plenty of resolution.
- The model is optimistic (see [Caveats](#caveats-and-unverified-points)). Plan for about 1.5x the modelled times until Phase 4 measures the real ones.

## 1. Servo Candidates (manufacturer data)

Torque is the rated (stall) torque. Speed is the no-load time for 60°. 1 kg·cm = 0.098 Nm.

| Servo | Voltage | Speed (s/60°) | Torque | Frame rate | Weight | Price | Source |
|---|---|---|---|---|---|---|---|
| Savox SB-2272MG+ (brushless) | 6.0 / 7.4 / 8.4 V | 0.045 / 0.032 / 0.028 | 5 / 7 / 10 kg·cm (0.49 / 0.69 / 0.98 Nm) | 50-360 Hz, dead band 3-5 µs | 66 g | not checked | [S1] |
| Savox SB-2271SG+ (brushless) | 6.0 / 7.4 / 8.4 V | 0.085 / 0.065 / 0.055 | 15 / 20 / 25 kg·cm (1.47 / 1.96 / 2.45 Nm) | 50-360 Hz, dead band 3-5 µs | 69 g | not checked | [S2] |
| Savox SB-2267SG+ (brushless) | 6.0 / 7.4 / 8.4 V | 0.10 / 0.08 / 0.065 | 18 / 25 / 32 kg·cm (1.77 / 2.45 / 3.14 Nm) | not stated | 57 g | €100.95 | [S3] |
| Savox SB-2265MG (brushless) | 6.0 / 7.4 / 8.4 V | 0.10 / 0.08 / 0.07 | 10 / 13 / 17 kg·cm (0.98 / 1.27 / 1.67 Nm) | not stated | page contradicts itself | €80.95 | [S4] |
| goBILDA 2000-0025-0004 "Super Speed" | 4.8 / 6.0 / 7.4 V | 0.055 / 0.043 / 0.035 | 4.0 / 4.7 / 5.4 kg·cm (0.39 / 0.46 / 0.53 Nm) | page gives 50 Hz only; dead band 4 µs | not checked | $36.99 | [S5] |
| Savox SB-2280SG (reference: high torque, slow) | 6.0 / 7.4 / 8.4 V | 0.17 / 0.14 / 0.12 | 40 / 50 / 60 kg·cm | not stated | 83 g | €127.95 | [S6] |

Notes on the table:

- The SB-2267SG+ page leaves the 6.0 V row unlabelled. Its 6.0 V values are inferred from their position on the page.
- The SB-2272MG+ and SB-2271SG+ datasheets also give:
  - travel of 100° for 1000-2000 µs, and about 130° for 900-2100 µs;
  - a 12-bit controller;
  - stall current of 6.0 / 7.4 / 8.4 A at 6.0 / 7.4 / 8.4 V.

  So the servo supply must deliver **about 8-9 A peaks** at 8.4 V, for example from a 2S LiPo or a strong 8.4 V regulator (BEC).
- Retailer listings disagree for some of these servos, for example on the SB-2272MG speed at 7.4 V and the SB-2290SG torque. The values above come from the manufacturer or distributor datasheet only.

## 2. Worked Estimate: Torque Needed

**Board model.** A flat, uniform plate tilting around a horizontal axis that runs along its 40 cm width. Call its other dimension the height h.

- Moment of inertia with the pivot at the centre: J = m·h²/12.
- With the pivot at one edge: J = m·h²/3, four times as much.
- A pivot at the edge also adds gravity torque, about m·g·(h/2)·sin θ (about 0.15 Nm for 300 g, h = 40 cm, θ = 15°), and the board is no longer balanced.

**Lower bound (ideal motor).** Use the fastest possible profile: accelerate for half the move, then brake for the other half.

- Torque needed: T = 4·J·θ / t².
- Peak speed reached: 2·θ / t, which is **17.5 rad/s for 15° in 30 ms**. A servo with no-load speed close to this cannot reach 30 ms at any torque.

| Board | J (kg·m²) | Torque for 15° in 30 ms | Torque for 15° in 40 ms |
|---|---|---|---|
| 40x40 cm, 300 g, centre pivot | 0.0040 | 4.7 Nm | 2.6 Nm |
| 40x40 cm, 300 g, edge pivot | 0.0160 | 18.6 Nm | 10.5 Nm |
| 40x40 cm, 150 g, centre pivot | 0.0020 | 2.3 Nm | 1.3 Nm |
| 40x25 cm, 150 g, centre pivot | 0.00078 | 0.91 Nm | 0.51 Nm |
| 40x25 cm, 150 g, edge pivot | 0.0031 | 3.6 Nm | 2.0 Nm |
| 40x20 cm, 100 g, centre pivot | 0.00033 | 0.39 Nm | 0.22 Nm |

**Servo model.** Each servo is modelled as a DC motor with a straight-line torque-speed curve:

- stall torque T_s and no-load speed ω₀ = 60° / (rated time per 60°);
- full drive until it must brake, then braking at T_s.

A simulation of this model gives the time to move 15° and stop.

**Linkage.** A linkage with ratio n (servo degrees per board degree):

- multiplies torque by n;
- divides speed by n;
- needs 15·n° of servo travel, which is within the 100° range for n up to 4.

**Modelled time for 15°, in ms** (direct drive; in brackets: best linkage ratio n and its time):

| Servo | 40x40, 300 g, centre | 40x40, 300 g, edge | 40x40, 150 g, centre | 40x25, 150 g, centre | 40x25, 150 g, edge | 40x20, 100 g, centre |
|---|---|---|---|---|---|---|
| goBILDA Super Speed @7.4 V | 91 (n=4: 55) | 179 | 64 (n=3: 44) | 41 (n=2.5: 32) | 80 | 28 |
| SB-2272MG+ @7.4 V | 80 (n=4: 49) | 158 | 57 (n=3: 39) | 36 (n=2.5: 29) | 70 | 24 |
| SB-2272MG+ @8.4 V | 67 (n=4: 42) | 132 | 48 (n=3: 33) | 30 (n=2: 24) | 59 | 20 |
| SB-2265MG @8.4 V | 54 (n=1.5: 48) | 104 | 40 (n=1.25: 38) | 28 | 48 | 22 |
| SB-2271SG+ @7.4 V | 50 (n=1.5: 45) | 95 | 37 (n=1.25: 35) | 26 | 44 | 20 |
| SB-2271SG+ @8.4 V | 44 (n=2: 39) | 85 | 33 (n=1.5: 31) | 22 | 40 | 18 |
| SB-2267SG+ @8.4 V | 40 (n=1.5: 38) | 76 | 30 (n=1.25: 30) | 22 | 36 | 19 |

What the table shows:

- **Pivot at the centre.** An edge pivot never fits 25-40 ms with a hobby servo.
- **Mass × height² is the main design parameter.** For about 30 ms with margin, keep J at or below about 0.001 kg·m². Examples:
  - h = 25 cm at 150 g or less;
  - h = 20 cm at 250 g or less;
  - h = 40 cm at 75 g or less.
- **High-speed, low-torque servos** (SB-2272MG+, goBILDA) need a reduction linkage (n about 2-4) for heavier boards. High-torque brushless servos (SB-2271SG+, SB-2267SG+) work best in direct drive or with a small reduction (n about 1-1.5).
- **Run the brushless HV servos at 8.4 V.** That is about 15-20% faster than 7.4 V.

**Direct drive or linkage:**

- **Direct drive** (board axle on the servo output spline, with a second bearing on the other side): no backlash beyond the gearbox, the simplest build, and the best choice for the high-torque servos. The servo must not carry the board's weight or the ball's impact loads alone. Use a shaft supported by two bearings and a coupling to the servo.
- **Linkage** (servo arm and push rod to a lever on the board, or a 2:1 belt or gear): matches a fast, low-torque servo to a heavier board, and the servo's resolution counts n times finer at the board. The cost is extra backlash and a non-linear angle mapping, which the calibration lookup in Phase 5 absorbs anyway.

## 3. PWM Frame Rate and ESP32 Output

**Frame latency.** A standard servo reads one pulse per frame. A new target therefore waits until the next frame starts, plus the pulse itself (about 1-2 ms):

| Frame rate | Period | Added latency |
|---|---|---|
| 50 Hz | 20 ms | 0-20 ms, plus the pulse; **too slow** for this budget |
| 333 Hz | 3.0 ms | 0-3 ms, plus the pulse; recommended |
| 360 Hz | 2.8 ms | the Savox maximum (50-360 Hz) [S1, S2] |

- The Savox SB-2271SG+ and SB-2272MG+ datasheets state a 50-360 Hz frequency range [S1, S2].
- The goBILDA page states only 50 Hz [S5]. **Unverified** whether it accepts 333 Hz, so do not plan on it.

**ESP32 LEDC** (Espressif ESP-IDF documentation [S7]):

- The LEDC peripheral generates hardware PWM. Each timer (0-3 per speed mode) sets the frequency and duty resolution.
- "The higher the PWM frequency, the lower the duty resolution which is available": 5 kHz still gives 13 bits. At 333 Hz a 14-bit or higher resolution is therefore available.
- At 14 bits the step is about 3003 µs / 16384 ≈ 0.18 µs. The servo's dead band is 3-5 µs [S1, S2], about 0.3-0.5° of servo travel at 10 µs/°, so the ESP32 is far from being the limit.
- "The new LEDC parameters don't take effect until the next PWM cycle" after `ledc_update_duty()` [S7]. This is the frame latency from the table above.
- Do **not** use the LEDC hardware fade for servo moves:
  - a duty change is not possible while a fade is running;
  - a fade cannot be stopped early;
  - its timing can be off by up to 2x [S7].

  Send the final pulse width directly and let the servo's own controller move at full speed.
- **Idea, unverified:** restart the LEDC timer (`ledc_timer_rst`) when a command arrives, so the new pulse starts at once instead of waiting up to 3 ms. Whether this glitches the pulse at the moment of the restart has not been checked. At 333 Hz the gain is small, so it is not needed.
- The ESP32 also has an MCPWM peripheral, which is an alternative. Not researched here, because LEDC is enough.

## 4. Alternatives if Servos Fall Short

These are only roughly assessed from engineering knowledge, not from datasheets (**unverified**):

- **BLDC/gimbal motor with an encoder and field-oriented control (FOC)**, for example a SimpleFOC or ODrive-class driver:
  - **pros:** direct drive with no gearbox backlash, controllable acceleration profile, closed loop on a real encoder;
  - **cons:** gimbal motors give only about 0.1-0.5 Nm, so they suit only a very light board. Larger outrunners with ODrive-class drivers reach several Nm but need tuning, a higher supply voltage and more work.

  This is the best path if a heavier, stiffer board is needed. It is also the most work.
- **Stepper (NEMA 17/23) with a driver:**
  - **pros:** about 0.4-2 Nm holding torque and position control without feedback;
  - **cons:** torque falls with speed, a large rotor inertia, the risk of losing steps on ball impact, and ringing at the end of a fast move.

  Not attractive for 25-40 ms moves.
- **Solenoid or pneumatic:** two end positions only, no continuous tilt angle. Useful only if steering is reduced to two or three fixed angles. Not recommended.
- **Reduce the move instead of speeding it up:** pre-position the board from the previous shot or a running average (already in Phase 7), so the typical move is much smaller than 15°. Time grows roughly with the square root of the angle when the move is limited by acceleration.

## 5. Recommendation

1. Design for a **centre-pivoted board with J ≤ ~0.001 kg·m²**, for example 40x25 cm at 150 g or less (foam-core or carbon/foam sandwich, or thin plywood). Two bearings carry the axle.
2. **First choice: Savox SB-2271SG+ at 8.4 V, direct drive**, at 333 Hz from ESP32 LEDC. Modelled at about 22 ms; plan for about 35 ms.
   - **Alternative:** SB-2267SG+ for more torque.
   - **Alternative:** SB-2272MG+ with a 2:1 linkage.
3. Power the servo from an 8.4 V supply that can deliver at least 8 A peaks, with the ground shared with the ESP32.
4. Measure the real 15° time in Phase 4 with the 240 fps camera, then adjust the board mass or height, or the linkage ratio.

## Caveats and Unverified Points

- **The model is optimistic.**
  - It assumes the servo delivers stall torque while accelerating and braking.
  - It ignores the servo's own rotor and gear inertia, the effect of its internal controller (soft start, PID overshoot and settling), current limiting and supply sag.
  - "Speed per 60°" is a no-load rating.
  - Real 15° times will be longer, maybe 1.3-2x. **Must be measured** (Phase 4).
- **Settling** (the board stops ringing within ±0.5°) is not modelled. A light, stiff board on a direct-drive axle helps.
- **Rebound quality against board mass:** a lighter board on a geared servo may return the ball less consistently than a heavy, rigid board. The ball (2.7 g) is much lighter than even a 100 g board, but stiffness and damping of the surface matter. Not researched; test in Phase 4/5.
- **Ball impact on the servo gearbox:** short impact loads through the board. A centre pivot and an axle supported by two bearings reduce the load on the gearbox.
- **Prices** are from the manufacturer shop where given; others were not checked.
- **goBILDA at 333 Hz:** not confirmed.
- **Frame rates of the SB-2265MG and SB-2267SG+:** their pages do not state one.

## Sources

- [S1] Savox SB-2272MG+ datasheet (via UK distributor CML): https://www.cmldistribution.co.uk/product/SAV-SB2272MG+/files/SAV-SB2272MG+%20Data%20Sheet.pdf
- [S2] Savox SB-2271SG+ datasheet (via CML): https://www.cmldistribution.co.uk/product/SAV-SB2271SG+/files/SAV-SB2271SG+%20Data%20Sheet.pdf
- [S3] Savox SB-2267SG+ product page: https://www.savox-servo.com/en/product/SB-2267SGplus/savox-servo-sb-2267sg-digital-high-voltage-brushless-motor-steel-gears
- [S4] Savox SB-2265MG Black Edition product page: https://www.savox-servo.com/en/product/SB-2265MGB/savox-servo-sb-2265mg-black-edition-digital-high-voltage-brushless-motor-metal-gears
- [S5] goBILDA 2000 Series Dual Mode Servo (25-4, Super Speed): https://www.gobilda.com/2000-series-dual-mode-servo-25-4-super-speed/
- [S6] Savox SB-2280SG product page: https://www.savox-servo.com/en/product/SB-2280SG/savox-servo-sb-2280sg-digital-high-voltage-brushless-motor-steel-gears
- [S7] Espressif ESP-IDF, LED Control (LEDC), ESP32: https://docs.espressif.com/projects/esp-idf/en/stable/esp32/api-reference/peripherals/ledc.html
- The torque estimates and simulated times are this note's own calculation from the figures above. The model is described in section 2.
