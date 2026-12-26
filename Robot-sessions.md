Time on the real robot is short (one battery, about 30 minutes, until the [bench supply](Power-supply) is in), so
it is spent on sessions prepared in advance: `robot/session.py` walks through the steps one by one, says how to set
the robot up for each, and saves everything into one folder.

## Before: check it in the model

`robot/sim_robot.py` runs the robot's scripts unchanged on the Mac against the MuJoCo model, in real time, through a fake
Hiwonder board (servos, IMU, battery) and a fake I2C bus with the sonar, in an arena of the [flat world](Flat-world):

    python robot/sim_robot.py robot/wander_robot.py gaits/wander1.npz gaits/omni3.npz 30
    yes '' | python robot/session.py --sim --only wall-1,forward-to-wall,wander-1

`robot/live_brain.py` runs a flat world's brain on the Mac and drives the robot's body (`robot/body_server.py`) over
TCP. `robot/fake_body.py` stands in for the body: it stands still with one tag straight ahead, its plate under the
robot. A brain that learnt with chargers that run dry lies down and charges until the plate empties and goes dark, then
gets up, the tag still putting its pose right
([#56](https://github.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/issues/56)):

    python robot/fake_body.py --port 5917 --tag 7 &
    python robot/live_brain.py runs/exp132-PWF8DKCRSMT-s1/champion.npz --robot 127.0.0.1 --port 5917 --seconds 100

A brain that learnt with the camera's wall ranges (`camera_walls`) gets them from the robot's camera: with each
decision, once a second, `live_brain.py` asks the body for its latest frame (a JPEG of about 35 kB) and finds the floor
on the Mac (SegFormer-b0 with the colour model near the claws, as
[tested](#the-learned-floor-on-the-films-it-has-not-seen-2026-12-20); 0.03 s a frame), leaving the Pi's gait loop
alone. `fake_body.py --film` sends a film's frames instead: on stop-1.5-turned the brain's middle ray reads 1.51 m (the
wall 1.48 m), each of the seven rays' medians within 1 cm of the film's own (`eyes_video.rays` on all its frames). The
ranges were measured with the arm at `session.CAMERA_POSE` (the camera 0.39 m high, 16.9° down), so the body must hold
it there: `body_server.py gaits/omni5.npz arm=550:91:450` (without it only the wrist moves, to 260). Whether the
plate's tag then stays in view as the robot docks is for the next session on the robot.

    python robot/fake_body.py --port 5918 --film robot/captures/ranges-20261219/stop-1.5-turned.npz &
    python robot/live_brain.py runs/exp132-PWF8DKCRSMT-s1/champion.npz --robot 127.0.0.1 --port 5918 --seconds 30

## On the robot

    robot/deploy.sh pi@<robot's address>        # the scripts, spider/ and the gaits into ~/brain
    ssh pi@<robot's address>
    cd brain && python3 session.py              # --list shows the steps, --from STEP resumes

At each step: Enter runs it, `s` skips, `q` quits; after it, Enter goes on, `r` repeats, `n` adds a note. Before each
step that moves the servos it reads the battery and warns below 11.3 V. Ctrl-C stops a walk; the robot lies down and the
log is kept. At the end `python3 shutdown.py` powers the Pi off.

## After

Copy `~/brain/sessions/<date-time>/` into `robot/captures/` and

    python robot/session_report.py robot/captures/<folder>

prints the results as tables for the wiki.

## Session 0: the overhead camera and omni3 (2026-12-09)

What could be done with no walls, poles or tags, the robot driven from the Mac over ssh and filmed by the
[overhead camera](https://github.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/blob/master/AGENTS.md) (about
1.04 mm a pixel, 2.0 × 1.1 m of floor). Data, the step script and the tracker: `robot/captures/stand-20261209/`; the
recorder: `robot/overhead_rec.swift`. Battery 11.74 V at the start, 12.10 V at the end.

| Step | Real | Model |
|---|---|---|
| forward, 4 s | 0.97 m (0.24 m/s, with the start), yaw 5° (gyro) | 0.195 m/s |
| back, 4 s | 0.81 m (0.20 m/s; between the frames before and after) | 0.168 m/s |
| turn left, 8 s | 254° (31.7 °/s, gyro; the video agrees), 2 cm drift | 29 °/s |
| turn right, 8 s | 243° (30.4 °/s), 3 cm drift | 29 °/s |
| sideways right, 4 s | 0.35 m (0.088 m/s), yaw −4° | 0.088 m/s |
| sideways left, 4 s | 0.39 m (0.098 m/s), yaw 0° | 0.088 m/s |
| tread in place, 10 s | 8 cm drift, yaw 4° | 0 |

- **omni3 walks on the robot**, its first time: straight, turning and sideways as commanded. Against MuJoCo replaying
  the same walks with the same script (`robot/sim_robot.py robot/walk_brain.py gaits/omni3.npz 4 ahead=0 aside=-1`
  and so on; mind that ahead is 1 unless given), start to end, the camera's distances divided by 1.08 (the lens is
  1522 mm above the floor, the body walks about 10 cm above it in the model):

  | Walk | Real | MuJoCo | Real / MuJoCo |
  |---|---|---|---|
  | forward 4 s | 0.90 m | 0.74 m | 1.22 |
  | back 4 s | 0.75 m | 0.66 m | 1.14 |
  | sideways right / left 4 s | 0.33 / 0.36 m | 0.33 / 0.35 m | 1.0 |
  | turn left / right 8 s (gyro) | 254 / 243° | 228 / 225° | 1.10 |

  The flat world walks at the real speeds since commit 95c6eed (0.235, 0.19, 0.088 m/s, 31.5° a second), under which
  forage2 falls from 2.62 to 1.42 (nominal) and from 2.27 to 0.95 (robust), wander2's robust score from 1.70 to 0.47:
  the brains are being evolved again.

  Why faster: the model's servos are too slow, see session 0b below. Its hips do not swing more: an earlier reading
  of the log had the reads and the commands swapped.
- **The sonar works**: a hand at 0.25 m read 265 mm (sd 24, one read 499), the value changes 13.5 times a second, a
  read takes 0.54 ms. Facing the open room it read 65535 (no echo) every time, lying and walking.
- **Servo temperatures**: at the start 36–39 °C except servos 6 and 12 at 27 °C (probably not "warm already": after boot the SDK holds the legs in its stance and pushes the arm into a pose it cannot reach, see the heat session of 2026-12-09); after
  the walks (about 50 s of walking in 7 min) 32–37 °C, after 3 min lying 31–35 °C. Servos 6 and 12 warmed from 27 to
  32 °C while the rest cooled: walking this little does not heat them; a fatigue drive needs longer walks.
- **The heading can't be read from the silhouette**: the six legs make it look the same turned by 60°, and tracking
  it flipped between runs; the gyro gave the turns. A marker on the robot's back is needed.
- The video of `back` stopped after 5 s (the camera dropped the recording); `forward` began with a person in the frame,
  so the tracker only looks near where the robot was.

## Session 0b: side camera and servo steps (2026-12-09)

The camera on the floor about 1.5 m from the robot, a white sheet behind it. Data, the test and the analysis scripts:
`robot/captures/side-20261209/` (commit 15c47d4). Steps: omni3 treading in place, forward and sideways filmed from the
side, `servo_step.py` (each joint of a lifted leg stepped by 20° in the air, then all femurs and all coxas by 10° on
the floor, reading one servo as fast as it answers). Replay in MuJoCo:
`robot/captures/side-20261209/analysis/combo.sh KP TAU S60 TAG DELAY MU TQ`.

- **The real servo**: about 35 ms dead time, then about 180 °/s, then τ ≈ 0.03 s; a 20° step reaches 90 % in about
  140 ms, the model's (τ 0.14) in about 325 ms. τ 0.14 was fitted on the SDK gait, whose long move times hid the speed.
- **With the real servo MuJoCo walks as far as the robot** forward (0.90 m) and turning (262° against 254°); back
  0.89 against 0.75.
- **Under load the servos are about 2.5 times weaker than their datasheet**: the femurs lift the body to 63 % in about
  290 ms; the model does it in 117 ms at 1.96 N·m and in about 326 ms at 0.8 N·m. At 0.8 sideways falls from 0.52 to
  0.44 m; at 0.6 it would match, but a lifted leg then sags, which the robot does not do.
- **Sideways stays about 25 % too fast** (0.42–0.46 against 0.33–0.36 m). In sideways the real coxa reads about half
  its command and the femur about 0.4, while the model's coxa and tibia overshoot theirs. Not the cause: stiffer
  servos, friction 0.3–0.5, a speed–torque curve, joint damping. Next: a loaded coxa/tibia step on the bench.
- Issue [#11](https://github.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/issues/11) has the tables and the
  proposed model change (it needs the gaits retrained).

- **Data for learning the servos** (issue [#12](https://github.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/issues/12)):
  `robot/servo_excite.py seed=1` and `seed=2` (commit ced3ed1), about 200 s each, random targets in the air and on the
  floor, every command and about 355 reads a second: `robot/captures/servo-20261209/`. The read follows the command to
  2.4° in the median, 13° at the 95th percentile.

## Session 1: the sonar, omni3, wandering

31 steps, about 21 minutes. Not yet run: issue [#7](https://github.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/issues/7).

| Steps | What | Why |
|---|---|---|
| `sonar-rate` | reading as fast as possible | how long a read takes, how often the module really measures |
| `think` | the higher brain thinking, the robot lying; a hand moved in front | the sensor and the brain together, before moving |
| `wall-*`, `open` | a flat wall at 0.05–3 m, nothing ahead | range, error, noise, dropouts ([Measuring the sonar](Measuring-the-sonar)) |
| `wall-1-at-*` | the wall at 1 m, turned 20–60° | when a slanted wall stops echoing |
| `pole-*` | a thin pole at 1 and 2 m, 0–20° off the axis | the beam's width |
| `bucket-0.5`, `soft-1` | a round and a soft obstacle | the flat world's obstacles; things that absorb |
| `tread-wall-1` | treading in place before a wall | the sonar's noise while the body moves |
| `forward-to-wall`, `back-from-wall` | omni3 forward and back, 10 s each, the sonar on a wall | the real speeds (the model: 0.195 and 0.168 m/s); omni3 never walked on the robot before |
| `turn-left`, `turn-right` | turning in place, 8 s each | the real turn rates from the gyro (the model: 29 °/s) |
| `sideways-left` | 8 s left, measured with a tape | the real speed sideways (the model: 0.088 m/s) |
| `wander-1..3` | both brains, 60 s each, filmed: wander1, wander2 ([robust](Flat-world#a-robot-unlike-the-model-wander2)), wander3 ([robust at the real speeds](Flat-world#at-the-real-speeds-wander3)) | the walking skeleton end to end ([#5](https://github.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/issues/5)) |

The flat world's disc then gets the measured speeds and sonar, and the higher brain is evolved again.

## Foraging session: the camera and the forager

`python3 session.py --forage` (about 8 minutes, [#8](https://github.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/issues/8)).
Needs two printed AprilTags (family tag36h11, the black square 16 cm across), taped to walls of the arena with their
centres 10–15 cm above the floor.

| Step | What | Why |
|---|---|---|
| tag-camera | `tag_camera.py`: tags held at 0.5, 1 and 2 m ahead and 22° to the left | The camera's field of view and the distance from the tag's size (`fov=`, `size=`) |
| forage-think | `forage_robot.py ... think`, lying: show it a tag far, then close for 3 s, then again | The rules: it eats, the battery refills, the tag eaten is ignored |
| forage-1, forage-2 | [forage2](Foraging#in-3d-forager--omni3-in-mujoco) + omni3 for 120 s, battery 0.8 | Does it find a tag and eat on the robot? |

`robot/tag_camera.py` reads frames in a background thread (the gait's loop never waits) and detects tags with the first
detector that imports: `pupil_apriltags`/`dt_apriltags`, `apriltag` (Hiwonder's images) or OpenCV's `aruco`. A
synthetic check on the Mac: bearing within 0.1°, distance within 3 % at 0.5–2 m. `robot/forage_robot.py` keeps the
battery and the food by the flat world's rules and logs each decision. In the model:
`python robot/session.py --forage --sim` (the fake camera sees the tags by the rules of `spider/forage.py`): forage-1
ate once and lived 120 s.

## Heat session: how fast the servos heat and cool

`python3 session.py --heat` (about 16 minutes): `heat_test.py` walks omni3 for 10 minutes in one-minute parts,
turning in place left and right in turn, reading all 18 temperatures and the battery after each minute, then lies
5 minutes reading them as they cool. Note the room's temperature (n); with the window open the same test gives a
second room. It fits the fatigue drive of [Foraging](Foraging) (`forage2d --heat`), whose heating is guessed so far:
the only data is the cooling below, which gives a time constant of about 950 s in a room of 26.6 °C. The session of
2026-12-09 below measured it: that one time constant is wrong.

## Heat session 2: heat, the arm, both cameras (2026-12-09)

Room 24.4 °C, omni5, battery 12.19 V at the start, 11.10 V at rest at the end (under load down to 10.70 V). The data is in
`robot/captures/heat-20261209/`; the videos stay local (`~/Movies/spiderpi/heat-20261209`: overhead `.mov`, the claw
camera's `.avi`, and `showcase3-both.mp4` side by side).

- **The arm stalls after boot.** The arm is bus servos 21–25 (base, shoulder, elbow, wrist, claw), which our scripts
  never commanded. At boot the SDK sends it the rest pose 500/760/100/250/500, which it cannot reach. Servos 22, 24 and
  25 stall at 708/327/613 and heat to 58–72 °C. Commanding them to where they are cooled them to 38–40 °C in about
  60 s. `walk_brain.stand_up` now does that (`hold_arm`), so every script that stands up releases the stall. This and
  the legs held in the SDK's stance probably explain the earlier "the robot was warm already".
- **Walking heats in two phases.** `heat_test.py`, 10 minutes of turning in place, then 5 minutes lying:

  | | start | 1 min | 2 | 5 | 10 | rest 1 | rest 5 |
  |---|---|---|---|---|---|---|---|
  | mean of the 18 leg servos, °C | 30.3 | 50.7 | 55.8 | 61.7 | 66.2 | 48.6 | 39.1 |
  | servo 5 | 35 | 56 | 61 | 69 | 74 | 56 | 44 |

  That is a fast phase of +20 °C in the first minute, then a slow 1–2 °C a minute; cooling is fast in the first
  minute and then slow. The sim's one time constant (`forage2d`: HEAT_TAU 950 s, HOT 60, COOLED 55) needs two
  (about 1 min and 10+ min). And 60 °C is not "hot": the servos ran at 74–78 °C without cutting out, below their
  limit of 85 (read from the servos).
- **Standing heats faster than walking.** `stand_heat.py` held the stand for 3 minutes on warm servos: servo 5 went
  52 → 67 → 73 → 76 → 78 → 80 → 82 °C (30 s steps), 3 °C from its limit. Servo 14 went 44 → 72. The load is uneven:
  the femurs heat (1, 2, 3, 7, 8, 10, 11, 13–18 reach 58–65 °C), while servos 4, 6, 9 and 12 cool by 3–4 °C, so those
  legs carry little in the stand. Servo 5 (the middle left femur) is the hottest in every test: watch it for wear. A
  brain should rather lie down than stand still; the fatigue drive must count standing too.
- **First walks of omni5** (4 s each, overhead camera): forward about 0.75 m (MuJoCo 0.80), back to the start (MuJoCo
  0.84), turns +109° and −107° by the gyro. Sideways (3 s each way) is filmed but not yet measured.
- **Arm step test** (`arm_test.py`, filmed): in the SDK's order (shoulder up first). The shoulder stops at about 350
  when asked for 290; the elbow and claw keep an error of 10–20 pulses. About 570 reads per step, for a model of the arm.
- **The robot's own camera** is on the claw (`/dev/video0`, 640×480): a floor-level view with the jaws at the bottom.
  `robot_cam.py SECONDS out=X.avi` records it with each frame's time. While walking it gives 9–12.6 frames a second
  (the file says 30; retime it).
- **Servo excitation for the servo model** (`servo_excite.py`, [#12](https://github.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/issues/12)):
  seed 3 cold at 11.55 V, seed 4 warm (mean 53 °C) at 11.16–11.19 V under load, seed 5 at 11.44 V with servo 5 at 78 °C.
- Two `Board()` objects in one process garble each other's reads ("multiple access on port"): the scripts now pass one.

## Camera session: the camera's lag, the gyro, the sonar walking (2026-12-11)

`camera_lag.py` (robot/): the robot stands and twists its body in place in sharp jerks of the coxae (12°, 16 jerks,
1.2 s apart), a thread reads the claw camera and stamps each frame with the time `read()` returned it, the main loop
reads the gyro at 100 Hz, both on the robot's clock. `python robot/camera_lag.py analyse FILE` on the Mac. The
recordings are in `robot/captures/camera-20261211/` with the frames halved to 80×60 (3.5 MB; the analysis gives the
same within a few ms and degrees), the full 160×120 ones in `~/Movies/spiderpi/camera-20261211/` on the Mac (13 MB).

- **The camera's lag and rate depend on the light.** In the evening room (one lamp): 6.4 frames a second whatever the
  resolution (320 or 640 wide), and the first frame that shows the turn arrives 110–180 ms after the gyro sees it
  starting. Facing the brightest spot of the room: 22.6 frames a second and 40–80 ms (the best match of the image's
  turn rate to the gyro's: 30 ms). Earlier recordings in daylight gave 12.5. Auto-exposure lengthens each frame in
  the dark. So the camera's lag is a sense's knob of its own: 0.05–0.2 s and 6–23 frames a second.
- **Its field of view:** the gyro's turn between still frames against the image's shift (phase correlation): 63–68°
  horizontally (`tag_camera.py` assumes 62°; the 30° FIELD of the forager's tag detector in `forage2d` is narrower than
  the camera).
- **The gyro is good for heading.** A 12° twist of all coxae turns the body 11.4° (the feet hardly slip). Integrated
  standing and twisting for 20 s, the heading drifts 1.3–1.9° (about 0.08°/s) once its bias is measured standing.
  So the brain's perfect odometry is near the truth for heading over a minute; distance is another matter.
- **The sonar walking** (`walk_brain.py gaits/omni3.npz 4 sonar ahead=1,-1`, `robot/captures/camera-20261211/`):
  a chair leg 33 cm ahead of the right front foot, off the sensor's axis. Standing, the sonar saw it at 0.44 m; walking
  towards it, it lost it and read 0.43–0.79 m (the rest of the chair or beyond), so the robot touched the leg without
  the sonar seeing it near. A thin obstacle off the axis drops out of the narrow beam exactly when it is close. Over
  2 s forward and 2 s back the gyro turned 5°.
- **The real speed, by the sonar** (the same walk facing a big box 1.00 m from the sensor, `walk_sonar_wall.json`):
  the sonar followed it smoothly, 0.99 → 0.55 → 0.87 m, with no dropouts. Forward 0.24 m/s once under way, back
  0.21 m/s, 4° of turn by the gyro; omni3 walks about 0.22 m/s in the model. The first 0.4 s of each part is slower
  (starting up), so the back half did not return to the start (0.12 m short).
- Tooling fixed on the way: `deploy.sh` now sets `COPYFILE_DISABLE=1` (macOS put `._*` files into the archive and the
  copy failed), and `sim_robot.py` ignores the arm's servos 21–25 (`stand_up` holds the arm, which broke every script
  in the simulator).

## Drift session: treading in place by a tag, the camera's scale, speeds (2026-12-12)

`robot/drift_test.py` (commit 5d870f5): omni5 treads in place (every command 0) in one-minute parts in front of the kit's
AprilTag (tag36h11 id 1, black square 3.5 cm, about 10 cm high on a box), walking back to 0.55 m in front of it before each
part; the camera (`tag_camera`, frames enlarged twice) logs the tag 4 times a second, the gyro the turn. The claw's wrist
(servo 24) at 230-260 tilts the camera down so the tag stays above the claws from about 0.45 to 1.1 m; standing raises
the camera and lowers the tag in the frame.

- **The camera's field is about 72°, not 62.** A tape measured 37.5 cm (lying, the tag in the middle) and 72.3 cm
  (standing, the tag 18° aside) where the camera with 62° read 0.46 and 0.836 m: factors 0.815 and 0.844 (the latter
  corrected for the tag off the axis), fields 73 and 71°, within the tape's ±1 cm. A turn in place by the gyro could not
  tell the field apart from where the camera sits ahead of the turn's centre (62 to 80° fit alike). `tag_camera.FOV` and
  `forage2d.FIELD` take 73.
- **The drift, four clean minutes** (still standing before and after each, medians; 71 to 73°):

  | Part | Back (cm) | Right (cm) | Turn (gyro, °/s) |
  |---|---|---|---|
  | 1 | 15.1-15.6 | 6.1-6.2 | -0.03 |
  | 2 | 12.9-13.3 | 6.6-6.7 | +0.06 |
  | 3 | 11.2-11.5 | 12.0-12.6 | +0.28 |
  | 4 | 15.2-15.7 | 4.1-4.7 | +0.23 |

  Means 2.3 mm/s back, 1.2 mm/s sideways, 0.15 °/s (0.16 with a first minute, -0.23 °/s, before the return walk
  worked). MuJoCo's omni5 creeps 3.8 mm/s forward, 0.3 mm/s sideways, 0.08 °/s; the flat world took 3 times that (11 mm/s,
  0.24 °/s) and now takes the robot's: 2.2 mm/s, 1.2 mm/s, 0.17 °/s (commit 5d870f5). The direction held on this floor
  (hardwood); the turn's sign changed between minutes.
- **Standing up and lying down move the robot** 5-15 cm (the tag read 0.545 m lying, 0.616 standing at once): drift is
  taken only between two still standing moments.
- **Speeds at full command** (omni5, 3 s from standing, the tag before and after): 0.42 m back and 0.42 m forward
  (about 0.17 m/s each with the 0.5 s lag), 12 and 15 cm sideways in 2 s (about 0.09 m/s), the gyro 35 °/s turning
  (after about 0.5 s). The flat world's speeds are omni3's (0.235, 0.19, 0.088 m/s, 31.5 °/s, session 0): omni5 goes
  forward slower; not changed yet, a 10 s walk under the overhead camera should measure it.
- **Heat treading**: the hottest servo (5) rose 62 → 71 °C in four minutes of treading with the walks back (about
  2.3 °C a minute); it stood at 79 °C after the robot had stood about 15 minutes before the session.
- **Battery**: 12.0 V lying, 11.2-11.3 V treading; voltages say little of the current (the OWON supply will measure it).

Logs in `robot/captures/drift-20261212/` (commit 6d5791c): drift1-5 (`drift_test.json`, `tread-*.json`, `return-*.json`), the speed and turn calibration scripts and logs.

## Wall camera session: the claw camera as a range finder (2026-12-13)

For experiment 77 (the camera as a range finder): can the real claw camera tell how far the walls are, and how much
does it shake after the screws were tightened on 2026-12-12? Evening, the living room and the hall under lamps.
`robot/camera_probe.py` (`pose`, `shake`, `analyse`) and `robot/range_scan.py`; the frames halved are in
`robot/captures/camera-20261213/` with the floor-boundary prototype (it works on 640 × 480 frames, kept in
`~/Movies/spiderpi/camera-20261213/` on the Mac).

- **Shaking, under the lamps:** treading in place with omni5 shifts the image 0.08° from frame to frame on average
  (90 % within 0.2°), standing 0.00–0.01°, alike for every arm pose tried; sharpness (variance of the Laplacian) falls
  by 35 %. But at 7–9 frames a second the long exposure averages the shaking out.
- **Shaking, in bright light** (by the window, 22.6 frames a second): treading shifts the image 0.25–0.32° from frame
  to frame (90 % within 0.6–0.8°), whatever the exposure; that is the real shaking, about 1.5 px of 640 per frame.
  With 10 ms the frame is bright enough (mean 100 of 255) and treading costs only 7 % of the sharpness (20 ms: 16 %,
  automatic: 10 %, 40 ms: 16 % at 14 frames a second).
- **The camera has no aperture**, only the exposure time (V4L2 `exposure_time_absolute`, 0.1 ms units; the automatic
  mode is called "aperture priority"), brightness, contrast and gamma; no gain. Under the evening lamps the automatic
  exposure gives 6.8–9.4 frames a second (about 0.1 s each); 5, 10 and 20 ms give 22.6 frames a second but a nearly
  black frame (mean 1–13 of 255). Short exposures need several times more light.
- **The floor is easy to tell from the rest by colour.** A prototype takes the floor's colour (Lab, mean and covariance)
  from two patches beside the claws and, per column, climbs from the bottom while the pixels look like floor. On 30
  frames of two rooms the boundary follows the bases of walls, boxes, the robot vacuum, cables and the sofa. It fails
  on things the colour of the floor (a wooden door, cardboard) and in a dark frame where the patch is not floor.
- **Distance from the boundary's row, calibrated.** Tape strips across the floor at 0.5–3.0 m from the lens (the
  far edge of each strip), and two along it 0.3 m either side of the axis (`robot/captures/camera-20261213/calibration_*.jpg`,
  arm at rest 709/91/327, wrist 327). A pinhole camera above a flat floor fits the strips' rows within 1 px:

  | | 0.5 m | 1.0 | 1.5 | 2.0 | 2.5 | 3.0 | horizon |
  |---|---|---|---|---|---|---|---|
  | standing, row of 480 | below the frame | 379 | 316 | 283 | 262 | (about 249) | about 180 |
  | lying | about 455 (behind the claws) | 323 | 269 | 240 | 222 | 210 | about 151 |

  The two side strips meet at row 176 standing, which agrees with the fit's horizon; their spacing gives a focal
  length of about 500 px across (a field of about 65° in the middle of the frame; the lens bends the edges). The camera
  sits about 0.4–0.45 m above the floor when standing (the arm is folded on top of the body), pitched about 8° down.
  One pixel of row is about 0.5 % of the distance at 1 m, 1 % at 2 m and 1.5 % at 3 m; the shaking while treading
  (90 % within 0.6–0.8°, 5–7 px) is then 5–7 % at 2 m and 8–10 % at 3 m for a single frame, less averaged over
  frames or corrected by the IMU's pitch. So the simulation's `WALL_NOISE` 0.05 up to `WALL_REACH` 2 m is about right
  where the floor stands out; beyond 3 m the camera says little. Standing, the floor closer than about 0.8 m is below
  the frame or behind the claws: near walls are the sonar's and the bumps' job, or the wrist must tilt down.
  The sonar is a poor truth for this: its beam hits a sofa's front or a table while the camera sees their bases.
- **The closed claw hides the floor in the middle** closer than about 0.75 m. Opened (servo 25 at 150–300) the jaws
  move aside and the floor in front shows. But the claw does not reach what it is told (150 reads 168) and stalls: 57 °C
  within a few minutes; `walk_brain.hold_arm` (command it where it is) cooled it to 46 °C in 20 s. Hold it where it
  reads after every move.
- **The base (servo 21) turns the camera** freely over 340–660 with the arm at rest (±38°, 1000 pulses for 240°), so
  with the 73° field the camera covers about 150° without the body turning: a cheap way to look around.
- The wrist (24) tilts the camera (260: towards the floor), the elbow (23) raises it (150: it sees the table top), the
  shoulder (22) at 650 lowers it a little.
- **Arm pose sweep** (`camera_probe.py sweep SHOULDER:ELBOW:WRIST,...`; the tape still on the floor). Lowering the
  shoulder (22) moves the arm forward and down but points the camera at the floor; raising the wrist (24) levels it
  again. The geometry of each pose comes from the two lengthwise tape lines (`tape_geometry.py` in
  `robot/captures/camera-20261213/`: their vanishing point gives the pitch, their spacing the depth and so the height;
  F = 505 px fits the strips of the rest pose within 1–6 cm). Shake while treading in place under the bright lamp,
  auto exposure (`camera_probe.py shake`, jitter = mean frame-to-frame turn, p90 its 90th percentile):

  | shoulder:elbow:wrist | camera height | pitch | nearest floor seen, centre / sides | rows per 1 % at 2 m | jitter, p90 | sharpness lost |
  |---|---|---|---|---|---|---|
  | 709:91:327 (rest) | 0.43 m | 8° | 1.0 / 0.65 m | 1.0 | 0.13°, 0.29° | 25 % |
  | 600:91:430 | 0.40 m | 10° | 0.88 / 0.57 m | 0.96 | 0.12°, 0.26° | 34 % |
  | 550:91:450 | 0.39 m | 17° | 0.63 / 0.43 m | 0.95 | 0.10°, 0.24° | 34 % |
  | 450:91:530 | 0.31 m | 21° | 0.44 / 0.30 m | 0.80 | 0.07°, 0.16° | 36 % |
  | lying, rest arm | 0.34 m | 10° | 0.74 / 0.49 m | 0.84 | – | – |

  A lower camera shakes less (the arm's lever is shorter) and sees closer, but a row then spans more distance far
  away: 450:91:530 loses about 20 % of precision at 2–3 m against the rest pose and gains half the shake back.
  550:91:450 is the compromise: near blind zone 0.63 m instead of 1.0 m, the same far precision, a little less shake.
  None of these poses stalled a servo; after the shake run the arm read 39–45 °C, but the legs reached 61 °C
  (treading in place). Treading in place is not quite in place: the robot crept 10–20 cm and turned, so give it room.
  So the arm pose is a cheap knob, one more module for evolution: rest for far walls, 550:91:450 or 450:91:530 to
  see near ones. Frames (halved) in `robot/captures/camera-20261213/sweep/`, full ones and `shake3.npz` on the Mac.
- **Looking around with the base, and the open claw** (sweep 3, `S:E:W:BASE:CLAW`). At 550:91:450 the base (21)
  turns the camera over 340–660 as at rest, without stalling: about 150° of floor in five frames. Opened (25 at 250;
  it stops at 276), the jaws go to the frame's lower corners and the floor in the middle shows down to the frame's
  bottom, in every pose. Closing again it stopped at 585 instead of 613; held there it stayed at 33 °C.
- **The shoulder heats at rest**: lying with the arm on the body, the shoulder (22), told to hold 706–709, pushes the
  body and reached 60–62 °C in half an hour (lifting it to 690 did not help: it stopped at 694 and kept heating).
  Released it stays where it is and cooled from 62 to 44 °C in a minute. The SDK's name is backwards:
  `bus_servo_enable_torque(s, True)` releases the servo, `False` loads it (`read_torque_state` then reads 0 / 1).
  `camera_probe.rest_arm` now puts the arm to rest and releases the shoulder; `arm` loads it again.
- **The world through the brain's senses.** `camera_probe.py film` walks with the arm at 550:91:450, filming in colour
  with the sonar and the IMU on one clock: a turn in place (25 s, omni5 turn=1: about 28°/s, two turns, 17 frames/s)
  and a walk forward that stopped at 0.48 m from a plastic bin (15 s; 10 frames/s in the darker part).
  `robot/eyes_video.py` turns a film into a video with, beside each frame, what an exp77 forager would sense: the 7
  camera rays across ±36.5° (where the floor ends in each ray's column, through the tape calibration and the body's
  pitch from the accelerometer, up to 2 m) and the sonar, drawn from above and as the input values
  (`captures/camera-20261213/evolution_eyes_*.jpg`; the video, `evolution_eyes.mp4`, is on the Mac). What it shows:
  - On open floor the rays land on the bases of the sofa, boxes and chairs, and agree with the sonar where both see
    the same thing (0.45 against 0.48 m at the bin).
  - Where the floor's end is below the frame or behind the claws (the sofa beside the robot) the camera says only
    "nearer than the lowest floor in sight", about 0.4–0.6 m in this pose.
  - It fails on what looks like floor: a translucent bin (the floor shows through), and stops short on a shadow on
    the floor under the chairs. A single floor colour for the whole film was needed: the patches beside the claws,
    taken per frame, sometimes held a shadow and then everything was floor.
  - Turning at 28°/s blurs the frames a lot; the walls' bases still show, but tags would not.
  So the simulation's camera walls are about right on open floor; they lack the near limit, the misses on
  floor-coloured things and shadows, and the blur while turning.

  A third panel (`evolution_eyes_map.mp4` on the Mac) shows the map the reflex brain (`spider/fast_reflex.py`) would
  make of these senses once a second: free cells, walls, what the camera has looked at, the nearest block it has not
  (where it would explore) and the four dangers around the body. The pose is rough odometry: the gyro's turning
  (bias taken as 0) and 0.15 m/s at the full command forward, from the sonar closing on the bin. Over the two turns
  the walls close into a ring about 1.8 m around the robot; walking forward the nearest unexplored block is behind
  it, where the camera never looked.

## Ranges session: the camera's rays against the truth (2026-12-19)

Why: exp108's camera ranges in the brain's map are modelled (7 rays across 73°, up to 2 m, 5 % noise, blind nearer than
`WALL_NEAR`, 0.63 m behind the claws and 0.43 m at the sides), not measured end to end: the Wall camera session measured
the parts (the calibration, the noise at 2 m, the near limit), not the rays the brain would get. Before making
`--camera-walls --camera-near` the default, measure them.

How: `python3 session.py --ranges` (a3688cf, 17 steps, about 11 min): films of 4 s with the arm at 550:91:450 facing a
flat wall at 0.5, 0.75, 1, 1.5, 2 and 2.5 m (from the sonar's front), at 1 m turned by 30°, facing a cardboard box, an
open door, the sofa and a chair at 1 m, open floor, a wall at 1 m in dim light, a walk to a wall (15 s) and a turn in
the room (12 s), servo temperatures at the start and end. Then `robot/camera_ranges.py` measures each film's rays as
`eyes_video` does and compares them with the truth (still films) or with the sonar (the walk).

Expected:

- Flat walls at 0.75–2 m: every ray within 10 % of the truth: 55 %.
- A single frame's spread at 2 m within 7 %: 60 %.
- The box or the door is missed (a ray reads 30 % farther, or nothing): 65 %.
- Under the sofa the rays read 30 % farther than its front: 70 %.
- On open floor, false walls nearer than 1.5 m in under 10 % of frames: 55 %.
- In dim light the errors at 1 m grow by more than half, or the rays read nothing: 50 %.

**Actual.** Run from the Mac over ssh, not through `session.py`: each film is `camera_probe.py film` with the arm at
550:91:450 (4 s still, treading in place), the user placing the robot and measuring by tape from the sonar's front.
Filmed: a flat wall at 2.7, 1.5, 1, 0.75 and 0.5 m (a dark wall under a desk, its floor in the desk's shadow), at 1 m
turned about 30° by eye, two cardboard boxes at 0.93 m, the middle of the room (3.4 m free ahead), a full turn, and,
last, a plain lit wall at 1 m with a radiator 15 cm above the floor along it, no shadow (`lit-1`). Two walks to the wall
by the sonar turned the robot 10–20° on the way, so their stops have no truth. Not filmed: the door, the sofa, the chair
and dim light. The films, notes and eyes videos: `robot/captures/ranges-20261219/`.

`camera_ranges.py`'s error of each ray's median over a film (left first: +36.5°, +24.3°, +12.2°, 0°, −12.2°, −24.3°,
−36.5°), in % of the truth:

| Film | Truth (middle ray) | Errors | Middle ray: share of frames "nearer than the floor in sight" |
|---|---|---|---|
| wall-2.7 | none (beyond 2 m) | 4 rays none (right), 3 read 1.82–1.99 m | 10 % |
| wall-1.5 | 1.51 m | −35, −32, −30, −34, −54, −40, −71 | 23 % |
| wall-1 | 1.01 m | −21, −29, −35, −36, −36, −36, −34 | 73 % |
| wall-0.75 | 0.77 m | −45, −42, +20, −4, −7, −9, −25 | 14 % |
| wall-0.5 | 0.52 m | +30, +15, +27, +28, +27, +18, +31 (the near limit, 0.66 m) | 5 % |
| wall-1-at-30 | about 1.2 m | 6 rays none, 1 at 1.27 m | 19 % |
| lit-1 | 1.01 m | 0.81, 0.87, 0.72, 0.69, 0.67, 0.69, 0.80 m: −20 to −36 | 0 % |

The boxes at 0.93 m: the middle two rays read nothing within 2 m in 77 % of the frames. Walking to the wall, the middle
ray against the sonar: −14 % at 1–1.5 m, −22 % to −31 % at 1.5–2 m (median).

Against the Expected:

- flat walls at 0.75–2 m, every ray within 10 % (55 %): no; at 1 and 1.5 m every ray is 21–71 % short, at 0.75 m three
  of seven within 10 %;
- a single frame's spread at 2 m within 7 % (60 %): not measured squarely; turned at about 2 m 4.8–9.2 %, four of seven
  rays above 7 %;
- the box or the door missed (65 %): yes, the boxes (floor-coloured cardboard) read nothing in 77 % of the frames; the
  door not filmed;
- under the sofa 30 % farther (70 %), dim light (50 %): not filmed;
- open floor, false walls nearer than 1.5 m in under 10 % of frames (55 %): not judged: the left rays read 1.4–1.6 m
  where chairs and a table stood at distances not measured.

Why: the geometry holds (where the floor meets the wall in the frame, row 265 for the lit wall and 215 for the 1.5 m one
by eye, gives 1.09 and 1.52 m), the floor's segmentation fails. `eyes_video`'s floor is one colour for the whole film,
from the patches beside the claws. The floor in the shade under the desk, the far floor darker and redder than the near,
even the lit wall's far floor: all "not floor", so the rays stop at 0.6–1.1 m. And with the light floor and the shade
both beside the claws (turned 30°) the colour model is so wide it takes the white wall for floor: nothing within 2 m.

So exp108's camera (5 % noise) is far from this camera: its rays are a third short on most walls, miss floor-coloured
things, and sometimes see no wall at all.

**Beyond the plan: a learned floor.** On the six films with a truth (wall-2.7, 1.5, 1, 0.75, lit-1, wall-1-at-30 with
0.86 m across, all frames every 4th), the mean |error| of the 7 rays: the colour model 38 %. Growing the floor up each
column from the claws by its running colour: 33–46 % (wood grain and the frame's dark corners stop it). SegFormer-b0
(`nvidia/segformer-b0-finetuned-ade-512-512`, 3.7 M parameters, ADE20K's "floor" and "rug"): 25 %; with the colour
model's floor added only nearer than 0.8 m (SegFormer misses the overexposed floor by the claws) and gaps up to 8 px
bridged, 16.5 % (15 % at 256 px; every 8th frame, on all frames 16.1 %: see below), 0.18 s a frame on the Mac (0.11 s at
256 px). The middle rays: −1 to +16 % at 1–1.5 m. Left: the frame's edges (the ±36.5° rays lie beyond the pinhole
frame's ±32.4°, F = 505, and the lens bends the wall's foot up there: +11 to +20 % at 1 m), a reflection on the floor
under the radiator, and the desk's legs at 1.5 m. The three knobs were set on these same films, so fresh films must
confirm it. Not yet timed on the robot's Raspberry Pi.

![The floor as the colour model (left) and SegFormer-b0 with the colour near the claws (right) see it, and the rays (green, m): wall-1, wall-1.5, lit-1, wall-1-at-30](https://raw.githubusercontent.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/master/robot/captures/ranges-20261219/floor-masks.jpg)

## The learned floor on the films it has not seen (2026-12-20)

Why: SegFormer's 15 % above is the bench on every 8th frame of the six films its three knobs were set on (the colour
model's floor nearer than 0.8 m, gaps up to 8 px, 256 px). Before it goes into the robot's brain (`live_brain.py`) and
the flat world's camera, test it on the films of the session it has not seen: the boxes, the two walks to the wall, the
stops after them and the open room. Re-run on all the frames, with the pitch following the body's (`tilt`, as the brain
would have it), the tuning bench reads 15.6 % (the colour model 37.1 %); every 8th frame without tilt 14.9 %, all frames
without tilt 16.1 %: the 15 % leaned on its sample (wall-1.5's +12.2° ray and wall-0.75's edge rays flip between
frames).

How: `robot/floor_seg.py` (new) runs SegFormer-b0 as ONNX (onnxruntime): its floor agrees with PyTorch's on at least
99.96 % of the pixels; 0.021 s a frame at 256 px on 4 threads of the Mac under full load (0.055 s on one), PyTorch
0.11 s. `camera_ranges.py robot/captures/ranges-20261219 detector=seg` against the colour model, all frames, tilt on.
New in it: still films get the middle ray against the sonar (+ SONAR_X − CAMERA_X) too, the truth where the sonar meets
what the ray does. The truth: the boxes 0.94 m from the lens (sonar 0.93 m); the walks and the stops the sonar, which
for a wall turned 10–20° reads up to 6 % nearer than along the ray (it returns the nearest point in its beam); the open
room 3.4 m free ahead, nothing within 2 m. The colour model on them: the boxes' middle ray within 20 % in none of the
frames with a sonar; the walks −22 % (walk-to-2.0 at 1.5–2 m), −14 % and −31 % (walk-to-1.5 at 1–1.5 and 1.5–2 m),
median; the stops within 20 % in 21 % and 0 % of the frames (median −27 % and −42 %); the open room's middle ray nothing
within 2 m in 75 % of the frames.

Expected:

- The boxes: SegFormer's middle ray within 20 % of 0.94 m in at least half the frames: 60 %.
- The walks: its median error at 1–2 m nearer zero than the colour model's in all three: 55 %; within 15 % in all three:
  35 % (on the tuning films its middle ray reads +20 % at 1.5 m and +6 % at 1 m on this same dark wall).
- The stops: within 20 % of the sonar in at least half the frames, both: 45 %.
- The open room: the middle ray nothing within 2 m in at least 80 % of the frames: 65 %.

Not timed on the Pi 5 (the robot is off); the brain runs on the Mac, which gets only the Pi's tags, not its frames.

**Actual.** As planned (c1c7932): all frames, tilt on, against the colour model. Changed in the tool since the plan: the
middle ray is counted as the brain's map takes it, a ray reading nothing as reading 2 m (`WALL_REACH`: free up to there)
and a truth beyond 2 m as 2 m. The plan did not say how to count a ray reading nothing; the tool then left those frames
out (below, where it matters). The middle ray against its truth, in the frames with a sonar reading (the open room: all
59):

| Film | Truth | Colour model: median error; frames within 20 % | SegFormer | SegFormer: nothing within 2 m |
|---|---|---|---|---|
| box-0.93 | 0.94 m | +112 % (nothing); 0 % | +1 %; 100 % | 0 % |
| walk-to-2.0 at 1.5–2 m (all at 1.8–2) | the sonar | −22 %; 32 % | +1 %; 99 % | 98 % |
| walk-to-1.5 at 1–1.5 m | the sonar | −14 %; 89 % | +8 %; 89 % | 2 % |
| walk-to-1.5 at 1.5–2 m | the sonar | −31 %; 16 % | +11 %; 60 % | 62 % |
| stop-2-turned | 1.99 m | −27 %; 21 % | +0 %; 99 % | 99 % |
| stop-1.5-turned | 1.48 m | −42 %; 0 % | +2 %; 100 % | 0 % |
| open | 3.41 m: nothing | nothing in 75 % of the frames | nothing in 92 % | |

Against the Expected:

- the boxes within 20 % in at least half the frames (60 %): yes, in all of them (median +1 %); the colour model takes
  the floor-coloured cardboard for floor;
- the walks nearer zero than the colour model in all three (55 %): yes, +1, +8 and +11 % against −22, −14 and −31 %;
  within 15 % in all three (35 %): yes, but at 1.5–2 m walk-to-1.5's middle ray reads nothing in 62 % of the frames, its
  90th percentile error 58 %. Leaving out the frames that read nothing, as the tool did when the plan was written,
  walk-to-2.0 at 1.5–2 m keeps 2 of its 98 frames (−30 %);
- the stops within 20 % in at least half the frames, both (45 %): yes, 99 and 100 %; but stop-2-turned's wall at 1.99 m
  stands at the rays' reach, where reading nothing is right to the centimetre (as for walk-to-2.0's frames, all at 1.8–2
  m): it tests only that no nearer wall is made up;
- the open room, nothing within 2 m in at least 80 % of the frames (65 %): yes, 92 % (the colour model 75 %). Its other
  six rays read nothing in 90–100 % of the frames too, where the colour model read 1.38–1.61 m on the three left ones
  (chairs and a table, not measured): not judged.

Lessons:

- On every film with a truth that it had not seen, SegFormer is the better floor: the middle ray within 20 % in 89–100 %
  of the frames at 0.94–1.5 m, where the colour model reads 14–42 % short or misses the boxes.
- Its weak spot is the dark wall under the desk from 1.5 m on: its floor runs about 20 px past the wall's foot
  (wall-1.5's middle ray ends at row 195, the foot by eye at 215), so +20 % at 1.5 m standing and nothing within 2 m in
  62 % of the walk's frames at 1.5–2 m. Far away a few pixels are many centimetres.
- The session had few truths at 1.5–1.9 m and none in dim light, at a door or under the sofa: the next ranges session
  should film them, with walls at 1.5–1.9 m.
- Before the robot can use it, decide where it runs: on the Pi 5 (onnxruntime has wheels for it; untimed) or with the
  frames streamed to the Mac, where the brain runs. Then the flat world's camera (5 % noise) should copy this camera's
  errors by distance (the median within 10 % to 1.5 m, but −32 % on lit-1's floor reflecting the radiator; beyond
that long, and often nothing).

![The films it had not seen as the colour model (left) and SegFormer-b0 (right) see them, the rest tinted red, the rays green (a wall, m) or grey (nothing within 2 m): the boxes, stop-1.5-turned, walk-to-1.5 at 1.65 m (where SegFormer reads nothing) and the open room](https://raw.githubusercontent.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/master/robot/captures/ranges-20261219/floor-held-out.jpg)

Since then the frames go to the Mac, where the brain runs ([Before](#before-check-it-in-the-model)).

## Tags session: how far and how slantwise the camera reads a tag (prepared 2026-12-22)

Why: the flat world reads a plate's tag nearer than 2 m and less than 60° off its face (`forage2d.TAG_REACH`,
`TAG_SLANT`), an assumption nobody measured; [experiment 173](Experiments) weighs wider ones.
`tag_camera.py`'s note from the drift session (a 3.5 cm tag read to about 0.8 m at scale 1, 1.2 m at scale 2) gives,
by the tag's size in the image, about 3.7 m head-on for a 16 cm tag, and nothing off its face.

What it needs: a 16 cm tag printed on A4 (`python robot/print_tag.py tag.pdf`, printed at 100 %: the page's 100 mm
line checks the scale; matte paper, kept flat), stood on its bottom edge against a plain wall, which holds the tag's
centre 11 cm above the floor; a tape measure; a light one can dim; and free floor in a fan on one side of the tag, not
a whole box (the figure). The spots are measured to the sonar's front, and the body takes about 0.4 m more behind it
(`world2d.SONAR_X` 0.115 m plus `RADIUS` 0.28 m): head-on the robot reaches 4.4 m out (5.4 m with the 5 m film, which
is skipped if the room is too small), at 45° 4.4 m from the tag (3.2 m out and 3.2 m along the wall), at 60° 3.4 m and
at 75° 2.4 m; on the tag's other side it needs 0.3 m. Nothing may stand between a spot and the tag; the floor between
the rays may hold things. The kit's 3.5 cm tags will not do: the drift session read one to about 0.8 m, and the world
assumes 2 m.

![The Tags session from above, the tag at (0, 0) on the wall: the robot's spots (dots: the sonar's front, by tape;
circles: its body, 0.28 m round its centre 0.115 m behind the sonar) at 1-5 m head-on, 2-4 m at 45°, 1-3 m at 60° and
1-2 m at 75° off the tag's face, and the floor to keep clear: each body and the floor between it and the tag (blue;
grey: only for the 5 m film)](images/tags-session-floor.png)

How: `python3 session.py --tags` (19 steps, about 12 min): films of 4 s with the arm at 550:91:450, treading in place,
the camera's exposure fixed at 10 ms as `body_server.py` reads it, the robot facing a 16 cm tag on a plain wall (its
centre 10-15 cm high) from 1, 2, 3, 4 and 5 m head-on, 2, 3 and 4 m at 45°, 1, 2 and 3 m at 60° and 1 and 2 m at 75°
off its face (from the sonar's front, by tape); 3 m head-on with the camera's own exposure and in dim light; a walk to
the tag from 4 m head-on (25 s, stopped by the sonar at 0.4 m) and one from 3 m at 60° (12 s). Then
`robot/tag_reach.py` reads each film with `tag_camera`'s detector (cv2.aruco, the robot's on 2026-12-12) at scale 1,
as the brain reads, and at scale 2: the share of the frames reading the tag, the distance and slant read against the
truth, and per angle the farthest distance read in at least 90 % of the frames (the world misses 10 % of its looks).

    python robot/tag_reach.py robot/captures/<session> [size=0.16] [every=1]

What an ideal camera would do: the same detector on frames drawn by the pinhole camera (`tests/test_tag_reach.frame`,
with blur, noise and JPEG) reads a 16 cm tag to about 4 m head-on and at 45°, 3-3.5 m at 60° and, now and then,
1.5-2.5 m at 75° when the image is sharp (0.7 px of blur); with 1.5 px of blur, to 2.5 m head-on, 2 m at 45°, 1.5 m at
60° and under 1 m at 75°. How sharp the claw camera is, treading in place, the session tells.

![An ideal camera reading a 16 cm tag, seen from above, the tag at (0, 0) facing up: the share of synthetic frames
cv2.aruco reads at scale 1 with 0.7 px of blur (left) and 1.5 px (right), and the world's reading now (2 m, 60°) and
experiment 173's arms r3 (3 m, 60°) and s75 (2 m, 75°)](images/tags-ideal-camera.png)

Expected (01:46 on 2026-12-22), the shares of the frames at scale 1:

- Head-on, at least 90 % at 3 m: 60 %; at 4 m: 30 %.
- At 60°, at least 90 % at 2 m: 55 %; at 3 m: 20 %.
- At 75°, at least 90 % at 1 m: 55 %; at 2 m: 15 %.
- Where it reads in at least 90 % of the frames, the distance's median within 10 % of the truth: 75 %.
- At 45-75°, the slant's median within 15° of the truth where it reads in at least 90 %: 40 %.
- Scale 2 reads at least 0.5 m farther than scale 1 head-on: 45 %.
- In dim light, at 3 m head-on, at least 20 points fewer than in the room's usual light: 45 %.

Decision: the world takes the measured reading (`TAG_REACH` and `TAG_SLANT`, or a reach falling with the angle if the
films show one, as forage2d's in-sight rule), and the teacher's deaths are scored again with it before anything new
is learnt from them. Not yet run.

## Mat session: how far the camera sees a charging mat on the floor (prepared 2026-12-24)

Why: chargers are to lose their tags (a mat anywhere on the floor, found by the brain), so the world must know how far
and how wide of the heading the claw camera tells a mat on the floor. The mat is the prototype of
[the belly charging dock](https://github.com/yaskovdev/spiderpi-pro-belly-charging-dock-proof-of-concept) without its
electronics: kitchen foil on a 28 cm square of cardboard and the printed ring (Ø80-120 mm, brown) on top, which
looks from above as the real mat would.

![The mat: foil on a 28 cm square of cardboard and the printed ring on top, on the wooden table](images/mat-session-mat.jpg)

What it needs: the mat flat on the usual floor, a tape measure, a light one can dim and switch off, and free floor in a
line of 4.5 m (the farthest spot 4 m from the mat's centre and the body about 0.4 m behind the sonar's front).

How: `python3 session.py --mat` (17 steps, about 11 min): films of 4 s with the arm at 550:91:450, treading in place,
the exposure fixed at 10 ms as `body_server.py` reads it, the sonar's front 0.5, 1, 1.5, 2, 2.5, 3 and 4 m from the
mat's centre facing it; at 1.5 m turned 20° and 30° away (the field is 73° wide, so 36.5° each side); at 1.5 m with
the camera's own exposure and in dim light; at 1 m in the dark (10 ms and the camera's own exposure); a walk to it from
3 m (15 s) and one turn in place 1.5 m from it (12 s). No detector yet: the films are looked at first.

What the geometry gives (the camera 0.39 m high, pitched 16.9° down, 432 px focal length, the floor seen from about
0.38 m ahead): the ring is 0.12 m/d x 432 px wide and 0.39/d times that tall, so 26 x 5 px at 2 m and 17 x 2 px at
3 m; the foil square 60 x 12 px at 2 m and 40 x 5 px at 3 m. At 0.5 m the mat's near edge (0.36 m) is just below the
frame.

Expected (22:25 on 2026-12-24), judged by eye on the films' frames:

- The mat (the foil square) told from the floor in most frames at 2 m: 85 %; at 3 m: 60 %; at 4 m: 35 %.
- The ring's hole seen (foil inside it) at 1.5 m: 70 %; at 2 m: 40 %; at 3 m: 10 %.
- At 0.5 m the mat's near part cut off by the frame's bottom: 70 %.
- At 30° away the whole mat within the frame: 55 %.
- In the dark at 10 ms nothing of the mat seen: 90 %; with the camera's own exposure the mat seen: 25 %.
- The foil much brighter or darker than the floor (glare) in some films: 70 %.

Decision: the farthest distance at which the mat is told in the lit films becomes the mat's sight reach in the
tagless world (in place of the tags' `TAG_REACH`); under 1 m, first a mat that stands out more (a bigger or
contrasting ring), a knob on the charger's side. In the dark, if nothing is seen: the robot's own light (IR LEDs, if
the camera has no IR-cut filter) or a beacon, a knob back towards "convenient" chargers.

Actual (22:35-22:55 on 2026-12-24, `robot/captures/mat-20261224`, its notes.txt): I ran the films one by one by
`camera_probe.py film` over ssh, not by `session.py --mat`, and moved the mat, not the robot (its sonar's front stayed
on the tape's 0; treading moves it about 5 cm back, so it was put back before each film). Each spot was filmed at 10 ms
and with the camera's own exposure. Filmed: the mat's centre at 0.5, 1, 2, 2.5 and 3 m straight ahead (and its near
edge at 1.5 m, the centre at about 1.64 m), at 1.49 m and 29° to the left, and at 1.5 m dim (the floor lamp only) and
dark. Skipped: 4 m (3 m already barely showed it), 20°, the walk and the turn. Added: in the dark, an iPhone's Face ID
(940 nm infrared) pointed at the camera.

![The median frames of each film (the last two thirds), 10 ms brightened three times (left) and the camera's own
exposure (right): the mat at 0.5, 1, 2, 2.5 and 3 m straight ahead, 1.5 m at 30° left and 1.5 m dim; last row, the dark
room and an iPhone's Face ID seen in the dark](images/mat-session-frames.jpg)

- The mat told from the floor at 2 m: yes, in both exposures (a dark strip at 10 ms, a grey-blue one with the own
  exposure). At 3 m: no at 10 ms; a faint bluish smudge with the own exposure, which I would not call told. At 2.5 m:
  a faint strip at 10 ms, clear with the own exposure. 4 m: not filmed. So about 2-2.5 m.
- The ring's hole seen at 1.5 m: no (a darker blob with the own exposure at 1.64 m); at 1 m: yes in both; at 2 m and
  3 m: no.
- At 0.5 m the mat's near part cut off: yes, and the claws hide the ring itself: the last half metre is walked blind.
- At 30° the whole mat within the frame: no, half of it is cut off by the frame's left edge (the field is 73° wide).
- In the dark at 10 ms nothing seen: yes (every pixel 0); with the own exposure the mat seen: no (every pixel 0 too).
- The foil's glare: yes. In the room's usual light the foil mirrors the dark far wall and ceiling and looks much darker
  than the floor; in dim light it mirrors the floor lamp and looks much brighter. The mat stands out either way, but
  not by one sign.
- The camera sees near infrared: Face ID's 940 nm flood lit a bright spot at the phone's sensors. So the camera has no
  IR-cut filter, or a weak one, and the robot's own IR LEDs could light the mat in the dark.

Decision: the tagless world can take a mat's sight reach of 2 m (told) and 1 m (its ring seen), within the camera's
field, and nothing in the dark. Before the world copies it: whether 940 nm LEDs on the robot light the floor and the
foil well enough at 1-2 m (a robot session with the LEDs; the user's call on buying them), and a detector for the
mat on these films (the foil is darker or brighter than the floor, never the same; the ring helps only within 1 m).

## Gyro session: how long the gyro's heading holds (2026-12-25)

Why: the dead-reckoned worlds (exp216-222) draw each arena's gyro bias from a normal of 0.02 °/s (letter g, the
realistic arm and the Kalman's prior b), a guess from the Camera session's 20 s (1.3-1.9° with a bias averaged over 1 s
standing). Whether the real bias holds over minutes, and how long it must be averaged, decides how fast the brain's
heading drifts and so how much it must mend it from the walls.

How: `python3 gyro_session.py gaits/omni5.npz` (`robot/gyro_session.py`, about 33 min, all on its own). Part A: lying
with the servos released 20 min, the raw IMU about 50 times a second, the CPU's temperature and the battery every 10 s.
Part B: stands, takes the bias over 60 s standing, walks 10 min of a script that stays in place (turns both ways, steps
forward, back and aside), summing the yaw with that bias, turns back until the sum reads 0, stands 60 s more (the bias
again, warm) and lies down. A tape line laid along the body before part B gives the true angle at the end. Turning back
to the sum's 0 cancels a scale error (the sum is the true turn times 1 + s, so it reads 0 where the true turn is 0):
the angle measures the bias' error and the noise only.

Expected (13:16 on 2026-12-25):

- Lying, the Allan deviation of the yaw rate is lowest at an averaging time of 30 s or more: 60 %.
- That lowest value is 0.01 °/s or less: 60 %.
- Lying, the 1-min means of the yaw rate stay within 0.02 °/s of each other over the 20 min: 55 %.
- The bias standing (servos holding) is within 0.02 °/s of the last minute lying: 50 %.
- The bias after the walk is within 0.03 °/s of the bias before it: 55 %.
- The body's angle to the tape at the end is 5° or less: 50 %; 12° (0.02 °/s for 10 min) or less: 80 %.

Decision: the angle and the bias' drift give the bias the worlds should draw (letter g and the Kalman's prior b):
within 2 err of 0.02 °/s, it stays; else the knob and the prior follow the measured value, and the next pose
experiment is judged in that world. If 1 s of averaging (what `walk_brain.stand_up` does now) is far worse than 60 s,
the robot's stand-up averages longer.

Actual (14:38 on 2026-12-25; run 13:16-14:27, `gyro_session.npz`, `gyro_turns.npz`, `gyro_speeds.npz` in the
session's files): 1 of 7 items hold. The bias is quiet within a state and jumps between states; walking adds a bias of
its own, a gait's, ten times the worlds' 0.02 °/s.

![The gyro session: the noise lying, the bias by state, the walk, the laps in place](images/gyro-session.png)

- **Lying (A, B):** the Allan deviation is lowest at 9 s (0.0033 °/s; 0.0083 at 1 s, 0.0047 at 60 s), not 30 s or
  more. The robot was switched on cold: the bias went from -0.28 to -0.37 °/s as the CPU warmed from 25 to 38 °C, a
  spread of 0.097 °/s in 1-min means (not 0.02), levelling off in the last 5 min. The gyro reads in steps of 0.061 °/s;
  the y axis stands at -0.061 lying (the docstring's 15.6 °/s steps show turning).
- **Standing:** -0.323 °/s right after lying at -0.370 (servos holding shift it by +0.047), -0.355 after the walk,
  -0.451 standing in part C (an hour on, CPU 45 °C). Within 5 min of standing, 1-min means stay within 0.011.
- **Walking (C):** 10.5 min of the script (11 100° turned in all, both ways), then back to the sum's 0. The tape:
  the body 27.2° left of where it began (legs 38 and 19.5 cm, photos IMG_1713/1715). Error -27° = -0.043 °/s over the
  walk; with the bias standing after the walk it would be -6.5°, with 1 s of averaging (as `stand_up` does) -28.9°.
  The robot walked blind (no sonar) and bumped into a table's legs and a PC 3-4 times; the gyro counts those turns.
- **Laps in place (D, part C):** five laps at full turn read 7.0° and 7.2° short of the tape (two runs an hour apart,
  photos IMG_1716/1718), right 18.7° over (IMG_1717); five laps left at half the turn command (126 s instead of 64 s)
  read 16.4° short (IMG_1719). The same angle in twice the time doubles the error: the scale is right (+0.12 %), the
  bias turning is off the bias standing by -0.148 °/s left and about +0.31 right (if the scale is right both ways). The
  board is 1.6-2.3° off level, too little for a scale error (cos 2° = 0.9994).

Items: lowest at 30 s or more no (9 s); 0.01 or less yes; 1-min means within 0.02 no (0.097, warming); standing within
0.02 of lying no (0.047); after within 0.03 of before no (0.032); angle 5° or less no, 12° or less no (27°).

Lessons: the yaw drifts by what the legs do, not by the gyro's own noise. Each gait (and direction) adds a bias of
0.15-0.3 °/s, of either sign; mixed walking averaged -0.043. One bias for the whole life, as the worlds draw it now, is
not the robot. Two more questions for the next session (script ready: `plan=F90,S90,Z90,R1`): does a gait's bias
repeat, and what do forward, sideways and treading add.

Decision: the worlds' gyro gets a bias per kind of walking (turning left, right, walking, standing), drawn per arena
at about 0.2 °/s, on top of the one bias; the pose fixes (exp217-222) are judged there next. A table of biases per
gait would have to be made again for each new gait (and maybe each temperature); the brain mending the heading from the
walls does not need one.

## Overhead session: each gait's gyro bias against a camera above (2026-12-25)

Why: the gyro session found each kind of walking adding a bias of its own (0.15-0.3 °/s, either sign), and the worlds
now draw one per arena (letter v, sd 0.2 °/s, exp223). Whether a gait's bias repeats decides whether the brain could
learn it once (a table) or must mend it from the walls all its life; what forward, sideways and treading add is not
measured yet.

How: an iPhone on a tripod about 1.3 m above the floor, its widest lens (`robot/overhead_rec.swift`, CAMERA iPhone,
1920x1440, about 3.5 x 2.7 m of floor), records the whole run; an AprilTag (tag36h11, id 1, 64 mm) on the claw, tilted
but above everything, gives the body's true heading in each frame (a fixed tilt only adds a constant to it). On the
robot: `python3 gyro_session.py gaits/omni5.npz part=C still=60 laps=2 plan=F90,S90,Z90,L1,R1,F90,S90,Z90,L1,R1`:
stands 60 s (the bias), then each part (90 s forward and back, aside and back, treading on the spot; two laps left,
two right), summing the yaw with the bias standing; after each part it stands until `go`, which I touch once the
camera's frame is in. A gait's added bias is (summed - true turn) / the part's seconds. Battery 11.05 V at the start.

Expected (16:43 on 2026-12-25):

- The tag is read in 90 % or more of the frames while walking: 60 %.
- Forward and back adds a bias of 0.05 °/s or more (either sign) to the standing one: 60 %; aside: 60 %; treading:
  40 %.
- Each of the five parts' added bias repeats within 0.05 °/s in the second round: 50 %.
- The turns' added biases have the gyro session's signs (left negative, right positive): 60 %.

Second run (17:11, planned before it): the first run (16:44-17:00, plan F90,S90,Z90,L1,R1 twice) walked off: 90 s
forward and back turned the body 80° and took it a metre aside, into the table and the sofa, and the tilted tag,
read in 99 % of the frames in the middle, was lost once it was at the frame's edge facing away. Rerun with parts of
30 s, three rounds (`plan=F30,S30,Z30,L1,R1` three times), the camera filming each part apart and a still frame
between parts (`robot/overhead_parts.sh`): when the tag is not seen inside the floor's box, the robot is put back by
hand before the next part. Battery 10.8 V. The expectations above stand, "the second round" read as the other rounds.

Decision: if the biases repeat, v draws each arena's biases around the measured ones (their spread from the
repeats), and a brain could learn its gait's table standing on a mat; if they do not repeat, v stays a draw, its sd
set to the measured spread, and the walls stay the only mend.

Actual (17:31; 2 of 6): the first run gave no truth (the tag read in 18.7 % of its frames, nearly all with the robot
standing in the middle). The second run, 17:11-17:29: the tag tilted away from the camera, unread after parts 1 and 2,
so the robot was turned by hand 180° and the tag was read in every pause but one (after part 14 it had walked to the
frame's edge and was put back). The camera's turn of a part is the tag's heading in its film's last second less its
first (the robot stands then); the turns add their whole laps. Data in the session's files (overhead2: films, tracks,
npz); bias = (summed - camera) / the part's seconds, standing bias (-0.345 °/s) already taken off by the robot.

![Each gait's added bias, and the true turn of the walking gaits](images/overhead-bias.png)

- Tag read in 90 % or more of the walking frames: no (56-100 % a part, parts 3-14; 0 % in parts 1-2).
- Forward and back adds 0.05 °/s or more: no (-0.028, +0.010, +0.007); aside: yes (-0.064, -0.066; part 1 unread);
  treading: no (+0.027, +0.089, -0.028).
- Each part's bias repeats within 0.05 °/s: no; forward and aside do, treading (0.12 apart), left (-0.16, -0.32,
  -0.15) and right (+0.33, +0.10, +0.17) do not.
- The turns' signs as in the gyro session: yes (left -0.21 °/s on average, right +0.20).

The finding the plan did not ask about: walking forward and back really turns the body, 0.57-0.83 °/s to the left
(17-25° in 30 s), and aside 0.2 °/s; the gyro sees it right. The first run's 80-97° in 90 s were such turns, not
bias. The turns' biases may be partly a scale error (two laps in 27 s: 0.2 °/s is 0.8 % of the turn); with one turn
rate the two cannot be told apart.

Decision (the plan's rule, the turns do not repeat): v stays a draw. Measured: walking adds about 0 (forward -0.004,
aside -0.065, treading +0.03), turning about 0.2 °/s of the turn's sign, repeats spread about 0.1 °/s. exp225's v0.2
(sd 0.2 °/s for every kind) is about right for the turns and too large for walking. Next: check that the worlds' walking
turns the body like this (0.6-0.8 °/s forward); the gyro follows it, so it costs the dead reckoning nothing.

## Scale session: the gyro's turn scale against a camera above (2026-12-25)

Why: exp229 found that the gyro's turn scale must be known within about 0.2 % (sd) before f4 carries the heading;
the overhead session's turns (two laps in 27 s, one turn rate) could not tell a scale from a bias the turning adds,
and its per-part estimates spread about 0.35 %.

How: the overhead session's stand (iPhone on the tripod, tag id 1 on the claw, robot turned 180° so the tag faces the
camera). Turning in place only, `bash robot/overhead_parts.sh DIR L1,R1,L0.5,R0.5,L1,R1,L0.5,R0.5 laps=5`: five
laps each way at the full turn command and at half, twice; the robot stops when its summed yaw (standing bias taken
off) reads five laps. Each part's camera turn is the tag's heading after less before, plus the whole laps. For each
part, (summed - camera) / seconds = bias + scale x rate; the two rates part the two, by least squares over all eight.

Expected (20:43 on 2026-12-25):

- The tag is read in every pause (the turn's start and end): 70 %.
- The scale comes out within ±0.15 % (two standard errors under 0.3 %): 55 %.
- The scale is about the exp227 figure, -0.8 % ± 0.4 %: 50 %.
- The turning adds a bias of under 0.1 °/s once the scale is taken off (the turns' biases were a scale): 45 %.

Decision: if the scale is pinned within ±0.15 %, it is the robot's calibration (taken off the gyro before f4), and the
worlds draw the residual with letter e at that error; if not, the session is repeated with more laps or the robot
calibrates itself by spinning and reading the walls.

Actual (21:02; 4 of 4): run 20:44-21:01, battery 11.6 V, data in `runs/scale1` (films, tracks, `overhead.npz`, log);
`python robot/scale_fit.py runs/scale1 OUT.png`. The tag was read in every pause and in 64-90 % of the turning
frames; each part's gyro sum stopped at 1799.0-1799.7° against a camera's 1785-1839°.

![The gyro's error against the true turn rate and against time](images/scale-session.png)

- The tag read in every pause: yes (8 of 8).
- The scale within ±0.15 %: yes, -0.91 % ± 0.09 % (one standard error; ± 0.08 with a bias of its own for each pair of
  parts).
- About exp227's -0.8 % ± 0.4: yes.
- No bias added by turning once the scale is off: yes; a bias in the turn's sign comes out -0.04 ± 0.07 °/s, and the
  left and right parts at both rates lie on one line.

The finding the plan did not ask about: the bias left after the robot's standing one is about 0 at the start and then
drifts by -0.019 ± 0.005 °/s a minute (-0.25 °/s after 13 minutes), perhaps as the robot warms while turning; at
one turn rate it looked like the turns' biases differing between repeats (the overhead session's 0.1 °/s spread). The
worlds' gyro bias (letter g) is a constant per arena.

Decision: the robot's gyro calibration is a scale of -0.91 %: its yaw rate is divided by 0.9909 before any summing (a
residual of about 0.1 %, exp229's 0.1 % arm judges it). Next: put it into the robot's yaw sum, and check whether the
bias drift is a warm-up that settles or a wander for f4's bias state (hH) to follow (the gyro session's part A).

Added at 21:09: commit f127e47 takes the scale off the robot's yaw (`walk_brain.GYRO_SCALE`, used by `body_server`'s
heading and the brain's turn rates; `gyro_session` keeps the raw gyro to measure it again). The drift fits a warm-up:
the robot was switched on at 20:44, cold, and in the gyro session the bias went from -0.28 to -0.37 °/s as the CPU
warmed from 25 to 38 °C, levelling off after about 15 minutes; on a robot that lives switched on, it is the bias
following the CPU's temperature (whether f4's bias state keeps up is untested: the worlds' bias is constant).

## Battery session: how long the battery lasts, and what each move costs (prepared 2026-12-26)

Planned at 16:00. **Question**: how long does the robot live on a full battery, and what do lying, standing,
treading, turning, walking forward and aside each cost against one another? **Why**: the flat world's battery is
invented (Flat world: 600 s treading, the drain 1 + 0.30 turn² + 0.87 forward² + 0.55 sideways², lying 0.3); every
brain since the mats learnt its habits (when to set out, when to lie down) on these numbers. The robot has no current
sensor, so the voltage tells it: under a load it sags by the current times the pack's resistance (the sag of a move
against lying is its current in one unit), and across a cycle it falls by what the cycle took (walking cycles against
lying ones, in turn at the same charge, give their drains' ratio).

**Setup** (`robot/battery_session.py gaits/omni5.npz`, checked in the model with `robot/sim_robot.py`: the headings
held within 2°, the robot ended 0.1 m from its start): from a full battery, cycles walk, walk, rest until the voltage
at rest falls to 11.1 V. A walk cycle lies released 40 s, reads all 23 servos' temperatures (and their voltages, if
the SDK reads them), stands 20 s (the gyro's bias at its end), then turns left 10 s and right 10 s, treads 15 s,
walks forward 8 s and back as long, aside left 8 s and right 8 s, all at full command, the gyro holding the heading
in all but the turns. A rest cycle lies released 120 s. Logged every second: the battery, the CPU's temperature, the
gyro lying, the sonar walking; per move each leg servo's tracking error. The robot faces a wall 1.5-2 m away
(forward stops at 0.4 m): the sonar's ranges give the speed forward against the voltage. A servo at 70 °C lies it
down until all are 10 °C cooler. No overhead camera.

**Expected**:

- It reaches 11.1 V at rest after 60-150 min: 50 %.
- The sag walking forward is 1.2-2.5 times the sag treading (the model's 1.87): 50 %.
- The voltage falls 2-6 times faster a minute across walk cycles than across rest cycles: 55 %.
- Lying costs 0.15-0.45 of treading (the model's 0.3): 40 %.
- The speed forward near 11.1 V is within 10 % of the full battery's: 60 %.
- No servo reaches 70 °C: 70 %.
- The gyro's bias lying wanders less than 0.1 deg/s over the session: 60 %.

## Servo temperatures (both sessions)

`servo_temps.py LABEL` reads the 18 bus servos' own temperature sensors into `servo_temps.json`: at the start
(`temps-start`), right after the last walk (`temps-after-walks`) and, in the main session, after 3 minutes of rest
(`temps-rest`). How fast walking heats them and rest cools them is what a "fatigue" drive (servo heat as a second need,
[Goals and plan](Goals-and-plan)) needs before it can go into the flat world, instead of guessed constants.
