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
