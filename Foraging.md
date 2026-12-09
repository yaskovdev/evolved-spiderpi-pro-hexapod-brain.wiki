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
  bearing and distance in; omni3's three commands out (142 parameters).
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

## Next

Robust foraging (running: from forage1 with `--robust`), slower food, then forager + omni3 in MuJoCo, then the Pi with
the robot's camera ([#8](https://github.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/issues/8)).
