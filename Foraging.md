The first drive beyond wandering: homeostasis ([Goals and plan](Goals-and-plan),
[#8](https://github.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/issues/8)). `spider/forage2d.py` is the
[flat world](Flat-world) with a virtual battery and food.

## The world

- **Battery:** lasts 120 s standing, 1 / 1.5 as long walking flat out; at zero the robot dies. Each episode starts with
  60–100 % of a charge and lasts 240 s.
- **Food:** two AprilTags on different walls. The robot eats by staying within 0.5 m of one, seeing it, for 3 s: the
  battery fills up, and that tag is gone for 60 s.
- **Camera:** ±30° field of view, sees a tag up to 2 m away, facing it within 60°, not behind an obstacle, and misses
  it in 10 % of frames.
- **Brain:** a recurrent network, 8 hidden units, once a second: the sonar, the charge, whether it sees a tag, its
  bearing and distance in; omni3's three commands out (139 parameters).
- **Fitness:** minutes alive minus 1 for every second touching something (at most 4.0). Only this is the test score.

## How it learnt

From zero weights, nothing: in 2000 generations no brain ever ate. A hand-made "turn until you see a tag, then walk to
it" eats 3–6 times an episode, so the food can be reached; but evolution found it cheaper to stand still and save the
charge (2–4 m walked in 80 s), and never came close to a tag. A bonus for every meal alone did not change that.

What worked:

- **Start from a wanderer:** the forager starts as [wander2](Flat-world#a-robot-unlike-the-model-wander2) (the new
  inputs start at zero), so it walks and keeps off the walls from the first generation.
- **A hint on the way:** in evolution, but not in the test, +0.5 for every meal and +1 for every minute seeing a tag
  within 1 m.
- Walking costs half as much again as standing, not twice as much.

Without the near hint the same start found nothing either.

| Run | Test (nominal) | Meals | Lives 240 s | Robust test |
|---|---|---|---|---|
| forage2d-forage-h8 (zero, no hints) | 1.27 | 0 | 0 % | 1.26 |
| forage2d-from-wander2-meal (meal bonus only) | 1.30 | 0 | 0 % | 1.24 |
| **forage1** = forage2d-from-wander2-meal-near, gen 1470 | 2.92 | 2.8 | 50 % | 0.82 |
| forage2d-robust-from-wander2-meal-near, gen 270 | 1.05 | 1.1 | 12 % | 1.94 |

![forage1 on four test arenas: tags in green, the path in blue (fading as the charge runs down, red where it touched),
meals in orange, death as a cross](https://github.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/raw/master/docs/forage1.svg)

forage1 often finds a tag and **camps by it**: it waits until the tag grows back (60 s is shorter than the charge
lasts) and eats again. That is a fair answer to the world as it is; food that regrows slower than the battery lasts
would make it go on to the other tag.

```
.venv/bin/python -m spider.forage2d evolve --run runs/forage2d-from-wander2-meal-near --init gaits/wander2.npz --sigma 0.3 --meal 0.5 --near 1 --generations 2000
.venv/bin/python -m spider.forage2d score gaits/forage1.npz
.venv/bin/python -m spider.forage2d show gaits/forage1.npz forage.svg
```

## In 3D: forager + omni3 in MuJoCo

The forager drives the evolved gait [omni3](The-real-robot) in MuJoCo (`spider/forage.py`): camera at the sonar,
tags hidden behind obstacles via `mj_ray`. Combined commands (walk + turn) add up nearly linearly, so the 2D model of
motion holds. But the 3D body comes up to 0.22 m from a wall, where the disc (radius 0.28 m) never goes, and stays in
contact long. Hence `--margin 0.06`: closer than radius + margin counts as touching in 2D.

Mean fitness over 8 arenas (seeds 1000000–1000007):

| Brain | MuJoCo | Disc |
|---|---|---|
| forage1 | 0.53 | 2.18 |
| forage2d-half-robust-from-forage1 (`--robust 0.5`) | 1.12 | 2.95 |
| forage2d-slow-food-from-forage1 (`--regrow 180`) | 1.49 | 1.54 |
| **forage2** = forage2d-margin-half-robust-from-forage1 (`--margin 0.06 --robust 0.5`) | **2.24** | 2.08 |

Lesson: the margin closed the gap; the disc score alone overrates brains that skim walls. forage2: nominal test 2.62
(lives 240 s in 56 %), robust 2.27, in MuJoCo 2 meals on 6 arenas of 8.

![forage2 in MuJoCo](https://github.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/raw/master/gaits/forage2.gif)

```
.venv/bin/python -m spider.forage gaits/forage2.npz gaits/omni3.npz 1000000 forage2.gif --speed 8 --size 560 380
```

Slower food with the margin, `forage2d-margin-slow-food-from-forage2` (`--regrow 180`, 3000 gens), gained nothing: at
regrow 180 its champion scores 1.95 in 2D (forage2 1.97) and nobody lives the whole 240 s; in MuJoCo 1.82 vs 1.59
(8 arenas, within the noise). The food that regrows in 3 minutes is too far apart for two tags and 120 s of battery.

A step in between, `forage2d-margin-regrow120-from-forage2` (`--regrow 120`), learnt its own world in 2D (2.34 vs
forage2's 1.88 at regrow 120) but not in MuJoCo (1.37 vs 1.59), and lost at regrow 60 (MuJoCo 1.56 vs 2.24): kept
forage2.

Full robustness with the margin, `forage2d-margin-full-robust-from-forage2` (`--robust 1.0`): nominal 1.85, robust 2.11,
MuJoCo 2.33 (forage2: 2.62, 2.27, 2.24). A different sonar and walk in every episode cost more at home than it gained
abroad; half robust stays.

### At the old speeds: more tags, a bigger brain

Before the disc got the real robot's speeds (commit 95c6eed), all from forage2 (test score on their own world):
three tags regrowing in 180 s 2.37, four tags 2.77 (`--foods 3/4 --regrow 180`); 16 hidden neurons (`--hidden 16`)
2.06 with half robustness, 2.56 with three tags. None was carried further: the world changed under them.

### At the real speeds

The disc now walks as fast as the real omni3 (forward 0.235, back 0.19, sideways 0.088 m/s, 31.5 °/s); forage2 falls
from 2.62 to 1.42 nominal and from 2.27 to 0.95 robust. Retrained from forage2 (`runs/forage2d-real-speeds-*`, started
at 95c6eed): with half robustness and the margin, 1000 generations, nominal 2.76, robust 1.40, lives 240 s in half the
episodes; but in MuJoCo 1.36 against forage2's 2.24. MuJoCo still has the slow servo (issue
[#11](https://github.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/issues/11)): the 3D gait walks about 20 % slower
than the robot, so the check is unfair to a brain made for the real speeds. Not saved until MuJoCo gets the real servo.
Running on: these to 2500 generations, a 16-neuron variant, and a wanderer from wander2 (`world2d evolve --init`).

## Fatigue: the servos' heat (2026-12-09)

`--heat` adds a second need: the servos warm up and, when too hot, stop the robot until they cool; the brain feels the
temperature as a seventh input. The first model (`--heat`, kept for the old brains) was guessed: one time constant of
950 s, 60 °C "hot", walking heating more than standing. With a battery of 300 s the robot starved long before heat
mattered (hence `--life`).

Heat session 2 on the robot ([Robot sessions](Robot-sessions)) measured it, and `--heat measured` (commit 56eb847) is
fitted to the hottest servo (rms 0.9 °C over 10 minutes walking, 5 lying, 3 standing):

- two parts, a fast one (39 s, 32 % of the rise) and a slow one (1120 s), both towards room + 79 °C;
- standing heats as much as walking; only lying (servos released) cools, so the robot lies when the brain asks for less
  than 0.1 of any move, and while overheated;
- it stops at the servos' own limit, 85 °C, and stands up again at 70 °C (a guess).

In the sim it gives +22 °C in the first minute of walking and +44 °C after 10 (the robot: +21 and +39). The old
forager in this world: 7.6 / 5.2, never overheats in 900 s (hottest 73–76 °C), never rests. Evolving it in the measured
world: `runs/forage2d-measured-heat-life300-4foods-regrow30` (from the heat forager, robust 0.5, margin 0.06; 1500
generations, best test 11.6). Its champion (`score ... --heat measured --foods 4 --regrow 30 --life 300`): 8.8 / 10.0,
lives the whole 900 s in 100 % / 94 % of episodes, 18 / 15 meals. It has not learnt to rest either: it walks until the
servos hit 85 °C and the forced stop (32 s overheated, hottest 84 °C), so the robust score grew from finding more food,
not from cooling. Lying
down to cool is the first behaviour the walking skeleton needs beyond walking and eating; the robot's scripts don't do
it yet (`walk_brain` would lie down below REST and stand up again).

## Next

Three tags with slow food (running: forage2d-margin-3foods-regrow180-from-forage2, `--foods 3 --regrow 180`,
[#9](https://github.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/issues/9)), then the Pi with the
robot's camera ([#8](https://github.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/issues/8)).
