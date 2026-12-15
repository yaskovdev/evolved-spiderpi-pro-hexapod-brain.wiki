A log of experiments on the evolved brains, newest last; experiments on the process itself (how we measure, run and
decide: meta-experiments) go here too, marked *Meta*. Each one has its Question, Why, Setup, Expected (written down
before it runs, with numbers that can be checked), Actual (opening with a verdict against Expected: met, partly or not,
and where it differs) and Lessons, like a test's expected and actual values. Changes an experiment leads to (a new model, a new world) are made
as usual and linked from here. A run's result is usually its population's mean (CMA-ES's mean), saved as a brain by
`python -m spider.population_mean RUN OUT` (more robust than the champion; with `--at GEN` it waits for generation
GEN, as a run keeps only its last generation's mean).

The brain so far is memory1 ([Planner](Planner)): the reflex with the planner's memory (a map, the food it has seen),
driving omni5. The world: life 300 s, regrow 30 s, four tags on different walls. In MuJoCo, arena 1000003 unless
said otherwise; on the disc, the arenas 1000001–1000010, 900 s each (`python -m spider.experiments N`, [bb3e94b](https://github.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/commit/bb3e94b), prints
experiment N's tables). Tag 0 and tag 3 are the two kept; `--remove TIME TAGS` takes tags away for good (dark in the
GIFs), `--block TIME TAG TAG` raises a barrier of touching posts across the way between two tags, with a 1 m gap at
its far end (`forage2d.barrier`).

## 1. Taking food away (2026-12-09)

**Question.** Tags 1 and 2 vanish for good at 300 s. What does it do?

**Expected.** It survives on the two left and eats less (about a third less). Its memory never forgets a tag; an
empty spot is only marked eaten for its guessed regrowth (~42 s), so it keeps checking the empty spots, again and
again. Some risk of hovering at an empty spot.

**Setup.** `--remove 300 1 2`
([5b241cc](https://github.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/commit/5b241cc)). MuJoCo:
`python -m spider.forage gaits/memory1.npz gaits/omni5.npz 1000003 memory1-remove2.gif --seconds 900 --speed 15
--size 560 380 --remove 300 1 2`.

**Actual.** MuJoCo: lived 900 s, 25 meals (44 without removing), no touching.

![memory1, two tags removed at 300 s](https://github.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/raw/master/gaits/memory1-remove2.gif)

On the disc, in the last 600 s:

| | Meals | Lowest battery | Starved |
|---|---|---|---|
| Four tags | 30 | 0.83 | 0 of 10 |
| Two removed at 300 s | 10 | 0.45 | 1 of 10 |

**Lessons.**

- The prediction held in kind. It keeps walking to the empty spots, and eats less even at the tags left (about 6
  meals each in 600 s instead of 10), since the trips to nothing take the time.
- It went worse than predicted: meals fell to a third, not by a third. On three arenas only one of the two remaining
  tags had ever been found: memory knows only what it has seen, and memory1 doesn't explore once it has a round.
- Its memory can't learn that food is gone.

## 2. A barrier in the way (2026-12-09)

**Question.** After experiment 1, at 450 s a barrier goes up between tags 0 and 3. Does it find the long way round?

**Expected.** No. Its map does learn the barrier (the sonar, being stopped), but it reads the map only next to its
body and steers straight at the food it remembers. Evolution only ever showed it small round posts, and nothing in it
learns within a life. So it would be stuck in front of the barrier or wander, live on the tag on its own side, eat
much less, and starve on some arenas.

**Setup.** `--remove 300 1 2 --block 450 0 3`
([1214d8b](https://github.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/commit/1214d8b)).

**Actual.** MuJoCo: lived 900 s, but after 450 s it ate only at the tag on its side, 7 times. It never went through
the gap, though the gap is right beside where it spends its time. Arena 1000010 was the same.

![memory1, two tags removed at 300 s and a barrier at 450 s](https://github.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/raw/master/gaits/memory1-barrier.gif)

On the disc, from 450 s on:

| | Meals | Touching (s) | Crossings of the line between the tags' halves | Starved |
|---|---|---|---|---|
| Two tags removed | 7.2 | 5 | 6.7 | 1 of 10 |
| And the barrier | 3.9 | 61 | 0.5 (once on one arena; four times on one with a short barrier) | 4 of 10 |

**Lessons.**

- It doesn't adapt. It lives off one tag, hits the barrier twelve times as much, and starves where that one tag isn't
  enough.
- A barrier is "danger" next to the body, not a wall on a map it reasons about. A way round of several metres needs a
  path search on the map, or a brain that learns within its life.

## 3. Born behind a barrier (2026-12-10)

**Question.** The same barrier and the same two tags, but from the first second. Can it feed?

**Expected.** It starts knowing nothing, so no false memories pull it into the posts. It finds the tag on its side
and lives off it, a meal every 60–70 s, touching little. It reaches the far tag only if it wanders through the gap by
chance, and pushes at the barrier if it sees the far tag through the gap.

**Setup.** `--remove 0 1 2 --block 0 0 3`; with `--block 0 3 0` it starts on the other side. A barrier up at the start
is moved 0.6 m from the robot, towards the first tag named
([8cd63f6](https://github.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/commit/8cd63f6)).

**Actual.** MuJoCo:

| Arena | Started by | Lived (s) | Meals | Touching (s) |
|---|---|---|---|---|
| 1000003 | tag 3 | 900 | 16, all at its own tag | 0 |
| 1000003 | tag 0 | 900 | 15, all at its own tag | 0 |
| 1000006 | tag 0 | 900 | 13, all at its own tag | 35 |

![memory1 starting behind a barrier with two tags](https://github.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/raw/master/gaits/memory1-barrier-start.gif)

On the disc: ten arenas, each started from either side. Some runs are left out: after the move, their far tag's
approach was not at least 0.4 m behind the barrier's line, so the barrier didn't really part the tags. The other 11:

| | Meals | At the far tag | Through the gap | Touching (s) | Starved |
|---|---|---|---|---|---|
| Two tags, no barrier (the same 6 arenas) | 23 | | | 0 | 0 |
| Behind the barrier (11 runs) | 17.5 | 0 | never | 0 in 8 runs, 2–4 in 2, 157 in one | 0 |

**Lessons.**

- It went better than predicted: it lived everywhere, a meal every 52 s. It settles at the tag it finds and never
  even comes near the gap. The touching on arena 1000006 is not yet looked into.
- Not knowing is better than knowing wrong. Behind the same barrier with one tag but with experiment 2's memories,
  it ate 7.8 meals per 900 s and starved on 4 arenas of 10. Born there, it eats 17.5 and starves on none.
- Its memory without forgetting helps in a world that keeps still and hurts in one that changes.

## 4. Alone, the food behind the barrier (2026-12-10)

**Question.** As experiment 3, but the only tag is behind the barrier and it starts on the empty side. Can it find
the tag and stay there?

**Expected.** With no food known it wanders, as when it found its tag in experiment 3. Whether it gets through the
gap is chance: its wandering isn't a search, and it has 180–300 s of battery. Once it sees the tag it goes straight
there and, as in experiment 3, stays. Expected: it finds it on a minority of arenas, perhaps a third, and starves on
the rest.

**Setup.** `--remove 0 1 2 3 --block 0 0 3`, as in experiment 3 but without the tag on its side. MuJoCo, 240 s:
`python -m spider.forage gaits/memory1.npz gaits/omni5.npz 1000003 memory1-alone.gif --seconds 240 --speed 6
--size 560 380 --remove 0 1 2 3 --block 0 0 3`.

**Actual.** It starved on every arena; it never got through the gap, and never even saw the tag:

| | Found the tag | Starved | Lived (s) |
|---|---|---|---|
| Disc, the 11 runs where the barrier parts the tags | 0 | 11 | 192 on average |
| MuJoCo, arenas 1000003 and 1000001 | 0 | 2 | 200, 221 |

In MuJoCo it hardly moves: it turns and shuffles near the start until the battery runs out (in the GIF the trail turns from
blue to red as the battery empties).

![memory1 alone, its only food behind a barrier](https://github.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/raw/master/gaits/memory1-alone.gif)

The same with memory2 (experiment 5a's champion) on the disc, arena 1000001, as a top-down film: it drifts to the
corner farthest from the gap and its battery runs out there at 222 s.

![memory2 alone, its only food behind a barrier](https://github.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/raw/master/films/exp4-alone-behind-barrier-memory2.gif)

The control: the only tag left, and no barrier.

| | Found and lived on it | First saw it | Farthest it went from the start in its first 120 s |
|---|---|---|---|
| Only one tag, no barrier (20 runs) | 19 | within 22 s | 0.7–1.9 m |

**Lessons.**

- The prediction was wrong, and wrong in an informative way: it doesn't wander.
- Its whole search is turning near the start and looking. In the arenas it evolved in, a tag is nearly always in
  sight from there, so evolution never paid for going anywhere to look.
- This explains experiment 1's tags it never found, and experiment 3's never coming near the gap.
- Food it can't see from where it is, it will never find.

## 5. Evolving in a changing world (2026-12-10)

**Question.** If evolution sees the changes of experiments 1–4, does memory1 learn to cope with them?

**Setup.** `forage2d.changes`: each episode's world, from its seed, is one of four kinds, a quarter each:

- no change;
- two tags taken away at 100–500 s;
- that, and 30–200 s later a barrier between the two left;
- two tags gone and the barrier up from the start, half of these also without the tag on the robot's side.

`planner2d evolve --agent reflex --changing --init gaits/memory1.npz --run
runs/planner2d-reflex-with-memory-changing-world-from-memory1 --model gaits/self-model1.npz --population 64 --episodes 8
--generations 1500 --sigma 0.1 --meal 0.5 --near 1 --robust 0.5 --device cpu --threads 6`
([e07ef0a](https://github.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/commit/e07ef0a)). It starts from memory1, so
it is the same brain, only now paid for coping. memory1 in this world (`planner2d score gaits/memory1.npz
--changing`):

| | Test | Survived the whole time | Meals | Touching (s) |
|---|---|---|---|---|
| Nominal | 8.9 | 88 % | 29.9 | 5.5 |
| Robust | −0.4 | 75 % | 28.2 | 14.3 |

**Expected.** Some gain, not a cure. The brain has the same senses: no way to forget, no sense of the unexplored, no
path. Evolution can tune how it uses what it has: leave a tag sooner when it doesn't come back, push less at
barriers, and wander more when it knows of no food (experiment 4 asks for this, and the same weights must still do
well in the still world). Expected test from about 8.6 to 10–11. Experiment 4 solved on a few arenas at most.
Experiments 1–4 repeated on the champion will tell.

### 5b. The same, with a sense of the unexplored

**Question.** Does it cope better if it also senses where it has not looked yet?

**Setup.** Run alongside 5a, which has no new sense, so the two can be compared. The reflex gets four inputs: whether
any frontier is left, how far the nearest is, and its bearing (sin, cos). The camera marks the cells it looks at (its
field, out to its reach). It looks straight through walls, because looking at a wall is what checks it for tags. The
frontier is the blocks of 4 × 4 cells (0.4 m) it has looked at less than half of. `planner2d evolve ... --frontier
--run runs/planner2d-reflex-with-memory-and-frontier-changing-world-from-memory1`, otherwise as 5a
([5937c19](https://github.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/commit/5937c19)). It starts from memory1
with zero weights on the new inputs, so at first it moves exactly as memory1 (checked: identical tracks).

Both are repeated with `--seed 2 --device cuda --threads 3` on the PC (runs named as above with `-seed2`), so the
difference between 5a and 5b can be told from the luck of one seed.

At generations 1184 (5a) and 819 (5b) both were stopped and resumed from their saved state with the flat world
compiled by numba ([225a84e](https://github.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/commit/225a84e): the same
fitness and tracks, 2–3 times faster). The seed-2 runs were resumed the same way at about generation 60.
Then 5b at generation 1043 and the seed-2 runs at about generation 120 (now with `--device cpu`) were resumed with the
reflex itself compiled ([4c031fb](https://github.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/commit/4c031fb)): in
float64 rather than float32, so tracks part where a rounding difference tips a decision, but on 256 seeds 70–88 % of
the episodes score exactly the same and the mean differs within the noise. 5b went from 6 to 1.2 s a generation, the
seed-2 runs on the PC from 15 to 3 s.

**Expected.** Better than 5a in experiments 1 and 4, where the trouble was not searching. In experiment 4 it finds
the tag behind the barrier in roughly a third to a half of the arenas. It will go round through the gap only when the
frontier happens to lead there, because it still has no path. Experiments 2 and 3 about the same as 5a: the barrier
still blocks the straight line to the remembered food. Test a little above 5a, +0.5–1. Risk: wandering after the
frontier costs battery and touches, and in the still world it may lose a little to memory1.

**Actual.** Test scores of the champions (`planner2d score <champion> --changing`, and without `--changing` for the
still world):

| Brain | Changing, nominal | Changing, robust | Still, nominal | Still, robust |
|---|---|---|---|---|
| memory1 (the start) | 8.9 | −0.4 | 12.6 | 1.3 |
| 5a | **11.2** | **13.2** | 12.9 | **11.2** |
| 5b (with the frontier) | 10.8 | −1.2 | **14.7** | 2.8 |

Experiments 1–4 on both (`python -m spider.experiments N --brain <champion>`, ten arenas each):

| | 5a | 5b |
|---|---|---|
| 1, four tags: meals after 300 s (sum), died | 234, 1 (1000007, never ate) | 281, 0 |
| 1, two tags taken: meals after 300 s (sum), died | **123**, 2 | 92, 2 |
| 2, barrier: crossings, touching (s, sum) | 2, **134** | 8, 422 |
| 3, barrier from the start: meals at the far tag where it counts | 0 | 0 |
| 4, only tag behind the barrier: found | 0 of 11 | 0 of 11 |
| 4, only one tag, no barrier: found | 15 of 20 | **19 of 20** |

**Second seed.** Both runs again with `--seed 2` (PC, same command otherwise):

| | Changing world, nominal / robust | Still world, nominal / robust | Exp. 2 went round | Exp. 4 found, of 11 |
|---|---|---|---|---|
| 5a, seed 1 (memory2) | 11.16 / 13.23 | 12.91 / 11.21 | 0 | 0 |
| 5a, seed 2 | 12.97 / 12.99 | 13.26 / 6.93 | 0 | 0 |
| 5b, seed 1 | 10.83 / −1.21 | 14.68 / 2.76 | 0 | 0 |
| 5b, seed 2 | **14.09 / 13.02** | 14.47 / 11.52 | 0 | 0 |

The seed matters more than the frontier: 5b's robust score is −1.2 with one seed and 13.0 with the other. So the
comparison of 5a with 5b above, one seed each, says nothing about the frontier, and no single-seed difference of a
couple of points in this series can be trusted. What both seeds agree on is the failures: no brain goes round the
barrier, and none finds food behind it.

**Lessons.**

- The prediction for 5a held: 8.9 → 11.2, and robust −0.4 → 13.2, so evolution learned to cope with what it has, by
  living off the tags still there (experiment 1: meals after the taking-away up from memory1's) and pushing at barriers
  much less (experiment 2).
- It paid for it in search: alone with one tag and no barrier it finds it 15 times of 20 (memory1 19). It got more
  settled, not more curious.
- The prediction for 5b was wrong: the frontier did not help where it was meant to (experiment 4: 0 of 11, like 5a). It
  kept memory1's search (19 of 20) and is the best in the still world, but in the changing world it is no better than
  5a nominally and fragile under noise (robust −1.2): it wanders after the frontier into the barrier (touching 3 times
  5a's).
- Neither ever goes round a barrier (experiments 3 and 4). A direction to a target, food or frontier, is not enough
  when the straight line is blocked: that is the question of experiment 7.
- One seed each so far; the seed-2 runs on the PC will tell how much of 5a vs 5b is luck.

## 6. Forgetting: giving up on empty food (2026-12-10)

**Question.** Experiment 1's brain never forgets: a tag taken away stays "gone for 42 s" and it keeps coming back.
If it can give up on a tag found empty, more so each time in a row, does it stop wasting trips?

**Setup.** Two more evolved parameters (`--forgetting`,
[effbd36](https://github.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/commit/effbd36)): the guess of how long
eaten food is gone (60 · softplus, 42 s at zero, memory1's fixed value) and the growth of giving up. A tag found empty
where it should be, counted once a visit, is gone for regrow · exp(growth · misses in a row). Seeing it or eating
there resets the count. This is the marginal value theorem's give-up and the hummingbirds' refill timing (see the
literature below) in two numbers. With zeros the brain is exactly the one before (checked on four test arenas).
By hand, memory1 with growth 1 on arena 1000001 of experiment 1 went back to the empty tags 2 times instead of 5–6, and
ate 8 meals after 300 s instead of 4. Evolved in the changing world of 5 from the better of 5a/5b (with its senses),
otherwise as 5; the control is that run itself. Then experiments 1–4 on the champion.

**Expected.** Experiment 1 fixed: after a couple of empty visits it stops going to the taken tags, and meals after
300 s roughly double, as in the hand check. Growth evolves positive but not huge, because in the still world eaten food
does come back and giving up on it too soon costs meals. Regrow stays near 30–45 s (the world's is 30). Experiments
2–4 unchanged, since forgetting gives neither a path nor search. Test +0.5–1 over its start, mostly from the
taken-away quarter of episodes.

**Run.** From 5a, the better of the two in the changing world (test 11.2 nominal / 13.2 robust against 5b's 10.8 /
−1.2): `python -m spider.planner2d evolve --agent reflex --changing --forgetting --init
runs/planner2d-reflex-with-memory-changing-world-from-memory1/champion.npz --model gaits/self-model1.npz --meal 0.5
--near 1.0 --population 64 --episodes 8 --sigma 0.1 --generations 1500 --threads 6 --device cpu --run
runs/planner2d-reflex-with-memory-and-forgetting-changing-world-from-5a`
([4c031fb](https://github.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/commit/4c031fb)).

**Actual.** The two numbers evolved to just what the world is: eaten food is guessed gone for 30.3 s (the world's is
30) and the give-up grows by 0.64 with each empty visit in a row (gone 57 s after one, 108 s after two, 385 s after
four).

| | Changing world, nominal / robust | Still world, nominal / robust |
|---|---|---|
| 5a (the start, the control) | 11.16 / 13.23 | 12.91 / 11.21 |
| 6, forgetting | **14.04** / 11.13 | **14.20** / 10.89 |

Experiments 1–4 on the champion (disc, ten arenas):

| | 5a | 6 |
|---|---|---|
| 1: meals after 300 s, tags 1 and 2 taken away (sum over arenas) | 123 | 140 |
| 1: lowest battery after 300 s, the arenas where it lived | 0.31–0.82 | 0.62–0.86 |
| 1: arenas where it starved | 2 (1000001, 1000007) | the same 2 |
| 2: went round the barrier to the far tag | 0 | 0 |
| 4: found the tag behind the barrier, of 11 | 0 | 0 |
| 4: found a lone tag with no barrier, of 20 | 15 | 15 |

Held-out test (experiment 9): no change 13.7, gap on the near side −7.7 (5a: −11.5), food back 14.7, food moves 7.5
(16 meals, 826 s), slow food 14.6, 1.3 times larger 13.7.

![Experiment 6 when the food it knows is taken away](https://github.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/raw/master/films/exp6-forgetting-two-tags-removed.gif)

Arena 1000001, tags 1 and 2 taken away at 300 s: it had found only those two. After they go it circles where they
were until its battery runs out at 520 s; the other two tags, which it never saw, are two metres away.

**Lessons.**

- Prediction partly right. Forgetting evolved positive and moderate, and the guess of the regrow time matched the
  world's to a third of a second, without being told it. Experiments 2–4 did not change, as predicted. But the meals
  after 300 s grew 14 %, not twice, and the nominal gain (+2.9) came with a robust loss (−2.1): it is better in the
  world it was evolved in and worse with a different sonar and different speeds.
- Forgetting tells it where *not* to go. It does not tell it where to go instead. Where all the food it knows has
  failed, it stays and starves, though more food is near. The missing piece is search: when the known food fails,
  explore. That is the same thing experiment 4 lacks (it never finds the tag behind the barrier), so the two failures
  are one.
- Not saved to `gaits/`: better nominal, worse robust; 5a (memory2) stays the reference until a brain wins both.

## 7. A way, not a bearing (2026-12-10)

**Question.** In experiment 2 the barrier stands between the robot and food it remembers, and it pushes at the
barrier; in experiment 4 the only food is behind one, and neither 5a nor 5b ever got through the gap (0 of the 11
runs). If the reflex also senses which way a shortest path over its own map goes, does it go round?

**Setup.** Three more inputs (`--path`,
[9eb4a49](https://github.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/commit/9eb4a49)): the direction of the first
steps of a shortest way over its occupancy map to its target (sin, cos, relative to its heading) and the way's length.
The target is the nearest food not gone, else (with the frontier) the nearest frontier. A* over the map's cells:
cells the map holds as occupied, grown by 0.2 m for the body, cost 20 times as much to cross rather than being
forbidden (the map is often wrong, and a robot already inside one must get out); cells not yet seen count as free.
Replanned every decision; where the straight line is clear the way is the straight line. With zero weights on the new
inputs the brain is exactly the one before (checked: identical tracks on 64 seeds). Two runs, as 6 otherwise:

- **7a:** from 5a, `--path`, run `runs/planner2d-reflex-with-memory-and-path-changing-world-from-5a`;
- **7b:** from 5b, `--path` (with its frontier), run `runs/planner2d-reflex-with-memory-frontier-and-path-changing-world-from-5b`.

Controls: 5a and 5b. Then experiments 1–4.

**Expected.**

- **7a, experiment 2:** after the barrier goes up it goes round through the gap to the tag behind it on about half
  of the arenas where the barrier parts the tags (5a: crossings 0 on every arena), and touches the barrier much less.
  The map learns the barrier only where the sonar has hit it, so the first way often leads into its unseen part and
  has to be replanned: slow, but it gets there.
- **7a, experiment 4:** unchanged (0 found): without the frontier it has no target until it sees the tag.
- **7b, experiment 4:** finds the tag behind the barrier on a third to a half of the runs: the frontier gives a
  target and the way leads round the part of the barrier it has seen.
- **Test (changing world):** +0.5–1 over the start, from the quarter of episodes with a barrier; the still world
  unchanged.
- **Risk:** barriers are in only half of the evolution's episodes and the way matters only while one stands between
  it and the target, so evolution may barely weigh the new inputs. A wrong map (noise, the gap not yet seen) makes the
  way point badly, and then ignoring it is the better policy.

**Actual.** Test (lived/60 − touching s, at most 15), nominal / robust, and experiments 1–4 on the disc:

| | 5a | 7a | 5b | 7b |
|---|---|---|---|---|
| Test, changing world | 11.16 / 13.23 | 11.80 / 13.30 | 10.83 / −1.21 | **14.43 / 13.56** |
| Test, still world | 12.91 / 11.21 | 13.19 / 12.31 | 14.68 / 2.76 | 14.49 / 11.43 |
| 1: meals after the tags are taken (300–900 s, 10 arenas) | 123 | 117 | | 134 |
| 2: crossings to the tag behind the barrier | 0 | 0 | 0 | 0 |
| 2: touching, all 10 arenas (s) | 134 | 67 | | 58 |
| 3: born behind the barrier: meals, lived, touching | 16.9, 880 s, 12.6 s | 17.4, 887 s, 6.2 s | | 18.6, 900 s, 10.0 s |
| 4: the only tag behind the barrier, found | 0 of 11 | 0 of 11 | 0 of 11 | **0 of 11** |

Against the prediction:

- **7a, experiment 2: wrong.** No crossings at all (predicted: about half). What it did learn is to stop pushing:
  touching halved (134 → 67 s). It uses the way to avoid the barrier, not to go round it.
- **7a, experiment 4:** right, unchanged (0).
- **7b, experiment 4: wrong.** 0 of 11 (predicted: a third to a half). In the film it never leaves the start: it
  turns on the spot until the battery is flat at 183 s.
- **Test:** 7b is the best brain so far in the changing world on both scores: +3.6 nominal over 5b, against a
  predicted +0.5–1. Part of that is likely the seed (5b's second seed reached 14.09 without the way). 7a: +0.6
  nominal, as predicted.
- **The risk came true:** evolution weighed the way only as far as it lowers touching.

![7b alone, its only food behind the barrier](https://github.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/raw/master/films/exp7b-alone-behind-barrier.gif)

7b, experiment 4, arena 1000003: knowing of no food, it stays near the start and turns until the battery runs out.
(The film runs on after that; a flat robot is drawn in black.)

**Lessons.**

- Giving a brain the information is not enough: evolution uses an input only where the fitness pays for it. The
  changing world does have experiment 4's situation (an eighth of the episodes: the two tags and the barrier from the
  start, no tag on the robot's side), but a search that fails pays nothing: dying at 180 s while looking scores the
  same as dying at 180 s in place. Only a search that succeeds in about 200 s of battery is rewarded, and no small
  step towards it is. So every brain has learned to wait. (First written as "the training never has this
  situation"; that was wrong, corrected after reading `forage2d.changes` again.)
- Put another way: every evolved brain so far forages well on food it knows about, and none of them explores.
- An artifact found by the film of 7a: in experiment 2 the barrier can rise right where the robot stands, which counts
  as touching for every brain alike. It inflates touching in experiment 2, but not the comparison between brains.
- 7b is the best brain so far. In the harder world it scores 8.72 / 9.84 (memory2 8.26 / 8.43): no answer to that
  world either.

## 8. A hand-written baseline (2026-12-10)

**Question.** Does evolution do better than the obvious hand-written controller on the same memory, the same frontier
and the same way, tuned with the same budget? If not, the world is too easy to need evolution, and must be made harder.

**Setup.** `--agent hand`
([1dfe79c](https://github.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/commit/1dfe79c), `spider/fast_reflex.py`
`hand`), rules in priority order:

1. A tag in sight within reach, standing at its approach: stand still and eat.
2. Too hot (and the battery not critical): stand still and cool.
3. Hungry and a food not gone remembered: go the A* way to its approach, then turn to face it.
4. Otherwise (or knowing of no food) a frontier left: go the way to the nearest; give it up when the map holds it cut
   off (the blocks behind the arena's walls), when there, or when an echo is too near (a block in a corner).
5. Hungry with nowhere to go: turn and look. Not hungry: rest at home, the start (free, away from the walls), and walk
   back to it when the gait's drift has taken it off.

Going a way: turn towards its first steps, walk when roughly facing them, push sideways away from the side the map
holds as nearer, back off from a near echo. Twelve numbers: below what battery it is hungry, the turn's gain, the
speed, how far off the way it still walks, how near is there, how near the tag it eats, how near an echo makes it back
off, the sideways push, above what heat it rests, the turn while looking, whether it explores when not hungry, and the
critical battery. They are tuned by the same CMA-ES, budget and fitness (hints included) as the networks:
`planner2d evolve --agent hand --changing --model gaits/self-model1.npz --meal 0.5 --near 1.0 --population 64
--episodes 8 --sigma 0.5 --generations 1500 --device cpu --run runs/planner2d-hand-written-baseline-changing-world`.

Writing it took four rounds of watching it fail, each a lesson the network had learned without being told: the
frontier includes blocks behind the walls the camera never sees (it kept pushing into the wall after them); a frontier
block in a corner can't be reached; resting in place drifts into the wall (the gait drifts with no command); and
eating from the side presses it against the wall. Untuned (all twelve at their defaults), in the changing world: test
−71 (lived the whole time in all episodes but one, 7.8 meals, touching 86 s).

![The hand-written rules, untuned](https://github.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/raw/master/films/exp8-hand-untuned.gif)

Untuned, arena 1000001: it eats when hungry and goes back to rest at the start between meals; 8 meals in 900 s.

**Expected.** Tuning fixes most of the touching (that is thresholds) and it ends near 5a: about 10–12 nominal in the
changing world, with less spread between nominal and robust (rules don't overfit the noise). It beats every network
in experiment 4 (the frontier and the way take it round the barrier, so it finds the hidden tag in most runs) and
experiment 2, and loses to them in touching and meals. If it reaches 5a's test, that answers the question the hard
way: the changing world as it is doesn't need evolution, and the next world has to be harder (several rooms, moving
food, things that move by themselves).

**Actual.** Best training test 11.83 at the end of 1500 generations. Scores (nominal / robust):

| World | Tuned rules | 7b (best network) | 5a |
|---|---|---|---|
| Changing | −17.0 / 10.80 | 14.43 / 13.56 | 11.16 / 13.23 |
| Still | 11.25 / 11.66 | 14.49 / 11.43 | 12.91 / 11.21 |
| Harder (experiment 10) | −20.1 / 10.59 | 8.72 / 9.84 | 8.26 / 8.43 |

The nominal −17 in the changing world comes from one stuck episode: it lived to the end in 81 % of the episodes.
Robust, it is about 11. Experiments 1–4:

| | Tuned rules | 7b |
|---|---|---|
| 1: meals after the tags are taken (300–900 s) | 44 | 134 |
| 2: crossings / touching, all arenas (s) / starved | 0 / 184 / 3 of 10 | 0 / 58 / 0 |
| 3: born behind the barrier: meals, lived, touching | 7.4, 720 s, 29.5 s | 18.6, 900 s, 10.0 s |
| 4: the only tag behind the barrier: found / saw it / reached its side | 0 / 3 / 1 of 11 | 0 / 0 / 0 of 11 |

Tuning drove most numbers to their extremes:

- the turn's gain went to e^29.7 and the alignment to e^262, which is bang-bang turning;
- the look-around turn went to −10^7;
- exploring when not hungry was switched off;
- the critical battery went to zero.

![The tuned rules, alone with the food behind the barrier](https://github.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/raw/master/films/exp8-tuned-alone-behind-barrier.gif)

Tuned rules, experiment 4, arena 1000003: unlike every network, it goes looking. It goes round the barrier's end and
reaches the tag's side at 124 s, but by then the battery is nearly empty, and it dies pressed against the wall at
169 s.

Against the prediction:

- **Ends near 5a:** right for the robust score (10.8 against 13.2), but the nominal score is poor because one stuck
  episode costs everything. Here the rules are not more robust than the networks; the opposite.
- **Beats the networks in experiments 4 and 2: wrong.** It does go looking where the networks don't, but finds
  nothing in time. In experiment 2 it pushes against the barrier more than any network.
- **Loses in touching and meals:** right, by a lot (44 meals against 134 in experiment 1).

**Lessons.**

- **Evolution wins:** about 14 against 11. The world is not so easy that a short hand-written controller, with the
  same senses and the same tuning budget, matches the networks. The caveat: the rules were written in an evening, and
  a better programmer would do better.
- The rules' one real strength is that they search, and searching is exactly what the networks lack (experiment 7).
  Search pays only if it is fast: in experiment 4 the battery lasts about 200 s, and the rules, which do search, are
  too slow.
- Tuning with CMA-ES under a noisy fitness pushes thresholds to the extremes, and the rules turn into bang-bang control.

## 9. The held-out test (2026-12-10)

**Question.** Every brain so far has been scored only on changes that evolution had already seen. Does any of them
cope with changes it never met? This is the test that separates a brain that understands its world from one that has
learned the training set.

**Setup.** `python -m spider.heldout <brains>`, over ten arenas never used before (seeds 2000001–2000010), 900 s each,
with the heat on. The changes:

- none (the control);
- only tags 0 and 3 left, with a barrier between them whose gap is on the side nearer the middle (in training the gap
  was always on the far side);
- only tag 0 left; the others come back at 300 s;
- only tag 0 left; at 300 s it moves to the other end of its wall;
- food takes 120 s to grow back instead of 30;
- the arena is 1.3 times larger.

The brains are memory1, memory2 (5a), the 5b champion and the untuned hand-written rules. The champions of 6, 7 and 8
are added when their runs end.

**Expected** (written before the run):

- Gap on the near side: no brain gets round. The evolved ones have only ever been rewarded for the far-side gap, and
  the rules' path planner sees the barrier only once it has been touched.
- Food back at 300 s: the evolved brains do not return to tags they have already marked as empty, so they eat less
  than the rules, whose frontier makes them look again.
- Food moves: the brains do as well as with "food back", because finding the moved tag means searching.
- Slow food: small losses for all.
- Larger arena: the evolved brains fall apart. On two arenas, checked while the code was being written, memory2 at
  1.5 times the size made no meals at all. The map covers a fixed square, so the rules suffer too, but less.

**First result** (the four brains above; 6, 7 and 8 to come). Each cell: test score (lived/60 − touching s, at most
15), then meals, lived and touching, as means over the ten arenas.

| Change | memory1 | memory2 (5a) | 5b | rules, untuned |
|---|---|---|---|---|
| none | 10.0 (46 meals, 900 s, 5 s touching) | 13.3 (37 meals, 900 s, 2 s touching) | 10.9 (43 meals, 900 s, 4 s touching) | -4.1 (8 meals, 900 s, 19 s touching) |
| gap on the near side | -21.3 (26 meals, 900 s, 36 s touching) | -11.5 (21 meals, 878 s, 26 s touching) | -16.2 (24 meals, 900 s, 31 s touching) | -96.4 (7 meals, 900 s, 111 s touching) |
| food back at 300 s | 15.0 (35 meals, 900 s, 0 s touching) | 13.5 (27 meals, 900 s, 2 s touching) | 14.7 (33 meals, 900 s, 0 s touching) | -4.3 (8 meals, 900 s, 19 s touching) |
| food moves at 300 s | 8.0 (13 meals, 817 s, 6 s touching) | 9.3 (15 meals, 874 s, 5 s touching) | 13.6 (13 meals, 819 s, 0 s touching) | -14.6 (7 meals, 860 s, 29 s touching) |
| food slow to grow | 13.3 (21 meals, 900 s, 2 s touching) | 13.3 (19 meals, 900 s, 2 s touching) | 13.3 (20 meals, 900 s, 2 s touching) | -4.9 (8 meals, 900 s, 20 s touching) |
| arena 1.3 times larger | 15.0 (35 meals, 900 s, 0 s touching) | 13.8 (27 meals, 829 s, 0 s touching) | 15.0 (33 meals, 900 s, 0 s touching) | 3.4 (8 meals, 900 s, 12 s touching) |

Against the prediction so far:

- Gap on the near side: right. Every evolved brain drops below zero, touching the barrier for 26–36 s; it was 2–5 s
  with no change. This is the clearest failure.
- Food back at 300 s: no failure. The scores are as high as with no change. Whether the brains really go back to the
  tags that returned has not been checked tag by tag yet.
- Food moves: the second real failure. Meals drop to 13–15 and some robots run out of battery (lived 817–874 s).
  Food that comes back where it was is easy; food that turns up somewhere else is not. (The first version of this
  test could move the tag next to an obstacle, where it could not be reached. The film showed it; the tag now moves
  only as far along its wall as the way to it stays clear, as `forage2d.world` keeps it for every tag. The table is
  the corrected one.)

Films (`python -m spider.film2d`, see its help for what the colours mean):

![memory2 with the barrier's gap on the near side](https://github.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/raw/master/films/heldout-near-gap-memory2.gif)

memory2, gap on the near side (arena 2000003): it settles at the tag whose way the barrier's end crosses, and eats
pressed against the posts: 75 s of touching.

![memory2 when the food moves](https://github.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/raw/master/films/heldout-food-moves-memory2.gif)

memory2, food moves (arena 2000002): the tag moves near a corner. The robot finds it at once and sees it, but only
from the side, and spends the rest of its battery turning in front of it: one meal in 335 s.
- Slow food and a 1.3 times larger arena: no loss. The score's ceiling hides some differences here. The earlier
  check at 1.5 times was two arenas only, so a larger size is worth adding.
- The untuned rules are far below every evolved brain; the tuned ones are in the table below.

**Later brains.** Test score only, means over the same ten arenas:

| Change | 6 | 7a | 7b | rules, tuned |
|---|---|---|---|---|
| none | 13.7 | 14.1 | 13.9 | 15.0 |
| gap on the near side | −7.7 | −24.6 | **6.4** | −60.2 |
| food back at 300 s | 14.7 | 14.7 | 15.0 | 14.8 |
| food moves at 300 s | 7.5 | 12.3 | 12.3 | 11.8 |
| food slow to grow | 14.6 | 10.3 | 13.9 | 13.0 |
| arena 1.3 times larger | 13.7 | 13.7 | 15.0 | 11.9 |

Meals with food that moves (means): 7b 15, tuned rules 7; with the gap on the near side: 7b 20 meals and 8 s
touching, tuned rules 14 meals and 75 s touching.

**Lessons.**

- Two changes no brain was trained on break all of them: a barrier's gap where it has never been, and food that moves
  somewhere else. Both need the same thing: finding food it does not know about (search), and finding a way round
  where the remembered one fails. The same gap as in experiments 4 and 7.
- 7b is the only brain that stays above zero with the gap on the near side (6.4, against −7.7 to −24.6 for the others).
  The way and the frontier help a little, even though they never help it cross in experiment 2.
- The rules suffer most from the unfamiliar barrier (−60): planning on a map that learns a barrier only by touching it
  is not a substitute for going round.
- The score's ceiling of 15 hides differences in the easy rows; meals tell more there.
- Next: train on these changes (experiment 10) and keep held-out changes that 10 has not seen either: a larger arena
  (1.6 times) and two barriers.

## 10. A harder world: food that moves, a gap on either side (2026-12-10)

**Question.** Every brain so far fails at the same thing: when the food it knows is gone, it doesn't search (6's film:
it starves two metres from food it never saw; experiment 4: 0 of 11). It also fails on the held-out changes (9):
the barrier's gap on the near side, and food that moves. Is that because the changing world never asked for search?
If food in training also moves (every tag, to a new place on its wall, midway) and the barrier's gap is on either side,
does evolution find search?

**Setup.** `--harder` ([1d69504](https://github.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/commit/1d69504)):
the changing world with a fifth kind of episode, each kind a fifth: at a random time between 100 and 500 s every tag
moves along its wall, a metre or more where it can, to a place with the way to it clear; and the barrier's gap on
the near or the far side at random. From the best brain so far, 5b seed 2 (frontier, 14.09 / 13.02), with forgetting
added (6 found it), two seeds, on the PC and the Mac:
`python -m spider.planner2d evolve --agent reflex --harder --frontier --forgetting --init
runs/planner2d-reflex-with-memory-and-frontier-changing-world-from-memory1-seed2/champion.npz --model
gaits/self-model1.npz --meal 0.5 --near 1.0 --population 64 --episodes 8 --sigma 0.1 --generations 1500 --seed S
--run runs/planner2d-reflex-frontier-forgetting-harder-world-from-5b-seed2-seedS`.

The control is the start in the harder world: 11.64 / 11.66 (memory2: 8.26 / 8.43, alive to the end in 81 % of
episodes). Then experiments 1–4 and the held-out test. Two of its changes (gap on the near side, food moves) are now
trained for, so for this brain they are no longer held out; the other four still are.

**Expected.**

- Harder world: +1.5–2.5 over the start (to about 13.5), mostly from the moving-food fifth.
- Experiment 1 (two tags taken away): it stops starving on 1000001, because when the known food fails it goes to the
  frontier.
- Experiment 4: still 0–2 of 11. Search is now rewarded, but the frontier is a direction, and a direction to the
  far side of a barrier leads into the barrier. That needs the way (7) together with the frontier, which 7b tests.
- Held-out: gap on the near side above 0 (trained now); the four untrained changes unchanged.
- The seeds will differ by a couple of points, as in 5; only what both seeds agree on counts.

**Actual.** Best training test 13.95 (seed 1) and 13.89 (seed 2). Nominal / robust:

| World | Start (5b seed 2) | Seed 1 | Seed 2 |
|---|---|---|---|
| Harder | 11.64 / 11.66 | 13.00 / 12.93 | 13.17 / 9.05 |
| Changing | 14.09 / 13.02 | 12.14 / 13.01 | 14.37 / 12.43 |
| Still | | 14.28 / 12.43 | 14.53 / 12.93 |

| | 7b | Seed 1 | Seed 2 |
|---|---|---|---|
| 1: meals after the tags are taken (300–900 s) | 134 | 154 | 171 |
| 1: starved on 1000001 | yes (5a, 6, 7a) | yes, at 536 s | no, 15 meals |
| 2: crossings / touching, all arenas (s) | 0 / 58 | 0 / 59 | 0 / 62 |
| 3: born behind the barrier: meals, lived, touching | 18.6, 900 s, 10.0 s | 17.9, 900 s, 3.6 s | 20.0, 900 s, 2.5 s |
| 4: the only tag behind the barrier, found / saw it | 0 / 0 of 11 | 0 / 0 of 11 | 0 / 0 of 11 |

Held-out test (9), the same arenas:

| Change | 7b | Seed 1 | Seed 2 |
|---|---|---|---|
| none | 13.9 | 14.6 | 14.4 |
| gap on the near side (now trained) | 6.4 | −1.7 (17 s touching) | 5.5 (10 s touching) |
| food back at 300 s | 15.0 | 15.0 | 14.9 |
| food moves at 300 s (now trained) | 12.3 (15 meals) | 12.1 (16 meals) | 13.1 (14 meals) |
| food slow to grow | 13.9 | 14.6 | 14.4 |
| arena 1.3 times larger | 15.0 | 13.8 | 13.8 |

![10, seed 2, the barrier's gap on the near side](https://github.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/raw/master/films/exp10-near-gap-seed2.gif)

Seed 2, gap on the near side, arena 2000003 (memory2's film in 9 is the same arena: 75 s touching). It goes through
the gap at the top between the two tags and back, 22 meals, 12 s touching.

Against the prediction:

- **Harder world +1.5–2.5:** about right, at the low end: +1.4 and +1.5 nominal. Robust, seed 2 is worse (9.05).
- **Experiment 1, no starving on 1000001:** one seed of two.
- **Experiment 4, 0–2 of 11:** right: 0, and it never even sees the tag.
- **Held-out, near gap above 0:** one seed of two (seed 1 −1.7). The other four unchanged: right, except the larger
  arena (−1.2, one arena where it runs out of battery in both seeds).
- **Seeds differ:** yes, by up to 4 points on one score (robust harder); what both agree on is experiments 1 and 3
  getting better and 4 not moving.

**Lessons.**

- Food that moves teaches it to go back to where it last found food more often and to eat more (experiment 1: 154–171
  meals against 134), but not to look for food it has never seen. Moving food is found by walking along the familiar
  route; a hidden one needs a search, and that still pays nothing until it succeeds (7's lesson). Hence 11.
- Training on a change is not enough to cope with it: the near gap is now trained, and still only one seed of two is
  above zero there.

### 10c. The same world, from 7b (frontier and the way)

**Why.** 7b has the way as well as the frontier, but in the changing world evolution never needed to search, so it
used the way only to touch less (7). In the harder world searching pays. From 7b's champion, `--harder --frontier
--path` (no forgetting, so that the only change from 7b is the world), two seeds on the Mac, run
`runs/planner2d-reflex-frontier-and-path-harder-world-from-7b-seedS`, otherwise as above. The start in the harder
world: 8.72 / 9.84.

**Expected.**

- Harder world: +2–3 over its start (to about 11–12.5), so it ends near 10's brains, not clearly above them.
- Experiment 4: 1–3 of 11, more than 10's brains, because with the way the frontier no longer leads into the barrier.
  Still few, because the battery leaves about 200 s and the way leads round only the part of the barrier it has seen.
- Experiment 2: some crossings for the first time (1–3 arenas).
- Held-out gap on the near side: above 10's brains.

**Actual.** Best training test 13.92 (seed 1) and 13.52 (seed 2). Nominal / robust:

| World | Start (7b) | Seed 1 | Seed 2 |
|---|---|---|---|
| Harder | 8.72 / 9.84 | 9.22 / 12.35 | 13.50 / 11.10 |
| Changing | 14.43 / 13.56 | 9.67 / 13.40 | 13.91 / 12.00 |
| Still | 14.49 / 11.43 | 10.48 / 13.49 | 14.35 / 12.54 |

| | 10, seeds 1 / 2 | 10c, seed 1 | 10c, seed 2 |
|---|---|---|---|
| 1: meals after the tags are taken (300–900 s) | 154 / 171 | 151 | 144 (starved on 1000001) |
| 2: crossings / touching, all arenas (s) | 0 / 59, 0 / 62 | 0 / 64 | 2 on one arena (see below) / 88 |
| 3: born behind the barrier: meals, lived, touching | 17.9 / 20.0, 900 s | 18.3, 900 s, 4.7 s | 18.3, 900 s, 7.3 s |
| 4: the only tag behind the barrier, found / saw it | 0 / 0 of 11 | 0 / 0 of 11 | 0 / 0 of 11 |

Held-out (9): none 14.3 / 14.0; gap on the near side 0.6 / 2.4 (10: −1.7 / 5.5; 7b: 6.4); food back 14.2 / 15.0;
food moves 12.0 / 13.3; slow food 14.3 / 13.6; arena 1.3 times larger 13.8 / 13.8.

![10c, seed 2, experiment 2, arena 1000001](https://github.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/raw/master/films/exp10c-barrier-crossing-seed2.gif)

Seed 2, experiment 2, arena 1000001: the only crossings ever seen in experiment 2, and they are not a way round. When
tags 1 and 2 are taken away at 300 s it stays where they were and waits (it has no forgetting), the barrier rises
next to it at 450 s, it shuffles round the barrier's end without eating and starves at 523 s. The film also showed a
flat robot still drifting with the gait; experiment 2 had counted that drift as crossings too (3, now 2), so crossings
are now counted only while alive ([b858aab](https://github.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/commit/b858aab);
no earlier result changes, all were 0).

Against the prediction:

- **Harder world +2–3, to 11–12.5:** seed 2 more (+4.8 nominal), seed 1 less (+0.5 nominal, +2.5 robust). Near 10,
  not above it: right.
- **Experiment 4, 1–3 of 11: wrong.** 0, and it never sees the tag, exactly like every brain before.
- **Experiment 2, 1–3 crossings: wrong.** None that leads to food.
- **Held-out near gap above 10:** no: about the same.

**Lessons.** With the way and a world that asks for more, evolution still does not search. 10 and 10c now agree with
7: whatever the brain can sense, a search that does not succeed earns nothing, so it never starts. That is what 11
tests.

## 11. Curiosity: paying for a search that fails (2026-12-10)

**Question.** No brain searches (4, 7: 0 of 11), not even in the training's own episodes with the only food behind
the barrier: a search that fails scores the same as waiting, so evolution has no slope to climb. Animals have a drive
to explore that pays before the food is found. If evolution is paid a little for every new part of the arena walked
into, does it learn to search, and does it then find the food behind the barrier?

**Setup.** `--explore` ([3bdd2d8](https://github.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/commit/3bdd2d8)):
a hint, so in the fitness only, never in the test: 0.1 for every 0.5 m square of the arena the robot has walked into.
7b walks into 12 squares an episode on average (6–22), the tuned rules 10; a robot that crossed the arena behind the
barrier would earn about 3 more, as much as a minute and a half more of life in experiment 4. As 10c otherwise (from 7b,
`--harder --frontier --path`), two seeds on the PC, so 10c is the control:
`python -m spider.planner2d evolve --agent reflex --harder --frontier --path --explore 0.1 --init
runs/planner2d-reflex-with-memory-frontier-and-path-changing-world-from-5b/champion.npz --model gaits/self-model1.npz
--meal 0.5 --near 1.0 --population 64 --episodes 8 --sigma 0.1 --generations 1500 --seed S
--run runs/planner2d-reflex-curious-frontier-and-path-harder-world-from-7b-seedS`.

**Expected.**

- It walks much more: 25–40 squares an episode.
- Experiment 4: 2–4 of 11 found (10c: fewer). The battery's 200 s is the limit, so not most.
- Test in the harder world: within a point of 10c, maybe slightly lower: walking costs battery and the search pays
  only in a few episodes.
- Risk: it learns to wander, not to search: walking in circles over new ground near the start, which the hint pays
  for as well. The film of experiment 4 will tell.

### 11b. A stronger drive: 0.3 a square

**Why.** If 0.1 is too little to make evolution leave the start, 11 shows nothing; if it is enough, a stronger drive
shows whether more curiosity means more search or only more wandering. The same as 11 with `--explore 0.3`, two
seeds on the Mac, run `runs/planner2d-reflex-curious-0.3-frontier-and-path-harder-world-from-7b-seedS`.

**Expected.** It walks into 40–60 squares; experiment 4 no better than 11 (it wanders, rather than searches);
test 1–2 points below 10c, as it spends battery on walking.

**Interim result (08:55).** The champion is chosen by the test, which has no hint, so it can stay an old,
uncurious brain; the evolution's own mean (CMA's) was checked instead. Squares walked a 900 s episode, harder world,
16 arenas:

| | 10c, seed 2 (no hint) | 11, 0.1, gen 680 (seeds 1 / 2) | 11b, 0.3, gen 950 (seeds 1 / 2) |
|---|---|---|---|
| Squares walked | 13.4 | 15.1 / 16.3 | 16.4 / 16.6 |
| Experiment 4, found / saw (of 11) | 0 / 0 | | 0 / 0 (both seeds) |

So far wrong: it walks a little more (predicted 25–40 and 40–60), and searches no better. The film of 11b's mean in
experiment 4: it wanders more than before, but round the start, and the battery is down from 82 % to 5 % at 177 s.
11 was stopped at generation 680 to free the PC for 12; 11b runs to the end.

**Actual (11b, generation 1500).** The final means walk into 15.5 and 16.3 squares, as at generation 950; the
champions (chosen by the test) 14.2 and 13.9. Experiment 4 for both means: found 0, saw the tag 0, reached its side
0, of 11. Their best test scores, 13.58 and 12.35, are no better than 10c's (13.50 seed 2).

![11b's mean, alone behind the barrier](https://github.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/raw/master/films/exp11b-mean-alone-behind-barrier.gif)

*11b's mean (generation 950) in experiment 4: it wanders more than 7b, but round the start, and the store is spent
by 177 s.*

**Lessons.**

- The prediction was wrong on both counts: three times the drive (0.1 → 0.3) added almost nothing (15 → 16 squares),
  and no search appeared. The drive does not saturate the walking; something stops it.
- The likely limit is the store: walking costs energy, so with 300 s every extra square is paid for in life, and
  0.3 a square does not cover it far from the start. This is what 12 and 12b test.

## 12. Time to search: a three times larger energy store (2026-12-10)

**Question.** The battery here is not the real one (that lasts 40 minutes) but the animal's store of energy: 300 s
standing, and in experiment 4 a robot has about 190 s. The tuned rules (8), which do search, reach the tag's side in
124 s and die there. A rat lives days without food. Is there no search because searching cannot pay with so small a
store, so that evolution never sees a search succeed?

**Check first, without evolution** (experiment 4 with `life` 900 in the brain's args):

| | Found | Saw it | Reached its side | Lived (s) |
|---|---|---|---|---|
| Tuned rules, 300 s | 0 | 3 | 1 | about 180 |
| Tuned rules, 900 s | 2 | 2 | 3 | 589 |
| 7b (`memory3`), 900 s | 0 | 0 | 0 | 548 |

With three times the store, searching finds the food sometimes; 7b does not search at all, so it gains nothing.

**Setup.** As 10c (from `memory3` = 7b, `--harder --frontier --path`, no curiosity) with `--life 900`, two seeds on
the PC:
`python -m spider.planner2d evolve --agent reflex --harder --frontier --path --life 900 --init gaits/memory3.npz
--model gaits/self-model1.npz --meal 0.5 --near 1.0 --population 64 --episodes 8 --sigma 0.1 --generations 1500
--seed S --run runs/planner2d-reflex-frontier-and-path-harder-world-900-s-store-from-memory3-seedS`.
Its scores are with its own store, so not comparable with the others; experiment 4 is the measure.

**Expected.**

- Experiment 4: 2–5 of 11 found (all before: 0), and it reaches the tag's side in more.
- Squares walked: 20–30 (10c: 13).
- Risk: with more store there is less hurry in every other episode, so evolution may again learn to wait, just
  longer; the episodes where waiting fails are as rare as before (an eighth, and the fifth with moving food).

### 12b. Store and drive together

**Why.** The store gives a search time to succeed; the curiosity hint (11b) pays for a search before it succeeds.
Alone, 11b only wandered round the start, as with 300 s there was no time to go further. Together, is there both
time and a slope? The same as 12 with `--explore 0.3`, two seeds on the Mac, run
`runs/planner2d-reflex-curious-0.3-frontier-and-path-harder-world-900-s-store-from-memory3-seedS`.

**Expected.** More squares than 12 (25–40); experiment 4 at least as good as 12 (3–6 of 11). If 12 finds none and
12b does, the drive is the missing piece; if both find none, the cause is elsewhere (the brain cannot represent a
search, or the training has too few episodes where waiting fails).

**Actual (stopped at generations 957 / 913, 10:45).** The means walk into 15.1 and 15.6 squares (11b's: 16, 12's at
generation 726: 14.6 and 14.5); experiment 4: found 0, saw 0, reached the side 0, of 11, for both, and for 12's
means too. Neither the store nor the drive nor both move the walking off about 15 squares. 12b was stopped to free
the Mac for 13: its answer was in.

## 13. Can this brain learn to search at all? (2026-12-10)

**Question.** Neither more time (12) nor a drive (11, 12b) brings a search. Two causes are left: the training has
too few episodes where waiting fails (in the harder world one in ten: half of the fifth with the barrier), or the
brain (the reflex with memory, frontier and way) cannot express a search. Train it only in such episodes: if it
still does not search, the brain is the limit.

**Setup.** `--alone` ([4da6b18](https://github.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/commit/4da6b18)):
every episode the barrier kind with one tag left, by the barrier (its gap on either side); the robot may start on
either side of it, so some episodes are easy. Scored in this world, before training (meals, test):

| | Life 300 s | Life 900 s |
|---|---|---|
| 7b (`memory3`) | 1.8, 0.63 | 1.5, 2.17 |
| Tuned rules | 2.2, −55 (touching 61 s) | 3.1, −98 (touching 108 s) |

From `memory3`, `--alone --frontier --path --life 900` (the best chance: time to search), two seeds on the Mac:
`python -m spider.planner2d evolve --agent reflex --alone --frontier --path --life 900 --init gaits/memory3.npz
--model gaits/self-model1.npz --meal 0.5 --near 1.0 --population 64 --episodes 8 --sigma 0.1 --generations 1500
--seed S --threads 5 --run runs/planner2d-reflex-frontier-and-path-alone-world-900-s-store-from-memory3-seedS`.

**Expected.** It learns to search: meals in this world 2.5–3.5 (from 1.5) with little touching; experiment 4
(life 900): 3–7 of 11 found, 5–9 reaching the tag's side. It forgets other skills (the harder world's score
falls), which does not matter for this question. If experiment 4 stays at 0, the brain's inputs or form are the
limit, and the next step is to change the brain, not the training.

**Interim result (generation about 380, 11:25): a flaw in the setup.** The means walk *less*: 6.1 and 5.3 squares
(from 12–15), live 717 and 676 s of 900, eat 2.2 and 1.0; experiment 4: 0 of 11, never saw the tag. Evolution learned
to stand still. The score is time alive, and with a 900 s store in a 900 s episode a robot that stands lives almost to
the end: waiting pays nearly in full, a search can add almost nothing. The same holds for 12 and 12b, which is why the
store did not help there. The store must be shorter than the episode, so that waiting dies before the end but a
search still has time. With 600 s (scored in this world before training):

| | Lived (s) | Meals |
|---|---|---|
| 7b (`memory3`) | 465 | 1.6 |
| Tuned rules (search) | 514 | 3.1 |
| 13's mean at generation 380 | 534 | 2.3 |

Searching pays here. 13 was stopped and restarted as 13b.

### 13b. The same with a 600 s store

`--life 600`, otherwise as 13, run `runs/planner2d-reflex-frontier-and-path-alone-world-600-s-store-from-memory3-seedS`,
two seeds on the Mac. **Expected:** as 13's: squares walked up (15–25), meals in this world 2.5–3.5, experiment 4
3–7 of 11 found. If 0: the brain is the limit.

### 12c. The mixed world with a 600 s store

12 is stopped at generation about 1150 for the same flaw (its means: 0 of 11). As 12 with `--life 600`, two seeds on
the PC, run `runs/planner2d-reflex-frontier-and-path-harder-world-600-s-store-from-memory3-seedS`. **Expected:**
fewer finds than 13b (one episode in ten needs a search), 0–3 of 11; it walks more than 12 (15–20 squares). If 13b
searches and 12c does not, the training needs more such episodes (a curriculum); if both do, the store was the cause.

**Actual of 13b and 12c (generation about 400, 12:15).** 13b's means walk into 4.8 and 5.5 squares and live 500 and
513 s in this world; 12c's walk into 14.0 and 13.5. Experiment 4: 0 of 11, never saw the tag, all four. Both stopped.

**Lessons (12, 12b, 13, 13b, 12c).**

- The comparison in 13's interim was wrong: the right one for "does searching pay" is not 7b but a robot that stands
  still. Walking flat out drains the store 1.5 times as fast as standing (`EFFORT` 0.5); with a 600 s store (and
  the starting charge of about 81 %) standing lives 486 s and scores 8.1, against 3.1 for 7b and −81 for the
  searching tuned rules (514 s alive, but 89 s touching). `planner2d score` now prints this baseline as `still`. With any store, if the food is found rarely,
  standing is the optimum of a score that is time alive, and evolution finds it: 13 and 13b walk *less*.
- So it is not the store, not the drive, not the share of such episodes: it is what is scored. Time alive rewards
  waiting. An animal is selected by what it gathers (its offspring need energy), not by how long it waits; a rat
  that waits leaves none.

## 14. Scoring what it gathers (2026-12-10)

**Question.** If a meal is worth more than the time a search costs, does evolution learn to search?

**Setup.** The hint for a meal from 0.5 to 3 (`--meal 3`; the test, which selects the champion, still has no hints,
so the CMA means are measured). In the world of one tag by a barrier with a 600 s store the tuned rules eat 1.5
meals more than 7b and live 135 s less than a robot that stands: +4.5 against −2.25, searching pays. Mac, two seeds:
`python -m spider.planner2d evolve --agent reflex --alone --frontier --path --life 600 --init gaits/memory3.npz
--model gaits/self-model1.npz --meal 3 --near 1.0 --population 64 --episodes 8 --sigma 0.1 --generations 1500
--seed S --threads 5 --run runs/planner2d-reflex-meal-3-frontier-and-path-alone-world-600-s-store-from-memory3-seedS`.
14b, the same in the harder (mixed) world, `--harder` for `--alone`, run
`runs/planner2d-reflex-meal-3-frontier-and-path-harder-world-600-s-store-from-memory3-seedS`, two seeds on the PC.

**Expected.** 14: it walks more (15–25 squares), eats more in this world (2.5–3.5), experiment 4: 2–6 of 11.
14b: less, 0–3 of 11. If 14 still walks less than 7b, the brain cannot express a search and the next step is the
brain.

**Interim result (generation about 415, 13:05).** The CMA means:

| | 14, seed 1 | 14, seed 2 | 14b, seed 1 | 14b, seed 2 |
|---|---|---|---|---|
| Meals in the world of one tag by a barrier (13b: 1.8, 2.4; tuned rules 3.1) | 2.7 | 3.6 | | |
| Lived there (s) | 471 | 516 | | |
| Squares walked (its own world) | 6.4 | 7.4 | 16.3 | 15.6 |
| Experiment 4: found / saw / reached its side (of 11) | **1** / 1 / 1 | 0 / 0 / 0 | 0 / 0 / 0 | 0 / 0 / 0 |

The first find behind the barrier by any evolved brain. Eating, not living, has gone up: seed 2 eats more than the
tuned rules, with about a tenth of their touching (7.8 s against 61).

![14's mean finds the food behind the barrier](https://github.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/raw/master/films/exp14-mean-first-find-behind-barrier.gif)

*14's mean (seed 1, generation 415), experiment 4, arena 1000003: it waits at the start while the store lasts, and
at about 16 % sets off, goes round the barrier's end, sees the tag at 295 s and eats twelve times; it lives to the
end. Waiting first and searching when hungry is what an animal with a store does.*

**Actual (generation 1500, Mac 15:00).** The find at generation 415 did not last:

| | 14, seed 1 mean | 14, seed 2 mean | 14, seed 1 champion | 14, seed 2 champion | Standing |
|---|---|---|---|---|---|
| Test in the world of one tag by a barrier, life 600 | 1.8 | −2.7 | 3.4 | 2.7 | **8.1** |
| Lived there (s) | 506 | 527 | 481 | 464 | 486 |
| Meals | 4.2 | 5.0 | 2.4 | 2.1 | 0 |
| Touching (s) | 6.7 | 11.5 | 4.6 | 5.0 | 0 |
| Experiment 4: found (of 11) | 0 | 0 | 0 | 0 | 0 |

The meals come from the easy episodes (the robot starts on the tag's side, about a fifth): it lives the whole time
in 25 % of episodes, about the fifth that is easy. In the hard ones nobody in the population gets round, so
selection has nothing to choose between, and the hint only teaches it to eat more where eating was already possible.

![14's final mean never finds the food behind the barrier](https://github.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/raw/master/films/exp14-final-mean-never-looks-behind-barrier.gif)

*14's final mean (seed 2, generation 1500), experiment 4, arena 1000003: it walks a little near the start, never
goes round, and dies at 404 s.*

**14b (the harder world, PC, generation 1500).** Scored in its own world with life 600:

| | Seed 1 mean | Seed 2 mean | Seed 1 champion | Seed 2 champion | memory3 | Standing |
|---|---|---|---|---|---|---|
| Test | 6.3 | 10.5 | 12.6 | 13.0 | 13.0 | 8.1 |
| Meals | 34.7 | 33.4 | 29.6 | 28.3 | 28.1 | 0 |
| Experiment 4: found (of 11) | 0 | 0 | 0 | 0 | 0 | 0 |

The hint made the means eat more and touch more; the champions only caught up with memory3. Nothing new.

![14b's champion in experiment 4](https://github.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/raw/master/films/exp14b-champion-harder-world-no-find-behind-barrier.gif)

*14b's champion (seed 2), experiment 4, arena 1000003: it wanders on its side of the barrier and dies at 372 s, where it lies.*

**Why nobody gets round: the gap.** The same brains scored with a wider gap in the barrier (`planner2d score BRAIN
--alone --life 600 --gap G`, added for this):

| Gap (m) | 1 (training) | 1.5 | 2 | 2.5 | 3 |
|---|---|---|---|---|---|
| 14 seed 2 mean: lived the whole time (% of episodes) | 25 | 56 | 81 | 88 | 94 |
| its meals / touching (s) | 5.0 / 11 | 11 / 24 | 18 / 4.4 | 21 / 2.0 | 21 / 2.5 |
| its test (standing 8.1) | −2.7 | −12.9 | 9.0 | 12.0 | 12.1 |
| memory3: lived the whole time (%) | | 31 | 62 | 69 | |

So the brains can go round a barrier; what stops them is the narrow gap: at 1.5 m they squeeze through touching
the posts. A wider gap also makes the barrier shorter (the tag is nearer round its end), so this is not the gap's
width alone. How tight 1 m is: the gap runs from the last post's centre to the wall, so about 0.9–1.0 m is free
(a post's radius is 0.12 m), and the body (radius 0.28 m) with the touching margin (0.06 m) needs 0.68 m: about
12 cm to spare on each side, crossing a slanted barrier, with a gait that drifts.

**Lessons.** "No brain searches" was partly "no brain gets through a 1 m gap". The ladder is missing: in the hard
episodes nobody succeeds, so evolution gets no signal. A curriculum (a wide gap first, then narrower) gives one:
experiment 18.

## 15. Can blind wandering find the food? (2026-12-10)

**Question.** The flat world's wanderer ([Flat-world](Flat-world): `wander1`, 39 numbers, sonar only, no map) was
evolved with the floor area it covers as its whole score, walking costing nothing, in 60 s episodes; it walks 11.1 m a
minute of the 11.7 it could, touching nothing. It explores where no forager does. Is such wandering, with no map and
no plan, already a search that finds the food behind the barrier? If so, the search the foragers lack is one module
away: "when hungry and knowing no food, wander".

**Setup.** `python -m spider.experiments 4 --brain gaits/memory3.npz --wander gaits/wander1.npz`: experiment 4 in
`memory3`'s world (300 s store), the wanderer deciding, and once it sees a tag turning to it and walking up to eat
(`experiments.Wanderer`); no evolution. Also with `--wander gaits/wander2.npz` (robust).

**Expected.** It sees the tag in 4–8 of 11 and eats in 3–6 (all evolved foragers: 0; the tuned rules: 0, seeing it
in 3): a room is small, and walking flat out for its about 130 s it covers 25 m. Risk: it circles along the same
walls (its 60 s episodes never asked for more), or the barrier, a row of posts, traps it.

**Actual** ([8c86ebb](https://github.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/commit/8c86ebb), `experiments.Wanderer`),
the 11 valid episodes (the tag truly behind the barrier):

| | Found | Saw it | Reached its side | Lived (s) |
|---|---|---|---|---|
| `wander1` | 0 | 0 | 0 | 122–195 |
| `wander2` (robust) | 1 (10 meals, lived to the end) | 1 | 2 | 122–195, 900 in the find |
| 14's mean at generation 415 (for comparison) | 1 | 1 | 1 | |

In the invalid ones (the barrier does not cut the tag off) both wanderers find the tag often (wander1 in 3 of 9,
wander2 in 2).

![wander2 finds the food behind the barrier](https://github.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/raw/master/films/exp15-wander2-finds-food-behind-barrier.gif)

*wander2, arena 1000003: it loops over the open half of the room, at 85 s slips round the barrier's end, sees the tag
and eats ten times. The red is my hand-written approach to the tag, not the wanderer: it presses it against the
posts (touching 345 s).*

**Lessons.**

- Wrong prediction (4–8 seen): blind wandering is not a search that pays either. Flat out it lives about 165 s (walking
  drains 1.5 times as fast) and in that time it loops over the open half of the room, the side it started on; the gap
  round the barrier's end is found by chance, once.
- So the foragers' missing search is not one module away; it is about *where* to look: the open half is explored,
  the cut-off half is not. What is needed is going for the unexplored (the frontier, which the foragers sense but
  don't use when hungry), or going round obstacles on purpose, not covering ground.
- The wanderer is no better than 14's evolved forager, which also waits first and so has the energy to search later.
  16 (wanderer as a module) is now less promising than evolving the use of the frontier under 14's scoring (17 as it
  stands, or 14 longer).


## 16. The wanderer as a module (planned)

**Question.** Given an input "what the wanderer would do", does evolution learn when to follow it (hungry, no food
known), so that search is one weight away rather than across a plateau? **Expected:** if 15 finds food, 16's
experiment 4 at least half of 15's, with the foragers' other skills kept.

## 17. Wanderer first, forager on top (planned)

**Question.** Animals moved and explored before they foraged. Does a forager evolved from a wanderer (rather than
from `memory3`, a lineage of waiters) keep searching? **Expected:** it walks more than `memory3`'s descendants in
every world and finds the food behind the barrier in some of experiment 4, under the scoring of 14.

## 18. A ladder: a wide gap first, then narrower (2026-12-10; stopped after step 1; control: no better)

**Question.** If evolution starts where it can succeed (a 2 m gap) and the gap narrows as it learns, does it get
through the 1 m gap of experiment 4?

**Setup.** No hints (the score is the test's: lived/60 − touching), the world of one tag by a barrier, life 600,
from 14's seed 2 mean (in the repo's runs as `runs/exp14-seed2-mean`); three steps of 400 generations each, gap 2, 1.5, 1 m, each from the last step's mean:
`python -m spider.planner2d evolve --agent reflex --alone --frontier --path --life 600 --gap G --init PREVIOUS
--model gaits/self-model1.npz --population 64 --episodes 8 --sigma 0.1 --generations 400 --seed S --threads 5
--run runs/planner2d-reflex-ladder-gap-G-alone-world-600-s-store-seedS`.

**Expected.** Step 1 (2 m): above standing (test 9–13, lives the whole time in 80–90 %). Step 3 (1 m): lives the
whole time in 35–50 % (14: 25 %), experiment 4: 1–4 of 11. If the touching at 1.5 m (24 s) does not come down, the
body is the limit (too wide or too clumsy for the gap), not the brain.

**Control (PC).** No ladder: 1200 generations at the 1 m gap from the same start, the same score, two seeds
(`--gap 1 --generations 1200 --threads 3 --device cpu`, run `runs/planner2d-reflex-no-ladder-gap-1-alone-world-600-s-store-seedS`). The
ladder counts only if it beats this.

**Started** 15:35, commit 6e00c1a: step 1 on the Mac (two seeds, about 20 s a generation), the control on the PC.

**Interim (16:30–17:10, step 1 at generation about 260; control at about 330).** Step 1's CMA means, scored in the
world of one tag by a barrier, life 600:

| | Start (14 seed 2 mean) | Step 1 seed 1 | Step 1 seed 2 |
|---|---|---|---|
| At a 2 m gap: lived the whole time (% of episodes) | 81 | 62 | 44 |
| meals / touching (s) | 17.8 / 4.4 | 9.9 / 2.9 | 4.4 / 0.5 |
| test | 9.0 | 8.9 | 9.5 |
| At the 1 m gap: lived the whole time (%) | 25 | 12 | 0 |

Evolution is going the wrong way: it searches less, to touch less, and the test calls that progress. A second of
touching costs as much as a minute of life (`COLLISION` = 1), and touching includes coming within 6 cm of a post
(the margin), with 12 cm to spare in a 1 m gap. Going round is not worth the risk. Experiment 19.

**Step 1 result (generation 400, 18:05).** Scored in the world of one tag by a barrier, life 600:

| | Start | Seed 1 mean | Seed 2 mean | Seed 1 champion | Seed 2 champion |
|---|---|---|---|---|---|
| Gap 2 m: lived the whole time (%) | 81 | 50 | 56 | 62 | 62 |
| meals / touching (s) | 17.8 / 4.4 | 8.3 / 3.1 | 5.2 / 1.3 | 9.4 / 2.3 | 6.3 / 2.0 |
| test (standing 8.1) | 9.0 | 8.0 | 10.0 | 9.4 | 9.8 |
| Gap 1 m: lived the whole time (%) | 25 | 12 | 0 | 12 | 12 |
| Experiment 4: found (of 11) | 0 | 0 | 0 | 0 | 0 |

All four are worse at searching than where they started, and the test, with touching at a minute of life a second,
rates them a little higher. The ladder is stopped here (the rule written at the interim); the Mac runs 19.

![18's step 1 mean in the 2 m gap world](https://github.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/raw/master/films/exp18-step1-mean-gap-2-avoids-barrier.gif)

*18's step 1 mean (seed 2) in its own world (one tag, 2 m gap), arena 1000003: the tag is on its own side, about
2 m away, and it never goes to it: it shuffles where it started and dies at 384 s. Standing still, nearly.*

**Lessons.** A curriculum does not help while the score punishes the risk the curriculum is meant to teach. Make
the risk worth taking first (19), then a ladder if still needed. The control on the PC keeps running: it answers
whether 1200 generations at 1 m alone do any better.

**Control result (1200 generations, 21:05).** Scored in the world of one tag by a barrier, gap 1 m, life 600:

| | Start | Seed 1 mean | Seed 1 champion | Seed 2 mean | Seed 2 champion |
|---|---|---|---|---|---|
| Lived the whole time (% of episodes) | 25 | 19 | 19 | 19 | 19 |
| meals / touching (s) | 5.0 / 11 | 2.4 / 8.7 | 1.5 / 22 | 1.7 / 25 | 1.7 / 5.7 |
| test (standing 8.1) | | 0.4 | −13.0 | −15.7 | 3.3 |
| Experiment 4: found (of 11) | 0 | 0 | 0 | 0 | 0 |

1200 generations at 1 m make it a little worse than its start: fewer meals, never through the gap. Neither the
ladder nor plain time helps under this score.

![18's control mean in the 1 m gap world](https://github.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/raw/master/films/exp18-control-mean-gap-1-no-search.gif)

*18's control mean (seed 1), one tag by a barrier, gap 1 m, arena 1000003: the tag is behind the barrier, down by
the wall. The robot heads away from it, wanders the open side once, stops in the middle and dies at 458 s. It never
touches anything.*

## 19. Touching cheaper: is the gap a risk not worth taking? (2026-12-10, stopped: no)

**Question.** If a second of touching costs 6 s of life rather than 60 (`--collision 0.1`), does evolution learn to
go through the 1 m gap?

**Why.** 18's interim: evolution trades search for less touching. The margin counts near misses as touching, and the
real robot brushing a post is harmless; a minute of life for a second of it is our choice, not the world's.

**Setup.** As 18's control, with `--collision 0.1` (commit 406b48a): the world of one tag by a barrier, gap
1 m, life 600, from 14's seed 2 mean, no hints, 1200 generations, two seeds:
`python -m spider.planner2d evolve --agent reflex --alone --frontier --path --life 600 --gap 1 --collision 0.1
--init runs/exp14-seed2-mean/champion.npz --model gaits/self-model1.npz --population 64 --episodes 8 --sigma 0.1
--generations 1200 --seed S --threads 5 --run runs/planner2d-reflex-cheap-touching-gap-1-alone-world-600-s-store-seedS`.
Judged by the usual score (collision 1) and experiment 4, against 18's control and standing.

**Expected.** Lives the whole time in 40–60 % of the alone world's episodes (start 25 %), experiment 4: 2–5 of
11; touching goes up (10–20 s), so its usual test may not beat standing. If it does not search either, the gap is
too hard for the body as it moves, and the next step is the movement (a slower, more careful gait near posts).

**When.** If step 1 of 18 ends (about 18:00) still worse than its start, the ladder under the usual score is
pointless: the Mac runs 19 instead of step 2.

**Started** 18:07 on the Mac, commit 406b48a, about 22 s a generation (done about 01:30).

**Interim (20:55, generation about 460).** CMA means, scored in the world of one tag by a barrier, gap 1 m, life
600 (nominal):

| | Start | Gen 127 seed 1 | Gen 127 seed 2 | Gen 460 seed 1 | Gen 460 seed 2 |
|---|---|---|---|---|---|
| Lived the whole time (% of episodes) | 25 | 38 | 25 | 25 | 25 |
| meals / touching (s) | 5.0 / 11 | 6.8 / 35 | 3.9 / 52 | 4.3 / 9.0 | 4.1 / 18 |
| test at collision 0.1 / 1 (standing 8.1) | | | | 8.1 / 0.0 | 7.2 / −9.1 |
| Experiment 4: found (of 11) | 0 | | | 0 | 0 |

After an early wobble (more touching, seed 1 a little more searching) both seeds are back where they started:
cheap touching alone does not teach the gap. The prediction (40–60 %, 2–5 of 11) is failing so far.

**Stopped** at generation about 795 (22:55), once 20 had answered the question better. Means: lived the whole time
in 31 and 25 % of episodes, touching 28 and 13 s, experiment 4: 1 and 0 of 11. A tenth of the price is still too
much for eating by a wall (20).

**Lessons.** Cheaper is not enough when the behaviour that pays (staying by food on a wall) touches for minutes.

## 20. Touching free: what the hand rules pay to get through (2026-12-10, done: yes, by scraping)

**Question.** With touching free (`--collision 0`: the posts still block, they just cost nothing), does evolution
learn to go through the 1 m gap?

**Why.** The hand-written rules (`planner2d score hand`, untuned) do get through, by scraping. In the world of one
tag by a barrier, life 600:

| | Hand rules, gap 1 m | Hand rules, gap 2 m | 19's means at gen 460, gap 1 m |
|---|---|---|---|
| Lived the whole time (% of episodes) | 62 | 100 | 25 |
| lived (s of 900) | 711 | 900 | 539 |
| touching (s) | 101 | 62 | 9–18 |

In experiment 4 they found the tag 2 of 11 times, at life 600 and at 900; no evolved brain has found it yet. So the
body fits through the gap, and going through is worth about 170 s of life, 3 points of the test. But it costs
about 100 s of touching: 100 points at collision 1, 10 at 0.1. Even 19's cheap touching makes it a loss. A rat
touches walls all the time; only a hard knock hurts, and we do not model knocks.

**Setup.** As 19 with `--collision 0`, on the PC once 18's control ends: from 14's seed 2 mean, gap 1, life 600, no
hints, 1200 generations, two seeds, run `runs/planner2d-reflex-free-touching-gap-1-alone-world-600-s-store-seedS`.
Judged by lived and whole-time share, experiment 4, and against the hand rules.

**Expected.** Touching goes up (40–100 s), lives the whole time in 40–60 % (start 25 %), experiment 4: 1–4 of 11.
If it still does not, the reflex brain cannot steer through a gap, whatever the score (a brain limit, not a score
limit), and next is giving it what the hand rules use.

**Started** 21:00 on the PC, commit 406b48a, about 14 s a generation (done about 01:40).

**Interim (22:10, generation about 200).** CMA means, scored in the world of one tag by a barrier, gap 1 m, life
600 (nominal; test at the usual collision 1):

| | Start | Hand rules | Seed 1 mean | Seed 2 mean |
|---|---|---|---|---|
| Lived the whole time (% of episodes) | 25 | 62 | 94 | 94 |
| lived (s of 900) | 539 | 711 | 886 | 861 |
| meals / touching (s) | 5.0 / 11 | 2.2 / 101 | 10.9 / 504 | 11.3 / 419 |
| Experiment 4: found (of 11) | 0 | 2 | **10** | **8** |

The first brains that search behind the barrier, and they beat the hand rules. Prediction met and passed, except
touching: 400–500 s, not 40–100.

![20's mean at generation 200](https://github.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/raw/master/films/exp20-gen200-mean-free-touching-gap-1.gif)

*20's mean (seed 1) at generation 200, the same arena as 18's control film (1000003). It walks round the open end
of the barrier, finds the tag by the bottom wall, and from then on stays there and eats (6 meals, lives the whole
900 s). In the frames it touches by the wall beside the tag and in a corner: a tag by a wall cannot be eaten without
coming within the 6 cm margin of the wall.*

**What this means.** The barrier's gap was not what stopped 14–19 (where the touching is, below). The tag lies by a wall, and eating there counts
as touching (within the 6 cm margin). At collision 1, staying by the food cost a minute of life a second; even at
0.1 a meal by the wall was a loss. Evolution was right to avoid it. The score, not the brain, was the limit.

**Where the touching is (22:50, generation 200 means, test episodes).** Within 1 m of a tag: 421 and 330 s per
episode, elsewhere 66 and 74 s (the hand rules: 58 and 43; 14's mean: 11 and 3). Eating counts within 0.5 m of a tag
(`EAT_RANGE`) and touching within 0.34 m of the wall (radius 0.28 + margin 0.06), so there is a 16 cm band where a
robot can eat without touching. No brain has learnt to keep to it.

**Generation about 410 (22:55).** Means: lived the whole time in 88 and 94 %, 9.1 and 12.2 meals, touching 551 and
591 s, experiment 4: 10 and 10 of 11. Seed 2's mean is saved as `runs/exp20-seed2-mean-gen413` (start of 21).


**Final (2026-12-11 06:35, generation 1200; resumed twice after pauses).** CMA means (`runs/exp20-seedS-mean-gen1200`),
same world, nominal (robust in brackets for the test):

| | Seed 1 | Seed 2 |
|---|---|---|
| Lived the whole time (% of episodes) | 81 | 94 |
| lived (s of 900) | 825 | 883 |
| meals | 7.8 | 12.5 |
| touching, margin 0.06 / margin 0 (s) | 604 / 454 | 497 / 286 |
| test at collision 1 | −590 (−549) | −482 (−430) |
| Experiment 4: found (of 11) | 9 | 8 |

Seed 2: touching within 1 m of the tag 417 s, elsewhere 53 s; 701 s a episode near the tag.

![20's mean at generation 1200](https://github.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/raw/master/films/exp20-gen1200-mean-free-touching-gap-1.gif)

*Seed 2's mean at generation 1200 (1000003): it goes round the barrier's open end, finds the tag and stays, 10 meals,
touching 582 s, nearly all of it by the tag.*

**Lessons.**
- The prediction was right about searching (8–10 of 11, from 0) and wrong about touching (500–600 s, not 40–100):
  with touching free, nothing stops it from leaning on the wall by the food.
- After generation 400 little changed: searching stayed at 8–10 of 11, seed 1 got worse at living (94 → 81 %).
  Most of what touching-free evolution gives, it gives in the first 400 generations.
- Seed 2 learnt by itself to touch less where it costs nothing (margin 0: 286 s, against 396 s at generation 413).
  It pushes into the wall less, a little, though no score asks for it (maybe pushing slows it down).
- This brain is the starting point of 23 (margin 0, gentle prices, on the PC).

## 21. A searcher learns care: back to the usual score (2026-12-10, done: unlearnt)

**Question.** Starting from a brain that searches (20's seed 2 mean, generation 413), does the usual score
(collision 1, margin 0.06) teach it to eat in the band clear of the wall, or does it go back to waiting?

**Why.** 20 shows the search pays once touching is free, and that the touching is mostly eating by a wall. Starting
where searching already pays, evolution may only have to learn the band (16 cm): a smaller step than inventing a
search under a score that punishes every try. A curriculum in the score, not the world.

**Setup.** The Mac, two seeds, world of one tag by a barrier, gap 1, life 600, no hints, 800 generations:
`python -m spider.planner2d evolve --agent reflex --alone --frontier --path --life 600 --gap 1 --collision 1
--init runs/exp20-seed2-mean-gen413/champion.npz --model gaits/self-model1.npz --population 64 --episodes 8 --sigma 0.1
--generations 800 --seed S --threads 5 --run runs/planner2d-reflex-careful-searcher-gap-1-alone-world-600-s-store-seedS`.

**Expected.** Touching falls fast (under 50 s by generation 200) and experiment 4 stays at 5 of 11 or more;
the test beats standing (8.1) for the first time with a searcher. If touching falls by searching less (experiment 4
under 3 of 11), the band is too narrow for this walk, and next is touching only on a knock (moving into an obstacle),
or a closer `EAT_RANGE`.

**Interim, generation ~280 (2026-12-11 00:25): the failure case.** The CMA means of both seeds (score `--alone --life
600 --gap 1`, experiment 4, where the touching is):

| Mean | Test nominal / robust | Lived | Meals | Touching | Experiment 4 |
|---|---|---|---|---|---|
| seed 1, gen 297 | −6.2 / −37.9 | 335 s, never the whole time | 0.0 | 12 s (9 near the tag, 8 elsewhere) | 0 of 11 |
| seed 2, gen 276 | 5.8 / 4.7 | 348 s, never the whole time | 0.0 | 0 s | 0 of 11 |
| 20's mean it started from (gen 413) | | 94 % the whole time | | 591 s | 10 of 11 |
| standing still | 8.1 | 486 s | 0 | 0 | |

Touching went, and the eating went with it. Seed 2 walks about a little, then turns on the spot in the middle of the
room until the battery is flat: no touching, no meals, and still worse than standing. In about 200 generations under
the usual score, the search that 20 had found was unlearnt, not refined: the 16 cm band where eating is free of
touching is too narrow for evolution to find by small steps from "eat against the wall".

![21, seed 2 mean, generation ~270](https://github.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/raw/master/films/exp21-gen270-mean-careful-gap-1.gif)

**Final, generation 800 (2026-12-11, paused 01:35–01:47 for a user experiment and resumed from `es.pkl`).** Eating did
not come back:

| Mean | Test nominal / robust | Lived | Meals | Touching | Hottest | Experiment 4 |
|---|---|---|---|---|---|---|
| seed 1 | −1.4 / −7.8 | 341 s | 0.0 | 7 s (3 near the tag) | 50 °C | 0 of 11 |
| seed 2 | 5.8 / 3.0 | 436 s | 0.0 | 1.5 s | 39 °C | 0 of 11 |
| standing still | 8.1 | 486 s | 0 | 0 | | |

Seed 2 lives longer and runs cooler than at generation 280: it is drifting toward standing still, the best answer
there is under this score in this world. Neither seed beats it after 800 generations.

**Lessons.**
- A brain that searches and eats does not keep that skill when the price of touching jumps from 0 to 1: the
  quickest gain is to stop moving, not to eat with more care. A curriculum in the score has to be gentle (22).
- Under collision 1 and margin 0.06 nothing we have evolved beats standing still in this world. Either the band
  (16 cm) is too narrow for this walk, or the price is too steep to climb; 22 separates the two.

## 22. A gentle price on touching (2026-12-11, done: touching down by three quarters, searching kept)

**Question.** Is 21's failure the narrow band, or the steep price? With touching made cheap but not free, does a
searcher learn to touch less while it keeps searching?

**Why.** The test is lived/60 − collision × touching s. Living the whole 600 s is worth 10, standing still 8.1, and 20's
searchers touch about 590 s. At collision 1 that is −580: the quickest way up for evolution is to stop searching, which
21 did within 200 generations. A small price keeps searching above standing still while still paying for every second
saved: at collision c a searcher beats standing while c × touching < 1.9, so c < 0.003 at 590 s. A curriculum by the
weight, not the world; no new code.

**Setup.** Run on the Mac (started 2026-12-11 05:30), not the PC as first planned: 20 was paused for a user
experiment, so it starts from 20's seed 2 mean at generation 413 (`runs/exp20-seed2-mean-gen413`, the start of 21)
instead of the final mean. Planned at first: start from 20's final CMA mean (seed 2, generation 1200), world of one tag by a
barrier, gap 1, life 600, margin 0.06, no hints, 1200 generations, one seed each of two prices:
`spider.planner2d evolve --agent reflex --alone --frontier --path --life 600 --gap 1 --collision C --init
runs/exp20-seed2-mean-gen1200/champion.npz --model gaits/self-model1.npz --population 64 --episodes 8 --sigma 0.1
--generations 1200 --seed 1 --threads 3 --device cpu --run runs/planner2d-reflex-gentle-touching-C-gap-1-alone-world-600-s-store`,
C = 0.001 and 0.003. As run: `--init runs/exp20-seed2-mean-gen413/champion.npz --threads 5`, no `--device`.

**Expected.** At both prices touching falls below 200 s by generation 400 while experiment 4 stays at 7 of 11 or
more and the whole time at 80 % or more; at 0.003 touching falls further. Scored under the usual collision 1, these
brains still lose to standing still, so if it works the next step is raising the price in stages (0.01, 0.03, …).
If touching does not fall at either price, the band is the problem, and next is touching only on a knock.

**Interim (08:40, generation 490).** CMA means, alone, gap 1, life 600 (robust in brackets):

| Price | 0.001 | 0.003 |
|---|---|---|
| lived the whole time (% of episodes) | 75 | 88 |
| meals | 9.8 | 9.5 |
| touching (s) | 253 (333) | 246 (281) |
| test at its own price | 12.0 | 13.6 |
| test at collision 1 | −240 | −232 |
| experiment 4: found (of 11) | 8 | 9 |
| touching near the tag / elsewhere (s) | 203 / 37 | 208 / 42 |

![22, price 0.003, generation 490 mean](https://github.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/raw/master/films/exp22-gentle-touching-0.003-gen490-mean-gap-1.gif)

*Price 0.003, mean at generation 490 (1000003): round the barrier, 10 meals, touching 232 s, mostly while it eats by
the tag.*

Touching more than halved (593 → 250 s) and searching stayed (8–9 of 11), but it is above the predicted 200 s and the
price 0.001 already costs living (75 %). Most of what is left is by the tag, where it eats: the wall there is in the way.

**Final (13:05, generation 1200).** CMA means, alone, gap 1, life 600 (robust in brackets):

| Price | 0.001 | 0.003 |
|---|---|---|
| lived the whole time (% of episodes) | 69 | 88 |
| meals | 10.0 | 11.1 |
| touching (s) | 174 (186) | 152 (181) |
| test at its own price | 12.3 | 13.4 |
| test at collision 1 | −161 | −138 |
| experiment 4: found (of 11) | 7 | 9 |
| touching near the tag / elsewhere (s) | 165 / 29 | 146 / 23 |

![22, price 0.003, generation 1200 mean](https://github.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/raw/master/films/exp22-gentle-touching-0.003-gen1200-mean-gap-1.gif)

*Price 0.003, mean at generation 1200 (1000003): searches, gets round the barrier at 18 % battery, stays by the tag,
10 meals, touching 150 s, nearly all of it while eating by the wall.*

**Lessons.**
- At price 0.003 the prediction held by generation 1200 (not 400): touching 593 → 152 s, experiment 4 at 9 of 11,
  lived the whole time in 88 %. A gentle price lowers touching without killing the search; 0.001 is too gentle
  (touching 174 s, and living falls to 69 %).
- What is left is almost all by the tag (146 of 152 s): the tag is on a wall, and eating means being within 0.34 m of
  it. With margin 0.06 that counts as touching; it is not knocking. The score's touching near food is partly an
  artefact of the margin, worth taking into account (23 tests margin 0).
- 26's budget gets lower touching (39 s) but from a different start (the pupil) and with less eating (3 meals against
  11): the gentle price keeps more of 20's appetite.


## 23. Stop pushing: no margin, gentle price (2026-12-11, done: no)

**Question.** If standing next to a wall is free and only pushing into it costs, does the searcher learn to stop at
the tag instead of pressing on, and finally beat standing still under the full price?

**Why.** 20's seed 2 mean (generation 413), scored at margin 0 instead of 0.06, still touches 396 s of its 593 s
(nominal; meals 12.4, the whole time in 94 % of episodes): most of its touching is pushing into the wall while it eats,
not being near it. With margin 0 only pushing counts (the disc is pushed back out of an obstacle or clipped at a wall),
so the skill to learn is one evolution can find by small steps: slow down at the tag. The margin is also the rule that
misled 14–19 ([Flat world](Flat-world), "Rules and reality"). Pushing into a wall is costly on the robot too (legs slip,
servos heat), so this rule is closer to the room than the margin was.

**Setup.** The PC, after 20 ends. From 20's final CMA mean (seed 2, generation 1200), world of one tag by a barrier,
gap 1, life 600, margin 0, no hints, 1200 generations, seed 1, two prices:
`spider.planner2d evolve --agent reflex --alone --frontier --path --life 600 --gap 1 --margin 0 --collision C --init
runs/exp20-seed2-mean-gen1200/champion.npz --model gaits/self-model1.npz --population 64 --episodes 8 --sigma 0.1
--generations 1200 --seed 1 --threads 3 --device cpu --run runs/planner2d-reflex-stop-pushing-C-gap-1-alone-world-600-s-store`,
C = 0.01 and 0.1.

**As run.** On the PC, started 2026-12-11 06:58 at commit d9a0515, `--threads 2` (four runs share the PC: 23's two and 24's two), about 22 s a generation (done about 14:15).

**Expected.** Touching (margin 0) falls below 50 s by generation 400 at both prices while experiment 4 stays at 7 of
11 or more and the whole time at 80 % or more. Then, scored at margin 0 and collision 1, the mean beats standing still
(8.1): the first searcher to do so. If touching stays above 200 s at 0.01 but falls at 0.1 with searching kept, the
price matters more than the margin; if both lose the search, the walk cannot stop softly at a wall and the next step
is a stop command (or a slower approach) in the body.

**Actual.** Final CMA means (generation 1200), `score --alone --gap 1 --life 600` with each run's own settings
(margin 0, its price), then at the usual margin 0.06 and collision 1; experiment 4 is how many of 11 rooms the food is
found in:

| Price | Test (own) | Lived | Whole time | Meals | Touching | Test (0.06, 1) | Touching (0.06) | Experiment 4 |
|---|---|---|---|---|---|---|---|---|
| 0.01 | −50.7 | 801 s | 81 % | 13.8 | 64 s | −171 | 185 s | 9 of 11 |
| 0.1 | −0.7 | 507 s | 19 % | 2.7 | 9 s | −36 | 45 s | 0 of 11 |

The prediction failed at both prices. At 0.01 the searcher kept the search (9 of 11, the best of all runs so far) and
cut pushing from 396 s to 64 s, but not below 50 s, and at the usual margin it still stands next to walls 185 s. At 0.1
it bought the low touching by giving up the search, as 21 did.

**Lessons.**
- A gentle price on pushing alone is not enough: the searcher keeps leaning on walls near the tag.
- Between 0.01 and 0.1 the population jumps from "search and push" to "stay home": the price is a cliff, not a slope.
  This is why the later runs (24, 32, 35, 36) moved to a budget and to gradual knobs.

## 24. A touching budget instead of a price (2026-12-11, done: no)

**Question.** If evolution is given a budget of touching (30 s per episode) and the price of touching moves by itself
to keep the population near it, does the searcher learn care without unlearning the search?

**Why.** The first priority of the survey of 2026-12-11 ([Goals and plan](Goals-and-plan), "Methods to try"):
constrained optimisation with a Lagrange multiplier, as in safe RL ([GUARD](https://arxiv.org/abs/2305.13681)). 21
jumped the price from 0 to 1 and lost the search; 22 and 23 try fixed gentle prices chosen by hand. A budget raises the
price only as fast as the population can follow, and lowers it again if touching falls below the budget, so the
answer "stand still" stops paying more once the budget is met.

**Setup.** New option `planner2d evolve --budget B --price-step K` (commit `d9a0515`): every generation, price ←
max(0, price + K × (mean touching s − B)); the price is logged in `price.csv`; the champion is still judged at the
usual price 1. K = 1e-6: at 590 s of touching the price rises about 0.0006 a generation (to about 0.1 in 170
generations). Usual margin 0.06, so it compares with 21. From 20's seed 2 mean at generation 413, world of one tag by a
barrier, gap 1, life 600, no hints, 1200 generations, two seeds:
`spider.planner2d evolve --agent reflex --alone --frontier --path --life 600 --gap 1 --budget 30 --init
runs/exp20-seed2-mean-gen413/champion.npz --model gaits/self-model1.npz --population 64 --episodes 8 --sigma 0.1
--generations 1200 --seed S --run runs/planner2d-reflex-touching-budget-30-gap-1-alone-world-600-s-store-seedS`.
Machine: the first free one.

**As run.** On the PC, started 2026-12-11 06:58 at commit d9a0515, `--threads 2` (four runs share the PC: 23's two and 24's two), about 22 s a generation (done about 14:15).

**Expected.** The price levels off below 0.1 and the population's touching reaches 60 s or less by generation 800,
with experiment 4 at 5 of 11 or more: then the mean beats standing still (8.1) at the usual price. If instead the price
keeps rising and the search goes as in 21, only slower, the band is too narrow for this walk whatever the price
schedule, and 23 (no margin, stop pushing) is the way.

**Actual.** Final CMA means (generation 1200), `score --alone --gap 1 --life 600` (usual margin 0.06, price 1):

| Seed | Test | Lived | Whole time | Meals | Touching | Experiment 4 |
|---|---|---|---|---|---|---|
| 1 | −62.8 | 618 s | 44 % | 6.8 | 73 s | 5 of 11 |
| 2 | −26.7 | 555 s | 31 % | 4.3 | 36 s | 0 of 11 |

Neither beats standing still (−8.1). Seed 1 kept half the search and reached the predicted 5 of 11, but touching stayed
at 73 s, above the budget's 60 s; seed 2 met the touching and lost the search.

**Lessons.**
- The budget reached the band between the two answers more gently than a fixed price, but within a seed the result is
  still one side of the cliff or the other: the run, not the method, decides.
- Care and search compete inside the same small brain and the same world; changing only the price cannot separate
  them. Hence the next steps: a bigger brain (32, 34) and a world that removes the conflict (35's standoff, 36's dock).

## 25. The hand rules taught to the reflex (2026-12-11, done: yes, roughly)

**Question.** Can gradient descent teach the reflex the hand rules' care, so that evolution starts from a brain that
already keeps off the walls?

**Why.** Priority 2 of the survey (Goals-and-plan, "Methods to try"). Evolution from scratch found a searcher that eats
12 meals but pushes into the walls (20: touching 586 s, test −571). The hand rules touch ten times less but eat little:
untuned, 711 s lived, 2.2 meals, touching 39 s, test −27; tuned (experiment 8's champion), 514 s, 3.1 meals, 36 s, −27
(all alone, gap 1, life 600, margin 0). Where there is a right answer to copy, gradient descent is far cheaper than
evolution.

**Setup.** `spider.distil` (commit 2281cb9), DAgger (Ross et al. 2011):
- the same reflex as 20 (frontier and way, 8 hidden units), from small random weights;
- 8 rounds of 64 episodes. In each episode a coin decides who drives: the rules or the pupil. The rules' share is 1 in
  round 0 (plain behavioural cloning), then halves each round. The rules always say what they would do;
- after every round the network is trained on everything so far: Adam, 40 epochs, windows of 50 decisions starting from
  the hidden state it had there; overheated and dead decisions are left out;
- the teacher: the untuned rules; margin 0; on the Mac:
  `python -m spider.distil --teacher hand --alone --gap 1 --life 600 --margin 0 --rounds 8 --episodes 64 --epochs 40
  --threads 4 --run runs/distil-reflex-from-hand-rules-dagger-gap-1-alone-world-600-s`.

**Expected.** The pupil gets within reach of the teacher: test between −60 and −20, touching under 80 s. Round 0
alone (cloning) is clearly worse than the last rounds. If it works, the next step is evolution with a budget (24) from
the pupil, to learn eating on top of the care.

**Actual.** First try (40 epochs, batch 256): only about 200 gradient steps a round, the network underfitted (loss
0.36 to 0.58), best test −76. Second try, 300 epochs and batch 64
(`runs/distil-reflex-from-hand-rules-dagger-300-epochs-gap-1-alone-world-600-s`), all of it in about 10 minutes:

| round | rules' share | loss after training | test |
|---|---|---|---|
| 0 (cloning) | 1 | 0.27 | −320 |
| 1 | 0.5 | 0.38 | −149 |
| 3 | 0.125 | 0.52 | −66 |
| 5 | 0.03 | 0.55 | **−58** (champion) |
| 7 | 0.008 | 0.58 | −86 |

Scored fully (margin 0): lived 740 s (the whole time in 62 %), 3.1 meals, touching 110 s, test −97 nominal and −82
robust. Experiment 4: 7 of 11 (21's searcher: 0 of 11).

| brain | lived | meals | touching | exp. 4 |
|---|---|---|---|---|
| hand rules (teacher) | 711 s | 2.2 | 39 s | |
| pupil (25) | 740 s | 3.1 | 110 s | 7 of 11 |
| 20 searcher | 861 s | 12.4 | 586 s | |

Film: one episode, 4 meals, lived 900 s, touching 41 s; it goes through the gap and finds the food behind it.

![25: the pupil, one episode](https://github.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/raw/master/films/exp25-pupil-of-hand-rules-gap-1.gif)

**Lessons.**
- The prediction held only for the test: the pupil touches three times more than its teacher (110 s, not under 80 s).
  As predicted, cloning alone (round 0) was the worst: it copies the rules best (loss 0.27) but drives worst, because it
  never saw its own mistakes.
- The loss grows round by round. The states where the pupil itself drives are harder to copy, and with 8 hidden units
  the network cannot copy the rules' sharp switches. A larger network would copy better, but evolution's reflex is this
  size, so we keep it.
- Ten minutes of gradient descent gave what evolution did not find in 800 generations (21): a brain that both eats a
  little and keeps mostly off the walls. A good start for evolution: experiment 26.
- In MuJoCo (six legs, omni5, `spider.forage ... 1000003 --speed 3`), the same episode goes differently: first meal at
  187 s (flat world: 109 s), 3 meals, touching 150 s (41 s); after eating it stands by the food until hungry. In the
  flat world it leaves the barrier's room and walks 3 m away. A frontier is left in both worlds the whole time, so it
  is not "nothing left to look at". The teacher in MuJoCo eats, goes home (where it started) and rests there. The
  pupil has no input for home, so it cannot learn this rule. In MuJoCo it rests by the food instead, and in the flat
  world its walk away looks like a failed "go home", not curiosity. Lesson: what looks like curiosity in the flat
  film is fragile; a promising brain must also be checked in MuJoCo, on several seeds.

## 26. Evolution with a touching budget, from the pupil (2026-12-11, done: as good as the teacher, not better)

**Question.** Starting from 25's pupil, does evolution with a touching budget of 30 s learn to eat more while keeping the
care?

**Setup.** As 24 (budget 30 s, margin 0.06, price step 1e-6), but `--init` is 25's champion; seed 1, 1200 generations,
on the Mac (`--threads 3`, about 9 s a generation):
`runs/planner2d-reflex-from-distilled-hand-rules-touching-budget-30-gap-1-alone-world-600-s-store`.

**Expected.** By generation 400: test above 0 at the usual price, touching under 60 s, 5 meals or more, experiment 4
still 7 of 11 or more.

**Interim (07:50, generation 760; not 400, the tick missed it).** Price 0.031 (holds the population at about 30 s).
CMA mean, alone, gap 1, life 600, collision 1: test −33 (robust −36), lived 672 s (the whole time in 56 % of episodes),
2.4 meals, touching 44 s; experiment 4: 7 of 11. Against the pupil it started from: touching 110 → 44 s, test −97 → −33,
but meals 3.1 → 2.4 and lived 740 → 672 s. So far the budget buys care, and pays with eating; the prediction holds on
touching and searching, fails on meals (5) and test (above 0).

**Final (09:15, generation 1200).** Price 0.032 at the end. CMA mean, alone, gap 1, life 600, collision 1:

| | Pupil (start) | Generation 760 | Generation 1200 | Hand rules (teacher, tuned) |
|---|---|---|---|---|
| test (robust) | −97 (−82) | −33 (−36) | −27 (−26) | −27 |
| lived (s of 900) | 740 | 672 | 728 | 514 |
| whole time (% of episodes) | | 56 | 62 | |
| meals | 3.1 | 2.4 | 3.2 | 3.1 |
| touching (s) | 110 | 44 | 39 | 36 |
| experiment 4: found (of 11) | 7 | 7 | 7 | |

Touching near the tag 30 s, elsewhere 14 s; 395 s a episode near the tag. Best champion's test −20.

![26's mean at generation 1200](https://github.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/raw/master/films/exp26-budget-30-from-pupil-gen1200-mean-gap-1.gif)

*Mean at generation 1200 (1000003): it wanders for 5 minutes, finds the tag when its battery is at 22 %, then stays and
eats (9 meals, touching 77 s).*

**Lessons.**
- The budget did what it is for: the price settled at 0.03 by itself and touching fell from 110 to 39 s.
- Evolution from the pupil reached the teacher (−27) and stopped there; the prediction (test above 0, 5 meals) failed.
  At collision 1 every forager so far is below standing still (8.1): in this world 39 s of touching outweighs the
  extra living.
- In MuJoCo not yet checked (the 25 lesson).


## 27. Food that roams: does curiosity pay? (2026-12-11, done: yes, it follows the food; it forgot the barrier)

**Question.** In a world where the food does not stay, does evolution make a brain that keeps looking (curiosity), as
the hand rules do?

**Why.** Talking about 25's film, the user and I saw the pupil walk away from the food, and asked if it was curiosity.
It was not (a failed way home). For curiosity to be learnt, it has to pay. New world `--roam` (commit `17c8c34`): one
tag at a time; every 2–4 minutes (`forage2d.ROAM`) it goes and appears on another wall. A brain that stays by the old
place starves; one that keeps a map and searches when the food is gone lives.

First scores (life 600, collision 1, margin 0.06):

| Brain | test | lived the whole time | meals | touching (s) |
|---|---|---|---|---|
| Hand rules (untuned) | −7 (robust −20) | 100 % | 3.6 | 22 |
| 26's mean | 8.1 | 56 % | 2.2 | 6 |
| 20's final mean (seed 2) | −151 | 94 % | 9.4 | 166 |
| Standing still | 8.1 | | 0 | 0 |

So the hand rules live through it; 26's mean, which learnt to stay by the tag, starves in half the episodes.

**Setup.** From 26's mean at generation 1200, `--roam`, life 600, budget 30 (as 26), 1200 generations, seed 1, on the Mac
next to 22:
`spider.planner2d evolve --agent reflex --roam --frontier --path --life 600 --budget 30 --init
runs/exp26-mean-gen1200/champion.npz --model gaits/self-model1.npz --population 64 --episodes 8 --sigma 0.1
--generations 1200 --seed 1 --threads 3 --device cpu --run runs/planner2d-reflex-roaming-food-touching-budget-30-world-600-s-store`.

**As run.** Started 09:25 on the Mac, about 4 s a generation (done about 10:50). The training score is capped at 15 (lived the whole time): the population's mean starts at 13.7, so most of the pressure is on the rest that starve, and on touching through the price.

**Expected.** By generation 600, lived the whole time in 90 % of episodes or more, 4 meals or more, touching under
40 s, test above standing still (8.1). Experiment 4 (the barrier) stays at 7 of 11 or better.

**Interim (10:10, generation 907).** Population touching 18 s, under the budget, so the price stayed 0. CMA mean, roam,
life 600, collision 1: test **8.8** (robust 7.3), lived the whole time in 100 % of episodes (robust 94 %), 9.8 meals,
touching 6 s, overheated 15 s (56 °C). The first forager above standing still (8.1) at the full price. But experiment 4
(the barrier) fell from 7 to 2 of 11: the roaming world has no barrier, and what it learnt there was lost.

**Final (10:55, generation 1200).** Touching stayed under the budget the whole run (price 0). CMA mean, life 600,
collision 1 (robust in brackets):

| | 26's mean (start) | Generation 907 | Generation 1200 |
|---|---|---|---|
| roam: test | 8.1 | 8.8 (7.3) | **12.5** (6.6) |
| roam: lived the whole time | 56 % | 100 % | 100 % (100 %) |
| roam: meals | 2.2 | 9.8 | 9.3 |
| roam: touching (s) | 6 | 6 | 2.5 (8.4) |
| mixed: test | −3.9 | −52 | −68 |
| experiment 4: found (of 11) | 7 | 2 | 2 |

![27's mean at generation 1200](https://github.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/raw/master/films/exp27-roaming-food-gen1200-mean.gif)

*Mean at generation 1200 (1000003): it eats on three walls in turn as the tag moves, 11 meals, touching 1 s, battery
never below 90 %.*

**Lessons.**
- The prediction held: in a world where the food moves, evolution made a brain that keeps looking and follows the food,
  and it is the first forager clearly above standing still at the full price (12.5 against 8.1), with almost no
  touching. Curiosity was learnt when it paid.
- It paid with the other skill: behind a barrier it now finds the tag 2 times of 11 (26: 7). Evolution keeps only what
  the world it sees asks for. 28 gives it both worlds.
- Robust test (6.6) is well below nominal: more touching (8 s) with noisier walking; check in MuJoCo is not possible
  yet (roaming food is only in the flat world).


## 28. Both worlds at once: searching behind a barrier and following food that roams (2026-12-11, done: both skills, each weaker)

**Question.** Can one brain keep both skills, 26's search behind a barrier and 27's following of roaming food, if
evolution sees both worlds?

**Why.** 27's brain lives through the roaming world (test 8.8, above standing still), but forgot the barrier
(experiment 4: 7 → 2 of 11). A rat has to do both. New option `--mixed` (commit `22a2c76`): half the episodes `--roam`,
half `--alone` (seed by seed, `forage2d.roaming`).

Scores in the mixed world (gap 1, life 600, collision 1):

| Brain | test | lived the whole time | meals | touching (s) |
|---|---|---|---|---|
| 26's mean (barrier) | −3.9 | 62 % | 2.3 | 17 |
| 27's mean at generation 907 (roaming) | −52 | 69 % | 6.8 | 64 |
| Hand rules (untuned) | −47 | 94 % | 3.4 | 61 |
| Standing still | 8.1 | | 0 | 0 |

**Setup.** From 27's final mean, `--mixed --gap 1`, life 600, budget 30, 1200 generations, seed 1, on the Mac when 27
ends:
`spider.planner2d evolve --agent reflex --mixed --gap 1 --frontier --path --life 600 --budget 30 --init
runs/exp27-mean-gen1200/champion.npz --model gaits/self-model1.npz --population 64 --episodes 8 --sigma 0.1
--generations 1200 --seed 1 --threads 3 --device cpu --run runs/planner2d-reflex-mixed-roam-and-barrier-touching-budget-30-gap-1-world-600-s-store`.

**As run.** Started 10:57 on the Mac at commit 22a2c76, about 8 s a generation (done about 13:40).

**Expected.** By generation 600: mixed test above 0, roam test above 5, experiment 4 at 5 of 11 or more.

**Interim (12:30, generation 889).** Price 0.019, the population's touching back at the budget (27 s; it was 94 s at
generation 553). CMA mean, gap 1, life 600, collision 1:

| | 27's final (start) | Generation 889 |
|---|---|---|
| mixed: test | −68 | −32 |
| mixed: lived the whole time | 75 % | 94 % |
| mixed: touching (s) | 81 | 47 |
| roam: test | 12.5 | 7.0 |
| experiment 4: found (of 11) | 2 | 7 |

Searching behind the barrier came back (2 → 7 of 11), the roaming food it still follows (94 % live, 6 meals), but
less cleanly (roam test 12.5 → 7). Both skills in one brain, so far each a little worse than alone.

**Final (12:40, generation 1200).** Price 0.021. CMA mean, gap 1, life 600, collision 1 (robust in brackets):

| | 27's final (start) | Generation 889 | Generation 1200 |
|---|---|---|---|
| mixed: test | −68 | −32 | −11 (−13) |
| mixed: lived the whole time | 75 % | 94 % | 94 % (81 %) |
| mixed: meals / touching (s) | 6.4 / 81 | 6.4 / 47 | 6.9 / 26 |
| roam: test | 12.5 | 7.0 | 10.3 (9.0) |
| alone: test / touching (s) | | | −85 / 98 |
| experiment 4: found (of 11) | 2 | 7 | 5 |

![28's mean at generation 1200, by the barrier](https://github.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/raw/master/films/exp28-mixed-gen1200-mean-barrier.gif)

*Mean at generation 1200 in the barrier world (1000003): it searches the room, at 20 % battery finds the way round the
barrier's end, then stays by the tag (11 meals, touching 81 s, mostly while eating by the wall).*

**Lessons.**
- Two of three predictions held: roam test above 5 (10.3) and experiment 4 at 5 of 11. The mixed test stayed below 0
  (−11): the barrier episodes still cost touching by the tag.
- One brain of 8 hidden units now does both: follows roaming food and gets round a barrier. Each skill is weaker than
  in the brain that learnt only it (roam 12.5 → 10.3, experiment 4 7 → 5).
- Seed 2 (`...-seed2`, done 15:35), the mean at generation 1200 (`runs/exp28s2-mean-gen1200`): mixed test −17
  (seed 1: −11), roam 9.7 (10.3), experiment 4 7 of 11 (5), touching 31 s in the mixed world. So it is the method,
  not the run: the two seeds agree within the noise, and the search is kept a little better by seed 2.


## 29. Both worlds, from the best searcher: does the start matter? (2026-12-11, done: yes, the searcher stays a searcher, and still touches)

**Question.** Starting from 22's final (price 0.003: finds the tag behind the barrier 9 times of 11, 11 meals), does
evolution in the mixed world end better than 28, which started from 27's roamer?

**Why.** 28 kept both skills but each weaker; its start had forgotten the barrier. 22's final already follows
roaming food fairly well (roam test 6.0, lived the whole time in 100 %, 9.4 meals) and is the best searcher we have;
in the mixed world it scores −51 (100 % live, 10.9 meals, touching 66 s). Its weak point is touching by the food.

**Setup.** As 28, from `runs/exp22-0.003-mean-gen1200`: `spider.planner2d evolve --agent reflex --mixed --gap 1
--frontier --path --life 600 --budget 30 --init runs/exp22-0.003-mean-gen1200/champion.npz --model
gaits/self-model1.npz --population 64 --episodes 8 --sigma 0.1 --generations 1200 --seed 1 --threads 6 --device cpu
--run runs/planner2d-reflex-mixed-from-gentle-touching-searcher-touching-budget-30-gap-1-world-600-s-store`.
On the Mac from 13:20, next to 28's seed 2.

**Expected.** At generation 1200: mixed test above 28's (−11), experiment 4 at 7 of 11 or more, roam test 8 or more.

**Actual.** The CMA mean at generation 1200 (`runs/exp29-mean-gen1200`), against 28's final:

| | 22's final (start) | 29, generation 1200 | 28, generation 1200 |
|---|---|---|---|
| Mixed test | −51 | −59 (robust −70) | −11 |
| Lived the whole time (mixed) | 100 % | 94 % | 94 % |
| Meals (mixed) | 10.9 | 7.2 | 6.9 |
| Touching (mixed) | 66 s | 74 s | 26 s |
| Roam test | 6.0 | 13.2 | 10.3 |
| Experiment 4 | 9 of 11 | 8 of 11 | 5 of 11 |
| Alone (gap 1) | | −124, 136 s touching | −85 |

The best test along the way was −16.7. Of the touching alone, 88 s is near the tag and 19 s elsewhere; it stays near
the tag 539 s of each episode.

![29 at generation 1200, behind the barrier](https://github.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/raw/master/films/exp29-mixed-from-gentle-searcher-gen1200-mean-barrier.gif)

**Lessons.**
- The prediction held in two of three: experiment 4 at 8 of 11 (28: 5) and roam 13.2 (28: 10.3, the best roam
  test yet). The mixed test did not: −59 against −11.
- The start decides what stays: from the searcher, the search stays and the roaming is learnt on top; from the roamer
  (28), the roaming stays and the search is half lost. Both skills fit in one 8-unit network after all, as long as
  evolution starts from the harder one.
- What the mixed test punishes here is touching by the food (budget 30, 74 s), the start's old habit, which 1200
  generations did not remove. The next fix is the touching, not the search: for example 29's final with the
  gentle-touching price of 22 (collision 0.003) in the mixed world, or the bigger network of 32 started from 29.

## 30. Is 8 hidden units enough? An overfitting test (2026-12-11, done: size limits, but no small net memorises)

**Question.** Can the reflex network with 8 hidden units copy the hand rules exactly on a few fixed episodes, and do
16 or 32 units do it where 8 cannot?

**Why.** In 28 one brain learnt both the barrier and the roaming food, but each skill weaker than in a brain that learnt
only it, as if the two compete for room. In 25 the distillation loss grew from 0.27 to 0.58 and the pupil could not
copy the rules' sharp switches. The usual check (the user's suggestion): try to overfit. A network that cannot even
memorise a small training set cannot express the function; if a larger one can, size is the limit.

**Setup.** Needs issue #18 (hidden size as a setting). Behavioural cloning only (`spider.distil`, one round, the rules
drive), teacher the untuned hand rules (they live through both worlds: 94 % in the mixed one), 16 fixed episodes of the
mixed world (needs `--mixed` in `distil`), 2000 epochs, no early stop; hidden 8, 16, 32. Measure the training loss
and the share of decisions where the pupil's command is within 0.1 of the rules', on the same 16 episodes, and on 64
other episodes for comparison.

**Expected.** 8 units stay well above zero loss on the 16 episodes (agreement under 90 %), 32 units go near zero
(over 98 %). If 8 units also reach near zero, size is not what stops 28, and the next suspect is the search
(evolution's sample size, the budget's noise).

**Actual.** About 145 s per run; runs `runs/distil-overfit-hand-rules-hidden-{8,16,32}-16-episodes-mixed-gap-1-world-600-s`
(commit e45bc73, `distil --holdout 64 --window 900 --epochs 2000`). The "Test" column is the pupil driving the mixed world alone.

| Hidden | Error, trained | Within 0.1, trained | Error, held out | Within 0.1, held out | Test |
|---|---|---|---|---|---|
| 8 | 0.242 | 14.7 % | 0.336 | 8.7 % | −235 |
| 16 | 0.212 | 19.0 % | 0.314 | 14.2 % | −152 |
| 32 | 0.162 | 21.8 % | 0.327 | 14.4 % | −103 |

The losses flatten: 8 units stopped at 0.24 by epoch 1200, 16 is almost flat, and 32 was still falling slowly (0.168 → 0.162
over the last 400 epochs). As a control, a big feed-forward net (two layers of 256, no memory) trained on the same
13 952 decisions (every input distinct) for 3000 epochs reached error 0.060 with 50 % within 0.1, and was still falling.

**Lessons.**
- The prediction half held: 8 units are stuck well above zero, but 32 do not get near zero either (22 %, not 98 %).
- Size is a real limit: error falls with every doubling, and the big control net fits four times better. The inputs carry
  most of what the rules need; the 8-unit network cannot express it.
- No network copies the rules exactly; their sharp switches are hard even for 2×256. The 0.1 measure is strict.
- Held out, 16 and 32 are hardly better than 8 (0.31–0.33): with 16 episodes they partly memorise. Yet as drivers they
  are better (−103 against −235), so the extra size helps where it matters.
- Next: evolve the mixed world with a bigger reflex (`--hidden 16` or 32, grown from 28's final with zero-weight new units).
  A bigger net costs more per step and gives evolution more dimensions to search, so expect slower progress per generation.

## 31. The new brains in MuJoCo (2026-12-11, done: the roamer holds, the barrier brains less)

**Question.** Do 22's, 26's, 27's and 28's brains behave in MuJoCo as in the flat world?

**Why.** In 25 the flat world and MuJoCo disagreed: the pupil left the food in one and stayed in the other. Every
result since is flat world only. Before building on the roaming-food results, check them one level closer to the
robot.

**Setup.** `spider.forage` with each brain on 8 seeds of its world, the same seeds in the flat world; compare lived,
meals, touching and the route (does it go to the same walls?). The barrier world (22, 26) works now; the roaming and
mixed worlds (27, 28) need issue #19. A 3D film of 27's roamer for the user (3×, arena's bottom edge in frame).

**Expected.** Meals and living within a fifth of the flat world's; touching higher in MuJoCo (the legs reach further
than the disc); 27's roamer still follows the food from wall to wall.

**As run.** Issue #19 done (commit `9aff180`). 13:50 on the Mac, seeds 1000001–1000008, walking gait `omni5`, each
brain in its own world (22, 26: one tag by a barrier; 27: roaming food; 28: mixed), from a clean worktree at that
commit. MuJoCo's touching is real contact; the flat world's counts margin 0.06, so the two are not the same measure.

**Actual.**

| Brain | World | lived the whole time: flat / MuJoCo | meals: flat / MuJoCo | touching (s): flat / MuJoCo |
|---|---|---|---|---|
| 22's final (price 0.003) | barrier | 7 / 6 of 8 | 11.0 / 7.4 | 105 / 70 |
| 26's final (budget, from the pupil) | barrier | 5 / 2 of 8 | 3.4 / 0.9 | 34 / 18 |
| 27's final (roaming food) | roam | 8 / 8 of 8 | 9.8 / 6.2 | 4 / 3 |
| 28's final (mixed) | mixed | 6 / 6 of 8 | 6.5 / 5.0 | 51 / 17 |

**Lessons.**
- The prediction held for 27 and 28 and failed for 26. 27's roamer lives through every episode in MuJoCo too and
  follows the food, with about a third fewer meals (each meal takes longer when the legs, not a disc, have to line it
  up). 28 keeps its living and most of its meals.
- 26 falls apart in MuJoCo (2 of 8 live, under 1 meal), like 25's pupil it started from: its behaviour sits on a
  knife's edge the flat world does not show. 22's searcher mostly holds (6 of 8).
- Seed by seed the two worlds disagree a lot (22: seed 5 starves in MuJoCo, 20 meals flat; seed 1 the other way), so
  8 seeds give the means, not much more.
- A 3D film of 27's roamer for the user: `~/Movies/exp27-roaming-food-3d-3x.mp4` (not on GitHub).


## 32. A bigger reflex in the mixed world: 16 hidden units (2026-12-11, done: both skills better, touching worse)

**Question.** Does a reflex with 16 hidden units, started from 28's final, learn the mixed world better than 28's
8 units did?

**Why.** In 30 the 8-unit network could not even memorise the hand rules on 16 episodes, and the error fell with every
doubling of size (0.24, 0.21, 0.16), while a big network without memory reached 0.06. In 28 one brain learnt both the
barrier and the roaming food, but each skill weaker than a brain that learnt only it. Both point to too little room.

**Why 16 and not 32 or more.** The parameters grow with the square of the units: 8 units have 283, 16 have 691, 32
have 1891, 64 have 5827. Evolution (64 brains a generation) has to search all of them, and its progress per
generation slows roughly with their number, so 32 units could need several times more generations than we can give.
The step also costs more. 16 is the smallest doubling that 30 shows to help (and on held-out episodes 32 was no
better than 16). If 16 helps, 32 is the next step.

**Setup.** As 28, but `--hidden 16`, started from 28's mean at generation 1200 (`runs/exp28-mean-gen1200`), the 8 new
units with zero weights in and out, so generation 0 behaves exactly like 28's final. Mixed world, gap 1, budget 30,
population 64, 8 episodes, sigma 0.1, 1200 generations, seed 1, Mac, 3 threads, about 7 s a generation. Run
`runs/planner2d-reflex-hidden-16-mixed-from-exp28-touching-budget-30-gap-1-world-600-s-store`.

**Expected.** Mixed test above 28's −11 (say about 0), with both skills kept: experiment 4 at 6 of 11 or more, roam
test 10 or more. If it ends at 28's level, size is not what limits evolution here (the search is), even though it
limits copying.

**Actual** (done 16:05). The CMA mean at generation 1200 (`runs/exp32-mean-gen1200`), robust tests, against 28's final
(8 units, same start) and 28 seed 2:

| | 32 (16 units) | 28 | 28 seed 2 |
|---|---|---|---|
| Mixed test | −28 | −11 | −17 |
| Roam test | 12.9 | 10.3 | 9.7 |
| Experiment 4 (found behind the barrier) | 9 of 11 | 5 of 11 | 7 of 11 |
| Barrier alone | −78, touching 90 s | | |
| Touching, mixed | 42 s | | 31 s |

The best test along the way (the run's champion): mixed −9.7, roam 13.8, experiment 4 7 of 11.

![32](https://raw.githubusercontent.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/master/films/exp32-hidden-16-mixed-gen1200-mean-barrier.gif)

In the film it walks round the barrier, finds the food, then stays by it, eating 12 meals, and touches the wall by
the tag for 113 s of 900.

**Lessons.**
- The prediction held for both skills (experiment 4 9 of 11, the best of all mixed runs; roam 12.9) and failed for the
  mixed test (−28, not about 0). The bigger network learnt both skills better; the score lost it to touching.
- So size was limiting, and touching by the food is now the main loss. 23 and 24 (no margin, a budget) on pc1 are
  about exactly that; 34 tries 16 and 32 units with a population of 256.
- Repeating with seed 2 (`...-store-seed2`, Mac, started 16:20) to tell the size from the seed.

**Seed 2** (done 18:58; mean at generation 1200, `runs/exp32-seed2-mean-gen1200`, robust): mixed −40.9 (touching 56 s),
roam 6.7, experiment 4 **11 of 11** (the first brain to find the food behind the barrier on every arena), barrier
alone −90 (touching 104 s). So the size, not the seed: both 16-unit seeds search better than both 8-unit ones (9 and
11 of 11 against 5 and 7), and both lose their score to touching. No film yet.

## 33. The mixed world, gradually (2026-12-11, done: the ramp no better, searching worse)

**Question.** If the roaming episodes come in gradually (none at first, half by generation 1000), does evolution from
22's searcher keep the search and learn the roaming food with less loss than when they come in at once (29)?

**Why.** Real evolution deals with worlds that change gradually; a sudden change wipes a population out (the user's
remark). Ours shows it: in 28 the switch to the mixed world at once lost half the search (experiment 4 from 7 to 5
of 11). POET and curriculum learning grow the tasks as fast as the learners can follow. 29 started from the searcher,
kept the search (8 of 11), but carried its touching by the food on.

**Setup.** `--ramp 1000` (new, commit 028530a): the share of roaming episodes in training grows linearly from none to
half over 1000 generations, then stays at half; a seed that roams at one share roams at every larger one, and the test
is always the full mixed world. Otherwise as 29: from `runs/exp22-0.003-mean-gen1200`, `--mixed --gap 1 --frontier
--path --life 600 --budget 30`, population 64, 8 episodes, sigma 0.1, 1200 generations. Seeds 1, 2 and 3 with the ramp
and, as controls, 29 again with seeds 2 and 3 (29 itself is seed 1), so the difference is told from the seed's noise.
On the new PC (pc2), 8 threads each (first 3; raised at 15:25 since half the CPU stood idle), started 2026-12-11
15:22. Runs `runs/planner2d-reflex-mixed-ramp-1000-from-gentle-touching-searcher-touching-budget-30-gap-1-world-600-s-store-seed{1,2,3}`
and the controls `runs/planner2d-reflex-mixed-from-gentle-touching-searcher-touching-budget-30-gap-1-world-600-s-store-seed{2,3}`.

A faster ramp on the Mac (started 15:40, 5 threads): `--ramp 300`, seed 1,
`runs/planner2d-reflex-mixed-ramp-300-from-gentle-touching-searcher-touching-budget-30-gap-1-world-600-s-store-seed1`:
does the speed of the change matter, or only that it is not sudden?

**Expected.** With the ramp, the mean over seeds at generation 1200: experiment 4 at 8 of 11 or more, roam test 10
or more, mixed test above the controls' mean by 15 or more. The training curve has no dip when the roaming comes in. The ramp of 300 lands between the controls and the
ramp of 1000.

**Actual, ramp 300 (done 17:30; the ramp of 1000 and the controls still run on pc2).** Not met on its own numbers:
experiment 4 at 6 of 11 (expected 8 or more), roam 6.8 (expected 10 or more). The CMA mean at generation 1200
(`runs/exp33-ramp300-mean-gen1200`), robust tests: mixed −37.6 (lived 862 s, 11.4 meals, touching 52 s), roam 6.8,
barrier alone −120 (touching 133 s). The run's champion: mixed −16.2. Against the controls once they finish.

**Actual (all done; scored on 1024 arenas, robust, see 44).** Not met: the ramp did no better than the change at once,
and searched worse. The CMA means at 1200 (`runs/exp33-{ramp1000-s1,ramp1000-s2,ramp1000-s3,control-s2,control-s3}-mean-gen1200`;
the control's seed 1 is 29's mean):

| Brain | Mixed | Roam | Alone | Experiment 4 |
|---|---|---|---|---|
| Start (22's mean) | −51.9 ± 3.1 | −4.7 ± 1.0 | −109.9 ± 4.1 | 9 of 11 |
| At once, seeds 1, 2, 3 | −20.4, −10.5, −20.2 | 7.8, 8.7, 7.0 | −58.6, −39.8, −55.9 | 8, 7, 5 |
| At once, mean of seeds | −17.1 ± 3.2 | 7.9 ± 0.5 | −51.4 ± 5.9 | 6.7 |
| Ramp 1000, seeds 1, 2, 3 | −16.4, −15.6, −22.2 | 7.5, 9.4, 5.7 | −46.7, −48.6, −55.4 | 4, 3, 4 |
| Ramp 1000, mean of seeds | −18.1 ± 2.1 | 7.5 ± 1.1 | −50.2 ± 2.6 | 3.7 |
| Ramp 300 | −20.8 ± 2.3 | 8.4 ± 0.4 | −57.3 ± 3.2 | 6 |
| Expected (ramp 1000) | controls +15 | 10 or more | | 8 or more |

The mean-of-seeds errors are over the seeds. Mixed, roam and alone: no difference between the ramp and at once. Experiment
4 (one fixed set of 11 arenas behind a barrier): the ramp's every seed below every control's, 3.7 against 6.7. No
dip to avoid either: the start scored −52 in the mixed world, so the change at once was large, yet the population
followed it.

**Lessons.**
- The seeds differ more than the precise test's error: at once's mixed from −20 to −10 between seeds, with an error of
  2 each. A comparison needs several seeds and the error over them, not one run's.
- A ramp spends its first generations in worlds that later go away; here (as in 36's recheck) it bought nothing, and
  cost searching. The change at once was large in score but not one the population could not follow.

## 34. A bigger network and a bigger population (2026-12-11, done: not met, 16 units best)

**Question.** With 16 or 32 hidden units and a population of 256 instead of 64, does evolution in the mixed world
go further from 29's final than with 8 units?

**Why.** 30: 8 units cannot even copy the hand rules, and every doubling helps. 32 tries 16 units with the usual
population of 64 on the Mac; but with more parameters evolution needs more samples per generation (CMA-ES's usual
population grows with the log of the dimensions, and our runs are noisy). The new PC has 128 threads.

**Setup.** From `runs/exp29-mean-gen1200`, the new units with zero weights; `--mixed --gap 1 --frontier --path --life
600 --budget 30`, sigma 0.1, 8 episodes, 1200 generations, seed 1. Three runs: 16 units with population 256, 32 with
256, and 8 with 256 (to tell the population's effect from the size's). On pc2, 16 threads each, started 2026-12-11
15:22; runs `runs/planner2d-reflex-hidden-{8,16,32}-population-256-mixed-from-exp29-touching-budget-30-gap-1-world-600-s-store`.

**Expected.** At generation 1200, 32 units and 256 above 8 units and 256 by 10 or more in the mixed test, and both
above 29's final (−59).

**Actual (04:00).** Not met. 32 units with population 256 at 1200, mean on 1024 arenas, robust: −41.7 ± 2.4, touching
52 s, overheated 113 s; 29's mean (the start), scored the same way: −20.4 ± 2.0, 34 s, 1 s. The bigger brain went
backwards, mostly by overheating. 8 and 16 units are near 1200.

**8 units (03:50).** −13.2 ± 1.8, touching 27 s, overheated 0 s: better than the start (−20.4) by 7, and better than 32
units by 28. So with population 256 the smaller brain gains and the bigger one loses; 16 units are near 1200.

**16 units (04:45).** −7.9 ± 1.6, touching 22 s (by a tag 12 s, elsewhere 8 s), overheated 0 s: the best of the
three and 12.5 above the start. At population 256: 8 units −13.2, 16 units −7.9, 32 units −41.7. Not met (32 units are
not above 8); both small ones are above 29's final. Seed 1 only; 32 units lost to overheating, which may be the seed.

**Repeat.** 8 units, seed 2, pc2, 16 threads, from 04:25 (commit b9b0dfe), otherwise the same; run
`runs/exp34-reflex-hidden-8-population-256-mixed-from-exp29-seed2`. Expected: also above the start (−20.4) at 1200.
16 and 32 units, seed 2, the same way from 04:50 (runs `...-hidden-16-...-seed2`, `...-hidden-32-...-seed2`).
Expected: 16 units again the best of the three; 32 units, if its seed 1 overheated by chance, within 10 of 16 units.

## 35. Food out in the room (2026-12-11, done: one seed of three gained)

**Question.** If the food stands out in the room, 0.6 m from the walls, instead of on them, does touching stop being a
problem, and does it pay to move the food out gradually?

**Why.** Since 19, much of the work has gone into touching, and much of what is left of it is by the food (29, 32): the
tag is on the wall and eating means coming within 0.5 m of it, so a robot that eats is next to a wall, and margin 0.06
counts that as touching. We have been pricing a conflict we built into the world. For the goal it is also the wrong
food: a rat's food is on the floor and it walks right up to it; later the food may be a charging dock, which the robot
has to touch. The user suggested rethinking the tag on the wall. A first check with no evolution: 32's final at once
in a world with the food 0.6 m out gets −6 in the mixed test instead of −28, touching 20 s instead of 42, but in some
episodes the barrier, which stands between the tags, moves with them and the brain no longer finds its way.

**Setup.** New `--standoff D` (commit 47a8008): every tag on a thin post D m from its wall, still facing the room; the
post is not an obstacle, and obstacles that would stand in the way of it go, as on the walls. `--standoff-ramp G`:
the tags move out from the walls linearly over G generations (the test is always at D). From 32's mean at generation
1200 (`runs/exp32-mean-gen1200`, 16 hidden units), as 32 otherwise: `--mixed --gap 1 --frontier --path --life 600
--budget 30`, population 64, 8 episodes, sigma 0.1, 1200 generations. Three runs on pc2, 8 threads each, started about
17:00: D 0.6 with a ramp of 600, seeds 1 and 2, and D 0.6 at once, seed 1 (`runs/planner2d-reflex-hidden-16-mixed-food-
out-0.6-ramp-600-from-exp32-touching-budget-30-gap-1-world-600-s-store-seed{1,2}` and `...-food-out-0.6-at-once-...
-seed1`).

**Expected.** At generation 1200, with the ramp: mixed test (food out) +5 or more, touching under 15 s, experiment 4
(food out) 8 of 11 or more, roam 12 or more. At once: lower than the ramp by 10 or more at generation 300, within 5 of
it at 1200. If the ramp's final is not above 32's −28, moving the food is not the fix and touching comes from elsewhere
(the barrier, the margin).

**Actual (all done by 23:05).** Not met, and the seeds disagree: seed 1 of each added nothing in 1200 generations,
the ramp's seed 2 gained 8 in mixed and halved the touching in alone (`runs/exp35-ramp-s2-mean-gen1200`). On 1024 arenas, robust, all with the food 0.6 m out (CMA means `runs/exp35-{at-once-s1,ramp-s1}-mean-gen1200`):

| Brain | Mixed | Touching (mixed) | Roam | Alone | Touching (alone) |
|---|---|---|---|---|---|
| Start: 32's mean, food out | −11.2 ± 1.3 | 23 s | 13.8 ± 0.2 | −37.7 ± 1.8 | 47 s |
| At once, seed 1 | −11.4 ± 1.8 | 24 s | 11.5 ± 0.4 | −37.5 ± 2.3 | 47 s |
| Ramp 600, seed 1 | −11.0 ± 1.6 | 24 s | 13.2 ± 0.3 | −35.7 ± 2.1 | 46 s |
| Ramp 600, seed 2 | −3.4 ± 1.2 | 15 s | 12.9 ± 0.3 | −20.3 ± 1.7 | 30 s |
| Expected (ramp) | +5 or more | under 15 s | 12 or more | | |

Moving the food out helps 32's brain by itself (−11.2 against −16.4 on the walls, see 44), but the touching stays at 23
s, and evolution does not lower it. Where (`spider.where_touch`, the ramp's mean): 29 s within 1 m of a tag, 2 s
elsewhere; it spends 655 of its 738 s by a tag. So the touching is by the food still, even 0.6 m out from the wall:
the brain hugs the tag's surroundings. Experiment 4 in the food-out world: the at once mean finds 2 of 9 (32 on the
walls: 9 of 11; not the same arenas).

**Lessons.**
- The touching left with the food out is near the tags, but `where_touch`'s 1 m around a tag also takes in the wall
  0.6 m behind it: whether the brain walks past the tag into the wall, or touches something else there, needs a look
  (a film of the touching) before more runs on it.

## 36. The food a charging dock (2026-12-11, running)

**Question.** Can the forager learn to eat as at a real charging dock: walk onto a small plate in front of the tag, lie
still on it, and stay while the battery fills slowly? And does it get there if the old food turns into the dock
gradually?

**Why.** The food should lead to the goal: an animal that lives in the room on its own has to charge itself.
Quadrupeds such as the Unitree B2 and DEEP Robotics X30 dock by lying down on a contact plate, finding it by a visual
fiducial and creeping in on it (a summary by YUANZHI ROBOTICS, 2026); issue #14's bowl, where the robot waits for a
person, is the same place where it settles. A dock stands at a wall (its cable), but its plate keeps the robot clear
of the wall, so eating no longer means touching (35 asks the same with the food out in the room). The old food
vanished when eaten (regrowing), which kept the robot moving but is not true of a dock; whatever should drive the robot
away from a full charger (a second need elsewhere, curiosity) is for later experiments.

**Setup.** New `--pad R --rest S --charge C` (commit cbdbde6): a plate of radius R, its centre 0.42 m out from each tag
(the robot's edge 0.14 m from the wall, clear of the margin); the robot charges while its centre is on it and it moves
less than S of any command, the battery filling from empty in C s; the dock never runs out (the reflex's memory no
longer marks it gone after a meal), and a meal is a docking. `--dock-ramp G`: from the old food's like (plate 0.5 m,
any move, filling in 3 s) to R, S, C linearly over G generations. Without `--pad` the world is exactly the old one
(scores identical). From 32's mean at generation 1200 (`runs/exp32-mean-gen1200`): R 0.15, S 0.1 (the robot lying,
as `heat measured`'s REST), C 120; as 32 otherwise (`--mixed --gap 1 --frontier --path --life 600 --budget 30`,
16 hidden units, population 64, 8 episodes, sigma 0.1, 1200 generations). Ramp of 600, seed 1 (pc1, 4 threads) and
seed 2 (Mac, 3 threads); at once, seed 1 (pc1, 4 threads); started about 17:15. Runs
`runs/planner2d-reflex-hidden-16-mixed-dock-pad-0.15-rest-0.1-charge-120-{ramp-600,at-once}-from-exp32-touching-budget-30-gap-1-world-600-s-store-seed{1,2}`.

Before evolution, 32's final in the mixed test: −28 with the old food, −21 with the ramp's starting dock, −53 with the
final dock (0.2 dockings an episode: it does not stop on the plate).

**Expected.** With the ramp, at generation 1200 in the final dock's mixed test: −10 or better, at least 2 dockings an
episode, touching under 20 s; at once: still below −30 at generation 300, catching up by 1200 at most to within 10 of
the ramp. The roaming food keeps it moving; in the barrier world it will find the dock and stay on it.

**Actual (ramp seed 2, generation 1200).** Partly. It learned to dock, but not without touching. The population's mean at
generation 1200 (`runs/exp36-ramp600-s2-mean-gen1200`) in the final dock's mixed test: −51.5 robust (−69 nominal),
12.1 dockings an episode, touching 60 s; the champion −43.6, 22.4 dockings, touching 53 s. Before evolution it was −53
with 0.2 dockings: dockings rose sixtyfold as expected, the score did not, as the touching grew (expected under 20 s).

**Continued (seed 2, to generation 2400, Mac, from 18:50).** The price of touching was still rising at 1200 (0.044,
from 0.024 at 600) and the population's touching falling (75 → 35 s): the budget had not caught up yet. Same command
with `--generations 2400` (it resumes). Expected at 2400, the mean in the final dock's mixed test: touching under 30 s
robust, at least 8 dockings an episode, −25 or better (32's −28 with the old food).


**Actual (seed 1, ramp and at once, generation 1200, pc1).** The ramp helped, as expected; the touching, as for seed 2,
did not fall. The population's means in the final dock's mixed test, robust (nominal):

| Run, seed 1 | Score | Dockings an episode | Touching, s | Lived, s of 900 |
|---|---|---|---|---|
| Ramp of 600, mean (`runs/exp36-ramp-600-s1-mean-gen1200`) | −49.5 (−45.8) | 13.9 (9.2) | 58 (54) | 500 |
| At once, mean (`runs/exp36-at-once-s1-mean-gen1200`) | −82.2 (−130.6) | 21.2 (23.8) | 92 (142) | 595 |
| Ramp of 600, champion | −61.7 | 18.2 | 70 | 495 |
| At once, champion | −59.8 | 1.9 | 67 | 405 |

At once docks more and lives longer, but leans on the wall by the dock half as much again; the ramp ends 33 better
(expected: within 10), and both seeds of the ramp land on the same −50 with about 13 dockings and 60 s of touching. So
the dock is learnt either way, and what is left is the touching, which the budget's price has not caught up with.

**Continued (seed 1, both, to generation 2400, pc1, from 20:20).** As seed 2: does a converged price bring the
touching under 30 s, and does at once catch up with the ramp given the time? Expected at 2400, robust: the ramp −25
or better, touching under 30 s, at least 8 dockings; at once within 10 of the ramp.

**Actual (seed 2 at generation 2400).** Not met. The mean (`runs/exp36-ramp600-s2-mean-gen2400`) in the final dock's
mixed test: −49.4 robust (−61.4 nominal), 15.9 dockings, touching 58 s; at 1200 it was −51.5, 12.1 and 60 s. The
champion −34.9, 29.4 dockings, touching 45 s. The price of touching rose steadily (0.044 at 1200, 0.084 at 2400, still
far below the test's 1), while the population's touching swung between 13 and 120 s around a level above the budget
of 30. Where it touches (`python -m spider.where_touch`, new): by a tag 61 s and elsewhere 13 s an episode (at 1200:
30 and 33): the search learned not to touch, and the dock is where the touching is now. 49 of the 61 s are within
0.27–0.45 m of a tag, on the plate's near edge: the plate (centre 0.42 m out, radius 0.15) reaches 0.27 m from the
wall, inside the touching distance of 0.34 m (radius 0.28 and the margin of 0.06), as 22's margin did with the food.
Moving the plate out to 0.49 m (new `--dock-out`, default 0.42 as before) does not help this brain by itself (touching
62 s): it walks up close to the tag either way.

**Lessons.**
- The budget's price rises at `price_step` × (touching − budget) a generation, too slowly for 2400 generations to
  converge from 0; experiment 40 tries a tenfold step.
- The plate should lie clear of the touching distance; a dock in a later run should use `--dock-out` 0.49 or more.

**Repeats (pc2, from 20:25, 8 threads each, 1200 generations).** At once with seed 2 and the ramp with seed 3, since
one seed is an anecdote (see [Lessons](Lessons)). Expected at 1200, as seeds 1 and 2: the ramp's mean −50 ± 10 with
about 13 dockings and 60 s of touching; at once at least 20 worse than the ramp.

**Rechecked (experiment 44).** The 16-episode test misled here. On 1024 other arenas, on the CPU, robust, with its
standard error: at once (seed 1) −29.6 ± 2.5, 23.0 dockings, touching 40 s; the ramp (seed 1) −49.2 ± 2.7, 16.2 and
58 s; the ramp seed 2 −53.1 ± 3.7 at 1200 and −58.5 ± 4.1 at 2400. So for seed 1 **at once is better than the ramp by
20**, about five times the joint error, the reverse of "the ramp ends 33 better": at once's −82 was an unlucky draw of
16 arenas (its error there 38). Seed 2's "no better at 2400 than at 1200" holds. Whether the ramp helps at all waits
for the repeats; one seed each is still an anecdote.

**Seed 1's at once at 2400 (pc1, done 23:05).** −24.6 ± 2.7, 19.7 dockings, touching 34 s: from −29.6 at 1200, within
twice the joint error. The ramp at 2400 −36.2 ± 2.6.

**Seed 1's ramp at 2400 (pc1, done 22:30).** On 1024 arenas, robust: −36.2 ± 2.6 (from −49.2 ± 2.7 at 1200), 21.6
dockings, touching 45 s: a real gain, and close to where at once was at 1200 (−29.6). The ramp seems to get there, later.

## 37. Growing the brain: 16 units to 32 after a plateau (2026-12-11, running)

**Question.** When a brain has stopped improving, does adding units that at first change nothing (zero weights in and
out) let evolution go further than going on with the same brain?

**Why.** The first test of #21 (growing the brain as needed, like the world's knobs). 32 (16 units, grown from 28's 8)
learnt both skills better than 28, but its CMA mean had levelled off by generation 1200, losing on touching. Growth is
already function-preserving in `planner2d.grow`: the new units have zero weights in and out, so the brain behaves
exactly as before until evolution gives them weights.

**Setup.** From 32's final mean (`runs/exp32-mean-gen1200`, 16 units), 32's settings: `--mixed --gap 1 --frontier
--path --life 600 --budget 30`, population 64, 8 episodes, sigma 0.1, 1200 generations, seed 1. Two runs, differing
only in `--hidden`: 32 (grown) and 16 (the control, going on unchanged), so a gain is told from simply evolving longer.
Mac, 3 threads each, started 17:40 at commit 518b571, about 6.5 s a generation (done about 19:50). Runs
`runs/planner2d-reflex-grown-16-to-{32,16}-mixed-from-exp32-touching-budget-30-gap-1-world-600-s-store-seed1`.
Later compared with 34's 32 units from the start (pc2).

**Expected.** The grown brain's mean at generation 1200 beats the control's on the mixed test by 10 or more, with
experiment 4 kept at 8 of 11 or more and touching (mixed) below 35 s. If both end equal, size is no longer the limit
at this point and growing needs a reason (a new sense, a new need) rather than a plateau. One seed: a difference
under 10 is noise.


## 38. The camera's lag: does the brain care? (2026-12-11, done: yes)

**Question.** The real claw camera shows the world 0.05–0.2 s late (40–80 ms in bright light, 110–180 ms in the dark;
[Robot sessions](Robot-sessions), camera session). The model's camera has no lag. Does the best brain suffer from it?

**Why.** A sense's knob (#20): before evolving with a lag, see whether the lag matters at all. The brain decides once a
second (`DECIDE`) and walks about 0.22 m/s, so 0.2 s is 4 cm: probably little.

**Setup.** New `--camera-lag S` (forage2d.run's `camera_lag`): the brain gets the camera's view (seen, bearing,
distance, which tag) of S seconds ago while eating and docking go by the present one; the camera is then taken every
0.1 s step, a fraction of a step being the chance of the older view, so the knob is continuous. 32's mean at generation
1200 (`runs/exp32-mean-gen1200`), `planner2d score --mixed --gap 1 --life 600 --camera-lag S` for S = 0, 0.1, 0.2,
0.5, 1, 2. No evolution.

**Expected.** Within the noise (a few points) up to 0.2 s; at 1 s clearly worse, as the view is then one decision old.

**Actual.** Met for the real lag, wrong at 1 s: the brain did not care up to 1 s.

| lag (s) | robust | nominal | meals | touching (robust, s) | whole time (robust) |
|---|---|---|---|---|---|
| 0 | −28.2 | −11.5 | 6.9 | 42 | 81 % |
| 0.1 | −19.7 | −12.5 | 6.5 | 33 | 81 % |
| 0.2 | −22.1 | −10.8 | 5.8 | 36 | 81 % |
| 0.5 | −16.4 | −14.7 | 6.1 | 30 | 81 % |
| 1 | −18.2 | −14.9 | 5.1 | 32 | 75 % |
| 2 | −28.8 | −26.2 | 3.2 | 40 | 50 % |

With 0 the scores are exactly 32's final (the lag's code is off then). Meals fall steadily with the lag (6.9 → 5.1 at
1 s), the score not: fewer meals came with less touching. At 2 s the brain starves (whole time 50 %).

**Lessons.** With decisions once a second the real camera's lag costs nothing; it starts to matter at about two
decisions. The knob is for later, when the brain decides faster (or walks faster), or for a camera that sees only
every few seconds. No film: nothing to see.


## 39. The best searcher, touching less (2026-12-11, done: touching less, searching less)

**Question.** 32 seed 2 searches perfectly (experiment 4 11 of 11) but loses its score to touching (56 s in the mixed
test). Does a tighter touching budget keep the search and cut the touching?

**Why.** Touching is the main loss of every 16-unit brain (32, 32 seed 2, 36). 22 showed that a price on touching
trades off against the search when it is fixed; the budget sets the touching and lets the price find itself.

**Setup.** From `runs/exp32-seed2-mean-gen1200`, as 32 but `--budget 15` (was 30): `planner2d evolve --agent reflex
--hidden 16 --mixed --gap 1 --frontier --path --life 600 --budget 15 --sigma 0.1 --episodes 8 --population 64
--generations 1200 --seed 1`, Mac, 3 threads, started 19:05.

**Expected.** At generation 1200, robust: touching in the mixed test under 30 s, experiment 4 at least 9 of 11, mixed
−15 or better, roam above 6.

**Actual.** Partly: the touching fell, but none of the four numbers reached its mark. The mean at 1200
(`runs/exp39-mean-gen1200`) against its start (32 seed 2's mean), robust:

| | Mixed | Touching (mixed), s | Roam | Barrier alone | Experiment 4 |
|---|---|---|---|---|---|
| Start (32 seed 2) | −40.9 | 56 | 6.7 | −90 | 11 of 11 |
| 39 at 1200 | −25.7 | 40 | 5.8 | −61 | 8 of 11 |
| Expected | −15 or better | under 30 | above 6 | | at least 9 |

Touching by a tag 30 s, elsewhere 7 s (`spider.where_touch`). The price of touching reached only 0.041 (0.020 at 300),
and the population's touching swung between 9 and 88 s around the budget of 15: as in 36, the price had not converged.
Searching paid for it: 11 of 11 fell to 8.

![39's mean in arena 1000003, behind the barrier](https://github.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/blob/master/films/exp39-mean-alone-barrier.gif)

*39's mean in arena 1000003: it wanders on its own side of the barrier, never round the open end, and starves at
380 s, 0 meals.*

**Lessons.**
- A tighter budget trades searching for touching: with the price rising this slowly, the cheapest way to touch less was
  to explore less. 42 asks whether a faster price changes the trade.
- `spider.experiments` failed on runs that save `standoff` as null (fixed in c440bcf).

**Rechecked (experiment 44).** On 1024 other arenas, CPU, robust, against its start (32 seed 2's mean): mixed −19.5 ±
1.8 from −22.8 ± 2.1 (within the noise, not the −41 to −26 above), touching 33 s from 37; alone −49.2 ± 2.4 from −57.0
± 2.8 (real, about two joint errors); roam 6.1 ± 0.5 from 5.2 ± 0.7. So the gain in mixed was mostly noise, the touching
fell a little, and experiment 4's 8 of 11 (a fixed check, not rescored) still shows the searching lost.

## 40. A faster price of touching at the dock (2026-12-11, done: less touching, and little docking)

**Question.** Does the budget bring the docker's touching down to 30 s if its price rises ten times as fast?

**Why.** In 36 the price had reached only 0.084 by generation 2400, and the touching stayed at about 60 s: the budget
had not converged. If a faster price brings it down without losing the dockings, the dock is solved in this world.

**Setup.** From 36 seed 2's mean at 2400 (`runs/exp36-ramp600-s2-mean-gen2400`), the final dock (`--pad 0.15 --rest
0.1 --charge 120`, plate at 0.42 as before), `--budget 30 --collision 0.084 --price-step 1e-5` (ten times the default),
otherwise as 36; seed 1, 600 generations, Mac, 3 threads, from 20:40 (commit fde626f). Run
`runs/planner2d-reflex-hidden-16-mixed-dock-from-exp36-s2-gen2400-price-step-1e-5-touching-budget-30-gap-1-world-600-s-store`.

**Expected.** At 600, the mean in the final dock's mixed test, robust: touching under 35 s, at least 10 dockings, −35
or better (from −49.4, 15.9 and 58 s). Most of the touching left by the plate's near edge (`spider.where_touch`), since
the plate reaches into the touching distance.

**Actual.** Partly, in the wrong way: the touching went, and the docking with it. The mean at 600
(`runs/exp40-mean-gen600`), robust: 5.9 (from −49.4), 2.2 dockings (from 15.9), touching 2 s (from 58), lived 483 s;
standing still scores 8.1, so it is now worse than doing nothing. The price overshot: from 0.085 it rose to about 0.09
by generation 100, the population's touching fell below the budget by 200 (7 s, 0.7 s at 300), and the price fell back
to 0.038 at 600, but by then the dock was gone. With the plate's near edge inside the touching distance, every docking
cost touching, so the quickest way to touch less was to dock less. Moving the plate out to 0.49 m does not bring the
docking back by itself (5.6, 2.2 dockings).

**Lessons.**
- A price that rises fast overshoots, and what is lost while it is too high (here the docking) does not come back as
  it falls: the budget's step is a knob that needs to be slow, as 36 and 39 showed it should not be too slow.
- A reward and a penalty in the same place train the robot to avoid both: the plate has to lie clear of the wall.
  43 continues from this brain with the plate clear; 41 starts clear from 32.

**Rechecked (experiment 44).** On 1024 other arenas, CPU, robust: −10.9 ± 2.5, 5.8 dockings, touching 19 s (not 2),
lived 495 s; standing still 7.9. Against the start (36 seed 2 at 2400: −58.5 ± 4.1, 36.8 dockings, 69 s) the verdict
holds: much less touching, most of the docking gone, worse than standing still.

## 41. The dock clear of the wall, with a faster price, from the start (2026-12-11, done: partly met)

**Question.** With both of 36's flaws fixed from the start (the plate clear of the touching distance, the price ten
times as fast), does the dock come without the touching?

**Why.** 36 learnt to dock but touched about 60 s an episode, most of it on the plate's near edge, which lay inside the
touching distance, while the price rose too slowly to push it off. 40 fixes the price for a brain that already docks;
this asks whether a run from 32 gets there without the habit forming at all.

**Setup.** As 36's ramp (from `runs/exp32-mean-gen1200`, `--dock-ramp 600`, `--pad 0.15 --rest 0.1 --charge 120`,
16 hidden units, population 64, 8 episodes, 1200 generations), with `--dock-out 0.49` (the plate's near edge 0.34 m
from the wall, just clear of touching) and `--price-step 1e-5`; seed 1, pc2, 8 threads, from 21:40 (commit c30e707). Run `runs/planner2d-reflex-hidden-16-mixed-dock-out-0.49-pad-0.15-rest-0.1-charge-120-ramp-600-from-exp32-price-step-1e-5-touching-budget-30-gap-1-world-600-s-store-seed1`.

**Expected.** At 1200, the mean in the final dock's mixed test (`--dock-out 0.49`), robust: touching under 35 s, at
least 10 dockings an episode, −30 or better (36's ramp: −50, 13 dockings, 60 s), and the touching by a tag no more
than elsewhere (`spider.where_touch`).

**Repeat.** Seed 2 on pc2 from 21:55, the same otherwise (run name ending `-seed2`).

**Actual, seed 1 (03:50).** Three of four met. The mean at 1200 (1024 arenas, robust): −21.7 ± 2.1, 15.9 dockings,
touching 30 s, lives 500 s; but by a tag 31 s against 8 s elsewhere, so the touching is still mostly at the charger.
The price peaked at 0.067 (generation 426) and fell to 0.017.

**Seed 2 (04:45).** −27.5 ± 1.9, 10.8 dockings, touching 36 s (by a tag 30 s, elsewhere 22 s); the price rose to
0.106 and was still there at 1200. Over both seeds: better than 36's ramp (−50) by 22–28, docks 11–16 times, touches
30–36 s, still mostly by a tag. Clearing the plate from the start halves the loss but does not remove the touching.

## 42. A faster price of touching, without the dock (2026-12-11, done: touching gone, searching gone)

**Question.** Does a ten times faster price bring 39's touching down to its budget of 15 s, and at what cost to
searching?

**Why.** 39 and 36 both ended with the price far from converged. 40 asks this at the dock; this is the same in the
barrier and roaming worlds, where searching is what the touching costs.

**Setup.** From 39's mean (`runs/exp39-mean-gen1200`), as 39 (`--budget 15`) with `--collision 0.041 --price-step
1e-5`, 600 generations, seed 1, Mac, 3 threads, from 21:45 (commit c440bcf). Run
`runs/planner2d-reflex-hidden-16-mixed-from-exp39-price-step-1e-5-touching-budget-15-gap-1-world-600-s-store`.

**Expected.** At 600, robust: touching in the mixed test under 25 s, mixed −20 or better, roam above 5, experiment 4
at least 6 of 11 (searching falling further, as it did in 39).

**Actual.** Partly: the touching went, and the searching with it. The mean at 600 (`runs/exp42-mean-gen600`) on 1024
arenas, robust, against its start (39's mean): mixed +2.1 ± 0.8 (from −19.5 ± 1.8), touching 10 s (from 33), 3.8
meals (from 5.7); roam 11.6 ± 0.3 (from 6.1); alone −11.6 ± 1.4 (from −49.2), touching 21 s, 3.0 meals; experiment 4: 0
of 11 (from 8). Standing still scores 8.0, so even the best mixed score so far is below doing nothing. The price rose
from 0.042 to 0.087 by generation 100 and stayed near 0.10; the population's touching fell from 86 s to about 20.

**Lessons.**
- With touching priced, the cheapest way to touch less is to go fewer places: the barrier's way round is lost first
  (39, 42). Searching needs to pay more than the touching on the way costs, or touching be avoidable while searching.

## 43. The plate clear of the wall, after the docking was lost (2026-12-11, done: the docking not regained)

**Question.** Once docking no longer costs touching, does 40's brain, which unlearnt docking, learn it again?

**Why.** 40 lost the dock because the plate lay inside the touching distance. If the docking comes back with the
plate clear, the dock and the touching are separable and the world, not the search, was the trouble.

**Setup.** From 40's mean (`runs/exp40-mean-gen600`), as 40 with `--dock-out 0.49` and `--collision 0.038` (40's
final price), `--price-step 1e-5`, 600 generations, seed 1, Mac, 3 threads, from 22:00 (commit c440bcf). Run
`runs/planner2d-reflex-hidden-16-mixed-dock-out-0.49-from-exp40-price-step-1e-5-touching-budget-30-gap-1-world-600-s-store`.

**Expected.** At 600, the mean in the final dock's mixed test with `--dock-out 0.49`, robust: at least 8 dockings,
touching under 15 s, 10 or better (above standing still's 8.1).

**Actual.** Not met: the docking did not come back. The mean at 600 (`runs/exp43-mean-gen600`), plate at 0.49, on
1024 arenas, robust, collision 1 as in the other tests: −10.0 ± 2.2, 7.8 dockings, touching 18 s, lived 506 s; its
start (40's mean) in the same test −10.4 ± 2.4, 6.5 dockings, 19 s; standing still 8.0. The price fell from 0.038 to
0 by generation 500, and the population's touching stayed under the budget, so nothing pushed against docking, and
still it was not relearnt in 600 generations.

**Lessons.**
- A skill lost is not regained by removing the cause: once the population has left docking, nothing in a nearby
  brain is rewarded for it. Better to keep it from being lost (a slower price, the plate clear from the start: 41, 46).

## 44. Meta: how noisy is the test? (2026-12-11, done: noisier than expected; 36's verdict reversed)

**Question.** How much of a difference between two brains in `planner2d score` is noise, and which of the recent
conclusions survive a larger test?

**Why.** The test is 16 episodes (`TEST_SEEDS`). On 64 other arenas, 36 seed 2's mean at 2400 scored −47.1 with a
standard error of 9.8, so the per-episode spread is about 78 and the 16-episode test's error about 20. Also, `score`
ran on the Mac's GPU (`mps`, its default device) while evolution runs on the CPU, and the same brain scored −49.4 there
and −65.4 on the CPU: rounding sends the episodes apart. Conclusions such as 36's "the ramp ends 33 better than at once"
were drawn from differences of the size of the noise.

**Setup.** `planner2d score` gets `--episodes N` (default 256: arenas from 2,000,000, apart from evolution's training
and test seeds) and the CPU by default, and prints each mean with its standard error. Rescore with it: 32's and 32 seed
2's means, 36's ramp (seeds 1 and 2 at 1200, seed 2 at 2400) and at once (seed 1), 39, 40.

**Expected.** Per-episode spread 60–100 in the dock's mixed test, so a standard error of 4–6 on 256 episodes. 36's ramp
better than at once by more than twice the joint error (still true); 36 seed 2 at 2400 no better than at 1200 (within
the error); 39 better than its start in mixed by more than the error.

**Next meta-experiments** (planned as issues): a budget controller for the collision price
([#23](https://github.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/issues/23)), a run queue on the PCs
([#24](https://github.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/issues/24)), a one-command report
([#25](https://github.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/issues/25)), a world config file
([#26](https://github.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/issues/26)), shorter runs with interim evaluation
([#27](https://github.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/issues/27)).

**Actual.** Partly met, and worse than expected. `planner2d score` now runs on the CPU by default, prints every mean
with its standard error and takes `--episodes` (default 1024, about a minute: 256 were cheap enough to go further;
`--episodes 0` gives the old 16). Each brain in its own world, robust, mixed test:

| Brain | Old test (16, CPU) | 1024 arenas | Per-episode spread |
|---|---|---|---|
| 32's mean | −18.5 ± 11.0 | −16.4 ± 1.9 | 60 |
| 32 seed 2's mean | −24.6 ± 16.3 | −22.8 ± 2.1 | 68 |
| 36 at once, seed 1, 1200 | −86.1 ± 37.6 | −29.6 ± 2.5 | 79 |
| 36 ramp, seed 1, 1200 | −52.6 ± 18.1 | −49.2 ± 2.7 | 85 |
| 36 ramp, seed 2, 1200 | −54.7 ± 20.7 | −53.1 ± 3.7 | 119 |
| 36 ramp, seed 2, 2400 | −65.4 ± 26.2 | −58.5 ± 4.1 | 132 |
| 39's mean | −21.7 ± 13.5 | −19.5 ± 1.8 | 59 |
| 40's mean | 5.8 ± 1.3 | −10.9 ± 2.5 | 80 |
| Expected | | error 4–6 on 256 | 60–100 |

- The spread is 60–130 (the docks' the widest), so the old test's error was 11–38, as large as most differences we
  read off it.
- 36: **reversed.** At once beats the ramp by 20 (joint error 3.7), not the other way by 33. Not met.
- 36 seed 2 at 2400 no better than at 1200: met (−58.5 against −53.1).
- 39 better than its start in mixed by more than the error: not met (3.3, joint error 2.8); it is better alone (7.8,
  joint 3.7).
- 40's touching is 19 s, not 2: the 16 arenas happened to be easy ones; its verdict holds.
- The device: the same brain on the CPU and on mps differs by up to 16 on 16 episodes; on 1024 it no longer matters
  which, but the CPU matches evolution's runs exactly.

**Lessons.**
- Read no difference from the 16-episode test; score on 1024 arenas and compare with the joint standard error
  (√(e₁² + e₂²)). Twice the joint error is a finding, less is not.
- One unlucky draw can reverse a verdict (36); the earlier experiments' numbers in this log are the old test's and
  carry its error of about 10–40.

## 45. The dock at once or by a ramp, on four seeds each (2026-12-11, done: at the edge of met)

**Question.** Is learning the dock at once really better than by a ramp of 600, as 44's recheck of 36 found for seed 1?

**Why.** 36's verdict reversed on the precise test (at once −29.6 ± 2.5, the ramp −49.2 ± 2.7), but one seed each is an
anecdote: the difference between seeds may be as large. If at once wins, a knob helps only when the jump is too big to
cross, and how fast to turn it becomes a setting of its own (issue #20).

**Setup.** As 36 (from 32's mean, `--pad 0.15 --rest 0.1 --charge 120`, budget 30, 1200 generations). At once seeds 1
(36, pc1), 2 (pc2, since 20:25), 3 and 4; the ramp (`--dock-ramp 600`) seeds 1, 2 (36), 3 (pc2, since 20:25) and 4. The
new runs on pc2, 8 threads each, from 22:00 (commit 4593ce8). Scored at 1200 by each run's mean on 1024 arenas, robust.

**Expected.** At once better than the ramp by 10 or more in the mean over the four seeds, beyond twice the joint error
of the two means (taken over seeds); at once touches less and docks more.

**Interim (02:35).** At once seed 2: −32.6 ± 2.7, 13.2 dockings, touching 41 s (by a tag 120 s, elsewhere 6 s). The
ramp seed 3: −63.3 ± 3.1, 24.6 dockings, 72 s (by a tag 42 s, elsewhere 17 s). With 36's seed 1 (at once −29.6, ramp
−49.2) and the ramp seed 2 (−53.1): at once −31.1 over 2 seeds, the ramp −55.2 over 3. Seeds 3, 4 of at once and 4 of
the ramp are on pc2.

**Actual (04:45).** At the edge of met.

| Seed | At once: score, dockings, touching | The ramp |
|---|---|---|
| 1 (36) | −29.6 | −49.2 |
| 2 | −32.6, 13.2, 41 s | −53.1 |
| 3 | −34.8 ± 2.8, 15.2, 44 s | −63.3, 24.6, 72 s |
| 4 | −40.5 ± 3.0, 18.5, 50 s | −30.2 ± 2.4, 26.5, 40 s |

At once −34.4 ± 2.3 over the four seeds, the ramp −49.0 ± 6.9: at once better by 14.6, exactly twice the joint error
(14.6). At once is steadier (−30 to −41); the ramp spreads from −30 to −63, and its seed 4 is the best of all eight, so
the ramp is a lottery rather than worse every time. The ramp docks more (25 against 15) and touches more.

## 46. The dock at once, the plate clear of the wall (2026-12-11, running)

**Question.** With the plate clear of the touching distance (`--dock-out 0.49`), does learning the dock at once bring
the touching under the budget without losing the docking?

**Why.** At once was the better way to the dock (44's recheck of 36; 45 checks it on more seeds), and 36 found most of
the touching on the plate's near edge, which reaches into the touching distance by the wall. 41 tries the plate clear
with a ramp and a faster price; this is the plainer case: at once, the default price step.

**Setup.** As 36's at once (from 32's mean, `--pad 0.15 --rest 0.1 --charge 120`, budget 30), plus `--dock-out 0.49`;
seed 1, 1200 generations, pc1, 4 threads, from 22:40 (commit 4593ce8).
Run `runs/planner2d-reflex-hidden-16-mixed-dock-out-0.49-pad-0.15-rest-0.1-charge-120-at-once-from-exp32-touching-budget-30-gap-1-world-600-s-store-seed1`.

**Expected.** At 1200, the mean on 1024 arenas, robust, in its own world: touching under 30 s (36's at once seed 1: 40
s), at least 20 dockings (23), score −20 or better (−29.6); most of the touching left away from the tags
(`spider.where_touch`).

**Seed 4 (Mac, done 00:10; seeds 1–3 on the PCs, paused at 23:45).** The mean (`runs/exp46-s4-mean-gen1200`) on 1024
arenas, robust: −23.4 ± 2.8, 14.9 dockings, touching 32 s; `where_touch` (16 arenas) 56 s by a tag, 11 s elsewhere.
Near the expected touching and score, short of the dockings; the price only reached 0.011.
Seeds 5 and 6 (Mac, done 01:15–01:25): −18.0 ± 2.7, 11.6 dockings, touching 27 s (by a tag 24 s, elsewhere 3 s;
experiment 4: 1 of 11) and −23.7 ± 3.1, 17.8 dockings, 33 s (by a tag 81 s, elsewhere 13 s; 0 of 11). So far, with
seed 4: the touching meets the budget, the score is near −20, but the dockings (12–18) stay short of 20: the clear
plate halves the touching away from the tags, it does not keep 36's docking.
Seed 1 (pc1, done 01:34): −31.1 ± 2.6, 20.1 dockings, touching 41 s (by a tag 118 s, elsewhere 12 s; experiment 4:
0 of 11). The most docking and the most touching: seed 1 kept 36's habit of walking up to the tag.
Seed 3 (pc2, done 05:10): −30.1 ± 2.8, 24.8 dockings, touching 39 s (by a tag 71 s, elsewhere 13 s). The same trade
as seed 1: more docking, more touching by the tag. Seed 2 is near 1200.

## 47. Meta: a controller for the price of touching (2026-12-11, done: worse than the step on four seeds)

**Question.** Does a controller on the smoothed touching (issue #23) bring the touching to the budget and hold it
there, without the price winding up, better than the fixed price step?

**Why.** The price moves by `price_step` × (touching − budget) every generation, on one generation's noisy touching
(it swings from 13 to 120 s in 36). At 1e-6 it is too slow (36, 39); at 1e-5 it overshoots and winds up: in 40 the
touching fell to 0.7 s and the price stayed high for hundreds of generations, falling to 0.038 only by 600. (42 and 40
also show the other trouble, what the brain gives up to touch less; a controller cannot fix that, so here the plate is
clear of the wall.)

**Setup.** `--price-control` (new, commit 231019e): a PI controller on the logarithm of the price, on the touching
smoothed over about 20 generations, the error relative to the budget and clipped to ±1: the price moves by at most 2 %
a generation from the integral (doubling in about 35 generations), plus a proportional part of up to ±50 % at once;
floor 0.001. Two runs from 36 seed 2's mean at 2400 (in this world: −54.0 ± 3.8, 37.1 dockings, touching 64 s), the
final dock with the plate clear (`--dock-out 0.49`), `--budget 30 --collision 0.084`, 600 generations, seed 1, Mac, 3
threads each, from 23:15: the controller (`runs/exp47-price-control-dock-out-0.49-from-exp36-s2-gen2400`) and the step
1e-5 as in 40 (`runs/exp47-price-step-1e-5-dock-out-0.49-from-exp36-s2-gen2400`).

**Expected.** The controller: the smoothed touching within 30 ± 6 s by generation 200 and staying there; the price's
peak at most 1.5 times its final value; at 600, at least 30 dockings (80 % of the start's) and touching under 40 s on
1024 arenas. The step: touching under 15 s for over 100 generations (wound up), the price's peak more than twice its
final value, fewer dockings than the controller.

**Actual (seed 1, done 00:15).** Not met: the controller did worse than the step.

| | Price peak (generation) | Final price | Touching by 100 generations (s) | Mean at 600: score, dockings, touching |
|---|---|---|---|---|
| Controller | 0.190 (17) | 0.005 | 25, 15, 12, 19, 20, 35 | −22.9 ± 2.4, 7.3, 31 s |
| Step 1e-5 | 0.089 (150) | 0.031 | 32, 28, 18, 16, 15, 18 | −1.1 ± 1.4, 4.8, 9 s |

Start: −54.0 ± 3.8, 37.1 dockings, 64 s. The controller's proportional part acted on the first generation's touching
(96 s, the error clipped at +1) and lifted the price by 65 % at once; then the integral wound up to a peak of 0.19 in
17 generations, the touching fell under the budget, and the price decayed to 0.005, by when the touching was rising
again: a slow oscillation, not a hold. The smoothed touching was under 15 s for 171 generations (the step: 115) and
within 24–36 s for 128 (the same). Both lost most of the docking even with the plate clear of the wall: 37 dockings to
5–7.

**Seed 3 (Mac, done 02:10)** repeats it: the controller's price peaked at 0.22 (generation 23) and fell to the
floor 0.001, the touching at 100-generation marks 18, 5, 20, 4, 3, 34 s; its mean −11.5 ± 2.2, 8.1 dockings, 20 s.
The step: peak 0.090 (generation 66), touching 25, 7, 4, 0, 10, 54 s; −3.3 ± 1.4, 2.9 dockings, 11 s. Again the step
scores better and both lose the docking.

**Seed 2 (pc2, done 03:35 and 04:40).** The step: −11.2 ± 1.7, 0.1 dockings, touching 19 s. The controller: price peak
0.23 (generation 45), final 0.005; −24.6 ± 2.6, 0.2 dockings, 32 s. Both lost the docking entirely; the step better
again. Four seeds of four: the step better by 8 to 21.

**Seed 4 (pc1, done 03:05)** again: the controller's price peaked at 0.23 (generation 24) and fell to 0.003, touching
13, 3, 18, 15, 19, 33 s; −26.0 ± 2.6, 6.5 dockings, 34 s. The step: peak 0.087 (42), touching 8, 7, 15, 23, 6, 61 s;
−5.7 ± 1.4, 12.7 dockings, 15 s. Three seeds of three: the step better by 8 to 21.

**Lessons.**
- A controller's gains need the population's lag: CMA-ES answers a price in tens of generations, so a 2 % a
  generation integral with a 50 % proportional kick is too fast. The fixed step stays; a slower controller (gains a
  tenth of these, the proportional part on the smoothed touching only after it has settled) would be the next try,
  not now.
- 36 seed 2's brain docks by walking up to the tag (36), so with any real price on touching it gives up docking: the
  plate's place does not save its docking. A brain that has to dock should learn it with the plate clear from the
  start (46).

## 48. A teacher for docking: tuned rules, distilled, then evolved (2026-12-12, running)

**Question.** Can a hand-written docker, its 12 settings tuned by evolution, then copied into the reflex by gradient
descent (DAgger, `spider.distil`, as 25), give a start that docks and keeps off the walls, from which evolution goes
beyond 36?

**Why.** Evolving the reflex itself stalls in a trade-off: with touching priced it gives up docking (40, 46, 47) or
searching (39, 42), and a lost skill does not come back (43). Docking has a right answer (go to the plate's centre,
face the tag, lie down), so a teacher can show it instead of evolution finding it. The untuned rules are a poor teacher
in this world: −85.3 ± 3.3, 10.2 dockings, touching 94 s (113 s by a tag, 17 s elsewhere; 36's at once seed 1 at
2400: −24.6 ± 2.7, 19.7, 34 s).

**Setup.** 36's world (`--mixed --gap 1 --life 600 --pad 0.15 --rest 0.1 --charge 120`, budget 30).
1. The rules: `planner2d evolve --agent hand`, sigma 0.3, population 64, 300 generations, seeds 1 and 2, Mac, 7 threads
   each, from 02:50.
2. The pupil: `spider.distil` from the better rules into a reflex with 16 hidden units (needs the dock's settings
   added to distil).
3. Evolution on from the pupil as 36's at once, 1200 generations.

**Expected.** Scored on 1024 arenas, robust:
1. The tuned rules: at least 20 dockings, touching under 30 s, score −20 or better.
2. The pupil: within 10 of the rules' score.
3. Evolved on: at 1200 better than 36's at once seed 1 at 2400 beyond twice the joint error (about −17 or better),
   still at least 20 dockings.

**Interim: the rules tuned (03:05).** Means at 300, 1024 arenas, robust: seed 1 −67.8 ± 3.7, 36.8 dockings, touching
80 s; seed 2 −71.2 ± 3.7, 31.2, 83 s. Docking learnt (36.8 against the untuned 10.2), the touching not: 181 s by a tag,
18 elsewhere (16 arenas), and nearly all of it while walking (185 s of 199), not while lying on the plate. The path
to the plate grazes the wall. So the rules now approach squarely: to a point 0.4 m further out along the wall's normal,
then straight in (`fast_reflex.PREDOCK`, commit 477414d; this changes the hand baseline too). Seed 1's rules with it:
−36.5 ± 2.5, 15.2 dockings, 46 s. The rules tuned again with it: from seed 1's (seeds 3, 5) and from scratch (seeds 4, 6),
300 generations; 3, 4 on the Mac, 5, 6 on pc1 (4 threads each), from 03:05; 5 and 6 stopped at 04:15 for 49.

**Re-tuned with the square approach (03:30):** seed 3 (from seed 1's) −71.0 ± 3.1, 24.7 dockings, touching 82 s (76 by
a tag, 15 elsewhere); seed 4 (from scratch) −66.2 ± 2.8, 22.1, 77 s. Evolution again bought docking with touching: the
budget's price (0.01 to 0.2 a second) is far below the score's 1, so under it the trade pays. Next, the rules tuned at
the score's own price (`--collision 1`, no budget): seeds 7 (from seed 1's) and 8 (from scratch), Mac, from 03:30.

**Tuned at the score's price (04:00):** seeds 7 and 8 both found the same answer: never dock. Means +3.4 ± 0.3 and
+3.7 ± 0.2, 0.0 dockings, touching 3.5 s, alive 413–430 s. Standing still scores +8.0 (alive 479 s). At the score's
price (a minute of life for every second touching) docking pays only if a whole episode's touching stays under about
7 s: 900 s alive instead of 479 gains 7 minutes. No brain or rules so far docks with so little touching (36's at once:
34 s), so by the score every docking brain is worse than standing still, and the honest optimum is to give up eating.
The stall is in the measure as much as in evolution: the budget's low price (0.01 to 0.2) rewards docking with
touching, the score's high price forbids it.

**Where the rules touch (04:50, seed 1's rules with the square approach, 16 test arenas).** Not on the plate (4 of 0.1 s
steps while charging) and not on the way in: in a few arenas they get stuck for minutes (touching per episode 6 to 195
s), beside the plate and turning in place against a barrier post, in the alone arenas where the barrier stands close to
the tag. A final approach (face the tag, slide onto the point with forward and sideways commands) made it worse
(touching 46 → 63 s) and was dropped. The plate's centre has only 8 cm to spare: touching counts within 0.34 m of a
wall (radius 0.28 and margin 0.06), the centre is 0.42 out. For the strict price the world's geometry matters as much
as the teacher: the plate further out (`--dock-out`), or the barrier kept clear of the plate.

**The plate further out, and the square approach kept clear of the barrier (04:20).** Neither helps. Seed 1's rules
(with the square approach) at dock-out 0.42, 0.49, 0.55 and 0.65: −36.5, −35.6, −34.6, −31.8, touching 46, 45, 44 and
40 s. Moving the square approach's point nearer the plate when the map holds it as blocked: −53.9 (touching 63 s),
worse in two arenas by minutes. A closer look at the worst arena: the robot, 0.17 m from the plate and almost square
on, turns back and forth for 40 s, backing off its front echo and pushed sideways by the side ones, then docks; the
way the map gives to a point this near the wall keeps changing direction. The hand rules' touching is in their small
moves near the plate and the posts, not in where they aim.

## 49. A lower price of touching: a tenth of the score's (2026-12-12, running)

**Question.** If a second of touching costs 0.1 minute of life instead of 1, do the rules and the reflex learn to dock
and stay, beating standing still?

**Why.** 48: at the score's price docking does not pay unless touching stays under about 7 s an episode; the budget's
price (0.01 to 0.2) rewards trading touching for docking. On the robot a light touch of a wall does little harm, so a
tenth is a fair middle. Even at 0.1 every docking brain so far scores below standing still (+8.0): 36's at once seed 1
at 2400 +6.3 ± 0.3 (19.7 dockings, alive 583 s of 900, touching 34 s); 48's rules seed 1 with the square approach +4.4
± 0.2. They dock briefly and leave: a robot lying on a plate would live the whole 900 s.

**Setup.** 36's world, fixed price `--collision 0.1` (no budget), commit 477414d.
1. The rules: from 48's seed 1 (seed 1) and from scratch (seed 2), sigma 0.3, population 64, 300 generations, Mac, 7
   threads each, from 04:10.
2. The reflex: from 36's at once seed 1 at 2400, sigma 0.1, population 64, 600 generations, seeds 1 and 2, pc1, 4
   threads each, from 04:15.

Scored at the same price (`--collision 0.1`), 1024 arenas, robust.

**Expected.** The rules: +10 or better (above standing still by 2), at least 25 dockings, alive 700 s or more. The
reflex at 600: +9 or better, alive 650 s or more. Touching under 40 s for both.

**Actual, the rules (05:10).** Not met: at 0.1 the rules too learn never to dock. Means at 300 (1024 arenas, robust),
at 0.1: seed 1 (from 48's seed 1) +7.0 ± 0.05, seed 2 +6.7 ± 0.1; both 0 dockings, alive 446 s, touching 4 and 7 s
(at the price 1: +3.2 and +0.2). Standing still scores +8.0.

Why docking pays so little even at 0.1, from 48's seed 1 rules on 64 arenas: alive 539 s on average, the whole 900 s in
12 % of them. In a third of the arenas they never dock (alive 343 s, less than standing still, since walking drains
the battery), and in 9 of those 21 the camera never even sees the tag. Where they dock they live 634 s. A docking
charges 0.08 of the battery a second, but they stay on the plate only a moment (2 s on the plate for 22 dockings): they
leave as soon as they are no longer hungry and come back again. So the loss is in finding the charger, not only in the
touching: a brain that does not search pays nothing, and the search fails a third of the time.

**Actual, the reflex (05:45).** Not met: at 600, as with the rules, the reflex gives up docking. Means at 600 (1024
arenas, robust, at the score's price 1, `runs/exp49-mean-seed{1,2}`): seed 1 −4.9 ± 1.7 (alive 473 s, 5.7 dockings,
touching 12.8 s), seed 2 −3.1 ± 1.5 (alive 455 s, 0.3 dockings, touching 10.6 s). In evolution's own test at 0.1 they
scored +7.6 and +6.8. A lower price alone does not lead to docking: the search fails too often for docking to pay.

## 50. A teacher that knows the world: the ceiling, and a reflex that copies it (2026-12-12, running)

**Question.** Can a teacher that knows where every plate, wall and post is dock without touching and beat standing
still, and can the reflex, which has only its sensors, copy it by gradient descent (DAgger, as 25)?

**Why.** 48 and 49: hand rules and evolved brains alike either touch too much to dock (at the score's price docking pays
only under about 7 s of touching an episode) or never find the charger in a third of the arenas. Before more
evolution, it is worth knowing whether the world allows docking without touching at all, and having a teacher that
does it: then the reflex has a right answer to learn from, and the only question is how much of it its sensors allow.

**Setup.** `spider.oracle` (commits 49d6e27, 43f3447): the shortest way (Dijkstra on a 5 cm grid) that keeps 0.39 m
(body, touching's margin and 5 cm) from everything, to the plate nearest by that way; holds the plate's centre facing
the tag with every command under still. Where no plate can be reached without going through something it waits at
the roomiest point it can reach (standing anywhere, the gait's drift takes it into a wall). 36's world plus
`--plate-clear 0.51` (new): no barrier post nearer than 0.51 m to a plate's centre. Without it about one "alone" arena
in five has a barrier post 0.27 m from the plate, and the robot cannot stand on it without touching.
1. The ceiling: `planner2d score oracle --mixed --gap 1 --life 600 --pad 0.15 --rest 0.1 --charge 120 --plate-clear
   0.51`, 1024 arenas.
2. The pupil: `spider.distil --teacher oracle`, same world, 16 hidden units, 8 rounds of 64 episodes, 40 epochs, holdout
   16; seed 1 from scratch, seed 2 from 36's at once seed 1 at 2400; Mac, 6 threads each.
3. If the pupil docks: evolution on from it at the score's price (`--collision 1`), in the plate-clear world.

**Expected.** Scored at the score's price, 1024 arenas, robust:
1. The oracle: +9 or better (standing still +8.0), touching under 5 s, alive 800 s or more.
2. The pupil: better than standing still (+8.0), touching under 15 s. It cannot see a charger it has not met, so it
   will lose some arenas the oracle wins; at least 10 dockings.

**Actual, the oracle (05:30).** Met: +9.65 ± 0.19 (nominal +11.1 ± 0.15), touching 4.6 s, alive 857 s of 900 (the
whole 900 s in 91 % of arenas), 63 meals; standing still +8.0. The first brain to beat standing still. The rest are
arenas whose charger no way reaches: a barrier with an "alone" post closes the gap the robot would pass through (wider
than the gap, 0.56 m against 0.45 m). Getting there: the first version −104.8 (touching 118 s); with the plate clear
−14.7 (29 s); turning in place before walking and sliding when near +2.5 (12 s); standing where the plate has 4 cm
to spare +10.3 (4.6 s, 64 arenas); waiting somewhere roomy when no plate can be reached (it had pushed into a post for
minutes, or stood still and drifted into a wall) removed the last outliers.

**Actual, the pupil (06:00).** Not met. Seed 1 (from scratch), best round (6 of 8): −36.2 ± 3.2, touching 48 s, alive
682 s (the whole 900 s in 42 % of arenas against the rules' 12 %), 41 meals; its last round −57.7 (69 s). Seed 2 (from
36's) −47.4 at its best round on 32 arenas. It learnt to dock and stay, not to keep clear. The copy is poor where the
pupil drives: within 0.1 of the oracle in a quarter to a third of the decisions (error 0.45–0.6) against about half on
the oracle's own episodes (0.09); the oracle goes to chargers the pupil has never seen and around posts it cannot sense
in time. The test swings by 40–60 between rounds.

**Then: evolved on from seed 1's pupil at the score's price** (`--collision 1`, no budget, plate clear), population
64, 600 generations, sigma 0.1 (seed 1) and 0.03 (seed 2), Mac, 6 threads each, from 06:05. Expected: at 600 above
standing still (+8.0) with at least 10 meals, or, if it gives up docking again, a sign that only a teacher limited to
what the robot has seen can be copied.

**Actual, evolved on (06:30).** Not met. Champions (1024 arenas, robust, plate clear): sigma 0.1 (seed 1, generation
360) **+5.2 ± 0.4**, 0 meals, alive 428 s, touching 1.9 s: it gave up docking, as in 48 and 49. Sigma 0.03 (seed 2,
generation 270) **−2.7 ± 1.9**, 48.6 meals, alive 639 s (the whole time in 34 %), touching 13.3 s: it kept docking and
cut the pupil's touching from 48 s to 13, but not to the 7 s that docking needs to pay. Seed 1 crashed at 571 on a bug
(a barrier whose posts `--plate-clear` had all taken away; fixed in 494d409) and was resumed. Lesson: a small sigma
keeps what the teacher taught. A large one finds the local best of standing still.

## 51. Knobs: the price of touching rising gradually (2026-12-12, done: all give up docking)

**Question.** Does a brain that already docks (50's pupil, or 36's at once seed 1 at 2400) keep docking and learn to
stop touching if the price of touching rises slowly from 0.1 to the score's 1, where at once it gives up docking?

**Why.** Every docking brain gives up docking when the price is the score's at once (46, 48, 49), and a lost skill does
not come back (43). 50: docking without touching is possible in this world (the oracle +9.65, standing still +8.0), so
a gradual path may exist where an abrupt one does not. 45's ramp (of the dock itself) did worse than at once, but
there the brains had to learn docking; here they have it and only must not lose it.

**Setup.** `planner2d evolve --collision-ramp 400 --collision-from 0.1 --collision 1` (commit e1e6db7): the price
rises geometrically over 400 generations, the test always at 1. 50's world (`--mixed --gap 1 --life 600 --pad 0.15
--rest 0.1 --charge 120 --plate-clear 0.51`), reflex 16 hidden, frontier and path, population 64, 8 episodes, sigma
0.1, 1200 generations, pc2, 12 threads each, from 06:50:
1. Ramp from 50's pupil (seed 1, best round), seeds 1, 2.
2. Ramp from 36's at once seed 1 at 2400, seeds 1, 2.
3. At once (price 1 from the start) from 36's, seeds 1, 2: the control. The pupil at once is 50's "then" (Mac).

**Expected.** Scored at 1 on 1024 arenas, robust, at 1200: the ramps above standing still (+8.0) with at least 10
meals and touching under 10 s, better than their at once controls beyond twice the joint error. If the at once
controls also keep docking, the knob is not needed.

**Actual (1200 generations, population means, 1024 arenas, robust, scored at 1).** Not met: all six gave up
docking (0 to 1.3 meals), ramps and controls alike. At once from 36: seed 1 **−1.15**, seed 2 **−6.95**. Ramp 400 from
36: seed 1 **−0.87**, seed 2 **−3.30**. Ramp 400 from 50's pupil: seed 1 **−7.9**, seed 2 **−7.8**. All below
standing still (+8.0). The ramps from 36 end slightly above their at once controls, but by a margin within the noise
between seeds, and without docking.

**Lessons.** Raising the price slowly does not keep the docking: once touching costs nearly the score's price,
evolution sheds the docking with the touching, gradual or not. Docking without touching needs a skill these brains do
not have, so the price alone cannot lead them to it. 58 and 59 look for what that skill needs.

## 52. A fair teacher: only what the camera has seen (2026-12-12, running)

**Question.** Can a teacher that does not know unseen chargers beat standing still (+8.0)? Can the reflex copy it better than the pupil of 50 copied the full oracle?

**Why.** The oracle of 50 shows that the body and the score allow beating standing still. But it knows where the chargers are before the camera sees them, so the robot's sensors may still not be enough. The pupil of 50 copied it poorly (19–33 % of decisions close). Part of the reason may be that the oracle went to chargers the pupil could not know about.

**Setup.** `oracle-seen` in `spider/oracle.py` (commit 515e1c6). It knows walls and posts (the robot could learn the map), but goes only to tags the camera has seen. It forgets a tag when it comes near the plate and the tag is gone. To search, it splits the walls into 0.25 m stretches and goes to the clear point that shows the most unlooked stretches per metre of way. There it turns toward them (up to 12 s). When it has looked at all of them, it starts again. On the way it keeps 5 cm more room than the oracle. Score as in 50 (`--plate-clear 0.51`). Distillation as in 50 (DAgger, 16 hidden, 64 episodes per round), but 12 rounds, seeds 1 and 2, on pc2: `runs/exp52-pupil-of-seen-oracle-seed{1,2}`.

How the search took shape (64 arenas, robust): block centres +4.8; the roomiest point in a block −0.8; the point nearest the centre with room −15.8 (spinning, drift into walls); plus spinning only with room +5.4 (deaths: the battery starts at about 0.73, about 300 s of life, and 12 s spins in every block waste it); looking at the walls +6.8; plus 5 cm more room on the way **+7.3** (touching 6.6 s, alive 836 s, the whole time in 89 % of arenas). The full oracle on the same arenas: +10.1.

**Expected.** The fair teacher at 1024 arenas: +6 to +8, just below standing still. The pupil: above the −36 of the pupil in 50; above +8 is unlikely.

**Actual (the teacher).** As expected, just below standing still: **+6.97 ± 0.43** robust on 1024 arenas (alive 840 s, the whole time in 90 % of arenas, 57.9 meals, touching 7.0 s). Nominal: +9.06 (touching 5.0 s), above standing still. The full oracle: +9.65 robust. Not knowing where the chargers are costs about 2.7 points, and about 2.4 s more touching. Most of that is spent searching.

**Lessons.** With what the camera has seen, standing still can be beaten without noise. With noise it is close, but the fair teacher is not good enough yet. The remaining gap is touching (7 s robust against the full oracle's 4.6 s), not finding the charger: both oracles get the whole 900 s in about 90 % of arenas.

**Actual, the pupils** (DAgger, hidden 16, 12 rounds, pc2). Their champions (distil's best round: seed 1 round 10,
seed 2 round 9) on 1024 arenas, robust: seed 1 **−17.2** (lived 672 s, 36.2 meals, touching 28.4 s), seed 2
**−13.3** (lived 690 s, 47.2 meals, touching 24.8 s). Better than 50's pupil (−36), but far below the teacher (+6.97,
touching 7.0 s). As in 56, the pupil copies the eating but not the care near walls: the gap is almost all touching.
distil's own test jumps by tens from round to round, so its best round is chosen by noise.


## 53. Knobs of the world: the plate coming in from far off the wall (2026-12-12, done: docking lost on all four; at 0.8 m void, see 56)

**Question.** Does a world that starts easy and gets harder lead the reflex to docking without touching? At first the
plate is far off the wall (0.8 m), where lying on it needs no touching at all. Over 400 generations it comes in to the
usual 0.42 m.

**Why.** The user's suggestion: turn the world's knobs so that the brain is led gradually to what we want. In 34–51 the
brains find docking or no touching, but not both: docking by the wall costs touching. In 53 the plate starts where
docking costs nothing, so docking can be learnt first. It then has to be kept while the plate comes in. This differs
from 36's dock ramp (the plate's size and stillness) and from 51 (the price of touching).

**Setup.** `planner2d evolve --dock-out-ramp 400 --dock-out-from 0.8` (commit 25e828b): the plate's distance from its
tag goes linearly from 0.8 m to `--dock-out` (default 0.42) over 400 generations. The test is always at the final distance.
Otherwise exactly 51's at once run (its control): from 36's at once seed 1 at 2400, `--collision 1 --plate-clear 0.51`,
population 64, sigma 0.1, 1200 generations, seeds 1 and 2, pc1, 4 threads each, from 05:50 (about 3 hours).
`runs/exp53-dock-out-ramp-400-from-0.8-from-exp36-seed{1,2}`. Also a slower ramp, `--dock-out-ramp 800`, seeds 1 and 2, on the Mac, 6 threads each, from 06:20:
`runs/exp53-dock-out-ramp-800-from-0.8-from-exp36-seed{1,2}`.

**Expected.** In the first 100 generations, many dockings with little touching (evolution's best > +10). After the
ramp, some of that is kept. Scored on 1024 arenas: better than 51's at once by 2 or more, and above standing still (+8)
on at least one seed. If docking is lost as the plate comes in, the ramp is too fast or the step from 0.5 m to 0.42 m
is the hard part.

**Actual, the slow ramp seed 1 (Mac, 07:10).** Not met, and for a reason the plan missed. Champion (generation 360,
1024 arenas, robust) **+6.2 ± 0.2**, 0 meals, alive 431 s, touching 1 s: it gave up docking. Evolution's best stayed at
about +7.4 from the start, which is the score for not docking. The starting brain (36's at once) cannot dock with the
plate far out. 128 arenas, robust: at 0.42 m it scores −27.3 with 26.9 meals and 38 s of touching; at 0.8 m it scores
−25.5 with 0.3 meals and still 33 s of touching. It goes to the tag, not to the plate, so it misses the plate when the
plate is far out. Its touching comes from going to the tag on the wall, not from lying on the plate. A far plate does
not make docking easy for this brain. It takes docking away at once, and evolution then settles on standing still.

Seed 2 of the slow ramp: the same, champion (generation 330) **+4.8 ± 0.4**, 0 meals, alive 439 s.

The fast ramp (pc1, `--dock-out-ramp 400`), population means at 1200 (1024 arenas, robust): seed 1 **+0.7 ± 1.0**,
0.2 meals, touching 6.8 s; seed 2 **−3.5 ± 1.2**, 0.1 meals, touching 11.1 s. Both gave up docking, like the slow ramp.

**Lesson.** A curriculum must start where the brain can already do the easy version. Here that means a brain that docks
at 0.8 m, such as a pupil of a teacher at 0.8 m (both oracles work for any distance). Without that, the knob only
changes the problem.

## 54. The easy version first: a pupil with the plate far out, then the plate coming in (2026-12-12, running; at 0.8 m void, see 56)

**Question.** Can the reflex learn to dock without touching when the plate is far off the wall (0.8 m), and keep that
while the plate comes in to 0.42 m?

**Why.** 53's lesson: a curriculum must start where the brain can already do the easy version. 36's brain could not
dock with the plate at 0.8 m. The fair teacher of 52 can dock at any distance. With the plate at 0.8 m it scores
**+11.2 ± 0.8** (64 arenas, robust): alive 882 s, the whole time in 97 %, touching 3.5 s. At 0.42 m it scores +7.3.

**Setup.** 1) DAgger from `oracle-seen` as in 52, but with `--dock-out 0.8`, 12 rounds, seeds 1 and 2, Mac, 6 threads each, from 07:20:
`runs/exp54-pupil-of-seen-oracle-dock-out-0.8-seed{1,2}`. 2) Then evolve from its best round as in 53
(`--dock-out-ramp 800 --dock-out-from 0.8`, sigma 0.03, since in 50 sigma 0.1 lost the teacher's docking).

**Expected.** 1) The pupil at 0.8 m: above +8, with at least 20 meals. It should be better than 52's pupil at 0.42 m,
since far from the wall small errors cost no touching. 2) After the ramp, at 0.42 m: above 52's pupil and 50's evolved
(−2.7), and ideally above standing still (+8).

**Actual, the pupils (07:50).** Not met: copying is still poor even far from the wall. Seed 1's best round (10), 1024
arenas, robust: at 0.8 m **−10.2 ± 2.4**, 30.6 meals, alive 686 s (the whole time in 47 %), touching 21.6 s (the
teacher: 3.5 s). At 0.42 m: −42.5, 0 meals, touching 49.7 s. Seed 2's best round (9) scored −0.06 in distil's test.
Either way, the pupil touches about six times as much as its teacher.

**Then, evolution from the pupils** (sigma 0.03, population 64, 1200 generations, Mac, 4 threads each, from 07:55):
seed 1 with the plate coming in (`--dock-out-ramp 800`), seed 1 with the plate kept at 0.8 m (`--dock-out 0.8`: can
evolution fix the easy version?), seed 2 with the plate coming in. Runs `runs/exp54-evolved-*`. Early on, evolution's
best reaches +12 at 0.8 m.

**Actual, the plate kept at 0.8 m (seed 1, 09:10).** Evolution improves the pupil but does not master the easy version.
Champion (generation 200), 1024 arenas, robust, at 0.8 m: **+0.2 ± 1.8**, 50.9 meals, alive 662 s (the whole time in
41 %), touching 10.8 s (the pupil: −10.2 and 21.6 s; the teacher: +11.2 and 3.5 s). At 0.42 m it gives up docking:
−32.9. The population mean at 1200: −4.2 at 0.8 m, touching 15.7 s. Evolution's own scores of +12 come from 8 arenas a
generation and are noise. Where it touches (`where_touch`, its own world): 40 s an episode within 1 m of a tag, 1 s
elsewhere; the pupil 46 s and 1 s. Even with the plate 0.8 m out, the reflex goes up to the tag on the wall rather than
stopping on the plate. The touching is in the approach, not in the search.

**Actual, the ramp runs** (they started before the fix in 56, so their 0.8 m phase saw the plate in the wrong place).
Scored at 0.42 m on 1024 arenas, robust: seed 1's champion −32.6 (26.6 meals, touching 41.8 s), population mean
−28.2; seed 2's champion −20.4 (19.2 meals, touching 29.2 s), population mean −11.2 (32.1 meals, touching 21.2 s).
All below standing still (+8.0): docking is kept, but at the price of touching.


## 55. Why the pupil copies poorly: a bigger brain, more examples (2026-12-12, done: none helps; rerun after the fix in 56)

**Question.** Is the pupil's poor copy (52, 54: it touches about six times as much as its teacher) for want of room in
its 16 hidden units, or for want of examples?

**Why.** In 50, 52 and 54 the pupil gets only about 30 % of the teacher's decisions within 0.1, and its error on its
own training data stays at about 0.4, higher than on the held-out episodes. That looks like underfitting: either the
network is too small, or the reflex's inputs (sensors and a short memory) do not carry what the teacher decides on. If
a bigger pupil or more data copies much better, the way forward is distillation. If neither helps, the inputs are the
limit, and the pupil needs a memory of where it has been, like the teacher's.

**Setup.** As 54's pupil (`oracle-seen`, plate at 0.8 m, 12 rounds, seed 1), pc1, 2 threads each, from 08:40:
1. `--hidden 64`, 64 episodes a round;
2. `--hidden 16`, 256 episodes a round;
3. `--hidden 64`, 256 episodes a round.
4. `--hidden 16`, 64 episodes, `--window 200` (back-propagation through 200 s instead of 50: the teacher plans far
   ahead, and the reflex's memory may need longer stretches to learn from), 4 threads, from 08:55.
`runs/exp55-pupil-0.8-hidden-{64,16,64}-episodes-{64,256,256}-seed1`. Compare with 54's seed 1 (hidden 16, 64
episodes): −10.2 at 0.8 m on 1024 arenas, touching 21.6 s.

**Expected.** If capacity is the limit, hidden 64 trains to an error under 0.3 and scores above −10 at 0.8 m. If data
is the limit, 256 episodes helps more than hidden 64. If neither run beats 54 by 5 points, the inputs are the limit.

**Actual, hidden 64 with 64 episodes (08:50).** No better: best round (10), 1024 arenas at 0.8 m, robust, **−13.1 ± 2.3**,
46.6 meals, alive 709 s (the whole time in 55 %), touching 24.9 s (54's hidden 16: −10.2, touching 21.6 s). The
training error stays at 0.32–0.35, so a bigger network alone does not copy better.

**Actual, first two (fixed code).** At 0.8 m on 1024 arenas, robust: hidden 64 with 64 episodes **−14.6** (lived 722 s,
54.2 meals, touching 26.7 s); hidden 16 with window 200 **−16.6** (lived 709 s, 60.4 meals, touching 28.4 s). The
plain pupil (56, hidden 16, window 50) got −8.5. So neither a bigger brain nor a longer memory copies the teacher
better: capacity and memory are not what is missing.

**What the teacher knows that the pupil does not** (`where_touch`, f2c104d, now splits touching by posts and walls
and takes `--world` for a teacher; the few test arenas). The fair teacher still knows the exact map of the walls and
the barrier's posts; it does not know only the plates it has not seen. The pupil knows its own pose (perfect
odometry), but learns about posts only by its one sonar. In 52's world: the teacher touches 8 s an episode (posts 2,
walls 6) and lives 867 s; 52's pupil touches 15 s (posts 6, walls 9) and lives 642 s; 56's pupil at 0.8 m touches 8 s
(posts 5, walls 3) and lives 667 s. The pupil loses about equally on touching and on dying early, and touches posts
three times as much as the teacher: the posts are what its sensors hardly show.


The other two: hidden 16 with 256 episodes **−20.1** (lived 647 s, 41.4 meals, touching 30.9 s); hidden 64 with 256
episodes **−13.5** (lived 729 s, 50.6 meals, touching 25.7 s).

**Verdict: not met.** None of the four is better than the plain pupil (−8.5); all touch 26–31 s. More capacity, more
examples and a longer memory do not make a better copy.

**Lessons.** The pupil is not short of neurons, examples or memory; what it lacks is information. The teacher sees the
map of the posts; the pupil, one sonar. Copying a teacher that knows more than the pupil teaches it moves it cannot
make for the right reasons. Next (58): the same pupil in a world without posts, where it knows nearly as much as the
teacher.


## 56. 53 and 54 again, with the plate where the reflex thinks it is (2026-12-12, running)

**A bug in 53–55.** The reflex remembers a tag's food (the dock's plate) at `APPROACH` = 0.42 m out from the tag, a
constant. With `--dock-out 0.8` it still remembered the plate at 0.42 m, so its memory and its way (the path inputs)
led it 0.38 m short, towards the wall. This explains 53's "goes to the tag, not to the plate" and 54's touching by the
tag. Fixed in a765d2b: forage2d gives the agent `dock_out`, and the reflex (both the compiled one and the torch one)
remembers the plate there. At 0.42 m nothing changes (36's brain on 128 arenas: −27.327 before and after). At 0.8 m,
36's brain now docks 9.1 times an episode (before: 0.3), scoring −20.5 (before: −25.5). 53's and 54's runs at 0.8 m
and 55's first pupils are void. 55 restarted with the fix at 09:00.

**Question.** As 53 and 54: with the plate where the reflex thinks it is, can it learn to dock far from the wall and
keep that while the plate comes in?

**Setup.** 1) The pupils of 54 again: DAgger from `oracle-seen` at 0.8 m, hidden 16, 12 rounds, seeds 1 and 2, Mac, 4
threads each, from 09:05: `runs/exp56-pupil-0.8-fixed-sensing-seed{1,2}`. 2) Evolution from the better pupil:
`--dock-out-ramp 800 --dock-out-from 0.8`, sigma 0.03, and the plate kept at 0.8 m, as in 54. 3) 53 again on pc1 or
pc2 when cores free up (from 36's brain, `--dock-out-ramp 400` and 800).

**Expected.** The pupil at 0.8 m: above +3, with touching under 10 s (54's: −10.2, 21.6 s). From 36's brain with the
ramp: docking kept (over 10 meals) at 0.42 m, scoring above 51's at once.

**Actual, the pupils: better than 54's, but they still touch.** Scored on 1024 arenas, robust. Seed 1: at 0.8 m
**−8.5** (lived 702 s, the whole time in 49 %, 54.3 meals, touching 20.2 s); at 0.42 m −45.2 (4.1 meals, touching
52.9 s). Seed 2: at 0.8 m −12.3 (lived 724 s, 43.9 meals, touching 24.4 s); at 0.42 m −56.3. Expected above +3 with
touching under 10 s: not met. With sensing fixed, the pupils eat five times more than 54's and live longer, but touch
as much, so the bug is not the whole reason for the touching. distil's own test jumps from round to round (seed 2:
+1.0, −35.2, −5.4, −16.0 in rounds 7–10), so its "best round" is chosen by noise.

**Evolution** from seed 1's pupil (Mac, 09:20, sigma 0.03, 1200 generations, 4 threads each):
`exp56-evolved-ramp-800-from-0.8-seed{1,2}` and `exp56-evolved-dock-out-0.8-fixed-seed1`.


**Actual, the plate kept at 0.8 m (Mac, done 10:46).** Better than the pupil, below standing still. Trained and scored at
the same price (collision 1). 1024 arenas at 0.8 m, robust: champion (test-best) **+0.34 ± 1.8**, population mean at
1200 **+1.19 ± 1.7** (lived 648 s, 39.8 meals, touching 9.6 s); the pupil it started from −8.5 (touching 20 s).
Evolution halves the touching and keeps the docking, but at price 1 that is still about 7 points below standing still
(+8.0). At price 0.1 the same brain would score about +9.8.

## 57. Evolution from the fair teacher's pupil, with less noisy selection (2026-12-12, stopped: the old score, see 62)

**Question.** 52's pupil eats like its teacher but touches 25 s (the teacher 7 s). Can evolution at sigma 0.03 cut
the touching while keeping the docking? And does scoring each brain on 32 arenas instead of 8 help?

**Why.** In 50 evolution from a pupil kept the docking at sigma 0.03 (−2.7, touching 13.3 s), but the start was worse
(−36). This pupil starts at −13.3. With 8 arenas a generation's best is mostly luck (the champions' tests swing by
tens), so selection may chase noise; 32 arenas cut the noise by half.

**Setup.** pc2, from `runs/exp52-pupil-of-seen-oracle-seed2/champion.npz`, the usual mixed world at 0.42 m,
collision 1, population 64, sigma 0.03, 1200 generations, 8 threads each. `--episodes 8` and `--episodes 32`, seeds 1
and 2: `exp57-evolved-from-fair-pupil-episodes-{8,32}-seed{1,2}`.

**Expected.** With 8 arenas: about 50's result, −3 to 0, docking kept (over 30 meals). With 32 arenas: better, above
+3 on 1024 arenas, touching under 10 s. If 32 is not better than 8, noise is not what holds evolution back.

At 10:02 Windows Update updated WSL on pc2 and killed every run there (57 at generations 58 to 174, 34's seed 2 at
about 700). They were resumed from their `es.pkl` at 10:10, now through pc2's `spider-evolve` task (`args.txt`),
since after the update a run started over ssh with `setsid nohup` dies with the session. The episodes-32 runs got 16
threads instead of 8.

## 58. Does the pupil copy the teacher where there are no posts? (2026-12-12, done: no; the posts are not the gap)

**Question.** Without the barrier's posts, does a DAgger pupil come close to its teacher?

**Why.** In 52, 55 and 56 the pupil touches three times as long as the teacher and three times as much of it on the
posts. The fair teacher knows the map of the posts; the pupil only feels them with one sonar. If the posts make the
gap, the pupil should come close to the teacher without them; if it does not, the problem is in DAgger itself.

**Setup.** pc1 (09:50), `distil --teacher oracle-seen`, the mixed world at 0.42 m with `--plate-clear 10` (every post
taken away), hidden 16, 12 rounds, 64 episodes, seeds 1 and 2: `runs/exp58-pupil-no-posts-seed{1,2}`. The teacher
there on 128 arenas: **+10.25** (lived 896 s, 60.6 meals, touching 4.7 s); standing still +7.9.

**Expected.** If the posts are the gap: the pupil above +5 on 1024 arenas, touching under 10 s. If it is DAgger: as
in 52, below 0 and touching over 20 s.


**Actual (11:00).** Not met in the sense the plan feared: the posts are not the gap. The pupils' best rounds on 1024
arenas, robust, no posts: seed 1 **−8.7** (touching 21.5 s), seed 2 **−12.6** (touching 25.8 s); the teacher there
+10.25 (touching 4.7 s). `where_touch` on 256 arenas splits the touching: with no posts it is all at the walls, about
24 s of it by a tag, where the teacher touches 4 s.

What the pupil does there differently (diagnostic scripts, not in the repository):
- By the plate the teacher's commands are below the stillness threshold 87–91 % of the time, the pupil's 41–47 %;
  zeroing the pupil's small commands makes it worse, so this is not the cause by itself.
- In the second before a touch the teacher commands a strong sidestep (|side| over 0.3) 92 % of the time; the pupil
  8 %. Overall the pupil's side command is almost always about 0: it has not learned when to step aside.
- A small network predicting "the teacher steps aside" from the pupil's inputs and hidden state gets AUC 0.78 (it
  finds 47 % of the sidesteps before touches). Given the exact geometry by the plate (the plate's offset in the
  robot's frame, the distance to the wall), AUC 0.84 and 81 %. The information is mostly there, but not in a form the
  pupil can use: it gets the plate only as a bearing and distance/4, and the wall only through the coarse grid.
- The world's drift (about 1 cm/s even at rest) was tried in proportion to the effort: the pupil went from −16.3 to
  −14.3, so drift is not the gap either (reverted).

**Lessons.** Capacity (55), examples (55), posts (58) and drift are ruled out. The pupil lacks a fine sense of where
the plate is relative to its body, at the centimetres docking needs. 59 gives it one.

## 59. Near-plate senses: does the pupil step aside when it knows where the plate is? (2026-12-12, running)

**Question.** With five more inputs that give the plate's position at the centimetres docking needs, does the DAgger
pupil copy the teacher's care by the wall, and beat standing still?

**Why.** 58: the pupil touches by the plate because it does not step aside where the teacher does, and the
geometry it needs is in its inputs only coarsely (the plate as a bearing and distance/4; the wall through a 4-way
danger grid). Exact geometry made the teacher's sidesteps much easier to predict (AUC 0.78 to 0.84, recall before a
touch 47 % to 81 %).

**Setup.** `--near-plate` for `distil` and `planner2d evolve` (commit 8984f23): `NEAR_INPUTS` 5 more inputs after
the path inputs, from the remembered nearest plate, zero when it remembers none: the plate's offset ahead and to the
side in the robot's frame (/0.5 m, clipped to ±1); the distance out from the tag's wall, clipped 0..1 m; the offset
along that wall (/0.5 m, ±1); 1 within 1 m. Old brains load unchanged (exp36: −27.327 on 128 arenas before and after).
DAgger from `oracle-seen`, hidden 16, 12 rounds, 64 episodes, holdout 16, seeds 1 and 2: the usual world at 0.42 m
(`--plate-clear 0.51`) on pc2, `runs/exp59-pupil-near-plate-seed{1,2}`; with no posts (`--plate-clear 10`) on pc1,
`runs/exp59-pupil-near-plate-no-posts-seed{1,2}`.

**Expected.** If the missing geometry is the gap: touching under 12 s and the pupil above +5 on 1024 arenas (no
posts: above +8), against 52's −13/−17 and 58's −8.7/−12.6; the side command before touches strong in most cases.
If not, near the same as 52 and 58, and the gap is in how DAgger learns (for example, the rare sidesteps drowned by
the common straight walking), not in the inputs.

**Actual, no posts (pc1, 10:18).** Not met: the near senses do not help. distil's own test (best round) +5.1 and +3.6,
but on 1024 arenas, robust, no posts: seed 1 **−11.4 ± 2.7** (lived 753 s, 46.5 meals, touching 23.9 s), seed 2
**−9.7 ± 2.6** (lived 756 s, 45.3 meals, touching 22.3 s). The same as 58 without them (−8.7, −12.6). The fit held
out is no better either: 58–66 % of decisions within 0.1 of the teacher's.

The standard world's pair on pc2 was started over ssh at 10:07 and died with the session (see 57); it was restarted at
10:20 through the PC's task, killed again at 10:21 because a second copy of it (and of every pc2 run) started by
mistake for a minute, and started cleanly at 10:25 through the new `spider-evolve-2` task (`args2.txt`, commit
f8a7bb8). The duplicate evolutions wrote one generation twice into some `fitness.csv`; nothing else was affected.

**Lessons (so far).** Giving the pupil the geometry is not enough: what the probe in 58 found predictable from exact
geometry is not what DAgger's fit learns. Either the steps aside are too rare in the data to matter in the loss, or
the pupil cannot tell when to take them from one decision's inputs. 60 tests the first.

## 60. Weighing the decisions by the plate more (2026-12-12, running; no help with the near senses)

**Question.** If the decisions within 1 m of the plate weigh ten times as much in DAgger's fit, does the pupil learn to
step aside there and stop touching?

**Why.** 58 and 59: the pupil eats like the teacher but touches five times as long, all of it by the plate; extra
inputs did not help. By the plate is a small part of an episode (most decisions are walking and searching), so the
mean square error hardly feels the rare sidesteps there.

**Setup.** `distil --plate-weight 10` (commit c59f4c9): a decision weighs 10 when the pupil remembers a plate under
1 m away (inputs 8 and 9). The no-posts world (`--plate-clear 10`), otherwise as 58: with the near senses on pc1
(`runs/exp60-pupil-plate-weight-10-near-plate-no-posts-seed{1,2}`), without them on pc2
(`runs/exp60-pupil-plate-weight-10-no-posts-seed{1,2}`).

**Expected.** If rarity is the gap: touching under 12 s, above +5 on 1024 arenas (teacher +10.25, standing still +7.9).
If not, about 58 and 59: below 0 and touching over 20 s; then look at the pupil's decisions one by one by the plate.

**Actual, with the near senses (pc1, 10:31).** Not met. 1024 arenas, robust, no posts: seed 1 **−7.8 ± 2.5** (lived 768
s, 48.8 meals, touching 20.6 s), seed 2 **−11.3 ± 2.1** (touching 23.7 s). The same as 58 and 59.

**Why: the weight weighed nearly everything** (`/tmp/chan.py`, the pupil seed 1 on 32 arenas). 77–83 % of decisions
are within 1 m of the plate: the robot spends most of its life on it, charging. So the weight hardly changed the fit.

**What the fit gets wrong.** The teacher's commands (turn, forward, side) are bang-bang: about 0 or ±1. Where the
pupil drives, the teacher wants a big command (|y| > 0.3) 28 % of the time for turning, 10 % for forward, 21 % for
side; the pupil's mean |output| there is a third of the teacher's, correlations 0.2–0.5. Where the teacher wants full
left or right turning, the pupil gives +0.07 and −0.06: it cannot tell them apart and averages. A separate classifier
(two layers of 128) on the pupil's inputs and hidden state, held-out episodes, predicting the sign of the teacher's big
commands: turn **55 %** (base 52 %, so unpredictable), forward 79 % (base 65 %), side 89 % (base 52 %). So the side is
in the pupil's information but the 16-unit pupil fits it weakly; which way the teacher turns is not in it at all
(the teacher picks it from its own plans: which wall stretches are unlooked, which way is shorter to its target).
Making the pupil's commands sharper (its output weights ×2, ×3; 256 arenas) makes it worse: −13.6, −16.1, −15.8.

**Lessons.** Copying stalls not on the pupil's senses but on the teacher: it acts on plans the pupil cannot see, so
its commands are not a function of the pupil's information, and the mean-square fit averages opposite choices into
standing still near walls. A teacher worth copying must decide from what the pupil knows, or the pupil must be fitted
to the reward directly (evolution, 61; or reinforcement learning) rather than to commands.

## 61. Evolution from the pupil with the near senses, no posts (2026-12-12, done: not above standing still by its own score)

**Question.** In the world where the fair teacher beats standing still (no posts: +10.25 against +7.9), does evolution
from the pupil reach standing still?

**Why.** 60: DAgger cannot copy the teacher's plans; evolution fits the reward itself and starts from a pupil that
already eats (48.8 meals). In 50 the same from a weaker pupil got to −2.7 in the standard world.

**Setup.** pc1 (10:35), `planner2d evolve --near-plate --plate-clear 10 --collision 1`, from 60's pupil seed 1 (with
the near senses), population 64, sigma 0.03, 8 episodes, 1200 generations, seeds 1 and 2:
`runs/exp61-evolved-from-near-plate-pupil-no-posts-seed{1,2}`.

**Expected.** Above standing still (+7.9) on 1024 arenas with over 30 meals and touching under 8 s; at least above
the pupil (−7.8) by more than twice the error. If evolution gives up docking as in 49–51, the price of touching in the
score, not the brain, is what blocks.

**Actual.** 1024 arenas, robust, by its own score (touching 1 a second, no blows), standing still +7.9:

| brain | own score | new score (0.01, a blow a minute) | lived | meals | touching |
|---|---|---|---|---|---|
| start: 60's pupil s1 | −7.8 | +12.61 ± 0.14 | 779 s | 50.5 | 27.4 s |
| seed 1 champion | +7.27 ± 1.27 | +12.62 ± 0.10 | 762 s | 66.6 | 5.4 s |
| seed 1 mean | +6.98 ± 1.18 | +12.73 ± 0.10 | 769 s | 65.2 | 5.8 s |
| seed 2 champion | +4.88 ± 1.64 | +12.63 ± 0.10 | 763 s | 63.2 | 7.9 s |
| seed 2 mean | +5.43 ± 1.47 | +12.55 ± 0.10 | 758 s | 59.0 | 7.2 s |

Evolution did what its score asked: touching from 27 s to 5–8 s, at the cost of a little life; by its own score from
−7.8 to about +7 (+15 above the start), yet not above standing still (+7.9), as expected not. By the new score the
start and the end are the same: the gain was all in the price of touching.

Films (`planner2d film`, its own world, no posts):

![61 seed 1, arena 2000003: docks but dies at 633 s](https://raw.githubusercontent.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/master/films/exp61-seed1-arena-2000003.gif)

Arena 2000003: it finds and docks on both plates, but its battery falls while on them, and it dies at 633 s.

![61 seed 1, arena 2000002: on the plate from the start, the battery stuck at half](https://raw.githubusercontent.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/master/films/exp61-seed1-arena-2000002.gif)

Arena 2000002 (no barrier here): it stands on the plate the whole 900 s, yet its battery stays at about half.

**Why the battery stays at half: brains don't keep still on a plate.** A plate charges only while every command is
under `rest` 0.1. On 64 arenas the share of the time on a plate that a brain is still enough: 52's pupil 49 %, 60's
pupil 52 %, 61's seed 1 35 %, 36's forager 36 %; their median command on a plate is 0.10–0.15, right at the limit.
So they charge in bursts, enough to hover near half (charge 120 s from empty against a 600 s life), and die when
anything costs more. Evolution here even lowered it (52 % → 35 %): nothing in the score rewards a full battery
beyond living. A real robot on a charging plate would also lose contact when it fidgets, so the rule is fair; the
question is how the brain can learn to stand. Ideas: a sense of "charging now" (the real dock has one: the current),
or a softer charge (rate falling with the command) that gives a gradient toward stillness.

## 62. A price for blows, not for touching (2026-12-12, running)

**Restarted 2026-12-12 ~12:30: the first blow detector was wrong.** It took a blow for a touch after 1 s untouched,
blind to speed. Scripted cases (`/tmp/scen.py`) showed it counting a slow approach, drift into the 6 cm margin and
sliding at the margin's edge, and missing a second ram after a 0.5 s back-off. On real brains half its blows were
under 0.03 m/s (drift is 0.01), 58–72 % never a real contact (only the margin), and 50–67 % within 0.2 m of a plate:
it punished gentle docking. All the runs below that trained by it are void (moved to `runs/old-detector/`).

The new one (commit b7961e0): a blow is the robot being stopped by a wall or a post (its position clipped) having not
been stopped the step before; it weighs as its energy, (speed into the obstacle / full speed forward 0.235)², so `--hit`
is the price of a ram at full speed: half speed is a quarter, drift under 0.002, no threshold. The margin is never a
blow. All 22 scripted cases pass (re-ram after a back-off, a corner, a post, glancing contact, pressing, sliding,
turning at a wall). On real brains (256 arenas) contacts below 0.05 m/s have median speed 0.02, blows above it median
0.08–0.15; 2–40 % of those near a plate. A threshold (each blow ≥ 0.05 m/s a minute) was the other choice: a quarter
of the contacts are at 0.03–0.07 m/s, so it would hinge on where the line is drawn; the user chose the energy.
The starts by the new score (1024 arenas, the dock world, touching 0.01, a full-speed blow a minute): 52's pupil
+10.77 ± 0.12 (lived 672 s, 0.6 blows an episode, weighing 0.15, touching 28 s), 36's forager +9.77 ± 0.11; standing
still +7.98. So the start already beats standing still by this score; the question becomes how far evolution takes it.
The best brains of the re-judging (Lessons 22) from worlds without the dock score +0.3 to +5.3 here (they cannot dock).
Films of the start (`python -m spider.planner2d film BRAIN ARENA GIF --collision 0.01 --hit 1`, commit fdefa24;
yellow: the plates, orange: dockings, crosses: blows where the rim met the obstacle, bigger for harder):

![52's pupil, arena 2000005: docks on one plate and stays (+14.25)](https://raw.githubusercontent.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/master/films/exp62-start-pupil-arena-2000005.gif)

Arena 2000005 (+14.25): it finds a plate early and lives the whole 900 s on it; 112 dockings, i.e. it slides off
and on again (still 72 % of the time on the plate).

![52's pupil, arena 2000003: on the plate but never still, dies (+5.51)](https://raw.githubusercontent.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/master/films/exp62-start-pupil-arena-2000003.gif)

Arena 2000003 (+5.51, below standing still): on a plate 75 % of its life, but still only 7 % of that, so it hardly
charges (the battery falls on the plate) and dies at 478 s; touching the wall behind the plate 59 % of that time.
The plates by a wall seem to make it fidget: whatever it does about touching keeps it from standing.

![52's pupil, arena 2000002: the plate behind the barrier, never found (+6.57)](https://raw.githubusercontent.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/master/films/exp62-start-pupil-arena-2000002.gif)

Arena 2000002 (+6.57): the only plate is behind the barrier; it turns on the spot far from it and starves at 400 s
without a docking. No search around obstacles.

The same in 3D, on six legs in MuJoCo (gait omni5; `python -m spider.forage BRAIN gaits/omni5.npz ARENA OUT.mp4
--speed 20 --size 720 480 --distance 4.9 --elevation -70`, then a GIF by ffmpeg's palettegen; commit fecda21; yellow:
the plates, grey: plates taken away, orange: dockings, the trail blue to red as the battery empties, the bar along the
bottom the battery). MuJoCo's touching is real contact, the flat world's the 6 cm margin, so the two differ. The flat
world's numbers here are its nominal episode (`spider.forage` prints both); the 2D films above are the robust one.

![52's pupil in 3D, arena 2000005: docks on the plate and stays](https://raw.githubusercontent.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/master/films/exp62-start-pupil-arena-2000005-3d.gif)

Arena 2000005 in 3D: the same as in 2D. It walks straight to the plate by the barrier, docks and stays there for the
whole 900 s with the battery full; 12 dockings (14 in the flat nominal episode, 112 in the robust one), so on six
legs it slides off the plate less, and never touches anything.

![52's pupil in 3D, arena 2000003: no fidgeting, follows the roaming plate, just survives](https://raw.githubusercontent.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/master/films/exp62-start-pupil-arena-2000003-3d.gif)

Arena 2000003 in 3D: not the 2D failure. It does not fidget at the wall: it docks on the bottom-right plate, then on
the top one, 20 dockings, 0 s touching, and lives the whole 900 s (flat: dies at 396 s nominal, 478 s robust).
When the plate moves to the right wall (about 650 s) it reaches it but zigzags beside it without docking, wanders off
with the battery running down (the trail red) and gets back to the top plate, back again, only just in time, at a
quarter of the battery. So in this arena the fidgeting by the wall is the disc's, not the brain's on legs; the weak
spot left is finding a plate that has moved.

So the start's two failures are visible in films and not in the numbers: no stillness on a plate near a wall, and no
search for a plate it cannot see. Watch whether evolution fixes either.

Relaunched with the same names: on the Mac `exp62-blow-a-minute-touch-0.01-seed{1,3,4}` (seed 2 on pc2) instead of the
blows-only 10 s ones (a ram at full speed for 10 s would be nearly free now; touching 0 with a blow a minute is on
pc2), and pc2's 11 variations as below.

**Question.** If only a blow costs (a touch after at least 1 s untouched, 10 s of life: `--hit 0.1667`) and the time
at a wall is free, does evolution find a forager that beats standing still, judged by the same score? Does the time
at the wall stay low by itself, since touching slows the robot?

**Why.** The price of a second touching (a minute of life) was never chosen (Lessons 22), and up to 70 % of the
"touching" is only being within the 6 cm margin. What harms the real robot is damage; we have no sensor for it, and a
blow is a first approximation. A touch should cost by itself in the world (slower, worse senses), not by a rule. A
blow is clear in the simulation: 0.2–3.8 an episode in four brains, a touch lasting 3–4 s median, touches of one step
under 1 %, and gaps under 1 s 3–24 % (`/tmp/hits.py`). The score is also far less noisy: 56's champion is +9.9 ± 0.23
by it against +2.2 ± 2.0 at price 1 (256 arenas).

**Setup.** Commit 7cfd36b: `forage2d.run(hit=)`, `HIT_GAP` 1 s; `planner2d evolve/score --hit`; score now judges at
the run's own price and blow price unless told. 52's pupil (seed 1) evolved in the usual mixed world with the dock
(`--agent reflex --hidden 16 --mixed --gap 1 --frontier --path --life 600 --pad 0.15 --rest 0.1 --charge 120
--plate-clear 0.51`, population 64, 8 episodes, sigma 0.03, 1200 generations, the Mac):
- `exp62-blows-only-seed{1,2}`: `--collision 0 --hit 0.1667`;
- `exp62-blows-and-0.1-seed1`: `--collision 0.1 --hit 0.1667`, a small price on the time as well (stopped at
  generation 134 for the next one);
- `exp62-blow-a-minute-touch-0.01-seed{1,2}`: `--collision 0.01 --hit 1`, the user's choice: a blow costs much (a
  minute of life), the time at a wall very little, so care gives a small edge and surviving the main one. Seed 2 on
  pc2.

Variations on pc2 (from 11:45; 34's and 57's runs stopped for them, since they trained by the old score), all with a
blow a minute (`--hit 1`), two seeds each:
- the price of touching 0 and 0.1 (`exp62-blow-a-minute-touch-{0,0.1}-seed*`): does the time at a wall need a price?
- less noisy selection at 0.01: 32 episodes a brain (`...-0.01-episodes-32-seed*`) or a population of 256
  (`...-0.01-population-256-seed*`);
- another start at 0.01: 36's evolved forager (`exp36-at-once-s1-mean-gen2400`, `...-0.01-from-exp36-seed*`).

**Expected.**
- Blows only, on 1024 arenas robust, by its own score: above standing still (+8.0) by more than twice the error, both
  seeds; blows at most 1 an episode.
- Time touching: watched, not a criterion. A touch is not harmful in itself, only a little costly (slower, worse
  senses), and such a cost is selected against slowly, as a too long tail over many generations. In this world only a
  true collision costs (it stops the robot); the 6 cm margin, most of the "touching", costs nothing, so the time there
  can drift freely: if it grows, that says the world lacks the cost, not that the brain failed. 8 episodes a brain
  also hide a small cost.
- A blow a minute, touching 0.01: above standing still by its own score, under 0.5 blows an episode.

**Actual (the Mac's runs, partial).** `exp62-blow-a-minute-touch-0.01-seed{1,3,4}` (relaunched with the
energy-weighted blow detector, old code and old drift) finished 1200 generations at 13:06. Scored with the new code
(commit d8a955a, the new drift: none when standing, so the world differs from training), 1024 arenas, robust:
seed 1 **+13.39 ± 0.10**, seed 3 **+13.39 ± 0.10**, seed 4 **+13.51 ± 0.09**; standing still +7.98. They live
833–842 s of 900 (the whole time in 84–87 % of episodes), 60–70 meals, touch 35–37 s, and strike **0.7–0.9 blows an
episode** (weighing 0.13–0.16). So the first criterion holds by far, the second does not: blows are about 1.5 times
the 0.5 hoped for, though they cost little each (they are weighed by energy, so most are slow). pc2's variations are
still running.

Rescored at commit 5d870f5 (the drift measured on the robot, field 73°), 1024 arenas, robust: seed 1
**+13.58 ± 0.09**, seed 3 **+13.73 ± 0.08**, seed 4 **+13.76 ± 0.08** (0.6–0.8 blows, touch 35–40 s). The less noisy
variations (`...-0.01-episodes-32-seed*`, `...-0.01-population-256-seed*`) were stopped at generations 285–293 at
14:30, their slot (pc2's second task) given to 64's runs with touching free; their champions are kept for scoring.

pc2's runs that finished (5d870f5 world, 1024 arenas, robust, each by its own price): touching 0.01 seed 2
**+13.64 ± 0.08** (1.0 blows, touch 42 s), as the Mac's three; touching free seeds 1, 2 **+14.05 ± 0.08, +14.07 ± 0.08**
(touch 49 and 47 s, 0.7 and 0.9 blows): priced at 0.01 for the touching they would score about +13.56 and +13.59, the
same as the runs trained at 0.01. So a price of 0.01 a second cuts the time at a wall by about 10 s of 900 and nothing
else: blows are the same 0.7–1.0 an episode either way.
Touching 0.1, seeds 1, 2 (1200 generations): **+11.28 ± 0.23, +11.36 ± 0.18** by their own price (touch 18 and 17 s,
0.4 blows, 64–72 meals): a high price halves the time at a wall and the blows, but the robot also eats less and
lives less (790 s), so it pays far more in caution than it saves. The start from 36 (seeds 1, 2, 1200 generations): **+12.46 ± 0.11, +12.18 ± 0.11** (47 meals, live 770 s): about 1.2
below the runs from 52's pupil, so 36's forager is the worse start.

## 63. Evolution from the pupil with the near senses, by the new score (2026-12-12, done)

**Question.** Does a brain with the near-plate senses (60's pupil) evolve further than 52's pupil without them (62),
both by the same new score in the same world with the posts?

**Why.** The films of 62's start show its two failures: on a plate by a wall it fidgets (still 7 % of the time there,
the battery falls) and dies; a plate behind the barrier it never finds. The near senses tell the brain how close the
plate is, which is what it needs to stop on it. 60's pupil, judged at price 1 a failure (−7.8), by the new score
is as good as 52's (+10.89 ± 0.17 with the posts, +12.61 ± 0.14 without, against +10.77 ± 0.12; 512 arenas).

**Setup.** pc1, commit b7961e0 or later, `planner2d evolve --agent reflex --hidden 16 --mixed --gap 1 --frontier
--path --near-plate --life 600 --pad 0.15 --rest 0.1 --charge 120 --plate-clear 0.51 --collision 0.01 --hit 1`, from
60's pupil seed 1 (`inits/exp60-near-plate-s1.npz`), population 64, sigma 0.03, 8 episodes, 1200 generations, 4
threads, seeds 1 and 2: `runs/exp63-near-senses-new-score-seed{1,2}`.

**Expected.** Above its start by more than twice the error on 1024 arenas, and above 62's main runs
(`exp62-blow-a-minute-touch-0.01-seed*`) if the senses matter; in the films of arena 2000003 still on the plate most
of the time there.

**Actual.** Both ran their 1200 generations (best test 13.14 and 12.05 by the 16 seeds). Scored afterwards in the
world of commit 5d870f5 (measured drift, field 73°; the old world's numbers are not comparable), 1024 arenas, robust:
the start (60's pupil) **+12.44 ± 0.11**; seed 1 **+13.75 ± 0.08**, seed 2 **+13.32 ± 0.10** (live 860 and 835 s of
900, touch 35 and 37 s, about one blow). Both above the start by more than twice the error, as expected. But 62's
main runs, scored the same way, are as good: seeds 1, 3, 4 **+13.58 ± 0.09, +13.73 ± 0.08, +13.76 ± 0.08**. So the
near senses end no higher: by this score the brain without them learns
to stop on the plate as well. Films not made (the world moved on to the sleep, 64).

**Lesson.** The near senses did not pay by this score: without them, 1200 generations reach the same. Keep the near
senses (they cost nothing and the sleep's place at centimetres will need them), but do not count on them for the
score.

## 64. Sleep to charge: anywhere first, then the place narrowed by a knob (2026-12-12, done: sleep learnt, the knob not needed)

**Question.** Does a brain learn to sleep when its battery is low and wake when it is charged, if it can sleep
anywhere? Then, narrowing where a sleep charges (a knob of the world) down to the plate, does it learn to go there
first, better than one asked for the plate at once? This also tests whether the knobs work at all (risk 2 of the
curriculum: experiment 56's ramps mixed).

**Why.** How the real robot will charge is unknown: on a wire, a human plugging it in, or a dock with contacts
([#29](https://github.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/issues/29)). Every one of them needs the robot to
stop and wait while it charges. So charging is now a sleep: a fourth output asks to sleep (above 0) or wake; asleep
it sits (no walking, no drift), getting up takes 2 s; it senses whether it is asleep and whether it is charging. The
world's knobs: where a sleep charges (`--pad`, m from a plate; `inf` anywhere; `--pad-ramp` narrows it gradually),
after how long (`--delay`, 2 s), how fast (`--charge`) and how surely (`--reliability`). The place is marked by its tag
as before, and the near-plate senses give it at centimetres. Only the time awake scores (a robot asleep forever: 0),
so sleep is a cost paid to stay awake; blows and touching are priced as in 62.

**Setup.** Commit 3b39517 (the sleep, ea8562e, and the drift fixes; first launched at d8a955a at 13:08 and relaunched at 13:25 for the drift, and at 13:40 at commit 45262fe for the heat), the Mac, `planner2d evolve --agent reflex --hidden 16 --mixed --gap 1 --frontier --path
--near-plate --sleep --life 600 --charge 120 --plate-clear 0.51 --collision 0.01 --hit 1`, from 60's pupil seed 1
(grown with the sleep: zero weights, so it never sleeps at first), population 64, sigma 0.03, 8 episodes, 2 threads,
seeds 1 and 2:

- `exp64-sleep-anywhere-seed{1,2}`: `--pad inf`, 600 generations;
- `exp64-sleep-place-narrowing-seed{1,2}`: `--pad 0.15 --pad-ramp 600 --pad-from 6` (6 m covers the arena at
  first), 1200 generations;
- `exp64-sleep-place-at-once-seed{1,2}`: `--pad 0.15`, 1200 generations (the control).

Before it, a fix of the world: the gait's drift (up to 1 cm/s and 1°/s, each arena its own) was added even when
the robot stood, so a robot standing crept into a wall within minutes, which the real one does not. Now the drift is
as strong as the gait steps (the command's largest part, with the walk's lag), whatever the body does (pressed on a
wall a walking robot still slides), and none standing. Every score before this is in the old world; 60's pupil in
the old dock world (62's settings, 256 arenas) goes from +10.89 to +12.26 ± 0.22 in the new: the drift was making
standing on the plate harder.

Checked in MuJoCo (`python -m spider.drift_check gaits/omni5.npz --seconds 40 --seeds 1 2 3 4 5 6 7 8`: omni5 on flat
ground, commands held at s = 0 to 1 forward, sideways, turning and forward with half the turn, the nominal physics and
8 randomised, speeds along the heading after 3 s): the speed asked grows linearly from s = 0.05, no threshold (forward
0.004 + 0.197 s m/s, sideways 0.094 s, turning 29.1 s °/s), but the gait never stops: at s = 0 it treads in place
(the joints swing half as far as at full speed) and creeps forward 3.8 ± 0.9 mm/s, as at any command, and turns
0.08 °/s (mean size). The drift is no larger than that walking forward (0.3 mm/s sideways, 0.11 °/s at s = 1) and grows
only off the other axes: turning while going sideways 0.08 to 0.44 °/s, sideways while turning 0.3 to 2.4 mm/s. So the
drift is not proportional to the command: half of it or more is there at s = 0, as on the robot (omni3 treading in
place drifted 8 cm and 4° in 10 s, Robot sessions). MuJoCo's drift is a tenth of the flat world's, so it tells the
shape, not the size: drift × (0.5 + 0.5 × stepping) fits it better; none standing holds only if the robot stops the
gait (holds the stand) when it asks for nothing. Hence first (commit d8a955a): below 0.1 of every command the robot
stops the gait and stands, with no drift; stepping, drift × (0.5 + 0.5 × stepping), with the robot to do the same
([#30](https://github.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/issues/30)). The user rejected the special
case: the gait treads at any command, so the drift is never zero. The world now (commit 3b39517): the drift is
3 × omni5's in MuJoCo at any command (each arena its own direction and size, mean sizes forward 11 mm/s, sideways
0.9 mm/s, turning 0.24 °/s), growing only off the other axes as measured (turning while going sideways up to 1.3 °/s,
sideways while turning up to 7 mm/s); #30 closed. Against the old drift the turn and sideways drifts are far smaller,
forward about the same, and a robot standing awake creeps into a wall again (about 1 cm/s; asleep it lies still).

Baselines (256 arenas, robust, sleep anywhere). In d8a955a's world (no drift standing): the start +7.13 ± 0.08
(never sleeps, dies at about 442 s); a scripted robot that stands, sleeps below 5 % and wakes at 98 % +12.62 (awake
757 s); below 30 %, waking at 98 %: +12.09; below 5 %, waking at 50 %: +12.84 (charging costs about a quarter of the
time awake it buys). In 3b39517's world (the drift at any command): the start **+6.94 ± 0.07** (awake 438 s, touching
24 s); standing awake +7.9 (score's "still", which ignores the drift); the same scripted sleepers **+6.43 ± 0.17,
+5.99 and +6.69**: standing awake they creep into a wall and stay pressed on it, touching about 615 s of 900 (−6.2 at
0.01 a second; slow, so hardly a blow). So sleeping anywhere no longer asks for the thresholds alone: the brain has to
keep off the walls while awake (step away, or hold its place against the drift), and the ceiling is again about
+12.6 only if it does so for free.

The heat as well (commit 45262fe): planner2d evolved in the guessed heat (standing warms the servos little, walking
much, cooling below 60 °C), though heat session 2 measured that standing warms them as much as walking; and the
measured model let them cool, as if lying, whenever the brain asked for under 0.1 of every move, the drift's special
case again. Now evolution runs in the measured heat (`--heat measured`, the default; runs before it keep `guess`):
standing, treading and walking warm alike, only lying cools (asleep, or overheated: 85 °C until 70 °C); the brains
read the heat as its level up to the cutoff (0 at 25 °C, 1 where the servos stop) in either model. The baselines
hardly move: the start +6.96 ± 0.08, the scripted sleepers the same (in 900 s only a hot room overheats a robot that
never sleeps).

And the battery (commit bb29975): it drained 1 standing and 1.5 walking flat out, linear in the command's largest
part, and as much asleep. Measured in MuJoCo (`spider.drift_check`, now with the servos' work; omni5, the nominal
physics and 4 randomised, 20 s): treading in place the summed squared torque is 1.66 (N m)², walking flat out 3.11
forward (× 1.87), 2.58 sideways (× 1.55), 2.16 turning (× 1.30), growing about as the command squared (the mechanical
power × 2.8, 1.6, 1.7). The copper losses follow the squared torque, so the drain is now 1 (treading, the gait's
least) + 0.30 turn² + 0.87 forward² + 0.55 sideways²: a half-speed walk costs 1.22 instead of 1.25, flat out 1.87
instead of 1.5. Lying with the servos released (asleep, or overheated in the measured heat) drains 0.3, a guess: the
heat session logged only the voltage (11.2–11.5 V walking, rising to 11.73–11.77 V lying), which suggests about 5 A
walking against 0.7–0.9 A for the Pi, the board and the servos' electronics; the current is still to be measured on
the bench supply. Baselines: the start +7.25 ± 0.08 (awake 458 s); the scripted sleepers +6.78, +6.29, +6.96 (awake
778, 743, 787 s). exp64 relaunched at 13:50 at bb29975.

Then the drift measured on the robot (commit 5d870f5, [Robot sessions](Robot-sessions), "Drift session"): omni5
treading in place before an AprilTag, 4 clean minutes, creeps 2.2 mm/s back, 1.2 mm/s sideways and turns 0.17 °/s,
cross-checked by the tag's size against a tape (37.5 and 72.3 cm, within 3 %), the tag's bearing against the gyro
(within 1–2°). The world now uses these sizes (instead of 3 × MuJoCo's), keeping MuJoCo's growth off the other axes;
and the camera's field is 73°, not 62° (the tape again), so the tag is seen ±36.5°. Baselines in this world: the start
**+7.42**; the scripted sleepers **+9.92, +9.41, +10.01** (standing awake they now creep into a wall far slower).
Relaunched at 14:30 at 5d870f5, all six on the Mac, plus on pc2 (12 threads) the same anywhere and narrowing runs
with touching free (`--collision 0`, blows still 1): `exp64-sleep-{anywhere,place-narrowing}-touch-0-seed{1,2}`, to
see whether the touch price is what keeps the brain from sleeping by a wall.
At 15:00 pc1 (2 threads each) added seeds 3 and 4 of the main comparison:
`exp64-sleep-place-{narrowing,at-once}-seed{3,4}`, so narrowing against at once has 4 seeds each.
At 15:13 pc2 added the control with touching free, `exp64-sleep-place-at-once-touch-0-seed{1,2}` (12 threads), in
the slot freed by 62's finished runs. Restarting pc2's task left the four touch-0 runs' old processes alive for 3
minutes, so their fitness.csv has generations 236–241 twice (two writers); the runs go on from the new processes.

**Expected.** Anywhere: above the scripted sleepers within 600 generations, sleeping when low (a threshold on the
battery read off the films) and waking near full. Narrowing: at the end, on the plate, above the start and above the
control by more than twice the error on 1024 arenas; if not, the films and the generation where the score falls
(the radius then) say where the knob fails.

**Actual so far (anywhere, the Mac, 600 generations, 1024 arenas, robust).** Seed 1 **+11.18 ± 0.08** (awake 703 s,
4.3 sleeps an episode), seed 2 **+10.36 ± 0.07** (11.8 sleeps): both above the scripted sleepers (+9.4…+10.0), so
sleeping when low is learnt. The films show the start's habit kept: the robot walks to the tag and sleeps on the
plate, though anywhere would do; seed 1 wakes early (about 36 %) and then stands until it dies; seed 2 on arena 2000002
(the plate behind the barrier) never sleeps and dies at 415 s.

![seed 1, arena 2000002](https://raw.githubusercontent.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/master/films/exp64-anywhere-seed1-arena-2000002.gif)
![seed 2, arena 2000002](https://raw.githubusercontent.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/master/films/exp64-anywhere-seed2-arena-2000002.gif)

Films of arenas 2000003 and 2000005: `films/exp64-anywhere-seed{1,2}-arena-{2000003,2000005}.gif` (commit 178c83b).
Mid-run (64 arenas, place pad 0.15, robust): at once seed 1 gen 540 **+11.65**, seed 2 gen 240 +10.88; narrowing
seed 1 gen 120 +10.72, seed 2 gen 410 +10.40.

**Actual (the Mac's place runs, 1200 generations, 1024 arenas, robust).** The start (60's pupil, never sleeps)
**+7.45 ± 0.04**. At once: seed 1 **+11.08 ± 0.07** (awake 695 s, asleep 106 s in 2.9 sleeps, lives 801 s, the
whole time in 70 % of episodes), seed 2 **+10.58 ± 0.07** (10.7 short sleeps). Narrowing: seed 1 **+10.91 ± 0.07**,
seed 2 **+10.10 ± 0.07** (12.8 short sleeps). All far above the start and the scripted sleepers (who sleep anywhere);
narrowing is no better than at once (by seed, −0.17 and −0.48), so the knob was not needed here. The films (at once
seed 1): it walks to the plate, the one behind the barrier too, lies down on it and sleeps; when the tag roams to
another wall it follows and sleeps there. Seeds 2 nap often and briefly (about 11 sleeps) instead of a few long ones.
pc1's seeds 3, 4 and pc2's touching-free place controls still running. pc2's anywhere runs with touching free
(600 generations, scored by their own price 0): seed 1 **+11.21 ± 0.07** (touch 91 s), seed 2 **+12.02 ± 0.06**
(touch 146 s, 0.2 blows); priced at 0.01 for touching, about +10.3 and +10.6, as the Mac's anywhere runs (+11.18,
+10.36): free touching lets them lean on walls longer, not sleep better.

![at once seed 1, arena 2000002](https://raw.githubusercontent.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/master/films/exp64-place-at-once-seed1-arena-2000002.gif)
![at once seed 1, arena 2000003](https://raw.githubusercontent.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/master/films/exp64-place-at-once-seed1-arena-2000003.gif)

Other films: `films/exp64-place-{at-once,narrowing}-seed1-arena-{2000002,2000003,2000005}.gif`.

**Actual (all seeds, 1024 arenas, robust, each by its own price).**

| Run | Seed 1 | Seed 2 | Seed 3 | Seed 4 | Mean |
|---|---|---|---|---|---|
| Place at once | +11.08 | +10.58 | +10.74 | +11.02 | **+10.86** |
| Place narrowing | +10.91 | +10.10 | +11.19 | +10.73 | **+10.73** |
| Anywhere | +11.18 | +10.36 | | | +10.77 |
| Place at once, touching free | +11.01 | +10.98 | | | +11.00 |
| Place narrowing, touching free | +10.94 | +11.11 | | | +11.03 |
| Anywhere, touching free | +11.20 | +12.02 | | | +11.61 |

Errors about ± 0.07. Against Expected:

- Anywhere: met. Above the scripted sleepers (+9.4…+10.0), sleeping when low.
- Narrowing: not met. On 4 seeds it is no better than at once (−0.13 on the mean, within the seeds' spread of about
  0.4), so the knob was not needed: the start's habit of walking to the tag already put the sleep on the plate.
- Touching free (scored at its own price 0): at the place no better than the priced runs, even though touching
  costs these runs nothing in their score. So the price for touching is not what kept the brain from sleeping well.

## 65. A sleeping teacher's pupil (2026-12-12, done: as good as exp64, not better)

**Question.** Does distilling a sleeping oracle (it goes to a known plate and sleeps there when low) give a better
start for the place world than evolving the sleep from scratch (exp64)?

**Why.** exp64's brains learn to sleep, but slowly and with the start's quirks (early waking, no sleep when the plate
is out of reach). Where a right answer exists, a teacher is quicker than evolution.

**Setup.** Commit 1cba306: the oracle sleeps on a present plate (within the pad) below 10 % and wakes at 95 %; an
earlier version kept sleeping on a plate whose tag had roamed away, fixed. Baselines (64 arenas, pad 0.15, robust):
oracle **+12.18 ± 0.21** (the ceiling), oracle-seen (plates it has seen only) **+11.55 ± 0.36**. DAgger from
oracle-seen, starting from exp60's pupil, the Mac, seeds 1 and 2:
`spider.distil --teacher oracle-seen --model gaits/self-model1.npz --mixed --gap 1 --life 600 --pad 0.15 --rest 0.1
--charge 120 --plate-clear 0.51 --hidden 16 --near-plate --plate-weight 10 --sleep --heat measured --init
runs/exp60-pupil-plate-weight-10-near-plate-no-posts-seed1/champion.npz --rounds 12 --episodes 64 --epochs 40
--holdout 16 --threads 2 --seed N --run runs/exp65-sleeping-pupil-seedN`. distil's own test counts touching at 1.0
a second, so the pupils are rescored with exp64's prices; then evolved from (exp64 at once's flags).

**Expected.** The pupil near oracle-seen (≥ +11); evolved from it, above exp64's at-once runs.

**Actual so far.** Distillation ran its 12 rounds (about 5 minutes). Rescored with exp64 at once's prices (256 arenas,
robust): seed 1 **+10.48 ± 0.18** (round 11 +10.59, round 5 +10.38, round 8 +7.96), seed 2 +9.88 (rounds 5–11
+9.6…+10.1); awake 650 s, asleep 73 s in about 1 sleep. So the pupils sleep, but below the teacher (+11.55) and below
exp64 at once seed 1 at generation 540 (+11.65): imitation lost about 1 point. Evolution from seed 1's round 11 on
the Mac from 16:00 (exp64 at once's flags, `--init runs/exp65-sleeping-pupil-seed1/best.npz`, 1200 generations, 2
threads), seeds 1 and 2: `runs/exp65-evolved-from-sleeping-pupil-seed{1,2}`.

**Actual (1200 generations, 1024 arenas, robust).** Seed 1 **+11.23 ± 0.08**, seed 2 **+11.04 ± 0.09** (nominal
+11.45, +11.37; lives 803 s, the whole time in 77 % of episodes, 1.4 sleeps an episode: few long sleeps, as the
teacher). Above the pupil's start (+10.48) and about level with exp64 at once's best seeds (+11.08, +11.02; their mean
+10.86). So the teacher gave a start that sleeps like the teacher (one or two long sleeps, where exp64's seeds often
nap 10 times), but not a higher end: Expected (above exp64 at once) met only against its mean, not its best seeds.

## 66. Harder charging: a delay after lying down, an unreliable charge (2026-12-12, done: the unreliable charge learnt, the delay hardly)

**Question.** Once a brain sleeps on the plate (exp64 at once seed 1, generation 859), does it keep homeostasis when
the charging gets harder: it starts only 30 s after lying down (`--delay 30`, was 2 s), or works only 70 % of the
times it lies down (`--reliability 0.7`)?

**Why.** The plan: once evolution copes, turn the knobs toward harder until homeostasis is confident in a changing
world. A real charger will likely need time to connect and will sometimes miss; both are knobs of ours, not reality's.

**Setup.** Start: `runs/exp66-init/champion.npz` (copy of exp64 at once seed 1 at generation 859, with its args.json:
16 hidden units; without it the 820 params are misread as 19 units,
[#31](https://github.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/issues/31)). exp64 at once's flags plus the
knob, 600 generations, commit 178c83b:
- `--delay 30`, the Mac, 2 threads, seeds 1, 2: `runs/exp66-delay-30-seed{1,2}`;
- `--reliability 0.7`, pc2, 12 threads, seeds 1, 2: `runs/exp66-reliability-0.7-seed{1,2}` (launched directly with
  nohup, the lines also appended to args2.txt).
- at 16:50 seeds 3 and 4 of both on the Mac (2 threads each), in the slots freed by 64's runs:
  `runs/exp66-{delay-30,reliability-0.7}-seed{3,4}`.

At 17:00 on pc2 (12 threads each, in the slots of 64's finished anywhere controls) both knobs at once, `--delay 30
--reliability 0.7`, seeds 1, 2: `runs/exp66-delay-30-reliability-0.7-seed{1,2}`; the start there **+8.43 ± 0.16**.

**Actual so far.** `exp66-delay-30-seed1` (600 generations, 1024 arenas, robust): **+10.07 ± 0.07** against its
start's **+9.78 ± 0.07** in the same world: above by about four errors, but by 0.3 only. It sleeps less often (2.8
sleeps against 4.3) and about as long (145 s), so it wastes fewer of the 30 s delays. At 17:10 the Mac's freed slot
took `exp66-delay-30-reliability-0.7-seed3`. Seed 2: **+9.83 ± 0.07**, no better than the start (2.8 sleeps too,
159 s asleep); at 17:20 its slot took `exp66-delay-30-reliability-0.7-seed4`. So far the delay is adapted to only a
little: the robot naps less often, but the time lost to the 30 s waits is mostly not won back.

At 17:10 on pc2 (12 threads each, in the slots of 62's finished runs from 36) a gentler step, `--delay 10`, seeds 1,
2: `runs/exp66-delay-10-seed{1,2}` (start there +10.45 on 256 arenas), to see if the delay is learnt in steps.

17:15, the user: the charging model stays as it is (a definite place that may move; a real station will be just that),
no harder charging for now. The runs above finish, no new ones; the machines go to bringing the place sleep closer to
the oracle's ceiling in this world.

`--changing` was also tried as a knob: the start scores higher there (+11.95 against +10.94; the changing world
replaces the roaming tag), so it is no harder and was not launched.

Baselines, the start (256 arenas, robust): in its own world +10.94 ± 0.15; delay 10 s +10.45; delay 30 s
**+9.71 ± 0.14** (asleep 151 s instead of 95 s); reliability 0.7 **+9.74 ± 0.18**.

**Expected.** Each above its start by more than twice the error on 1024 arenas, back to about the start's own-world
score (+10.9): with the delay by sleeping longer or less often, with the unreliable charge by noticing the battery
does not rise and lying down again.

**Actual (600 generations, 1024 arenas, robust, each in its own world; errors about ± 0.08).**

| Knob | Start | Seed 1 | Seed 2 | Seed 3 | Seed 4 |
|---|---|---|---|---|---|
| Delay 10 s | +10.45 | +10.67 | +10.68 | | |
| Delay 30 s | +9.78 | +10.07 | +9.83 | +9.99 | +9.97 |
| Reliability 0.7 | +9.74 | +10.61 | +10.62 | +10.89 | +11.04 |
| Delay 30 s and reliability 0.7 | +8.43 | +8.43 | +8.84 | +8.30 | +8.19 |

(Starts on 256 arenas, except delay 30 s on 1024.)

- **Unreliable charge: met.** +0.9 to +1.3 over the start, back to about its own-world score (+10.9). The brain lies
  down again when the battery does not rise.
- **Delay: hardly.** +0.2 at 10 s, +0.05 to +0.3 at 30 s. The brain naps less often but does not win back the
  waiting.
- **Both at once: not met.** No seed is clearly above the start.

So a cost the brain can see (the battery not rising) is learnt; a fixed cost per sleep (the wait) is barely learnt in
600 generations.

## 67. Fine-tuning in the real robot's measured physics (2026-12-12, done: no gain)

**Question.** Does exp64's best brain get better in a flat world that walks, hears and sees as the real robot
does?

**Why.** The first real runs (Robot sessions, 12.12) showed that the flat world's walk, sonar and camera were too
kind. `--real` (commit fc05e30, [#32](https://github.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/issues/32))
puts in the measured walk, the sonar and the camera's blinks. The next real test should use a brain that has lived in
that world.

**Setup.** Commit fc05e30, the Mac, 4 threads, seeds 1 and 2, 600 generations, from exp64 at once seed 1:
`planner2d evolve --agent reflex --hidden 16 --mixed --gap 1 --frontier --path --near-plate --sleep --real --life 600
--charge 120 --plate-clear 0.51 --collision 0.01 --hit 1 --model gaits/self-model1.npz --population 64 --episodes 8
--sigma 0.03 --init runs/exp64-sleep-place-at-once-seed1/champion.npz --pad 0.15`:
`runs/exp67-real-from-exp64-seed{1,2}`.

**Expected.** Above the start in the `--real` world by more than twice the error.

**Actual (1024 arenas, the `--real` world).**

| Brain | Nominal | Robust | Sleeps an episode |
|---|---|---|---|
| Start (exp64 at once seed 1) | +11.02 | +10.77 | |
| Seed 1 | +10.85 | +10.63 | 7.1 |
| Seed 2 | **+11.19** | **+10.96** | 4.0 |

Errors about ± 0.07. Seed 2 is above the start by about 2.5 errors, seed 1 below it: not met, about level. The start
copes with the measured physics nearly as well as with the old. Both seeds nap more often than the start. Seed 2 is
the brain for the next real test (with printed tags).

## 68. Depleting chargers: a reason to explore (2026-12-12)

**Question.** If a charger empties as the robot charges, goes dark and refills slowly, does the brain learn to leave
it, go to other chargers and come back later (revisits, a round of the chargers), as foragers do with flowers?

**Why.** [#35](https://github.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/issues/35), option 1 after the
literature review (Charnov's marginal value theorem; hummingbirds' revisit timing). Until now a charger never ran
dry, so the brain had no reason to explore or remember: finding the tag again each time was enough (exp64 to 67).

**Setup.** Commit 62591c2 (`--reserve R --refill A B`): each charger holds up to R of a full battery, starts with
30–100 % of it, and refills from empty in A to B seconds (each charger its own). Empty, it goes dark (the camera does
not see its tag) until it is back to half. The brain's memory marks a tag it does not find as gone, and
`--forgetting` evolves how long it stays gone, so the timing of revisits can evolve. A still world (4 tags, no
`--mixed`), 1800 s episodes, from exp64 at once seed 1 (`runs/exp68-init`):
`planner2d evolve --agent reflex --hidden 16 --gap 1 --frontier --path --near-plate --forgetting --sleep --real
--seconds 1800 --life 600 --charge 120 --plate-clear 0.51 --collision 0.01 --hit 1 --model gaits/self-model1.npz
--population 64 --episodes 8 --sigma 0.03 --init runs/exp68-init/champion.npz --pad 0.15 --generations 600`, plus:

- pc1 (4 threads): no reserve, the control, seeds 1, 2: `runs/exp68-control-seed{1,2}`;
- pc2 (12 threads): `--reserve 0.5` (refill 600–1200 s), seeds 1–4: `runs/exp68-reserve-0.5-seed{1..4}`;
- pc2: `--reserve 0.3 --refill 900 1800`, harder, seeds 1–4: `runs/exp68-reserve-0.3-slow-seed{1..4}`.

The start on 32 arenas: no reserve +22.9 nominal, +23.3 robust (survives the whole episode in 91 %); reserve 0.5
+20.7, +22.4 (72 %, chargers going dark 2.6 times an episode). At one charger the robot could be awake at most about
28 % of the time; with four, much more.

**Expected.** With the reserve, above the start in its own world and close to the control in the control's world. In
the films: leaving a charger before it goes dark or as it does, going to another, coming back after it has refilled.
If the brain only waits by one charger, the reserve is too mild; if it dies, too hard.

**Actual.** Yes: the brains learned to leave an emptied charger and go to another, and lost almost nothing where the
chargers never empty. Robust score on 1024 arenas (± the error), in the brain's own world and in the world with no
reserve (`--reserve 1000000`; the control scored so equals its no-reserve score exactly, 23.98):

| Brain | Own world | No reserve | Survives the whole episode (own) | Meals (own) | Chargers dark (own) |
|---|---|---|---|---|---|
| Start (exp68-init), reserve 0.5 | 22.41 ± 0.13 | 23.58 ± 0.13 | 80 % | 8.8 | 2.9 |
| Control seed 1, reserve 0.5 | 18.09 ± 0.19 | 23.98 ± 0.14 | 59 % | 4.1 | 2.3 |
| Control seed 2, reserve 0.5 | 20.01 ± 0.18 | 24.05 ± 0.14 | 61 % | 5.0 | 2.4 |
| Reserve 0.5 seed 1 | **23.77 ± 0.10** | **24.73 ± 0.07** | 90 % | 6.5 | 2.9 |
| Reserve 0.5 seed 2 | 23.46 ± 0.11 | 24.07 ± 0.13 | 90 % | 6.6 | 3.0 |
| Reserve 0.5 seed 3 | 23.63 ± 0.11 | 24.35 ± 0.10 | 87 % | 6.3 | 3.0 |
| Reserve 0.5 seed 4 | 23.71 ± 0.10 | 24.55 ± 0.09 | 90 % | 6.7 | 3.0 |
| Control seed 1, reserve 0.3 slow | 10.58 ± 0.12 | | 9 % | 2.5 | 2.3 |
| Control seed 2, reserve 0.3 slow | 12.34 ± 0.13 | | 11 % | 3.2 | 2.9 |
| Reserve 0.3 slow seed 1 | 19.19 ± 0.16 | 15.63 ± 0.22 | 27 % | 10.0 | 6.4 |
| Reserve 0.3 slow seed 2 | 20.01 ± 0.14 | 22.51 ± 0.15 | 27 % | 8.3 | 6.7 |
| Reserve 0.3 slow seed 3 | **20.69 ± 0.14** | 10.47 ± 0.30 | 36 % | 9.2 | 7.0 |
| Reserve 0.3 slow seed 4 | 19.57 ± 0.13 | 9.19 ± 0.27 | 22 % | 7.5 | 6.5 |

(The start and controls under reserve 0.3 slow were scored in that world; their "own" column is that world.)

- **Reserve 0.5**: all four seeds gain 3.5 to 5.7 over the controls in the reserve world, survive the whole episode in
  about 90 % of episodes against about 60 %, and are as good as the controls, seed 1 even a little better (+0.7, more
  than 4 errors), where the chargers never empty. A control that never had to leave a charger stays at the dark one
  and dies; these brains go on: twice as many dockings, half again as many meals.
- **Reserve 0.3 slow**: the gain is larger (+7 to +10 over the controls), but two of four seeds (3, 4) overfit: where
  the chargers never empty they sleep most of the episode (1130 s of 1800 for seed 3) and score 9 to 10, half the
  controls'. The world is harsh enough that leaving early became a habit, not a response to the dark tag.
- So reserve 0.5 is the setting to keep. Exp69 adds the roaming tags to it.
- **Correction (2026-12-13).** The start's row first read 11.66 and 17.23: `score` takes the world from the brain's
  own `args.json`, and exp68-init was evolved `--mixed`, so it was scored in exp69's world, not this one. Scored with
  `--still` (`runs/exp68-init/score-1024-still-reserve-*.txt`) it is 22.41 and 23.58: the start, evolved where tags
  vanish and roam, already left a dark charger. So the reserve brains gain +1.0 to +1.4 over the start, not +12;
  the controls fell below it (they unlearned leaving where chargers never empty).

In arena 2000002 the control seed 2 stands at the dark charger by the bottom tag until it dies at 414 s, never having
docked; reserve 0.5 seed 1 docks at the left one, leaves it and at 900 s is at the top right one, alive to the end
(score 25.05 against 6.90):

![control seed 2 with reserve 0.5, arena 2000002](https://raw.githubusercontent.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/master/films/exp68-control-seed2-in-reserve-0.5-arena-2000002.gif)
![reserve 0.5 seed 1, arena 2000002](https://raw.githubusercontent.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/master/films/exp68-reserve-0.5-seed1-arena-2000002.gif)

On six legs in MuJoCo (`python -m spider.body3d BRAIN gaits/omni5.npz 2000002 OUT.mp4`, commit 3c327c2: forage2d's
world as it is, sleep and the reserve included, with the disc replaced by the robot walked by omni5) the same brain
also lives to the end: score 24.93 against 25.05 flat, 6 charges against 5, touching 0 s against 0. It goes another way
from the start, to the two chargers at the top right (flat: the left one first), goes from one to the other as each
empties and goes dark, and after 1300 s, both spent, to the bottom one, as the flat world's does at 1437 s:
[films/exp68-reserve-0.5-seed1-arena-2000002-3d.mp4](https://github.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/blob/master/films/exp68-reserve-0.5-seed1-arena-2000002-3d.mp4).

The first 3D body (commit fb7e2a5) gave 24.37, 21 charges and 17 s of touching: MuJoCo was the model further from the
real robot, and three of its differences made the gap. omni5 walks a third faster in MuJoCo than the real robot
(forward 0.198 m/s against 0.150, back 0.202 against 0.128, sideways 0.096 against 0.070; turning about the same, 29°/s);
at no command it creeps forward 3.9 mm/s where the real robot creeps back 2.2 mm/s (Robot sessions), so waiting by a
charger it crept up to the wall (every second of touching was the margin rule by the tag, 0.28 to 0.34 m from the
wall); and asleep it trod in place where the real robot lies down. Treading off the plate cut its sleeps short, so it
docked 21 times for a little each, all at the two top right chargers, and never went to the bottom one. Now the body asks the gait for the flat world's
speeds and drift (which are the real robot's, `--real`; the gait answers in step with the command) and lies still
while asleep, getting up or flat (`python -m spider.body3d --speeds gaits/omni5.npz` measures a gait's speeds and
creep).

How long it lives when the episode does not end at 30 minutes (`--seconds 18000`, the film ends 10 s after the
battery runs out): in arena 2000002 76 minutes on six legs (4565 s, 15 charges), 80 flat (4782 s); flat in arenas
2000003 to 2000005, 53, 102 and 97 minutes. It dies awake by a lit charger, its last sleep cut short (in the flat
arena 2000002 it lay down at 3 % and got up at 37 %). The heat is why: its slow part (`SLOW_TAU` 1120 s) brings the
servos into a hot state after about 15 minutes, from then on every 100 s or so awake they reach 85 °C and stop to cool
to 70 °C (none in the first 15 minutes, 2 to 6 every 15 minutes after), the battery draining while they stand and the
tag often lost. Training's episodes are 30 minutes, only their second half in that state:
[films/exp68-reserve-0.5-seed1-arena-2000002-3d-5h.mp4](https://github.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/blob/master/films/exp68-reserve-0.5-seed1-arena-2000002-3d-5h.mp4).
The heat model is fitted to 18 minutes on the robot (heat session 2); hours of it are not measured.

How well the brains carry over to six legs, each in its own world (the controls without the reserve), on arenas
2000000 to 2000063 (`python -m spider.body3d BRAIN gaits/omni5.npz 2000000 --arenas 64 --workers 4`, commit 3c327c2;
`runs/exp68-*/carry-over-64.txt`, not in git). Means, six legs / flat; the difference with its standard error:

| Brain | score | difference | lived (s) | charges | touching (s) | asleep (s) |
|---|---|---|---|---|---|---|
| reserve 0.5 seed 1 | 22.64 / 23.05 | −0.40 ± 0.40 | 1687 / 1714 | 6.39 / 6.39 | 46 / 54 | 291 / 297 |
| reserve 0.5 seed 2 | 22.76 / 23.67 | −0.90 ± 0.65 | 1701 / 1761 | 6.39 / 6.78 | 49 / 48 | 279 / 309 |
| reserve 0.5 seed 3 | 23.32 / 23.14 | +0.18 ± 0.42 | 1771 / 1751 | 6.70 / 6.53 | 53 / 47 | 320 / 333 |
| reserve 0.5 seed 4 | 22.70 / 23.09 | −0.39 ± 0.51 | 1738 / 1711 | 6.64 / 6.33 | 64 / 43 | 318 / 297 |
| control seed 1 | 23.30 / 24.01 | −0.72 ± 0.61 | 1705 / 1751 | 4.61 / 4.62 | 56 / 76 | 255 / 264 |
| control seed 2 | 24.18 / 23.08 | +1.10 ± 0.74 | 1763 / 1645 | 5.08 / 4.42 | 38 / 30 | 267 / 242 |

- The brains carry over: no difference is beyond two standard errors, the mean over the four reserve brains is −0.38
  (under 2 % of the score), and none fell in 384 episodes. Charges, touching and sleep agree within the noise of 64
  arenas; with the body's speeds and creep as the real robot's, touching is no longer higher on six legs.
- The reserve brains carry over no worse than the controls, so leaving a dark charger is not a trick of the disc.

Other films: `films/exp68-reserve-0.5-seed1-arena-2000003.gif`,
`films/exp68-reserve-0.3-slow-seed3-arena-{2000002,2000003}.gif`,
`films/exp68-control-seed2-in-reserve-0.5-arena-2000003.gif`. Scores: `runs/exp68-*/score-1024-in-*.txt` (not in
git), commit f047616 (scoring in batches of 128 arenas).

## 69. Depleting chargers in the changing world (2026-12-12, done: above the start)

**Question.** Does the reserve (68) together with a changing world (tags that roam, `--mixed`) give the brain a reason
to explore and remember that neither gives alone?

**Why.** [#35](https://github.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/issues/35), options 1 and 2 together
(the review's order put them together): with fixed chargers the chargers' places are worth remembering only while the
world stays; with roaming tags alone, finding them anew each time was enough (exp64).

**Setup.** Commit 62591c2, exp68's flags with `--mixed` and `--reserve 0.5`, from `runs/exp68-init`, 600 generations:
pc1 (4 threads) seeds 1, 2 from 22:12; pc2 (12 threads) seeds 3, 4 from 22:50:
`runs/exp69-reserve-0.5-mixed-seed{1..4}`. pc1's were moved to the queue at generations 116 and 124 (resumed).

**Expected.** Above the start in its own world by more than twice the error on 1024 arenas; in the films, rounds of
the chargers and returns to a charger that has refilled.

**Actual.** Above the start, but this world has one tag per episode (half roaming, half alone by a barrier), so there
are no rounds of chargers to see, and the films were not made. Robust score on 1024 arenas in exp69's world
(`--mixed --reserve 0.5`):

| Brain | Score | Survives the whole episode | Meals | Chargers dark |
|---|---|---|---|---|
| Start (exp68-init) | 11.66 ± 0.14 | 1 % | 2.4 | 0.8 |
| exp68 reserve 0.5 seed 1 | 11.07 ± 0.15 | 1 % | 1.7 | 0.7 |
| Seed 1 | 14.20 ± 0.20 | 9 % | 5.6 | 1.3 |
| Seed 2 | **14.74 ± 0.21** | 13 % | 5.6 | 1.3 |
| Seed 3 | 13.93 ± 0.21 | 14 % | 6.4 | 1.2 |
| Seed 4 | 14.41 ± 0.20 | 12 % | 6.4 | 1.3 |

- All four seeds gain +2.3 to +3.1 over the start (more than ten errors) and live about 1050–1100 s instead of 825;
  exp68's brain, evolved with fixed chargers, does worse than the start here.
- One tag alone runs dry (it went dark 1.3 times), and the robot rarely lives the whole episode: with a single
  depleting charger the world is close to unsurvivable, so the score mostly measures how long it stretches the
  battery. It does not answer #35's question about remembering several chargers; exp70 does.

## 70. Depleting chargers out of each other's sight (2026-12-13, done, not written up)

**Question.** If no charger can be seen from another's plate, does the brain learn to look round the arena and
remember where the chargers are, instead of "turn to the nearest lit tag" when its charger goes dark?

**Why.** [#35](https://github.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/issues/35): in exp68's world a charger
saw another in 58 % of cases, and in 94 % of arenas at least one pair saw each other. Exp69's world has one tag per
episode, so it does not test this.

**Setup.** Commit dddc5a8, exp68's flags with `--apart` (`forage2d.world`: the tags are drawn again until none is
within `REACH` and `SLANT` of another's plate; on different walls if possible, else two on one wall: 111 of the 1024
test arenas), `--reserve 0.5`, from `runs/exp68-init`, 600 generations, pc2 (12 threads) seeds 1–4 from 00:45:
`runs/exp70-apart-reserve-0.5-seed{1..4}`. Control: exp68 (the same flags without `--apart`).

**Before the run: exp68's brains in this world** (1024 arenas, nominal):

| exp68 seed | own world | `--apart` | lived, own → apart | touched, own → apart |
|---|---|---|---|---|
| 1 | 24.00 | 23.56 | 1755 → 1752 s | 39 → 74 s |
| 2 | 23.84 | 23.43 | 1760 → 1751 s | 51 → 77 s |
| 3 | 24.02 | 23.63 | 1756 → 1752 s | 40 → 75 s |
| 4 | 23.88 | 23.67 | 1763 → 1752 s | 46 → 71 s |

Hiding the chargers costs them almost nothing in life (−3 to −11 s); the loss of 0.2–0.4 is mostly touching (the tags
now nearer each other along walls and in corners). They find a hidden charger already, so the pressure toward memory
is weak: with the battery's 600 s and the chargers going dark about 3 times an episode, a search finds one in time.

**Expected.**
- Score in the `--apart` world: above exp68's 23.6 by 0.2–0.5, mostly from less touching; lifetime unchanged within
  10 s.
- Memory (a reset of the remembered tags when a charger goes dark): costs exp70 not clearly more than exp68
  (probability about 30 % that it does, by more than twice the error).
- The way to the next charger: wall-following or a sweep rather than a straight path (about 60 %); the memoryless
  round is enough while one search fits within the battery.
- If so, the pressure has to come from the world: a shorter battery or a smaller reserve (the charger goes dark more
  often, a search costs more), not from where the chargers are.

**Status (2026-12-14).** All four seeds ran their 600 generations on pc2, but their results were never written up
here. Seed 3's brain (23.78 in its own world) started exp73, and the real flats replaced the square world, so they are
not scored again.

## 71. Frequent trips between chargers: a smaller reserve and longer episodes (2026-12-13, done: far above the controls)

**Question.** If the chargers empty twice as fast and the episode lasts an hour, so that the robot must go from charger
to charger many times, does remembering where they are start to pay?

**Why.** [#37](https://github.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/issues/37): exp70's baseline showed
hidden chargers alone give little pressure (chargers went dark only about 3 times an episode and one blind search fits
in the battery).

**Setup.** Commit dddc5a8, exp70's flags (`--apart`) with `--reserve 0.25 --seconds 3600`, from `runs/exp68-init`,
600 generations, pc1 (4 threads) seeds 1, 2 from 01:45: `runs/exp71-apart-reserve-0.25-3600s-seed{1,2}`. Control:
exp70's and exp68's brains scored in this world (with the world's flags given explicitly).

**Expected.**
- Above both controls in this world by more than twice the error; the controls die in many episodes (an hour, the
  heat of [#36](https://github.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/issues/36), more dark chargers).
- A reset of the remembered tags when a charger goes dark costs it more than it costs the controls (about 40 %).
- Risk, as in exp68's reserve 0.3: leaving early becomes a habit; scored also with `--reserve 1000000`.

**Actual** (600 generations, 1024 arenas, nominal / robust; the score counts awake minutes, so of 60 here):

| Brain | exp71's world (3600 s, reserve 0.25) | exp70's world (1800 s, reserve 0.5) | home flat | training flats |
|---|---|---|---|---|
| exp71 seed 1 | **27.56** / 25.98 | 11.91 / 12.31 | 12.66 / 12.75 | 11.58 / 11.30 |
| exp71 seed 2 | **27.14** / – | 9.68 / 9.12 | 11.07 / 10.56 | 10.20 / – |
| exp70 seed 3 | 18.66 / 17.48 | 23.78 / 23.71 | 16.49 / 16.01 | 14.42 / 13.98 |
| exp68 seed 1 | 16.00 / 15.48 | 23.56 | 15.60 / 15.22 | 13.43 / 13.15 |

The first expectation is met: about 9 above both controls, who live 1250–1400 s of the hour (exp71's brains about
2200 s). How: exp71's brains sleep far more (in exp70's world asleep about 1150 s of 1800 in 32 naps, against exp70's
300 s): in a world of small chargers they charge little and often. The same habit costs them in the bigger chargers'
worlds: there they live almost the whole time (98–99 %) but sleep most of it, so they score below the controls. The
reset of the remembered tags was not measured: `score --forget` works only for planners, the reflex has no such
ablation yet.

## 72. Evolution in real flats (2026-12-13, done: +1 over the controls, far below the teacher)

**Question.** In flats of several rooms with doors, where a charger in another room cannot be found by turning round
or by following the walls of one room, does the brain learn to go through doors, look round and remember where the
chargers are?

**Why.** [#35](https://github.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/issues/35),
[#38](https://github.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/issues/38): in the home flat
([Home arena](Home-arena)) exp68's brain lives on the living room's chargers and, when they go dark, never goes
through the door to the bedroom's (the film; 2D: 25.7, 25.5, 12.1, 10.8 in arenas 2000000–2000003, against 24.5–25.7
in the square ones).

**Is it possible?** The teachers in the home flat (64 arenas, exp70's flags):
- `oracle` (knows the world): 24.40 ± 0.27, the whole time in 97 % of episodes;
- `oracle-seen` (knows the walls but goes only to tags it has seen and explores for the rest; in a flat it looks at
  the flat's walls, commit c85ca34): 22.65 ± 0.31 nominal, 21.39 ± 0.49 robust, the whole time in 61 % of
  episodes. So the task can be solved by looking and remembering, without knowing the world; in arena 2000000 it scored 24.4 where exp68's scored 25.7 and
  oracle-seen before the fix (looking only at the square's walls) 14.1.

**Setup.** Commit c85ca34. The nine other layouts of the building (`worlds/train`, 33–121 m², 1–5 rooms, each
mirrored at random), the map 15.2 m from the start, exp70's flags (`--apart`: in a flat, no tag in sight from
another's plate where possible), `--reserve 0.5`, from `runs/exp68-init`, 600 generations, pc2 (12 threads), seeds
1–4: `runs/exp72-flats-apart-reserve-0.5-seed{1..4}`. The home flat is never trained on: it is the test.
Controls: exp68's and exp70's brains, and the teachers, in the home flat and in the training flats.

**Expected.**
- In the home flat (1024 arenas): above exp68's brain by more than 2 (it dies in about half the arenas there);
  below `oracle-seen`.
- In the training flats: the same, a little higher (it has seen them).
- In the square `--apart` world: within 0.5 of exp70 (about 60 %); the flats' skills cost little in one room.
- A reset of the remembered tags (`--forget`) costs exp72's brain more in the home flat than it costs exp68's (about
  50 %).
- Risk: a generation takes about twice exp70's (flats' episodes, about 20 s), so 600 take about 3.5 hours.

**So far** (1024 arenas, nominal / robust / the whole time):

| Brain | Home flat | Training flats |
|---|---|---|
| exp68 | 15.60 / 15.22 / 14 % | 13.43 / 13.15 / 10 % |
| exp70 seeds 1–4 | 16.05–16.49 / 15.59–16.01 / 19–23 % | 13.97–14.42 / 13.40–13.98 / 12–15 % |
| exp72 seed 1 | 16.80 / 16.42 / 29 % | 14.62 / 14.37 / 18 % |
| exp72 seed 2 | 17.08 / 16.74 / 29 % | 14.79 / 14.23 / 20 % |
| exp72 seed 3 | 16.84 / 16.59 / 31 % | 14.49 / 14.06 / 22 % |
| exp72 seed 4 | 17.26 / 16.92 / 37 % | 14.95 / 14.50 / 24 % |
| oracle-seen (64 arenas) | 22.65 / 21.39 / 61 % | 19.48 / 19.63 / 34 % |
| oracle (64 arenas; training flats 256) | 24.40 / – / 97 % | 24.56 / 24.42 / 99 % |

**Actual.** All four seeds, 600 generations. In the square `--apart` world: 22.73, 22.58, 22.85, 22.45 (exp70's own
23.5–23.8). So:
- home flat: 16.8–17.3, above exp68 by 1.2–1.7 (expected more than 2) and above exp70 by 0.3–1.2; far below
  `oracle-seen`'s 22.65;
- training flats: 14.5–15.0, *below* the home flat, not above it (the training flats are bigger, up to 121 m²);
- square world: about 1 below exp70 (expected within 0.5).

Evolution in the flats gains little: the brains still die in 63–71 % of the home flat's episodes. One reason found
later (exp76): the frontier's looked-at map goes through walls, so the rooms behind a wall never look unexplored.

## 73. Evolution in real flats from exp70's brain (2026-12-13, done: the head start kept)

**Question.** Does starting from exp70's brain (trained in the square `--apart` world) instead of exp68-init get
exp72 further in the same 600 generations?

**Why.** exp70's brain is the best of the controls in the flats (16.5 in the home flat against exp68's 15.6), and the
square world's skills (turning to a lit tag when a charger goes dark) are needed in the flats too.

**Setup.** Commit 9cfb810. exp72's command but `--init runs/exp70-apart-reserve-0.5-seed3/champion.npz` (23.78 in its
own world). Seed 1 on the Mac (12 threads), seed 2 on pc1 (4 threads):
`runs/exp73-flats-from-exp70-seed{1,2}`.

**Expected.** Above exp72's same seeds by about 1 in the first 200 generations; by generation 600 within 0.5 of them
(the head start fades). In the square `--apart` world it keeps more of exp70's skill than exp72.

**A bug in seed 1's run (found 2026-12-13).** On the Mac numba's cache for the flats was compiled when the flats' map
was 10 m (before commit 6304b53 made it 15.2 m), and numba checks a cached function only against its own file: the
compiled reflex kept the 10 m grid while its arrays were 15.2 m, so its map, the looked-at blocks and the way were
garbage the whole run (pc1 and pc2 compiled later and were right: checked by where the map's free cells lie against
the path). Fixed in commit d337852: the cache is kept apart for every map size and version of `spider/`'s sources.
Seed 1's brain is still scored on pc2 (right map); seed 2 (pc1) and exp74 are the clean runs.

**Actual (seed 2; seeds 3 and 4 run on pc2 as exp76's controls).** Not met: the head start did not fade, seed 2
ends the best brain so far. 1024 arenas each (nominal / robust / the whole time), against exp72's same seed:

| | Home flat | Training flats |
|---|---|---|
| exp73 s2 | **18.69** / 17.73 / 41 % | **15.82** / 15.07 / 28 % |
| exp72 s2 | 17.08 / 16.74 / 29 % | 14.79 / 14.23 / 20 % |
| exp73 s1 (its evolution's map broken; 128 arenas) | 17.84 | – |

Brain: `runs/exp73-flats-from-exp70-seed2/champion.npz` (pc1). Still far below oracle-seen (22.65 / 19.48).

**Lessons.** A start that already knows the square world's skills is worth keeping through 600 generations in the
flats; later flat runs start from exp70 (as exp76 and exp77 do).

## 74. Evolution in real flats with a longer life (2026-12-13, done: no gain)

**Question.** Is exploring the flats easier to learn when the brain can live 900 s without charging instead of 600?

**Why.** The biggest training flats (flat 5, 14 m across) take a long walk to search; with 600 s a brain that has lost
its chargers may die before exploring pays off, so evolution sees little reward for exploring.

**Setup.** Commit 9cfb810. exp72's command but `--life 900`. Seed 1 on the Mac after exp73 (12 threads), seed 2 on
pc1 (4 threads): `runs/exp74-flats-life-900-seed{1,2}`. The scores to compare with exp72 are with `--life 600`, the
real robot's battery.

**Expected.** During evolution, higher than exp72 (an easier world). With `--life 600` in the home flat, within 0.5
of exp72 (the longer life teaches more exploring but also more waiting): about 50 % that it is higher.

Seed 1 ran its first 34 generations on the Mac with exp73 seed 1's broken map (see there); restarted from the
start after the fix (the old run in `/tmp/flat/exp74-s1-broken-map`).

**Actual.** Partly: lower than exp72, by 0.5 and 0.9 in the home flat, not higher. Scored with `--life 600`, 1024
arenas each (nominal / robust / the whole time):

| | Home flat | Training flats |
|---|---|---|
| exp74 s1 | 16.26 / 15.88 / 23 % | 14.33 / 13.81 / 13 % |
| exp74 s2 | 16.16 / 15.86 / 19 % | 14.69 / 14.15 / 14 % |
| exp72 s1 / s2 | 16.80 / 17.08 | 14.62 / 14.79 |

With the longer life the brains charge more often (seed 2: 9.7 times an episode in the home flat, exp73 s2 6.1) and
live less of the time: they learnt to top up often, which a 600 s battery does not reward.

**Lessons.** A longer life during evolution does not teach exploring that carries over to the real battery: the
world it is evolved in should be the real one (the life too).

## 75. A pupil of oracle-seen in the flats (2026-12-13, done: no gain)

**Question.** Can gradient descent copy into the reflex the teacher that explores the flats well (`oracle-seen`,
22.65 in the home flat against exp70's 16.5), giving a start that explores, from which evolution can go on?

**Why.** Evolution is slow to find exploring by itself: what it is rewarded for (charging) comes long after the
exploring that made it possible. A teacher shows the exploring directly. Where a right answer exists, a teacher is
quicker (the rules since exp27). In 65 the pupil lost about 1 point to its teacher in one room; in the flats the gap
between the teacher and our brains is about 6, so even a lossy copy could be ahead.

**Setup.** `spider.distil` (commit 4e21b15): `--like RUN` takes the world, senses and hidden units from an evolve
run's args.json (exp72's), so the pupil learns in exactly exp72's world through `planner2d.run`; it keeps the
forgetting params; `--processes` splits a round's episodes (the oracle takes 30–75 s an episode in one process).
DAgger from `oracle-seen`, from exp70 seed 3's brain, 16 hidden units, `--plate-weight 10`, 12 rounds of 64 episodes,
40 epochs, pc2 (32 processes each), seeds 1 and 2: `runs/exp75-pupil-of-oracle-seen-in-flats-seed{1,2}`. distil's own
test (16 arenas) is noisy, so every round is then scored on 256 arenas of the training flats and the best evolved from
with exp72's command.

**Expected.** The pupil's best round in the home flat above exp70's 16.5 by more than 2 (about 60 %), below
`oracle-seen` (22.65) by more than 2. Evolved from it, exp72 ends higher than from exp68-init.

**Actual.** Every round from 2 on, 256 arenas of the training flats (nominal):

| Round | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 |
|---|---|---|---|---|---|---|---|---|---|---|
| seed 1 | 12.24 | 12.97 | 13.62 | **14.04** | 13.88 | 12.29 | 13.17 | 13.26 | 11.98 | 12.59 |
| seed 2 | 12.43 | **13.53** | 12.93 | 12.90 | 12.68 | 12.73 | 12.55 | 11.10 | 11.32 | 10.43 |

The best rounds are at the start's level (exp70 seed 3: 14.2 there) and the later ones fall as the teacher's share
falls: the pupil does not copy the teacher's exploring, so it was not evolved from. A likely reason: `oracle-seen`
knows the walls and plans over them, the reflex knows only what its sonar has hit and its frontier saw through walls
(exp76): what the teacher does is often not learnable from what the pupil senses.

## 76. The camera does not look through walls (2026-12-13, done: no gain)

**Question.** If the reflex's looked-at map (its frontier) stops at walls its map knows, does evolution in the flats
learn to go through doors to the rooms it has not seen?

**Why.** exp73 seed 1 in home-flat arena 2000003 (12.3): the living room's charger goes dark at 540 s, it searches the
living room in loops and dies at 900 s by the door, 1 m from the hall, never entering the bedroom or the hall where the
other chargers are. Its looked-at map (the frontier's) is a 2 m disc round wherever it has been, through walls: the
bedroom behind the wall and the bathroom count as looked at though it has never seen them, so the frontier never
points there. `oracle-seen` (22.65) marks only what its camera can really see.

**Setup.** Commit 3f18af8: `--occlude`, the camera's rays mark cells up to and with the first one its map holds as an
obstacle (more than one echo) and stop; both reflexes (the compiled and torch's) give the same scores. exp73's command
with `--occlude`, from exp70 seed 3's brain, pc2 (12 threads), seeds 1 and 2:
`runs/exp76-flats-occlude-from-exp70-seed{1,2,3}` (seed 3 added at about 11:00). Controls: exp73's command again
on pc2 with the right map, seeds 3 and 4: `runs/exp73-flats-from-exp70-seed{3,4}`.

**Expected.** exp73 seed 1's brain with occlusion switched on scores 16.4 against 17.8 without (128 arenas): it was
evolved for the other meaning. Evolved with it, above the exp73 control by more than 0.5 in the home flat (about
55 %), with fewer deaths at the doors. If not, the frontier's input is not what holds the brain back.

**Actual.** Not met: no gain over the controls. 1024 arenas each, scored with commit
b91b414 or later (score keeps `--occlude`), nominal:

| | Home flat | Training flats |
|---|---|---|
| exp76 s1 | 17.50 | 14.64 |
| exp76 s2 | 17.96 | 15.27 |
| exp76 s3 | 17.27 | 14.71 |
| exp73 s3 (control) | 17.55 | 14.99 |
| exp73 s4 (control) | 17.71 | 15.27 |

**Lessons.** The frontier that looks through walls is not what holds the brains back. exp78 since found why: with
only the sonar's walls, even the classical robot scores about as the brains do.

## 77. The camera as a range finder (upper bound) (2026-12-13, stopped: no gain so far)

**Question.** If the camera also told how far the walls are across its field (as a detector of where the floor meets
the wall might), would the brain explore the flats better?

**Why.** The reflex's map knows walls only from the sonar's narrow forward beam, so even with `--occlude` (exp76) its
camera "looks" through walls it hasn't felt, and the next rooms never look unexplored. Before measuring whether the
real camera can tell walls, find what knowing them would be worth at best.

**Setup.** exp76's command (with `--occlude`) plus `--camera-walls` (commit f00c03f): 7 rays across the camera's field
(±36.5°), each the distance to the nearest wall or obstacle up to 2 m, off by 5 % of it, put in the map as the
sonar's echoes are. Seeds 1–2 on pc2 as places free up. Controls: exp76 (occlude only) and exp73.

**Expected.** If knowing the walls matters, above exp76 by more than 1 in the home flat. If the gain is 2 or more,
the next step is measuring floor–wall detection on the real robot.

**Note (2026-12-13).** Until commit b91b414 `score` did not take `--camera-walls` (nor `--occlude`) from the run's
args.json: score this experiment's champions (and exp76's) with that commit or later, else they are judged without
their camera. The real camera has since been measured (Robot-sessions, "Wall camera session"): on open floor its
walls are about as simulated here, but it cannot see the floor near the robot, so `--camera-near` (same commit) makes
a nearer wall read as 0.43–0.63 m (forage2d.WALL_NEAR); a follow-up should evolve with it.

**Stopped (2026-12-14)** at generation 345 (seed 1) and 317 (seed 2) of 600, with exp80, to free pc2 for the
net-energy score ([#45](https://github.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/issues/45), exp88–89). They
were trained under the awake score, so their brains will not be used. The population's mean in training, against the
same start's run without the camera (exp73 s2, from exp70 seed 3 as these):

| Run | Generations 0–49 | 100–149 | Its last 50 |
|---|---|---|---|
| exp73 s2 (no camera) | 13.03 | 14.11 | 15.08 (550–599) |
| exp79 (exp73 s2 continued) | 14.50 | 14.28 | 15.04 (550–599) |
| exp77 s1 (camera) | 11.81 | 14.19 | 14.30 (295–344) |
| exp77 s2 (camera) | 11.70 | 13.45 | 13.47 (267–316) |
| exp80 s1 (camera, blind zone) | 11.87 | 13.24 | 13.50 (110–159) |
| exp80 s2 (camera, blind zone) | 11.02 | 13.76 | 13.86 (107–156) |

At equal generations (100–149) the camera runs are not above the run without it. Their champions are scored as they
stand on 1024 home arenas (pc2: `runs/<run>/score-1024-home-gen<N>.txt`). exp77's scoring, first started at 86514be,
left the camera's near walls out of the brain's map, though the brains evolved with them (the bug in exp78's stop
note): restarted at 582907f; results in exp80, whose Expected compares the two. A run continues from its last
generation if queued again with the same command (`pc/job.sh`).

## 78. The ladder of knowledge: where the brains lose (2026-12-13, done; the 1024-arena scoring stopped)

**Question.** Between the teacher that knows the walls (oracle-seen, 22.65 in the home flat) and the best brains
(about 17) more than 5 points are lost. On which step of taking knowledge away from a classical robot do they go?

**Why.** Evolving a brain for every step takes days, and a pupil does not reach its teacher (exp72, exp75); a
classical robot needs no training, so each step is one scoring. Where its score drops is what the robot lacks: a
sensor (then: can the real robot have it?) or a way of using it (then: that is what evolution should get). If even
the sonar-only robot scores high, the senses are enough and the gap is the brain's.

**Setup.** The oracle (spider/oracle.py) with ever less knowledge, all else the same (its way planning, its
exploring of the walls it has not looked at, plus going where it has not been):
1. `oracle`: knows everything, the tags too (24.40).
2. `oracle-seen`: knows the walls and posts, not the tags (22.65).
3. `oracle-camera`: knows a wall or post only once the camera as a range finder (exp77) or the sonar has hit it, or
   it bumped into it; plans as if the unknown were free, but its ways cost 3 times as much through cells its sensors
   have not swept (else it walks along walls beside its way that the forward sonar never saw: 106 s of touching on 4
   home arenas, 43 s with it) (commit ec5c7a5).
4. `oracle-sonar`: as 3 without the camera's ranges: the senses the reflex has.
5. If 4 is still high: 4 with the odometry's error (the robot's own pose drifting).

Each in the home flat and the training flats, with the exp73 world (`--life 600` brains' args), 64 arenas.

**Expected.** A drop of 2 or more between two steps marks the missing knowledge. My guess: most of it between 2 and
4 (walls known only where felt), which would make a map from the sensors (and the camera as a range finder) worth
building into the brain.

**Actual so far (64 arenas, nominal, home flat; the training flats still running).**

| Step | Home flat | Training flats |
|---|---|---|
| 2. `oracle-seen` (knows the walls) | 22.65 | |
| 3. `oracle-camera` (camera as a range finder + sonar) | 20.25 ± 0.58 | 15.99 ± 0.81 |
| 4. `oracle-sonar` (the reflex's senses) | 18.07 ± 0.60 | 14.18 ± 0.68 |
| The brains (exp73 s2, exp79; 1024 arenas) | 18.7 | 15.8–16.0 |

(Training flats added 2026-12-14 from the Mac; `oracle-camera`'s robust half was still running.) In the training
flats the best brains already score as the camera oracle and 1.7 above the sonar oracle with the same senses: there
the brains beat the classical robot. But the camera and sonar oracles are no ceilings; the whole ladder per flat,
with `oracle` and `oracle-seen`, is in exp87 and on [Ladder of knowledge](Ladder-of-knowledge).

To make the steps' errors smaller than the gaps (±0.6 on 64 arenas), steps 3, 4 and 3 with `--camera-near` (exp80)
are scored again on 1024 home arenas on pc2, in 16 parts of 64 run at once (`score --first`, commit 318a654):
`runs/exp78-1024/{sonar,camera,camera-near}-home-{0..15}.txt`.

**Stopped (2026-12-14)** after 22 h: the ladder is scored again under the net-energy score (exp88). Done by then:
`camera` 10 parts of 16 (640 arenas), 19.97 ± 0.19 (on 64 arenas 20.25 ± 0.58); `sonar` 1 part, 17.16 ± 0.72.
`camera-near` gave the very same files as `camera`, part for part: from commit b91b414 the oracle and the reflex left
every camera ray at the near limit out of their maps (`forage2d.wall_bound`), with `--camera-near` or without it.
Fixed in 582907f, with a test that `--camera-near` changes what their maps hold. So this rescoring's `camera` has the
real camera's blind zone, as have the camera oracles of exp83–85, 87 and 88 (every arm alike, so their comparisons
stand) and the first scoring of exp77's champions (restarted). The 64-arena `oracle-camera` runs started before
b91b414 and had the ideal camera (their files differ from `--camera-near`'s), so exp80's comparison stands.

With the reflex's senses even the classical robot scores as the brains do: the gap is mostly in the senses, not in
the brain. A camera as a range finder is worth about 2.2, knowing all the walls about 2.4 more. So better eyes are
the next step (exp77, exp80), with the real camera's limits.

## 79. Evolving the best flat brain on (2026-12-13, done: stopped)

**Question.** Has evolution in the flats stopped at exp73 seed 2 (18.69 in the home flat), or do 600 more
generations take it further?

**Why.** exp73 seed 2's tests still rose in its last generations (mean of the tests: 14.8 in generations 0–99, 16.2
in 400–499, 16.1 in 500–599): if it has not stopped, the cheapest gain is more of the same; if it has, the next gains
must come from what exp77 and exp78 find (the senses or the map).

**Setup.** exp73's command with `--init runs/exp73-flats-from-exp70-seed2/champion.npz --seed 5 --generations 600`,
on pc1: `runs/exp79-flats-from-exp73-s2`.

**Expected.** About 50 %: above exp73 s2 by more than 0.5 in the home flat (1024 arenas). Below that, evolution in
this world has stopped.

**Actual (home flat, 1024 arenas; pc1).** Not met: evolution in this world has stopped. 18.74 ± 0.20 nominal (robust
18.00), against exp73 s2's 18.69: 600 more generations added nothing. It looks at 57 % of the floor, 38 % within
10 min, as the other brains (81). In the training flats too: 15.96 ± 0.21 (robust 15.52) against 15.82. The next gains must come from elsewhere: the
senses (77, 80) or the method (82).

## 80. The real camera's blind zone (2026-12-13, stopped)

**Question.** The real camera cannot see the floor nearer than 0.43–0.63 m (Robot-sessions, "Wall camera session"):
does the camera as a range finder (exp77) still help the brain with that blind zone?

**Why.** exp77 asks what an ideal camera is worth; the robot's is not ideal, and a brain for the real robot must be
evolved with the camera it will have.

**Setup.** Commit b91b414. exp77's command plus `--camera-near` (a nearer wall reads as the blind zone's edge,
forage2d.WALL_NEAR), from exp70 seed 3's brain: seeds 1 and 2 on pc2 (12 threads), seed 3 on the Mac (6 threads):
`runs/exp80-flats-camera-near-seed{1,2,3}`. Alongside, exp78's ladder gets the same step for the oracle:
`oracle-camera --camera-near` (Mac, `runs/exp78/oracle-camera-near-*-64.txt`).

**Expected.** Within 0.5 of exp77's same seeds in the home flat (the blind zone is mostly covered by the sonar and
the map of what was seen before coming near); `oracle-camera --camera-near` within 0.5 of `oracle-camera`.

**Actual (oracle, 64 arenas).** `oracle-camera --camera-near` 20.51 ± 0.55 (robust 18.77) against
`oracle-camera` 20.25 ± 0.58 (robust 19.20) at home, and 15.92 ± 0.79 (robust 14.56) against 15.99 ± 0.81 in the
training flats: within 0.5 in both, as expected: the blind zone costs the oracle nothing measurable. (A bug later
made every camera blind near the robot; these runs were before it: exp78's stop note.)

**Actual (seed 3, Mac, gen 600, 1024 arenas).** Home 16.92 ± 0.19 (robust 16.81), training flats 14.41 ± 0.19
(robust 14.20): about 1.8 and 1.4 below exp73 s2 (18.69, 15.82).

**Stopped (2026-12-14)**: seeds 1 and 2 at generations 160 and 157, with exp77 (their training means are in exp77's
stop note).

**Actual (seeds 1 and 2 as stopped, home, 1024 arenas; pc2).** 16.91 ± 0.19 (robust 16.27) and 16.50 ± 0.19 (robust
16.44), about 2 below exp73 s2 (18.69). exp77's champions (generations 345 and 317) scored blind near the robot as
these, by the bug (the same as `--camera-near` gives: the camera's rays only build the map): 17.41 ± 0.19 and
16.75 ± 0.19 (`runs/<run>/score-1024-home-gen<N>-blind-near.txt`); with their own ideal camera (582907f) 17.67 ± 0.18
and 16.61 ± 0.19 (robust 17.23 and 16.30): +0.26 and −0.14, within the noise (± 0.27 on a difference). So not seeing
the floor near the robot costs these brains nothing measurable, as it cost the oracle nothing. The Expected's
comparison cannot be made fairly: exp77 had twice the generations. As they stand, exp80's seeds are 0.76 and 0.11
below exp77's.

## 81. How much of the flat the brains look at (2026-12-13, brains done)

**Question.** Do the evolved brains explore the flat, or only find a charger and stay by it? This is the starting
point for issue #40: first exploration when needed, then exploration whenever there is charge.

**Why.** The score (minutes lived minus touching) does not reward curiosity. Before we add an exploration term to the
fitness, we need to know where the brains are now on a measure of it.

**Measure.** Commit b109ea0: `score` now also prints:

- **seen**: the share of the floor the camera has ever seen;
- **fresh**: the share seen within the last 10 min.

Both are taken at the end of the episode and averaged over the episodes. The floor is what the robot's centre can
reach from its start. The camera's view is 15 rays across its field, up to 2 m, stopped by walls. The measure is
computed only in `score`, not in evolution.

**Setup.**

- pc2: `score runs/<run>/champion.npz --life 600 --episodes 256` in the home flat. This covers exp73 seeds 1, 3, 4 and
  exp76 seeds 1–3 (pueue 154–159).
- The oracles later: exp78's 1024-arena parts started before the measure existed.

**First number.** exp73 s1, 16 episodes: 56 % seen, 39 % fresh.

**Expected.** Brains: seen 50–65 %, fresh 30–45 %, close to each other. The oracles explore only when they know no
lit charger, so they are not much higher.

**Actual, brains (pc2, 256 arenas, home flat, nominal).** As expected: all the brains are alike. They see about half
the floor, a third of it within the last 10 min. Exploring does not follow the score: exp76 s3 scores lowest and sees
the most.

| Brain | Score | Seen | Fresh |
|---|---|---|---|
| exp73 s1 | 17.73 ± 0.41 | 56 % | 37 % |
| exp73 s3 | 17.76 ± 0.38 | 53 % | 34 % |
| exp73 s4 | 17.58 ± 0.37 | 55 % | 35 % |
| exp76 s1 | 17.13 ± 0.39 | 50 % | 31 % |
| exp76 s2 | 17.67 ± 0.41 | 57 % | 36 % |
| exp76 s3 | 16.74 ± 0.42 | 58 % | 39 % |

Next: the oracles, and the explorer oracle (issue #40), by the same measure.

## 82. Recurrent PPO against CMA-ES (2026-12-13, stopped early: PPO ahead from scratch)

**Question.** Does a gradient method that values each decision (recurrent PPO) train the reflex better than CMA-ES?
CMA-ES gets one number per candidate for 8 episodes of 30 min (issue #41).

**Why.** CMA-ES is a noisy gradient estimate from random changes of all the weights at once. It stays near its start.
PPO tries other actions in single situations and keeps those that pay, so it might also go beyond a teacher.

**Setup.** Commit 39c4bd1, `spider.ppo`:

- The same reflex brain (exported exactly: with learning rate 0 the score equals the start's).
- The same world (exp73's flags, `worlds/train`) and the same reward. Each decision's reward is the score's growth,
  and the rewards sum to the fitness.
- A GRU critic, not exported. The forgetting parameters stay fixed.

An equal budget: exp73's 600 generations are about 553 million decisions, as are PPO's 1200 iterations of 256 arenas.
PPO is about 1.5× slower per decision. pc2, 12 threads each:

- `runs/exp82-ppo-from-exp73-s2-seed1`: PPO from exp73 s2's brain (`--warmup 5`). Control: exp79, CMA-ES from the
  same brain for 600 generations.
- `runs/exp82-ppo-scratch-seed1`: PPO from scratch (small random weights).
- `runs/exp82-cmaes-scratch-seed1`: CMA-ES from scratch (zero weights, sigma 0.5), exp73's command without `--init`.

Judged by `score` on 1024 arenas, home and train flats, and by the score against decisions (`fitness.csv`).

**Expected.** About 40 %: PPO from exp73 s2 beats exp79 by more than 0.5. From scratch, PPO is above CMA-ES at equal
decisions.

A note on the champions' stored tests: they are the best of about 60 noisy 16-seed tests, so they read about 2 too
high. exp73 s1's stored test is 17.18; its tests in the last 400 generations average 15.4 ± 1.0. Only `score` on many
arenas compares brains.

**Stopped early (2026-12-14).** At their pace (PPO 660–1024 s an iteration on the shared pc2) the runs needed 8–13 more
days, under the awake score that exp89 replaces. Interim, on the training episodes (not `score`):

| Run | Start | When stopped | Decisions |
|---|---|---|---|
| PPO from scratch | 3.1 (iterations 0–4) | 7.1 (iterations 75–84) | 39 M |
| CMA-ES from scratch (the population's mean) | 0.2 (generations 0–9) | 5.3 (generations 133–142) | about 132 M |
| PPO from exp73 s2 | 14.1 (iterations 0–4) | 14.5 (iterations 48–57); tests 14.7–15.0 | 27 M |

From scratch PPO is ahead with less than a third of the decisions (and in less time). The two numbers are not quite the
same measure: PPO's return is one stochastic policy's, CMA-ES's mean is over candidates spread by sigma 0.5. From
exp73 s2's brain PPO has not risen in its first 5 % (CMA-ES from that brain, exp79, did not rise in 600 generations).
If CMA-ES stalls under the net-energy score, PPO is the method to try there. The runs continue where they stopped if
queued again (PPO from its `ppo.pt`, CMA-ES from its last generation).

## 83. Does exploring pay when charged? The explorer oracle (2026-12-13, stopped: answered by exp84 and exp87)

**Question.** Does the world already reward exploring whenever the robot has charge, not only when it knows no lit
charger (issue #40)? If yes, evolution just does not find it, and a fitness bonus is only scaffolding. If no, a bonus
would be invented: make the world nearer to reality instead.

**Why.** The brains look at about half the floor (81), and the score does not follow how much they look. A rat
explores whenever it can; we must know whether our world makes that pay before training for it.

**Setup.** Commit f3552b7 (`spider/oracle.py`), three arms per sense (camera, sonar; the camera blind near the robot
as the real one, by a bug: exp78's stop note):

- **normal**: the oracle of exp78.
- **settled**: the control. It lies down on a plate at once below 60 % charge, and forgets a known charger whose tag it
  should see but does not. It explores only when it knows no reachable plate, as the normal oracle.
- **explorer**: the same, but above 60 % it explores, preferring unseen places and places not seen for 10 min. Its
  only difference from settled is exploring.

exp78's flags, home flat, 256 arenas (4 parts of 64 with `--first`); camera on pc2 (pueue group `oracle`, after
exp78's parts), sonar on pc1 (group `oracle`, 8 at once):
`runs/exp83/{camera,sonar}{,-settled,-explorer}-home-{0..3}.txt`.

**Smoke test** (camera, 4 arenas, nominal): normal 18.50, settled 22.72, explorer 19.54; fresh 53, 61, 88 %. The
explorer sleeps about 120 s more (walking drains the battery), and the score counts only awake time.

**Expected.** Explorer below settled by more than 1 (exploring costs charge and sleep; with `--reserve 0.5` a charger
seldom goes dark while the robot is near it). Settled above normal by more than 1.

**Stopped (2026-12-14).** Answered under the awake score by exp84 (camera, home) and exp87 (flats 2, 4, 5): exploring
when charged does not pay. Under the net-energy score it is asked again in exp88. The camera arms (pc2) never
started. The sonar arms (pc1) got this far, 256 home arenas, nominal: normal 17.13 ± 0.33 (robust 14.50 on 64),
settled 19.59 ± 0.31; the explorer had not finished a part. Settled above normal by 2.5, as expected.

## 84. Cheap probes: why the explorer loses (2026-12-13, done: exploring when charged does not pay)

**Question.** In exp83's smoke test the explorer lost to the settled oracle by 3. Is that real, and why: exploring
itself, the explorer's naive rule, or a world where chargers seldom go dark?

**Why.** Each answer points elsewhere:

- exploring itself: the world does not reward it;
- the rule: a better explorer is needed;
- the world: make it nearer to reality.

Each answer costs about half an hour on pc2.

**Setup.** Commit f3552b7, exp83's flags, the camera (blind near the robot, as in exp83), 64 home arenas in 8 parts
of 8 (pc2 pueue group `probe`, 24 at once). Combined by `python -m spider.score_parts runs/exp84/*.txt` (commit 4f9ba01).

- `settled` and `explorer`, `--reserve 0.5`: is the smoke test's gap real?
- `explorer-80`: explores only above 80 % charge, not 60 %. Is the rule the problem?
- `settled-r025` and `explorer-r025`, `--reserve 0.25`: the chargers go dark twice as often. Does exploring then pay?

**Expected.**

- Explorer below settled by more than 1: 60 %.
- explorer-80 between them, within 1 of settled: 50 %.
- At reserve 0.25 the gap shrinks below 1 or reverses: 40 %.

**Actual (all 8 parts).**

| Arm | Score | Robust | Lived | Awake | Asleep | Fresh |
|---|---|---|---|---|---|---|
| settled | 21.17 ± 0.40 | 20.73 | 1678 s | 1314 s | 364 s | 58 % |
| explorer | 19.44 ± 0.34 | 16.84 | 1688 s | 1252 s | 436 s | 88 % |
| explorer-80 | 18.89 ± 0.32 | 17.00 | 1680 s | 1226 s | 454 s | 83 % |
| settled-r025 | 8.96 ± 0.24 | 8.27 | 702 s | 580 s | 122 s | 72 % |
| explorer-r025 | 8.33 ± 0.16 | 7.49 | 659 s | 539 s | 120 s | 79 % |

- Explorer below settled by 1.7: as expected (60 %). In the nominal world it lives as long as settled and loses
  only by sleeping 70 s more, which the score does not count. In the robust world (the body moves with errors) it lives 180 s
  less: exploring there costs lives.
- explorer-80 is not nearer settled but lower still: the 60 % threshold is not the problem (50 % missed).
- At reserve 0.25 both oracles die after about 11 min: the world, not exploring, decides. The gap (0.6) is below 1,
  but only because both fail (40 %, met in form, not in sense).

**Lessons.**

- In this world, exploring when charged neither saves lives nor pays in the score; it only sleeps more. A brain that
  stays near known chargers is right for the score we give it.
- The cost is the extra sleep. Whether sleep should count as lived time is a question about the goal (#40), not one
  this experiment answers.
- Reserve 0.25 is too harsh even for the oracle; the world for later experiments stays at 0.5.

## 85. Does exploring pay in other flats? (2026-12-14, stopped at 7 of 8 parts: it does not pay there either)

**Question.** In exp84's home flat the explorer lives as long as the settled oracle and loses only by sleeping more.
Do the training flats, which differ from home, change this?

**Why.** In the home flat a settled oracle may already know enough chargers. In other flats, knowing more of the flat
may decide whether the robot reaches a lit charger in time.

**Setup.** As exp84's `settled` and `explorer` arms (the camera blind near the robot), but `SPIDER_FLAT=worlds/train`
(9 flats). 64 arenas in 8 parts of 8, pc2 pueue group `probe`, after exp84: `runs/exp85/{settled,explorer}-{0..7}.txt`.

**Expected.**

- Explorer lives at least 30 s longer than settled: 35 %.
- Explorer's score still below settled by more than 1: 60 %.

**Actual (stopped 2026-12-14 at 7 of 8 parts, 56 arenas; robust 3–4 parts).**

| Arm | Score | Robust | Lived | Awake | Asleep | Fresh |
|---|---|---|---|---|---|---|
| settled | 17.09 ± 0.84 | 15.74 | 1352 s | 1065 s | 287 s | 54 % |
| explorer | 15.22 ± 0.78 | 13.95 | 1314 s | 998 s | 316 s | 73 % |

- Explorer lives 38 s less, not 30 s more: not met (35 %).
- Its score is 1.9 below settled: met (60 %).

In the training flats, as at home, exploring when charged does not pay under the awake score. The last part was not
needed for that; the question is asked again under the net-energy score (exp88).

## 86. Why the training flats score lower than home (2026-12-14, done)

**Question.** The oracles and the brains score 3–4 lower in the training flats than at home, though the flats look
alike. Why?

**Setup.** exp79's brain, 256 arenas in each flat alone (Mac): `runs/exp86/brain-{flat,train-1..9}.txt`.

**Actual.**

| Flat | Area | Rooms | Score | Lived |
|---|---|---|---|---|
| train 2 | 43.5 m² | 4 | 19.69 | 1480 s |
| home | 51.7 m² | 5 | 18.34 | 1334 s |
| train 9 | 53.7 m² | 4 | 18.23 | 1335 s |
| train 8 | 56.2 m² | 4 | 17.35 | 1271 s |
| train 1 | 61.0 m² | 5 | 17.37 | 1268 s |
| train 6 | 61.8 m² | 5 | 17.49 | 1265 s |
| train 7 | 69.7 m² | 7 | 14.15 | 1008 s |
| train 3 | 78.0 m² | 7 | 14.32 | 1049 s |
| train 4 | 97.1 m² | 10 | 11.89 | 847 s |
| train 5 | 143.8 m² | 13 | 11.34 | 808 s |

(± 0.4 each.) The score falls with the flat's size and its rooms. Likely because every flat has the same 2 chargers
(forage2d.FOODS): in a big flat they are farther and behind more doors. Home scores as the training flats of its
size. The training flats' mean (15.76) is lower because 4 of the 9 are much larger (70–144 m²). Nothing is wrong; but the mean over the training
flats mixes worlds of very different difficulty, so compare brains in the same flats only.

## 87. The oracle in small and big flats (2026-12-14, done: exploring pays in no flat)

**Question.** In the training flats the camera oracle scores no more than the brain (exp78), though it explores and
the brain does not. Does exploring pay in small flats and not in big ones, and why does the oracle lose its lead?

**Setup.** As exp84's arms (`oracle-camera`, `-settled`, `-explorer`, camera blind near the robot as there, reserve
0.5) in one flat each: train 2 (44 m²), 4 (97 m²) and 5 (144 m²), 16 arenas each (2 parts of 8; Mac, pueue group
`flats`): `runs/exp87/camera{,-settled,-explorer}-{2,4,5}-{0,1}.txt`. The brain's scores there are exp86's. Added
after the user's remark that an oracle must be a ceiling: `oracle` (knows everything) and `oracle-seen` (knows the
walls) in the same flats, `runs/exp87/{oracle,oracle-seen}-{2,4,5}-{0,1}.txt`. If even `oracle` scores below the brain
in a flat, the oracles' planning, not their knowledge, is weak there, and the ladder (exp78) must be read with that in
mind.
Later `oracle-sonar` too, to have the whole ladder per flat: `runs/exp87/sonar-{2,4,5}-{0,1}.txt`. Then `oracle-sonar-map` (`oracle-sonar` planning on the brain's own map, built by the brain's code; commit
aeb0cc0) in flats 2, 4, 5 and the home flat (`worlds/flat.json`): `runs/exp87/sonar-map-{2,4,5,home}-{0,1}.txt`.

**Expected.**

- The oracle above the brain by 2 or more in flat 2, within 1 in flats 4 and 5: 50 %.
- Settled above explorer in every flat (exploring when charged pays nowhere): 60 %.
- `oracle` above the brain by 3 or more in every flat: 70 %.

**Actual so far.** The ladder per flat, with every oracle, is now on its own page: [Ladder of knowledge](Ladder-of-knowledge).

`oracle` lives all 30 min in every flat: for one that knows where the chargers are, a flat's size costs nothing. That
does not show the world is not too harsh: no robot knows the chargers on its first day. The brain, starting every
episode afresh, is a newcomer like `oracle-camera` (knows only what it sensed); `oracle-seen` (knows the walls,
must find the chargers, which go dark) is like a resident. Both are hand-written, not optimal: if they die, their
planning may be at fault, not the world. `oracle-seen` lives only 20 of 30 min in flat 4. Whether a better explorer
would survive there, or a big flat with two chargers is too harsh for a newcomer, is still open. Not knowing where the
chargers are costs 8.5 in flat 4, and there the camera oracle is no better than the brain. In flat 2 the camera
oracle's arms: settled 22.03, explorer 17.95 (it sleeps 441 s, not 312 s): exploring when charged does not pay in a
small flat either.

The camera oracle's arms in flats 4 and 5 were stopped on 2026-12-14 with their nominal halves done (16 arenas;
exploring is asked again under the net-energy score, exp88): settled 11.98 ± 1.72 and 10.74 ± 1.25, explorer
10.35 ± 1.59 and 9.38 ± 0.78. Settled is above explorer in both, within the noise. The plain camera oracle finished:
8.97 ± 0.88 in flat 4, 11.51 ± 1.05 in flat 5.

How the brain's map and `oracle-sonar`'s differ, and the step between them (`oracle-sonar-map`): see [Ladder of knowledge](Ladder-of-knowledge).

**Result.** The last cell, `oracle-sonar-map` in flat 5: 7.54 ± 0.86, 1.6 below `oracle-sonar` (9.16 ± 1.09) and 3.8
below the brain (11.34). Against the Expected:

- The camera oracle above the brain by 2 or more in flat 2, within 1 in flats 4 and 5: settled yes (+2.3; +0.1 and
  −0.6), the plain one not in flat 4 (8.97, 2.9 below).
- Settled above explorer in every flat: yes, in flats 4 and 5 within the noise.
- `oracle` above the brain by 3 or more in every flat: yes, by 5.2 in flat 2 and by 12.7 and 13.2 in flats 4 and 5.

So exploring when charged pays in no flat, and in the big flats the camera oracle loses its lead because there the
chargers are what it must find: `oracle`, knowing them, lives all 30 min in every flat, `oracle-seen` 20 and 14 min
in flats 4 and 5.

## 88. The net-energy score: does it rank the robots as it should? (2026-12-14, running)

**Question.** Under the net-energy score of
[#45](https://github.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/issues/45) (energy taken from the chargers minus
energy spent, in batteries), do the robots rank as #45 predicts: oracle > explorer > settled > camp > still ≈ lie, with
the exp79 brain between still and settled? Does lying on one charger for good (camping) pay, and do weak chargers stop
it paying? (E1 and E1b of #45.)

**Why.** Before evolving under the new score (exp89), check that it pays for what we want: harvesting several chargers
more than camping on one, and camping more than doing nothing. If camping were near the best, evolution would settle on
it.

**Setup.** `--fitness energy` (commit 86514be):

- Charging goes on when the battery is full; what the battery cannot hold goes to an unbounded store, the energy given
  to offspring. Score = offspring + the battery's gain over the episode, less 0.001 battery a second touching and 0.1 a
  blow at full speed (the old prices at 1 point = 1 min awake = 0.1 battery).
- The oracles harvest: they sleep on a charger till it goes dark, then walk to the nearest lit charger they know.
  Knowing none lit, `oracle` sleeps where it is; the others, which know only the chargers they have seen, explore. The
  explorer also explores whenever its battery is above 0.6, and sleeps on the lit chargers it passes.
- `oracle-camp` walks to the nearest charger and lies there for good; it charges again whenever the charger relights.
- `still` (stands awake till its battery is empty) and `lie` (lies down at once anywhere) are computed: −B₀ and
  −min(B₀, 0.9), B₀ the battery at the start.

Arms: still, lie, camp, `oracle`, `oracle-seen` and the exp79 brain in flats train 2, 4, 5 and home; `oracle-camera-settled`
and `-explorer` in flat 2 and home first (1–7 h a part). 16 arenas each (the brain and camp in one part, the others in
2 parts of 8), the flags of exp87 plus `--fitness energy` (the camera arms blind near the robot, as there). E1b:
camp, `oracle` and the brain again with weak chargers, `--refill 1200 2400` (600–1200 s now). Mac, pueue group `energy`:
`runs/exp88/{brain,camp,oracle,oracle-seen,camera-settled,camera-explorer}-{2,4,5,home}-{0,1}.txt`, and `weak-…` for
E1b; combined with `python -m spider.score_parts`.

**Pre-check** (flat 2, 2–4 arenas): `oracle` +2.30, camp +0.29, the brain −0.66, still −0.79. The brain dies in 3
episodes of 4: it was evolved to stay awake, and dying late cost it little. The old score's numbers are unchanged, bit
for bit.

**Expected.**

- `oracle` > camp > the brain in every flat: 80 %.
- Camp above 0 in every flat (camping pays today; #45's Monte Carlo: +0.34, 5–95 % −0.06…+0.75, without the walk): 65 %.
- The brain above still in every flat: 50 %.
- The explorer above settled in flat 2 and home: 55 %.
- E1b: camp below 0 in every flat (#45: −0.19), and `oracle` above camp by 1 or more: 70 %.

**Moved and widened (2026-12-14, 18:40).** pc2 was freed (exp77, 78, 80, 82, 83 and 85 stopped), so every arm but the
brain and camp runs there in 2 parts of 8 (pueue groups `oracle` and `probe`). The whole ladder is now scored under
this score in all four flats: `oracle-camera` (plain), `oracle-sonar` and `oracle-sonar-map` are added, and the
camera's settled and explorer arms run in flats 4 and 5 too: `runs/exp88/{camera,sonar,sonar-map}-…`. The results go
to [Ladder of knowledge](Ladder-of-knowledge).

**First results (16 arenas, nominal; the table is on [Ladder of knowledge](Ladder-of-knowledge)).** `oracle`
+2.56 ± 0.15 in flat 2, +2.59 ± 0.11 at home (it took 4.8 batteries from the chargers and gave 2.5 to offspring) and
+1.91 ± 0.14 in flat 4 (8 arenas so far). Camp +0.40 ± 0.05 in flat 2, +0.37 ± 0.06 at home and +0.19 ± 0.05 in flat 4,
above 0 as #45 predicted (+0.34). The brain: −0.59 ± 0.06 in flat 2, −0.67 ± 0.07 at home, −0.85 ± 0.05 in flat 4,
−0.88 ± 0.07 in flat 5. Still −0.81 and lie −0.80 (± 0.03) everywhere: they depend only on the arenas' starting
batteries. The brain never fills its battery (0.00 to offspring): it was evolved to stay awake. It is above still in
flat 2 and home, but not in the big flats, where it lives 13–15 of 30 min.

E1b, weak chargers: camp −0.16 ± 0.04 in flat 2 and −0.21 ± 0.04 at home, below 0 as #45 predicted (−0.19); `oracle`
+1.12 ± 0.10 in flat 2, +1.11 ± 0.06 at home, +0.71 ± 0.09 in flat 4, so far above camp by 1.3. The brain scores as
still: −0.82 ± 0.05, −0.83 ± 0.03, −0.87 ± 0.04, −0.88 ± 0.05 in flats 2, home, 4, 5.

**More results (19:40).** `oracle` +1.99 ± 0.10 in flat 4 and +1.72 ± 0.11 in flat 5, camp +0.30 ± 0.06 in flat 5:
`oracle` > camp > the brain in every flat. `oracle-seen` (every wall, only the chargers it has seen) +0.16 ± 0.15 in
flat 2 and +0.13 ± 0.11 at home, below camp: knowing no lit charger, it explores (awake 945 s, `oracle` 470) and dies
in 10 of 16 episodes in flat 2 and 13 of 16 at home. Camp, which waits on its charger till it relights, never dies; so
this step of the ladder measures `oracle-seen`'s policy more than its knowledge. E1b: weak camp
−0.37 ± 0.03 in flat 4 and −0.24 ± 0.03 in flat 5, below 0 in every flat as #45 predicted; weak `oracle` +0.71 ± 0.09
and +0.61 ± 0.07 there, above camp by 1.08 in flat 4 but only 0.85 in flat 5.

**Seen-only arms cancelled (2026-12-14).** Knowing no lit charger, the seen-only oracles explored and mostly died, so
their scores measured that policy (exp90's first references,
[#46](https://github.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/issues/46)). Their 39 unfinished tasks
(`oracle-camera`, `-settled`, `-explorer`, `oracle-sonar` and `oracle-sonar-map` at home and in flats 4 and 5; 25
of them part-done) were cancelled, and all the seen-only arms are rescored with an oracle that waits (exp91). The
finished cells under the old policy, 16 arenas each: `oracle-seen` as above; `oracle-camera` −0.01 ± 0.15 at home and
+0.03 ± 0.12 in flat 2; in flat 2 settled +0.07 ± 0.14, explorer −0.56 ± 0.10, `oracle-sonar` −0.40 ± 0.10,
`oracle-sonar-map` −0.81 ± 0.07.

## 89. Evolving under the net-energy score (2026-12-14, done: it camps)

**Question.** Evolved from exp79's brain under the net-energy score, does the brain learn to harvest (sleep on a
charger till it goes dark, then go to another lit one), or does it only stop dying, or settle on camping? (E2 of #45.)

**Why.** Under the awake score more generations added nothing (exp79): that score has a ceiling of about 25 of 30 min,
and exploring lost (exp84, exp87). The energy score has no ceiling below the world's supply, and a charger found is
worth its energy. Trained and judged by the same score.

**Setup.** exp79's command (training flats, 1800 s, life 600, reserve 0.5, population 64, 8 episodes, sigma 0.03, 600
generations, 8 threads) with `--init runs/exp79-flats-from-exp73-s2/champion.npz --fitness energy --seed 6`; pc2,
`runs/exp89-energy-from-exp79`. The champion is then scored as exp88's arms. If it settles on camping, exp89b: the same
with weak chargers (`--refill 1200 2400`), where camping loses.

**Expected.**

- The champion above camp in flat 2 and home: 55 %.
- It harvests: at least 1 battery to offspring per episode in flat 2: 35 %.
- It camps: asleep more than 25 of 30 min, under 0.5 to offspring: 30 %.
- It stops dying: lives the whole episode in 90 % of them in flat 2: 60 %.

**exp89b started at once (2026-12-14).** With pc1 free, the weak-charger run does not wait for exp89's outcome:
exp89's command with `--refill 1200 2400`, seed 6, on pc1 (8 threads): `runs/exp89b-energy-weak-from-exp79`. This is
the harder case: no charger alone keeps the robot going (camping: −0.19 by #45's Monte Carlo), but harvesting them
all does (bound +2.48).

**Expected (exp89b).**

- The champion above weak camp in flat 2 and home: 35 %.
- Above still in every flat: 50 %.

**First results (2026-12-14, 20:10).** Both runs have learnt to camp. Their population's means
(`spider/population_mean.py`: `runs/exp89-mean-gen39`, `runs/exp89b-mean-gen120`), scored as exp88's arms (16 arenas
a flat, `runs/exp89/`; all four flats are on [Ladder of knowledge](Ladder-of-knowledge)):

- exp89 at generation 39: +0.17 ± 0.15 in flat 2 and +0.30 ± 0.05 at home, from exp79's −0.59 and −0.67 (camp +0.40
  and +0.37). It walks to a charger and sleeps on it: awake 47–51 s of 1800, 1.1–1.2 sleeps, 4.1–4.4 meals (camp:
  awake 11–17 s, 4.5–4.6 meals), 0.24–0.26 batteries to offspring; it lives the whole episode in 94 % and 100 % of
  them. In flats 4 and 5 it scores −0.32 and −0.18 (camp +0.19, +0.30): there it finds no charger in 31 % and 19 % of
  the episodes, while camp knows where the nearest is. In training it still climbs: the generation's best +0.24 and
  +0.26 at generations 40–41, from +0.04 to +0.16 before.
- exp89b at generation 120: −0.37 ± 0.17 in flat 2 and −0.24 ± 0.04 at home (weak camp −0.16 and −0.21, exp79's
  brain −0.82 and −0.83), −0.63 and −0.46 in flats 4 and 5 (weak camp −0.37 and −0.24). The same camping: awake
  44–46 s, 2.5–2.8 meals in flat 2 and home. In training the population's mean has stood at about −0.5 since
  generation 40, and sigma has fallen from 0.04 to 0.015.

Against the Expected (the means standing in for the champion): above camp in flat 2 and home: not yet (exp89), no
(exp89b); harvests: no (0.26 to offspring in flat 2); camps: yes (asleep 29 of 30 min); stops dying in flat 2: yes
(94 %); exp89b above still in every flat: yes.

**What it says so far.** The chargers' setting did not decide what was learnt: under both, the nearest way to stop
dying, camping, came first. Under nominal chargers camping gains for good, and every policy measured so far that
knows only the chargers it has seen does worse in flat 2 (`oracle-seen` +0.16, `oracle-camera` +0.04, settled +0.12):
camping may well be the best a newcomer can do there, and the score rightly does not push the brain off it. With weak
chargers camping loses, yet evolution stands at it too: probably no single small step away from it (getting up when
the charger goes dark, finding another, remembering it) pays by itself. So the weak setting states the goal better
(one charger alone does not keep the robot going), but neither setting gets the brain past camping by itself. exp89
goes on (passing camp's +0.4 would take harvesting); exp89b goes on to generation 600, as pc1 has nothing else to run.

**Next step (agreed 2026-12-14: exp90).** A robot that has lived in a flat for days knows where its chargers are
(walls and chargers do not move), though not which are lit; a 30-min episode in an unknown flat is only its first
day. Start the episodes with the chargers in the brain's map, under weak chargers: if the brain then learns to go to
another charger when its own goes dark, the missing piece is the knowledge, and the starting map can be taken away
step by step (a removable knob, as sleeping anywhere was).

**exp89b stopped (2026-12-14, 20:20)** at generation 160, to free pc1 for exp90: in training the best −0.26, the
mean −0.48, sigma 0.012 (about 40 s a generation). Its `es.pkl` is kept, so it can go on.

**exp89 at generation 284 (2026-12-14, 23:50).** The population's mean (`runs/exp89-mean-gen284`), scored as before:
+0.29 ± 0.05 at home, +0.31 ± 0.09 in flat 2, −0.54 ± 0.15 and −0.23 ± 0.17 in flats 4 and 5 (at generation 39:
+0.30, +0.17, −0.32, −0.18; camp +0.37, +0.40, +0.19, +0.30). It still camps: at home and in flat 2 it eats 4.2–4.3
times an episode at 0.9–1.0 different chargers (counted since commit 7ece436; camp 1.0), sleeps 1.0–1.2 times and is
awake 34–46 s. In flats 4 and 5 it touches walls for 228–249 s and lives the whole episode in 62 % and 88 % of them.
In training the generation's mean, averaged over 20 generations, has stood at about −0.05 since generation 40
(−0.04 at 40–59, −0.06 at 298–317).

**exp89 done (2026-12-15)** at generation 599 (600 generations). The population's mean (`runs/exp89-mean-gen599`),
scored as before: +0.24 ± 0.06 at home, +0.28 ± 0.12 in flat 2, −0.29 ± 0.13 and −0.17 ± 0.16 in flats 4 and 5 (at
generation 284: +0.29, +0.31, −0.54, −0.23; camp +0.37, +0.40, +0.19, +0.30). Still a camper: at home and in flat 2 it
eats 4.5 and 5.1 times at 1.0 and 1.1 different chargers, awake 87 and 84 s, 0.19 and 0.29 batteries to offspring; in
flats 4 and 5 it lives the whole episode in 75 % of them (62 % and 88 % at 284) and touches walls for 114–121 s (228–249
s). The generation's mean in training, averaged over 20 generations, was −0.03 to −0.05 at generations 400–419, 500–519
and 580–599. Against the Expected (the mean for the champion): above camp in flat 2 and home: no; it harvests: no (0.29
to offspring in flat 2); it camps: yes (asleep 27–29 of 30 min at home and in flat 2); it stops dying in flat 2: yes (94
%). Lesson: 600 generations under nominal chargers settled on camping and never left it, as exp89's first results
foresaw; the later runs (exp90, exp93) give the brain the chargers' places instead.

## 90. The resident: the chargers known from the start (2026-12-14, done: begins to harvest)

**Question.** Knowing from the start where every charger is (not which are lit), under weak chargers, does the brain
learn to harvest (get up when its charger goes dark and walk to another) instead of camping?

**Why.** exp89 and exp89b camp. With weak chargers camping loses, yet evolution stands at it: finding another charger
first takes exploring, which has not paid in any experiment (exp84, exp85, exp87), so no small step away from camping
pays by itself. A robot that has lived in a flat for days knows where its chargers are, so the knowledge is real for a
resident, and it is a removable knob ([Lessons](Lessons) 23): if the brain harvests with it, the knob is lowered as
the population allows (Lessons 21,
[#20](https://github.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/issues/20)), towards the newcomer. Starting
near the goal and moving the start away step by step is Reverse Curriculum Generation
([Florensa et al. 2017](https://arxiv.org/abs/1707.05300)). The brain's memory already does the rest: a charger it is
charging from, or finds dark, is gone for a while, and its target input then points to the nearest other one it
knows.

**Setup.** `--know-chargers P` (commit 2a7a7b4): each arena draws which chargers the robot knows from the start, each
with chance P. The brain's memory holds their plates (where, and which way they face) from its first decision, as if
it had seen them; the seen-only oracles start knowing them. Neither knows which are lit.

- exp90: exp89b's command (weak chargers, `--refill 1200 2400`, from exp79's champion, seed 6) with
  `--know-chargers 1`; pc2, `runs/exp90-known-chargers-weak-from-exp79`. It differs from exp89b only by the knob.
- exp90 s7: the same with seed 7 on pc1, `runs/exp90-s7-known-chargers-weak-from-exp79`.
- References, under weak chargers with `--know-chargers 1`, 16 arenas in each of the four flats (`runs/exp90/`):
  `oracle-seen` (the resident: it knows every wall too) and `oracle-sonar` (only the walls its sonar has felt: the
  brain's senses). Both are on [Ladder of knowledge](Ladder-of-knowledge).
- The brain (its population's mean, as in exp89) is scored as exp88's arms, with the knob (as trained) and without
  it.

**Expected.** Weak camp scores −0.21, −0.16, −0.37 and −0.24 at home and in flats 2, 4 and 5; `oracle`, which also
knows which chargers are lit, +1.1, +1.1, +0.7 and +0.6.

- The resident `oracle-seen` above weak camp in every flat: 80 %.
- `oracle-sonar` with the chargers known above weak camp at home and in flat 2: 65 %.
- By generation 150, exp90 with the knob above weak camp at home and in flat 2: 40 %.
- It harvests: takes at least 1.1 batteries an episode from the chargers in flat 2 (weak camp 0.77): 45 %.
- Both seeds end the same way (both harvest or both camp): 70 %.
- Without the knob it does no better than exp89b in flat 2 (within 0.15): 60 %.

A risk for the references, noticed after the launch: a seen-only oracle that knows no lit charger explores, and
`oracle-seen` dies so in every episode in flats 4 and 5 (−0.53 and −0.71 under nominal chargers, exp88). Once all
their chargers are dark the residents may do the same, and then say more about that policy than about the knowledge.

**First references** (2026-12-14: `oracle-seen` at home and in flat 2; the rest running). The risk came true: the
resident `oracle-seen` dies in every episode, at about 10 of 30 min, and scores +0.03 ± 0.04 at home and
−0.04 ± 0.06 in flat 2. It eats from each of the four chargers once (4 meals; 1.5 batteries taken, 0.9 of them to the
offspring), then, all of them dark, explores (it looks at the whole floor) till its battery is empty. That is above
weak camp (−0.21, −0.16) but far below `oracle` (+1.11, +1.12), which sleeps till a charger relights. So the
residents measure the seen-only oracles' policy (explore when no charger it knows is lit), not what knowing the
chargers is worth. [#46](https://github.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/issues/46) proposes an
oracle that waits for a dark charger instead, and rescoring the energy rows with it. The other 24 reference tasks
(the resident in flats 4 and 5, `oracle-sonar` everywhere) were paused: beside them and exp88's scores, 65 in all,
exp90 on pc2 took 270 s a generation instead of 27 s ([Computing on PCs](Computing-on-PCs), "Cores"). Then they were
cancelled: both references are rescored with #46's waiting oracle in exp91.

If it camps all the same, the knowledge was not the missing piece; next would be a fair teacher to imitate
([#42](https://github.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/issues/42)).

**The brain at generations 118 and 161 (2026-12-14, 22:15).** The population's means (`runs/exp90-mean-gen118`,
`runs/exp90-s7-mean-gen161`) scored as exp89's, under weak chargers, with the knob (as trained) and without it
(`--know-chargers 0`); Mac, `runs/exp90/`, 16 arenas each:

| | Home | Flat 2 | Flat 4 | Flat 5 |
|---|---|---|---|---|
| exp90, generation 118, with the knob | −0.14 ± 0.06 | −0.24 ± 0.14 | −0.34 ± 0.07 | −0.42 ± 0.12 |
| exp90, generation 118, without it | −0.36 ± 0.08 | −0.36 ± 0.15 | −0.82 ± 0.09 | −0.83 ± 0.12 |
| exp90 s7, generation 161, with the knob | −0.22 ± 0.06 | −0.28 ± 0.13 | −0.65 ± 0.17 | −0.62 ± 0.14 |
| exp90 s7, generation 161, without it | −0.50 ± 0.13 | −0.47 ± 0.13 | −0.67 ± 0.11 | −0.70 ± 0.12 |
| weak camp (exp88) | −0.21 ± 0.04 | −0.16 ± 0.04 | −0.37 ± 0.03 | −0.24 ± 0.03 |
| exp89b, generation 120 (no knob) | −0.24 ± 0.04 | −0.37 ± 0.17 | −0.63 ± 0.10 | −0.46 ± 0.09 |

Both seeds still camp (too strong, as a count added later showed: see generations 233 and 319 below). With the knob,
at home and in flat 2 they are awake 43–68 s of 1800, sleep 3.3–3.7 times and take 0.83–0.88 batteries from the
chargers (weak camp 0.77), and they live every episode. The knob helps them find a charger: in flats 4 and 5 they
take 0.69–0.92 with it and 0.37–0.44 without it. Without it they score as exp89b or lower: trained knowing the
chargers, they rely on it. In training at generations 117 and 159: best −0.17 and −0.23, the mean −0.48 and −0.41
(exp89b at 160: −0.26 and −0.48).

Against the Expected: above weak camp at home and in flat 2: no (s7 at 161: −0.22 and −0.28; the other seed at 118:
−0.14 and −0.24, against −0.21 and −0.16). It harvests (1.1 batteries or more from the chargers in flat 2): no (0.88,
0.84). Without the knob no better than exp89b in flat 2: yes (−0.36, −0.47, against −0.37). Both seeds the same way:
so far yes, both camp. The references are rescored in exp91; its pre-check has the waiting resident at +1.24 at home,
so knowing the chargers is worth much, and the brain does not use it. Both runs go on.

**The brain at generations 233 and 319 (2026-12-15, 00:30).** The population's means (`runs/exp90-mean-gen233`,
`runs/exp90-s7-mean-gen319`), scored as before, 16 arenas each (`runs/exp90/`):

| | Home | Flat 2 | Flat 4 | Flat 5 |
|---|---|---|---|---|
| exp90, generation 233, with the knob | −0.06 ± 0.08 | −0.19 ± 0.17 | −0.51 ± 0.11 | −0.26 ± 0.07 |
| exp90, generation 233, without it | −0.61 ± 0.13 | −0.66 ± 0.13 | −0.78 ± 0.09 | −0.71 ± 0.10 |
| exp90 s7, generation 319, with the knob | −0.12 ± 0.07 | −0.10 ± 0.08 | −0.40 ± 0.08 | −0.45 ± 0.13 |
| exp90 s7, generation 319, without it | −0.48 ± 0.07 | −0.64 ± 0.15 | −0.59 ± 0.07 | −0.79 ± 0.10 |
| weak camp (exp88) | −0.21 ± 0.04 | −0.16 ± 0.04 | −0.37 ± 0.03 | −0.24 ± 0.03 |
| the resident `oracle-seen` (exp91) | +1.36 ± 0.06 | +1.35 ± 0.08 | +1.09 ± 0.08 | +0.98 ± 0.06 |

Since commit 7ece436 the score also counts the different chargers a robot ate from (a charger relighting under it is
another meal at the same charger). Rescored so, at home and in flat 2 (each cell: home, flat 2; exp90 with the knob):

| | Meals | Chargers | Sleeps | Awake, s | Taken | Spent | To offspring |
|---|---|---|---|---|---|---|---|
| exp90, generation 118 | 3.6, 3.0 | 1.4, 1.5 | 3.7, 3.7 | 47, 43 | 0.88, 0.88 | 1.01, 1.00 | 0.17, 0.26 |
| exp90 s7, generation 161 | 3.3, 3.2 | 1.3, 1.4 | 3.3, 3.5 | 68, 45 | 0.83, 0.84 | 1.03, 1.00 | 0.14, 0.18 |
| exp90, generation 233 | 4.0, 3.7 | 1.9, 1.9 | 4.0, 3.6 | 113, 83 | 1.14, 1.01 | 1.14, 1.07 | 0.27, 0.28 |
| exp90 s7, generation 319 | 4.1, 3.9 | 2.0, 1.8 | 4.1, 3.8 | 108, 80 | 1.07, 1.01 | 1.13, 1.08 | 0.26, 0.26 |
| exp89b, generation 120 (no knob) | 2.5, 2.8 | 1.0, 1.2 | 1.1, 1.3 | 44, 46 | 0.75, 0.84 | 0.98, 0.98 | 0.09, 0.16 |
| weak camp | 2.5, 2.6 | 1.0, 1.0 | 1.0, 1.0 | 17, 11 | 0.73, 0.77 | 0.94, 0.93 | 0.11, 0.13 |
| the resident `oracle-seen` | 8.0, 8.0 | 4.0, 4.0 | 7.3, 7.4 | 223, 216 | 2.89, 2.90 | 1.51, 1.49 | 1.32, 1.35 |

Both seeds harvest a little, and already did at generations 118 and 161: "both seeds still camp" above was too
strong. They lie down on a charger, get up when it goes dark (3.3–4.1 sleeps an episode, camp 1.0) and in some
episodes walk to another one: they ate from 1.3–1.5 different chargers an episode then and from 1.8–2.0 now (camp
1.0, the resident 4.0), and the charge they take grew from 0.83–0.88 batteries to 1.01–1.14 (camp 0.73–0.77). Their
walks eat about half of what they bring: taking 0.24–0.41 more than camp, they spend 0.14–0.19 more (awake 80–113 s
against 11–17 s), and s6 also rubs along walls (117 s in flat 2, 230 s in flat 4: 0.14 and 0.26 with its blows). So
they are above weak camp at home (by 0.16 and 0.10) and level with it in flat 2 (−0.03, +0.07). The resident, knowing
the same places, eats twice from each of the four chargers and takes 2.9 batteries: the brain gets a third of that.
In flats 4 and 5, at 1.6–1.8 chargers, the brains are level with weak camp or below it (−0.26 to −0.51, against
−0.37 and −0.24).

The knob, not the generations alone, got the brain up: exp89b, the same seed without the knob, still lay on one
charger at generation 120 (1.0–1.2 chargers, 1.1–1.3 sleeps an episode), while exp90 at 118 lay down 3.7 times and
ate from 1.4–1.5. Whether exp89b would have left its charger later is not known yet: it was stopped at 160 and now
goes on as the control (below).

Without the knob the brains now score −0.48 to −0.79 and live the whole episode in only 25–75 % of the episodes; s6
is lower at home and in flat 2 than at generation 118 (−0.61 and −0.66 against −0.36 and −0.36): trained knowing
the chargers, it relies on that more. In training the generation's mean, averaged over 20 generations, still climbs
slowly: s6 −0.35 at generations 120–139, −0.31 at 200–219, −0.28 at 274–293; s7 −0.39, −0.37, −0.31 at 381–400.

Against the Expected: above weak camp at home and in flat 2 by generation 150: no (the check above); at 233 and 319
above it at home, by 1.7 and 1.2 standard errors, and level in flat 2. It harvests (1.1 batteries or more from the
chargers in flat 2): not yet (1.01 both; 1.07–1.14 at home). Both seeds the same way: yes so far, both harvest a little,
at the same pace. Without the knob no better than exp89b in flat 2: yes (−0.66 and −0.64 against −0.37).

**What it says so far.** Knowing where the chargers are, the brain leaves camping: it gets up when its charger goes
dark and walks to another it knows. But it walks to one more charger, not three, and its walks cost about half of
what they bring, so it gains little over camp and climbs slowly. The resident shows the knowledge is worth far more
(+1.35 against about −0.1). The brain is not yet clearly above weak camp, so the knob is not lowered; both runs go
on.

**Control (2026-12-15): exp89b resumed.** To tell the knob from the generations, exp89b goes on from generation 160
with its own command, now on the Mac (pueue 193; pc1's copy stays at 160). Its population's mean will be scored at
generations 233 and about 320 as exp90's above, with the chargers count, at home and in flats 2, 4 and 5 (the score
files `runs/exp89/chargers-exp89b-gen<N>-<flat>.txt`). Its launches.txt line of the resumption carried spider's mark
of its numba cache as if it were a world setting; the mark is renamed in commit a63cc3c, and the line was cleaned by
hand. Expected: exp89b leaves its charger (1.4 or more different chargers an episode at home and in flat 2) by
generation 320: 20 %.

**s6 at generation 326 (2026-12-15, 00:45),** for the control's comparison at about 320 (`runs/exp90-mean-gen326`,
`runs/exp90/chargers-s6-gen326-*.txt`; without the knob is `--know-chargers 0`, as the brain's args.json sets it):

| exp90, generation 326 | Home | Flat 2 | Flat 4 | Flat 5 |
|---|---|---|---|---|
| with the knob | −0.07 ± 0.08 | −0.39 ± 0.13 | −0.32 ± 0.06 | −0.65 ± 0.20 |
| without it | −0.39 ± 0.09 | −0.52 ± 0.15 | −0.71 ± 0.11 | −0.93 ± 0.14 |

With the knob its harvest is about as at 233: it eats from 2.1, 2.0, 1.6 and 1.9 different chargers (home, flats 2, 4,
5; at 233 1.9, 1.9, 1.6, 1.6) and takes 1.13, 1.01, 0.94 and 1.06 batteries (1.14, 1.01, 0.91, 0.92). Its scores moved
mostly with its touching, 0.001 a second: it rubbed along walls for 229 and 378 s an episode in flats 2 and 5 (117 and
29 s at 233), 0.11 and 0.35 off its score, and for only 45 s in flat 4 (230 s), 0.19 back. In training the 20-generation
mean still climbs a little: −0.28 at generations 274–293, −0.26 at 307–326.

**exp89b at generation 233 (2026-12-15, 01:00)** (`runs/exp89b-mean-gen233`; the same start and seed as s6, without
the knob): it still camps.

| exp89b, no knob | Home | Flat 2 | Flat 4 | Flat 5 |
|---|---|---|---|---|
| generation 120 | −0.24 ± 0.04 | −0.37 ± 0.17 | −0.63 ± 0.10 | −0.46 ± 0.09 |
| generation 233 | −0.28 ± 0.04 | −0.21 ± 0.04 | −0.73 ± 0.14 | −0.61 ± 0.14 |
| generation 320 | −0.24 ± 0.04 | −0.31 ± 0.12 | −0.77 ± 0.14 | −0.64 ± 0.13 |

It eats from 1.1, 1.1, 0.7 and 0.9 different chargers an episode (home, flats 2, 4, 5; exp90 at 233: 1.9, 1.9, 1.6,
1.6), lies down 1.5, 1.4, 0.7 and 1.1 times (camp 1.0) and takes 0.73, 0.77, 0.48 and 0.60 batteries (camp 0.73 and
0.77 at home and in flat 2). In flats 4 and 5 it lives the whole episode in 69 % of the episodes. So it is level with
weak camp at home and in flat 2 and below it in flats 4 and 5, and its 20-generation training mean has not moved
since generation 140: −0.51 at 141–160, −0.45 at 181–200, −0.49 at 214–233. At the same generation, the run with the
knob eats from about two chargers and the one without it from one: so far the knob, not the generations, got the
brain up. Against the Expected (1.4 chargers or more at home and in flat 2 by generation 320): not at 233 (1.1, 1.1).

At generation 320 (01:33, `runs/exp89b-mean-gen320`) it still camps: it eats from 1.0, 1.1, 0.8 and 0.8 different
chargers an episode and lies down 1.3, 1.2, 0.9 and 0.9 times; its training mean is −0.50 at 301–320. Against the
Expected: no (1.0 and 1.1 chargers). The control is answered: without the knob the same brain camps for 320
generations, with it it eats from about two chargers by generation 233 (s6 at 326: 2.1, 2.0, 1.6, 1.9). exp89b was
stopped at generation 324 (its es.pkl kept).

**A probe of forgetting (2026-12-15, 01:30).** Does the brain keep its harvest when it knows only some of the
chargers, as the plan's next step would have it? s6 at generation 326 is scored at home and in flat 2 with each
charger known by a chance of 0.75 and of 0.5, drawn for each arena (`--know-chargers`; the files
`runs/exp90/chargers-s6-gen326-know<chance>-<flat>.txt`). Expected: at 0.75 within 0.1 of its score knowing them all
(−0.07, −0.39): 50 %; at 0.5 above its score knowing none (−0.39, −0.52) in both: 70 %.

Result (01:35):

| s6 at generation 326, knowing | Home | Flat 2 |
|---|---|---|
| every charger | −0.07 ± 0.08 | −0.39 ± 0.13 |
| each by a chance of 0.75 | −0.03 ± 0.08 | −0.42 ± 0.14 |
| each by a chance of 0.5 | −0.31 ± 0.11 | −0.53 ± 0.22 |
| none | −0.39 ± 0.09 | −0.52 ± 0.15 |
| weak camp (exp88) | −0.21 ± 0.04 | −0.16 ± 0.04 |

Knowing three quarters of the chargers, it scores and harvests as knowing them all: it eats from 2.1 and 1.9 different
chargers an episode (home, flat 2), takes 1.18 and 1.04 batteries and lives every episode. Knowing half, it still
harvests as much (2.1 and 1.9 chargers, 1.14 and 1.01 batteries) but searches for the others: it lives the whole
episode in only 88 % and 94 % of the episodes, and its touching costs it 0.19 and 0.39 (knowing all, 0.06 and 0.25),
0.14 of its drop of 0.24 at home and all of its drop of 0.14 in flat 2; at home it is also awake longer (188 s against
122 s). So it scores as knowing none, which eats from 1.3–1.4 chargers and lives the whole episode in 62 %. Against
the Expected: at 0.75 within 0.1: yes (+0.04, −0.03); at 0.5 above knowing none: no (+0.08 at home, within the noise,
−0.01 in flat 2). So the plan's first step, to 0.75, costs this brain nothing now; at 0.5 it loses on searching for
the chargers it does not know (mostly walls), not on its harvest. The step is taken on both seeds in exp92.

**The end.** exp90 ended at generation 999 (2026-12-15, 07:54), exp90 s7 at 999 before. Their last population means
(`runs/exp90-mean-gen999`, `runs/exp90-s7-mean-gen999`) were scored as exp92's controls, knowing each charger by a
chance of 0.75 and 0.5
([exp92](Experiments#92-forgetting-the-chargers-the-resident-at-075-and-05-2026-12-15-done-no-gain-over-the-controls)'s
end); at 0.75, home and flat 2: s6 −0.042 and −0.209, s7 −0.152 and −0.101 (nominal). They were not scored knowing every
charger.

For the [Ladder](Ladder-of-knowledge) both are scored knowing every charger on the 16 test arenas of the four flats, in
the fixed world (2026-12-15, 10:20; `runs/exp90/end-<seed>-gen999-<flat>.txt`). Expected: each within 0.15 of its Ladder
row (s6 at generation 233: −0.06, −0.19, −0.51, −0.26; s7 at 319: −0.12, −0.10, −0.40, −0.45) in every flat: 60 %; above
its row in the mean of the four flats: 50 %.

Result (10:18; nominal; standard errors 0.08–0.13): s6 −0.02, −0.08, −0.20 and −0.37 (at 233, before the fix: −0.06,
−0.19, −0.51, −0.26), s7 −0.04, −0.04, −0.26 and −0.20 (at 319: −0.12, −0.10, −0.40, −0.45). Both live the whole episode
in 94–100 % of the episodes, awake only 113–237 s of the 1800, with 4.4–5.2 meals at 2.1–2.6 chargers. Against the
Expected: within 0.15 in every flat: no, each rose by more in one flat (s6 by 0.31 in flat 4, s7 by 0.25 in flat 5);
above its row in the mean of the four flats: yes (s6 −0.17 against −0.26, s7 −0.13 against −0.27). Part of the change
may be the fixed world. They stay far below exp93's CMA-ES (+0.97, +1.30, +0.40, −0.13), but in flat 5, where it dies in
a quarter of the episodes, it is level with s7.

## 91. Waiting oracles: the seen-only rows rescored (2026-12-14, done: the rows fall with the knowledge)

**Question.** Under the net-energy score, what do the seen-only oracles score once they wait for a dark charger to
relight instead of exploring till they die? Is the resident under weak chargers then well above weak camp, and how
near `oracle`?

**Why.** In exp88 and exp90 a seen-only oracle that knew no lit charger explored, and died in most episodes (in every
one in flats 4 and 5, and as a weak resident everywhere). So the ladder's seen-only energy rows measured that policy,
not what each piece of knowledge is worth, and the resident, the reference for exp90's brain, was barely above weak
camp. [#46](https://github.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/issues/46) proposed waiting.

**Setup.** Commit 3390100. Harvesting, a seen-only oracle remembers since when a charger it found dark (getting there,
or the explorer not seeing its tag) has been dark. It counts it lit again once it sees it lit, or once it has been dark
so long that it must have relit: half the slowest refill (600 s, weak 1200 s). A charger relights half full, after
half its refill. Only the robot empties a charger, so it knows when one went dark, and by that time every charger has
relit and none is full yet: no trip finds one still dark, and waiting loses no charge. Waiting only till it may have
relit could send the robot back and forth between dark chargers. With every charger it knows dark, it sleeps on the
nearest and charges when that one relights; knowing none, it explores as before. A test checks that it waits for its
charger (`test_harvester_waits_for_its_dark_charger`). On pc2 (pueue groups `oracle` and `probe`), exp88's arenas
(16 a flat, in 4 parts of 4) and flags, the camera arms with `--camera-near` (blind near the robot, as in exp88; since
582907f that takes the flag):

- nominal chargers: `oracle-seen`, `oracle-camera`, `-settled`, `-explorer`, `oracle-sonar` and `oracle-sonar-map` at
  home and in flats 2, 4 and 5: `runs/exp91/{seen,camera,camera-settled,camera-explorer,sonar,sonar-map}-…`;
- the residents of exp90 (`--refill 1200 2400 --know-chargers 1`), `oracle-seen` and `oracle-sonar`:
  `runs/exp91/resident-{seen,sonar}-…`.

**Pre-check** (Mac, 4 arenas). The weak resident `oracle-seen` at home: +1.24 ± 0.10, from +0.03 (exp90); `oracle`
scores +1.11 ± 0.06 there (16 arenas). It lives every episode, eats 8 times, takes 2.81 batteries from the chargers and
gives 1.18 to the offspring. `oracle-seen` in flat 4 (nominal): +0.06 ± 0.14, from −0.53 (camp +0.19); it lives every
episode too, but once it finds a charger it hardly leaves it (awake 68 s, 1 sleep): it knows no other.

**Expected.**

- The weak resident `oracle-seen` above weak camp by 0.5 or more in every flat: 80 %.
- It scores within 0.2 of `oracle` (weak) at home and in flat 2: 55 %.
- `oracle-seen` (nominal) above camp at home and in flat 2: 70 %; in flats 4 and 5: 25 %.
- Every seen-only arm but `oracle-sonar-map` lives the whole episode in 90 % of them or more: 65 %.
- The nominal rows fall step by step (`oracle-seen` ≥ `oracle-camera` ≥ `oracle-sonar` ≥ `oracle-sonar-map`, within
  the noise) in every flat: 50 %.

**Added (2026-12-15, 00:50): the resident `oracle-sonar-map`.** With the brain's senses and every charger known, the
weak resident `oracle-sonar` scores +1.27 and +1.21 at home and in flat 2, while exp90's brain, sensing the same and
knowing the same, scores about −0.1. A teacher for the brain
([#42](https://github.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/issues/42)) may use only the brain's own map: how
much of that survives planning on it? The same arm on the brain's map (`oracle-sonar-map`,
`--refill 1200 2400 --know-chargers 1`), 16 arenas a flat in 4 parts, on pc2 (pueue 473–488):
`runs/exp91/resident-sonar-map-…`. Expected: above +0.5 at home and in flat 2: 60 %; within 0.3 of the resident
`oracle-sonar` there: 35 %.

**Result so far (home and flat 2).** The resident `oracle-sonar-map` scores −0.52 ± 0.15 at home and −0.47 ± 0.19 in
flat 2 (nominal; robust −0.71 and −0.79). Both Expected failed: it is 1.7 below the resident `oracle-sonar`, below
exp90's brain (−0.06 and −0.19) and even below weak camp (−0.21 and −0.16). It lives 759 and 938 s of 1800 (the
resident `oracle-sonar` lives them all), eats 2.7 and 3.2 times (8) and touches walls 67–170 s an episode (10–15 s).

Why: three home arenas (2000000–2000002) filmed with the brain's map drawn over the true walls. In all three the
oracle got stuck in one room while the lit chargers were in another, walked there till its battery ran out and died
(at 549, 540 and 1770 s); twice it set off with its battery at 0.96–0.97. The map had closed the doorway: of its
occupied cells 62–64 % lie on a true wall (within 0.1 m), 31–33 % 0.1–0.3 m out from one, into the floor, and 2–7 %
further, and the oracle keeps 0.39 m from every occupied cell. The stray cells come from how the brain builds its map:
it marks the sonar's echo on the centre ray, while the sonar reads the nearest of three rays (±8°), and a step much
shorter than the body model expects marks the cells ahead. The oracle still counted the chargers behind the doorway
lit, so its waiting rule (every known charger dark: sleep on the nearest) never fired. So this bound measures the
oracle's planner on a thickened map more than what the map knows; the brain's own path input never forbids a cell, it
only makes occupied ones dear. The map's fix:
[#48](https://github.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/issues/48).

**Actual** (the old world: before the tags' fix bfd9e9a, exp95, and the oracle's, exp94). The mean of the four parts'
means, nominal ± standard error, and in brackets in how many of the 16 arenas it lived the whole episode, where not in
all; camp and `oracle` from the [Ladder](Ladder-of-knowledge), weak: `--refill 1200 2400`:

| Oracle | Home | Flat 2 | Flat 4 | Flat 5 |
|---|---|---|---|---|
| `oracle-seen` | +0.28 ± 0.07 | +0.39 ± 0.05 | +0.11 ± 0.06 | +0.04 ± 0.11 (14) |
| `oracle-camera`, `oracle-camera-settled` | +0.22 ± 0.06 | +0.36 ± 0.05 | −0.01 ± 0.09 (14) | −0.02 ± 0.11 (14) |
| `oracle-camera-explorer` | −0.10 ± 0.06 | −0.17 ± 0.05 | −0.32 ± 0.07 (14) | −0.33 ± 0.07 (14) |
| `oracle-sonar` | +0.18 ± 0.06 | +0.29 ± 0.10 | −0.19 ± 0.09 (12) | −0.17 ± 0.12 (12) |
| `oracle-sonar-map` | −0.11 ± 0.14 (11) | +0.09 ± 0.13 (13) | −0.42 ± 0.13 (7) | −0.40 ± 0.13 (8) |
| camp | +0.37 ± 0.06 | +0.40 ± 0.05 | +0.19 ± 0.05 | +0.30 ± 0.06 |
| weak: the resident `oracle-seen` | +1.36 ± 0.06 | +1.35 ± 0.08 | +1.09 ± 0.08 | +0.98 ± 0.06 |
| weak: the resident `oracle-sonar` | +1.27 ± 0.07 | +1.21 ± 0.09 | +0.86 ± 0.08 | +0.58 ± 0.10 (15) |
| weak: the resident `oracle-sonar-map` | −0.52 ± 0.15 (2) | −0.47 ± 0.19 (3) | −0.93 ± 0.06 (0) | −0.93 ± 0.07 (1) |
| weak: `oracle` | +1.11 ± 0.06 | +1.12 ± 0.10 | +0.71 ± 0.09 | +0.61 ± 0.07 |
| weak: camp | −0.21 ± 0.04 | −0.16 ± 0.04 | −0.37 ± 0.03 | −0.24 ± 0.03 |

Robust within 0.15 of these but for the resident `oracle-sonar` (0.18 lower at home and in flat 5), `oracle-sonar-map`
in flat 5 (0.23 lower) and its resident (0.11–0.32 lower). The robust half of `oracle-camera-explorer`'s last part in
flat 4 still runs (pc2, task 392). `runs/exp91/*` on pc2.

- The weak resident `oracle-seen` above weak camp by 0.5 or more in every flat: yes, by 1.22–1.57.
- It scores within 0.2 of `oracle` (weak) at home and in flat 2: no, it is above it, by 0.25 and 0.23 (in flats 4 and 5
  by 0.38 and 0.37): waiting on a dark charger beats walking to one that relit (the Ladder's opening).
- `oracle-seen` (nominal) above camp at home and in flat 2: no, +0.28 against +0.37 and +0.39 against +0.40; in flats 4
  and 5: no, +0.11 against +0.19 and +0.04 against +0.30.
- Every seen-only arm but `oracle-sonar-map` lives the whole episode in 90 % of them or more: no. At home and in flat 2
  they all live every episode, in flats 4 and 5 every nominal arm dies in 2–4 of the 16 (`oracle-seen` in flat 4 in
  none). The residents live 15–16 of 16.
- The nominal rows fall step by step in every flat: yes, in all four, each strictly below the one above.

**Conclusions.**

- Waiting fixed the seen-only rows. `oracle-seen` rose from +0.13, +0.16, −0.53 and −0.71 to +0.28, +0.39, +0.11 and
  +0.04, the weak resident `oracle-seen` from +0.03 and −0.04 (home, flat 2) to +1.36 and +1.35, and the rows now fall
  with what each knows.
- With the nominal chargers none beats camp: when a charger refills in 10–20 min, lying on the first one pays more than
  walking among them. With weak ones knowing the chargers pays: the residents are 0.8–1.6 above camp, even on the
  sonar's walls alone.
- Exploring costs 0.31–0.53 (`oracle-camera-explorer` against `oracle-camera`).
- Planning on the brain's map costs the most: the resident `oracle-sonar-map` dies in 13–16 of the 16 arenas, 1.5–1.8
  below the resident `oracle-sonar`. Its stray cells close doorways (above); the cone (exp94) and the way's prices
  (exp97–104) work on that.

## 92. Forgetting the chargers: the resident at 0.75 and 0.5 (2026-12-15, done: no gain over the controls)

**Question.** The plan of exp90: the brain starts knowing where the chargers are, as a robot that has lived in the
flat, and once it walks between them, that knowledge is taken away step by step. Trained knowing each charger by a
chance of 0.75, does it keep its harvest and learn to find the chargers it does not know, so that the next step, 0.5,
costs it little?

**Why.** exp90's brain walks between the chargers it knows (about two an episode, the control exp89b one), and its
probe of forgetting found the first step free: knowing each charger by a chance of 0.75 it scores as knowing them all,
by 0.5 as knowing none, for its search for the others. The user chose to take the step on both seeds.

**Setup.** Two runs on pc2 from exp90's population means, with exp90's command but `--know-chargers 0.75`, `--init`
the mean and `--sigma 0.02` (the runs' own step is 0.017 and 0.018 now; exp90 began at 0.03), 600 generations:

- s6 from generation 443 (`runs/exp90-mean-gen443`, seed 6): `runs/exp92-know075-from-exp90-gen443`;
- s7 from generation 569 (`runs/exp90-s7-mean-gen569`, seed 7): `runs/exp92-s7-know075-from-exp90-s7-gen569`.

exp90 and exp90 s7 go on knowing every charger as the control, resumed to 1000 generations when they reach 600. In
training their 40-generation means still climb slowly: s6 −0.29 at 280–319 and −0.23 at 400–439, s7 −0.31 at 320–359
and −0.29 at 520–559. The starts are scored at home and in flat 2 knowing each charger by a chance of 1, 0.75 and 0.5
(16 arenas, `runs/exp92/start-<seed>-know<chance>-<flat>.txt`), and the runs and their controls about every 100
generations at 0.75 and 0.5. A run takes the next step, to 0.5, once its score at 0.5 is within 0.1 of its score at
0.75 at home and in flat 2.

**Expected.**

- At generation 100, scored at 0.75, each run within 0.1 of its start or above it at home and in flat 2: 65 %.
- At generation 100 its score at 0.5 nearer its score at 0.75 than at the start: 50 %; nearer than its control's at
  the same time: 40 %.
- At least one run ready for 0.5 by generation 200: 35 %.
- Both seeds the same way: 60 %.

**Start.** The starts scored knowing each charger by a chance of 1 down to 0 (16 arenas; in brackets the chargers
eaten from; standard errors 0.05–0.18):

| Knows each charger by | s6 at home | s6 in flat 2 | s7 at home | s7 in flat 2 |
|---|---|---|---|---|
| 1 | −0.06 (2.6) | −0.13 (2.6) | −0.10 (2.1) | −0.06 (2.1) |
| 0.75 | −0.20 (2.5) | −0.17 (2.5) | −0.16 (1.8) | −0.13 (1.8) |
| 0.5 | −0.37 (2.1) | −0.23 (2.3) | −0.15 (1.8) | −0.17 (1.8) |
| 0.25 | | | −0.38 (1.2) | −0.41 (1.2) |
| 0 | −0.53 (1.1) | −0.50 (1.6) | −0.66 (0.9) | −0.78 (0.8) |

s6 loses at each step, at home more. s7 loses little down to 0.5 and then falls: it lives on the one or two chargers
it knows and seldom finds others (it looks at 28–42 % of the floor, s6 at 46–59 %), and at 0.5 most arenas still
leave it one. By the rule s7 was ready for 0.5 at the start (at most 0.04 below its score at 0.75), s6 was not (0.17
at home). So the Expected "at least one run ready for 0.5 by generation 200" was met at generation 0: it was guessed
from s6's probe alone, and s7's start was not scored before.

**Added: s7 at 0.5.** s7 takes the step at once, in a third run on pc2 from the same start with
`--know-chargers 0.5`: `runs/exp92-s7-know05-from-exp90-s7-gen569`. s7 at 0.75 goes on, so the Expected above can
still be checked on both seeds. The new run is scored at 0.5 and 0.25, and takes the next step, to 0.25, once its
score at 0.25 is within 0.1 of its score at 0.5 at home and in flat 2 (at the start 0.23 and 0.24 below).

**Expected** (s7 at 0.5):

- At generation 100, scored at 0.5, within 0.1 of its start or above it at home and in flat 2: 65 %.
- At generation 100 its score at 0.25 nearer its score at 0.5 than at the start, at home and in flat 2: 45 %.
- Ready for 0.25 by generation 200: 25 %.

**Actual at generation 100** (population means; 16 test arenas, nominal; standard errors 0.06–0.15; the controls are
exp90 and exp90 s7 at the same time, generations 549 and 721):

| Brain | 0.75, home | 0.75, flat 2 | 0.5, home | 0.5, flat 2 | 0.25, home | 0.25, flat 2 |
|---|---|---|---|---|---|---|
| s6 start | −0.204 | −0.168 | −0.370 | −0.226 | | |
| s6 at 0.75 | −0.217 | −0.333 | −0.353 | −0.326 | | |
| s6 control | −0.172 | −0.263 | −0.300 | −0.290 | | |
| s7 start | −0.163 | −0.131 | −0.150 | −0.169 | −0.375 | −0.405 |
| s7 at 0.75 | −0.205 | −0.344 | −0.298 | −0.375 | | |
| s7 at 0.5 | | | −0.194 | **−0.083** | −0.306 | −0.462 |
| s7 control | −0.092 | −0.306 | −0.264 | −0.283 | | |

The start rescored on pc2 at 0.75 in flat 2 gives −0.168 again, so the drop in flat 2 is the brains', not the code's
or the machine's. s6 at 0.75 has turned passive: awake 66–101 s instead of 194–206 s, 0.6–0.8 blows instead of
2.4–2.9, 3.8–4.2 meals at 1.6–1.8 chargers instead of 5.4–5.9 at 2.5; it no longer dies (100 % of the episodes lived,
the start 94–100 %). Its control drifts the same way, less (awake 142–162 s, 4.5–5.1 meals at 2.2 chargers). s7 at
0.5 holds its harvest and touches less in flat 2 (18 s against 24 s).

Expected:

- each run at 0.75 within 0.1 of its start (65 %): no, both fail in flat 2 (0.17 and 0.21 below), within 0.05 at home;
  the controls fell in flat 2 too (0.10 and 0.18);
- the gap 0.75 − 0.5 nearer than at the start (50 %): s6 yes (0.14 and −0.01 against 0.17 and 0.06), s7 at home no
  (0.09 against −0.01), in flat 2 yes (0.03 against 0.04); nearer than the control's (40 %): no run in both flats
  (s6 at home 0.14 against 0.13, s7 in flat 2 0.03 against −0.02);
- s7 at 0.5 within 0.1 of its start at 0.5 (65 %): yes, 0.04 below at home and 0.09 above in flat 2;
- s7 at 0.5, the gap 0.5 − 0.25 nearer than at the start (45 %): at home yes (0.11 against 0.23), in flat 2 no (0.38
  against 0.24).

By the step rule s7 at 0.75 is ready for 0.5 (0.09 and 0.03), s6 is not (0.14 at home); s7 at 0.5 is not ready for
0.25 (0.11 and 0.38). The runs go on.

**Actual at generations 272–284** (population means taken at 05:05; 16 test arenas, nominal; standard errors
0.06–0.16; the controls: exp90 at generation 734, exp90 s7 at its last, 999):

| Brain | 0.75, home | 0.75, flat 2 | 0.5, home | 0.5, flat 2 | 0.25, home | 0.25, flat 2 |
|---|---|---|---|---|---|---|
| s6 start | −0.204 | −0.168 | −0.370 | −0.226 | | |
| s6 at 0.75, generation 284 | −0.130 | −0.296 | −0.192 | −0.436 | | |
| s6 control, generation 734 | −0.015 | −0.073 | −0.302 | −0.284 | | |
| s7 start | −0.163 | −0.131 | −0.150 | −0.169 | −0.375 | −0.405 |
| s7 at 0.75, generation 282 | −0.266 | −0.251 | −0.299 | −0.374 | | |
| s7 at 0.5, generation 272 | | | −0.356 | −0.371 | −0.410 | −0.284 |
| s7 control, generation 999 | −0.152 | −0.081 | −0.163 | −0.247 | | |

- Each run − its control at the same chance, paired arena by arena: nominal 9 of the 10 below, by 0.11 to 0.22, each
  within 2 standard errors; above only s6 at 0.75 scored at 0.5 at home (+0.110 ± 0.098). Robust 6 of 10 below, the
  ten's mean +0.01.
- The runs stay passive: awake 55–121 s against the controls' 94–202 s, 2.6–4.7 meals at 1.3–1.8 chargers against
  3.8–6.2 at 1.7–2.4. s7 at 0.5, scored at 0.5, eats at 1.3–1.4 chargers (its start: 1.8) and scores 0.21 and 0.20
  below its start. s6 at 0.75 touches far less than at generation 100 at home (18–33 s against 141–156 s) and gains
  there (−0.130 against −0.217), not in flat 2.
- By the step rule s6 at 0.75 is not ready for 0.5 (0.06 at home, 0.14 in flat 2), and s7 at 0.75 no longer is (0.03
  and 0.12). s7 at 0.5 is ready for 0.25 (0.05 at home; in flat 2 it scores 0.09 better at 0.25), but only because
  its score at 0.5 fell, not because it finds the chargers it does not know. It was not scored at generation 200, so
  the Expected "ready for 0.25 by generation 200" stays open.

In about 280 generations the training with chargers forgotten has not taught the brains to find them: scored at the
chance they train at, they do no better than the controls, which train knowing every charger, and they are more
passive. So the step to 0.25 is not taken; whether to go on with this curriculum is the user's call. The runs go on
for now.

**The end** (planned before its scores). The three runs ended at generation 599 (08:23–08:28), exp90 at 999 (07:54),
exp90 s7 at 999 before. Their last population means (`runs/exp92-s6-know075-mean-gen599`,
`runs/exp92-s7-know075-mean-gen599`, `runs/exp92-s7-know05-mean-gen599`, `runs/exp90-mean-gen999`,
`runs/exp90-s7-mean-gen999`) and the two starts are scored on the 16 test arenas at home and in flat 2, at 0.75 and
0.5 (s7's three brains also at 0.25), with the command above: 32 runs on pc1 at 24c54e1 (`runs/exp92/end-…`). The
starts were scored before the flats were fixed (bfd9e9a,
[exp95](Experiments#95-tags-hidden-in-the-flats-walls-2026-12-15)), so they are scored again. Every run is paired arena
by arena with its control at the same chance.

**Expected** (the end):

- Each run, at the chance it trains at, below its control by more than 0.05 at home and in flat 2: 50 %.
- Each run above its start at the chance it trains at, at home and in flat 2: 30 %.
- s7 at 0.5 ready for 0.25 by the step rule: 40 %.

**Actual at the end** (the population means at generation 599, the controls' at 999; 16 test arenas, nominal (robust);
the 32 runs went to pc2 instead of pc1, which match, exp101):

| Brain | 0.75, home | 0.75, flat 2 | 0.5, home | 0.5, flat 2 | 0.25, home | 0.25, flat 2 |
|---|---|---|---|---|---|---|
| s6 start | −0.211 (−0.233) | −0.176 (−0.165) | −0.376 (−0.294) | −0.198 (−0.340) |  |  |
| s6 at 0.75, generation 599 | −0.135 (−0.224) | −0.246 (−0.151) | −0.141 (−0.271) | −0.168 (−0.241) |  |  |
| s6 control, generation 999 | −0.042 (−0.174) | −0.209 (−0.216) | −0.186 (−0.237) | −0.223 (−0.443) |  |  |
| s7 start | −0.163 (−0.149) | −0.126 (−0.267) | −0.150 (−0.218) | −0.168 (−0.509) | −0.375 (−0.386) | −0.405 (−0.433) |
| s7 at 0.75, generation 599 | −0.154 (−0.150) | −0.234 (−0.398) | −0.307 (−0.196) | −0.258 (−0.314) |  |  |
| s7 at 0.5, generation 599 |  |  | −0.211 (−0.327) | −0.346 (−0.281) | −0.479 (−0.583) | −0.108 (−0.208) |
| s7 control, generation 999 | −0.152 (−0.123) | −0.101 (−0.141) | −0.163 (−0.243) | −0.239 (−0.409) | −0.355 (−0.428) | −0.527 (−0.372) |

Each run − its control and − its start at the same chance, paired arena by arena (nominal ± its standard error; robust ±
its own):

| Run | Scored at | Home − control | Flat 2 − control | Home − start | Flat 2 − start |
|---|---|---|---|---|---|
| s6 at 0.75 | 0.75 | −0.093 ± 0.089 (−0.051 ± 0.124) | −0.038 ± 0.125 (+0.065 ± 0.133) | +0.076 ± 0.134 (+0.009 ± 0.162) | −0.070 ± 0.137 (+0.013 ± 0.109) |
| s6 at 0.75 | 0.5 | +0.045 ± 0.102 (−0.035 ± 0.164) | +0.054 ± 0.085 (+0.203 ± 0.160) | +0.235 ± 0.132 (+0.023 ± 0.136) | +0.030 ± 0.075 (+0.099 ± 0.142) |
| s7 at 0.75 | 0.75 | −0.001 ± 0.077 (−0.027 ± 0.102) | −0.133 ± 0.129 (−0.257 ± 0.202) | +0.009 ± 0.083 (−0.001 ± 0.068) | −0.108 ± 0.139 (−0.130 ± 0.129) |
| s7 at 0.75 | 0.5 | −0.144 ± 0.085 (+0.047 ± 0.119) | −0.019 ± 0.168 (+0.096 ± 0.189) | −0.158 ± 0.090 (+0.022 ± 0.096) | −0.089 ± 0.128 (+0.195 ± 0.123) |
| s7 at 0.5 | 0.5 | −0.049 ± 0.089 (−0.083 ± 0.134) | −0.107 ± 0.208 (+0.128 ± 0.195) | −0.062 ± 0.064 (−0.109 ± 0.119) | −0.177 ± 0.190 (+0.228 ± 0.149) |
| s7 at 0.5 | 0.25 | −0.124 ± 0.129 (−0.155 ± 0.147) | +0.420 ± 0.158 (+0.164 ± 0.085) | −0.103 ± 0.095 (−0.197 ± 0.148) | +0.297 ± 0.133 (+0.225 ± 0.122) |

- The starts, scored again in the fixed world, move by at most 0.03 from their earlier scores (above; s7's at home not
  at all).
- At the chance each trains at, every run ends below its control in both flats, by 0.001 to 0.133, none by more than 1.1
  standard errors; robust 4 of the 6 below. Against its start there it is above only at home: s6 by 0.076, s7 at 0.75 by
  0.009.
- s6 at 0.75 now scores as well at 0.5 as at 0.75 (0.006 lower at home, 0.078 higher in flat 2), so by the step rule it
  is ready for 0.5; at 0.5 it is a little above its control (+0.045 and +0.054) and at home above its start (+0.235 ±
  0.132). Its control is not ready (0.144 lower at home), nor is s7 at 0.75 (0.154).
- s7 at 0.5 is not ready for 0.25: at home it scores 0.267 lower at 0.25. In flat 2 at 0.25 it has the one clear gain of
  the 24 pairings: −0.108 against its control's −0.527 (+0.420 ± 0.158, robust +0.164 ± 0.085) and its start's −0.405;
  at home at 0.25 it is below both.
- s7's runs stay passive: awake 61 and 28 s at 0.75 and 48 and 44 s at 0.5 (home and flat 2) against its control's 177
  and 150 s and 173 and 87 s, with 2.9–3.1 meals at 1.2–1.6 chargers against 3.4–4.6 at 1.8–2.4. s6 at 0.75 no longer
  is: awake 165 and 102 s against its control's 133 and 106 s, with 4.4 and 3.9 meals against 4.7 and 5.0.

Against the expectations: each run below its control by more than 0.05 at its chance, at home and in flat 2 (50 %): no;
each is below in both, but by more than 0.05 only in one flat (s6 at home, both s7 runs in flat 2); each above its start
at its chance in both flats (30 %): no, none; s7 at 0.5 ready for 0.25 (40 %): no, 0.267 lower at home.

**Conclusions.**

- In 600 generations forgetting the chargers taught exp90's brains no search for the chargers they do not know: at the
  chance they train at they end below their controls, which train knowing every charger (within the noise), and below
  their starts in flat 2; s7's runs stay passive. s6 at 0.75 meets the step rule, but mostly by scoring lower at 0.75;
  its gain at 0.5 is within the noise.
- So the step to 0.25 is not taken, and the line ends here. The brains of issue 42's line (the digest teacher, its pupil
  and the CMA-ES from it) are far above exp90's ([Ladder](Ladder-of-knowledge)): forgetting the chargers may be tried
  again on them, the user's call.

## 93. A fair teacher on the brain's own inputs (2026-12-15, done: CMA-ES lifts the pupil by 0.3 in 100 generations, then stalls)

**Question.** Can a teacher that decides only on what the brain's network gets (the senses and the map's digests:
danger, frontier, way, the remembered plate and its pose, the sleep) and three numbers of its own harvest as the
resident oracle does? If it can, a network can copy it (DAgger), and evolution polishes the copy with the same score.

**Why.** [Issue 42](https://github.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/issues/42): the oracles know more
than the brain (the true map, where every plate is), so their decisions cannot be copied; the DAgger pupils of
exp52–60 and exp65 met that. In the resident weak world (every charger known, refilled in 1200–2400 s) exp90's brain
scores −0.06 at home and −0.19 in flat 2, the resident `oracle-sonar` +1.27 and +1.21, and the resident
`oracle-sonar-map`, which plans on the brain's map, −0.52 and −0.47 (exp91: the map closes doorways,
[issue 48](https://github.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/issues/48)). How much of the oracle's score
survives the brain's inputs tells whether the inputs or the learning hold the brain back.

**Setup.** `fast_reflex.teach`, turned on by `planner2d score --teach` (and `film`) on a brain of exp90's layout
(frontier, way, plate near, sleep, forgetting). It reads the network's inputs, kept by the brain's own memory and map,
and its own state: the decisions lying down, the plate's distance at the last decision, whether it has known a plate.

- Asleep: it sleeps on while charging, in its first 4 decisions lying, on its plate, or when it holds no plate lit;
  else it gets up.
- Awake, a plate held lit: it walks the way to it (v1: within 1.3 m and off the plate's normal by over 0.1 m, first
  to the point 0.4 m out along the normal; v2 dropped that); within 0.4 m it slides straight on, turning to face the
  tag; within 0.1 m, facing the tag, it lies down.
- Awake, no plate held lit: it lies down where it is (by the plate it found dark); knowing no plate, it explores.
- Walking: it turns on the spot when over 0.6 rad off; it backs off an echo nearer than 0.3 m; the map's danger at
  its sides pushes it sideways.

When a plate found dark is held lit again is the memory's: the brain's forgetting params. Two memories:

- exp90's own (s6 generation 443, `runs/exp90-mean-gen443`): held dark 49 s, then 82 s, 138 s and so on;
- one set for the world, `runs/exp93-memory` (the same brain, regrow 889 s, growth 0.3): 889 s, then 1200 s; an
  emptied charger stays dark 600–1200 s (until half full).

Both scored as the resident (`--know-chargers 1`) in the weak world at home and in flat 2, 16 arenas, with exp91's
score command. A first run of 2 arenas for 120 s found many blows (14 in 120 s); fixes found by filming are recorded
here with their scores.

**The gate.** The teacher goes on once it scores at least +0.3 at home and in flat 2 with one of the memories. Then
DAgger (`spider.distil`) into exp90's network, starting from its weights, measuring how closely the pupil copies the
teacher and its score; then CMA-ES from the pupil, with the same energy score.

**Expected.**

- It passes the gate with the world's memory on the first version scored: 30 %; after at most three fixes: 60 %.
- With exp90's memory it scores lower than with the world's, at home and in flat 2: 75 %.
- With the world's memory it beats exp90's brain (−0.06, −0.19) at home and in flat 2: 75 %.
- It comes within 0.3 of the resident `oracle-sonar` (+1.27, +1.21): 15 %.
- Past the gate, the DAgger pupil scores within 0.3 of the teacher at home and in flat 2: 35 %.

**Actual: the teacher** (v1: commits 437aad5, 950a1ee; v2: bf9470d). The 16 test arenas (`--first 0`), nominal
(robust in brackets):

| Version, memory | Home | Flat 2 |
|---|---|---|
| v1, the world's | +0.597 ± 0.095 (−0.274) | +0.027 ± 0.288 (−0.072) |
| v1, exp90's | −0.636 ± 0.071 (−0.847) | −1.095 ± 0.214 (−0.943) |
| v2, the world's | **+0.555 ± 0.166** (+0.043) | **+0.752 ± 0.195** (+0.673) |
| v2, exp90's | −0.552 ± 0.083 (−0.766) | −0.394 ± 0.107 (−0.459) |
| exp90's brain | −0.06 | −0.19 |
| resident `oracle-sonar` | +1.27 | +1.21 |

v1 failed the gate in flat 2. There, against the resident `oracle-sonar`, it made 5.9 meals to 8.0, was awake 380 s
to 255 s, took 15 blows (weighing 4.3), and a quarter of its episodes died. Single episodes, traced decision by
decision, showed why:

- the predock point (0.4 m out along the plate's normal) at an obstacle: it walked there, came too near the echo,
  backed off and walked there again, for 100 s and more (development arena 2000134: dead, 0 meals, 62 blows);
- scraping side walls the sonar never saw (the map's danger is zero there) and cutting corners: the way keeps 0.2 m
  off what the map holds, while the robot's radius is 0.28 m.

Fixes were tried on 64 development arenas (seeds 2000100–2000163, nominal, the world's memory) and kept only when
better:

| Change | Home | Flat 2 | Kept |
|---|---|---|---|
| v1 | +0.399 ± 0.091 | +0.181 ± 0.152 | |
| No predock point | +0.438 ± 0.088 | +0.607 ± 0.077 | yes: v2 |
| No predock point; the way's line check ignores grown cells within 0.2 m of the robot | +0.228 ± 0.109 | +0.639 ± 0.085 | no |

Two changes of the brain's map had been tried before, on the test arenas, and dropped: the way's lookahead 6 cells
instead of 15 (+0.16 at home, +0.13 in flat 2) and obstacles grown by 3 cells instead of 2 (−0.38, −0.28). A
change of the map changes every brain's inputs, so a kept one would need a flag.

Expected so far: passes on the first version (30 %): no; after at most three fixes (60 %): yes, after one; with
exp90's memory lower (75 %): right, by about 1.1 at home and in flat 2; with the world's memory above exp90's brain
(75 %): right, by 0.6 and 0.9; within 0.3 of `oracle-sonar` (15 %): no, 0.7 and 0.5 below.

v2 still dies in 12 % of the test arenas at home (16 % of the development ones). Development arena 2000108: after its
first meal it circles short of the next plate for 180 s, the way's direction jumping from side to side, till its
battery is empty. Not fixed yet.

**DAgger** (planned before its results). v2 teaches exp90's network (16 hidden units, starting from exp90's weights)
with the world's memory, which the pupil keeps; as exp75: 8 rounds of 64 episodes in the training flats, the
teacher's share halving every round from 1, 40 epochs, the fit measured on 16 held-out episodes; seeds 1 and 2, on
the Mac:

    SPIDER_FLAT=worlds/train python -m spider.distil --teacher digest --like runs/exp93-memory \
        --init runs/exp93-memory/champion.npz --holdout 16 --threads 6 --seed S --run runs/exp93-pupil-sS

Every round is scored on the 64 development arenas at home and in flat 2 (the teacher there: +0.438, +0.607); the
best by their mean is scored on the 16 test arenas, for the Expected above (within 0.3 of the teacher's +0.555 and
+0.752: 35 %) and one more: it beats exp90's brain at home and in flat 2: 55 %.

**Actual: DAgger** (commit bf9470d; 4–5 minutes a seed on the Mac). Every round on the 64 development arenas,
nominal (the teacher there: +0.44 at home, +0.61 in flat 2):

| Round | Teacher's share | s1 home | s1 flat 2 | s2 home | s2 flat 2 |
|---|---|---|---|---|---|
| 0 | 1 | −0.51 | −0.45 | −0.62 | −0.52 |
| 1 | 0.5 | −0.40 | −0.31 | −0.56 | −0.48 |
| 2 | 0.25 | −0.19 | −0.19 | −0.50 | −0.44 |
| 3 | 0.13 | +0.34 | +0.15 | −0.04 | −0.01 |
| 4 | 0.06 | **+0.71** | **+0.80** | +0.24 | +0.47 |
| 5 | 0.03 | +0.60 | +0.77 | +0.42 | +0.50 |
| 6 | 0.016 | +0.74 | +0.75 | +0.55 | +0.59 |
| 7 | 0.008 | +0.73 | +0.77 | +0.54 | +0.70 |

On the 16 held-out episodes (the teacher leading) the share of decisions with every command within 0.1 of the
teacher's grows from 0.62 and 0.57 (round 0) to 0.82 and 0.83 (round 7; 0.87 at best). The best round by the mean,
s1's round 4, and for comparison s2's best, round 7, on the 16 test arenas, nominal (robust):

| Brain | Home | Flat 2 |
|---|---|---|
| pupil s1, round 4 (chosen) | **+0.707 ± 0.098** (+0.297) | **+0.402 ± 0.244** (+0.438) |
| pupil s2, round 7 | +0.713 ± 0.156 (−0.049) | +0.849 ± 0.170 (+0.604) |
| teacher v2 | +0.555 ± 0.166 (+0.043) | +0.752 ± 0.195 (+0.673) |
| exp90's brain | −0.06 | −0.19 |

Expected: within 0.3 of the teacher at home and in flat 2 (35 %): no, narrowly: 0.15 above it at home, 0.35 below it
in flat 2 (s2's round 7 is above it in both); above exp90's brain (55 %): yes, by 0.77 and 0.59.

exp90's network now walks between the chargers: on the test arenas s1's round 4 makes 7.0 and 5.9 meals (at 4.0 and
3.5 of the 4 chargers), awake 319 and 252 s, against exp90's brain's 4.0 and 3.7 meals, awake 113 and 83 s. On the
development arenas both pupils beat the teacher: they die in 0–3 % of the episodes (the teacher: 16 % at home, 3 % in
flat 2) and take 5.6–6.4 blows weighing about 1.0 (the teacher: 7.2 and 8.5, weighing 1.7 and 1.8); a guess, not
checked: their smoother commands break the teacher's back-and-forth. s1's round 4 loses its test score in flat 2 on a
few arenas, mostly by touching:

- 2000015: lies down on a charger, touching, and stays down 1776 s (2 meals): −2.04, −1.78 of it for the touching;
- 2000014: 675 s touching, 4 meals: −1.23;
- 2000003: lies down and gets up 66 times, 3 meals, and dies at 974 s: −0.27.

In the big flats 4 and 5 (97 and 144 m², 16 arenas each, the
[Ladder of knowledge](Ladder-of-knowledge)) both lose: the teacher −0.630 ± 0.166 and −0.634 ± 0.178, dying in
69 % and 62 % of the episodes; s1's round 4 −0.471 ± 0.182 and −0.654 ± 0.138, dying in 38 % and 62 % (exp90's
brain: −0.51 and −0.26). The teacher was tuned at home and in flat 2 only; why it fails in the big flats is not
looked into yet (the map's closed doorways, exp94, are one guess).

**CMA-ES from the pupil** (planned before its results). exp90's command (every charger known, the weak world, the
energy score, the training flats) from the pupil, `--sigma 0.02` as exp92, 600 generations:

- `runs/exp93-evolve-from-pupil-s1`: `--init runs/exp93-pupil-s1/round4.npz --seed 1`, on the Mac (11 threads);
- `runs/exp93-evolve-from-pupil-s2`: `--init runs/exp93-pupil-s2/round7.npz --seed 2`, on pc2 (8 threads).

Their population means are scored about every 100 generations on the 64 development arenas at home and in flat 2
(the starts: s1 +0.71 and +0.80, s2 +0.54 and +0.70), and the last on the 16 test arenas.

**Expected** (CMA-ES):

- At generation 100 the mean at least as good as its start (not 0.05 below) at home and in flat 2: 50 %.
- At generation 600 above its start by 0.2 at home and in flat 2: 30 %.
- At generation 600 within 0.3 of the resident `oracle-sonar` (+1.27, +1.21) on the test arenas: 15 %.

**Actual** (CMA-ES). Both ran their 600 generations in the world before the fix (bfd9e9a, exp95); their means are scored
in the fixed world, each against its pupil scored on the same machine (s1 on the Mac; s2's generation 114 on the Mac,
300 on pc1, 599 on pc2). The nominal world gives the same digits on the Mac and the PCs (the pupil s2's 128 development
arenas), the robust one differs in 1 of 64. On the 64 development arenas, the mean minus its pupil, paired, nominal
(robust):

| Brain | Home | Flat 2 |
|---|---|---|
| s1, generation 113 | +0.296 ± 0.078 (+0.490 ± 0.080) | +0.256 ± 0.077 (+0.465 ± 0.106) |
| s1, generation 200 | +0.264 ± 0.082 (+0.249 ± 0.101) | +0.256 ± 0.078 (+0.406 ± 0.095) |
| s1, generation 500 | +0.290 ± 0.069 (+0.365 ± 0.097) | +0.242 ± 0.084 (+0.581 ± 0.101) |
| s1, generation 599 | **+0.345 ± 0.062** (+0.486 ± 0.076) | **+0.264 ± 0.074** (+0.454 ± 0.113) |
| s2, generation 114 | +0.312 ± 0.070 (+0.385 ± 0.080) | +0.364 ± 0.091 (+0.083 ± 0.112) |
| s2, generation 300 | +0.385 ± 0.067 (+0.377 ± 0.103) | +0.433 ± 0.072 (+0.328 ± 0.106) |
| s2, generation 599 | **+0.412 ± 0.063** (+0.454 ± 0.094) | **+0.318 ± 0.080** (+0.279 ± 0.090) |

The pupils there score +0.680 and +0.822 (s1) and +0.601 and +0.717 (s2), the means at generation 599 +1.025 and +1.085
(s1) and +1.014 and +1.036 (s2). From generation 113 to 599 s1 gains +0.049 ± 0.060 and +0.007 ± 0.066, s2 from 114
+0.101 ± 0.062 and −0.046 ± 0.085 (nominal; from 300 to 599 +0.028 ± 0.047 and −0.115 ± 0.054). On the 16 test arenas,
nominal (robust), the deaths of the 16 nominal and 16 robust episodes:

| Brain | Home | Flat 2 | Flat 4 | Flat 5 |
|---|---|---|---|---|
| s1, generation 599 (the Mac) | +0.969 (+0.576), 0 + 2 | +1.303 (+0.908), 0 + 1 | +0.399 (−0.029), 0 + 5 | −0.129 (−0.297), 4 + 6 |
| its pupil's gain, paired | +0.246 ± 0.121 (+0.188 ± 0.227) | +0.697 ± 0.185 (+0.461 ± 0.305) | +0.841 ± 0.188 (+0.624 ± 0.177) | +0.477 ± 0.135 (+0.706 ± 0.224) |
| s2, generation 599 (pc2) | +1.201 (+0.469), 0 + 1 | +1.115 (+1.099), 0 + 0 | +0.042 (−0.043), 4 + 5 | −0.391 (−0.514), 9 + 8 |
| its pupil's gain, paired | +0.498 ± 0.132 (+0.578 ± 0.255) | +0.184 ± 0.150 (+0.412 ± 0.215) | +0.336 ± 0.189 (+0.526 ± 0.159) | +0.067 ± 0.161 (+0.277 ± 0.181) |
| s2 − s1, paired, nominal | +0.232 ± 0.091 | −0.188 ± 0.157 | −0.357 ± 0.128 | −0.263 ± 0.197 |

- At generation 100 at least as good as the start at home and in flat 2 (50 %): yes, both seeds, 0.26–0.36 above it at
  generations 113 and 114.
- At generation 600 above the start by 0.2 at home and in flat 2 (30 %): yes, both (s1 +0.35 and +0.26, s2 +0.41 and
  +0.32), but all of it by about generation 100.
- At generation 600 within 0.3 of the resident `oracle-sonar` (+1.277 and +1.224, scored before the fixes) on the test
  arenas (15 %): s2 yes, 0.08 and 0.11 below it; s1 no, narrowly: 0.31 below at home, 0.08 above in flat 2.

CMA-ES lifts either pupil by about 0.3 on the development arenas in its first 100 generations and by nothing measurable
in the next 500. A guess, not checked: at sigma 0.02, with 8 episodes a candidate, what is left to gain drowns in the
fitness's noise. On the test arenas both pass their pupils in every flat, s2 in flat 5 by only 0.07 ± 0.16. The seeds
differ: s2 is 0.23 ± 0.09 above s1 at home and 0.36 ± 0.13 below it in flat 4, where it dies in 4 of 16 nominal episodes
(s1 in none), and in flat 5 in 9 (s1 in 4). The big flats stay the weak point; with the walls known s1's brain lives
there (exp96), so its map, more than its steering, is what fails.

## 94. The brain's map with the sonar's cone (2026-12-15)

**Question.** The brain's map puts walls 0.1–0.3 m out into the floor and closes doorways (exp91,
[#48](https://github.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/issues/48)). Does a sonar model with the
sonar's cone clear them, and does a brain gain from the cleaner map?

**Why.** The resident `oracle-sonar-map`, which plans on the brain's map, scores −0.52 and −0.47 at home and in flat
2, against +1.27 and +1.21 for the resident `oracle-sonar`, which plans on the sonar's true hits: shut in a room by
the map, it dies. The brain's inputs (danger, frontier, way) read the same map, and so does exp93's teacher, which
dies in 12–16 % of the episodes at home.

**Setup.** The map's sonar model, behind a flag (the old map stays the default: every brain so far learnt it). Now
the map marks the echo at its range on the centre ray and the cells along that ray free, while the sonar reads the
nearest of its rays (±8°). With the cone (Moravec and Elfes, 1985), the echo at range R makes the arc at R across the
cone (±8°) more occupied, the evidence split over the arc's cells, and the cone's inside up to R − 0.1 m free. The
surprise (a move much shorter than the body model expects, which marks three cells ahead) is changed too only if it
makes a large share of the stray cells.

1. The three home arenas filmed in exp91 (2000000–2000002) with the resident `oracle-sonar-map`: the old map, the
   old map without the surprise (its share), and the cone; the share of occupied cells by their distance from a true
   surface and how the oracle fares.
2. The digest teacher (exp93) on the 64 development arenas at home and in flat 2 with the cone, against the old map
   (+0.438 and +0.607).
3. If the teacher gains: a pupil taught on the cone's map (as exp93's, seed 1) against exp93's pupil on the
   development arenas (+0.71, +0.80), and the resident `oracle-sonar-map` with the cone on the 16 test arenas.

**Expected.**

- With the cone, the share of occupied cells 0.1–0.3 m out from a true surface below 15 % on the three arenas (now
  31–33 %): 50 %.
- Without the surprise, below 20 % (the surprise the main source): 30 %.
- With the cone, the resident `oracle-sonar-map` lives the whole episode in at least two of the three arenas (it
  died in all three): 55 %.
- The teacher with the cone above the teacher with the old map at home and in flat 2: 45 %.
- Its pupil above exp93's pupil at home and in flat 2: 30 %.

**Actual (1).** One nominal run per cell: the score, how long it lived, and the share of the map's occupied cells
0.1–0.3 m off the nearest true surface. † It died of the oracle's bug (below).

| Map                          | 2000000             | 2000001             | 2000002             |
|------------------------------|---------------------|---------------------|---------------------|
| old                          | −0.734, 549 s, 28 % | −0.601, 520 s, 33 % | −0.648, 1750 s, 31 % |
| old, no surprise             | +1.192, 1800 s, 25 % | −0.049, 1800 s, 32 % | −0.664, 786 s †, 32 % |
| cone                         | −0.238, 1800 s, 9 % | +0.059, 1800 s, 7 % | −0.745, 761 s †, 13 % |
| cone, no surprise            | +1.343, 1800 s, 9 % | −0.453, 1800 s, 5 % | +0.894, 1800 s, 6 % |
| old, the oracle fixed        | −1.088, 846 s, 30 % | −0.601, 520 s, 33 % | −0.861, 489 s, 27 % |
| cone, the oracle fixed       | −1.042, 829 s, 13 % | −1.026, 603 s, 18 % | +0.444, 1800 s, 11 % |

- The cone's stray share below 15 % in all three arenas: yes with the old oracle (9, 7 and 13 %); not with the fixed
  oracle (13, 18 and 11 %), because its walks, and so its maps, differ. Within 0.1 m of a true surface: 78–94 % of
  the cells with the cone, 56–64 % without.
- Without the surprise, below 20 %: no (25–32 %). The surprise is not the source, and it stays: it marks walls the
  sonar misses.
- With the cone, the oracle lives the whole episode in at least two of the three arenas: yes with the old oracle,
  where it died only of the bug; not with the fixed oracle (one of three). With the old map and the surprise, as the
  brains have it: none of the six runs (without the surprise two of three). Three arenas are too few to judge
  survival: one changed spot changes the whole walk. The fixed oracle's runs that died went off exploring with the
  only lit plate in another room and no way to it on the map, which is #48's problem itself.

**The oracle's bug.** In the two † runs it stood 0.125 m from a lit plate's centre, 6 mm from the spot it held,
awake till its battery ran out. The spot (where on the plate it stands, clear of everything) was searched up to 0.8
of the pad's radius (0.12 m) from the centre. But the oracle lies down only nearer than that, and it holds anywhere
within 0.3 of the radius (0.045 m) of its spot. Fixed in 1630495: the spot is now searched only within 0.8 − 0.3 of
the radius. This touches every oracle, also with the true walls: of the 64 plates in each flat's 16 test arenas, 4–7
had their spot beyond 0.075 m, and the fix moves some spot in 4–9 of the 16 arenas, so the Ladder's oracle rows may
move a little.

**Changed (before the results of 2 and 3).** Since the fix moves the oracle's scores, the test arenas run now, not
only if the teacher gains: the resident `oracle-sonar-map` with and without the cone, and the resident `oracle-sonar`
(the fix where the walls are true), in exp91's parts of the 16 test arenas at home and in flat 2 (flats 4 and 5
later). The teacher is scored by `planner2d score` (nominal and robust), with and without the cone. The cone is
`--sonar-cone` (evolve, score, film, distil; off by default).

**Actual (2).** The teacher on the 64 development arenas, with the cone − with the old map (`spider.paired`, nominal
(robust); pc2 at dda5ef0, so on the world before the tags' fix bfd9e9a, exp95):

| | Home | Flat 2 |
|---|---|---|
| Score | +0.046 ± 0.095 (−0.175 ± 0.121) | −0.093 ± 0.086 (−0.100 ± 0.093) |
| Arenas better, worse | 28, 36 (26, 38) | 31, 33 (30, 34) |
| Deaths of 64 | 10 → 6 (16 → 16) | 2 → 7 (9 → 12) |
| Blows | 7.2 → 10.2 (8.0 → 12.1) | 8.5 → 10.5 (8.4 → 9.8) |

On the Ladder's 16 test arenas (the Mac, the same old world), with the cone − without:

| | Home | Flat 2 | Flat 4 | Flat 5 |
|---|---|---|---|---|
| Score | −0.118 ± 0.182 (+0.154 ± 0.210) | −0.071 ± 0.124 (−0.345 ± 0.177) | +0.048 ± 0.151 (−0.091 ± 0.120) | −0.150 ± 0.231 (−0.115 ± 0.125) |
| Deaths of 16 | 2 → 2 (5 → 2) | 1 → 2 (2 → 4) | 11 → 9 (13 → 12) | 10 → 12 (13 → 13) |
| Blows | 6.7 → 8.1 (9.3 → 12.0) | 8.6 → 10.4 (6.9 → 11.4) | 11.9 → 15.9 (11.4 → 15.7) | 13.3 → 19.7 (13.9 → 19.4) |

`runs/exp94/teacher-cone-world-*`, the same runs without the per-arena files, match these to the digit.

**Actual (3).** The resident oracles on the 16 test arenas in exp91's four parts (pc2 at dda5ef0: the oracle fixed,
the old world as in exp91). The mean of the parts' means, nominal (robust); in how many of the 16 arenas it lived the
whole time; the blows:

| Oracle | Home | Flat 2 |
|---|---|---|
| `oracle-sonar`, exp91 | +1.273 (+1.089); 16 (15); 0.8 (1.6) | +1.210 (+1.183); 16 (16); 2.5 (2.2) |
| `oracle-sonar`, fixed | +1.277 (+1.083); 16 (15); 0.8 (1.8) | +1.224 (+1.168); 16 (16); 2.2 (2.5) |
| `oracle-sonar-map`, exp91 | −0.518 (−0.710); 2 (2); 3.1 (3.9) | −0.474 (−0.794); 3 (2); 4.5 (5.5) |
| `oracle-sonar-map`, fixed | −0.732 (−0.890); 1 (1); 2.9 (4.1) | −0.481 (−0.870); 4 (1); 4.3 (4.4) |
| `oracle-sonar-map`, fixed, cone | +0.138 (−0.817); 11 (2); 6.2 (7.1) | −0.057 (−0.538); 9 (5); 7.5 (8.2) |

- The fix barely moves `oracle-sonar` (+0.004 and +0.014). `oracle-sonar-map` with the old map moves by chance (home
  −0.214), and it still dies in nearly every arena.
- With the cone and the nominal sonar, `oracle-sonar-map` lives the whole time in 11 and 9 of the 16 arenas, against
  1 and 4 with the old map. With the robust sonar it gains little: 2 against 1 at home, 5 against 1 in flat 2. The
  robust sonar's beam is 3 to 20° wide (drawn for each episode); the cone is 8°.
- With the cone it bumps about twice as often (blows 2.9 → 6.2 at home, 4.3 → 7.5 in flat 2). Why was not looked into.
- Flats 4 and 5's parts were not run.

Against the expectations: the teacher with the cone above the teacher with the old map at home and in flat 2 (45 %:
no; at home +0.046 ± 0.095 nominal, within the noise, and down robust; down in flat 2); its pupil above exp93's pupil
(30 %: not run, as the teacher did not gain).

**Conclusions.**

- The cone makes the map much cleaner, and with the nominal sonar it saves the oracle that plans on that map. But the
  teacher, whose inputs read the same map, gains nothing, and every brain and oracle bumps more with it.
- With the robust sonar the cone's fixed 8° is mostly wrong (the beam is 3 to 20° wide), and the gain mostly goes.
- The cone stays off by default. Whether a better sensor model is worth more work: exp100 measures what the false
  walls cost when they go and nothing else changes.

## 95. Tags hidden in the flats' walls (2026-12-15)

**Question.** In the flats some tags hung where the camera could never see them. Fixed in bfd9e9a. What did they cost
the brains, and do the results in the flats stand?

**How it was found.** Looking into why exp93's teacher dies in the big flats (flat 4's arena 2000005, alone): at
156 s it stood on a lit plate, 2 cm from its centre, facing the tag 0.30 m away and 11° off, and did not see it. The
brain took the plate for gone (its "miss": on the plate, facing the tag, no tag), so for 1200 s it did not go back.
It charged at another plate until that went dark (201–243 s) and died at 363 s. The tag was inside a wall's post. A
flat's walls are rows of posts, and a tag could be inside or behind them in three ways:

- where a post touches its face: the faces' points (every 0.1 m) and the posts fall on regular grids, so a tag hangs
  exactly there now and then, inside the post or not by rounding;
- by the outline's outer corners: the last post of a row bulges up to 0.08 m past the other wall's face, and a tag
  near the corner was inside it;
- on a face with a box standing against it (thinner than 0.15 m, so the check of the tag's front passed).

Under the old rule, of the 800 tags in each flat's first 200 arenas, 14–47 were hidden (311 of 8000, 3.9 %; 5.6 and
5.9 % in flats 4 and 5), inside a post but for 5 at home and 10 in flat 8, which were behind one. In the
Ladder's 16 test arenas: home 2000008; flat 2: 2000002 and 2000015; flat 4: 2000005, 2000009 and 2000013; flat 5:
2000007 and 2000012.

**The fix** (`flat.hang`). A tag hangs on the first surface seen from the room: it moves out along its normal past
the posts its way meets within 0.15 m, 1 µm clear of them. The places drawn from stay as they were, so no other tag
moves, and the draw of an arena changes only where the rule that keeps tags out of each other's sight then decides
otherwise (3 of flat 8's 200 arenas). Of the 800 tags, 21–79 moved in each flat (525 of 8000): 336 by 1 µm (where
a post touches the face), 177 by 1 mm to 9.8 cm, and in flat 8 the 12 of the arenas drawn otherwise. Now every tag
is seen from its plate in every flat (`tests/test_flat.py`).

**Which results it spoiled.** Every result in the flats so far: the brains met the same hidden tags, so comparisons
between them hold, but every score is lower by what a hidden tag costs, most in the big flats. The training flats
had them too.

**Setup.** The Ladder's 16 test arenas in its four flats (home, 2, 4, 5), every arena's numbers (`score --each`),
commit bfd9e9a:

1. exp93's teacher against its runs in exp94 (the same arenas and noise, before the fix), arena by arena
   (`spider.paired`).
2. exp93's pupil (s1, round 4) and the mean of the CMA-ES from it at generation 113 (exp93), arena by arena.

**Expected.**

- The teacher's numbers change only in the arenas with a moved tag (the noise of a batch is one generator; if the
  arenas share its draws, others change too): 60 %.
- The teacher lives longer in flat 4's arenas 2000005 and 2000009 (it died there with no meal): 70 %.
- The teacher's mean in flat 4 up by at least 0.1 (nominal): 45 %.
- The CMA-ES mean above the pupil in at least three of the four flats (nominal): 45 %.

**Actual** (commit bfd9e9a, the Mac; nominal unless said).

- Only the arenas with a moved tag changed: yes. Of each flat's 32 runs (16 arenas, nominal and robust) 30, 27, 28
  and 28 are identical to the digit at home and in flats 2, 4 and 5, and every changed one had a moved tag. Flat
  2's 2000007, its tag moved by 0.6 µm, changed only in its blows' weight (robust, 0.372004 → 0.372005).
- The teacher lives longer in flat 4's 2000005 and 2000009: yes, 211 → 592 s and 308 → 403 s (0 → 3 and 0 → 1
  meals), but it still dies there and scores lower: −0.69 → −0.77 and −1.41 → −1.51. A robot that dies keeps only
  what went to its offspring (what its full battery could not hold); its meals here only refilled its battery, so
  living longer added nothing but blows (3 → 6 and 15 → 17).
- The teacher's mean in flat 4 up by at least 0.1: no, +0.036 ± 0.049 (−0.594 against −0.630). At home
  −0.082 ± 0.082, in flat 2 +0.066 ± 0.116, in flat 5 −0.020 ± 0.014; robust within 0.03 in every flat. Single
  arenas moved by up to 1.7, either way: at home 2000008 now dies at 523 s (+0.52 → −0.79); in flat 2 2000002 dies
  at 504 s (+0.02 → −0.63), and 2000015 lives the whole episode (−1.10 → +0.60). A tag seen or not changes the
  rest of the episode.
- The CMA-ES mean above the pupil in at least three of the four flats: yes, in flats 2, 4 and 5, by 0.51–0.56
  (2.8 standard errors each); at home +0.07 ± 0.17.

The three brains in the fixed world, on the same 16 arenas: nominal ± standard error (robust), and how often each
lived the whole episode.

| Brain | Home | Flat 2 | Flat 4 | Flat 5 |
|---|---|---|---|---|
| teacher v2 | +0.473 ± 0.185 (+0.066), 81 % | +0.817 ± 0.173 (+0.652), 94 % | −0.594 ± 0.180 (−0.917), 31 % | −0.654 ± 0.182 (−0.942), 38 % |
| pupil s1, round 4 | +0.723 ± 0.099 (+0.388), 100 % | +0.605 ± 0.188 (+0.448), 94 % | −0.442 ± 0.186 (−0.652), 62 % | −0.606 ± 0.137 (−1.002), 38 % |
| CMA-ES s1, the mean at generation 113 | **+0.791 ± 0.159** (+0.606), 94 % | **+1.111 ± 0.121** (+0.968), 100 % | **+0.123 ± 0.162** (−0.285), 81 % | **−0.058 ± 0.169** (−0.426), 62 % |
| generation 113 − pupil, arena by arena | +0.068 ± 0.171 (+0.218 ± 0.140) | +0.506 ± 0.181 (+0.521 ± 0.299) | +0.564 ± 0.201 (+0.368 ± 0.168) | +0.548 ± 0.196 (+0.577 ± 0.212) |
| generation 113 − teacher, arena by arena | +0.318 ± 0.279 (+0.540 ± 0.257) | +0.294 ± 0.106 (+0.317 ± 0.235) | +0.717 ± 0.210 (+0.632 ± 0.162) | +0.596 ± 0.250 (+0.516 ± 0.180) |

The pupil before the fix (exp93; the same arenas, noise and command): +0.707, +0.402, −0.471 and −0.654, so in
flat 2 the fix gave it +0.20. In the big flats generation 113 eats 6.0 and 5.6 meals an episode (the teacher 3.9
and 3.6, the pupil 4.7 and 3.9).

**Conclusions.**

- The hidden tags cost the brains little on the whole (the teacher's means moved by less than 0.09) but single
  arenas a lot, so results from before the fix compare with those after it only by their means, not arena by arena.
- The teacher's deaths in the big flats are not the hidden tags': in flat 4 it still dies in 11 of 16 arenas. One of
  them, looked into (2000001, no hidden tag; `spider.map_diag` and a trace of its target): the teacher plans its way
  across the unmapped part of the flat as if it were empty (`fast_reflex.path`: an unknown cell is free). Its way
  to its plate grew from 2.1 to 8.3 m as it mapped the walls, and it zigzagged in the kitchen for about 150 s. At
  205 s it switched to a plate nearer as the crow flies, whose way led into another room, and pushed into that
  room's wall till its battery died at 257 s.
- CMA-ES from the pupil (exp93) has passed both the pupil and its teacher, most in the big flats, where it lives the
  whole episode in 81 % and 62 % of them (the teacher 31 % and 38 %). In flat 2 its +1.11 comes near the resident
  `oracle-sonar`'s +1.21 (scored before the fix, [Ladder of knowledge](Ladder-of-knowledge)). It evolves in the
  old world: its run began before the fix.

**Added (09:25): the resident `oracle-sonar` in the fixed world.** The Ladder's reference for the brains that know
the chargers from the start was scored only in the old world (exp91; exp94 with the oracle fixed, at home and in flat
2). The same 16 test arenas in exp91's four parts of 4, with exp91's command and `--each`, at 24c54e1: home and flats
2 and 5 on the Mac, flat 4 on pc1 (`runs/exp95/oracle-sonar-{home,2,4,5}-{0..3}`).

Expected: within 0.1 of the old world's in every flat (exp94's +1.277 and +1.224 at home and in flat 2, exp91's
+0.86 and +0.58 in flats 4 and 5): 60 %; up by more than 0.05 in flat 4 or 5, where most tags hid: 35 %.

## 96. What the map costs: the walls known from the start (2026-12-15)

**Question.** In the big flats exp93's teacher lives the whole 30 minutes in only 31 % (flat 4) and 38 % (flat 5) of the
arenas (exp95). In flat 4's arena 2000001 it died at 257 s because of its map: A* takes the cells it has not mapped as
free, and the plate it heads for is the nearest in a straight line, so its way ran through walls it had not found yet.
The way grew from 2.1 to 8.3 m as the sonar found them; at 205 s it turned to another plate, and its battery ran out on
the way. How much of the big flats' deaths is the map's: how do the teacher and the brain do if they know the walls from
the start, as a robot that has lived in the flat for days would?

**The flag** (`--know-walls`, 89faf99; evolve, score and film). Before the first step the map holds every cell a post
overlaps (the walls, the built-in fixtures and the closed doors) as occupied, as sure as the map gets. The chargers are
known already (`--know-chargers 1`, as in the Ladder). The sonar and the camera go on as before, and the walls stay (the
forgetting is the plates'). With the flag, score reproduces arena by arena the monkeypatch that tried it first (the
teacher, flat 4, 2 arenas of 60 s); without it, exp95's teacher run in flat 4 is identical.

**Seen before the plan.** That monkeypatch on flat 4's arena 2000001 (in the Ladder's batch, `spider.map_diag`): with
the walls known the teacher lived the whole 1800 s, with 7 meals and 1 blow, and scored +0.79 (−1.14 with its own map).
It went from plate to plate through the doorways. One arena, picked because the teacher died there; the other arenas are
not seen.

**Setup.** The Ladder's 16 test arenas in its four flats (home, 2, 4, 5), the Ladder's command with `--know-walls`,
every arena's numbers (`score --each`), the Mac, commit 89faf99. Each run is paired arena by arena (`spider.paired`)
with its run in exp95 (the same arenas and noise, the fixed world):

1. exp93's teacher.
2. The mean of exp93's CMA-ES at generation 113, the best network so far.

**Expected** (nominal).

- The teacher's mean up by at least 0.3 in both flat 4 and flat 5: 55 %.
- The teacher's deaths in flats 4 and 5 (21 of the 32 arenas in exp95) at least halved: 50 %.
- The teacher's mean changes by less than 0.15 at home and in flat 2: 50 %.
- The brain (generation 113) gains less than the teacher in flats 4 and 5 together: it evolved with its own map, and
  already dies less (in 9 of the 32): 65 %.

If the teacher gains much, the map is what kills it in the big flats, and two ways follow: a better planner (a plate
chosen by the length of its way, unknown cells dearer) or a curriculum (start knowing the walls, then forget them). If
it gains little, the deaths come from elsewhere.

**Actual** (commit 89faf99, the Mac; nominal unless said).

- The teacher's mean up by at least 0.3 in both flat 4 and flat 5: yes, by +1.353 ± 0.180 and +1.360 ± 0.184 arena
  by arena, better in all 16 arenas of each.
- The teacher's deaths in flats 4 and 5 at least halved: yes, from 21 of the 32 arenas to none (robust: 25 to 2).
- The teacher's mean changes by less than 0.15 at home and in flat 2: no, +0.679 ± 0.192 at home (better in 15 of
  the 16 arenas; its 3 deaths there are gone) and +0.380 ± 0.114 in flat 2 (10 better, 5 worse).
- The brain (generation 113) gains less than the teacher in flats 4 and 5 together: yes, +0.86 against +1.36 (the
  mean of the two flats' gains). It dies in 1 of the 32 arenas (9 with its own map).

The two brains on exp95's arenas, with the walls known and with their own maps (exp95): nominal ± standard error
(robust), and how often each lived the whole episode; the gains arena by arena (`spider.paired`, robust in brackets).

| Brain | Home | Flat 2 | Flat 4 | Flat 5 |
|---|---|---|---|---|
| teacher v2, walls known | +1.153 ± 0.089 (+0.948), 100 % | +1.198 ± 0.107 (+1.105), 100 % | +0.759 ± 0.115 (+0.061), 100 % | +0.706 ± 0.078 (+0.371), 100 % |
| teacher v2, own map (exp95) | +0.473 ± 0.185 (+0.066), 81 % | +0.817 ± 0.173 (+0.652), 94 % | −0.594 ± 0.180 (−0.917), 31 % | −0.654 ± 0.182 (−0.942), 38 % |
| teacher: walls known − own map | +0.679 ± 0.192 (+0.882 ± 0.246) | +0.380 ± 0.114 (+0.453 ± 0.202) | +1.353 ± 0.180 (+0.978 ± 0.451) | +1.360 ± 0.184 (+1.313 ± 0.161) |
| generation 113, walls known | **+1.190 ± 0.108** (+1.044), 100 % | **+1.379 ± 0.090** (+1.320), 100 % | **+0.951 ± 0.091** (+0.708), 100 % | **+0.833 ± 0.103** (+0.707), 94 % |
| generation 113, own map (exp95) | +0.791 ± 0.159 (+0.606), 94 % | +1.111 ± 0.121 (+0.968), 100 % | +0.123 ± 0.162 (−0.285), 81 % | −0.058 ± 0.169 (−0.426), 62 % |
| generation 113: walls known − own map | +0.399 ± 0.182 (+0.438 ± 0.182) | +0.268 ± 0.067 (+0.351 ± 0.101) | +0.828 ± 0.148 (+0.993 ± 0.157) | +0.891 ± 0.145 (+1.133 ± 0.147) |
| walls known: generation 113 − teacher | +0.037 ± 0.077 (+0.096 ± 0.142) | +0.181 ± 0.044 (+0.215 ± 0.061) | +0.192 ± 0.130 (+0.647 ± 0.418) | +0.127 ± 0.073 (+0.336 ± 0.163) |

Robust, the teacher now lives the whole episode in 100, 100, 88 and 100 % of the arenas (69, 88, 19 and 25 % with
its own map), generation 113 in 100, 100, 100 and 94 % (94, 88, 50 and 38 %). Knowing the walls, the teacher eats
7.3 and 7.2 meals an episode in the big flats (3.9 and 3.6 with its own map).

The teacher's two robust deaths, both in flat 4, looked into (`spider.map_diag`, and a trace of its memory):

- 2000015 (−6.42: 73 blows, touching for 1115 s). Its way ran through a known wall: A* priced a step into a wall as
  a step near one, so it crossed the wall rather than go 4 m along it to a narrow doorway, and the teacher pushed
  into the wall. Opened as [issue 49](https://github.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/issues/49).
  Without this arena the teacher's robust mean in flat 4 is +0.493.
- 2000002 (−0.75, dead at 1288 s): the memory's, not the map's. At 7 s and 122 s the camera missed the lit tags of
  plates 2 and 3 at the decision the robot reached them (it misses one decision in ten), and the memory held each
  dark for 1200 s. The robot charged at plates 1 and 0 till each went dark, then from 300 s slept on plate 0, since
  it held every plate dark. At 1207 s plate 2's ban ended: it got up with a quarter of its battery and died 4.8 m
  short of that plate, 12 m away, past plates 3 and 1, lit but still held dark. A count over the 16 arenas of each
  flat (the teacher, walls known, robust): such bans of a lit plate, 60 s or longer, come 12–22 times in a flat and
  hit 7–13 of its 16 robots. Opened as
  [issue 50](https://github.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/issues/50); exp95's hidden tags did the
  same through tags never seen.

**Conclusions.**

- The map is most of what kills the teacher in the big flats: knowing the walls, it lives in every arena (nominal)
  and gains about 1.35 there. Its own map costs it at home and in flat 2 too (0.68 and 0.38).
- The brain loses less to its own map than the teacher (+0.86 against +1.36 in the big flats): CMA-ES has learnt to
  get round part of the map's faults. Knowing the walls it is still the better of the two, by 0.04–0.19, and comes
  within 0.17 of the resident `oracle-seen` in every flat (above it in flat 2; the oracle was scored before exp95's
  fix).
- The ways on: a better map and way for the brain's own map (issues 48 and 49), or a curriculum that starts
  knowing the walls and then forgets them, or the walls known for good, which on the robot needs it to find where it
  is in a map it keeps. The user's choice.
- Two flaws of the digest's hand-made parts show even with the walls known: the way through a known wall (issue 49,
  exp97) and the plate memory's false bans (issue 50).

## 97. The way's wall cost (2026-12-15)

**Question.** In exp96 the teacher, knowing the walls, still died in flat 4's arena 2000015 (robust): its way went
through a known wall (issue 49). Does pricing the walls fix that? And what does it do with the brains' own maps, in
which a cell may be held as a wall by a false echo?

**The flag** (`--wall-cost W`, c064eae; evolve, score and film). A step into a cell the map holds as an obstacle costs
W free steps more, as sure as the map is of it: W × (g − OBSTACLE) / (LIMIT − OBSTACLE), so W for a known wall and a
third of it for one echo. 0 is the old way. In the test (a wall with a one-cell doorway, 7 m out of the way) the way
crosses the wall at W = 30 and goes round from W = 50. W = 200 is used here: a known wall then costs as much as 20 m
of free floor.

**Seen before the plan.** Nothing run with the flag but the test. The other robust death in exp96, 2000002, is the
memory's (issue 50), which the cost does not touch.

**Setup.** Exp96's command and arenas (the Ladder's 16 test arenas in its four flats, `score --each`) with
`--wall-cost 200`, commit c064eae, on pc1 and the Mac. Each run is paired arena by arena with its run without the cost:

1. The teacher with the walls known, against exp96.
2. The teacher with its own map, against exp95.
3. Generation 113 with the walls known (against exp96) and with its own map (against exp95).
4. A check on pc1: the teacher with its own map in flat 4 and `--wall-cost 0` must match exp95's run on the Mac to
   the digit; if it does not, pc1's runs cannot be paired with the Mac's.

**Expected** (nominal unless said).

- With the walls known, the teacher lives the whole episode in 2000015 (robust): 70 %; 2000002 still dies: 85 %.
- With the walls known, the teacher's mean within 0.1 of exp96's in every flat: 60 %.
- With its own map, the teacher's mean in flats 4 and 5 together up by at least 0.1: 35 %.
- With its own map, no flat's mean down by more than 0.1 (the teacher's or the brain's): 60 %.
- The brain gains less from the cost than the teacher, with its own map: 60 %.
- pc1 matches the Mac to the digit: 75 %.

If the cost helps, it becomes the default (issue 49, the user's call) and the brains retrain with it; if not, the way
waits for a better map (issue 48).

**Actual.** The paired differences with the cost (nominal ± its standard error over the 16 arenas; robust in
brackets):

| Brain, map | Home | Flat 2 | Flat 4 | Flat 5 |
|---|---|---|---|---|
| Teacher, walls known (− exp96) | −0.004 ± 0.004 (+0.001) | 0.000 ± 0.000 (+0.003) | +0.001 ± 0.001 (+0.417) | −0.044 ± 0.051 (+0.093) |
| Teacher, own map (− exp95) | +0.075 ± 0.078 (+0.164) | 0.000 ± 0.000 (−0.080) | −0.026 ± 0.019 (−0.003) | +0.012 ± 0.010 (+0.034) |
| Gen 113, walls known (− exp96) | 0.000 ± 0.000 (+0.021) | 0.000 ± 0.001 (+0.002) | 0.000 ± 0.000 (+0.007) | −0.001 ± 0.001 (+0.014) |
| Gen 113, own map (− exp95) | +0.072 ± 0.072 (−0.083) | 0.000 ± 0.000 (0.000) | +0.002 ± 0.002 (−0.011) | +0.021 ± 0.013 (−0.001) |

- Flat 4's 2000015 (the teacher, the walls known, robust) lives the whole 1800 s: +0.169 against −6.422, which is
  +0.412 of flat 4's robust +0.417. 2000002 still dies, at 804 s instead of 1288 s (issue 50).
- Most arenas do not change: 78 of the 512 (16 arenas, nominal and robust, in 16 runs) differ by more than 0.005 or
  in how long the robot lived. Deaths go both ways. Five robots that died now live: 2000015 above; with its own map,
  the teacher at home in 2000008 (nominal), 2000000 and 2000001 (robust); generation 113 at home in 2000013
  (nominal). Four that lived now die: the teacher with the walls known in flat 5's 2000003 (nominal, at 1385 s); the
  teacher with its own map at home in 2000006 (robust, at 1796 s) and in flat 2's 2000010 (robust, at 1511 s);
  generation 113 with its own map at home in 2000006 (robust, at 1698 s).
- Flat 5's 2000004 (the teacher, the walls known, robust) gains the most without a death: −1.255 → +0.385, 36 blows
  against 6.
- Flat 5's 2000003 (`runs/exp97/diag-teacher-walls-5-2000003-nominal*.txt`, with and without the cost) is a near
  thing either way. Both robots charge on plate 2 till it goes dark at about 480 s and sleep there till 1260 s,
  though plates 1, 0 and 3 light again at 870, 1140 and 1170 s. They wake with 0.40 and 0.36 of a battery and go to
  plate 0, 10.6 m away as the crow flies. Without the cost the robot is 0.5 m from it at 1380 s with 0.055 left, and
  charges. With the cost it has 0.038 less from 480 s on (on the way to plate 2 it touched for 10.6 s from 360 s to
  390 s, against 4.8 s), touches for 4 s more just after waking, and dies 1 m short at 1385 s.
- pc1's check (`--wall-cost 0`, the teacher with its own map in flat 4) matches exp95's run on the Mac byte for byte
  (the `--each` file), so pc1's runs pair with the Mac's.
- Five of the Mac's six runs (all but the teacher's flat 4) started after `fast_reflex.py` had taken `--dark-after`
  (bf7fcb0) in the working tree, four of them after `planner2d.py` had too. At its default it is the old rule (the
  pinned tests pass unchanged); exp98 checks that on a whole run.

Against the expectations: 2000015 lives and 2000002 still dies (70 % and 85 %: yes); with the walls known the
teacher's means stay within 0.1 of exp96's (60 %: yes, the largest change −0.044); with its own map flats 4 and 5 are
not up by 0.1 (35 %: no, −0.026 and +0.012); with their own maps no flat's mean drops by more than 0.1 (60 %: yes, on
the robust line too); the brain does not gain less than the teacher (60 %: no, +0.024 a flat on average against
+0.015; the robust line has it the other way, −0.024 against +0.029; all within the noise); pc1 matches the Mac (75 %:
yes).

**Conclusions.**

- The cost does what it was made for: 2000015, whose way crossed a known wall, lives.
- Otherwise it changes little. The nominal means move by 0.075 at most. The robust ones move more, by up to 0.417,
  where a single arena swings by more than 1: a death that comes or goes, or flat 5's 2000004. The deaths it saves
  and makes look like chance: the way differs a little, and a robot that is near the end of its battery either way
  goes one way or the other.
- It does not rescue the brains' own maps in flats 4 and 5: the teacher's means there stay at −0.62 and −0.64,
  against +0.76 and +0.66 with the walls known. The false walls themselves (issue 48) need fixing.
- In 2000003 the robot sleeps 13 minutes on a dark plate, though plate 1 has been lit since 870 s, and wakes with
  little to spare. When the teacher wakes is worth a look.
- Harmless on average and right in principle; whether it becomes the default is the user's call.

## 98. A plate held dark only after misses in a row (2026-12-15)

**Question.** One decision on a plate, facing its tag, with the tag out of sight holds the plate dark for 15 to 20
minutes, and the camera misses a lit tag now and then: issue 50 counts 12 to 22 such bans of 60 s or more in each
flat's 16 arenas, and one of them killed 2000002 in flat 4 in exp96. Does waiting for a few misses in a row fix it,
and what is that worth to the teacher and to the brain?

**The flag** (`--dark-after K`, bf7fcb0; evolve, score and film). The memory holds a plate dark only once K decisions
in a row have found the robot on it, facing its tag, with the tag out of sight; a sighting starts the count again.
K = 1 is the old rule. K = 4 is used here: four random misses in a row (`MISS` 0.1 a decision) come once in 10,000
decisions; sitting down and getting up (`BLINK`) can still make four, but rarely; a dark plate is found 3 s later
than before (a decision a second).

**Seen before the plan.** The test, and one arena: with K = 4 the teacher (the walls known, robust) lives the whole
1800 s in flat 4's 2000002, which killed it in exp96 (+0.063 against −0.753, 7 meals).

**Setup.** Exp96's command and arenas with `--dark-after 4` and no wall cost, commit bf7fcb0, on pc1 and the Mac.
Each run is paired arena by arena with its run with K = 1:

1. The teacher with the walls known, against exp96.
2. The teacher with its own map, against exp95.
3. Generation 113 with the walls known (against exp96) and with its own map (against exp95).
4. The long false bans (a lit plate held dark for 60 s or more) counted again with K = 4, as in issue 50: the
   teacher, the walls known, robust, the 16 arenas of each flat.

**Expected** (nominal unless said).

- The long false bans down by 90 % or more in every flat: 70 %.
- With the walls known, the teacher's mean up in at least 3 of the 4 flats: 65 %.
- With the walls known, no robust death of the teacher in flat 4 but 2000015's (the way's, issue 49): 60 %.
- With its own map, the teacher's mean up in at least 3 of the 4 flats: 55 %.
- No flat's mean down by more than 0.05 (either brain, either map), the price of finding a dark plate later: 65 %.
- Generation 113 gains less than the teacher (the mean of the 8 pairs): 60 %; it evolved with the old rule and may
  have learned to live with it.

If it helps, K = 4 becomes the default (the user's call) and the brains train with it.

**Actual.** The paired differences with K = 4 (nominal ± its standard error over the 16 arenas; robust ± its own in
brackets). The teacher's runs with the walls known ran on the Mac, the rest on pc1; with K = 1 pc1's runs of exp95's
and exp96's arenas match the Mac's in 383 of their 384 episodes (below), so the numbers are the same against either.

| Brain, map | Home | Flat 2 | Flat 4 | Flat 5 |
|---|---|---|---|---|
| Teacher, walls known (− exp96) | +0.052 ± 0.025 (+0.130 ± 0.083) | +0.046 ± 0.044 (+0.029 ± 0.063) | +0.091 ± 0.043 (+0.227 ± 0.206) | +0.008 ± 0.058 (+0.175 ± 0.097) |
| Teacher, own map (− exp95) | +0.208 ± 0.165 (+0.131 ± 0.256) | +0.161 ± 0.123 (+0.001 ± 0.183) | −0.113 ± 0.134 (−0.004 ± 0.132) | −0.241 ± 0.185 (−0.066 ± 0.145) |
| Gen 113, walls known (− exp96) | +0.082 ± 0.068 (−0.013 ± 0.145) | −0.291 ± 0.181 (−0.035 ± 0.075) | +0.017 ± 0.112 (−0.083 ± 0.136) | −0.199 ± 0.155 (−0.129 ± 0.125) |
| Gen 113, own map (− exp95) | +0.218 ± 0.170 (+0.182 ± 0.132) | +0.039 ± 0.110 (−0.040 ± 0.134) | +0.034 ± 0.099 (+0.094 ± 0.123) | −0.011 ± 0.173 (−0.072 ± 0.102) |

- The long false bans are gone. With K = 1 the teacher (the walls known, robust) held a lit plate dark for 60 s or
  more 22, 18, 12 and 16 times at home and in flats 2, 4 and 5, in 12, 13, 7 and 8 of the 16 robots; with K = 4,
  never. A lit plate's misses fall from 553 to 577 a flat to 2 to 4; a dark plate's go from 100 to 106 up to 117 to
  123 (`spider.false_bans`, `runs/exp98/bans-teacher-walls-*`; a miss here is a rise of the plate's count).
- The teacher with the walls known dies in 1 of its 128 episodes, against 2. Flat 4's 2000002 and 2000015 (robust)
  live: 2000002 was the false ban's death (+0.063 against −0.753), and 2000015, the way's (issue 49), scores −3.42
  alive with 49 blows (−6.42 dead with 73). Flat 5's 2000003 (nominal) dies at 1389 s, as it did with the wall cost
  in exp97 (1385 s).
- Generation 113 with the walls known dies in 8 of 128, against 2: at home in 2000000 (robust, at 802 s), in flat 2's
  2000010 (nominal, 503 s), in flat 4's 2000009 and 2000011 (robust, 830 and 1437 s), and in flat 5's 2000007 and
  2000013 (nominal, 564 and 1524 s) and 2000002 (robust, 782 s); flat 5's 2000003 (nominal) now lives.
- Flat 2's 2000010 (generation 113, the walls known, nominal; `runs/exp98/diag-gen113-walls-2-2000010-*` and a log of
  each decision from 30 s on). The robot sleeps on plate 3, 0.03 m from its stand point and 0.33 rad from its
  tag; the plate runs out at 32 s, and the robot gets up at 36 s. At 38 s it faces the tag within 0.3 rad and does not
  see it. With K = 1 that miss holds the plate dark: the robot leaves for plate 0 and lives (1.126). With K = 4 it
  starts the count; at 39 s the robot has turned 0.60 rad away and the count starts again. For the next 470 s it
  stands awake 0.01 to 0.12 m from the stand point, turned 0.25 to 1.23 rad from the tag, and faces it within 0.3 rad
  at only 4 decisions, never two in a row, till its battery runs out at 503 s (506 s in the Mac's replay).
- Nothing else would have told the memory: its meal rule, which holds eaten food gone, is off with docks, as forage2d
  gives it `vanishes = pad is None` (a dock never ran out before `--reserve`). Exp99 asks about that.
- With K = 1 the new code matches exp97's run byte for byte (the teacher with the walls known in flat 4,
  `--wall-cost 200`: `runs/exp98/check-teacher-walls-4-w200-k1.tsv`), so K = 1 is the old rule.
- pc1 and the Mac do not always agree, and K = 4 makes it worse. Run again on the Mac, two of the runs above
  (generation 113 with the walls known in flats 2 and 5) differ in 5 and 2 of their 32 episodes, by up to 1.34
  (flat 2's 2000014, robust: 0.894 with 8 meals on pc1, −0.450 with 3 on the Mac). Each machine gives its own result
  again at bf7fcb0 and at 8f113ca (exp99's commit, the new flag off), so the code is not the cause. With K = 1, pc1's
  runs of exp95's and exp96's arenas (`runs/exp99/k1-*`) differ from the Mac's in 1 of 384 episodes, by less than
  0.1. Most likely a robot standing askew by a dark plate is chaotic, and the last bit of a sine on ARM or on x86
  tips it one way or the other. The pairs here and in exp99 are made on one machine.

Against the expectations: the long false bans fall by 90 % or more in every flat (70 %: yes, 68 → 0); with the walls
known the teacher's mean goes up in at least 3 of the 4 flats (65 %: yes, in all 4, and on the robust line too); with
the walls known no robust death of the teacher in flat 4 but 2000015's (60 %: yes, 2000015 lives too); with its own map
the teacher's mean goes up in at least 3 of the 4 flats (55 %: no, in 2); no flat's mean drops by more than 0.05 (65 %:
no, the teacher with its own map in flats 4 and 5, generation 113 with the walls known in flats 2 and 5); generation
113 gains less than the teacher over the 8 pairs (60 %: yes, −0.014 against +0.027; robust −0.012 against +0.078).

**Conclusions.**

- K = 4 does what it was made for: the long false bans are gone, and the teacher, which knows the walls, gains in all
  four flats and loses no robot in flat 4.
- But it opens a hole that K = 1 hid. The memory learns that a dock is dark only by the camera, and a robot that
  stands by one askew never learns it. K = 1 caught such plates by one lucky decision; K = 4 needs four in a row.
  Flat 2's 2000010 shows it; how many of generation 113's 6 new deaths and of the losses elsewhere come from it,
  exp99 shows.
- The dock's memory needs another way to learn that a dock ran out: exp99.

## 99. A plate held dark once its charge stops (2026-12-15)

**Question.** With K = 4 (exp98) generation 113 died in 8 of its 128 episodes with the walls known, against 2 with
K = 1. In one of them (flat 2's 2000010, nominal) it charged on plate 3 till the plate ran out, woke, and stayed by it
till its battery ran out at 506 s. It stood 0.02 to 0.09 m from the plate but turned 0.5 to 1.1 rad from its tag, so it
was never "there", and its memory never held the plate dark. The memory learns that a plate is dark only from the
camera: standing on the plate, facing its tag within 0.3 rad, not seeing it (K decisions in a row). Its meal rule,
which held eaten food gone, is off with docks: forage2d gives it `vanishes = pad is None`, as a dock was food that never
runs out before `--reserve`. Does holding a plate dark when its charge stops save those deaths?

**The flag** (`--dark-when-emptied`, 41cf9b9 and 8f113ca; evolve, score and film). A charge that stops while the robot
still asks to sleep holds the plate under it dark, as one found dark: a miss, so 1200 s for the teacher and 1314 s for
generation 113. The world gets a robot up only when it asks, and its charging works or fails for the whole sleep, so the
charge stops under a sleeper only when the plate runs out. The brain senses its charging already.

**Seen before the plan.** The test, and one arena: generation 113 in flat 2's 2000010 (nominal, the walls known,
K = 4) lives the whole 1800 s with the flag: 1.127 and 8 meals, against −0.878 without it (dead at 506 s) and 1.126
with K = 1. A first version held the plate dark for `regrow` alone (889 s for both brains, as after a meal): 0.272
there, 7 meals. Only `regrow × exp(growth)` was ever used before, so only it was tuned by evolution, and it matches
the refill (1200 to 2400 s).

**Setup.** Exp98's runs (K = 4, no wall cost) with `--dark-when-emptied`, commit 8f113ca, on pc1 and the Mac. Each run
is paired arena by arena with its exp98 run:

1. The teacher, with the walls known and with its own map.
2. Generation 113, with the walls known and with its own map.

**Expected** (nominal unless said).

- Generation 113, the walls known: deaths down from 8 to 4 or fewer of its 128 episodes: 60 %.
- Generation 113, the walls known: its mean up in at least 3 of the 4 flats: 60 %.
- The teacher, the walls known: its mean up in at least 3 of the 4 flats: 50 %. It now gets up as soon as its plate
  runs out, not 4 decisions later, but that is only a few seconds a meal.
- No flat's mean down by more than 0.05 (either brain, either map): 60 %.
- Generation 113 with the walls known at least as good as with K = 1 (exp96), over the 8 pairs (4 flats, nominal and
  robust): 50 %.

If it helps, K = 4 with the flag becomes the default (the user's call), and the brains train with it.

**Actual.** The paired differences with the flag, against exp98 (nominal ± its standard error over the 16 arenas;
robust ± its own in brackets; each pair ran on one machine, the teacher's with the walls known on the Mac, the rest on
pc1):

| Brain, map | Home | Flat 2 | Flat 4 | Flat 5 |
|---|---|---|---|---|
| Teacher, walls known | +0.038 ± 0.069 (+0.067 ± 0.086) | −0.007 ± 0.028 (+0.096 ± 0.048) | −0.003 ± 0.022 (−0.180 ± 0.200) | +0.017 ± 0.056 (−0.108 ± 0.093) |
| Teacher, own map | −0.330 ± 0.225 (−0.105 ± 0.269) | −0.051 ± 0.139 (+0.068 ± 0.144) | +0.202 ± 0.150 (−0.078 ± 0.170) | +0.280 ± 0.139 (+0.033 ± 0.131) |
| Gen 113, walls known | −0.057 ± 0.104 (+0.268 ± 0.147) | +0.352 ± 0.172 (+0.020 ± 0.100) | +0.094 ± 0.064 (+0.114 ± 0.177) | +0.218 ± 0.153 (+0.200 ± 0.102) |
| Gen 113, own map | −0.082 ± 0.107 (+0.057 ± 0.128) | +0.017 ± 0.130 (+0.258 ± 0.155) | −0.032 ± 0.071 (+0.072 ± 0.112) | +0.097 ± 0.151 (+0.131 ± 0.095) |

K = 4 with the flag against the old rule, K = 1 without it (exp96 for the teacher with the walls known; for the rest,
pc1's own runs of exp95's and exp96's arenas, `runs/exp99/k1-*`):

| Brain, map | Home | Flat 2 | Flat 4 | Flat 5 |
|---|---|---|---|---|
| Teacher, walls known | +0.091 ± 0.081 (+0.198 ± 0.078) | +0.039 ± 0.038 (+0.124 ± 0.048) | +0.088 ± 0.039 (+0.047 ± 0.052) | +0.025 ± 0.014 (+0.066 ± 0.043) |
| Teacher, own map | −0.122 ± 0.202 (+0.026 ± 0.038) | +0.110 ± 0.052 (+0.069 ± 0.096) | +0.088 ± 0.080 (−0.082 ± 0.113) | +0.039 ± 0.136 (−0.032 ± 0.044) |
| Gen 113, walls known | +0.025 ± 0.091 (+0.255 ± 0.093) | +0.061 ± 0.035 (−0.015 ± 0.059) | +0.111 ± 0.094 (+0.031 ± 0.157) | +0.019 ± 0.042 (+0.071 ± 0.070) |
| Gen 113, own map | +0.136 ± 0.175 (+0.239 ± 0.089) | +0.056 ± 0.116 (+0.217 ± 0.148) | +0.003 ± 0.109 (+0.167 ± 0.101) | +0.086 ± 0.106 (+0.058 ± 0.102) |

- Against the old rule 28 of the 32 numbers are up, and only 2 down by more than 0.05 (the teacher with its own map,
  at home and in flat 4's robust line). Over each brain's 8 pairs: the teacher +0.045 (robust +0.052), generation 113
  +0.062 (robust +0.128). With the walls known the teacher is up in all 8.
- Generation 113 with the walls known dies in 3 of its 128 episodes: 8 in exp98, 2 with K = 1. Seven of exp98's deaths
  are saved, flat 2's 2000010 among them. Flat 5's 2000003 (nominal) dies at 1504 s, as with K = 1, and flat 4's
  2000013 (robust) is new.
- Flat 4's 2000013 (`runs/exp99/diag-gen113-walls-4-2000013-robust.*`): plates 3, 0 and 2 run out under the robot one
  after another (dark by 120, 210 and 330 s), and it leaves each soon after for the next. From 450 s it lies down
  again and again by lit plate 1, 0.2 to 0.4 m from its stand point, outside the pad's 0.15 m: 100 sleeps, no charge,
  dead at 1068 s. With K = 1 and in exp98 its way differed and it lived (8 meals). Generation 113 lies down off a pad
  like this in other runs too, with the flag or without: 40 sleeps or more in 2 of the 512 episodes with K = 1 and in
  3 with the flag; the teacher never.
- The teacher with the walls known dies once, as in exp98: flat 4's 2000015 (robust) at 1581 s, the same second as in
  exp96, the way through a wall (issue 49) that the wall cost fixed in exp97. Flat 5's 2000003 lives again.
- With their own maps the deaths barely move: the teacher's 56 of 128 (58 in exp98, 57 with K = 1), generation 113's
  27 (27 and 31). At home the teacher loses 0.330 against exp98, which had dodged 6 of K = 1's deaths there: the flag
  brings 5 of them back, 3 at the same second as with K = 1 (2000003 and 2000008 nominal, 2000013 robust). It sets the
  robot back on K = 1's way, which meets the own map's dead ends (issue 48).
- Run again on the Mac, pc1's run of generation 113 with the walls known in flat 2 matches in all its 32 episodes
  (K = 4 alone: 7 of 64 differed, exp98).
- The plan's 0.02 to 0.09 m and 0.5 to 1.1 rad for flat 2's 2000010 held for its first 30 s awake; over the whole
  470 s they are 0.01 to 0.12 m and 0.25 to 1.23 rad, and it faced the tag within 0.3 rad at 4 single decisions
  (exp98).

Against the expectations: generation 113 with the walls known dies 4 times or fewer (60 %: yes, 3); its mean goes up in
at least 3 of the 4 flats (60 %: yes, in flats 2, 4 and 5; home −0.057); the teacher's with the walls known goes up in
at least 3 (50 %: no, in 2; flats 2 and 4 down by 0.007 and 0.003); no flat's mean drops by more than 0.05 (60 %: no,
the teacher with its own map at home and in flat 2, generation 113 at home with either map); generation 113 with the
walls known at least as good as with K = 1 over the 8 pairs (50 %: yes, +0.070 on average, up in all four flats).

**Conclusions.**

- The flag closes the hole K = 4 opened: a dock that runs out under a sleeper is held dark at once, as K = 1 did by
  luck. Generation 113 with the walls known is back to K = 1's deaths, and its run no longer differs between machines
  (the one tried).
- K = 4 and the flag together beat the old rule in 28 of 32 numbers, for the teacher and for the brain that evolved
  with the old rule. Small gains (0.05 a flat on average), but nearly everywhere.
- What is left is not the memory: the way through walls (2000015, issue 49), the own map's dead ends (issue 48), and
  generation 113 lying down off a pad (2000013).
- K = 4 with the flag is a candidate default; whether it becomes one, and whether the brains train with it, is the
  user's call.

## 100. What the false walls cost: the own map cleaned of them (2026-12-15)

**Question.** With their own maps the brains lose much of what they get with the walls known from the start (exp96,
exp99): the teacher 0.31 to 1.35 a flat (nominal), generation 113 0.27 to 0.94, and the teacher dies in 56 of its 128
episodes against 1. Two causes are lumped there. The false walls (issue 48): the map puts walls 0.1 to 0.3 m out into
the floor, from the sonar's side rays and the surprise, and they can close a doorway. And the walls not yet seen: the
way runs through the unknown, 1 a cell, into walls and dead ends. How much of the loss is the false walls'?

**The flag** (`--clean-map`, c41c2da; evolve and score; a diagnostic, as `--know-walls`). The map never holds a cell
off every true surface as more than unknown (0). A cell is on a surface if its centre is inside a post or within
0.1 m of its edge (`spider.map_diag`'s measure). A flat's square edge lies outside the flat, so every surface the robot
can sense is a post. Only the false walls go; the true echoes, the free cells and the memory stay as they were.

**Seen before the plan.** The test: the test brain at home for 120 s holds 5 to 12 of its 22 to 41 occupied cells off
every surface in four arenas (1 of 16 in a fifth), and none with the flag. And exp99's gaps, walls known − own map
(nominal (robust); the teacher's walls known on the Mac, the rest on pc1):

| Brain | Home | Flat 2 | Flat 4 | Flat 5 |
|---|---|---|---|---|
| Teacher | +0.892 (+1.054) | +0.309 (+0.509) | +1.352 (+1.107) | +1.346 (+1.412) |
| Gen 113 | +0.288 (+0.454) | +0.273 (+0.119) | +0.936 (+0.858) | +0.824 (+1.146) |

**Setup.** Exp99's runs with their own maps (K = 4 with `--dark-when-emptied`, no wall cost), with `--clean-map`,
commit c41c2da, all on pc1, on the same 16 test arenas of each flat, nominal and robust:

1. The teacher and generation 113 with the clean map, each paired arena by arena with its exp99 run.
2. The teacher with the walls known, again on pc1 (exp99's ran on the Mac), so that each gap is one machine's.
3. A control: generation 113's own map in flat 2 without the flag at c41c2da, which must match exp99's to the digit.

The share of the gap the clean map recovers: (clean − own) / (walls known − own), the means over the arenas.

**Expected** (nominal unless said).

- The teacher's clean map recovers at least a third of its gap in flats 4 and 5 together: 45 %.
- It recovers more than two thirds: 15 %.
- The teacher's deaths with its own map, 56 of 128, fall by a quarter or more (to 42 or fewer): 45 %.
- Generation 113 recovers a smaller share of its gap in flats 4 and 5 than the teacher: 55 %. It evolved with the
  false walls and may lean on them.
- No flat's mean down by more than 0.1 with the clean map (either brain): 75 %.

If the clean map recovers over half the gap, the way on is a better sensor model (issue 48). If under a quarter, the
loss is the walls not yet seen: then a curriculum, or walls known for good, as for a robot that has lived in its flat
for days (the user's call).

**Actual.** The clean map − the own map (exp99), paired arena by arena (nominal ± its standard error over the 16
arenas; robust ± its own in brackets; all on pc1), and the share of the gap (walls known − own map) it recovers:

| Brain | Home | Flat 2 | Flat 4 | Flat 5 |
|---|---|---|---|---|
| Teacher | +0.441 ± 0.212 (+0.498 ± 0.264) | +0.215 ± 0.100 (+0.230 ± 0.200) | +0.389 ± 0.178 (+0.677 ± 0.240) | +0.023 ± 0.168 (+0.214 ± 0.181) |
| Its share | 49 % (47 %) | 70 % (45 %) | 29 % (61 %) | 2 % (15 %) |
| Gen 113 | +0.156 ± 0.153 (+0.121 ± 0.193) | +0.153 ± 0.097 (+0.060 ± 0.054) | +0.152 ± 0.129 (+0.163 ± 0.134) | −0.011 ± 0.104 (+0.067 ± 0.069) |
| Its share | 54 % (27 %) | 56 % (51 %) | 16 % (19 %) | −1 % (6 %) |

The score's two parts, clean − own a run, nominal (robust): the energy gained, and the price of the touching and the
blows (60 / life × (0.01 a second touching + 1 a blow at full speed)); the score is the first less the second:

| Brain | Part | Home | Flat 2 | Flat 4 | Flat 5 |
|---|---|---|---|---|---|
| Teacher | Energy | +0.403 (+0.621) | +0.209 (+0.244) | +0.638 (+0.987) | +0.214 (+0.382) |
| | Touch, blows | −0.038 (+0.123) | −0.006 (+0.014) | +0.248 (+0.311) | +0.191 (+0.168) |
| Gen 113 | Energy | +0.151 (+0.112) | +0.165 (+0.094) | +0.190 (+0.283) | +0.105 (+0.252) |
| | Touch, blows | −0.005 (−0.009) | +0.013 (+0.034) | +0.038 (+0.120) | +0.116 (+0.185) |

Deaths in each flat's 32 episodes (nominal and robust), own map → clean map (walls known):

| Brain | Home | Flat 2 | Flat 4 | Flat 5 | All |
|---|---|---|---|---|---|
| Teacher | 8 → 0 (0) | 3 → 1 (0) | 24 → 9 (1) | 21 → 16 (0) | 56 → 26 (1) |
| Gen 113 | 2 → 0 (0) | 1 → 0 (0) | 9 → 6 (1) | 15 → 10 (2) | 27 → 16 (3) |

- In flats 4 and 5 together the teacher's clean map recovers 15 % of its gap (robust 35 %), generation 113's 8 %
  (robust 11 %). Over all four flats: 27 % and 19 % (robust 40 % and 16 %).
- The false walls kill: without them the teacher's deaths fall from 56 to 26, and at home and in flat 2 nearly all
  go. In flat 5 they are only a quarter to two fifths of the deaths the walls known save.
- But they also seem to hold the robot off the true walls. With the clean map both brains bump more often per hour
  awake, in all 16 cells, by 1.2 to 2.0 times. The teacher: 85 to 112 blows an hour awake with its own map, 120 to 195
  with the clean one, 17 to 68 with the walls known. Generation 113: 46 to 69, 58 to 121, and 3 to 25. In flats 4 and
  5 the touching and the blows take back a fifth to all of the energy the clean map gains (in flat 5 nominal nearly
  all: the teacher's 0.191 of 0.214, generation 113's 0.116 of 0.105).
- An example, the teacher in flat 5's 2000005 (nominal; `spider.map_diag`). With either map it eats at plate 0, then
  at plate 2, full at 120 s. With its own map it goes on west to plate 3, then to plate 1, charging at each to over
  0.9, sleeps at plate 1 till 1260 s, eats at plates 2, 0 and 3 again and lives (7 meals, 4 blows, 22 s touching).
  With the clean map it goes east to plate 1 instead, rubbing along walls on the way there and on to plate 3 (up to
  21 s of touching in 30 s), often along walls its map holds only in part. Both plates run dry under it, at about
  0.7 and 0.56 of its battery. It sleeps on at plate 3 till 1260 s and dies about 0.4 m from plate 0 at 1320 s (4
  meals, 21 blows, 126 s touching). At the end its clean map holds 148 occupied cells, all on true surfaces; its own
  map 203, 54 % within 0.1 m of a true surface and 37 % 0.1 to 0.3 m off one.
- The control matches exp99's run byte for byte, and so do pc1's runs of the teacher with the walls known and the
  Mac's, in all four flats.

Against the expectations: the teacher's clean map recovers at least a third of its gap in flats 4 and 5 (45 %: no,
15 %; robust 35 %); more than two thirds (15 %: no); the teacher's deaths fall by a quarter or more (45 %: yes, 56 to
26); generation 113 recovers a smaller share than the teacher (55 %: yes, 8 % against 15 %); no flat's mean down by
more than 0.1 (75 %: yes; the only one down is generation 113's flat 5, by 0.011).

**Conclusions.**

- In the small flats (home, flat 2) the false walls are about half of the map's cost (27 to 70 %) and nearly all of
  its deaths. In flats 4 and 5 they are 15 % of the teacher's loss and 8 % of generation 113's (robust 35 % and
  11 %), and a quarter to two thirds of the deaths: there the loss is mostly the walls not yet seen.
- The false walls also seem to do good: lying out in the floor in front of the true walls, they keep the robot off
  them. A cleaner map alone trades deaths for blows. A possible reason: the way pays extra only within 0.2 m of an
  occupied cell (`INFLATE`, 2 cells), less than the robot's radius (0.28 m), so it can lead the robot along a mapped
  wall close enough to rub it. A fix of the sensor model (issue 48) may need a way that keeps the body off the walls
  (issue 49), else it may lose to its blows much of what it saves.
- By the plan's rule, in flats 4 and 5, where most of the gap is, the clean map recovers under a quarter: the next step
  there is about the walls not yet seen, a curriculum or walls known for good (the user's call). Over all four flats
  the teacher's 27 % (robust 40 %) lies between the rule's two marks: the false walls matter too. With the walls
  known the robots bump 3 to 22 times less often an hour awake than with the clean map, and die in 1 and 3 of their
  128 episodes.

## 101. A wider margin for the way (2026-12-15)

**Question.** Exp100 suggests the false walls keep the robot off the true walls: with the clean map both brains bump
1.2 to 2 times as often an hour awake. A possible reason: the way holds a cell as near an obstacle (1 + 20 = 21 times
a free cell's cost) only within 2 cells of an occupied one (`INFLATE`). The nearest cell not near is then 0.22 m off
an occupied cell's centre, less than the body's radius (0.28 m), so the way can lead the robot along a mapped wall
close enough to rub it. Does a wider margin cut the blows, and with which map does it pay: the own map, the clean map
or the walls known?

**The flag** (`--way-margin R`, c36c2aa, its help made precise in db1d3b3; evolve and score; default 2, the old way
byte for byte). The way holds a cell within R cells of an occupied one as near it. With R = 3 the nearest cell not
near is 0.32 m off an occupied cell's centre, with R = 4 0.41 m. The risk: more of a doorway's cells are near one of
its sides, so a way through it costs more (near cells are dearer, not forbidden), and the way may go round instead.

**Setup.** Exp99's and exp100's runs (K = 4 with `--dark-when-emptied`, no wall cost) with `--way-margin 3`, commit
db1d3b3, all on pc1, on the same 16 test arenas of each flat, nominal and robust:

1. The teacher and generation 113, each with its own map, the clean map and the walls known: 24 runs, each paired
   arena by arena with its run with margin 2 (exp99 or exp100, all from pc1).
2. A dose check: the teacher with its own map and with the clean map, `--way-margin 4`: 8 runs.
3. A control: generation 113's own map in flat 2 with `--way-margin 2`, which must match exp99's byte for byte.

The measures: the score (paired, as in exp100); the blows an hour awake (all 16 arenas' blows over their hours awake,
nominal and robust apart: 8 cells for a brain and a map); the deaths; and the share of the gap (walls known − own
map, both with margin 2, as in exp100) that a map with margin 3 recovers.

**Expected** (nominal unless said).

- Margin 3 cuts the teacher's blows an hour awake with its own map in at least 6 of its 8 cells: 65 %.
- The same with the clean map: 75 %. With the walls known: 60 %.
- The teacher's clean map with margin 3 recovers at least a third of its gap in flats 4 and 5 together (with margin
  2: 15 %): 35 %.
- Margin 3 raises the teacher's own-map mean in flats 4 and 5 together by 0.1 or more: 35 %.
- Margin 3 lowers some flat's mean by more than 0.1 (either brain, any map): 50 %.
- Generation 113's own map gains less from margin 3 than the teacher's (the mean over the four flats): 60 %. It
  evolved with margin 2 and may lean on the way as it was.
- Margin 4 cuts the teacher's blows an hour awake with the clean map further than margin 3 in at least 6 of 8
  cells: 50 %.
- The control matches: 95 %.

If margin 3 raises the mean over the four flats with both the own map and the clean map (nominal and robust) and
lowers no flat's mean by more than 0.1, it is a candidate for the default (the user's call; the brains would then
need scoring again, maybe training). If it helps only with the clean map, a fix of the sensor model (issue 48) needs
it too. If it hurts with the own map, the wider margin waits for a better sensor model.

**Actual.** Margin 3 − margin 2 (exp99, exp100), paired arena by arena (nominal ± its standard error over the 16
arenas; robust ± its own in brackets; all on pc1), and in the last two rows the teacher's margin 4 − margin 2:

| Brain | Map | Home | Flat 2 | Flat 4 | Flat 5 |
|---|---|---|---|---|---|
| Teacher | Own | −0.632 ± 0.216 (−0.537 ± 0.342) | −0.583 ± 0.184 (−1.017 ± 0.356) | −0.551 ± 0.232 (−0.228 ± 0.137) | −0.370 ± 0.208 (−0.374 ± 0.148) |
| | Clean | +0.306 ± 0.084 (+0.389 ± 0.136) | +0.056 ± 0.030 (+0.156 ± 0.165) | +0.398 ± 0.103 (+0.305 ± 0.133) | +0.536 ± 0.102 (+0.448 ± 0.137) |
| | Walls known | −0.699 ± 0.311 (−0.746 ± 0.272) | −0.165 ± 0.107 (−0.450 ± 0.152) | −1.018 ± 0.241 (−1.198 ± 0.433) | −1.408 ± 0.216 (−1.357 ± 0.255) |
| Gen 113 | Own | +0.092 ± 0.163 (−0.194 ± 0.266) | −0.164 ± 0.165 (−0.442 ± 0.260) | −0.394 ± 0.164 (−0.603 ± 0.188) | −0.468 ± 0.180 (−0.354 ± 0.172) |
| | Clean | +0.119 ± 0.107 (+0.015 ± 0.086) | +0.017 ± 0.046 (−0.165 ± 0.147) | +0.151 ± 0.075 (+0.224 ± 0.093) | +0.155 ± 0.073 (+0.222 ± 0.105) |
| | Walls known | −0.052 ± 0.159 (−0.411 ± 0.242) | −0.153 ± 0.133 (−0.008 ± 0.079) | −0.394 ± 0.172 (−0.421 ± 0.229) | −0.247 ± 0.175 (−0.315 ± 0.134) |
| Teacher, margin 4 | Own | −1.218 ± 0.273 (−1.732 ± 0.361) | −1.356 ± 0.301 (−2.024 ± 0.378) | −0.763 ± 0.243 (−0.458 ± 0.191) | −0.644 ± 0.221 (−0.502 ± 0.155) |
| | Clean | +0.195 ± 0.109 (+0.352 ± 0.146) | −0.727 ± 0.247 (−0.328 ± 0.212) | +0.032 ± 0.187 (+0.170 ± 0.217) | +0.219 ± 0.092 (+0.373 ± 0.213) |

The mean over the four flats' 64 arenas, nominal (robust), with margin 2 → 3 (→ 4):

| Brain | Own map | Clean map | Walls known |
|---|---|---|---|
| Teacher | 0.039 → −0.495 → −0.956 (−0.290 → −0.829 → −1.469) | 0.306 → 0.630 → 0.236 (0.115 → 0.439 → 0.256) | 1.014 → 0.192 (0.730 → −0.207) |
| Gen 113 | 0.562 → 0.328 (0.386 → −0.012) | 0.674 → 0.785 (0.489 → 0.564) | 1.142 → 0.931 (1.030 → 0.742) |

Blows an hour awake (all 16 arenas' blows over their hours awake), margin 2 → 3, nominal (robust); in the last two
rows the teacher's margin 2 → 4:

| Brain | Map | Home | Flat 2 | Flat 4 | Flat 5 |
|---|---|---|---|---|---|
| Teacher | Own | 110 → 62 (85 → 101) | 90 → 63 (88 → 118) | 96 → 89 (107 → 99) | 111 → 83 (112 → 111) |
| | Clean | 139 → 51 (171 → 76) | 120 → 64 (141 → 68) | 172 → 78 (189 → 92) | 187 → 75 (195 → 90) |
| | Walls known | 21 → 89 (34 → 93) | 35 → 46 (44 → 61) | 22 → 92 (68 → 147) | 17 → 117 (44 → 125) |
| Gen 113 | Own | 48 → 25 (46 → 23) | 61 → 41 (61 → 65) | 58 → 36 (68 → 74) | 69 → 36 (60 → 47) |
| | Clean | 58 → 23 (70 → 40) | 82 → 43 (89 → 70) | 84 → 35 (116 → 51) | 97 → 45 (121 → 59) |
| | Walls known | 3 → 7 (5 → 26) | 14 → 6 (25 → 11) | 8 → 26 (15 → 41) | 5 → 7 (12 → 22) |
| Teacher, margin 4 | Own | 110 → 133 (85 → 187) | 90 → 144 (88 → 211) | 96 → 133 (107 → 155) | 111 → 159 (112 → 155) |
| | Clean | 139 → 41 (171 → 43) | 120 → 78 (141 → 87) | 172 → 43 (189 → 59) | 187 → 55 (195 → 62) |

Deaths in each flat's 32 episodes (nominal and robust), margin 2 → 3 (→ 4):

| Brain | Map | Home | Flat 2 | Flat 4 | Flat 5 | All |
|---|---|---|---|---|---|---|
| Teacher | Own | 8 → 17 (28) | 3 → 13 (21) | 24 → 32 (32) | 21 → 32 (32) | 56 → 94 (113) |
| | Clean | 0 → 0 (0) | 1 → 0 (9) | 9 → 6 (12) | 16 → 11 (17) | 26 → 17 (38) |
| | Walls known | 0 → 6 | 0 → 1 | 1 → 15 | 0 → 21 | 1 → 43 |
| Gen 113 | Own | 2 → 4 | 1 → 4 | 9 → 23 | 15 → 24 | 27 → 55 |
| | Clean | 0 → 0 | 0 → 1 | 6 → 4 | 10 → 9 | 16 → 14 |
| | Walls known | 0 → 4 | 0 → 1 | 1 → 5 | 2 → 6 | 3 → 16 |

- With the clean map margin 3 works as meant. The blows an hour awake fall in all 16 cells, the teacher's by 46 to
  64 %. Most of the teacher's gain is the price of the touching and the blows, which falls by 0.08 to 0.34 a
  run in every cell (the energy changes by −0.02 to +0.20). Its clean map now recovers 50 % of its gap in flats 4
  and 5 (robust 65 %; with margin 2 15 % and 35 %) and 61 % over the four flats (robust 71 %); generation 113's 25 %
  and 38 % (robust 34 % and 28 %). Only one cell of the clean map goes down by more than 0.1, generation 113's flat 2
  robust (−0.165 ± 0.147).
- With its own map the teacher loses energy in every cell (0.12 to 0.69 a run), 0.53 over the four flats (robust
  0.54), and all of its 64 episodes in flats 4 and 5 die. Generation 113 loses less, 0.23 (robust 0.40).
- With the walls known margin 3 is a disaster for the teacher: −0.82 over the four flats (robust −0.94), deaths 1 →
  43, blows 1.3 to 6.8 times as often an hour awake. Generation 113: −0.21 (robust −0.29), deaths 3 → 16.
- Why, in one arena: the teacher in flat 5's 2000004, walls known (nominal; `spider.map_diag` on pc1, which matches
  pc1's score to the digit). With either margin it charges at plate 3 (asleep there at 240 s with margin 2, at 270 s
  with margin 3). With margin 2 it then goes east into plate 2's room (at 300 s it is in its door, at (−2.77,
  −5.06)), sleeps at plate 2 from 330 s and lives: +0.68, 5 blows, 7 meals. With margin 3 it goes south from plate
  3 into the room west of plate 2's, and from 330 s till its battery is empty at 621 s it pushes into the wall
  between the two rooms (x = −3.5) at about (−3.9, −5.5): −2.38, 39 blows, 161 s touching, 2 meals.
- Its way, worked out again on its map at 300 s (dumped from the Mac's run, which goes as pc1's till past 500 s),
  from plate 3 to plate 2: with margin 2 5.18 m, east (its first steps at −6°), through no occupied cell; with margin
  3 5.33 m, south (−87°), through 2 occupied cells, both inside a post of the true wall at x = −3.5. By 300 s the
  sonar has added 71 occupied cells to the known walls (48 of them more than 0.1 m off every true surface) and
  erased none, and on the known walls alone margin 3's way goes east too (−5°). So it is the added cells: grown by 3
  cells they make much of the way round near an obstacle (21 times a free cell's cost), and without a wall cost a
  step into an occupied cell costs no more than into a near one, so the wall's 2 cells become the cheaper way. With
  the wall cost (`--wall-cost 200`, exp97) margin 3's way at 300 s goes east (−1°, through none), and from where the
  robot is stuck it goes back west round the wall (6.69 m, through none) instead of 3.07 m through it.
- The control matches exp99's run byte for byte, and pc1's second run of the teacher's walls known in flat 5 with
  margin 3 matches its first, as does pc2's (in a second clone at the same commit, `pc/submit.sh -r`): pc2's runs
  pair with pc1's. The Mac's run of it differs in 9 of its 32 arenas (in 2000004 nominal −2.49, dying at 624 s): the
  last bit of a sine (exp98).

The traced arena filmed (nominal; made on the Mac, where margin 3's run of it differs from pc1's in the last bit of a
sine, exp98, so it dies at 624 s with 42 blows against 621 s and 39):

![exp101: the teacher with the walls known, margin 2, flat 5's arena 2000004, nominal: +0.677, lives, 5 blows, 7 meals](https://raw.githubusercontent.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/master/films/exp101-teacher-walls-known-margin-2-flat-5-arena-2000004.gif)
![exp101: the same with margin 3 (the Mac's run): −2.487, its battery empty at 624 s, 42 blows, 160 s touching, 2 meals](https://raw.githubusercontent.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/master/films/exp101-teacher-walls-known-margin-3-flat-5-arena-2000004.gif)

Against the expectations: margin 3 cuts the teacher's own-map blows an hour awake in at least 6 of its 8 cells (65 %:
yes, 6, though flat 5 robust only from 111.7 to 111.3, and home and flat 2 robust go up); with the clean map (75 %:
yes, all 8); with the walls known (60 %: no, none); the teacher's clean map with margin 3 recovers at least a third of
its gap in flats 4 and 5 (35 %: yes, 50 %; robust 65 %); margin 3 raises the teacher's own-map mean in flats 4 and 5
by 0.1 or more (35 %: no, it lowers it by 0.46; robust 0.30); it lowers some flat's mean by more than 0.1 (50 %: yes,
14 of the 24 nominal means, all with the own map or the walls known); generation 113's own map gains less than the
teacher's (60 %: no, it loses less, 0.23 against 0.53); margin 4 cuts the teacher's clean-map blows further than
margin 3 in at least 6 of 8 cells (50 %: yes, 6, all but flat 2's), yet it scores below margin 3 (−0.39 over the four
flats, robust −0.18; in flat 2 −0.78, with 9 deaths against none); the control matches (95 %: yes).

**Conclusions.**

- Exp100's extra blows with the clean map were the way's narrow margin: with margin 3 the clean map halves them and
  recovers half of the teacher's gap in flats 4 and 5 and three fifths over the four flats (robust 65 % and 71 %),
  against 15 % and 27 % with margin 2.
- A wider margin is safe only in a map without stray cells. In the one death traced the sonar's stray cells, grown
  by 3 cells, make the way round dearer than the way through a true wall, as without a wall cost an occupied cell is
  no dearer than a near one; the robot then pushes into the wall till it dies. The own map has its false walls as
  stray cells (exp100), which fits its loss too, though no own-map death is traced. Margin 4 is worse still.
- By the plan's rule the wider margin waits for a better sensor model (issue 48), which will need it. But a way that
  can cross a true wall is a bug of the way, whatever the map: a wider margin needs the wall cost. Exp102 tests
  margin 3 with it (issue 49).

## 102. The wider margin with the wall cost (2026-12-15)

**Question.** In exp101 margin 3 halved the blows with the clean map and recovered half of the teacher's gap in flats
4 and 5, but with the own map and with the walls known it lost and killed. In the death traced, the sonar's stray
cells, grown by 3 cells, made the way through a true wall cheaper than the way round, as without a wall cost a step
into an occupied cell costs no more than into a near one (21 free steps). With the wall cost (`--wall-cost W`,
exp97) a step into a known wall costs W free steps more, and there, at W = 200, margin 3's way went round. Does
margin 3 with the wall cost keep its gain with the clean map and lose its harm with the walls known and the own map?
And is W = 200 enough? It is the price of only about 10 steps through near cells (1 m).

**Setup.** Exp101's runs (K = 4 with `--dark-when-emptied`; the same 16 test arenas of each flat, nominal and
robust), commit db1d3b3, on pc1 and pc2 (which match, exp101; 2 on pc2, the rest on pc1):

1. Margin 3 with `--wall-cost 200`: the teacher and generation 113, each with its own map, the clean map and the
   walls known: 24 runs.
2. Margin 2 with `--wall-cost 200`, the same 24: the fair baseline, as the cost alone changes the way too (exp97
   measured that with older settings).
3. The teacher with margin 3 and `--wall-cost 1000`, the three maps: 12 runs.

Each is paired arena by arena: margin 3 + W200 with margin 2 + W200 (the main question) and with margin 3 alone
(exp101); margin 2 + W200 with margin 2 alone (exp99, exp100); W1000 with W200. The measures as in exp101: the score,
the blows an hour awake, the deaths and the share of the gap.

**Expected** (nominal unless said).

- With the walls known the teacher's margin 3 + W200 is within 0.1 of margin 2 + W200 over the four flats, or
  above it: 50 %.
- With the walls known the teacher's deaths with margin 3 + W200 are 5 or fewer of 128 (margin 2: 1; margin 3
  alone: 43): 45 %.
- With the walls known margin 3 + W200 cuts the teacher's blows an hour awake against margin 2 + W200 in at least 6
  of 8 cells: 35 %.
- With the clean map the teacher's margin 3 + W200 keeps margin 3's gain (its four-flat mean at least exp101's
  − 0.05): 70 %.
- With the clean map margin 3 + W200 beats margin 2 + W200 over the four flats, for both brains, nominal and
  robust: 70 %.
- With its own map the teacher's margin 3 + W200 is still below margin 2 + W200 over the four flats: 65 %.
- The cost alone (margin 2 + W200 against margin 2) moves none of the 24 nominal flat means by more than 0.1: 50 %.
- W1000 beats W200 with margin 3 over the four flats, the teacher with the walls known: 50 %.

If margin 3 with a wall cost beats margin 2 + W200 over the four flats with the clean map and with the walls known
(nominal and robust) and lowers no flat's mean there by more than 0.1, it is the way for a map without stray cells,
ready for a fix of the sensor model (issue 48; the user's call). If it also wins with the own map, it is a candidate
for the default now (the brains would then need scoring again, maybe training). If it still loses with the walls
known, the wall cost is not the whole story: trace a death.

**Actual.** Margin 3 + W200 − margin 2 + W200, paired arena by arena (nominal ± its standard error over the 16 arenas;
robust ± its own in brackets; margin 3 on pc1, margin 2 + W200 on pc2):

| Brain | Map | Home | Flat 2 | Flat 4 | Flat 5 |
|---|---|---|---|---|---|
| Teacher | Own | −0.588 ± 0.160 (−0.554 ± 0.232) | −0.487 ± 0.165 (−0.495 ± 0.259) | −0.382 ± 0.209 (−0.007 ± 0.097) | −0.260 ± 0.183 (−0.166 ± 0.143) |
|  | Clean | +0.358 ± 0.124 (+0.368 ± 0.127) | +0.056 ± 0.030 (+0.156 ± 0.165) | +0.398 ± 0.103 (+0.305 ± 0.133) | +0.537 ± 0.102 (+0.448 ± 0.137) |
|  | Walls known | −0.096 ± 0.053 (−0.119 ± 0.076) | −0.053 ± 0.044 (−0.185 ± 0.043) | −0.103 ± 0.074 (−0.125 ± 0.093) | −0.129 ± 0.049 (−0.416 ± 0.115) |
| Gen 113 | Own | +0.114 ± 0.151 (−0.110 ± 0.170) | −0.096 ± 0.123 (−0.314 ± 0.190) | −0.394 ± 0.166 (−0.448 ± 0.162) | −0.353 ± 0.168 (−0.278 ± 0.158) |
|  | Clean | +0.119 ± 0.107 (+0.015 ± 0.086) | +0.017 ± 0.046 (−0.049 ± 0.072) | +0.151 ± 0.075 (+0.224 ± 0.093) | +0.155 ± 0.073 (+0.222 ± 0.105) |
|  | Walls known | +0.078 ± 0.101 (+0.040 ± 0.076) | −0.132 ± 0.131 (+0.043 ± 0.076) | −0.016 ± 0.038 (−0.046 ± 0.139) | −0.021 ± 0.045 (−0.133 ± 0.056) |

The mean over the four flats' 64 arenas, nominal (robust); margin 2 alone is exp99's and exp100's runs, margin 3 alone
exp101's:

| Brain | Map | Margin 2 | Margin 2 + W200 | Margin 3 | Margin 3 + W200 | Margin 3 + W1000 |
|---|---|---|---|---|---|---|
| Teacher | Own | 0.039 (−0.290) | 0.083 (−0.251) | −0.495 (−0.829) | −0.346 (−0.556) | −0.383 (−0.534) |
|  | Clean | 0.306 (0.115) | 0.293 (0.120) | 0.630 (0.439) | 0.631 (0.439) | 0.631 (0.439) |
|  | Walls known | 1.014 (0.730) | 1.001 (0.874) | 0.192 (−0.207) | 0.906 (0.663) | 0.905 (0.654) |
| Gen 113 | Own | 0.562 (0.386) | 0.562 (0.385) | 0.328 (−0.012) | 0.380 (0.097) |  |
|  | Clean | 0.674 (0.489) | 0.674 (0.489) | 0.785 (0.564) | 0.785 (0.592) |  |
|  | Walls known | 1.142 (1.030) | 1.144 (1.036) | 0.931 (0.742) | 1.122 (1.012) |  |

Blows an hour awake (all 16 arenas' blows over their hours awake), margin 2 + W200 → margin 3 + W200, nominal (robust):

| Brain | Map | Home | Flat 2 | Flat 4 | Flat 5 |
|---|---|---|---|---|---|
| Teacher | Own | 85 → 39 (80 → 55) | 90 → 52 (97 → 60) | 95 → 56 (109 → 70) | 111 → 52 (110 → 68) |
|  | Clean | 149 → 51 (170 → 76) | 120 → 64 (141 → 68) | 172 → 78 (189 → 92) | 187 → 75 (195 → 90) |
|  | Walls known | 21 → 5 (33 → 13) | 35 → 24 (40 → 23) | 22 → 9 (29 → 21) | 19 → 9 (28 → 21) |
| Gen 113 | Own | 48 → 23 (46 → 29) | 61 → 37 (61 → 49) | 58 → 35 (70 → 43) | 69 → 36 (60 → 45) |
|  | Clean | 58 → 23 (70 → 40) | 82 → 43 (89 → 46) | 84 → 35 (116 → 51) | 97 → 45 (121 → 59) |
|  | Walls known | 3 → 1 (4 → 5) | 14 → 5 (25 → 16) | 8 → 1 (13 → 5) | 5 → 1 (10 → 7) |

Deaths in each flat's 32 episodes (nominal and robust), margin 2 + W200 → margin 3 + W200:

| Brain | Map | Home | Flat 2 | Flat 4 | Flat 5 | All |
|---|---|---|---|---|---|---|
| Teacher | Own | 4 → 17 | 4 → 11 | 24 → 32 | 22 → 32 | 54 → 92 |
|  | Clean | 0 → 0 | 1 → 0 | 9 → 6 | 16 → 11 | 26 → 17 |
|  | Walls known | 0 → 0 | 0 → 0 | 0 → 2 | 1 → 5 | 1 → 7 |
| Gen 113 | Own | 2 → 1 | 1 → 2 | 9 → 23 | 15 → 23 | 27 → 49 |
|  | Clean | 0 → 0 | 0 → 0 | 6 → 4 | 10 → 9 | 16 → 13 |
|  | Walls known | 0 → 0 | 0 → 1 | 1 → 1 | 2 → 2 | 3 → 4 |

- With the clean map the wall cost changes almost nothing: margin 3 + W200 scores as margin 3 alone (0.631 against
  0.630, robust 0.439 both; 15 of the 16 cells of both brains within 0.001, the other generation 113's flat 2 robust,
  +0.115 ± 0.115). It beats margin 2 + W200 for both brains, nominal and robust: the teacher +0.337 (robust +0.319),
  generation 113 +0.111 (+0.103), and only generation 113's flat 2 robust goes down (−0.049 ± 0.072). The teacher's
  clean map recovers 50 % of its gap in flats 4 and 5 (robust 65 %) and 61 % over the four flats (71 %), as in exp101.
- With the walls known the wall cost takes away most of margin 3's harm: against margin 3 alone the teacher gains 0.714
  (robust 0.870), its deaths fall from 43 to 7, and its blows an hour awake fall in all 8 cells (in flat 5 nominal from
  117.5 to 9.4). But it stays below margin 2 + W200: −0.095 (robust −0.211), lower by more than 0.1 in flats 4 and 5
  nominal and in all four flats robust, with 7 deaths against 1, though it bumps less in all 8 cells (at home 21 → 5 an
  hour awake). Generation 113 is close: −0.023 (robust −0.024), deaths 3 → 4.
- With its own map margin 3 + W200 still loses: the teacher −0.429 (robust −0.306), lower by more than 0.1 in all four
  flats nominal (three robust), deaths 54 → 92; generation 113 −0.182 (robust −0.288), deaths 27 → 49. The cost helps
  margin 3 there too (against margin 3 alone the teacher +0.148, robust +0.273; generation 113 +0.051 and +0.109), but
  not enough.
- The cost alone (margin 2 + W200 against margin 2) moves one of the 24 nominal flat means by more than 0.1, the
  teacher's own map at home (+0.194 ± 0.139), and the four-flat means by −0.013 to +0.044 (robust −0.002 to +0.144, the
  most the teacher's with the walls known, mostly flat 4's +0.461 ± 0.411).
- W1000 does nothing that W200 does not: −0.001 with the walls known (robust −0.009), 0.000 with the clean map, −0.037
  with its own map (robust +0.023), and the same deaths (7, 17 and 92).
- Why margin 3 + W200 still dies with the walls known, in one arena: the teacher in flat 5's 2000009, robust
  (`spider.map_diag` on the Mac, which matches both runs' scores to the digit: margin 2 + W200 +0.717, living; margin
  3 + W200 −0.686, dying at 1455 s). Both charge at plates 3, 1 and 0 in turn till 330 s, then set off for plate 2
  (−8.58, 10.89), the only one lit, 5.2 m to the north-west. With margin 2 it docks there at 399 s with its battery at
  0.72; with margin 3 at 584 s with 0.20, after wandering east of the plate (as far as (−2.48, 13.31) at 540 s). From
  370 s to its docking margin 3's way pointed more than 90° off the plate in 86 of its 214 decisions (40 %) and turned
  by more than 90° from one decision to the next 18 times; margin 2's way in 3 of its 29 decisions, and never.
- Its way, worked out again on its map at 400 s (at (−4.58, 10.00), the plate 4.1 m off at 167°): with margin 3 5.69 m,
  its first steps at −19°; with margin 2 on the same map 4.37 m at 137°. Without the map's 87 stray cells (occupied, not
  within a cell of a true wall): margin 3 4.37 m at 164°, margin 2 4.10 m at 167°. Grown by 3 cells, each stray cell
  becomes a disc of near cells 0.7 m wide (21 times a free cell's cost): the way bends round them, and as the map grows
  it swings from side to side.
- So it reaches plate 2 three minutes late and low: when the plate empties at 660 s its battery is at 0.68 (margin 2's
  at 0.99, at 480 s). Both then sleep on the dark plate. At 1320 s margin 2's battery is at 0.83 (plate 2 lit again
  between 1260 and 1290 s and fed it), margin 3's at 0.35 (its plate 2 lights again only between 1440 and 1470 s); both
  are walking by 1350 s. With margin 3 it walks 2.9 m east in 30 s, then from 1371 to 1417 s its way swings again (by
  more than 90° 6 times): 3.4 m walked for 0.8 m gained, its battery 0.26 → 0.13. It dies at 1455 s, 1.6 m short of
  plate 0, lit again since 1380–1410 s.

The traced arena filmed (robust; made on the Mac, whose runs of it match pc1's and pc2's to the digit):

![exp102: the teacher with the walls known, margin 2 + W200, flat 5's arena 2000009: +0.717, lives, 8 meals](https://raw.githubusercontent.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/master/films/exp102-teacher-walls-known-margin-2-wall-cost-200-flat-5-arena-2000009.gif)
![exp102: the same with margin 3 + W200: −0.686, its battery empty at 1455 s, 4 meals](https://raw.githubusercontent.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/master/films/exp102-teacher-walls-known-margin-3-wall-cost-200-flat-5-arena-2000009.gif)

The films: `planner2d film` now runs the episode score ran (score's `--episodes` and `--first`, 9cd7501); before, it ran
the arena alone, with other noise than in score's batch, so it showed another episode (exp101's death lived 701 s in
such a film against 624 s scored). And until 183e4e8 the films' blow counter and crosses took every touch for a blow,
also those slower than 0.05 m/s (drift), which score does not count.

Against the expectations: with the walls known the teacher's margin 3 + W200 is within 0.1 of margin 2 + W200 (50 %:
yes, −0.095; robust −0.211); its deaths are 5 or fewer of 128 (45 %: no, 7); it cuts the blows an hour awake in at least
6 of 8 cells (35 %: yes, all 8); with the clean map the teacher keeps margin 3's gain (70 %: yes, 0.631 against 0.630);
with the clean map margin 3 + W200 beats margin 2 + W200 for both brains, nominal and robust (70 %: yes); with its own
map the teacher is still below (65 %: yes, −0.429); the cost alone moves no nominal flat mean by more than 0.1 (50 %:
no, one of 24); W1000 beats W200 (50 %: no, −0.001).

By the plan's rule: with the clean map margin 3 + W200 wins, nominal and robust, lowering no flat's mean by more than
0.1; with the walls known it still loses, so the wall cost is not the whole story, and the death traced points to the
stray cells.

**Conclusions.**

- The wall cost does what it was for: with the walls known it takes away most of margin 3's harm (+0.714 over the four
  flats, deaths 43 → 7, fewer blows in all 8 cells). W1000 adds nothing to W200. Alone, with margin 2, the cost is close
  to neutral.
- With the clean map margin 3 + W200 keeps exp101's gain: over margin 2 + W200 the teacher +0.337 (robust +0.319),
  generation 113 +0.111 (+0.103). It is the way for a map without stray cells.
- What is left of margin 3's harm (a little with the walls known, much with its own map) fits the stray cells: in the
  death traced, grown by 3 cells, they make the way swing about, so the robot wanders, reaches the plate late and low,
  and starves later. No own-map death is traced.
- So margin 3 waits for a map with fewer stray cells. Exp103 tries the sonar's cone, which in exp94 left 7–18 % of the
  map's cells 0.1–0.3 m off the true surfaces, against 27–33 % (issue 48).

## 103. The sonar's cone with the wider margin (2026-12-15)

**Question.** In exp102 margin 3 with the wall cost (W200) gained with the clean map (the teacher +0.337 over the four
flats) but lost with the brain's own map (−0.429), and with the walls known it fell a little short (−0.095, robust
−0.211). In the death traced, the sonar's stray cells, each grown by margin 3 into a disc 0.7 m wide, turned the way
about. The sonar's cone (`--sonar-cone`, exp94) cut the share of the map's cells 0.1–0.3 m off the true surfaces from
27–33 % to 7–18 % (three home arenas, nominal), but with it the oracle that plans on the map bumped about twice as often
and the teacher 20–50 % more (nominal), and why was not looked into. Exp102 suggests why: the stray cells kept margin
2's way off the walls (with the clean map the teacher's margin 2 + W200 bumps 120 to 187 times an hour awake, with its
own map 85 to 111), and margin 3 cuts that (to 51 to 78). Does the cone with margin 3 + W200 give the own map the clean
map's gain?

**Setup.** Exp102's runs with `--sonar-cone`: margin 2 + W200 and margin 3 + W200, the teacher and generation 113, with
its own map and with the walls known (the clean map holds no cell more than 0.1 m off a true surface, so the cone has
little to clear there), in the four flats: 32 runs, on pc1 at exp102's commit db1d3b3. Each is paired arena by arena
with exp102's run without the cone (the old map), and the cone's margin 3 with its margin 2. And `spider.map_diag` of
the death traced in exp102 (flat 5's arena 2000009, robust, the walls known, margin 3 + W200) with the cone: whether it
lives (one arena: a changed map changes the whole walk), and the share of its map's cells within 0.1 m of a true surface
at the end (without the cone 94 %).

**Expected** (the teacher, its own map and nominal, unless said).

- With the cone and margin 3 + W200 it beats the old map's margin 2 + W200 (0.083) over the four flats: 40 %.
- With the cone margin 3 + W200 beats margin 2 + W200 over the four flats: 45 %.
- The cone's gain with margin 3 + W200 (against the old map's −0.346) is smaller robust than nominal: 75 %.
- With the walls known, the cone with margin 3 + W200 is within 0.05 of the old map's margin 2 + W200 (1.001) or above
  it: 40 %.
- With margin 2 + W200 the cone raises the blows an hour awake in at least 6 of the 8 cells (four flats, nominal and
  robust), as in exp94: 70 %.
- With the cone margin 3 + W200 cuts the blows an hour awake against margin 2 + W200 in at least 6 of the 8 cells:
  80 %.
- With the cone and margin 3 + W200 it dies no more often than with the old map's margin 2 + W200 (54 of the 128
  episodes): 40 %.
- Generation 113 with the cone and margin 3 + W200 is more than 0.1 below its old map's margin 2 + W200 (0.562): 55 %.
- In the traced death, with the cone it lives: 45 %; at least 97 % of its map's cells lie within 0.1 m of a true
  surface at the end: 50 %.

If the teacher's own map with the cone and margin 3 + W200 beats the old map's margin 2 + W200 over the four flats,
nominal and robust, lowering no flat's mean by more than 0.1, it is a candidate for the default (the user's call; the
brains would need training again, as their map changes). If it wins only nominal, the cone's fixed 8° is the limit, as
in exp94 (the robust sonar's beam is 3 to 20° wide): the next step to propose is a sonar model that fits the beam (issue
48). If it does not win even nominal, the cone does not clear enough for margin 3: trace a death and look to how the way
treats the cells the map is unsure of (issue 49).

**Actual.** The mean over the four flats' 64 arenas, nominal (robust); the old map's runs are exp102's (margin 2 + W200
on pc2, margin 3 + W200 on pc1), the cone's exp103's (pc1), all at db1d3b3:

| Brain | Map | Margin 2 + W200 | Margin 3 + W200 | Cone, margin 2 + W200 | Cone, margin 3 + W200 |
|---|---|---|---|---|---|
| Teacher | Own | 0.083 (−0.251) | −0.346 (−0.556) | 0.016 (−0.258) | −0.245 (−0.469) |
|  | Walls known | 1.001 (0.874) | 0.906 (0.663) | 1.027 (0.977) | 0.937 (0.833) |
| Gen 113 | Own | 0.562 (0.385) | 0.380 (0.097) | 0.493 (0.378) | 0.589 (0.208) |
|  | Walls known | 1.144 (1.036) | 1.122 (1.012) | 1.208 (1.116) | 1.171 (1.070) |

The cone's margin 3 + W200 − the old map's margin 2 + W200, paired arena by arena (nominal ± its standard error over the
16 arenas; robust ± its own in brackets):

| Brain | Map | Home | Flat 2 | Flat 4 | Flat 5 |
|---|---|---|---|---|---|
| Teacher | Own | −0.399 ± 0.249 (−0.468 ± 0.239) | −0.514 ± 0.169 (−0.487 ± 0.243) | −0.203 ± 0.199 (+0.124 ± 0.140) | −0.198 ± 0.200 (−0.044 ± 0.110) |
|  | Walls known | −0.044 ± 0.028 (−0.021 ± 0.040) | −0.015 ± 0.045 (−0.127 ± 0.055) | −0.064 ± 0.049 (−0.019 ± 0.071) | −0.132 ± 0.083 (+0.003 ± 0.090) |
| Gen 113 | Own | +0.079 ± 0.228 (−0.111 ± 0.147) | −0.021 ± 0.119 (−0.402 ± 0.157) | +0.087 ± 0.167 (−0.083 ± 0.198) | −0.037 ± 0.164 (−0.109 ± 0.126) |
|  | Walls known | +0.087 ± 0.104 (−0.066 ± 0.074) | −0.029 ± 0.037 (+0.021 ± 0.130) | +0.042 ± 0.032 (+0.140 ± 0.126) | +0.004 ± 0.018 (+0.039 ± 0.019) |

The cone's margin 3 + W200 − the cone's margin 2 + W200:

| Brain | Map | Home | Flat 2 | Flat 4 | Flat 5 |
|---|---|---|---|---|---|
| Teacher | Own | −0.410 ± 0.279 (−0.473 ± 0.182) | −0.350 ± 0.120 (−0.471 ± 0.192) | −0.281 ± 0.222 (−0.022 ± 0.186) | −0.001 ± 0.204 (+0.122 ± 0.088) |
|  | Walls known | −0.015 ± 0.045 (−0.050 ± 0.080) | −0.011 ± 0.045 (−0.123 ± 0.050) | −0.080 ± 0.040 (−0.223 ± 0.079) | −0.254 ± 0.095 (−0.179 ± 0.057) |
| Gen 113 | Own | +0.018 ± 0.180 (−0.174 ± 0.203) | +0.039 ± 0.079 (−0.239 ± 0.157) | +0.105 ± 0.130 (−0.124 ± 0.236) | +0.221 ± 0.097 (−0.142 ± 0.149) |
|  | Walls known | −0.113 ± 0.115 (−0.048 ± 0.080) | −0.057 ± 0.044 (−0.113 ± 0.095) | +0.089 ± 0.070 (−0.003 ± 0.107) | −0.071 ± 0.065 (−0.019 ± 0.056) |

Blows an hour awake (all 16 arenas' blows over their hours awake) with margin 2 + W200, the old map → the cone, nominal
(robust):

| Brain | Map | Home | Flat 2 | Flat 4 | Flat 5 |
|---|---|---|---|---|---|
| Teacher | Own | 85 → 101 (80 → 110) | 90 → 117 (97 → 104) | 95 → 140 (109 → 126) | 111 → 148 (110 → 144) |
|  | Walls known | 21 → 36 (33 → 33) | 35 → 43 (40 → 49) | 22 → 47 (29 → 40) | 19 → 34 (28 → 34) |
| Gen 113 | Own | 48 → 72 (46 → 58) | 61 → 74 (61 → 79) | 58 → 84 (70 → 89) | 69 → 87 (60 → 106) |
|  | Walls known | 3 → 11 (4 → 10) | 14 → 11 (25 → 24) | 8 → 12 (13 → 12) | 5 → 9 (10 → 15) |

Blows an hour awake with the cone, margin 2 + W200 → margin 3 + W200, nominal (robust):

| Brain | Map | Home | Flat 2 | Flat 4 | Flat 5 |
|---|---|---|---|---|---|
| Teacher | Own | 101 → 56 (110 → 60) | 117 → 62 (104 → 65) | 140 → 57 (126 → 57) | 148 → 57 (144 → 83) |
|  | Walls known | 36 → 11 (33 → 19) | 43 → 22 (49 → 26) | 47 → 7 (40 → 18) | 34 → 19 (34 → 12) |
| Gen 113 | Own | 72 → 34 (58 → 35) | 74 → 52 (79 → 59) | 84 → 39 (89 → 43) | 87 → 42 (106 → 49) |
|  | Walls known | 11 → 9 (10 → 2) | 11 → 8 (24 → 7) | 12 → 1 (12 → 4) | 9 → 0 (15 → 5) |

Deaths in each flat's 32 episodes (nominal and robust), the old map's margin 2 + W200 → the cone's margin 3 + W200:

| Brain | Map | Home | Flat 2 | Flat 4 | Flat 5 | All |
|---|---|---|---|---|---|---|
| Teacher | Own | 4 → 13 | 4 → 11 | 24 → 29 | 22 → 31 | 54 → 84 |
|  | Walls known | 0 → 0 | 0 → 0 | 0 → 1 | 1 → 1 | 1 → 2 |
| Gen 113 | Own | 2 → 2 | 1 → 5 | 9 → 10 | 15 → 14 | 27 → 31 |
|  | Walls known | 0 → 1 | 0 → 1 | 1 → 0 | 2 → 2 | 3 → 4 |

- With its own map the teacher loses with the cone's margin 3 + W200: −0.328 against the old map's margin 2 + W200 over
  the four flats (robust −0.219), lower by more than 0.1 in all four flats nominal (two robust), with 84 deaths of 128
  against 54. Against the cone's margin 2 + W200 it loses too: −0.261 (robust −0.211), 84 deaths against 49. The cone
  lifts margin 3 + W200 a little: +0.101 (robust +0.087), deaths 92 → 84.
- With margin 2 + W200 the cone changes the own map's mean little (the teacher −0.068, robust −0.008; generation 113
  −0.069, robust −0.007) and raises the teacher's blows an hour awake in all 8 cells (in flat 4 nominal from 95 to 140),
  as in exp94. Margin 3 cuts them again in all 8 (to 56–83).
- With the walls known the cone's margin 3 + W200 falls short of the old map's margin 2 + W200: −0.064 (robust −0.041),
  2 deaths against 1. The cone helps margin 2 + W200 there: the teacher +0.026 (robust +0.103, deaths 1 → 0), generation
  113 +0.064 (robust +0.080, deaths 3 → 1); and margin 3 + W200: the teacher +0.031 (robust +0.170, deaths 7 → 2).
- Generation 113 with its own map gains a little nominal with the cone's margin 3 + W200 (+0.027 against the old map's
  margin 2 + W200, +0.096 against the cone's margin 2 + W200) but loses robust (−0.176 and −0.170), with 31 deaths
  against 27 and 22.
- The death traced in exp102 (flat 5's arena 2000009, robust, the walls known, margin 3 + W200) lives with the cone:
  +0.588 against −0.686, 8 meals against 4, and at the end 98 % of its map's occupied cells lie within 0.1 m of a true
  surface, against 94 % without the cone (`spider.map_diag`; its score matches exp103's run to the digit).

Against the expectations: with the cone and margin 3 + W200 the teacher beats the old map's margin 2 + W200 (40 %: no,
−0.245 against 0.083) and the cone's margin 2 + W200 (45 %: no, against 0.016); the cone's gain with margin 3 + W200 is
smaller robust than nominal (75 %: yes, barely: +0.087 against +0.101); with the walls known it is within 0.05 of 1.001
or above (40 %: no, 0.937); with margin 2 + W200 the cone raises the blows an hour awake in at least 6 of the 8 cells
(70 %: yes, all 8); with the cone margin 3 + W200 cuts them in at least 6 of the 8 (80 %: yes, all 8); it dies no more
often than in 54 of the 128 episodes (40 %: no, 84); generation 113 is more than 0.1 below 0.562 (55 %: no, 0.589;
robust 0.208 against 0.385, though); the death traced lives (45 %: yes), with at least 97 % of its map within 0.1 m of a
true surface (50 %: yes, 98 %).

By the plan's rule: it does not win even nominal, so a death with its own map is traced, with an eye on how the way
treats the cells the map is unsure of.

**A death with its own map, traced.** The teacher at home, arena 2000013, nominal, its own map, the cone and margin
3 + W200: −0.828, its battery empty at 410 s after 1 meal; with margin 2 + W200 it lives (+1.407, 8 meals). Its map
dumped each second, and the way worked out again on the dumps (fast_reflex.path):

- It charges on plate 3 (−1.99, 2.63) till about 60 s, and the plate empties. At 150 s it heads for plate 1 (−4.65,
  2.50), 2.5 m to the west-north-west through a doorway about 0.8 m wide. At 152 s, at (−2.28, 1.76), its way is the
  straight line through the doorway, 2.48 m.
- At 153 s, on the same spot, the map gains three occupied cells at the doorway's east post, one of them a stray (no
  true wall within a cell), 0.4 m from the robot. Grown by 3 cells, they make the cells round the robot and the
  doorway's east side near an obstacle (each 21 times a free cell's cost), and the way jumps to 5.06 m, its first steps
  at −49°: south-east, away from the plate, through cells the map has never seen, which the way prices as free floor. 15
  of its cells lie inside true walls the map lacks. The robot turns round and walks away from the doorway.
- On the same map margin 2's way does the same (4.78 m at −57°, 13 cells inside true walls); margin 2's own run had
  another map by then and passed the doorway at about 184 s, docking on plate 1 at 200 s. Without the stray cells
  (occupied, not within a cell of a true wall) margin 3's way goes through the doorway (2.94 m).
- From 200 to 330 s, away in the east, its ways run 9.0–9.8 m and cross 7–26 cells of true walls, their first steps
  swinging about (90°, −153°, −90°, −120° and 69° at 200, 240, 270, 300 and 330 s). Without the stray cells they would
  run 6.3–8.1 m and cross none (200–400 s).
- At 390 s it is 1.0 m from plate 2 (−2.94, 4.63), a wall between them, with 6 % of its battery, its way 1.61 m. At
  400 s the way jumps again, to 4.76 m at −74°, and its battery runs out at 410 s at (−2.00, 2.49).
- When it matters the stray cells are as sure as the cells by the walls: at 152 and 153 s their median log-odds is 2.0,
  as theirs; later they fade (at 400 s 1.27 against 2.18). So a price scaled by how sure the map is (as the wall cost)
  could not tell them apart then.
- Priced at U free steps a cell (margin 3, the map as it was): at 153 s U = 5 keeps the way through the doorway (2.91 m,
  4 cells inside true walls), U = 2 and 3 do not (5.06 and 5.18 m, 15 cells); at 155 and 156 s even U = 5 takes the long
  way (5.24 m, 15), at 160 s it is back at the doorway (3.26 m, 4). From 200 to 330 s U = 3 cuts the cells inside true
  walls to 2–6 and U = 5 to 2 (U = 1: 7–26); at 400 s U = 2 already keeps the way at 2.25 m. With margin 2 on the 153 s
  map U = 2 already keeps it through the doorway (3.21 m, 2 cells). These are the ways at those moments only: with
  another price the robot walks elsewhere.

The arena traced, filmed (nominal; made on the Mac, its scores match exp103's runs on pc1 to the digit). At 153 s, by
the doorway, margin 3's robot turns round:

![exp103: the teacher with its own map, the cone, margin 3 + W200, home's arena 2000013: −0.828, its battery empty at 410 s, 1 meal](https://raw.githubusercontent.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/master/films/exp103-teacher-own-map-cone-margin-3-wall-cost-200-home-arena-2000013.gif)
![exp103: the same with margin 2 + W200: +1.407, lives, 8 meals](https://raw.githubusercontent.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/master/films/exp103-teacher-own-map-cone-margin-2-wall-cost-200-home-arena-2000013.gif)

**Conclusions.**

- The cone does not make margin 3 pay with its own map: the teacher's cone with margin 3 + W200 is 0.328 below the old
  map's margin 2 + W200 (robust 0.219), with 84 deaths of 128 against 54.
- With margin 2 the cone is about neutral with its own map (the teacher −0.068, robust −0.008) and helps a little with
  the walls known (+0.026, robust +0.103). It still raises the blows, as in exp94.
- The death traced shows a second way the stray cells kill, next to the swinging of exp102: the way prices a cell it has
  never seen as free floor, so when a few new cells make the known way through a doorway costly, it cuts through the
  unseen, where walls stand that the map lacks, and the robot walks away from the plate. Margin 2 would have done the
  same on that map; margin 3 makes more cells near, so it should happen more often with it. One death traced: how common
  it is, is exp104's question.
- A price on the unseen (`--unknown-cost`, 24c54e1, issue 49) keeps the way on the known floor at most of the moments
  traced; exp104 tries it.

## 104. A price on the unseen (2026-12-15)

**Question.** In exp103's death traced the way priced the cells the map had never seen as free floor, and when a few new
cells (one a stray) made the cells round a doorway near an obstacle, it jumped to a detour through the unseen, where
walls stood that the map lacked; later its ways ran 9–10 m through the unseen, swinging about, and the robot starved.
Worked out again on its maps, a price on the unseen (U free steps a cell, 3 or 5) keeps the way on the floor it knows at
most of those moments. With `--unknown-cost U` (24c54e1, issue 49; the default 1 is the old way), does the teacher with
its own map die less and score more?

**Setup.** The teacher with its own map and W200, with `--unknown-cost` 3 and 5, in each of the four arms of exp102 and
exp103: the old map's margins 2 and 3 and the cone's margins 2 and 3, in the four flats (32 runs). Each is paired arena
by arena with its arm at U = 1 (exp102's and exp103's runs). Also:

- the teacher with the walls known, the old map's margin 2 + W200, U = 5 (4 runs): with the walls known the unseen floor
  is free, so the price should change little;
- generation 113 with its own map, the old map's margin 2 + W200 and the cone's margin 3 + W200, U = 3 and 5 (16 runs):
  a network evolved with U = 1's ways;
- exp103's teacher with its own map, the cone and margin 3 + W200 at home again, without the flag: the same numbers to
  the digit (the default keeps the old way).

53 runs on pc1 at 24c54e1, otherwise as exp102's and exp103's (16 test arenas a flat, nominal and robust).

**Expected** (the teacher, its own map, nominal, unless said).

- With U = 5 it beats U = 1 over the four flats in at least 3 of the 4 arms: 50 %.
- With the cone's margin 3 + W200 (the arm traced) U = 5 beats U = 1 (−0.245) by more than 0.1: 50 %.
- With the old map's margin 2 + W200 (0.083, the best with its own map so far) U = 3 or 5 beats U = 1 by more than 0.05:
  40 %.
- Some arm with U = 3 or 5 beats the old map's margin 2 + W200 at U = 1 (0.083) by more than 0.1, nominal and robust:
  25 %.
- With U = 5 the four arms' deaths fall by at least a fifth (from 279 of their 512 episodes, nominal and robust): 40 %.
- U = 5 beats U = 3 in at least 3 of the 4 arms: 50 %.
- With the cone's margin 3 + W200 U = 5 raises the blows an hour awake in at least 6 of the 8 cells (four flats, nominal
  and robust), as the way crosses near cells more readily: 50 %.
- With the walls known U = 5 is within 0.05 of U = 1 (1.001): 60 %.
- Generation 113 gains less from U = 5 than the teacher in both its arms: 60 %.
- The death traced (home's arena 2000013, nominal, the cone's margin 3 + W200) lives with U = 5: 40 %.
- The rerun matches exp103's run to the digit: 95 %.

If U = 3 or 5 beats U = 1 over the four flats, nominal and robust, in at least 3 of the 4 arms, lowering no flat's mean
by more than 0.1 in them, and costs less than 0.05 with the walls known, it is a candidate for the default (the user's
call; the brains that take the way as an input would need training again). If with it an arm beats the old map's margin
2 + W200 at U = 1, nominal and robust, that arm's flags are the candidate. If it helps only with margin 3, it is an
option for margin 3. If it does not help, the detours through the unseen are not what kills the teacher with its own map
in most arenas: next, sort a sample of its deaths by what happened, before trying another fix.

**Added when the results were in** (2026-12-15). The rule asks a candidate to cost less than 0.05 with the walls known,
and there only U = 5 ran. So the teacher with the walls known, the old map's margin 2 + W200, U = 3, in the four flats:
4 runs on pc2 (a second clone there at 24c54e1). Expected: within 0.05 of U = 1 (1.001): 80 %.

**Actual.** 53 runs at 24c54e1, 40 on pc1 and generation 113's 13 on pc2 (moved there to end sooner; pc1 and pc2 match,
exp101), and the addition's 4 on pc2; U = 1 is exp102's and exp103's runs. The mean over the four flats' 64 arenas,
nominal (robust):

| Brain | Map | U = 1 | U = 3 | U = 5 |
|---|---|---|---|---|
| Teacher | Own: margin 2 + W200 | 0.083 (−0.251) | 0.373 (0.081) | 0.304 (−0.002) |
|  | Own: margin 3 + W200 | −0.346 (−0.556) | −0.115 (−0.347) | −0.054 (−0.373) |
|  | Own: cone, margin 2 + W200 | 0.016 (−0.258) | 0.314 (−0.033) | 0.301 (0.038) |
|  | Own: cone, margin 3 + W200 | −0.245 (−0.469) | 0.119 (−0.277) | 0.178 (−0.051) |
|  | Walls known: margin 2 + W200 | 1.001 (0.874) | 1.021 (0.929) | 1.017 (0.891) |
| Gen 113 | Own: margin 2 + W200 | 0.562 (0.385) | 0.702 (0.597) | 0.614 (0.483) |
|  | Own: cone, margin 3 + W200 | 0.589 (0.208) | 0.777 (0.548) | 0.770 (0.499) |

U − U = 1, paired arena by arena (nominal ± its standard error over the 16 arenas; robust ± its own in brackets):

| Brain | Map | U | Home | Flat 2 | Flat 4 | Flat 5 |
|---|---|---|---|---|---|---|
| Teacher | Own: margin 2 + W200 | 3 | +0.362 ± 0.117 (+0.434 ± 0.193) | +0.190 ± 0.085 (+0.345 ± 0.197) | +0.443 ± 0.198 (+0.436 ± 0.226) | +0.164 ± 0.196 (+0.111 ± 0.173) |
|  | Own: margin 2 + W200 | 5 | +0.229 ± 0.200 (+0.176 ± 0.176) | +0.243 ± 0.100 (+0.241 ± 0.231) | +0.325 ± 0.201 (+0.631 ± 0.293) | +0.085 ± 0.252 (−0.054 ± 0.154) |
|  | Own: margin 3 + W200 | 3 | +0.631 ± 0.207 (+0.569 ± 0.262) | +0.228 ± 0.278 (+0.255 ± 0.191) | +0.080 ± 0.114 (+0.020 ± 0.131) | −0.015 ± 0.062 (−0.004 ± 0.093) |
|  | Own: margin 3 + W200 | 5 | +0.548 ± 0.222 (+0.264 ± 0.233) | +0.365 ± 0.183 (+0.396 ± 0.263) | +0.131 ± 0.145 (+0.044 ± 0.211) | +0.124 ± 0.150 (+0.031 ± 0.191) |
|  | Own: cone, margin 2 + W200 | 3 | +0.181 ± 0.185 (+0.313 ± 0.124) | +0.236 ± 0.132 (+0.180 ± 0.189) | +0.386 ± 0.192 (+0.257 ± 0.241) | +0.391 ± 0.192 (+0.149 ± 0.127) |
|  | Own: cone, margin 2 + W200 | 5 | +0.106 ± 0.162 (+0.268 ± 0.204) | +0.278 ± 0.152 (+0.286 ± 0.171) | +0.327 ± 0.136 (+0.622 ± 0.182) | +0.430 ± 0.155 (+0.008 ± 0.119) |
|  | Own: cone, margin 3 + W200 | 3 | +0.508 ± 0.182 (+0.386 ± 0.214) | +0.346 ± 0.141 (+0.308 ± 0.221) | +0.514 ± 0.180 (+0.036 ± 0.155) | +0.089 ± 0.128 (+0.038 ± 0.169) |
|  | Own: cone, margin 3 + W200 | 5 | +0.483 ± 0.247 (+0.594 ± 0.191) | +0.489 ± 0.188 (+0.650 ± 0.196) | +0.316 ± 0.125 (+0.349 ± 0.184) | +0.405 ± 0.188 (+0.082 ± 0.157) |
|  | Walls known: margin 2 + W200 | 3 | −0.001 ± 0.018 (+0.073 ± 0.023) | +0.045 ± 0.031 (−0.079 ± 0.048) | −0.025 ± 0.036 (+0.067 ± 0.077) | +0.060 ± 0.027 (+0.160 ± 0.080) |
|  | Walls known: margin 2 + W200 | 5 | −0.000 ± 0.028 (+0.077 ± 0.021) | +0.038 ± 0.035 (−0.042 ± 0.043) | −0.035 ± 0.038 (+0.142 ± 0.059) | +0.060 ± 0.034 (−0.110 ± 0.118) |
| Gen 113 | Own: margin 2 + W200 | 3 | +0.208 ± 0.147 (+0.200 ± 0.154) | +0.137 ± 0.085 (+0.102 ± 0.063) | +0.311 ± 0.161 (+0.337 ± 0.149) | −0.094 ± 0.219 (+0.211 ± 0.127) |
|  | Own: margin 2 + W200 | 5 | +0.085 ± 0.176 (+0.190 ± 0.133) | +0.159 ± 0.098 (+0.071 ± 0.067) | +0.214 ± 0.174 (+0.144 ± 0.167) | −0.250 ± 0.192 (−0.013 ± 0.169) |
|  | Own: cone, margin 3 + W200 | 3 | +0.035 ± 0.202 (+0.319 ± 0.194) | +0.159 ± 0.120 (+0.323 ± 0.136) | +0.304 ± 0.116 (+0.438 ± 0.251) | +0.256 ± 0.140 (+0.279 ± 0.158) |
|  | Own: cone, margin 3 + W200 | 5 | +0.072 ± 0.195 (+0.168 ± 0.120) | +0.242 ± 0.131 (+0.446 ± 0.140) | +0.432 ± 0.127 (+0.342 ± 0.230) | −0.021 ± 0.150 (+0.206 ± 0.148) |

Deaths in each flat's 32 episodes (nominal and robust), U = 1 → 3 → 5:

| Brain | Map | Home | Flat 2 | Flat 4 | Flat 5 | All |
|---|---|---|---|---|---|---|
| Teacher | Own: margin 2 + W200 | 4 → 0 → 1 | 4 → 0 → 0 | 24 → 13 → 11 | 22 → 20 → 20 | 54 → 33 → 32 |
|  | Own: margin 3 + W200 | 17 → 5 → 9 | 11 → 6 → 3 | 32 → 25 → 25 | 32 → 30 → 27 | 92 → 66 → 64 |
|  | Own: cone, margin 2 + W200 | 4 → 1 → 1 | 4 → 0 → 0 | 16 → 10 → 5 | 25 → 18 → 20 | 49 → 29 → 26 |
|  | Own: cone, margin 3 + W200 | 13 → 4 → 4 | 11 → 6 → 2 | 29 → 20 → 17 | 31 → 29 → 24 | 84 → 59 → 47 |
|  | Walls known: margin 2 + W200 | 0 → 0 → 0 | 0 → 0 → 0 | 0 → 0 → 0 | 1 → 1 → 2 | 1 → 1 → 2 |
| Gen 113 | Own: margin 2 + W200 | 2 → 0 → 0 | 1 → 0 → 0 | 9 → 6 → 8 | 15 → 16 → 18 | 27 → 22 → 26 |
|  | Own: cone, margin 3 + W200 | 2 → 1 → 1 | 5 → 0 → 0 | 10 → 5 → 5 | 14 → 11 → 15 | 31 → 17 → 21 |

Blows an hour awake, U = 1 → 3 → 5, nominal (robust):

| Brain | Map | Home | Flat 2 | Flat 4 | Flat 5 |
|---|---|---|---|---|---|
| Teacher | Own: margin 2 + W200 | 85 → 67 → 83 (80 → 82 → 114) | 90 → 77 → 79 (97 → 67 → 86) | 95 → 102 → 102 (109 → 120 → 111) | 111 → 102 → 132 (110 → 112 → 135) |
|  | Own: margin 3 + W200 | 39 → 33 → 59 (55 → 54 → 89) | 52 → 70 → 70 (60 → 76 → 101) | 56 → 71 → 91 (70 → 93 → 103) | 52 → 82 → 72 (68 → 81 → 111) |
|  | Own: cone, margin 2 + W200 | 101 → 92 → 91 (110 → 88 → 93) | 117 → 107 → 95 (104 → 106 → 102) | 140 → 110 → 129 (126 → 138 → 123) | 148 → 126 → 125 (144 → 144 → 148) |
|  | Own: cone, margin 3 + W200 | 56 → 41 → 52 (60 → 57 → 59) | 62 → 54 → 61 (65 → 75 → 53) | 57 → 47 → 50 (57 → 75 → 71) | 57 → 59 → 50 (83 → 76 → 95) |
|  | Walls known: margin 2 + W200 | 21 → 20 → 26 (33 → 24 → 23) | 35 → 32 → 24 (40 → 36 → 36) | 22 → 26 → 20 (29 → 34 → 29) | 19 → 16 → 20 (28 → 27 → 48) |
| Gen 113 | Own: margin 2 + W200 | 48 → 46 → 56 (46 → 40 → 53) | 61 → 51 → 53 (61 → 56 → 50) | 58 → 58 → 64 (70 → 51 → 64) | 69 → 68 → 83 (60 → 69 → 70) |
|  | Own: cone, margin 3 + W200 | 34 → 32 → 35 (35 → 27 → 25) | 52 → 38 → 35 (59 → 51 → 40) | 39 → 40 → 37 (43 → 38 → 54) | 42 → 40 → 42 (49 → 53 → 70) |

- The price lifts every arm of the teacher with its own map over the four flats: U = 3 by 0.231–0.364 (robust
  0.192–0.332), U = 5 by 0.220–0.423 (robust 0.184–0.419), and lowers no flat's mean by more than 0.1 (the most: U = 5
  with the old map's margin 2 + W200 in flat 5, robust, −0.054 ± 0.154).
- The four arms' deaths of their 512 episodes: 279 → 187 with U = 3 and 169 with U = 5. With the old map's margin 2 +
  W200 and U = 3 it dies in none of the 64 episodes at home and in flat 2 (U = 1: 8), in 13 of 32 in flat 4 (24), but
  still in 20 of 32 in flat 5 (22).
- The best with its own map is the old map's margin 2 + W200 with U = 3: 0.373 (robust 0.081), 0.290 above U = 1 (robust
  0.332). The map now costs the teacher 0.648 (robust 0.848; the walls known − its own map, both with U = 3), against
  0.918 (1.125) with U = 1.
- U = 5 − U = 3 in the four arms: −0.069, +0.061, −0.013 and +0.059 (robust −0.083, −0.026, +0.071 and +0.227), so
  neither is better on the whole. In the best arm U = 3 is better both ways, and so it is for generation 113 in both its
  arms (U = 5 − U = 3: −0.088 and −0.007, robust −0.115 and −0.049). The oracle's way too makes the cells its sensors
  have not swept 3 times as costly (`UNSEEN_COST`, spider/oracle.py).
- With the walls known the price changes little: U = 3 +0.020 (robust +0.055), U = 5 +0.016 (+0.017); the deaths, 1 with
  U = 1, are 1 and 2.
- Generation 113 gains less: U = 3 +0.140 and +0.188 (robust +0.213 and +0.340), U = 5 +0.052 and +0.181 (+0.098 and
  +0.290), deaths 27 → 22 and 31 → 17 with U = 3. With the old map's margin 2 + W200 and U = 3 it scores 0.702 (0.597),
  0.329 above the teacher there (robust 0.516), though it was evolved with U = 1's ways.
- With the old map's margin 3 + W200 the price raises the blows an hour awake (U = 5 in all 8 cells, at home nominal
  from 39 to 59), with the cone it mostly cuts them (U = 5 raises 1 and 2 of the 8).
- The arena traced (home's 2000013, nominal, the cone's margin 3 + W200) lives with U = 3 and 5: +0.703 (7 meals) and
  +1.369 (8 meals), against −0.828 with U = 1 (its battery empty at 410 s, 1 meal).
- The rerun of exp103's arm without the flag gives its 32 rows to the digit: the default keeps the old way, and the
  runs' `--threads 2` changes nothing.

Against the expectations: with U = 5 the teacher beats U = 1 in at least 3 of the 4 arms (50 %: yes, all 4); with the
cone's margin 3 + W200 by more than 0.1 (50 %: yes, +0.423); with the old map's margin 2 + W200 U = 3 or 5 beats U = 1
by more than 0.05 (40 %: yes, +0.290 and +0.220); some arm beats the old map's margin 2 + W200 at U = 1 by more than 0.1
nominal and robust (25 %: yes, four: the old map's and the cone's margin 2 + W200 with U = 3 and 5; the most, the old
map's with U = 3, by 0.290, robust 0.332); with U = 5 the deaths fall by at least a fifth (40 %: yes, 279 → 169); U = 5
beats U = 3 in at least 3 of the 4 arms (50 %: no, 2); with the cone's margin 3 + W200 U = 5 raises the blows an hour
awake in at least 6 of the 8 cells (50 %: no, 2); with the walls known U = 5 is within 0.05 of 1.001 (60 %: yes, 1.017),
and so is U = 3 (the addition, 80 %: yes, 1.021); generation 113 gains less from U = 5 than the teacher in both its arms
(60 %: yes, +0.052 against +0.220 and +0.181 against +0.423); the death traced lives with U = 5 (40 %: yes); the rerun
matches to the digit (95 %: yes).

By the plan's rule: U = 3 and U = 5 both beat U = 1 nominal and robust in all 4 arms, lowering no flat by more than 0.1,
and with the walls known they cost nothing (+0.020 and +0.016): both are candidates for the default. With them five arms
beat the old map's margin 2 + W200 at U = 1 nominal and robust (the four above and the cone's margin 3 + W200 with U =
5, by 0.095 and robust 0.200); the best both ways is the old map's margin 2 + W200 with U = 3, so the candidate is
`--way-margin 2 --wall-cost 200 --unknown-cost 3` without the cone: the user's call, and the brains that take the way as
an input (the pupils, generation 113) would need training again.

Filmed (nominal; made on the Mac, the scores match pc1's runs to the digit): the arena traced with U = 5, and a death
the price leaves. In flat 5's arena 2000012 the old map's margin 2 + W200 with U = 3 has 2 meals by 210 s, then stays
about the middle rooms, hitting the walls 16 times more by the passages there (19 blows and 100 s touching in all), and
never docks again: its battery runs out at 561 s (U = 1: at 588 s).

![exp104: the teacher with its own map, the cone, margin 3 + W200 + U5, home's arena 2000013: +1.369, lives, 8 meals](https://raw.githubusercontent.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/master/films/exp104-teacher-own-map-cone-margin-3-wall-cost-200-unknown-cost-5-home-arena-2000013.gif)
![exp104: the teacher with its own map, margin 2 + W200 + U3, flat 5's arena 2000012: −1.079, its battery empty at 561 s, 2 meals](https://raw.githubusercontent.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/master/films/exp104-teacher-own-map-margin-2-wall-cost-200-unknown-cost-3-flat-5-arena-2000012.gif)

**Conclusions.**

- The detours through the unseen were a common killer of the teacher with its own map: a price on the unseen lifts every
  arm by 0.22–0.42 over the four flats, cuts its deaths by a third (279 → 187 with U = 3, 169 with U = 5) and costs
  nothing with the walls known. exp103 traced one such death; this is how common they were.
- U = 3 is as good as U = 5 for the teacher, and better in the best arm and for generation 113, as the oracle prices the
  unseen. The candidate default: the old map's margin 2 + W200 + U = 3 (0.373, robust 0.081), the user's call.
- The map still costs the teacher 0.65 (robust 0.85), most of it now in flats 4 and 5, where it still dies in 13 and 20
  of 32 episodes. Next in this line: sort flat 5's deaths with U = 3 by what happened (the film's: hitting walls by the
  passages, never docking again), before another fix.
- Generation 113 gains from U = 3 too (+0.14 and +0.19), though evolved with U = 1's ways: a teacher, pupil and
  evolution with U = 3 may gain more (issue 42's ladder, once the default is chosen).

## 105. What kills the teacher in flat 5 (2026-12-15, done: it heads for a lit plate behind a wall)

**Question.** With exp104's best way (the old map, margin 2 + W200 + U = 3) the teacher with its own map lives every
episode at home and in flat 2, but dies in 13 of flat 4's 32 episodes and 20 of flat 5's. The one death filmed (flat 5,
2000012, nominal) ate twice by 210 s, then hit the walls 16 more times by the middle rooms' passages and never docked
again. What happens in the others? Sorting them comes before another fix.

**Setup.** A new tool, `spider.deaths` (an output directory, then score's arguments; it runs score's batches in both
worlds, the same arenas and noise), takes each episode that dies from its last wake to its death: when it last ate and
woke, its battery then, the true way from where it woke to each plate lit then (over the true walls, keeping the body's
radius off them), how far it walked after that, how long it touched and how many blows, and whether it died asleep; and
draws map_diag's PNG, its way from its last wake. Each death goes to the first class it fits:

1. asleep: it dies asleep;
2. out of reach: at its last wake no plate lit then is nearer by the true way than its battery carries it at full speed
   straight ahead (battery × `--life` / the drain × `FORWARD`, about 75 m on a full battery);
3. stuck: in its last 300 s alive it touched for at least a quarter of the time;
4. astray: the rest, a lit plate in reach and few touches: its way led it elsewhere.

Then each class's PNGs are looked at for what they share. Flat 5's 16 test arenas, nominal and robust, with exp104's
flags, on pc2 (it gives the same digits as pc1, where exp104 ran; the code is exp104's, 24c54e1, and the tool, 629a50c);
the scores must match exp104's to the digit. Flat 4's 16 arenas the same way, for a second look (the Expected is for
flat 5).

**Expected.**

- The tool reproduces exp104's 32 scores to the digit: 95 %.
- stuck is the commonest class: 40 %.
- astray takes at least a quarter of the deaths: 50 %.
- asleep takes at least a quarter: 25 %.
- out of reach takes at least a quarter: 25 %.
- In at least half of the deaths it hits the walls 5 times or more after its last wake: 50 %.

By the result: stuck points at the steering by the passages (the margin, the reflex), astray at the map and the way
(stray cells, walls not yet seen), asleep at when the teacher wakes (exp97's 2000003), out of reach at which plate it
picks and when it sets off.

**Actual.** The tool gives all 32 of exp104's scores and lifetimes in each flat to the digit. The deaths by class,
nominal + robust:

| Flat | Deaths | Asleep | Out of reach | Stuck | Astray |
|---|---|---|---|---|---|
| 5 | 10 + 10 | 0 | 0 | 1 + 1 | 9 + 9 |
| 4 | 5 + 8 | 0 | 0 | 0 + 2 | 5 + 6 |

In flat 5, from its last wake:

- its battery carried it 14 to 75 m (full in 10 of the 20), and a plate lit then was 4.6 to 17.6 m away by the true way;
- it walked a median 2.5 times that way (1.6 to 5.0), came within 2 m of a lit plate in 19 of the 20 (median 1.31 m) and
  lay on none;
- it hit the walls 5 times or more in 16 of the 20 (median 8);
- 4 never ate, dying at 205 to 318 s on the battery they started with.

Flat 4 is the same: 10 of 13 came within 2 m of a lit plate (median 0.97 m), 11 hit the walls 5 times or more, and the
median walk was 2.6 times the way.

The PNGs share one picture: the lit plate it makes for is near in a straight line but behind a wall, and it walks along
that wall, or presses into the corner of its room nearest the plate, till its battery is empty. In flat 5's robust
2000004 it never eats and dies at 302 s against the wall over plate 1 (the film). In flat 4's nominal 2000003 it presses
into its room's corner 0.68 m from plate 1 through the wall, 6.6 m by the way round. Once (flat 5's nominal 2000005,
woken with 14 m of reach) it passed 0.12 m from lit plate 2 without lying down and died on its way to plate 0.

![exp105: the teacher with its own map, margin 2 + W200 + U3, flat 5's arena 2000004 (robust): never eats, its battery empty at 302 s against the wall over plate 1](https://raw.githubusercontent.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/master/films/exp105-teacher-own-map-margin-2-wall-cost-200-unknown-cost-3-flat-5-arena-2000004.gif)

Against the Expected:

- the tool reproduces exp104's 32 scores to the digit (95 %): yes, in both flats;
- stuck is the commonest class (40 %): no, 2 of 20; astray has 18;
- astray takes at least a quarter (50 %): yes, 18 of 20;
- asleep takes at least a quarter (25 %): no, none;
- out of reach takes at least a quarter (25 %): no, none;
- at least half hit the walls 5 times or more after the last wake (50 %): yes, 16 of 20.

So it is the map and the way. The teacher dies neither asleep nor short of battery nor stuck, but making for a plate
through a wall; exp107 asks why its way leads there.

## 106. Exp104's way on fresh arenas (2026-12-15, done: it holds, at under half its test gain)

**Question.** The candidate way of exp102 and exp104 (the old map's margin 2 + W200 + U = 3) was picked on the same 16
test arenas a flat that measured it: with its own map the teacher's mean over the four flats rose from 0.039 (robust
−0.290) with the defaults (margin 2, no wall cost, U = 1) to 0.373 (0.081), and +0.290 (0.332) of it came from U = 3.
Does the gain hold on arenas none of the choices saw?

**Setup.** The 64 development arenas of each of the four flats (`--episodes 64 --first 100`; at home and in flat 2
exp93's), nominal and robust, exp104's flags otherwise. The arms, each with its own map:

- the teacher: A, the defaults; B, `--way-margin 2 --wall-cost 200`; C, B with `--unknown-cost 3`;
- exp93's CMA-ES s1 at generation 599 (evolved with A's way): A and C.

20 runs on pc2 at 629a50c, paired arena by arena.

**Expected** (over the four flats' 256 arenas, nominal and robust).

- The teacher's C − A at least half its gain on the test arenas (+0.334, robust +0.371) both ways: 60 %.
- The teacher's C − B at least half its gain there (+0.290, robust +0.332) both ways: 50 %.
- With C no flat's mean falls below A's by more than 0.1, for the teacher, nominal and robust: 70 %.
- The teacher's deaths with C at most two thirds of A's (of 512 episodes): 60 %.
- Generation 599's C − A above 0 both ways: 55 %.

If the teacher's C keeps at least half its test gain both ways, the candidate stands (the defaults stay the user's
call); if not, the test arenas flattered it, and ways should be picked on development arenas.

**Actual.** 20 runs at 629a50c on pc2. The teacher's mean by flat, nominal (robust), and its deaths of 64 a flat
(home/2/4/5):

| Arm | Home | Flat 2 | Flat 4 | Flat 5 | Four flats | Deaths, nominal; robust |
|---|---|---|---|---|---|---|
| A | +0.580 (+0.221) | +0.700 (+0.522) | −0.526 (−0.733) | −0.735 (−0.794) | +0.005 (−0.196) | 9/4/32/47; 20/8/44/52 |
| B | +0.630 (+0.266) | +0.667 (+0.519) | −0.455 (−0.733) | −0.729 (−0.757) | +0.028 (−0.176) | 7/5/31/47; 18/10/45/52 |
| C | +0.744 (+0.436) | +0.965 (+0.767) | −0.415 (−0.601) | −0.690 (−0.766) | +0.151 (−0.041) | 1/0/28/42; 11/1/37/42 |

Paired arena by arena, ± SE:

| Pair | Home | Flat 2 | Flat 4 | Flat 5 | Four flats |
|---|---|---|---|---|---|
| C − A | +0.164 ± 0.094 (+0.214 ± 0.132) | +0.265 ± 0.066 (+0.245 ± 0.085) | +0.111 ± 0.124 (+0.132 ± 0.092) | +0.044 ± 0.096 (+0.028 ± 0.091) | +0.146 ± 0.049 (+0.155 ± 0.051) |
| C − B | +0.114 ± 0.089 (+0.169 ± 0.123) | +0.297 ± 0.072 (+0.248 ± 0.085) | +0.041 ± 0.114 (+0.132 ± 0.092) | +0.039 ± 0.097 (−0.009 ± 0.091) | +0.123 ± 0.047 (+0.135 ± 0.049) |
| B − A | +0.049 ± 0.026 (+0.045 ± 0.038) | −0.032 ± 0.019 (−0.003 ± 0.020) | +0.071 ± 0.040 (+0.000 ± 0.038) | +0.006 ± 0.015 (+0.037 ± 0.017) | +0.023 ± 0.013 (+0.020 ± 0.015) |

Generation 599 of exp93's s1:

| Arm | Home | Flat 2 | Flat 4 | Flat 5 | Four flats | Deaths, nominal; robust |
|---|---|---|---|---|---|---|
| A | +1.036 (+0.770) | +1.173 (+1.008) | +0.233 (−0.197) | −0.228 (−0.427) | +0.554 (+0.289) | 1/1/11/31; 6/5/26/41 |
| C | +1.042 (+0.789) | +1.309 (+1.138) | +0.195 (−0.120) | −0.042 (−0.369) | +0.626 (+0.360) | 1/0/14/24; 6/0/28/39 |
| C − A | +0.005 ± 0.058 (+0.018 ± 0.088) | +0.136 ± 0.051 (+0.130 ± 0.072) | −0.038 ± 0.074 (+0.077 ± 0.100) | +0.186 ± 0.088 (+0.058 ± 0.075) | +0.072 ± 0.035 (+0.071 ± 0.042) | |

The films: home's arena 2000111 (nominal), where the two ways part most. With A the teacher makes for the plate at the
end of the wall between the two rooms, hits the wall and wanders the left room till its battery is empty at 206 s,
never docking (−0.747); with C it docks there and at the top plate, and lives the 1800 s with 7 dockings (+1.453).

![exp106: the teacher with its own map and the defaults (A), home's arena 2000111 (nominal): never docks, its battery empty at 206 s](https://raw.githubusercontent.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/master/films/exp106-teacher-own-map-defaults-home-arena-2000111.gif)

![exp106: the teacher with its own map, margin 2 + W200 + U3 (C), home's arena 2000111 (nominal): 7 dockings, lives the 1800 s](https://raw.githubusercontent.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/master/films/exp106-teacher-own-map-margin-2-wall-cost-200-unknown-cost-3-home-arena-2000111.gif)

Against the Expected:

- the teacher's C − A at least half its test gain (+0.167, robust +0.186) both ways (60 %): no, +0.146 ± 0.049
  (+0.155 ± 0.051), 44 % (42 %) of it;
- C − B at least half its test gain (+0.145, robust +0.166) both ways (50 %): no, +0.123 ± 0.047 (+0.135 ± 0.049);
- no flat's mean with C below A's by more than 0.1 (70 %): yes, C − A is above 0 in every flat both ways, flat 5's
  +0.044 (robust +0.028) the least;
- the teacher's deaths with C at most two thirds of A's (60 %): no, 162 against 216, three quarters;
- generation 599's C − A above 0 both ways (55 %): yes, +0.072 ± 0.035 (+0.071 ± 0.042).

So, by the plan's rule, the test arenas flattered the candidate: on fresh arenas it keeps under half its gain there, and
ways should be picked on development arenas from now on. What it keeps is real: three SE both ways, above 0 in every
flat. It is U3's: W200 alone gives +0.023 ± 0.013 (+0.020 ± 0.015). Flat 5 gains least; exp107 asks what the teacher
makes for as it dies. Exp93's CMA-ES brain, evolved with A's way, takes +0.07 from C without retraining.

## 107. What the teacher makes for when it dies (2026-12-15, done: its way runs where its map has no wall)

**Question.** In exp105, 29 of the teacher's 33 deaths in flats 4 and 5 are astray, and the PNGs show it making for a
lit plate behind a wall. Its way (`fast_reflex.path`) runs over its own map to the plate its memory holds lit nearest in
a straight line. A cell its map holds as a wall is not forbidden, only dear (W200, scaled by how sure the map is); a
cell near one costs 21 and an unseen one 3. Which is it:

- (a) its map lacks the wall, and the way runs through the unseen where the wall stands (issue 49's unknown cost);
- (b) its map holds the wall, but crossing it looks cheaper than the way round (the wall cost, or a doorway its map
  holds closed, issue 48);
- (c) it makes for the wrong plate, the nearest in a straight line rather than by the way?

**Setup.** `spider.deaths` now also keeps each robot's brain as it died (its map, its memory of the plates and where it
stood) and takes from it:

- the plate its memory held lit nearest in a straight line (as `fast_reflex.step` picks it) and whether it was lit;
- the straight distance and the true way to that plate;
- its own way there over its map then (`fast_reflex.path` with its flags) and how many of that way's cells its map held
  as obstacles (crossed);
- the plate lit then nearest by the true way.

The PNGs now draw its map as it died. Exp105's runs again (flats 4 and 5, the 16 test arenas, nominal and robust,
exp104's flags) on pc2; the scores and the classes must be exp105's.

**Expected** (over the astray deaths, 29 in exp105).

- Its goal as it died was a lit plate in at least three quarters: 70 %.
- Its own way crossed a cell its map held as an obstacle (b) in at least a quarter: 35 %.
- Its own way, crossing none, was shorter than the true way by more than a third (a) in at least half: 55 %.
- Its goal was not the lit plate nearest by the true way (c) in at least half: 40 %.

By the result: (a) points at the unseen's price, or at a way that looks before it trusts what it has not seen; (b) at
the wall cost (a sure wall dearer still) or at stray cells closing doorways; (c) at picking the plate by the way's
length.

**Actual.** At e0299fb on pc2 (`runs/exp107/f4`, `f5`). `spider.deaths` gives exp105's columns to the digit (64 + 64
rows, no difference), so the new columns describe the same deaths. Over the 29 astray deaths:

| Check | Deaths | Expected | Verdict |
|---|---|---|---|
| Its goal was a lit plate | 29 of 29 | at least three quarters: 70 % | yes |
| (b) its own way crossed a cell its map held as an obstacle | 0 | at least a quarter: 35 % | no |
| (a) crossing none, shorter than the true way by more than a third | 10 | at least half: 55 % | no |
| (c) its goal was not the lit plate nearest by the true way | 3 | at least half: 40 % | no |

By flat and world, (a), (c) and the lit goals: flat 5 nominal 4, 0, 9; robust 3, 1, 9; flat 4 nominal 2, 2, 5; robust 1,
0, 6. Its own way over the true way: median 0.97, from 0.14 to 1.59.

**Beyond the plan: where the way runs.** The snapshots made again on the Mac (the same command; the own way equals pc2's
to the digit in all 33 deaths with a goal) and each way's cells taken from a copy of `fast_reflex.path`'s A* (its length
equals the own way in all 33). A cell of the way squeezes if the body cannot be there: nearer than 0.23 m (the body's
radius 0.28 m less 0.05) to a true wall or post, and more than 0.3 m from where it stood and 0.4 m from the plate.

- In 21 of the 29 astray deaths the way squeezes (flat 5: 14 of 18, flat 4: 7 of 11), and in 16 its cells go inside a
  true wall; so does it in all 4 stuck deaths. The plan's test for (a) caught 10 of the 21; the other 11 ways are not
  much shorter than the true one, or longer (e.g. flat 5 robust 2000013: 9.6 m against 13.4 m, 21 cells inside walls).
- Its map at the squeezes: 250 of the 264 cells unseen, 13 free, 1 weak, none an obstacle.
- Mostly (15 deaths) the way goes 1–3 cells inside a wall, near walls its map holds: 18 of these 20 cells are 0.1–0.32 m
  from the nearest cell its map holds as an obstacle. The walls there are mapped only in part (in the film's death,
  below, with a gap of five cells never seen), and the way's margin, 2 cells (0.2 m), lets it pass nearer to a wall than
  the body's radius, 0.28 m. In 4 deaths (flat 5 nominal 2000012, robust 2000012 stuck, 2000013 and 2000015) it runs
  13–21 cells through walls, 8–13 of them more than 0.3 m from any cell its map holds as an obstacle: walls it never
  mapped.
- The 8 astray deaths without a squeeze died with a way the body can pass, 0.4–4.9 m long (the true way 0.4–4.6 m): what
  spent their battery lies earlier than a snapshot at death can see.

**The film's death traced** (flat 5, nominal arena 2000003, the same batch of 16 again on the Mac, its map near the wall
kept every step; `/tmp/d107/trace.py`). It reproduces the death: 656 s, the same pose, and the map before the last step
equals the snapshot. In this setup only the sonar and the bumps mark walls in the map (the camera's ranges are off), the
sonar one cell an echo, on the beam's centre line. Woken full at 331 s with plate 2 the only lit one, it reaches the
small room under that plate by 450 s and walks to and fro under the room's top wall (from x = −3.9 to −1.6 m) for 200 s.
As it dies the plate is 1.0 m away straight and 7.8 m by the true way; its last way, 1.5 m, goes up through a gap in the
mapped wall where five cells stayed exactly zero all 657 steps: never seen, not an echo cancelled out.

![exp107: the teacher in flat 5, nominal arena 2000003](https://raw.githubusercontent.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/master/films/exp107-teacher-own-map-margin-2-wall-cost-200-unknown-cost-3-flat-5-arena-2000003.gif)

Flat 5, nominal arena 2000003 (−0.471, as `deaths.tsv`): it wakes full at 331 s on the right, crosses to the small room
under plate 2 by 450 s and walks to and fro under its top wall till it dies at 656 s.

**Fixes tried on the snapshots** (`/tmp/d107/route2.py`): the way's price for an unseen cell within the margin of a
mapped wall raised to the wall's, or for a cell between mapped walls nearer than the body's width. The film's way then
goes round (7.1 m, the true way 7.8 m), but over the 33 the ways squeeze about as often (flat 5: 16 → 16; flat 4: 9 → 7,
or 10 with free cells too), through walls not yet seen.

**Conclusions.**

- Not (b): the way never crosses a wall its map holds. Seldom (c): it makes for the right plate. It is (a) in a wider
  sense than the plan's test: where the way runs, the map has no wall, though the way is often not much shorter than the
  true one.
- The map is thin: one cell an echo leaves stretches of walls unseen even after minutes beside them, and the margin lets
  the way pass nearer than the body. A wider margin was worse in exp104 (issue 48: doorways close on stray cells), and
  the cone did not help there; pricing the gaps cannot see walls not yet mapped.
- A denser map: the camera as a range finder (exp77; its blind zone measured on the real robot, `--camera-near`) has
  never fed the teacher's map: exp108.
- In 8 of the 29 the way at death is sound: what went wrong lies earlier than a snapshot at death can see.

## 108. The camera's ranges in the teacher's map (2026-12-15, done: they save it, 85 % of knowing the walls)

**Question.** In exp107 the teacher's way at death runs where its map has no wall. Its map's walls come only from the
sonar's centre line and its bumps, one cell an echo, which leaves stretches of walls unseen after minutes beside them.
The camera as a range finder (exp77: 7 rays across its 73° field, up to 2 m, off by 5 %; with `--camera-near`, no nearer
than the floor it sees, measured on the robot: 0.43–0.63 m) has never fed the teacher's map. Would it save the teacher?
The ranges are assumed, not measured: whether the real camera can tell how far a wall is (e.g. by where the floor meets
it) is not known. So this asks what such a sensor would be worth; if much, measuring it on the robot comes next.

**Setup.** Exp106's C (the old map's margin 2 + W200 + U = 3, each brain with its own map) on the same 64 development
arenas of each of the four flats (`--episodes 64 --first 100`), nominal and robust, against D: C with the camera's
ranges (`--camera-walls`, `--camera-near`; score takes them since 9e2dc77). The teacher, and exp93's CMA-ES s1 at
generation 599, whose brain gets the ranges through its map only (`fast_reflex` puts them in the map and nowhere else).
D is paired arena by arena with exp106's C. The new commit changes nothing without the flags: the teacher's C in flat 5
is run again and must give exp106's to the digit. The ranges draw from the generator the noise draws from, so D's noise
differs from C's, as between any two arms. 9 runs on pc2 at 9e2dc77.

**Expected** (over the four flats' 256 arenas, nominal and robust). A smoke run before this plan, the teacher on flat
5's first 4 development arenas, gave D − C +0.690 (robust +0.466), a hint only.

- The teacher's D − C above +0.1 both ways: 55 %.
- The teacher's deaths with D at most three quarters of C's (162 of 512): 50 %.
- Of the four flats, flat 5 gains the teacher most, nominal: 40 %.
- Generation 599's D − C above 0 both ways: 50 %.
- The teacher's touching time with D below C's, both ways: 60 %.

If the teacher's D − C is above +0.1 both ways, the camera's ranges are worth measuring on the robot; if not, the deaths
with D (as exp107) tell whether its map is still thin where it dies, or the way fails elsewhere.

**Actual.** 9 runs at 9e2dc77 on pc2 (`runs/exp108`). The teacher's C in flat 5 run again gives exp106's table to the
digit (all 128 rows, every column). The teacher's mean by flat, nominal (robust), and its deaths of 64 a flat
(home/2/4/5), D paired arena by arena with C, ± SE:

| Arm | Home | Flat 2 | Flat 4 | Flat 5 | Four flats | Deaths, nominal; robust |
|---|---|---|---|---|---|---|
| C (exp106) | +0.744 (+0.436) | +0.965 (+0.767) | −0.415 (−0.601) | −0.690 (−0.766) | +0.151 (−0.041) | 1/0/28/42; 11/1/37/42 |
| D | +1.125 (+1.080) | +1.169 (+1.116) | +0.714 (+0.596) | +0.475 (+0.413) | +0.871 (+0.801) | 0/0/0/0; 0/0/0/5 |
| D − C | +0.382 ± 0.050 (+0.645 ± 0.090) | +0.204 ± 0.034 (+0.349 ± 0.063) | +1.128 ± 0.098 (+1.198 ± 0.092) | +1.165 ± 0.096 (+1.179 ± 0.096) | +0.720 ± 0.037 (+0.843 ± 0.043) | |

D does better on 240 of the 256 arenas (robust 243). Generation 599 of exp93's s1:

| Arm | Home | Flat 2 | Flat 4 | Flat 5 | Four flats | Deaths, nominal; robust |
|---|---|---|---|---|---|---|
| C (exp106) | +1.042 (+0.789) | +1.309 (+1.138) | +0.195 (−0.120) | −0.042 (−0.369) | +0.626 (+0.360) | 1/0/14/24; 6/0/28/39 |
| D | +1.302 (+1.266) | +1.342 (+1.240) | +0.808 (+0.747) | +0.608 (+0.465) | +1.015 (+0.929) | 0/0/0/1; 0/0/0/5 |
| D − C | +0.261 ± 0.050 (+0.477 ± 0.066) | +0.033 ± 0.044 (+0.101 ± 0.048) | +0.614 ± 0.080 (+0.867 ± 0.076) | +0.650 ± 0.073 (+0.834 ± 0.077) | +0.389 ± 0.032 (+0.570 ± 0.034) | |

**Beyond the plan: the walls known.** How much of what its map lacks do the ranges give? The teacher's C with the true
walls in its map from the start (`--know-walls`, K; 4 runs more, the same arenas):

| Arm | Home | Flat 2 | Flat 4 | Flat 5 | Four flats | Deaths, nominal; robust |
|---|---|---|---|---|---|---|
| K | +1.190 (+1.100) | +1.208 (+1.107) | +0.865 (+0.770) | +0.733 (+0.577) | +0.999 (+0.888) | 0/0/0/0; 0/0/1/2 |
| K − D | +0.065 ± 0.022 (+0.020 ± 0.029) | +0.039 ± 0.023 (−0.008 ± 0.016) | +0.152 ± 0.032 (+0.173 ± 0.040) | +0.258 ± 0.036 (+0.163 ± 0.046) | +0.128 ± 0.015 (+0.087 ± 0.017) | |

K − C is +0.848 ± 0.040 (robust +0.930 ± 0.046), so the ranges give 85 % (91 %) of what knowing the walls gives. The
teacher an episode, over the 256 arenas, nominal (robust):

| Arm | Meals | Awake | Touching | Blows |
|---|---|---|---|---|
| C | 5.87 (5.33) | 382 s (382 s) | 74.2 s (91.0 s) | 11.33 (11.07) |
| D | 7.47 (7.38) | 314 s (327 s) | 90.5 s (97.1 s) | 7.29 (7.06) |
| K | 7.50 (7.42) | 313 s (341 s) | 45.8 s (63.3 s) | 2.29 (2.44) |

The films: flat 5's nominal arena 2000160, where D gains most (+3.906). With C the teacher docks once, by 120 s, then
knocks about the crowded middle below the middle plate (46 blows, touching 171 s) till its battery is empty at 418 s
(−3.109). With D it docks 7 times and lives the 1800 s with 3 blows (+0.797).

![exp108: the teacher with the sonar's map (C), flat 5's arena 2000160 (nominal): 46 blows, its battery empty at 418 s](https://raw.githubusercontent.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/master/films/exp108-teacher-own-map-sonar-only-flat-5-arena-2000160.gif)

![exp108: the teacher with the camera's ranges in its map too (D), the same arena: 7 dockings, lives the 1800 s](https://raw.githubusercontent.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/master/films/exp108-teacher-own-map-camera-ranges-flat-5-arena-2000160.gif)

Against the Expected:

- the teacher's D − C above +0.1 both ways (55 %): yes, +0.720 ± 0.037 (+0.843 ± 0.043);
- its deaths with D at most three quarters of C's (50 %): yes, 5 of 512 against 162, all robust and in flat 5;
- flat 5 gains the teacher most, nominal (40 %): yes, by a hair: +1.165 ± 0.096 against flat 4's +1.128 ± 0.098 (robust,
  flat 4's +1.198 is above flat 5's +1.179);
- generation 599's D − C above 0 both ways (50 %): yes, +0.389 ± 0.032 (+0.570 ± 0.034), flat 2's +0.033 ± 0.044 the
  least;
- the teacher's touching time with D below C's, both ways (60 %): no, 90.5 s against 74.2 s (robust 97.1 s against 91.0
  s), though its blows fall by a third.

**Conclusions.**

- The camera's ranges in its map save the teacher: over the four flats from +0.151 to +0.871 (robust −0.041 to +0.801),
  its deaths from 162 to 5; flats 4 and 5, where it died, gain over 1.1. Exp107's reading holds: its map was too thin.
- They give 85 % (91 %) of what knowing the walls gives. What is left, K − D +0.128 (+0.087), is mostly flats 4 and 5's,
  and shows in the touching: D eats as often as K and is awake as long, but touches twice as long (robust half as long
  again), with three times the blows. Its map still misses or misplaces walls where it walks; where, is a question for
  the deaths' tools.
- Generation 599, evolved without the ranges, takes +0.389 (+0.570) from them untaught, to +1.015 (+0.929), above the
  teacher with them and level with the teacher with the walls known.
- By the plan's rule, the camera's ranges are worth measuring on the robot: can its camera tell how far a wall is, by
  where the floor meets it, within 5 % up to 2 m? Until then they are an assumed sense, and the map stays the sonar's by
  default.

**Beyond the plan: the Ladder's rows** (planned after the conclusions above, before their scores). The Ladder's 16 test
arenas in its four flats and its command (exp95's: without exp106's
`--dark-after 4 --dark-when-emptied --way-margin 2 --wall-cost 200 --unknown-cost 3`), with
`--camera-walls --camera-near`: the teacher and generation 599, 8 runs on pc2 at 9e2dc77. Each is paired arena by arena
with its Ladder rows: its own map (the teacher exp95, generation 599 exp93's scoring in the fixed world) and the walls
known (exp96). exp95's teacher in flat 5 is run again without the flags, to confirm the commit gives its numbers.

**Expected** (nominal).

- The teacher with the ranges at least 0.3 above its own map in both flats 4 and 5: 80 %.
- Its deaths in flats 4 and 5 at most 2 of the 32 (21 with its own map): 75 %.
- The teacher with the ranges within 0.2 of the walls known in every flat: 40 %.
- The ranges give at least 70 % of what the walls known give the teacher over the four flats (85 % on exp108's arenas):
  65 %.
- Generation 599 with the ranges above its own map in every flat: 55 %.

## What the literature says

Moved to [Goals and plan](Goals-and-plan), "Methods to try", with the later surveys.

## What next

Two weaknesses so far:

- It can't unlearn: false memories (experiments 1–2).
- It doesn't search: experiments 1, 3 and 4.

It also can't plan a way round (experiment 2).

Candidate changes, from smallest:

1. **Evolve in a changing world.** Episodes where tags vanish, barriers go up, and the food starts out of sight.
   Evolution only pays for what the world asks; experiments 1–4 become the test set.
2. **A sense of the unexplored.** The direction to the nearest map cells it has never seen (the frontier), as an input
   next to the remembered food. The map and the visit counts are already there.
3. **Forgetting.** A food spot found empty is trusted less each time, or is dropped. Or each tag's regrowth is
   learnt from what it sees, instead of one evolved guess.
4. **A way, not a bearing.** Give the reflex the direction of the next step on a shortest path over the map (a
   search on the occupancy grid), instead of the straight bearing to the food.

**The order (agreed 2026-12-10):**

- **5:** 1 and 2 (5a without the frontier, 5b with it).
- **6:** forgetting.
- **7:** a way, not a bearing.
- **8:** a hand-written baseline: a state machine on the same memory, with no evolution in the brain. For example:
  battery low → A* to the nearest food not known to be gone; hot → lie down; otherwise → the nearest frontier. Its few
  thresholds are tuned by search with the same evaluation budget, to be fair.
- **9:** a held-out test: changes never seen in evolution (two barriers, food that moves, …), run on every brain and
  the baseline, in one table.

If the classical baseline matches the evolved brains, the task is too easy to show what evolution adds. Then we make
the world harder until evolution does better than hand-written rules, or we find that it never does. Either way is
worth knowing.
