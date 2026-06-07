# FLL Team 70541 – SPIKE Prime Robot (Pybricks)

Pybricks MicroPython code for the FIRST LEGO League competition robot built on the LEGO SPIKE Prime hub.

---

## Hardware Configuration

| Component | Port |
|---|---|
| Left drive motor | F (CounterClockwise) |
| Right drive motor | B |
| Left attachment motor | E |
| Right attachment motor | A |
| Left color sensor | C |
| Right color sensor | D |
| Wheel diameter | 56 mm |
| Axle track | 80 mm |

Gyro-assisted drivebase (`use_gyro(True)`) is enabled for straight-line correction.

---

## Files

| File | Description |
|---|---|
| `Team70541_042626_Final.py` | Original competition code |
| `Team70541_042626_v2.py` | v2 with navigation optimizations (see below) |

---

## Run Map

| Run | Missions |
|---|---|
| run1 | 9, 10 |
| run2 | (active variant) |
| run3 | 8, 13 |
| run4 | 11 |
| run5 | 1, 2 |
| run6 | 12, 15, 11 |
| run7 | 14 |
| run8 | 3, 4, 13, 15 – Version 1 |
| run9 | 3, 4, 15 – Version 2 |

Runs are selected with LEFT/RIGHT buttons and launched with CENTER. The hub matrix display shows the run number (1–9).

---

## v2 Navigation Optimizations

### New Helper Functions

#### `straightto(heading, distance)`
Combines `turnto()` + `drivebase.straight()` into a single atomic call. Ensures the robot always corrects to an absolute heading before driving, preventing small turn errors from compounding across multi-step sequences.

```python
straightto(-45, 485)  # turn to -45° absolute, then drive 485 mm
```

#### `arc_to_heading(radius, target_heading)`
Replaces relative-angle arcs with absolute-heading arcs, the same class of improvement that `turnto()` provides for point turns. The arc angle is computed from the current IMU heading at call time.

```python
arc_to_heading(30, -165)  # arc with radius 30 mm until heading reaches -165°
```

#### `wall_reset(angle, drive_time)`
Mid-run position re-anchor. Drives backward unregulated into a known wall, then calls `resetangles()` to zero both the IMU heading and encoder odometry. Used in long runs where position drift accumulates.

```python
wall_reset(0, 1500)  # drive backward for 1500 ms, then reset heading to 0°
```
> Tune `drive_time` so the robot reliably contacts the wall from its expected position before the call.

#### `battery_speed(base_speed)`
Scales a target speed proportionally to compensate for battery voltage drop during a match. Nominal voltage is 8000 mV; a depleted pack at ~7000 mV returns ~114% of the base speed, maintaining consistent motor torque and timing.

```python
motorattachmentright.run_angle(speed=battery_speed(4000), rotation_angle=-590)
```

#### `home_motor(motor, speed)`
Drives an attachment motor at low duty (`duty_limit=40`) until it stalls against a physical hard stop, then resets the angle to 0. Guarantees a consistent starting position regardless of where the motor ended up after the previous run.

```python
home_motor(motorattachmentleft)   # find hard stop, reset to 0°
home_motor(motorattachmentright)
```
> Requires a physical hard stop in the **negative** direction. Flip the speed sign (`home_motor(motor, -200)`) if your attachment's hard stop is in the positive direction.

#### `drive_until_color(speed, threshold)`
Drives forward until either color sensor reads below the reflection threshold (black line detected), then brakes. Replaces fixed-distance drives to a line marker with sensor-gated stops that are robust to small starting position variation.

```python
drive_until_color(150)  # drive at 150 mm/s until black line detected
```

---

### Changes Per Run (v2 vs Final)

| Run | Changes |
|---|---|
| **run1** | `home_motor` both motors at start; `turnto(-45)` + `straight(485)` → `straightto(-45, 485)`; `battery_speed` on all 5 attachment motor calls |
| **run2** | `turnto(30)` + `straight(-30)` → `straightto(30, -30)`; settings moved before final return; `turnto(-2)` + `straight(-730)` → `straightto(-2, -730)`; `battery_speed` on 4000 and 500 speeds |
| **run3** | `home_motor` both motors at start; `battery_speed` on all 6 attachment calls; `wall_reset(0, 1500)` added after `straight(-250)` to re-anchor before second mission leg; `turnto(-90)` + `straight(609)` → `straightto(-90, 609)`; `turnto(-110)` + `straight(950)` → `straightto(-110, 950)`; `battery_speed` on left attachment motor calls |
| **run4** | `home_motor(motorattachmentright)` at start; `turnto(-30)` + `straight(850)` → `straightto(-30, 850)`; `battery_speed` on 5000 and 1000 speeds |
| **run5** | `turnto(-46)` + `straight(175)` → `straightto(-46, 175)`; `turnto(-90)` + `straight(225)` → `straightto(-90, 225)`; `arc(30, -75)` → `arc_to_heading(30, -165)`; `battery_speed(500)` on right attachment |
| **run6** | `battery_speed` on all 3 attachment motor calls (200, 900, 900) |
| **run7** | No changes (drivebase only, no attachment motors) |
| **run8** | `battery_speed` wrapped on all 6 `vertical_lift` speed arguments (400, 150, 250, 800, 800, 900) |
| **run9** | `battery_speed` wrapped on all 4 `vertical_lift` speed arguments (800, 150, 250, 950) |
