Step 2 of the walking skeleton (issue [#5](https://github.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/issues/5),
[Goals and plan](Goals-and-plan), step 6): a higher brain that imagines before it acts, in the flat world with hunger
and fatigue ([Foraging](Foraging)). Code: [`spider/planner2d.py`](https://github.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/blob/master/spider/planner2d.py)
(commit cc6280f and on).

## How it works

- **A world model of its own body**, learned with gradient descent (torch) from its logged random walks (512 episodes,
  348 000 decisions): an ensemble of 5 small networks (2 x 32 tanh units) predicts what a command held for 1 s does:
  the move (forward, left, turn), the battery spent and the servos' warming. Held-out error per second: 1.5 cm
  forward, 1 cm sideways, 2 degrees turning; the rest is each episode's own speed errors.
- **Adapting to its body:** it compares every move with the model's and learns gains on the model's forward, sideways
  and turning moves as it goes.
- **Memory of the world:** a map of 10 cm cells from the sonar (free up to an echo, occupied at it; a reading without
  an echo marks nothing), plus *surprise*: a move much shorter than the model expects marks something in the way; the
  cells visited; the tags seen (pose as the AprilTag detector gives it), and which were eaten or missing, gone for a
  guessed regrowing time.
- **A planner** (random shooting with a warm start, as in PETS, [arXiv:1805.12114](https://arxiv.org/abs/1805.12114)):
  every second, 128 sequences of 8 commands (the last plan shifted, it with noise, standing still), imagined with the
  ensemble in the map, scored by the drives; the first command of the best is done.
- **Drives**, terms of the cost: safety (what the map knows on a ring 3 cm beyond the body), hunger (distance and
  heading error to the nearest remembered food), heat, effort, novelty (unvisited cells) and curiosity (the ensemble's
  disagreement), plus starving in imagination. Their weights are softplus of a linear function of the battery, the
  heat and whether any food is known: 24 numbers, plus the regrow guess, are all that evolution tunes, with the
  fitness only how long the robot lives minus 1 per second touching something. No hints.
- The robot's pose is perfect odometry for now; the real robot will need the tags or the overhead camera.

## Planning or memory? (2026-12-09)

Is the planner better only because it remembers more? The same hand-set drive weights, the 16 test episodes of 900 s
(battery life 300 s, 4 tags, regrow 30 s, heat), nominal / robust (every episode its own sonar and walk):

| Variant | Lived the whole 900 s | Meals | Touching (s) | Fitness |
|---|---|---|---|---|
| Full: 8 decisions ahead, memory | **100 % / 100 %** | 20.4 / 17.1 | **16 / 20** | **−1.0 / −5.1** |
| 4 ahead | 100 % / 100 % | 19.8 / 18.8 | 35 / 32 | −19.7 / −17.3 |
| 2 ahead | 100 % / 100 % | 15.7 / 14.5 | 57 / 54 | −42.1 / −39.0 |
| 1 ahead (greedy) | 88 % / 56 % | 9.2 / 7.8 | 112 / 126 | −98 / −114 |
| No memory (forgets the world every second), 8 ahead | 44 % / 69 % | 7.9 / 10.1 | 167 / 216 | −156 / −203 |
| No memory, 1 ahead | 31 % / 38 % | 4.6 / 4.1 | 283 / 334 | −273 / −324 |
| Full, drive weights evolved (300 generations) | 100 % / 88 % | 23.9 / 21.6 | 4.8 / 27 | 10.2 / −12.5 |
| **Reflex with the planner's memory, no imagination** (evolved, 1500 generations) | **100 % / 100 %** | **48.3 / 43.6** | **2.4 / 14** | **12.6 / 1.3** |
| For comparison: the best evolved reflex forager (8-unit recurrent net, no memory) | 6 % / 0 % | 2.4 / 1.2 | 0.4 / 1.3 | 8.0 / 4.6 |

(`python -m spider.planner2d score start --model runs/planner2d-self-model/model.npz [--horizon N] [--forget]`;
reflex: `python -m spider.forage2d score runs/forage2d-heat-life300-4foods-regrow30-from-heat-4foods/champion.npz --heat --foods 4 --regrow 30 --life 300`.)

Both matter, and they add up:

- **Planning:** with the same memory, looking 1 decision ahead instead of 8 touches 7 times as much, eats half as
  often and survives the whole episode in 88 % / 56 % instead of all. The longer horizon mostly keeps it off the walls
  (a step's danger shows only when it is too late to turn) and gets it to food on a good heading.
- **Memory:** with the same planning, forgetting the world every second survives in 44 % / 69 % and touches 10 times
  as much: the sonar sees only ahead, so without the map the robot backs and sidesteps into walls it saw a moment ago,
  and without the food memory it finds food only by chance.
- With neither, it is still ahead of the reflex forager in survival (31–38 % against 0–6 %), though it touches
  everything: the learned body model with the camera's food alone steers better than the reflex.

Caveats:

- The weights were set by hand for the full planner, so the ablated variants may be handicapped by weights not tuned for
  them. A fairer test evolves each variant's weights.
- By the fitness the reflex forager is still ahead: it hardly ever touches anything (1 point per second), while the
  planner touches 16–20 s. Evolving the planner's drive weights is under way to see whether safety can be bought
  without starving (run `planner2d-drives-life300-4foods-regrow30`).
- The other half of "is it the memory?" is answered below: a reflex given the same memory beats the planner.

### The fair test: a reflex with the planner's memory (2026-12-09)

`--agent reflex` (commit 1594d5d): the same 8-unit recurrent net as the reflex forager, but reading what the planner
remembers: the map's danger in 4 directions around the robot and the vector to the nearest remembered food, plus its
senses. No body model, no imagined futures. Evolved 1500 generations (`runs/planner2d-ablation-reflex-with-memory`,
hints `--meal 0.5 --near 1` while training, none in the test); the planner's drive weights were evolved 300
generations (`runs/planner2d-drives-life300-4foods-regrow30`). Rows in the table above.

**The planner's advantage was the memory.** The reflex with memory survives every episode, eats twice as often as the
planner and touches less, nominal and robust, at a small fraction of the compute (one net step against 128 imagined
futures of 8 decisions each). Imagination added nothing on top of a good memory in this world. What the ablations above
showed as "planning matters" was planning with hand-set weights against planning with fewer steps, not planning against
a learned reflex.

Caveats: one seed so far (seed 2, `runs/planner2d-ablation-reflex-with-memory-seed2`, is running: test about 13 at
generation 700, so far the same picture); the planner's weights got only 300 generations of a few parameters, and its
body model is learned, so its imagination may be the weak part. Planning may still pay where the right move must be
foreseen several steps ahead (dead ends, food behind walls, moving dangers); this world has few such places. Next:
make the world need foresight, or give the reflex's memory to the robot first, as the cheaper brain for the walking
skeleton.

(`python -m spider.planner2d score gaits/memory1.npz`: the champion saved as `memory1`, with its world and body model.)

In MuJoCo, driving omni5 (`python -m spider.forage gaits/memory1.npz gaits/omni5.npz 1000003 memory1.gif --seconds 900
--speed 15 --size 560 380`): 44 meals in 900 s, no touching; on six other arenas of 300 s, 12–16 meals and no touching
(the disc: the same, once 38 s touching). It learnt a round of the four tags:

![memory1 driving omni5 in MuJoCo](https://github.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/raw/master/gaits/memory1.gif)

### Taking food away

What does memory1 do when two of its four tags vanish for good at 300 s (`--remove 300 1 2`, added in
[5b241cc](https://github.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/commit/5b241cc))? Predicted before the
test: it survives on the two left, eats less, and keeps checking the empty spots, since its memory never forgets a
tag; an empty spot is only marked eaten for its guessed regrowth (~42 s).

In MuJoCo (`python -m spider.forage gaits/memory1.npz gaits/omni5.npz 1000003 memory1-remove2.gif --seconds 900
--speed 15 --size 560 380 --remove 300 1 2`; the removed tags dark): lived 900 s, 25 meals (44 without removing),
no touching.

![memory1, two tags removed at 300 s](https://github.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/raw/master/gaits/memory1-remove2.gif)

On the disc, ten arenas of 900 s: meals in the last 600 s fell from 30 to 10 on average (to a third, worse than
predicted), the lowest battery from 0.83 to 0.45, and one robot starved at 847 s. The prediction held in kind: it
keeps walking to the empty spots, and eats less even at the tags left (about 6 meals each in 600 s instead of 10),
since the trips to nothing take the time. Worse than predicted: on three arenas only one of the two remaining tags
had ever been found (memory knows only what it has seen, and memory1 doesn't explore once it has a round), so it
lived on a single tag, 4–6 meals in 600 s. Its memory can't learn that food is gone: forgetting (or regrowth learnt
per tag) is the missing piece.

### A barrier in the way

Then, after the two tags are gone, a barrier: does memory1 find the long way round to the other tag? At 450 s a
row of touching posts (radius 0.12 m) goes up across the arena, through the middle of the way between the two tags
left and across it, with a 1 m gap at its far end, so the only way between them is round through the gap
(`--block 450 0 3`, `forage2d.barrier`, added in
[1214d8b](https://github.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/commit/1214d8b)).

Predicted before the test: it fails. Its map does learn the barrier (the sonar, being stopped), but it reads the map
only next to its body and steers straight at the food it remembers; evolution only ever showed it small round posts,
and nothing in it learns within a life. So it would be stuck in front of the barrier or wander, live on the tag on
its own side, eat much less, and starve on some arenas.

In MuJoCo (`python -m spider.forage gaits/memory1.npz gaits/omni5.npz 1000003 memory1-barrier.gif --seconds 900
--speed 15 --size 560 380 --remove 300 1 2 --block 450 0 3`): lived 900 s, but after 450 s ate only at the tag on
its side, 7 times, and never went through the gap, though the gap is right beside where it spends its time. The
same on arena 1000010.

![memory1, two tags removed at 300 s and a barrier at 450 s](https://github.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/raw/master/gaits/memory1-barrier.gif)

On the disc, the same ten arenas of 900 s, from 450 s on:

| | Meals | Touching (s) | Times it crossed the line between the tags' halves | Starved |
|---|---|---|---|---|
| Two tags removed | 7.2 | 5 | 6.7 | 1 of 10 |
| And the barrier | 3.9 | 61 | 0.5 (once on one arena, four times on one with a short barrier) | 4 of 10 |

The prediction held: it doesn't adapt. It lives off one tag, hits the barrier twelve times as much, and starves
where that one tag isn't enough. It can't plan a way round, and can't learn one: a barrier is "danger" next to the
body, not a wall on a map it reasons about. The planner (which imagines its moves on the map) could in principle,
but only over its short horizon; a way round of several metres needs a path search on the map (or a lifetime
learning brain).

### Born behind a barrier

The same barrier and the same two tags, but from the first second (`--remove 0 1 2 --block 0 0 3`; a barrier up at
the start is moved 0.6 m from the robot, towards the first tag named, so the robot starts on the second's side;
[8cd63f6](https://github.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/commit/8cd63f6)).

Predicted before the test: unlike in the barrier experiment above, it starts knowing nothing, so it has no
memories of empty spots or of the tag behind the barrier to pull it into the posts. It would find the tag on its side
and live off it, a meal every 60–70 s, touching little; it would reach the far tag only if it wandered through the
gap by chance, and push at the barrier if it saw the far tag through the gap.

In MuJoCo (`python -m spider.forage gaits/memory1.npz gaits/omni5.npz 1000003 memory1-barrier-start.gif --seconds 900
--speed 15 --size 560 380 --remove 0 1 2 --block 0 0 3`): lived 900 s, 16 meals, all at its own tag, no touching.
Starting on the other side (`--block 0 3 0`): 15 meals, all at the tag on that side. Arena 1000006: 13 meals at its
tag, 35 s touching.

![memory1 starting behind a barrier with two tags](https://github.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/raw/master/gaits/memory1-barrier-start.gif)

On the disc, ten arenas × both sides to start on, 900 s. On 8 of the 20 the barrier doesn't really part the tags
(after the move, the far tag's approach is at the line or on the start's side), so they don't count; the other 12:

| | Meals | At the far tag | Went through the gap | Touching (s) | Starved |
|---|---|---|---|---|---|
| Two tags, no barrier (the same 7 arenas) | 24 | | | 3 | 0 |
| Behind the barrier (12 runs) | 17.4 | 0 | never | 0 in 9 runs, 2–4 s in 2, 157 s in one | 0 |

The prediction held, and it went better than predicted: it lived everywhere, a meal every 52 s. It settles at the
tag it finds and doesn't explore any more, so it never even comes near the gap, nor sees the far tag through it
(the touching on arena 1000006 is not yet looked into). Not knowing is better than knowing wrong: behind the same
barrier with one tag, after experiment 2's memories it ate 7.8 meals per 900 s and starved on 4 arenas of 10; born
there, it eats 17.4 and starves on none. Its memory without forgetting helps in a world that keeps still and hurts in one that changes.
