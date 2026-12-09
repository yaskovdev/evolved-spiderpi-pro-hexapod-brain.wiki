Time on the real robot is short (one battery, about 30 minutes, until the [bench supply](Power-supply) is in), so
it is spent on sessions prepared in advance: `robot/session.py` walks through the steps one by one, says how to set
the robot up for each, and saves everything into one folder.

## Before: check it in the model

`robot/sim_robot.py` runs the robot's scripts unchanged on the Mac against the MuJoCo model, in real time, through a fake
Hiwonder board (servos, IMU, battery) and a fake I2C bus with the sonar, in an arena of the [flat world](Flat-world):

    python robot/sim_robot.py robot/wander_robot.py gaits/wander1.npz gaits/omni3.npz 30
    yes '' | python robot/session.py --sim --only wall-1,forward-to-wall,wander-1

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
| `wander-1..3` | both brains, 60 s each, filmed; wander-3 with wander2 ([robust](Flat-world#a-robot-unlike-the-model-wander2)) | the walking skeleton end to end ([#5](https://github.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/issues/5)) |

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

## Servo temperatures (both sessions)

`servo_temps.py LABEL` reads the 18 bus servos' own temperature sensors into `servo_temps.json`: at the start
(`temps-start`), right after the last walk (`temps-after-walks`) and, in the main session, after 3 minutes of rest
(`temps-rest`). How fast walking heats them and rest cools them is what a "fatigue" drive (servo heat as a second need,
[Goals and plan](Goals-and-plan)) needs before it can go into the flat world, instead of guessed constants.
