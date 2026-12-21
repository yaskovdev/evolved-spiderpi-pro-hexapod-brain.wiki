The higher brain does not need the legs, so it is evolved in a flat world (`spider/world2d.py`, numpy, no MuJoCo): the
robot is a disc 28 cm in radius that moves as the walking brain omni3 does the commands, in a square arena 2.5–4 m
across with up to eight round obstacles, and senses only the ultrasonic range ahead (three rays 8° apart from the
sonar's place, up to 4 m, with noise and dropouts). Tracked in issue
[#6](https://github.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/issues/6).

- **Body:** for commands of 1 the disc moves at omni3's speeds in MuJoCo ([Walking on command](Walking-on-command)):
  19.5 cm/s forward, 16.8 back, 8.8 sideways, 29 °/s turning. Every episode scales them by its own errors (10%) and adds
  a drift; a new command is reached with a lag of 0.5 s. Touching a wall or an obstacle stops the disc there.
- **Brain:** a tiny recurrent network: the range and 4 hidden tanh units (fed back) to the turn, forward and sideways
  commands, 39 parameters. It decides once a second, as the walking brain was evolved with commands held for seconds.
- **Drive:** wander without bumping into things. The fitness of a 60 s episode is the floor area visited (cells of
  25 cm) minus 1 m² for every second in contact with something; the distance walked would be cheated by circling.
- **Search:** separable CMA-ES as for the gaits, population 64 × 16 episodes: 0.2–0.4 s a generation on a MacBook's
  CPU, so the GPU is not needed yet.

world2d-wander1 (1000 generations, about 5 minutes; champion at generation 740): on the 16 test arenas it walks 11.1 m
in 60 s, nearly the most it can (11.7 m), visits 2.4 m² of cells and never touches anything. Random brains score about
-14 on average.

![world2d-wander1 on four test arenas: the path in blue, red where it touched something](https://github.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/raw/master/docs/world2d-wander1.svg)

```
.venv/bin/python -m spider.world2d evolve --run runs/world2d-wander1 --generations 1000
.venv/bin/python -m spider.world2d show runs/world2d-wander1/champion.npz world.svg
```

## In MuJoCo

`spider/wander.py` runs both brains together in MuJoCo: the higher brain reads the sonar (the same three rays, cast
with `mj_ray` at the walls and obstacles) and gives omni3 its commands once a second, in the same arena as the flat
world's seed. No disc: the robot walks on its six legs. On the first four test arenas, in 60 s:

| Arena | MuJoCo: walked, visited, touching | Disc: walked, visited, touching |
|---|---|---|
| 1000000 | 11.4 m, 1.88 m², 0 s | 11.9 m, 1.69 m², 0 s |
| 1000001 | 11.9 m, 3.12 m², 0 s | 11.2 m, 3.06 m², 0 s |
| 1000002 | 11.6 m, 2.69 m², 0 s | 10.9 m, 2.81 m², 0 s |
| 1000003 | 11.1 m, 2.00 m², 0.1 s | 10.0 m, 1.94 m², 0 s |

The higher brain carries over from the disc to the legged model: it walks as far, covers as much and touches next to
nothing. Without randomised physics so far.

```
.venv/bin/python -m spider.wander runs/world2d-wander1/champion.npz gaits/omni3.npz 1000001 wander.gif
```

## A robot unlike the model: wander2

The real sonar and the real omni3 will differ from the flat world's assumptions in ways we do not know yet. So
`evolve --robust` gives every episode its own sensor and walk, drawn at random: beam half-width 3–20°, noise
0.5–5 cm, 0–15 % of readings lost, a blind zone of 2–15 cm (reads the maximum), reach 2–4 m, speeds off by ±30 % and
a lag of 0.3–1 s. `score BRAIN` gives both test scores (16 arenas, 60 s):

| Brain | Nominal | Robust: score, episodes with contact |
|---|---|---|
| wander1 | 2.41 | 0.10, 62 % |
| world2d-robust-wander-h4 (hidden 4) | 1.24 | 1.42, 6 % |
| **wander2** = world2d-robust-wander-h8 (hidden 8) | 1.65 | 1.70, 31 % (0.4 s each on average) |

wander1 is tuned to the nominal world and falls apart outside it; wander2 covers less in the nominal world but keeps
working in all of them. In MuJoCo with omni3 (arenas 1000001–1000006) wander2 touched nothing, wander1 0.1 s twice;
wander2 covers 2.1 m² on average, wander1 2.4. Robot session 1 tries both
([#7](https://github.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/issues/7)).

```
.venv/bin/python -m spider.world2d evolve --run runs/world2d-robust-wander-h8 --robust --hidden 8 --generations 1500
.venv/bin/python -m spider.world2d score gaits/wander2.npz
```

## At the real speeds: wander3

Robot session 0 measured omni3 faster than the model (0.235 m/s forward, 0.19 back, 0.088 sideways, 31.5 °/s), and
the disc got these speeds (commit 95c6eed). There wander2's robust score falls from 1.70 to 0.47. Evolved again from
wander2 with `--robust` at the new speeds, 2000 generations (best test at 770), it is **wander3**:

| Brain (real speeds) | Nominal | Robust: score, episodes with contact |
|---|---|---|
| wander1 | 2.23 | −1.84, 75 % |
| wander2 | 1.87 | 0.47, 62 % |
| **wander3** | 1.63 | 1.87, 25 % |

In MuJoCo with omni3 (the real servo, arenas 1000001–1000004) all three touch nothing or almost nothing; wander3 walks
57.8 m and covers 7.4 m² in all, wander2 56.5 m and 7.1 m², wander1 55.0 m and 9.7 m². Robot session 1 runs wander1,
wander2 and wander3, one each.

```
.venv/bin/python -m spider.world2d evolve --run runs/world2d-real-speeds-robust-from-wander2 --init gaits/wander2.npz --sigma 0.15 --population 64 --episodes 16 --robust --generations 2000
.venv/bin/python -m spider.world2d score gaits/wander3.npz
```

Next ([#5](https://github.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/issues/5)): fit the sonar to the real
sensor ([Measuring the sonar](Measuring-the-sonar)) and run both brains on the Pi.

## Rules and reality

Every rule of the flat world either matches the real robot (measured) or is an assumption, which can mislead
evolution without anyone noticing. Experiments 14–19 spent a day on one: the 6 cm margin made eating by a wall count as
touching (Experiments, 20). Check here before blaming the brain; turn assumptions into measurements when the robot can.

| Rule (code) | In the room | Status |
|---|---|---|
| The body is a disc, radius 0.28 m (`RADIUS`) | Six legs that reach out and step; corners, not a circle | Assumption; check in MuJoCo |
| Speeds forward / back / sideways / turn | Robot session 0: 0.235, 0.19, 0.088 m/s, 31.5 °/s | Measured |
| Speed error ±10 %, drift, lag 0.5 s (`SPEED_ERROR`, `LAG`) | Unknown; robust episodes spread them wide | Assumption, covered by robust |
| Drift at any command (the gait treads in place): each arena its own, mean sizes 2.2 mm/s forward/back, 1.2 mm/s sideways, 0.17 °/s turning, growing off the other axes as in MuJoCo; camera field 73° | Measured: omni5 before an AprilTag, 4 minutes | Robot sessions, "Drift session" (commit 5d870f5) |
| An obstacle stops the disc; it slides along | Legs may snag, push or climb | Assumption |
| Closer than 6 cm counts as touching (`--margin 0.06`) | Brushing a wall is harmless | Assumption, misled 14–19 |
| Touching costs a minute of life a second (`COLLISION`) | Only hard knocks may hurt (servos, shell) | Our choice; to be replaced by knocks |
| Sonar: 3 rays ±8°, noise 1 cm, 2 % dropouts, 4 m (`SONAR_*`) | See Measuring the sonar | Partly measured |
| Camera: a tag within its field (±36.5°), 2 m, slant under 60°, 10 % missed | The AprilTag detector on the robot's camera | The field measured (2026-12-12); the reach and slant an assumption, weighed in exp173 |
| Eating: within 0.5 m facing a tag for 3 s (`EAT_RANGE`, `EAT`) | The same rule, run on the robot | True by definition |
| Battery: virtual, 600 s treading in place (the gait never stops), the drain 1 + 0.30 turn² + 0.87 forward² + 0.55 sideways² (1.87 at full speed forward), 0.3 lying (asleep, servos released) | Virtual on the robot too; the real one drains otherwise | The shape from the servos' squared torque in MuJoCo (spider/drift_check.py); lying a guess from the voltages (heat session 2); the current not measured yet |
| Heat (`--heat measured`) | Fitted to the hottest servo, heat session 2 | Measured |
| A square arena 2.5–4 m, round obstacles, tags on walls | A room: furniture, corners, legs of chairs, people | Assumption |
