## Connecting to it

Out of the box the robot is its own WiFi access point, so a computer on it loses the internet. The WonderPi app (iOS)
moved it to the home WiFi: in its LAN mode, with the phone on the home 2.4 GHz network, the app writes the network into
`/etc/wifi/wifi_conf.py` on the robot. Then, with the IP address the robot got there, `ssh pi@<ip>` (the default
password of the image; `ssh-copy-id` for a key). Nothing else needed changing: after a reboot the robot joins the home network
by itself, at the same address (if it cannot, it falls back to its own access point).

## Matching the model to it

`robot/capture_sdk_gait.py` runs on the robot (Raspberry Pi 5, over ssh, with the Hiwonder service stopped) and
records into `robot/captures/sdk_gait_capture.json` the stand of the SDK, every servo command of its walking
(`ik.go_forward(ik.initial_pos, 2, 50, 80, 2)`, what the joystick and the remote control of the app use), and servos
1-3 (one leg) read back while it walks. The inverse kinematics of the SDK is compiled, but it takes the legs 44.6, 75.0
and 136.5 mm long, as the CAD check found. Run on the robot with a fake servo board (`robot/calibrate_sdk_ik.py`), it gives the servo positions for
27 positions of each foot: a linear fit turns positions into the joint angles of the model within 3 positions (0.7°).

The walking of the SDK is a tripod with inverse kinematics: 10 commands per cycle, 80 ms each, 50 mm steps; each leg
is in the air for 3 of the 10, so all six feet stand for a fifth of the cycle. The servos do not keep up: they lag
behind the commands like a first-order system with a time constant of 0.12-0.17 s and cover only 55-65% of the
commanded swing at this 1.25 Hz rhythm. The model followed its commands almost exactly, so it now has a first-order lag,
`SERVO_TAU` = 0.14 s (randomised ±30% per episode). Under load the femurs of the real robot also sag twice as far as
in the model (14 positions in the stand against 7), so the servos are softer too.

A check on the floor (`robot/walk_sdk.py`): 10 cycles of the SDK walking (8.24 s) took the real robot 31.5 cm forward,
fairly straight, against 50 cm by design. The model walked 55.9 cm with its old servos, 39.2 cm with the lag, and
32.9 cm with the servo stiffness `SERVO_KP` halved as well (20 → 10 N*m/rad), as the sag suggests (31.7 ± 5.1 cm over
20 randomised episodes). With both, the simulated leg follows the recorded one within 2-7 positions (0.5-1.7°) instead
of 12-16.

All gaits below were evolved with the old, fast and stiff servos. With the fitted ones they lose a lot (test on flat
ground and on bumps up to 2, 4, 6 cm):

| Gait | Old servos | Fitted servos |
|---|---|---|
| sdk (stock, `spider/stock.py`) | 0.50, 0.48, 0.25, -0.02 | 0.20, 0.24, 0.04, -0.16 |
| ik-tripod (`spider/baseline.py`) | 1.26, 1.21, 0.97, 0.50 | 0.90, 0.92, 0.65, 0.27 |
| gait4 | 1.50 (flat) | 0.94, 0.98, 0.80, 0.26 |
| mod1 | 1.60, 1.54, 1.18, 0.42 | 0.56, 0.63, 0.27, -0.07 |
| cpg1 | 1.47, 1.24, 0.44, -0.24 | -0.23, -0.18, -0.30, -0.40 |
| rough-cpg1 | 1.25, 1.27, 1.23, 1.14 | 0.15, 0.18, 0.13, -0.01 |
| rough-cpg1-ft | 1.18, 1.11, 0.96, 0.81 | 0.57, 0.51, 0.39, 0.19 |
| rough-mod1 | 1.47, 1.46, 1.41, 1.30 | 0.28, 0.39, 0.27, 0.05 |

The evolved gaits step at 1.5 Hz and counted on servos reaching their targets: with the lag their steps get shorter,
their feet slide and hit the bumps. They need evolving again on the fitted servos. The gaits made by hand from the
geometry (ik-tripod, and gait4, evolved from it) hold up best. The stock gait of the SDK walks 4.1 cm/s in the model,
its stance feet sliding 6.4 cm/s, on more than four feet on average. The two forward gaits of the app buttons (action
groups `go_forward_low` and `go_forward_middle`, 4 keyframes without inverse kinematics) score -0.03 and 0.18: the
middle one walks 12 cm/s but slides 26 cm/s.

The first evolved gait on the real robot: `robot/walk_brain.py` runs gait4 on the Raspberry Pi itself, 25 times a
second as in the simulation (with the `spider` package copied next to it). Reading all 18 servos takes the whole 40 ms
period, so each period reads half of them in turn. gait4 turns out not to use its senses at all (the model walks the
same with them fixed), so this costs it nothing. It walked 63.5 cm in 4 s and 127 cm in 8 s, about straight: 16 cm/s,
four times the stock gait at its default settings (stride 50 mm) and faster than the model's 12.8 cm/s (logs in
`robot/captures/walk_gait4*.json`). Before switching the robot off, `python3 robot/shutdown.py` on it prints the battery
voltage and powers the Raspberry Pi off.

The IMU's axes, found by tilting and turning the robot by hand: x right, y forward, z up, the gyro in degrees a second.
Its roll rate comes only in steps of 15.6 degrees a second (apparently the board loses the low byte), and its pitch rate
drifts by a few degrees a second, so `walk_brain.py` measures the bias while the robot stands. The gaits from scratch on
the real robot, 4 s each (the model's distance with nominal physics in brackets): mod1 58 cm with the IMU fed as level
and 54 cm with the real one (48.6), rough-mod1 42 cm with the real IMU (38.5), all about straight (`robot/captures/walk_*.json`). On flat ground they
hardly need the IMU, in the model as well. The real robot again walks 10–30% farther than the model.

mod2 (`gaits/mod2.npz`) is mod1's brain evolved again from zero weights on the fitted servos, on the GPU (population
48 × 4 episodes, 400 generations): test 1.52, where mod1 gets 0.56 with these servos. In the model it walks 88 cm in
4 s with nominal physics (85 ± 8 cm randomised), the real robot 87 cm, about straight with a slight turn to the left
(`robot/captures/walk_mod2_imu.json`): a gait evolved on the fitted servos walks on the real robot as in the model.

mod3 (`gaits/mod3.npz`) is the same from zero weights with a population of 384 × 8 episodes, 800 generations: test
1.75, as jerky as mod2 (1.87 against 1.89 on `--smooth`'s measure, see [Walking on command](Walking-on-command)). Its step size grew to over 20 times the
weights without the test falling, so its units probably work as switches, which do not care how large the weights are.
Not tried on the real robot yet.

mod4 (`gaits/mod4.npz`) is mod3 trained on with `--smooth 0.3` (sigma 0.05: 0.3 broke it, its weights are large; 1000
generations): nearly as fast (1.72 without the penalty against 1.75) with a third of the jerk (0.66 against 1.87).

On the real robot mod4, turn2 and omni1 ([Walking on command](Walking-on-command)) twitched and floundered instead of walking. Its logs show why: the
commands changed about ten times as sharply as in the model (the RMS of their second difference 93–109 servo pulses
against 10.5), and replaying the logged senses through the brain offline, the jerk goes with gravity. The model fed the
body's exact orientation, the robot the accelerometer, which also feels every foot landing: from one period to the next
its gravity changed by 0.2–0.35, the model's by 0.003. The brains evolved for many episodes have strong weights, and the
noise drives them into a loop with the body's shaking. With gravity fed as level (`level`) the same brains walked
smoothly on the real robot: RMS 15–19 (`robot/captures/walk_*_level.json`). Walking that way the real accelerometer
still shakes more than the model's (its steps 0.14–0.2 g against 0.06–0.09), standing it is quiet (0.002 g;
`imu_standing.json`).

So now the model senses as the robot does: gravity comes from the model's accelerometer with an added vibration
(0.05–0.2 g, drawn per episode) and a small offset, smoothed the same way in the model and on the robot
(`GRAVITY_SMOOTHING` in `spider/brains.py`: each sample moves the estimate 0.3 of the way); each period only half the
servos are read, in turn, as `walk_brain.py` does; the roll rate comes in the gyro's steps. Without the smoothing the
model now reproduces the real jerk (mod4 76–86, mod2 42–170); with it, 25–31. The gaits' scores with these senses are
a little lower (mod4 1.43 against 1.50 on the first test seed with nominal physics), as they were evolved with the
clean ones.

Trained on with these senses (`--smooth 0.3`, sigma 0.05, 1500 generations, population 96 × 8 episodes), the three
brains got both faster and smoother. On the 16 test seeds, without the jerk penalty, with the penalty itself, and the
RMS of the second difference of the commands in servo pulses:

| gait | from (its fitness, jerk, commands' jerk) | fitness | jerk | commands' jerk |
|---|---|---|---|---|
| mod5 (`gaits/mod5.npz`) | mod4: 1.30, 2.27, 28 | 1.71 | 0.63 | 11 |
| turn3 (`gaits/turn3.npz`) | turn2: 1.17, 1.92, 24 | 1.38 | 0.85 | 16 |
| omni2 (`gaits/omni2.npz`) | omni1: 0.45, 1.05, 20 | 0.67 | 0.46 | 12 |
| omni3 (`gaits/omni3.npz`), 1000 generations more | omni2: 0.67, 0.46, 12 | 0.72 | 0.47 | 12 |
| `runs/sense-omni1`, 4000 generations (best at 3930) | omni3: 0.72, 0.47, 12 | 0.73 | 0.44 | 11.6 |
| omni4 (`gaits/omni4.npz`): `runs/sense-omni2`, sigma 0.03, 2000 generations (best at 1940) | sense-omni1: 0.73, 0.44, 11.6 | 0.77 | 0.44 | 11.7 |
| training (`runs/rough-sense-omni1`) | a champion between omni2 and omni3, on 3 cm bumps, 1500 generations | | | |

sense-omni1 is a little better than omni3 everywhere (on 2/3/5 cm bumps 0.713/0.598/0.258 against 0.684/0.586/0.233),
but by 1–4 %: not enough to replace omni3. sense-omni2 fine-tuned it with a fresh, smaller step and became omni4: against omni3 0.766/0.744/0.615/0.275 on
flat/2/3/5 cm bumps (7, 9, 5 and 18 % better). With the real servo (see Robot-sessions, session 0b) it is not clearly
better: forward and back the same (0.92/0.93 m in 4 s against 0.90/0.87), sideways faster (0.53/0.55 m against
0.42/0.46) but turning on the way (17° and -9°), turning slower (242° in 8 s against 265°). omni3 stays the one to use
until omni4 is tried on the robot.

Their commands' jerk is now at or below what the real robot showed walking smoothly with `level` (15–19).

On the real robot they walk as smoothly as in the model, now without `level` too (`robot/captures/walk_mod5*.json`,
`walk_turn3_*.json`, `walk_omni2_square.json`; the commands' jerk, the model's in brackets): mod5 10.9 (11), 10.8 with
`level`, where mod4 without it showed 93–109, going almost straight (-7° in 6 s, 6° in 4 s); turn3 17.5 and 19.5 (16),
turning 24 °/s left and 31 °/s right where 28.6 °/s is asked; omni2 14.9 (12) going forward, back, left and right for
2 s each, its heading off by 2° at the end.

![mod4 before the robot's senses, twitching, and mod5 after them, on the real robot](https://github.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/raw/master/gaits/mod4-mod5-real.gif)

Which senses the gaits use (`python -m spider.senses_used GAIT TASK`, 2026-12-11): the fitness in the model on 16
seeds with groups of inputs held fixed (the joints at the stand, gravity level, the gyro still); ± is the standard error.

| Held fixed | omni5 (omni) | omni3 (omni) | mod5 (walk) |
|---|---|---|---|
| nothing | 0.60 ± 0.03 | −0.07 ± 0.06 | 0.86 ± 0.04 |
| joints | −0.51 ± 0.09 | −1.80 ± 0.15 | 0.10 ± 0.07 |
| IMU (gravity and gyro) | 0.56 ± 0.03 | −0.43 ± 0.09 | 0.91 ± 0.04 |
| gravity only | 0.60 ± 0.03 | −0.03 ± 0.06 | 0.92 ± 0.04 |
| gyro only | 0.55 ± 0.03 | −0.49 ± 0.08 | 0.84 ± 0.05 |

Unlike gait4, all three are closed loops through their own joints: without them they fall apart. The IMU matters
little: omni3 leans on the gyro, omni5 a little, mod5 not at all, and none on gravity (mod5 walks slightly better with
it level). So the noisy accelerometer that made mod4 twitch is now mostly ignored.


## The charging mat's signal

The first mats do not charge: they tell the robot it is on one, as a real charger's current would. Each mat has two
rings (or strips) with a small voltage between them (5 V from USB through a resistor), and the robot has two contacts
on its belly. A mat that only shorts the contacts would fool the robot when both contacts touch the same ring; with
the voltage, the same ring gives nothing, as a real charger would. On the robot the contacts go through a diode bridge
(the robot may stand on the mat either way round) and a resistor to an optocoupler's LED; the optocoupler's transistor
pulls a free GPIO pin of the Raspberry Pi low, so the mat's circuit and the robot's stay apart.

`robot/charge_sense.py` reads the pin 100 times a second and debounces it (charging after 0.3 s of contact, not
charging after 0.3 s without it); `python3 charge_sense.py PIN` prints it each second, for checking the wiring.
`robot/body_server.py ... charge=PIN` adds `charging`, `contact` (the share of the time in contact) and `flickers` to
each answer, so a session's log shows how cleanly the robot's contacts meet the mat.
