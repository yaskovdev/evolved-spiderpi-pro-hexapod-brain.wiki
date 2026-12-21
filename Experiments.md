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

Experiments 1–50 are on [Experiments 1 to 50](Experiments-1-to-50), 51–100 on
[Experiments 51 to 100](Experiments-51-to-100), 101–125 on [Experiments 101 to 125](Experiments-101-to-125) and
126–150 on [Experiments 126 to 150](Experiments-126-to-150): GitHub shows only the first 512,000 bytes of a wiki page.
`python -m spider.wiki_check WIKI --issues` finds a page near that, a link that no longer resolves and, among the
lines not pushed yet, one longer than 120 characters or a wrapped line that GitHub would show as a list item.
`python -m spider.paired --cells A-{}-s7200.tsv B-{}-s7200.tsv ...` pairs arms per arena in each cell (`{}`: the flat
and k, home-k0 to 9-k05), then averages over the cells, with the cells each arm won and lost by twice their error
(`--columns fitness,meals,...` for more than fitness and lived; seeds joined with `+` are one arm; 7ea26cd).

## 151. A teacher that faces the walls its camera has not (2026-12-21, running: the pilot)

**Question.** Issue 53: plates hang on walls, and the frontier ends where the floor is looked at, so a plate whose
floor was looked at with its tag outside the camera's sight is found only by chance (exp150 counts these as missed).
be6f0a0 built the faced-wall frontier (`--frontier-face`, W): the camera marks the sides of the map's walls it faces
(within its reach and the slant at which it reads a tag), and a viewpoint 0.5 to 1.5 m straight before a side not
yet faced is frontier too, where the robot turns to face it. Does W find the plates sooner and score more than
B50L05, exp149's candidate to join? If W as built is too local (below), does a price on the viewpoints mend it?

**Seen before this plan** (10:11 on 21.12): a smoke of B50L05 with and without W in flat 5 over 1800 s at k0, 4
arenas (2000100 to 2000103) in both worlds (`spider.deaths`, `/tmp/x113/face`), a film of each in the robust
2000101, W's map there at 660 s, and smokes of the price below at 0 and inf.

- W lost 0.319 an arena (0.606 against 0.287), lower in 6 of the 8: nominal -0.318, -0.469, -0.164 and +0.198,
  robust -0.006, -1.421, -0.486 and +0.114. Plates known by 1800 s: 33 of 80 without W, 31 with.
- In the robust 2000101 (the worst) W walked 63 m in 1800 s against B50L05's 19 m (43 against 14 m of it to the
  frontier) and ended with 0.03 stored (offspring) against 1.06. Its frontier target first differed at 7 s; from 386
  to 670 s it zigzagged between viewpoints within 3.1 by 2.2 m, its target jumping 107 times (0.1 to 2.8 m, median
  0.5 m).
- Its map at 660 s (`spider.map_diag --targets`): the viewpoints it went for (green dots) lie all over the rooms it
  had seen, while floor frontier (orange) was left east of them and at the doorway south. It never went south, where
  6 of the 10 plates hang (3, 4, 6, 7, 8 and 9); B50L05 went south early.
- So W as built is too local: a viewpoint near the robot is cheaper than the floor frontier into a room not yet
  seen, and each side faced leaves another near one the cheapest.

![exp151's smoke: the ways of B50L05 and B50L05W in flat 5's robust 2000101 over 1800 s, coloured by what each went for](images/exp151-smoke.png)

![exp151: W's map in flat 5's robust 2000101 at 660 s, the viewpoints it went for and the floor frontier left](images/exp151-map660.png)

**The price** (6d1738c, `--face-price M`): a viewpoint costs M metres more than its way and turn, so the floor
frontier comes first unless it is more than M metres dearer; inf: a viewpoint only once no floor frontier can be
reached. With 0 a deaths run of the smoke equals be6f0a0's W byte for byte, with inf B50L05's (in these 1800 s in
flat 5 the floor frontier never ran out).

**Setup.** `/tmp/x113/q151.sh` (exp149's cells' arguments; W, Wn for `--face-price n`, WI for inf), its cells at 8
arenas (2000100 to 2000107) and 2 threads: `EP=8 TH=2 OUT=p151 FLATS="5 4 home" KS=0 q151.sh cells pc1 "" ARM...`,
that is `spider.planner2d score` over 7200 s at k0 with `--each`, both worlds. Arms: B50L05 (the control, run anew,
as 8 arenas are batched unlike exp149's 64), B50L05W (price 0), B50L05W3, B50L05W10 and B50L05WI: 48 runs an arm,
on pc1, queued behind exp150's last two runs. Each arm is compared arena by arena with B50L05: fitness, and for how,
`awake` (s) and `chargers` (the plates it ate from).

**Expected** (the 48 runs an arm unless said), written at 10:11, before any of the pilot's runs:

- W scores below B50L05 in flat 5: 80 %; over the three flats: 75 %. W is awake longer than B50L05: 85 %.
- WI differs from B50L05 in at least half of its home runs (the floor frontier runs out within 2 hours): 70 %; in
  fewer than half of its flat 5 runs: 60 %.
- WI's mean is within 0.15 of B50L05's: 60 %; above W's: 75 %.
- W3's mean lies between W's and WI's: 50 %. W10's is within 0.1 of WI's: 60 %.
- Some W arm's mean is above B50L05's: 45 %; WI's is the highest of the W arms: 40 %.
- In flat 5 some W arm eats from more plates than B50L05 on average: 40 %.

**Decision** (set now). An arm goes on to the 2-hour cells (the ten flats at k0 and k0.5, 64 arenas, paired with
exp149's B50L05 cells) if its mean is above B50L05's and it differs from B50L05 in at least 12 of the 48 runs; of
those, the highest. If exp149 joins N05L05P instead, the same letters go onto N05L05P, paired with its exp149 cells.
If none goes on, W stays off the teacher, and exp150's missed plates say whether to rebuild the viewpoints (say,
only the walls of the room it is in) or to explore more.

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
