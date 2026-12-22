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

## 151. A teacher that faces the walls its camera has not (2026-12-21, done: it loses; nothing says when to stop)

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

**Actual (the pilot, 10:44 on 21.12).** Worse than expected: every W arm scores well below B50L05, in every flat. The
pilot ended at 10:24 on pc1's clock, after the Expected (10:11). Of the Expected:

- W below B50L05 in flat 5 ✓ (−2.76) and over the three flats ✓ (−2.27); W awake longer ✓ in the mean (+163 s), not
  in flat 5 (162 s less).
- WI differs from B50L05 in at least half of its home runs ✓ (12 of 16), in fewer than half of its flat 5 runs ✗ (11
  of 16): in flat 5 too the floor frontier mostly runs out within 2 hours.
- WI's mean within 0.15 of B50L05's ✗ (−1.42); above W's ✓.
- W3's mean between W's and WI's ✓ (−1.63); W10's within 0.1 of WI's ✓ (−1.34 against −1.42).
- Some W arm above B50L05 ✗; WI the highest of the W arms ✗ (W10 is).
- In flat 5 some W arm eats from more plates than B50L05 ✓ (W10 8.38 and WI 7.94 against 7.75).

| B50L05 and | fitness − B50L05's, 48 runs | flat 5 | flat 4 | home | runs that differ (better) | awake | plates eaten from | blows | deaths |
|---|---|---|---|---|---|---|---|---|---|
| (B50L05) | | | | | | 1534 s | | 26.1 | 12 |
| W (price 0) | −2.273 ± 0.386 | −2.76 | −2.73 | −1.32 | 48 (3) | +163 s | −1.19 | +3.1 | 24 |
| W3 | −1.628 ± 0.305 | −1.69 | −2.12 | −1.08 | 48 (12) | +302 s | −0.46 | +5.0 | 19 |
| W10 | −1.344 ± 0.222 | −0.60 | −2.32 | −1.11 | 41 (5) | +735 s | +0.21 | +11.6 | 15 |
| WI (inf) | −1.417 ± 0.199 | −1.03 | −2.13 | −1.08 | 34 (2) | +779 s | +0.19 | +15.6 | 14 |

![exp151's pilot: fitness and seconds awake of the W arms against B50L05 in flats 5, 4 and home](images/exp151-pilot.png)

Where the loss comes from (means of the 48 runs against B50L05; batteries):

- W takes 2.43 less from the plates and spends 0.26 less: as in the smoke, a viewpoint near it comes before the floor
  frontier into a room not yet seen, so it eats from 1.19 fewer plates and dies twice as often.
- WI takes 0.89 more but spends 1.91 more; its blows (41.7 a run against 26.1) cost 0.28 and its touching 0.12.
- In the 34 runs where WI differs, B50L05 had eaten from every plate in 24 (flat 5 9 of 11, flat 4 7 of 11, home 8
  of 12). There WI walks on to the viewpoints, nothing left to find: awake 590 to 2210 s longer, blows up to three
  times as many (home's nominal 2000102: 46 against 15), every one of the 24 lower.
- In the other 10, WI eats from more plates in 7 (in flat 4 in all 4, each then eating from all 7), yet scores lower in
  6 of the 7: in flat 4's nominal 2000105 it ate from 7 plates against 5 and scored 1.85 lower. Only flat 5's nominal
  2000106 gains (3 plates to 5, +0.08).
- Films of both in home's nominal 2000134 and 2000143 (`runs/chk151`, `spider.planner2d film --trace`): WI parts
  from B50L05 at 477 and 419 s, when the floor frontier runs out (both know the 4 plates by then). From there to the
  end WI walks 121 and 84 m to viewpoints against B50L05's 7 and 9 m of floor frontier, its target (a viewpoint or
  the wall it faces) changing 249 and 220 times among 200 and 179 places; it is awake 1464 and 1384 s against 384 and
  535 s, and ends with 1.24 and 0.21 stored against 2.78 and 1.50. It goes for a viewpoint until 7147 and 6734 s: in
  2 hours the viewpoints of the 4-room home do not run out.
- In flat 5's nominal 2000103 and 2000120 (the same films, added at 11:37) WI parts from B50L05 later, at 3544 and
  4609 s. From there it walks 113 and 91 m to viewpoints against B50L05's 26 and 0 m of floor frontier, and is
  awake 2313 and 1630 s against 887 and 488 s, with 31 and 33 blows against 23 and 9. It eats more over the film (52
  and 49 meals against 43 and 41), yet ends with 4.41 and 6.26 stored against 4.88 and 6.74.

Lessons:

- W finds plates the floor frontier misses, but at a price above their worth: in 2 hours a plate found by facing the
  walls brings less than the walking and the blows of the viewpoints round it.
- Nothing tells the robot that it knows every plate, so with MI (exploring fed whatever it knows) the fed robot walks on
  to the viewpoints instead of lying down. The price orders the viewpoints after the floor frontier; it does not say
  when to stop.
- B50L05 ate from every plate within 2 hours in 27 of the 48 runs (9 of 16 in each flat): little was left for W.
- B50L05 too walks on when nothing is left to find, if less: in the four films it walks 21, 27, 81 and 83 m to the
  floor frontier after first going for the last plate it finds (about half its walk to the frontier; in flat 5's
  2000103 one plate stays unknown), with 7, 4, 11 and 12 blows. When to stop exploring matters for the floor frontier
  too, not only for W.

**Decision (10:44).** By the rule none goes on: W stays off the teacher. What comes next follows exp150's Actual,
with the last lesson in mind: the robot explores on when it has nothing left to find.

## 152. A teacher that does not wait for a relight its battery does not last (2026-12-21, done: none passes)

**Question.** exp150's Actual: B50L05's gap to X0U3WF8DKCRM at k1 is larger in the arenas where it dies (+1.70 an
arena over 6 hours) than where it lives (+1.46), and 47 of its 59 deaths (nominal, five flats) come asleep, 18 of
them at 1200 to 1500 s. Its memory films (below) show how: hungry, it lies on a plate it holds dark and waits for a
relight its battery does not last. Two changes (1e3e706):

- H (`--dark-hold S`): the memory holds a plate dark S seconds at its first miss, each miss after e^growth times
  longer than the one before. B50's brain holds 1200, 1620 and 2187 s; H900 900, 1215 and 1640 s. The world keeps an
  emptied plate dark for half its refill, drawn per plate and episode from 1200 to 2400 s: 600 to 1200 s.
- V (`--dark-lasts B`): hungry, while a frontier is left, a plate held dark whose walk and wait (as `--dark-reserve`
  prices them) its battery does not last with B of a battery to spare is hidden from the senses. Hiding every one,
  the teacher explores rather than lie down, and gets up as a charge stops rather than wait there.

Do H, V or both cut B50L05's deaths, and score higher?

**Seen before this plan** (11:30 on 21.12): exp150's runs and analyses; memory films (`runs/chk152`,
`spider.planner2d film --trace`, nominal, k0) of all 47 of B50L05's deaths asleep in exp150, and a 2400-s film of
flat 5's 2000120 (`/tmp/x113/mem152.py`, `end152.py`, `lit152.py`); a smoke of B50L05H900V0 (it runs). None of the
pilot's runs.

- How the 47 die: 31 lie down on a plate already dark and die on it; 11 lie down on a lit plate, empty it and die
  lying on; 5 lie down 0.6 to 3.9 m off a plate after going for the frontier.
- In the 31 the memory's relight at the lie-down (median 1030 s on) is later than the battery lasts lying (median 807
  s, from 0.404) in every one. Its own plate relit in time in 1. Another plate it held dark truly relit in time in 30,
  and its memory held one lit again in time in 21, yet it stayed; unknown plates were lit then in 20 (up to 7).
- In the 11 the plate went dark under it with 0.30 to 0.51 (595 to 1014 s of lying), and the memory held it dark
  1200 s, its first miss there; it relit in time in 1.
- Yet of the 81 lie-downs on a dark plate in the films, 61 had the relight later than the battery lasts, and 30 of
  those lived, 26 as the plate relit in time: B50's first hold, 1200 s, is the world's longest. V with it fires at
  all 61; with 300 s off each relight (about H900) at 10 (7 of the deaths).

**Setup.** The pilot (`/tmp/x113/q151.sh deaths`, a new mode): `spider.deaths` (score's fitness for every arena, and
each death's class) with exp149's cells' arguments over 7200 s at k0, 16 arenas (2000100 to 2000115) at 2 threads,
both worlds, flats 5, 4 and home: 96 runs an arm. Arms: B50L05 (the control, run anew: a cell's results depend on
how many arenas it batches; p151's 8 differ from exp149's 64 in every arena), B50L05H900 and B50L05H600 (pc1, tasks
1090 to 1098), B50L05V0 and B50L05H900V0 (the Mac, 1140 to 1145), queued at 11:28 (`runs/p152`). Each is paired
arena by arena with B50L05: fitness, deaths, and their types as exp150's (A exploring, B asleep, C woke empty, D a
walk too long).

**Expected** (the 96 runs an arm), written at 11:30, before any of the pilot's results:

- B50L05 dies in 15 to 30 of the 96 runs: 75 %; its commonest type is B: 85 %.
- H900 dies in fewer runs than B50L05: 60 % (held lit 300 s sooner, the plates it stayed off are nearer its
  battery's reach); scores higher: 55 %.
- H600 scores below H900: 60 %; dies in fewer runs than B50L05: 45 %.
- V0 has fewer B deaths than B50L05: 85 %; more D deaths: 70 %; dies in more runs: 50 %; scores lower: 60 % (it
  gives up waits that pay).
- V0 differs from B50L05 in at least half of the runs: 70 %. H900V0 differs from H900 in fewer than a quarter: 50 %;
  its mean is within 0.15 of H900's: 65 %.
- Some arm scores above B50L05: 70 %.

**Decision** (set now). An arm goes on to the cells (the ten flats at k0 and k0.5, 64 arenas, over 2 and 6 hours,
paired with exp149's B50L05 cells, joining by exp149's rule) if over the 96 runs it scores above B50L05 and dies in
no more runs; of those, the highest, but H900 rather than H900V0 if they are within 0.1. If none passes, the waits
are left as they are, and the next look is at the 21 deaths where the memory held another plate lit in time.

**Actual (the pilot, 11:54 on 21.12).** Not as expected: no arm passes. H900 and H600 score lower and die more; V0
ties (+0.128 ± 0.180) but dies in more runs; H900V0 scores lower and dies in twice as many. Against the Expected:

- B50L05 dies in 15 to 30 runs (75 %): in 21 ✓; its commonest type is B (85 %): 15 of the 21 ✓.
- H900 dies in fewer runs (60 %): in 24 ✗; scores higher (55 %): −0.603 ± 0.190 ✗.
- H600 scores below H900 (60 %): −2.398 ± 0.268 ✓; dies in fewer runs than B50L05 (45 %): in 73 ✗.
- V0 has fewer B deaths (85 %): 10 ✓; more D deaths (70 %): 13 against 3 ✓; dies in more runs (50 %): 26 ✓; scores
  lower (60 %): ✗, higher by the mean, within the noise.
- V0 differs in at least half of the runs (70 %): in 62 ✓. H900V0 differs from H900 in fewer than a quarter (50 %):
  in 68 ✗; its mean is within 0.15 of H900's (65 %): it is 0.313 ± 0.150 lower ✗.
- Some arm scores above B50L05 (70 %): only V0, by the mean ✓.

| arm (96 runs) | − B50L05, an arena | runs that differ | deaths: A, B, C, D | known by 1200 s: flats 5, 4, home |
|---|---|---|---|---|
| B50L05 (2.779 an arena) | | | 21: 3, 15, 0, 3 | 0.823, 0.851, 0.946 |
| H900 | −0.603 ± 0.190 | 91 | 24: 3, 16, 0, 5 | 0.704, 0.857, 0.940 |
| H600 | −2.398 ± 0.268 | 92 | 73: 3, 59, 0, 11 | 0.625, 0.857, 0.972 |
| V0 | +0.128 ± 0.180 | 62 | 26: 3, 10, 0, 13 | 0.808, 0.878, 0.974 |
| H900V0 | −0.916 ± 0.217 | 91 | 44: 3, 2, 19, 20 | 0.715, 0.879, 0.961 |

The plates known by 1200 s are a share of the flat's, in the runs that lived. Per flat and world, the difference an
arena (* beyond 2 standard errors) and the deaths:

| arm | 5 nominal | 5 robust | 4 nominal | 4 robust | home nominal | home robust |
|---|---|---|---|---|---|---|
| B50L05's deaths | 1 | 9 | 2 | 5 | 2 | 2 |
| H900 | −2.12* (2) | −0.74 (6) | +0.25 (2) | −0.29 (7) | −0.25 (1) | −0.48* (6) |
| H600 | −5.81* (12) | −2.52* (12) | −2.23* (13) | −1.45* (13) | −1.35* (11) | −1.02* (12) |
| V0 | −0.22* (1) | +0.58 (7) | +0.70 (2) | +0.68 (3) | −0.46 (5) | −0.51* (8) |
| H900V0 | −2.37* (3) | −0.64 (9) | −0.81 (8) | −0.81 (11) | −0.24 (3) | −0.64* (10) |

![exp152's pilot: each arm paired with B50L05 per run, deaths by type and by when](images/exp152-pilot.png)

How (`/tmp/x113/an152.py`, `films152h.py`, `fig152f.py`, `flip152.py`, `exc152.py`):

- H900, filmed with B50L05 in flat 5's nominal 2000104 (`runs/chk152i`, a batch of 16 as the pilot's: scores 8.956
  and 6.092, as in the pilot). H900 eats 58 meals against 48 and charges 2628 s against 2512, yet stores 2.13 less.
  It walks 330 m to plates against 213 and 184 m to the frontier against 148, with 58 blows against 24. Of its 85
  trips to a plate held lit, 8 find it still dark (25 m), against 3 of 66 (4 m): wasted trips are a small part.
  Held dark 300 s less, the plates call the fed robot back sooner and more often, for smaller meals (a plate relights
  at half its reserve and fills on), and the walks cost more than the meals bring. It also knows fewer plates by
  1200 s in flat 5 (0.704 against 0.823).
- H600 holds a plate dark only for the world's shortest dark time, so most of its trips back find the plate still
  dark; it dies asleep in 59 runs (not filmed; perhaps the misses lengthen its holds past the battery).
- V0 dies asleep less (10 against 15) and on a walk more (13 against 3). With the plates held dark whose wait it
  could not last hidden, it explores, and nothing brings it back: a metre walked costs 50 s of lying and takes 8 s,
  so walking drains the battery about six times as fast as the wait it could not last shrinks.
- H900V0's 19 C deaths (it woke with under 0.1 of a battery and died awake) are new; not filmed.
- The plan's next look, at the deaths where the memory held another plate lit, taken over all 47 of exp150's deaths
  asleep (`runs/chk152`; the plan's 21 were of the 31 that lay down on a plate already dark). In 37 the memory
  held a plate other than its own lit before the death. It flipped that plate lit a median 633 s after the lie-down
  (quartiles 440 and 742), the battery down from 0.390 to 0.121, the plate a median 5.9 m off as the crow flies. In 36
  of the 37 L05 hid it at every decision: the battery was below 0.05 + 0.025 a metre (WALK, 50 s of lying a metre, of
  2000 s a battery). In the other, flat 5's 2000132, the plate was 14.2 m off and shown for 59 s, while
  `--teach-wait` kept the robot on its own plate, which had just stopped charging it. The plate flipped had truly
  relit a median 349 s before (quartiles 229 and 462; 29 of the 37 traceable).

![exp152: walking by aim in flat 5's 2000104 (B50L05 and H900), and the battery and the way to the plate held lit in
exp150's deaths asleep, with L05's line](images/exp152-films.png)

Lessons:

- The memory holds a plate dark for the world's longest dark time, so it learns of a relight late: in these deaths a
  median 349 s late, by when the battery no longer lasts the walk. L05 then rightly keeps the robot lying, and it
  dies there.
- A shorter hold for every plate (H) learns sooner, but costs more than it saves. The cost falls on the fed robot,
  called back sooner and more often for smaller meals, which also explores less; the gain falls on the hungry one.
- Exploring rather than waiting (V) trades deaths asleep for deaths on a walk: nothing brings it back.

**Decision (11:54).** By the rule none passes: the waits stay as they are, and the teacher stays
X0U3WF8DKCRMIFOD5KG35B50L05. The look at the deaths where the memory held another plate lit is done above.

## 153. A teacher that gives up the frontier after a long walk with no new plate (2026-12-21, done: not joined)

**Question.** exp152 left the waits as they are. The other big spend is exploring: B50L05's fed robot (above 0.5 of
a battery) explores whenever every plate it knows is held dark, and it explores on when nothing is left to find. In
memory films of the 48 nominal arenas of exp152's pilot (`runs/chk153`, `runs/chk153m`, B50L05), it walked for the
frontier a mean 56.6 m after its last new plate in flat 5, 48.0 m in flat 4 and 19.2 m at home. A metre costs 0.025
of a battery (WALK, 50 s of lying, of 2000 s a battery): up to 1.4 batteries a run in flat 5, where B50L05 stores
6.61 an arena. 0367924 adds patience (`--explore-patience M N`, Q): once its memory knows N plates and it has walked
more than M metres for the frontier (its way's aim at the decision before) since its memory last learnt a plate, the
frontier's senses go quiet, as when none is left, until it learns another. The teacher and the pupil sense the same.
Fed, the teacher then lies down where it is; with `--dark-idle` (P, exp149) it goes back to the nearest plate held
dark, to lie there till the relight.

Does patience save more on walks than it loses on plates it never learns, and score higher?

**Seen before this plan** (12:10 on 21.12): exp152's pilot (`runs/p152`) and the 48 films (`/tmp/x113/gaps153.py`);
none of this pilot's runs. In the films, once the memory knew 3 plates, the walk for the frontier from one new plate
to the next had a median 9.1 m in flat 5 (102 walks; 90 % under 20.6 m, the longest 49.7 m), 8.0 m in flat 4 (52;
22.3 m, 73.4 m) and 10.9 m at home (11; the longest 24.7 m). Replayed on these walks, patience gives up on a flat's
plates from the first walk longer than M on (a sketch: the robot may still learn plates on its way to known ones):

| M | flat 5 (150 plates known): never learnt (films), m saved a run | flat 4 (100) | home (59) |
|---|---|---|---|
| 20 m | 36 (10), 71.6 | 10 (6), 46.3 | 1 (1), 3.9 |
| 30 m | 12 (5), 44.5 | 2 (2), 29.8 | 0, 0.5 |
| 40 m | 6 (3), 29.3 | 2 (2), 22.9 | 0, 0 |

In exp152's pilot B50L05 knew by the end, in the runs it lived, 0.98 and 0.97 of flat 5's plates (nominal and
robust), 0.95 and 0.96 of flat 4's and of home's.

**Setup.** As exp152's pilot (`/tmp/x113/q151.sh deaths`: 7200 s at k0, arenas 2000100 to 2000115 batched as 16 at
2 threads, both worlds, flats 5, 4 and home: 96 runs an arm), with N = 3. Arms: B50L05Q20, B50L05Q30 and B50L05Q40
(M from about the walks' 90th percentile to past all but a few), B50L05Q20P and B50L05Q40P (also `--dark-idle`),
queued at 12:09 (pc1's tasks 20 to 25, the Mac's 1178 to 1186; `runs/p153`). The control is exp152's B50L05
(`runs/p152`): with patience off 0367924 changes nothing, checked by running its home cell again (the Mac's 1187).
Each arm is paired arena by arena with the control: fitness, deaths and their types (exp150's), and the plates known
by the end.

**Expected** (the 96 runs an arm), written at 12:10, before any of the pilot's results:

- The home cell run again matches exp152's 32 runs exactly: 95 %.
- Q20 scores below B50L05: 65 % (in flat 5 it gives up on a quarter of the plates it would learn, to save about 1.5
  batteries a run on walks); knows fewer plates by the end in flat 5, in the runs both live: 90 %.
- Q40 scores above B50L05: 55 %; in flat 5's nominal world: 60 %. Q30's mean lies between Q20's and Q40's: 50 %.
- At home Q40 matches B50L05 in at least 24 of the 32 runs: 65 % (its films' walks after the last plate there were
  all under 40 m).
- Each P arm scores above its twin: 55 % (lying on a plate, it charges as soon as the plate relights, up to 600 s
  before its memory holds it lit).
- Q20 dies in more runs than B50L05: 55 %; Q40 in no more: 55 %.
- Some arm passes the rule below: 40 %.

**Decision** (set now). As exp152's: an arm goes on to the cells (the ten flats at k0 and k0.5, 64 arenas, over 2
and 6 hours, paired with exp149's B50L05 cells, joining by exp149's rule) if over the 96 runs it scores above B50L05
and dies in no more runs; of those the highest, but within 0.1 of it the larger M (it gives up on fewer plates in the
flats the pilot leaves out) and the arm without P. If none passes, patience stays off: the walks after the last
plate are the price of the plates the robot would otherwise never learn.

**Actual (the pilot, 12:24 on 21.12).** Not as expected: every arm passes, and patience pays more in lives than in
metres. Of the Expected the first ✓ (the home cell run again on the Mac and on pc2, task 2583, matches exp152's byte
for byte, so pc2's runs pair too); the second ✗ (Q20 scores higher, +0.476 ± 0.175) and its second part ✓ (it knew
0.84 of flat 5's plates by the end, B50L05 0.98); the third ✓ (Q40 +0.347 ± 0.114, and +0.283 ± 0.158 in flat 5's
nominal world) and its last part ✗ (Q30 is the highest, not between); the fourth ✓ (31 of the 32 runs); the fifth ✗
(Q20P −0.038 ± 0.027 against Q20, Q40P +0.019 ± 0.029 against Q40); the sixth ✗ for Q20 (13 deaths to 21) and ✓ for
Q40 (20); the seventh ✓ (all five pass).

| arm − B50L05 | 96 runs | flat 5: nominal, robust | flat 4 | home | deaths (asleep) | plates known: flats 5, 4 |
|---|---|---|---|---|---|---|
| Q20 | +0.476 ± 0.175 | −0.69, +0.53* | +1.29, +1.14* | +0.16, +0.43* | 13 (8) | 0.84, 0.83 |
| Q30 | **+0.530 ± 0.147** | −0.07, +0.60* | +1.30, +1.16* | +0.05, +0.14 | 17 (11) | 0.91, 0.91 |
| Q40 | +0.347 ± 0.114 | +0.28, +0.13 | +1.00, +0.64* | 0.00, +0.03 | 20 (14) | 0.95, 0.92 |
| Q20P | +0.438 ± 0.172 | −0.72, +0.48 | +1.29, +1.06* | +0.20*, +0.33* | 13 (8) | 0.83, 0.83 |
| Q40P | +0.366 ± 0.116 | +0.26, +0.09 | +0.97, +0.76* | +0.11, +0.01 | 19 (13) | 0.95, 0.91 |

(Fitness an arena. B50L05: 2.779 an arena, 21 deaths of the 96 runs, 15 asleep. Each cell of 16 runs paired arena
by arena; * beyond twice its standard error. Plates known by the end: in the runs both the arm and B50L05 lived,
where B50L05 knew 0.98 and 0.95; at home every arm knew as many as B50L05, 0.96. `/tmp/x113/an153.py`.)

![exp153's pilot](images/exp153-pilot.png)

![exp153's sketch](images/exp153-sketch.png)

- Patience mostly saves lives. Deaths asleep, waiting on a dark plate till the battery ends (exp150's B), fall from
  15 to 8 with Q20 and to 11 with Q30. The fed robot that stops walking for nothing reaches its next wait with more
  battery. The replay counted only the metres; the score also counts what those metres leave for the waits.
- It does cost plates. Q20 knew 0.84 of flat 5's plates by the end, against 0.98, and lost 0.69 an arena in flat 5's
  nominal world, where each plate is worth the most. Q30 gives up on fewer (0.91) and loses almost nothing there
  (−0.07), yet keeps most of Q20's gains elsewhere.
- Flat 4 gains about a battery an arena with every arm (+0.64 to +1.30). There B50L05 walked 48 m after its last
  plate (the sketch), and its last plates brought less than those walks cost.
- P adds nothing either way. Lying on the nearest dark plate, rather than where it gave up, neither charges it
  sooner nor costs it the walk.
- Films of two flat-5 arenas (2000110 and 2000112, nominal, `runs/chk153q` against `runs/chk153`) show it at work.
  Q20 walked 98 and 104 m for the frontier, Q40 118 and 124, B50L05 129 and 181, and all four still learnt the 10
  plates, the last by 1477 s in 2000110 and by 1608 s in 2000112. (Films of the same arenas, not the very runs of
  the pilot.)

**Decision (12:24).** Q30 goes on to the cells: it scores highest, and Q20, within 0.1 of it, has the smaller M.
Its 40 cells were queued at 12:21 to `runs/exp153`: on pc2 the 20 over 6 hours and flats 5 to 9 over 2 hours, on
the Mac home, 1 and 2, on pc1 3 and 4. They are paired with exp149's B50L05 cells by `/tmp/x113/an153c.sh`, a copy
of `an149.sh` that knows exp153's cells. As in exp148 and exp149, the rule is read in the nominal world, with the
robust world as a check.

**Expected of the cells**, written at 12:24, before any cell had ended:

- Over 6 hours Q30 scores higher than B50L05 in the nominal world: 75 %; in the robust world: 80 %. Six hours leave
  more time after the last plate, and more waits.
- It loses to B50L05 over neither 6 hours nor 2 hours in either world: 85 %.
- Over 6 hours at k0 it dies in fewer of the 640 arenas than B50L05 (77 nominal, 129 robust) in both worlds: 80 %.
- Over 6 hours it gains less at k0.5 than at k0 in the nominal world: 60 %. Knowing half the plates from the start,
  it finds the rest after longer walks, so patience gives up on more of them.
- Q30 joins by the rule: 70 %. Then the teacher is X0U3WF8DKCRMIFOD5KG35B50L05Q30.

**Actual of the cells (13:11 on 21.12).** Not as expected: over 6 hours Q30 ties B50L05 in both worlds, so by
exp149's rule it does not join, though over 2 hours it wins in both. Of the Expected 2 of 6 ✓: higher over 6 hours in
the nominal world ✗ and in the robust one ✗; it loses in neither world over neither life ✓; it dies in fewer arenas at
k0 over 6 hours in both worlds ✓ (66 against 77 nominal, 123 against 129 robust); it gains less at k0.5 than at k0 ✗
(k0 −0.128 ± 0.103, k0.5 +0.073 ± 0.111); Q30 joins ✗. The last cells ended at 13:09 (pc2's flat 8 and the Mac's
flat 9; `/tmp/x113/an153c.sh MIFOD5KG35B50L05Q30 MIFOD5KG35B50L05`, `/tmp/x113/fig153c.py`).

| Q30 − B50L05 | 6 h nominal | 6 h robust | 2 h nominal | 2 h robust |
|---|---|---|---|---|
| 20 cells | −0.028 ± 0.076 (1, 1) | −0.002 ± 0.069 (8, 1) | **+0.204 ± 0.024** (9, 0) | **+0.172 ± 0.022** (12, 0) |
| flat 5, k0 and k0.5 | −1.370, −1.271* | −1.203, −2.218* | +0.228, +0.535* | −0.034, +0.250 |

(Fitness an arena, paired arena by arena; in brackets the cells won and lost; * beyond twice its standard error.)

![exp153's cells](images/exp153-cells.png)

- Flat 5 decides it. Over 6 hours Q30 loses 1.2 to 2.2 an arena there, in both worlds and at both k, while it gains
  a little in most other cells. In flat 5, 21 to 38 of a cell's 64 arenas end knowing fewer plates than with B50L05
  (2.2 fewer on average, of the 7.4 to 9.5 B50L05 knows), and those arenas lose more than the whole cell (−117 to
  −164 summed, against −77 to −142). Flat 4 splits the same way: its arenas that know fewer plates lose 46 to 68, the
  others gain more.
- It lives longer (+423 ± 75 s nominal and +306 ± 72 s robust over 6 hours), strikes 4.0 fewer blows and dies less
  (at k0.5 40 against 61 nominal and 86 against 104 robust). But it eats 0.64 to 0.73 fewer meals and knows 0.16 to
  0.19 fewer plates, and the lives saved do not make up for them.
- Over 2 hours the plates it gives up hardly matter and the walks it saves do: it loses no cell.

**Lessons.**

1. Patience pays over 2 hours and not over 6. A walk is paid once, a plate pays at each refill for the rest of the
   life: the longer the life, the more the plates patience gives up are worth.
2. The pilot ran over 2 hours and foretold the 2-hour cells, not the 6-hour ones: in flat 5's nominal world it was
   −0.07 in the pilot and is −1.37 over 6 hours at k0. A pilot must run over the life the rule judges, 6 hours.
3. exp151's W was dropped on such a 2-hour pilot. Its walks to the walls not yet faced are paid once, and the plates
   they find pay for the whole life: over 6 hours it may pay.

**Decision (13:11).** Q30 does not join, and the teacher stays X0U3WF8DKCRMIFOD5KG35B50L05; `--explore-patience`
stays in the code, off. From now on a pilot runs over 6 hours. exp151's W gets such a pilot (exp157).

## 154. Where the explorer's pupil dies in the robust world (2026-12-21, done: it stands awake past its plate)

**Question.** exp144's pupil PWF8DKCRSMIFOD5KG35T trails its teacher X0U3WF8DKCRMIFOD5KG35 by 0.35 over 6 hours in
the nominal world but by 1.26 in the robust one (each episode its own sonar, speeds and lag), where at k0 it dies in
150 of the 640 arenas (the mean of its seeds) against its teacher's 84. What kills it there that does not kill its
teacher?

**Why.** exp144's Decision: where the pupil departs from its teacher comes before any new teacher's pupil, which would
likely carry the same weakness.

**Seen before this plan.** exp144's cells (their deaths per flat at k0 over 6 hours, from the tables) and exp147's
traces of the teacher's deaths in flats 1, 3, 4 and 5 (`runs/exp147/X0U3WF8DKCRMIFOD5KG35-<flat>-k0`). In these four
flats, robust, the teacher dies in 6, 8, 11 and 14 arenas of 64 (39: 32 astray, 4 asleep, 1 out of reach, 2 stuck)
and the pupil s1 in 15, 15, 17 and 16 (63); nominal the teacher in 7, 7, 12 and 12 (38), s1 in 5, 1, 6 and 12 (24).
distil_fit's departures (exp144's Actual): the pupil lies down where its teacher would stay up, near its plate, and
sometimes lies on after a charge stops.

**Setup.** `/tmp/x113/q154d.sh pc2 "" 1 3 4 5`: `spider.deaths runs/exp154/PWF8DKCRSMIFOD5KG35T-s1-<flat>-k0
runs/exp144-PWF8DKCRSMIFOD5KG35T-s1/champion.npz` with the arguments of exp144's cells (`--seconds 21600
--know-chargers 0`), both worlds, 64 arenas each. s1 is the seed with the best score. Its deaths' kinds are set
against its teacher's in the same arenas (exp147), the arenas where the pupil dies and its teacher lives first.

**Expected** (robust, the four flats, unless said):

- Each run equals s1's cell arena by arena, fitness and life, in both worlds: 90 %.
- The commonest kind of the pupil's deaths is astray: 55 %; asleep: 35 %; stuck or out of reach: 10 %.
- The kind that adds most deaths over its teacher's (the pupil's count minus the teacher's) is astray: 45 %; asleep:
  40 %; stuck: 10 %; out of reach: 5 %.
- In more than 80 % of the arenas where the pupil dies and its teacher lives, a lit plate was within the pupil's reach
  at its last wake (it did not die out of reach): 75 %.
- The pupil's astray deaths walked further after their last wake than its teacher's (the medians): 55 %.

**Decision** (set now). The kind that adds most deaths over the teacher's is the next fault to cut in the pupil:
asleep, its lying down and getting up (where distil_fit already shows it departs); astray, films of three of its
robust deaths beside its teacher's lives in the same arenas, to see what of the robust world takes it off its way;
stuck, its blows at walls in the robust world. If no kind adds more than half the excess, films of the arenas where
the pupil dies and its teacher lives come next.

**Actual (13:46 on 21.12).** Not as expected: the pupil's commonest death in the robust world is stuck (32 of its 63),
the kind I gave 10 %, and stuck adds all of its excess over its teacher's (+30 of +24; astray −6). These are no blows.
In five films of such deaths it has gone on past the centre of its lit plate towards the tag's wall, and stands there
pressed to the wall, 0.11 to 0.14 m past the centre with the plate behind it, awake, its commands near nothing, till
its battery runs out. It stands within the plate's pad (0.15 m), where lying down would charge it. Its teacher's rule
in the same states backs off onto the plate (forward −0.6). Of the Expected 3 of 5 ✓: each run equals s1's cell arena
by arena, fitness and life, in both worlds ✓ (all four flats); the commonest kind astray (55 %) ✗: stuck, given 10 %;
the kind adding most deaths astray (45 %) ✗: stuck, given 10 %; a lit plate within reach in more than 80 % of the
arenas where the pupil dies and its teacher lives ✓ (all 41); the pupil's astray deaths walked further than its
teacher's ✓, by little (medians 9.8 against 9.0 m). The runs ended at 13:24 (`/tmp/x113/an154.py`, the figure
`/tmp/x113/fig154.py`, the films `/tmp/x113/q154f.sh` and `/tmp/x113/an154f.py`).

| deaths of 4 flats × 64 arenas, k0, 6 h | all | asleep | out of reach | stuck | astray |
|---|---|---|---|---|---|
| robust, pupil s1 | 63 | 4 | 1 | **32** | 26 |
| robust, teacher | 39 | 4 | 1 | 2 | 32 |
| nominal, pupil s1 | 24 | 5 | 2 | 2 | 15 |
| nominal, teacher | 38 | 5 | 3 | 0 | 30 |

![exp154](images/exp154.png)

- In 41 robust arenas the pupil dies and its teacher lives (30 stuck, 7 astray, 4 asleep), in 17 the teacher dies and
  the pupil lives, in 22 both die. Nominal it is the other way round: 13 and 27.
- 30 of the 32 robust stuck deaths and both nominal ones end 0.12 to 0.15 m from the centre of the lit plate their
  memory held nearest (29 within the pad, one 0.0001 m beyond it); of the other two, one ends 0.06 m from it and one
  3.6 m. In their last 300 s the 30 touched walls a median 100 % of the time (at least 39 %), and since their last wake
  the camera saw a tag a median 83 % of it. They lived long first: a median 5284 s and 13 meals; 13 died in the first
  hour.
- The 15 arena seeds whose robust world the pupil dies stuck in (in some flat) draw a weaker sideways walk (a gain of
  0.77 on average against 0.99 for the other 49; correlation with the stuck deaths −0.35) and a longer lag (0.77
  against 0.63 s; +0.27); the other draws within ±0.14.
- The film of flat 3's robust arena 2000150 (sideways gain 0.55, lag 0.94 s; it reproduces the run's death at 478 s):
  the pupil comes from the north at full speed. Deciding 0.31 m from the plate's centre it still commands forward 0.98
  and side −0.88, at 0.18 m forward 0.05 and side −0.87, and from 0.14 m (11 s) on next to nothing (a mean |forward|
  of 0.022 and |side| of 0.11 over 467 decisions). It has gone on past the centre; it drifts into the tag's wall,
  touches it from 18 s and stands there, 0.147 m from the centre with the plate 165° behind it, until it dies. Its
  teacher in the same arena comes from the west, deciding at 0.13 m slides on (forward 0.54, side 0.42), lies down
  0.035 m from the centre at 36 s, charges from 38 s and lives the 900 s with 4 dockings. In the pupil's states its
  teacher's rule commands forward −0.59 and side −0.46 on average: back off onto the plate.
- Films of the five earliest robust stuck deaths besides it: four (flat 5's arenas 2000153, 2000113 and 2000114, flat
  1's 2000150) are the same stand: touching all the time, 0.11 to 0.14 m past the centre along the plate's normal, the
  plate 162° to 168° behind, a mean |forward| of 0.011 to 0.021 where its teacher's rule gives −0.58 to −0.60; the
  teacher lives each arena's 900 s with 3 or 4 dockings. The fifth, flat 3's 2000145, is another death: it died
  walking onto a plate with its battery empty, stuck by the rule only for touching walls 34 % of its last 300 s.
- Tool: `film --trace` writes the brain's command at each decision (turn, forward, side; de34370), which showed this.

**Lessons.**

1. Stuck is not blows here: the pupil stands awake pressed to the wall past its plate, its commands near nothing, a
   state its teacher's rule never stays in. `spider.deaths` flags it without a film: stuck, with `goal_straight`
   below the pad.
2. The pupil has not learnt to back onto a plate behind it. Why is open: how often distil's data hold such states and
   what the teacher commands in them, or whether the network cannot tell them from the states just before lying down
   (where the teacher commands no motion).
3. Which draws lead there is known in part: arena seeds with a weaker sideways walk and a longer lag die stuck more
   often (correlations −0.35 and +0.27). Whether they carry the pupil past its plate more often than its teacher is
   not measured.

**Decision (13:46).** The fault to cut is the pupil standing past its plate. exp156's pupil (`--robust 1`, twice the
robust episodes, so more of these states taught) is its first test: added to that plan before its results,
`spider.deaths` of its s1 in flats 1, 3, 4 and 5 and films of the five arenas filmed here. If it stands there too,
distil's data near the plates come next: how many of their decisions have the plate behind within 0.4 m and what the
pupil commands there against its teacher.

## 155. Patience for the walls the camera has not faced (2026-12-21, done: neither passes; W stays off)

**Question.** exp151's teacher that faces the walls its camera has not (W, issue 53) lost because nothing told it
when to stop: once it knew every plate it walked on to the viewpoints. Patience (exp153's Q30) is such a stop: after
30 m walked for the frontier with no new plate it lies down. With patience, do the viewpoints pay?

**Seen before this plan** (12:54 on 21.12): exp151's pilot and films, and exp153's pilot (Q30 scored +0.530 ± 0.147
an arena above B50L05 over the same 96 runs as here; 17 deaths against 21). In exp151 WI (viewpoints only once no
floor frontier can be reached) lost 1.42 an arena and W10 (a viewpoint 10 m dearer) 1.34; WI differed from B50L05 in
34 of 48 runs (12 of 16 at home), mostly by walking on to viewpoints when nothing was left to find (in its films 84
to 121 m). In exp153's films B50L05 walked for the frontier a mean 56.6 m after its last new plate in flat 5, 48.0
m in flat 4 and 19.2 m at home: there the floor frontier runs out before 30 m and WI's viewpoints would begin. None of
this pilot's runs.

**Setup.** As exp153's pilot (`/tmp/x113/q151.sh deaths`, 7200 s at k0, arenas 2000100 to 2000115 batched as 16 at 2
threads, both worlds, flats 5, 4 and home: 96 runs an arm), on pc1 to `runs/p155`. Arms: B50L05WIQ30 and
B50L05W10Q30. Each is paired arena by arena with exp153's B50L05Q30 runs (`runs/p153`): fitness, deaths and their
kinds, the plates known by the end, blows.

**Expected** (the 96 runs an arm), written at 12:54:

- WIQ30 equals Q30 in at least half of the 64 runs in flats 5 and 4 (patience stops it before the floor frontier runs
  out): 65 %; differs from it in at least half of the 32 home runs: 70 %.
- WIQ30's mean within 0.1 of Q30's: 65 %.
- W10Q30 scores below Q30: 75 % (it spends its patience on viewpoints near it, before the rooms not yet seen).
- At home, in the runs both live, WIQ30 knows more plates by the end than Q30: 40 %.
- Some arm passes the rule below: 25 %.

**Decision** (set now). If Q30 joins (exp153's cells), an arm goes on to the cells (the ten flats at k0 and k0.5,
64 arenas, over 2 and 6 hours, paired with exp153's Q30 cells, joining by exp149's rule) if over the 96 runs it
scores above Q30 and dies in no more runs; of the two the higher. If Q30 does not join, or neither passes, W stays
off: plates on walls not yet faced are not worth the walks that find them.

**Actual (the pilot, 13:11 on 21.12).** As feared: neither arm passes, and Q30, which both build on, did not join
(exp153's cells), so W with patience stays off. Of the Expected 3 of 6 ✓: WIQ30 equals Q30 in 59 of the 64 runs in
flats 5 and 4 ✓ and differs from it in 24 of the 32 home runs ✓; its mean within 0.1 of Q30's ✗ (−0.116 ± 0.037);
W10Q30 below Q30 ✓ (−0.128 ± 0.084, by the mean only); at home WIQ30 knows more plates ✗ (0.963 both, in the 27 runs
both lived); some arm passes ✗. The runs ended on pc1 by 13:09 (`/tmp/x113/an155.py`).

| arm − Q30 | 96 runs | flat 5: nominal, robust | flat 4 | home | deaths | plates known: flats 5, 4, home |
|---|---|---|---|---|---|---|
| WIQ30 | −0.116 ± 0.037 | 0.000, −0.006 | +0.023, −0.126 | −0.402*, −0.188 | 19 | 0.896, 0.899, 0.963 |
| W10Q30 | −0.128 ± 0.084 | −0.004, −0.007 | −0.083, −0.302 | −0.305, −0.064 | 16 | 0.896, 0.889, 0.990 |

(Fitness an arena, paired run by run with Q30: 3.309 an arena, 17 deaths. Plates known by the end in the runs both
the arm and Q30 lived; Q30 knew 0.896, 0.894 and 0.948, at home 0.963 and 0.962 in the runs paired with each arm.)

![exp155's pilot](images/exp155-pilot.png)

- As planned, patience stops WIQ30 before the floor frontier runs out in flats 5 and 4, so there it is Q30. At home,
  where the floor frontier runs out first, its viewpoints change 24 of the 32 runs and cost 0.40 an arena nominal
  (0.19 robust), with no plate gained.
- W10Q30 goes to viewpoints while the floor frontier lasts and changes 74 of the 96 runs. At home it then knows more
  plates (0.990 against 0.962) yet scores less (−0.31 nominal): its viewpoints use up the 30 m of patience.

**Lessons.**

1. With patience the viewpoints only cost: W spends again what patience saves, and at home, the one flat where W
   acts, the plates it finds pay less than its walks over 2 hours.
2. This pilot too ran over 2 hours, where a plate found pays least (exp153's cells, lesson 1).

**Decision (13:11).** W with patience stays off: neither arm passes, and Q30 did not join. Whether W pays over 6
hours, without patience, is exp157's question.

## 156. A pupil distilled in the robust world alone (2026-12-21, done: wins robust, ties nominal; --robust 1 next)

**Question.** exp144's pupil of the explorer, PWF8DKCRSMIFOD5KG35T, trails its teacher X0U3WF8DKCRMIFOD5KG35 over 6
hours by 0.353 in the nominal world but by 1.261 in the robust one, where at k0 it dies in 150 of the 640 arenas (the
mean of its 3 seeds) against its teacher's 84. Yet distil already gives the pupil half its episodes in the robust world
(`--robust 0.5`, its default), and by exp144's rule this fault comes before any new teacher's pupil. Does a pupil
distilled in the robust world alone (`--robust 1`) close the gap there, and what does that cost it in the nominal one?

**Seen before this plan** (13:04 on 21.12): exp144's cells and distil_fit (told there), and their columns at k0 over 6
hours: in the robust world the three pupils touch walls 1014, 1104 and 918 s an episode against their teacher's 663,
of it awake only 392, 332 and 344 against 299 (nominal 675, 751 and 542 against 592). None of exp154's runs, none of
this experiment's.

**Setup.** `EXP=exp156 ROBUST=1 /tmp/x113/q156.sh pc2 "" MIFOD5KG35`: PWF8DKCRSMIFOD5KG35R1 s1–s3 (R1 for
`--robust 1`), distilled on pc2 as exp144's pupils in all but `--robust 1` (the same teacher's flags, `--init`, 21600 s
and seeds), grafted as they were (PWF8DKCRSMIFOD5KG35R1T), then each gets its distil_fit `--events` once in each world
(`--robust 0` and `--robust 1`, new in 9185edc; 32 episodes each) and its 20 cells over 21600 s and over 7200 s:
`runs/exp156/exp156-PWF8DKCRSMIFOD5KG35R1T-s<seed>-<flat>-k<0|05>-s<21600|7200>.{tsv,txt}`. Paired per arena
(`spider.paired --cells`) against exp144's pupils (the mean of the 3 seeds, and seed by seed), its teacher's cells
(exp142's) and PWF8DKCRSMT's (exp144's). exp144's three pupils get the same distil_fit in each world
(`runs/distil_fit-exp144-PWF8DKCRSMIFOD5KG35T-s<seed>-r<0|1>.txt`), so that their departures are told by world. The
cells should end by about 20:30.

**Expected** (the mean of the 3 seeds over the 20 cells unless said; "beats" and "loses" by more than twice the
standard error), written at 13:04:

- Over 6 hours in the robust world it beats exp144's pupil: 55 %.
- Over 6 hours in the robust world it trails its teacher by less than 0.63 (half of exp144's gap): 25 %.
- Over 6 hours in the nominal world it loses to exp144's pupil: 30 %.
- At k0 over 6 hours it dies in fewer than 120 of the 640 robust arenas (exp144's pupils 150): 45 %.
- Over 2 hours in the robust world it beats exp144's pupil: 50 %.
- It is the candidate by exp144's rule (over 6 hours it beats PWF8DKCRSMT nominal and does not lose to it robust): 40 %.
- distil_fit, exp144's pupils (the mean of the seeds): they lie down where their teacher stays up more often an episode
  in the robust world than in the nominal one: 70 %.
- distil_fit, robust world: the new pupil lies down where its teacher stays up less often than exp144's pupils: 55 %.

**Decision** (set now). If it beats exp144's pupil over 6 hours in the robust world and loses to it in neither world
over 6 hours, `--robust 1` becomes distil's for the next pupils (the newest teacher's next); if it also passes exp144's
rule against PWF8DKCRSMT, it is the candidate for 6 hours. If it wins in the robust world but loses in the nominal
one, a middle share (0.75) comes next. If it does not win in the robust world, the share of robust episodes is not what
the pupil lacks: exp154's kinds of death and the departures by world name the next fault to cut.

**distil_fit of exp144's pupils by world** (in at 13:27; Expected item 7 ✓). In the robust world all three lie down
where their teacher stays up more often an episode than in the nominal one: s1 11.6 against 9.8, s2 25.6 against 10.4,
s3 15.8 against 8.6 (the mean 17.6 against 9.6), nearly all within 0.4 m of their plate. Driving, they die in 9, 9 and
8 of the 32 robust episodes against 3, 2 and 4 nominal (their teacher in 6 and 1), and their awake commands are within
0.1 of their teacher's in 72, 70 and 72 % of the decisions robust against 74, 73 and 73 % nominal.

**Added at 13:48, before any of its results** (exp154's Decision: in the robust world exp144's pupil s1 dies most often
stuck, 32 of its 63 deaths in flats 1, 3, 4 and 5, 30 of them within the pad of its plate, standing awake past the
plate's centre pressed to the wall). `/tmp/x113/q156d.sh pc2 probe 2611 1 3 4 5`: `spider.deaths` of this pupil's s1
as exp154 ran exp144's (to `runs/exp156d`), and `GROUP=probe /tmp/x113/q156f.sh pc2 2611 FLAT ARENA`: its films of
exp154's five stand arenas (flat 3's 2000150, flat 5's 2000153, 2000113 and 2000114, flat 1's 2000150; to
`runs/film156`), both queued on pc2 after its graft. Expected:

- Its robust stuck deaths in the four flats are fewer than 16 (half of exp144's s1's 32): 40 %.
- It stands past its plate, as in exp154's films, in at most one of the five arenas filmed: 40 %.

Changed at 16:13, before any of its results: each seed's distil_fit runs again with `--dock` too (a0317ce: its fit by
the plate and its stands there, as exp159's; `runs/fit156-PWF8DKCRSMIFOD5KG35R1T-s<seed>-r<1|0>.txt`), so that its
stands weigh against exp144's 3 seeds' (exp159's stands baseline). s1's fits without it had started and are kept (the
other lines repeat), s2's and s3's are replaced; their grafts and fits run at pueue priority 1, ahead of s1's cells.
No new Expected.

**s1's films** (ended by 16:21; the second item added at 13:48 ✓): this pupil lives out the 900 s filmed in four of
exp154's five stand arenas, where exp144's s1 died: it docks 3 times in flat 5's 2000153, 7 in its 2000113, 5 in its
2000114 and once in flat 1's 2000150. It dies only in flat 3's 2000150, at 549 s (exp144's s1 at 478 s, after standing
431 s 0.14 m past its plate): having charged from 19 to 72 s, it stands awake from 197 to 517 s with the plate behind
it (bearing 140 to 173°, median 165°), drifting from 0.31 to 0.69 m off its centre, touching walls 57 % of that time,
its commands near nothing (the mean size of its turn 0.022, forward 0.004, side 0.014), while its battery falls from
0.61 to 0.08; then it turns for the plate, stops 0.21 m from its centre with the plate behind it, pressed to a wall,
and dies empty there 14 s later. So it too dies standing past its plate (corrected at 16:45: this said "not past its
plate"), but its battery goes in a stall with the plate behind it farther out than the ring by the plate where
exp144's pupils stand.

![exp156 s1's films: the battery in exp154's five stand arenas, and flat 3's 2000150 in detail](images/exp156-films.png)

**s1's fits without `--dock`** (ended at 16:19 and 16:23): driving 32 episodes in each world, this pupil dies 8 times
in the robust one, 3 of them asleep (exp144's s1 9, none asleep), and 3 times in the nominal one (3). It lies down
where its teacher stays up 18.0 times an episode robust (exp144's s1 11.6, its 3 seeds 17.6) and 8.6 nominal (9.8),
and its awake commands are within 0.1 of its teacher's in 70 % of the decisions in both worlds (exp144's s1 72 and
74 %). So the last Expected item leans ✗ (it is the 3 seeds' mean: s2's and s3's come with their `--dock` fits).

**s1's deaths** (the last flat ended at 16:59; `spider.deaths_compare`, figure): the first item added at 13:48 ✓, so
both added items ✓. In the robust world this pupil dies 58 times in the 4 flats' 256 arenas (exp144's s1 63, their
teacher 39): stuck 12 times against exp144's s1's 32, but astray 36 times against 26 (asleep 6, out of reach 4). In
the nominal world, which it never met while distilled, it dies 36 times against exp144's s1's 24 (their teacher 38),
9 of them stuck (exp144's s1 2, the teacher none). In flats 1, 3 and 4, exp159's pupil (both worlds, the lying motion
untaught) dies 24 times robust, none stuck, where this one dies 37 times, 7 stuck. So `--robust 1` cuts the robust
stuck deaths by more than half, but the deaths it saves there go astray, and it gets stuck in the nominal world
instead: exp159's flag mends the stand better, in both worlds.

![exp156 s1's deaths by kind in flats 1, 3, 4 and 5 against exp144's s1's and their teacher's](images/exp156-deaths.png)

**The 3 seeds' fits with `--dock`** (ended by 17:14 on pc2; figure): driving the 32 robust episodes, the three pupils
stand awake near their plate 39, 33 and 8 s an episode (past it 22, 27 and 2 s) against exp144's pupils' 97, 168 and
66 s, and 2 of their 24 deaths end such a stand (both s2's, past the plate) against exp144's 12 of 26; yet they die as
often (8, 8 and 8 against 9, 9 and 8; their teacher 6). In the nominal world they stand there 21, 10 and 37 s
(exp144's 31, 53 and 43 s) and die 3, 2 and 6 times (exp144's 3, 2 and 4; their teacher once), 3 of the 11 deaths
ending a stand. They lie down where their teacher stays up 18.0, 14.8 and 5.4 times an episode in the robust world
(the mean 12.7 against exp144's 17.6), so the last Expected item ✓, and their awake commands are within 0.1 of their
teacher's in 70, 71 and 77 % of the decisions there (exp144's 72, 70 and 72 %). So `--robust 1` cuts the stands by
the plate to a quarter but not the deaths of the episodes driven: as in s1's deaths, those it saves from a stand die
otherwise. exp159's s1 (both worlds, the lying motion untaught) stands 8 s an episode there and dies 5 times. The
first six items wait for the 6-hour cells (pc2).

![exp156's 3 seeds' stands near the plate and deaths in their fits by the plate, against exp144's and exp159's s1](images/exp156-stands.png)

**Actual** (the cells ended at 05:04 on 22.12, pc2; `spider.paired --cells`, the mean of the 3 seeds; figure). 8 of the
10 items as expected: 6 of the first 8 and both added at 13:48. Over 6 hours in the robust world it beats exp144's
pupil by +0.576 ± 0.084 an arena (5 cells won, none lost) ✓, and over 2 hours by +0.170 ± 0.025 (5 won, none lost) ✓.
It still trails its teacher there by 0.685 ± 0.097 (exp144's pupil by 1.261): the gap nearly halves but is not under
0.63 ✗. In the nominal world, never met while distilled, it does not lose to exp144's pupil: +0.143 ± 0.074 over 6
hours (one cell lost, flat 1 at k0.5) and +0.051 ± 0.023 over 2 ✗ (the item said it would lose); it trails its
teacher there by 0.210 ± 0.103 (exp144's pupil by 0.353). At k0 over 6 hours it dies in 106 of the 640 robust arenas
(its seeds 123, 100 and 96) against exp144's pupils' 150, its teacher's 84 and PWF8DKCRSMT's 81 ✓, and in 59 of the
nominal (66, 48 and 62) against 65, 57 and 36. Against PWF8DKCRSMT over 6 hours it wins in both worlds, +0.816 ±
0.090 nominal and +0.350 ± 0.096 robust (it eats 6.2 meals an episode more nominal, though it lives 430 s less), so
it is the candidate by exp144's rule ✓; over 2 hours it loses to PWF8DKCRSMT by 0.340 ± 0.030 nominal and 0.346 ±
0.030 robust. Seed by seed (R1's sN against exp144's sN over 6 hours) it gains +0.224 ± 0.141, +0.251 ± 0.134 and
+1.253 ± 0.158 robust, and −0.277 ± 0.132, +0.385 ± 0.130 and +0.321 ± 0.136 nominal. The cells ran in the same world
as exp142's and exp144's (`--charger-area 12 --touch-awake --camera-measured`; the still robot's score, −0.796 ±
0.015, is the same in all three logs). (`/tmp/x113/an156.sh`, `fig156.py`.)

![exp156: R1 against exp144's pupil and their teacher per cell, over 6 and 2 hours in both worlds, and the deaths at k0](images/exp156-cells.png)

**Lessons.**

- Distilled in the robust world alone, the pupil closes nearly half its robust gap to the teacher (1.261 to 0.685)
  and dies there 106 times instead of 150, at no cost in the nominal world on the mean of the seeds.
- The seeds differ more than the two shares do: s1 loses nominal by 0.28 while s3 wins robust by 1.25. One seed of a
  pupil says little about a change this size; exp177's single seed must be read so.
- What is left of the robust gap is not the share of episodes: the stands by the plate fell to a quarter (the fits),
  but the deaths saved there die otherwise (s1's deaths: astray).
- As in exp144, the explorer's pupils pay over 6 hours, not over 2: over 2 hours PWF8DKCRSMT still wins.

**Decision** (by the plan's). R1 beats exp144's pupil over 6 hours in the robust world and loses to it in neither
world, so `--robust 1` becomes distil's for the next pupils: `pc/pupil.sh` distils with it by default (`ROBUST`,
36c4e1c; the pupil's name then ends in R1), while distil's own default stays 0.5 so that the old commands repeat. It
also passes exp144's rule against PWF8DKCRSMT, so PWF8DKCRSMIFOD5KG35R1T is the candidate for a life of 6 hours;
PWF8DKCRSMT stays the candidate for 2 hours, where R1 loses; which life is the standard is the user's (exp142's
question, in the report). exp177's pupil of U4P (distilling since 04:15 at 0.5) keeps 0.5, and so do the seeds its rule
may add, so that they compare; the share with exp159's lying motion untaught (U) is exp179's question.

## 157. The walls the camera has not faced, over 6 hours (2026-12-21, done: neither passes; W stays off)

**Question.** exp151's teacher that faces the walls its camera has not (W, issue 53) lost over 2 hours: a plate found
by facing the walls brought less than the walks to its viewpoints. exp153's cells showed that a plate found pays more
over 6 hours than over 2 (patience paid over 2 hours and not over 6). Over 6 hours, without patience, do WI (a
viewpoint only once no floor frontier can be reached) or W10 (a viewpoint 10 m dearer than its way) score above
B50L05?

**Seen before this plan** (13:17 on 21.12): exp151's, exp153's and exp155's pilots, and exp149's B50L05 cells over 6
hours at k0 (their tables). None of this pilot's runs.

- Over 6 hours B50L05 never ate from 8.8 % of the plates in the nominal world (299 of 3392, the ten flats' 64 arenas)
  and 12.3 % in the robust one (418), most of them in the runs where it died. In the runs that lived it missed 0.32 a
  run in flat 5 nominal and 0.87 robust, 0.13 and 0.24 in flat 4, 0.05 and 0.08 at home.
- So W can gain at most about one plate a run in flat 5 and less elsewhere, besides finding plates sooner (exp151's
  W10 and WI ate from 0.2 more plates over 2 hours) and perhaps dying less for knowing more of them.
- Its cost: at home the floor frontier runs out within minutes, and in exp151's films WI then walked 84 to 121 m to
  viewpoints in the 2 hours, with viewpoints still left at the end.

**Setup.** `LEN=21600 EP=16 TH=2 OUT=p157 FLATS=... KS=0 /tmp/x113/q151.sh deaths HOST "" ARM...`: `spider.deaths`
with exp149's cells' arguments over 21600 s at k0, arenas 2000100 to 2000115 batched as 16 at 2 threads, both worlds,
flats 5, 4 and home: 96 runs an arm. Arms: B50L05 (the control, run anew over 6 hours), B50L05WI and B50L05W10, to
`runs/p157`; flat 5 on pc1, flats 4 and home on the Mac, so that each flat's three arms share a machine. Each arm is
paired with B50L05 run by run (`/tmp/x113/an157.py`): fitness, deaths and their kinds (as exp150's), the plates known
by the end, and the seconds a plate was lit while its floor was looked at and it was not yet known (`missed`).

**Expected** (the 96 runs an arm), written at 13:17, before any of the pilot's runs:

- WI scores below B50L05 at home: 85 %; over the 96 runs: 70 %. W10 scores below B50L05 over the 96 runs: 75 %.
- In flat 5 some W arm scores above B50L05: 40 %.
- WI's loss an arena at home is more than twice exp151's over 2 hours (1.08): 50 %.
- WI dies in more runs than B50L05: 50 %.
- In flat 5, in the runs both live, WI knows more plates by the end than B50L05: 65 %.
- Some arm passes the rule below: 15 %.

**Decision** (set now). An arm goes on to the cells (the ten flats at k0 and k0.5, 64 arenas, over 2 and 6 hours,
paired with exp149's B50L05 cells, joining by exp149's rule) if over the 96 runs it scores above B50L05 and dies in no
more runs; of the two the higher. If neither passes, W stays off: over 6 hours too the plates on walls not yet faced
are worth less than the walks that find them, and the plates B50L05 never eats are mostly a matter of its deaths.

**Actual (the pilot, 13:52 on 21.12).** As expected: over 6 hours both W arms score far below B50L05, so neither
passes and W stays off. Of the Expected 6 of 8 ✓: WI below B50L05 at home ✓ (−4.82 ± 0.57 an arena) and over the 96
runs ✓ (−5.82 ± 0.44); W10 below it over the 96 runs ✓ (−5.41 ± 0.52); in flat 5 some W arm above it ✗ (WI −5.99 ±
0.87, W10 −5.27 ± 1.18); WI's loss at home more than 2.16 ✓ (4.82); WI dies in more runs ✓ (37 against 21); in flat 5
WI knows more plates by the end ✓ (0.995 against 0.980, in the 20 runs both lived); some arm passes ✗. The runs ended
on pc1 and the Mac by 13:42 (`/tmp/x113/an157.py`).

| arm − B50L05 | 96 runs | flat 5: nominal, robust | flat 4 | home | deaths | plates known: flats 5, 4, home |
|---|---|---|---|---|---|---|
| WI | −5.82 ± 0.44 | −8.58*, −3.41* | −7.39*, −5.90* | −4.79*, −4.86* | 37 | 0.995, 1.000, 0.985 |
| W10 | −5.41 ± 0.52 | −8.27*, −2.26 | −6.62*, −6.43* | −4.02*, −4.86* | 33 | 1.000, 1.000, 1.000 |

(Fitness an arena, paired run by run with B50L05: 11.65 an arena, 21 deaths; * beyond 2 standard errors. Plates
known by the end in the runs both the arm and B50L05 lived; B50L05 knew 0.980, 0.955 and 0.956 in those paired with
WI, 0.975, 0.955 and 0.974 in those paired with W10.)

![exp157's pilot](images/exp157-pilot.png)

- W finds the plates sooner: in the runs both lived, the seconds a plate was lit while its floor was looked at and it
  was not yet known fall to 3157, 1975 and 1969 a run in flats 5, 4 and home with WI (B50L05 in the same runs 4186,
  6186 and 4001) and to 1868, 1541 and 320 with W10 (4842, 5953 and 2473).
- Yet it gains less, most of all in the runs it lives: where both lived, WI gains 9.49 an arena against B50L05's
  16.66 (−7.17 ± 0.43, 59 runs) and W10 9.83 against 16.36 (−6.54 ± 0.43, 61 runs), 4.4 and 4.2 of the loss over the
  96 runs. The runs only the arm died in (WI 16, W10 14) cost 8.5 and 9.6 each, 1.4 of the loss. The 21 runs B50L05
  died in WI died in too, with the same fitness: those deaths came before its first viewpoint.
- Its extra deaths are asleep (WI 25, W10 20 against 15) and on a walk with three or more plates known (9 and 10
  against 3), most of them at home, where the floor frontier runs out first: WI dies in 15 of the 32 home runs, B50L05
  in 4.
- WI's loss at home grows faster than the time: 1.08 an arena over 2 hours (exp151), 4.82 over 6.

**Lessons.**

1. Over 6 hours W pays less than over 2, not more: its cost grows faster than the time, though by the end it knows
   nearly every plate. What it does once the plates are known is not measured (exp151's films: WI walked 84 to 121 m
   to viewpoints in 2 hours, with viewpoints still left at the end).
2. Knowing the plates sooner is not what B50L05 lacks: it knows 0.954 to 0.977 of them by the end in the runs it
   lives, and the plates it never eats are mostly in the runs it dies in (this plan's "Seen before").

**Decision (13:52).** As set: W stays off (`--frontier-face` stays in the code, off), and its cells do not run. Over
6 hours too the plates on walls not yet faced are worth less than the walks that find them. The teacher stays
X0U3WF8DKCRMIFOD5KG35B50L05.

## 158. Where the pupil stands: its fit by the plate (2026-12-21, done: past its plate, where its teacher backs off)

**Question.** In exp154 the explorer's pupil (exp144's s1) died most often in the robust world standing awake 0.11 to
0.14 m past the centre of its plate, the plate behind it, pressed to the tag's wall, its commands near nothing, where
its teacher's rule backs onto the plate (forward −0.6). Its Lesson 2 left open why. The teacher's motion by a plate
jumps: within ON_PLATE (0.1 m) facing the tag it lies down with no motion, and just outside it slides on (0.1 m ahead:
forward 0.43). Yet the robot does not move while it lies down whatever its commands (fast_reflex zeroes them), so the
nothing taught there only borders the sliding on. How does the pupil follow its teacher by the plate, by the plate's
distance and side, and are the states past the plate rare in its data, or there and not learnt?

**Seen before this plan** (14:04 on 21.12): exp154's deaths and films and exp156's distil_fit by world (told there),
and the tool's check (s1 driving 4 robust episodes of 600 s, too few to tell): with the plate behind within 0.10 to
0.15 m, 0.17 % of its decisions, its step towards the plate's centre 0.068 m a decision against its teacher's 0.091;
ahead there, 1.1 %, 0.030 against 0.120; within 0.1 m ahead its teacher lies down in 86 % of the decisions, it in 59 %.

**Setup.** `spider.distil_fit --dock` (new in 759ad4e) splits the awake decisions with a lit plate within NEAR_DOCK
(0.4 m) by the plate's distance (0 to 0.10 m, ON_PLATE; to 0.15, the pad; to 0.25; to 0.40) and by whether its
centre is ahead or behind, and gives for each: its share of all decisions, the share facing the tag (within FACE_OK,
as the teacher needs to lie down), the share with every command within 0.1 of the teacher's, how far the teacher's and
the pupil's commands take the robot towards the plate's centre in a decision (its step), how often each lies down,
and the share where the pupil moves under 0.02 m while its teacher moves over 0.05 m (it stands). exp144's three
pupils PWF8DKCRSMIFOD5KG35T s1 to s3, 32 episodes of 21600 s in worlds/train, each driving and its teacher driving, in
the robust world (`--robust 1`) and the nominal one (`--robust 0`), with `--events` and the seed of exp156's item 7
(so its other lines should repeat those runs'): on the Mac, `runs/fit158-PWF8DKCRSMIFOD5KG35T-s<seed>-r<1|0>.txt`.

**Expected** (the mean of the 3 seeds; the robust world with the pupil driving unless said), written at 14:04:

- With the plate behind within 0.10 to 0.15 m (the stand's place) it spends at least 0.1 % of its decisions: 60 %.
- There its step towards the plate's centre is under half its teacher's: 65 %.
- There it stands while its teacher moves in more than half the decisions: 40 %.
- With the plate ahead within 0.10 to 0.15 m (the approach just before lying down) its step is under half its
  teacher's: 75 % (the check showed it).
- Its teacher driving, the plate is behind within 0.10 to 0.15 m in under a fifth of the pupil's share: 65 %.
- In the nominal world the pupil spends there under half of its robust share: 70 %.

**Decision** (set now). If the states behind the plate are in its data (at least 0.1 %) and its step there is under
half its teacher's, the pupil does not learn them, and what it is taught by the plate is to change, first the nothing
its teacher commands where it lies down (exp159). If they are rarer, they are what its data lack: exp156's
`--robust 1` is the first test, and a weight on them the next. If its step there is at least half its teacher's on
average, the stand comes from few states the mean hides, and films of them with the network's state come next.

**Actual (14:35 on 21.12).** Mostly as expected: the pupils stand past their plate in states their data hold, so what
they are taught by the plate is to change (exp159, already running). Of the Expected 5 of 6 ✓: with the plate behind
within 0.10 to 0.15 m the pupil spends 0.32 % of its decisions ✓ (0.43, 0.15 and 0.37 % for s1 to s3); its step
towards the plate's centre there is 0.007 m against its teacher's 0.109 ✓; it stands there in 81 % of the decisions ✓
(89, 62 and 93 %); with the plate ahead there its step is 0.042 against 0.118 ✓; its teacher driving, the plate is
behind there in 0.022 % of the decisions, a fourteenth of the pupil's share ✓; in the nominal world the pupil spends
there 0.21 %, two thirds of its robust share, not under half ✗. Every other line of the runs repeats exp156's item 7
line for line (the same seed). The runs ended on the Mac at 14:33 (`/tmp/x113/an158.py`).

| the plate | share (teacher driving) | facing the tag | step: teacher, pupil (m) | stands | lies down: teacher, pupil |
|---|---|---|---|---|---|
| ahead, 0 to 0.10 m | 0.35 % (0.31 %) | 0.61 | 0.024, 0.030 | 0.05 | 0.61, 0.64 |
| ahead, 0.10 to 0.15 | 0.56 % (0.16 %) | 0.75 | 0.118, 0.042 | 0.41 | 0, 0.09 |
| ahead, 0.15 to 0.25 | 0.36 % (0.27 %) | 0.43 | 0.171, 0.138 | 0.06 | 0, 0 |
| behind, 0 to 0.10 | 0.13 % (0.18 %) | 0.61 | 0.021, 0.020 | 0.04 | 0.61, 0.58 |
| behind, 0.10 to 0.15 | 0.32 % (0.022 %) | 0.91 | 0.109, 0.007 | 0.81 | 0, 0.07 |
| behind, 0.15 to 0.25 | 0.04 % (0.008 %) | 0.64 | 0.117, 0.029 | 0.33 | 0, 0.01 |
| nominal: behind, 0.10 to 0.15 | 0.21 % (0.012 %) | 0.95 | 0.106, 0.007 | 0.83 | 0, 0.04 |

(The robust world, the pupil driving, the mean of the 3 seeds, unless said; awake, a lit plate within 0.4 m. The step
is how far a decision's commands take the robot towards the plate's centre; it stands where its commands move it
under 0.02 m and its teacher's over 0.05 m. Beyond 0.25 m the pupil follows its teacher: 0.22 against 0.23 m ahead.)

![exp158](images/exp158.png)

- The stand is past the plate, facing the tag: 91 % of those decisions face it within FACE_OK, so the robot has gone
  over the plate's centre towards its tag. There its teacher backs off 0.11 m a decision, the pupil 0.007 m.
- The pupil gets there 14 times as often as its teacher (0.32 % against 0.022 %), and in the nominal world 17 times
  (0.21 % against 0.012 %), where it stands as much (83 %) yet died stuck only twice in exp154's 4 flats. In these runs
  it died in 9, 9 and 8 of the 32 robust episodes (its teacher in 6) and in 3, 2 and 4 nominal ones (its teacher 1).
- s2 stands short of its plate too: with the plate ahead within 0.10 to 0.15 m, 1.05 % of its decisions, standing in
  82 % of them (s1 33 %, s3 8 %).
- Within 0.1 m ahead it asks to lie down as its teacher does (64 % of the decisions against 61 %); within 0.10 to
  0.15 m it asks in 7 to 9 %, where its teacher never does.

**Lessons.**

1. The pupils have not learnt their teacher's rule past the plate, to back off, though the states are in their data:
   0.2 to 0.3 % of the decisions they drive, about ten thousand over distil's rounds (an estimate: a pupil drives
   about 6 of the 8 rounds' 48 training episodes of 21600 decisions). They lie 0.01 to 0.05 m beyond where the
   teacher lies down with no motion, which fits exp159's reading: the nothing taught there pulls the backing off to
   nothing.
2. Standing past the plate kills in the robust world, not in the nominal one, though the pupil stands there as much in
   both. The share of decisions does not tell how long each stand lasts; something in the robust world keeps it
   there longer, and these runs do not tell what.

**Decision (14:35).** As set: the states are in the pupil's data and its step there is under half its teacher's, so
what it is taught by the plate changes first: exp159 (the motion untaught where the teacher lies down), already
running. If exp159 does not stop the stand, the stands' lengths in each world, with films of the network's state,
come next.

## 159. The motion left untaught where the teacher lies down (2026-12-21, done: no stand in 3 seeds, as their teacher)

**Question.** exp158's Question: by its plate the teacher's motion jumps from nothing where it lies down to sliding on
0.1 m out (forward 0.43 with the plate ahead, −0.5 to −0.6 backing onto it behind). The robot does not move while it
lies down whatever its motion commands, so the nothing taught there is no behaviour of the robot's; it only pulls the
pupil's commands just outside towards nothing, so that it creeps where it should slide on and stands where it should
back off. Does a pupil distilled with the motion left untaught where the robot is awake and its teacher lies down
stop standing past its plate, and die less in the robust world?

**Seen before this plan** (14:11 on 21.12): the tool's check for exp158 (told there), none of exp158's runs, none of
this pilot's.

**Setup.** `distil --skip-lying-motion` (new in 87f724b) leaves the motion commands (turn, forward, side) out of the
fit where the robot is awake and its teacher lies down; the rest is exp144's distil of PWF8DKCRSMIFOD5KG35 (the same
teacher's flags, `--init`, 21600 s, `--robust 0.5` and seeds; checked against its args.json).
`/tmp/x113/q159.sh HOST "" MIFOD5KG35`: PWF8DKCRSMIFOD5KG35U (U for untaught) s1 on pc1, s2 and s3 on the Mac,
each grafted as exp144's (…UT) and given distil_fit `--events --dock` in each world (32 episodes,
`runs/fit159-PWF8DKCRSMIFOD5KG35UT-s<seed>-r<1|0>.txt`), and s1 `spider.deaths` at k0 over 6 hours in flats 1, 3, 4
and 5 as exp154 gave exp144's s1 (`runs/exp159d`), its deaths told by exp154's kinds. Compared with exp144's s1 in
exp154 (the deaths) and with exp144's pupils in exp158 (the fit by the plate). The distils should end by about 19:30.

Changed at 14:17, before any of its results: s2 and s3 run on pc2 instead of the Mac (pc2 had about 110 threads idle,
the Mac waited for exp158), with `spider.deaths` for them too (`runs/exp159d`), and exp154's `spider.deaths` of
exp144's s2 and s3 in the same flats (`/tmp/x113/q154d.sh`, `runs/exp154`) as their baseline, so that the deaths
compare 3 seeds with 3 seeds. `spider.deaths_compare` (new in cda0074) tells the runs' deaths by kind and by arena.

**Expected** (s1's deaths in the 4 flats × 64 arenas against exp144's s1's; the fit the mean of the 3 seeds against
exp144's pupils in exp158, robust, the pupil driving), written at 14:11:

- In the robust world it dies stuck fewer than 16 times (half of exp144's s1's 32): 45 %.
- In the robust world it dies fewer times than exp144's s1 (63): 60 %.
- In the nominal world it dies at most 30 times (exp144's s1 24): 75 %.
- With the plate behind within 0.10 to 0.15 m its step towards the plate's centre is longer than exp144's pupils':
  65 %; with it ahead there: 70 %.
- With the plate ahead within 0.10 m it asks to lie down in no smaller a share of the decisions than exp144's pupils,
  within 0.05: 70 %.

Added at 14:17 (the 3 seeds' deaths against exp144's 3 seeds' in the 4 flats, none of either seen):

- In the robust world the 3 seeds die stuck fewer than half as often as exp144's 3: 45 %.
- In the robust world the 3 seeds die fewer times than exp144's 3: 60 %.

Added at 15:01, before any of its results: `distil_fit --dock` also gives the driver's stands near its plate (moving
under 0.02 m a decision, not lying down) as spells, by whether each began past its plate: how many, how long, how many
end in its death (a0317ce). The fits here and exp160's give them, and exp144's s1's fit of exp158 runs again with them
on the Mac, on the same episodes (`runs/fit144stands-PWF8DKCRSMIFOD5KG35T-s1-r<1|0>.txt`), as their baseline. In the
robust world, the pupil driving:

- At least half of exp144's s1's deaths in the fit (9 in exp158) end a stand past its plate: 65 %.
- s1's stands past its plate end in its death fewer times than exp144's s1's: 60 %.

Added at 15:40, before any of its results: exp144's s2 and s3 fits run again with the stands too, on pc2
(`runs/fit144stands-PWF8DKCRSMIFOD5KG35T-s<2|3>-r<1|0>.txt`), so that the 3 seeds' stands compare with exp144's 3
(and exp162's). No new Expected.

**Stands baseline** (exp144's s1's fits run again with the stands, ended at 15:21 and 15:46; the same episodes as
exp158's, whose numbers they repeat): the pupil driving stands past its plate 4.62 times an episode in the robust world
(70 s in all, the longest 294 s) and 1.38 in the nominal (20 s), and 4 of its 9 robust deaths and 2 of its 3 nominal
deaths end such a stand; its stands elsewhere near the plate (6.84 and 3.50 an episode) end none. Its teacher, driving
the same episodes, never stands past its plate. So the first stands Expected above is ✗ (4 of 9, under half), and the
second weighs s1 against 4 robust deaths that end a stand past its plate.

![exp159 stands baseline: exp144's s1's stands past its plate and the deaths that end one, robust and nominal](images/exp159-stands-baseline.png)

**Stands baseline, 3 seeds** (exp144's s2 and s3 fits run again with the stands, ended at 16:04 and 16:09; but for
the stands, their lines repeat exp158's): in the robust world the three pupils driving die 9, 9 and 8 times (26), and
12 of these deaths end a stand awake within 0.4 m of the plate: 9 past it (s1 4, s2 none, s3 5) and 3 elsewhere near
it (all s2's: the plate ahead, or under 0.1 m behind). They stand there 97, 168 and 66 s an episode (past the plate 70,
15 and 58 s) against their teacher's 5, never past it. In the nominal world they die 3, 2 and 4 times, and 6 of the 9
deaths end such a stand (5 past the plate). So the fault is standing awake by the plate, past it or not: s2's long
stands (153 s an episode, the longest 442 s) begin short of the line that counts as past. Over the 3 seeds the first
stands Expected above would be ✗ too (9 of 26 past the plate; 12 of 26 with the others). exp159's and exp162's seeds
are weighed against these seed by seed, both kinds of stand together.

Where they stand, from the same fits' lines by the plate (the pupil driving): none of the three has learnt to back
onto its plate. With its centre behind within 0.10 to 0.15 m all step 0.003 to 0.014 m a decision towards it where
their teacher steps 0.10 to 0.11, in both worlds, and stand in 62 to 93 % of the decisions where their teacher moves.
s2 alone also stalls short of it, in the robust world only: with the plate ahead there (1.05 % of its decisions, its
most of any band) it steps 0.017 m against its teacher's 0.122 and stands in 82 % of them (s1 33 %, s3 8 %; nominal
4 to 11 %). So the pupils stall in the ring just outside the 0.1 m where their teacher lies down: all behind the
plate, s2 ahead of it too.

![exp159 stands, 3 seeds: exp144's pupils standing awake near the plate](images/exp159-stands-3seeds.png)

**Decision** (set now). If in the robust world it dies stuck fewer than 16 times and dies fewer times in all, and in
the nominal world at most 30 times, `--skip-lying-motion` becomes distil's: the 3 seeds' cells over 6 hours against
exp144's pupils come next, and the newest teacher's pupil is distilled with it. If it dies stuck less but more in
other ways, those deaths come first. If it dies stuck as often, the nothing taught where it lies down is not why it
stands, and exp158's fit says what next. Added at 14:17: if s1 passes but the 3 seeds do not die stuck less than
exp144's 3, the cells decide before the flag becomes distil's.

**Baseline** (exp154's deaths of exp144's s2 and s3 in the 4 flats, ended at 15:03; `spider.deaths_compare`, figure):
in the robust world exp144's 3 seeds die 63, 70 and 84 times (217), stuck 32, 24 and 40 (96); their teacher (exp147)
39, stuck 2. In the nominal world 24, 44 and 41 (109), stuck 2, 13 and 14 (29); the teacher 38, stuck none. So the 3
seeds' Expected above need fewer than 48 stuck deaths and fewer than 217 in all, robust. Dying stuck in the nominal
world is not rare for the other seeds: s1, which the plan's own bar of 30 is about, is the best there.

![exp159 baseline](images/exp159-baseline.png)

**s1's fits** (ended at 16:26 and 16:28 on pc1; s1's deaths and s2's and s3's fits still running): the pupil with the
motion untaught where its teacher lies down stands awake near its plate 8 s an episode in the robust world (6 s past
it) against exp144's pupils' 66 to 168 s and its teacher's 5, and none of its 5 deaths in the 32 robust episodes ends
a stand (exp144's s1: 9 deaths, 4 ending a stand past its plate). In the nominal world it stands there 3 s an episode
(exp144's 31 to 53 s) and dies twice, neither time ending a stand. With its plate's centre behind within 0.10 to
0.15 m it steps 0.035 m a decision towards it (exp144's s1 0.003; its teacher 0.094) and stands in 31 % of the
decisions where its teacher moves (89 %); with it ahead there it steps 0.145 m (exp144's s1 0.046; its teacher 0.114).
With the plate ahead within 0.10 m it asks to lie down in 0.685 of the decisions (exp144's s1 0.660, its 3 seeds
0.644). So far s1 meets the fit's three Expected items (they are the 3 seeds' means, so they wait for s2 and s3), and
the second stands item is ✓ (none of its robust deaths ends a stand past its plate, against exp144's s1's 4).

![exp159 s1's stands near its plate against exp144's pupils'](images/exp159-s1-stands.png)

**Added at 16:43, before any of its results:** s1's films in exp154's five stand arenas, as exp156's
(`BRAIN=runs/exp159-PWF8DKCRSMIFOD5KG35UT-s1/champion.npz OUT=film159 /tmp/x113/qfilm.sh mac "" FLAT ARENA`: q156f.sh
with the brain and the output as variables; to `runs/film159`), against exp144's s1's (exp154) and exp156's R1
pupil's. exp144's s1 died in all five, standing by its plate; exp156's pupil lived out four and stalled in flat 3's
2000150 (320 s awake with its plate behind it, 0.31 to 0.69 m off its centre, then dying empty). Expected:

- It lives out the 900 s filmed in at least four of the five arenas: 65 %.
- It dies standing awake within 0.4 m of its plate (a stand that ends the film) in none of the five: 75 %.
- In flat 3's 2000150 it never stays awake with its plate behind it, moving under 0.02 m a decision, for over 60 s
  at a time (exp156's pupil 320 s): 50 %.

**s1's films** (on the Mac, ended at 16:47, 1 to 3 minutes each; `/tmp/x113/anfilm.py`, `/tmp/x113/figfilm.py`): as
expected, 3 of 3 ✓. It lives out the 900 s in four of the five arenas (exp156's pupil four, exp144's s1 none), docking
2 to 5 times in each, and never stands awake by its plate for more than 3 s at a time, in any of them; in flat 3's
2000150 its longest stand with the plate behind it is 2 s (exp156's pupil 321 s, exp144's s1 431 s). Its one death is
of another kind: in flat 5's 2000113 it empties its first plate by 82 s, then explores the flat's north half for
250 s, its aim always a frontier there, without seeing a lit plate (the other nine are south of it), and at 339 s,
its battery at 0.13 and 3.2 m from the plate it emptied, it lies down and dies asleep at 598 s. Its teacher docks 3
times in that arena and exp156's pupil 7. So in these arenas `--skip-lying-motion` mends the stand by the plate, far
out as well as in the ring just outside it, and what is left is the explorer's own risk: a frontier that leads away
from the plates.

![exp159 s1's films in exp154's five stand arenas, and flat 5's 2000113 in detail](images/exp159-films.png)

**s1's deaths** (the last flat ended at 17:11; `spider.deaths_compare`, figure): 2 of the 3 deaths items as expected.
In the robust world it dies 35 times in the 4 flats' 256 arenas (exp144's s1 63, its 3 seeds 217; their teacher 39),
none of them stuck (exp144's s1 32, the teacher 2): items 1 and 2 ✓. It lives in 45 of the arenas where exp144's s1
dies, 29 of them its stuck deaths. In the nominal world it dies 35 times (exp144's s1 24, s2 44, s3 41; the teacher
38), stuck once: item 3 ✗. Against exp144's s1 its extra nominal deaths are asleep (9 against 5), out of reach (4
against 2) and astray (21 against 15). Of its 17 deaths asleep in both worlds (exp144's seeds 8, 9 and 9, the teacher
9), 8 lie on a plate and die there in the dark, and 9 lie down 1.9 to 4.2 m from any plate and never get up (exp144's
seeds 6, 5 and 4 such deaths, the teacher 3). 6 of those 9 woke with 0.8 to 1.0 of the battery on a plate run dark in
the first 3 minutes and lay down 2 to 4 minutes later; so do 2 of the teacher's 3 (nominal flat 1's 2000153, where
both die so, and flat 3's 2000159: lying down 3.9 and 2.1 m from a dark plate at 378 and 358 s), as its rule has it
once it holds no plate lit and has nothing left to explore (below).

![exp159 s1's deaths by kind, against exp144's s1, exp156's s1 and their teacher](images/exp159-deaths.png)

**Lessons.** Leaving the motion untaught where the teacher lies down ends the stand by the plate: not one stuck death
in the robust world, where exp144's 3 seeds die stuck 96 times, and fewer deaths there than its teacher's. In the
nominal world it dies as often as exp144's 3 seeds on average (36) and its teacher: the bar of 30 came from s1, the
best of those seeds. What is left are its teacher's kinds of death (astray; lying down to wait for a relight the
battery does not last), with somewhat more lying down away from the plate.

**Decision** (by the plan's): it dies stuck less, and in the nominal world more than exp144's s1 in other ways, so
those deaths come first: the 3 seeds' deaths (in by about 21:00) tell whether the nominal excess is s1's alone (if
the 3 seeds die no more there than exp144's 3, 109), and the lying down away from the plate is filmed (below). The
cells run meanwhile on machines otherwise idle (experiment 163), to be weighed once the deaths are told.

**The lying down away from a plate, filmed** (planned 17:16). Each of those 9 deaths saw no tag at all from its
waking to its death, though a lit plate came within 1.5 to 2.3 m. The teacher explores at any battery while it knows
fewer than 3 plates and a frontier is left (`--teach-explore 0 --teach-explore-until 3`), and is shown the plates it
holds dark only once it knows 3: so lying down away from any plate, making for none, with a full battery, it must
have had no frontier left. Is that so for the pupil too, or does it lie down where its teacher would explore?
`/tmp/x113/qfilm.sh` (now with `WHO="pupil teacher"`, the teacher being exp147's) films s1 and its teacher over 1200 s
in the 4 nominal arenas where s1 dies so (the teacher in 1 of them): flat 1's 2000102, 2000136 and 2000153, and flat
3's 2000153 (where s1, never fed, lies down at 89 s with 0.61 of the battery, 2.6 m from a lit plate), on pc1.

**Expected** (written at 17:16):

- In at least 3 of the pupil's 4 films, as it lies down for the last time the trace's aim (its teacher's, from the
  same senses) is none: no frontier left and no plate held lit, as its teacher would lie down there: 50 %.
- The teacher in flat 1's 2000153 lies down so too (aim none), its tag never seen, 4 m by the true way from plate 1
  lit: 70 %.
- Where the teacher lives (3 arenas), it eats again before 600 s, before the battery runs low: 60 %.

**Decision.** If the first holds, these are the teacher's deaths, its map run out of frontier before its camera saw
the tags: the remedy is the teacher's (to look for tags where its map holds floor it has not seen face on,
[issue 53](https://github.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/issues/53), or back to a plate rather than
lie down where it is, as exp149's newest teacher), tried as exp147 to exp149 were. If the first fails, they are the
pupil's: it lies down where its teacher would explore, so the distil must teach that walk better.

**The films' Actual** (ended by 17:20, 1200 s each; `/tmp/x113/figlie.py`, new; figure): all 3 items as expected. In
all 4 of the pupil's films its last lie-down has aim none (item 1 ✓), and so has the teacher's in flat 1's 2000153
(item 2 ✓): it lies down at 379 s, 3.96 m from plate 1, which it knows and holds dark and which relights at 663 s
unseen; it dies at 1195 s, 4 m from it lit. Where the teacher lives, it eats again by 254 to 422 s, its battery never
below 0.42 (item 3 ✓). In flat 3's 2000153 the pupil lies down at 90 s with 0.34 (the 0.61 above was its battery on
waking).

| Film | Lies down at | Battery | Plates known (of) | Memory expects a relight at | Truly relit | Dies at |
|---|---|---|---|---|---|---|
| pupil, flat 1, 2000102 | 403 s | 0.35 | 2 (4) | 1320 s | plate 0 at 926 s | 1099 s |
| pupil, flat 1, 2000136 | 283 s | 0.40 | 1 (4) | 1345 s | none while it lives | 1087 s |
| pupil, flat 1, 2000153 | 354 s | 0.39 | 2 (4) | 1241 s | plate 1 at 663 s, plate 3 at 895 s | 1137 s |
| pupil, flat 3, 2000153 | 90 s | 0.34 | 0 (6) | none | (it knows none) | 763 s |
| teacher, flat 1, 2000153 | 379 s | 0.41 | 2 (4) | 1241 s | plate 1 at 663 s, plate 3 at 928 s | 1195 s |

(The trace's relight is the seconds left till the relight the memory expects at its nearest plate held dark, so the
expected relight is the lie-down's time plus it.)

![exp159's films: the last lie-down of the 5 the robot died in](images/exp159-lie-films.png)

In all 5 the robot has no frontier left and no plate held lit, and the plates it holds dark are not shown: it knows
fewer than `--dark-fed`'s 3 (none, 1 or 2 of 4 to 6), its battery 0.34 to 0.41. So the teacher's rule lies down where
it is, and the pupil does as its teacher would. In 3 of them a plate it knows relights while it lives, 390 to 580 s
before the relight its memory expects: the memory holds a plate dark for the world's longest dark time (1200 s after
its emptying). P (`--dark-idle`, exp149) would have walked it to the nearest plate held dark once no frontier was left,
however few it knew; it did not join the teacher (it scored no higher there and in exp153), and B50L05, the newest
teacher, dies the same way in flat 1's 2000153 (exp150). And the frontier runs out with most plates unseen: 2 of flat
1's 4 by 283 to 403 s, none of flat 3's 6 by 90 s. Whether the map cut it (walls put in the floor closing a doorway,
[issue 48](https://github.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/issues/48)) or the robot had seen all it
could reach, spider.deaths tells, with the frontier as the map holds it at the death and the map itself: these runs
predate those columns, so it runs again over the films' batch (the 64 arenas from 2000100, over 1500 s: the pupil in
flats 1 and 3, the teacher in flat 1; the Mac's 1254 to 1256). A first try ran each arena alone, a world the films
never saw: an arena's world depends on its batch.

**Lessons.** These deaths are the teacher's, and the pupil learnt them: with nothing to go for, the rule lies down
where it is. Two things leave it nothing: below 3 plates known it is not shown the plates it holds dark, and the memory
holds a plate dark long after it may have relit, so the robot learns of a relight too late to walk there.

**Decision** (by the plan's): the remedy is the teacher's. Experiment 164 tries `--dark-early`: once its battery lasts
none of the plates held dark, the robot looks at the nearest held dark long enough to have relit, hungry or not,
however few plates it knows. The frontier's running out waits for the runs above.

**The probe's answer** (1254 to 1256, ended by 18:38; `runs/probe159b`): the map cut it. In each of the probe's
deaths asleep away from a plate, the pupil's 6 (4 in flat 1, 2 in flat 3) and the teacher's 2 (flat 1's 2000138 and
2000153), the way over the free floor (`--frontier-free`) reached no frontier, while the way over any floor reached
one 1.0 to 4.5 m off; so too in the pupil's 2 deaths out of reach. Its maps show the free floor walled in at a doorway,
by a band of cells looked at but unknown or by blocks closed (exp166's figure). Knowing fewer than 3 plates, the
teacher would have explored at any battery had a frontier been sensed: experiment 166 tries a teacher that falls back
to the frontier over any floor.

**The 3 seeds' fits** (s2's and s3's ended at 18:54 to 19:06 on pc2; `/tmp/x113/an158.py`, figure): the fit's 3 items
as expected, on the 3 seeds' mean, robust, the pupil driving. With its plate's centre behind within 0.10 to 0.15 m the
pupil steps 0.042 m a decision towards it (s1 0.035, s2 0.042, s3 0.049; exp144's pupils 0.007; their teacher 0.097),
and with it ahead there 0.124 m (0.145, 0.108 and 0.120; exp144's 0.042; the teacher 0.115): both ✓. With the plate
ahead within 0.10 m it asks to lie down in 0.733 of the decisions (0.685, 0.748 and 0.766; exp144's 0.644): ✓. Seed by
seed against exp144's, both kinds of stand together: in the robust world the three stand awake near the plate 8, 2
and 1 s an episode (exp144's 97, 168 and 66), the longest stand 22, 3 and 14 s (294, 442 and 512), and die 5 times
each in the 32 episodes (9, 9 and 8; their teacher, driving the same episodes, 6), none ending a stand (4, 3 and 5).
In the nominal world they stand 3, 1 and 2 s an episode (31, 53 and 43) and die 2, 1 and 2 times (3, 2 and 4; the
teacher once), none ending a stand (2, 1 and 3). With the plate behind they still step under half their teacher's
step, standing in 14 % of the decisions where it moves (s1 31 %, s2 7 %, s3 5 %; exp144's 81 %), yet never for
long. So the untaught motion mends the stand in all 3 seeds, not in s1 alone; their deaths over 6 hours are running.

![exp159's 3 pupils standing awake near the plate, against exp144's 3](images/exp159-fits-3seeds.png)

**The 3 seeds' deaths** (s2's and s3's ended by 19:58 on pc2; `spider.deaths_compare`, which now takes a pupil's
seeds as one run, figure): both 3-seed items as expected. In the robust world the 3 seeds die 35, 31 and 46 times in
the 4 flats (112; exp144's 3 seeds 217), stuck 0, 2 and 6 (8; exp144's 96): ✓ and ✓. In the nominal world they die
35, 34 and 35 times (104; exp144's 109), stuck 5 (29). So s1's nominal excess was against exp144's best seed: the 3
seeds die there no more than exp144's 3. Their mean energy, paired by arena, gains +1.79 ± 0.30 on exp144's 3 in the
robust world and +0.62 ± 0.26 in the nominal, and matches their teacher's (exp147; it dies 39 and 38 times, the
seeds 37 and 35 on average): −0.04 ± 0.34 robust and +0.34 ± 0.39 nominal. Against the teacher, a seed dies asleep
more often (robust 7 against 4, nominal 6 against 5) and astray less (25 against 32, and 24 against 30).

![exp159's deaths over 3 seeds: exp144's pupils (T) and exp159's (UT) in flats 1, 3, 4
and 5](images/exp159-deaths-3seeds.png)

**Decision** (by the plan's, added at 14:17): the 3 seeds die stuck far less than exp144's 3, and no more in all, so
`--skip-lying-motion` stays in every distil (exp160 put it there), and exp163's cells weigh the 3 seeds over 6 hours.

## 160. The newest teacher's pupil, with the lying motion untaught and without (2026-12-21, with it, as its teacher)

**Question.** The newest teacher (X0U3WF8DKCRMIFOD5KG35B50L05, exp149) has no pupil yet: it waited for the stand past
the plate to be mended (exp144's Decision). Does its pupil, distilled as exp144's, stand past its plate too, and does
`--skip-lying-motion` (exp159) stop it there? Run beside exp159 on the Mac, idle since exp158, so that whichever way
exp159 goes, a pupil of the newest teacher is ready for the cells.

**Seen before this plan** (14:37 on 21.12): exp158's Actual (exp144's pupils stand past their plate in both worlds),
none of exp159's or this plan's runs. The newest teacher has no deaths run.

**Setup.** `/tmp/x113/q160.sh mac "" MIFOD5KG35B50L05` with `TEACHER_HOST=pc2`: the pupil of B50L05's flags
(checked against exp149's) distilled as exp144's, seed 1, with the flag (PWF8DKCRSMIFOD5KG35B50L05U) and without
(PWF8DKCRSMIFOD5KG35B50L05), both on the Mac at once; each grafted (…T), given distil_fit `--events --dock` in each
world (32 episodes, `runs/fit160-…-s1-r<1|0>.txt`) and `spider.deaths` at k0 over 6 hours in flats 1, 3, 4 and 5
(`runs/exp160d`); and the teacher's `spider.deaths` in the same flats on pc2 (as exp147 gave exp142's teacher), the
pupils' baseline. The distils should end by about 19:30 and the deaths by about 22:00.

**Expected** (the robust world unless said; the deaths in the 4 flats × 64 arenas), written at 14:37:

- Without the flag, with the plate behind within 0.10 to 0.15 m, its step towards the plate's centre is under half
  its teacher's (it stands there as exp144's pupils): 80 %.
- With the flag, that step is at least half its teacher's: 50 %.
- With the flag it dies stuck fewer times than without: 55 %.
- Without the flag it dies more times than its teacher: 80 % (exp144's s1 63 against its teacher's 39).
- In the nominal world, without the flag it dies at most as many times as its teacher: 60 % (exp144's s1 24 against
  38).

**Decision** (set now). If exp159 passes and here the pupil with the flag dies stuck less than without, it is the
newest teacher's pupil: its cells and seeds 2 and 3 come next. If neither exp159 nor this pair shows the flag helping,
the pupil without it is the newest teacher's baseline, and the stand's next remedy (exp158's Decision) is tested on
it. If they disagree, more seeds of both pairs come first.

**Baseline** (the newest teacher's `spider.deaths` in the 4 flats, ended at 15:37; `spider.deaths_compare`, figure):
in the robust world B50L05 dies 53 times, 21 of them asleep and 2 stuck; exp142's teacher (exp147) 39, asleep 4; in
the nominal world 42, asleep 32, against 38, asleep 5. The newest teacher dies asleep, as exp150 found in its own
flats (where most of those deaths waited on a dark plate for a relight the battery did not last to). So the Expected
above weigh the pupils against 53 deaths (robust) and 42 (nominal), not against exp142's teacher's; a pupil copying
the waiting dies asleep as often, and its stuck deaths are what the flag is for.

![exp160 baseline: deaths by kind of the newest teacher, exp142's teacher and exp144's s1 in flats 1, 3, 4 and 5](images/exp160-baseline.png)

**Actual** (the fits ended at 17:57 to 18:33 on the Mac, the deaths at 17:56 to 19:16 on the Mac and pc1;
`spider.deaths_compare`, figure): 4 of the 5 items as expected. In the robust fit, the pupil driving, with the plate
behind within 0.10 to 0.15 m the pupil without the flag (T) steps 0.026 m a decision towards its centre against its
teacher's 0.098 (item 1 ✓), and the pupil with it (UT) 0.060 against 0.095, 63 % of its teacher's (item 2 ✓). Neither
stands long by its plate there (T 16 s an episode, the longest 133 s, 1 of its 8 deaths ending a stand; UT under 1 s,
none of its 8): this teacher's pupils stand less than exp144's (66 to 168 s). In the 4 flats' 256 arenas, robust, UT
dies 54 times (asleep 36, out of reach 1, stuck 0, astray 17), its teacher 53 (21, 1, 2, 29) and T 100 (71, 0, 2,
27): item 3 ✓ (stuck 0 against 2, few either way) and item 4 ✓. Nominal, UT 42 (asleep 31), the teacher 42 (32) and
T 84 (73): item 5 ✗. Paired with the teacher, UT's energy is −0.06±0.53 robust and +0.36±0.46 nominal (+0.15±0.35 in
both), T's −4.36±0.66 and −5.13±0.61.

T's extra deaths are asleep on a plate (robust 69 and nominal 70, against the teacher's 20 and 29), mostly in flats 4
and 5 (robust 34 and 37 deaths there, against the teacher's 13 and 19 and UT's 15 and 16). In 44 of the 69 robust and
48 of the 70 nominal its last lie-down comes before 600 s, after 1 to 6 meals (the median 2), mostly on a dark plate
(41 of the 44 robust), and it never gets up; its teacher lives in 30 of those 44 arenas and UT in 28. In the fits it
lies down where its teacher stays up 7.0 to 7.5 times an episode, all near its plate (UT 3.4 to 3.9). UT dies asleep
more often than its teacher in the robust world (36 against 21) and astray less (17 against 29).

![exp160's deaths by kind: the newest teacher, its pupil without the flag (T) and with it (UT), flats 1, 3, 4 and 5](images/exp160-deaths.png)

**Lessons.** The untaught motion matters more for this teacher's pupil than for exp144's. Without it the pupil dies
nearly twice as often as its teacher, not by standing past its plate (it seldom does), but by lying down on a plate
early, mostly dark, and never getting up again. With the flag it dies as often as its teacher in both worlds and
gathers as much energy, as exp159's s1 does with its own teacher. So the flag mends more than the stand.

**Decision** (by the plan's): exp159 passed in the robust world (its nominal excess waits on its 3 seeds), and here
the pupil with the flag dies stuck less than without and far less in all. So UT is the newest teacher's pupil, and
`--skip-lying-motion` stays in every distil from now on. Its cells and seeds 2 and 3 come next, for the teacher that
exp164 and exp166 leave: if J600 or R joins the teacher, they are that teacher's pupil's (experiment 165).

## 161. The pupil's docking weighed ten times in the fit (2026-12-21, done: docks, but dies astray more; not kept)

**Question.** exp158: exp144's pupils stand past their plate where their teacher backs onto it. The pupil driving is
there 20 times as often as its teacher (0.43 % of the decisions against 0.02 %, s1, robust), and stands in 89 % of
them. Does weighing the awake decisions near the lit plate ten times in distil's fit make the pupil back onto it?

**Why.** distil fits a mean of squares over all decisions, and the teacher's docking is rare in them: the awake
decisions within NEAR_DOCK (0.4 m) of the lit plate are about 2 % (exp158's dock lines), backing onto it far fewer.
exp60 weighed the decisions within 1 m of the plate ten times (`--plate-weight 10`) and nothing changed, but 77 to 83 %
of the decisions are there, the robot lying on its plate most of its life, so that weighed nearly everything. Ten
times on the awake 2 % makes them about a sixth of the fit. exp159 tests another cause (the nothing taught where the
teacher lies down, right by where it backs); this one runs beside it on pc2's idle cores.

**Seen before this plan** (15:12 on 21.12): exp158's Actual and exp159's baseline (exp144's 3 seeds' deaths); none of
exp159's or exp160's results.

**Setup.** `distil --dock-weight 10` (e1ac060): an awake decision with a lit plate in the memory within
fast_reflex.NEAR_DOCK weighs ten times as much again. Otherwise exp144's s1 distilled anew as exp159's
(`/tmp/x113/q161.sh pc2 "" MIFOD5KG35`, from q159.sh with the flag in place of `--skip-lying-motion`): the pupil
PWF8DKCRSMIFOD5KG35Y10, seed 1, grafted (…T), its distil_fit `--events --dock` in each world (32 episodes,
`runs/fit161-…-s1-r<1|0>.txt`, with the stands of exp159's note at 15:01) and `spider.deaths` at k0 over 6 hours in
flats 1, 3, 4 and 5 (`runs/exp161d`). The distil should end by about 20:30 and the deaths by about 22:00.

**Expected** (against exp144's s1: deaths exp154, fit exp158 and its run again with the stands), written at 15:12:

- In the robust world, the pupil driving, with the plate behind within 0.10 to 0.15 m its step towards the plate's
  centre is at least half its teacher's: 40 %.
- In the robust world it dies stuck fewer than 16 times (exp144's s1 32): 35 %.
- In the robust world it dies fewer times than exp144's s1 (63): 50 %.
- In the nominal world it dies at most 30 times (exp144's s1 24): 65 %.
- Elsewhere it copies about as well: in the robust world, the pupil driving, its share of awake decisions with every
  command within 0.1 of the teacher's is within 0.03 of exp144's s1's (0.720): 70 %.

**Decision** (set now). If in the robust world it dies stuck fewer than 16 times and fewer times in all, and in the
nominal world at most 30 times, the weight is kept: with exp159's flag too if that passes as well (both on seeds 2 and
3 and on the newest teacher's pupil), alone otherwise (seeds 2 and 3, then the cells against exp144's). If it backs
onto its plate (the step) but dies stuck as often, its deaths say what else holds it. If neither it nor exp159 stops
the stands, the teacher's commands there come next: one choice, or several the pupil cannot tell apart (exp60's
turns), which no weight mends.

**Actual** (the deaths ended at 20:27 on pc2; `spider.deaths_compare` against exp144's s1 and exp159's s1, the fit
`runs/fit161-PWF8DKCRSMIFOD5KG35Y10T-s1-r1.txt`; written at 20:30): 4 of the 5 items as expected.

- Item 1 ✓: in the robust world, the pupil driving, with the plate behind within 0.10 to 0.15 m it steps 0.060 m
  towards the plate's centre against its teacher's 0.094 m (64 %; exp144's s1 0.003 of 0.112, exp159's s1 0.035).
- Item 2 ✓: in the robust world it dies stuck once (exp144's s1 32, exp159's s1 0).
- Item 3 ✓: in the robust world it dies 51 times against exp144's s1's 63 (exp159's s1 35).
- Item 4 ✓: in the nominal world it dies 26 times (exp144's s1 24, exp159's s1 35).
- Item 5 ✗: it copies worse elsewhere: its awake decisions with every command within 0.1 of the teacher's are 0.677,
  against exp144's s1's 0.720 (exp159's s1 0.757).

![exp161's deaths by kind: exp144's s1, exp159's s1 and exp161 in flats 1, 3, 4 and 5](images/exp161-deaths.png)

It stands past its plate 0.09 times an episode, against exp159's s1's 2.06 and exp144's s1's 4.62. Yet it dies astray
41 times in the robust world, against 26 and 25, and its energy, paired by arena with exp144's s1, is no better than
exp159's: robust +0.82 ± 0.47 (exp159 +0.82 ± 0.46), nominal −0.32 ± 0.39 (−0.49 ± 0.40), both +0.25 ± 0.31
(+0.16 ± 0.31). It is awake longer than either (3794 s an episode, against 3526 and 3202) and eats more often (73.5
meals against 68.1 and 60.3).

Lessons:

- Weighing the rare docking decisions does teach the docking, better than leaving the lying motion untaught: the stands
  past the plate all but vanish.
- The fit pays for it elsewhere: the 16 hidden units copy the rest worse, and in the robust world the astray deaths
  rise by 15. The stuck deaths it mends are no more than exp159's flag mends without that cost.

**Decision.** The rule (stuck below 16, fewer deaths, nominal at most 30) keeps the weight, to be tried with exp159's
flag on seeds 2 and 3 and on the newest teacher's pupil. But exp159's flag alone already ends the stuck deaths in 3
seeds, with fewer astray deaths, so the weight's one gain (stands that no longer kill) does not pay for its cost. The
weight is kept as `distil --dock-weight` and not tried further now; it comes back only if exp165's pupils (the flag
alone, the newest teacher) die stuck again.

## 162. The motion taught only where it moves the robot (2026-12-21, done: lies down short of its plate; not kept)

**Question.** exp159 leaves the motion untaught where the robot is awake and its teacher lies down. The robot does not
move while it senses itself asleep either (forage2d zeroes the motion commands while it lies and gets up, but for the
last decision of getting up), and there its teacher commands nothing too: about four fifths of the decisions (82 %,
the teacher driving in the robust world, in exp144's s1's fit run again for exp159's note at 15:01). Does a pupil
taught the motion only where the motion moves the robot stop standing past its plate and die less in the robust
world, more surely than with exp159's flag alone?

**Why.** The pupil's 16 hidden units fit all four commands at once. The nothing taught while the robot lies is no
behaviour of the robot's, yet it is most of the fit's motion targets, and most of them by its plate (the teacher lies
down on its plate 64 times an episode in that fit, elsewhere under once), where the near inputs are those of its
docking: the fit must tell lying from standing awake there by the asleep sense alone, and what it cannot tell apart
it averages towards nothing, as the pupil stands awake past its plate (exp158). Left untaught, the motion outputs
answer to the awake decisions alone. The teacher's own commands by the plate are one choice, not several: within
NEAR_DOCK, awake, it slides towards the plate's centre by its distance and bearing and turns to face the tag
(fast_reflex.teach), all of which the pupil senses.

**Seen before this plan** (15:31 on 21.12): exp158's Actual, exp159's baseline and exp144's s1's fit run again with
the stands (robust, the pupil driving: 4.62 stands past its plate an episode, 4 of its 9 deaths end one); none of
exp159's, exp160's or exp161's results.

**Setup.** `distil --skip-asleep-motion` (new in 9da27ac): the motion commands are left out of the fit where the robot
senses itself asleep, but for the last decision of getting up (the next one senses it awake), whose motion the robot
obeys; with `--skip-lying-motion` too, the motion is taught only where it moves the robot. Otherwise exp144's s1
distilled anew as exp159's (`PRIORITY=1 /tmp/x113/q162.sh pc2 "" MIFOD5KG35`, from q161.sh): the pupil
PWF8DKCRSMIFOD5KG35UA, seed 1, grafted (…T), its distil_fit `--events --dock` in each world (32 episodes,
`runs/fit162-…-s1-r<1|0>.txt`) and `spider.deaths` at k0 over 6 hours in flats 1, 3, 4 and 5 (`runs/exp162d`), each
task at pueue priority 1 (pc/priority.sh), as exp159's and exp161's on pc2, so as not to wait for exp156's scores.
The distil should end by about 21:00 and the deaths by about 22:15.

Changed at 15:37, before any of its results: s2 and s3 too, on pc2's idle threads, each with its fits but no deaths
(`SEEDS="2 3" PRIORITY=1`), so that the fit compares 3 seeds with exp159's 3; their deaths come only if s1 passes.
The Expected below stay s1's; the 3 seeds' fit is told beside them.

**Expected** (against exp144's s1 as exp161's, and against exp159's s1), written at 15:31:

- In the robust world it dies stuck fewer than 16 times (exp144's s1 32): 50 %.
- In the robust world it dies fewer times than exp144's s1 (63): 55 %.
- In the nominal world it dies at most 30 times (exp144's s1 24): 65 %.
- In the robust world, the pupil driving, with the plate behind within 0.10 to 0.15 m its step towards the plate's
  centre is at least half its teacher's: 50 %.
- In the robust world it dies stuck no more often than exp159's s1: 65 %.
- Elsewhere it copies no worse: in the robust world, the pupil driving, its share of awake decisions with every
  command within 0.1 of the teacher's is at least exp144's s1's (0.720) less 0.03: 75 %.

**Decision** (set now). If in the robust world it dies stuck fewer than 16 times and fewer times in all, and in the
nominal world at most 30 times: should exp159's s1 pass too and die stuck about as often (within 3), exp159's flag
alone is kept (the simpler); else both flags become distil's, tried on seeds 2 and 3 and on the newest teacher's
pupil next. If it backs onto its plate but dies stuck as often, its deaths say what else holds it. If it stands past
its plate as exp144's pupils, the nothing taught by the plate is not why, and exp161's weight comes next.

**Actual** (the deaths ended at 20:40 on pc2; `spider.deaths_compare` against exp144's s1 and exp159's s1, the fits
`runs/fit162-PWF8DKCRSMIFOD5KG35UAT-s<1|2|3>-r1.txt`; written at 20:50): 2 of the 6 items as expected.

- Item 1 ✓: in the robust world it dies stuck twice (exp144's s1 32).
- Item 2 ✗: in the robust world it dies 69 times, against exp144's s1's 63 (exp159's s1 35).
- Item 3 ✗: in the nominal world it dies 44 times (exp144's s1 24, exp159's s1 35).
- Item 4 ✗: in the robust world, the pupil driving, with the plate behind within 0.10 to 0.15 m it steps 0.044 m
  towards the plate's centre against its teacher's 0.095 m (46 %; exp159's s1 0.035 of 0.094).
- Item 5 ✗: in the robust world it dies stuck twice, exp159's s1 never.
- Item 6 ✓: its awake decisions with every command within 0.1 of the teacher's are 0.717 (exp159's s1 0.757).

![exp162's deaths by kind: exp144's s1, exp159's s1 and exp162 in flats 1, 3, 4 and 5](images/exp162-deaths.png)

The stuck deaths stay mended, but the deaths asleep rise: robust 31 (exp159's s1 8, exp144's s1 4), nominal 17 (9
and 5). They are of one kind: 46 of the 48 lie on near a plate, 42 of them by a lit one, and 36 of the 48 lie down
0.10 to 0.30 m from it (median 0.15 m; exp159's s1 lay that near none of its 17), where the robot does not charge,
late in the episode (median 5440 s lived, after 14 meals). The robust fit shows it on its way: the pupil driving lies
down where its teacher stays up 19.4 times an episode, all within 0.4 m of its plate (exp159's s1 9.0); 0.10 to
0.15 m short of the plate it lies down in 21 % of the decisions ahead and 26 % behind (exp159's s1 9 % and 11 %,
the teacher never), and it gets up late as a charge stops 1.34 times an episode (0.25). Its energy, paired by arena
with exp144's s1, falls: robust −1.05 ± 0.45 (exp159's s1 +0.82 ± 0.46), nominal −1.47 ± 0.45 (−0.49 ± 0.40), both
−1.26 ± 0.32 (+0.16 ± 0.31).

Over 3 seeds, the robust fits with the pupil driving (its step towards the plate's centre, 0.10 to 0.15 m behind,
against its teacher's; stands past its plate an episode; awake decisions within 0.1):

| seed | exp162 step | exp162 stands | exp162 within 0.1 | exp159 step | exp159 stands | exp159 within 0.1 |
|---|---|---|---|---|---|---|
| s1 | 0.044 of 0.095 | 0.75 | 0.717 | 0.035 of 0.094 | 2.06 | 0.757 |
| s2 | 0.081 of 0.092 | 0.09 | 0.791 | 0.042 of 0.100 | 0.62 | — |
| s3 | 0.060 of 0.094 | 0.19 | 0.746 | 0.049 of 0.097 | 0.31 | — |

Lessons:

- Leaving the motion untaught while the robot lies does what was asked of it: in all 3 seeds the pupil steps
  towards its plate's centre more (s2 almost as its teacher) and stands past it less.
- But the nothing taught while the robot lies was not dead weight. Without it the lying-down itself gets worse by the
  plate: the pupil lies down short of the plate's charging reach twice as often, gets up late, and in 6 hours that
  is a death asleep beside a lit plate. Likely the zero motion taught there made the 16 hidden units tell lying from
  standing by the plate, which the lie output used too; that reading is a guess the fit does not test.
- An item list that watched only the motion missed the lying: the fit had shown "lies down where the teacher stays
  up" doubled before the deaths came in.

**Decision** (by the plan's): exp162 dies more often in both worlds, so its flag is not kept; exp159's flag alone
stays distil's (as exp165's pupils have it). s2's and s3's deaths are not run. `distil --skip-asleep-motion` stays as
an option, not used.

## 163. exp159's pupil over 6 hours (2026-12-21, s1 nears its teacher; s2 and s3 running)

**Question.** exp159's pupil (`--skip-lying-motion`) no longer dies stuck, and its s1 dies in the robust world less
often than its teacher, in the nominal world as often as exp144's 3 seeds. Does it then score more energy than
exp144's pupils in the robust world over 6 hours, without scoring less in the nominal world? The deaths count the
lives lost; the energy score, the cells', is the judge.

**Seen before this plan** (17:19 on 21.12): exp159's s1 fits, films and deaths (all 4 flats); none of its s2's and
s3's fits or deaths, none of exp160's to exp162's results.

**Setup.** `/tmp/x113/qcells.sh` (new: qpupil.sh's CELLS for a brain already grafted): each seed's 20 cells (home and
flats 1 to 9, k0 and k0.5) over 21600 s as exp144's, to `runs/exp163/exp163-PWF8DKCRSMIFOD5KG35UT-s<seed>-…`, on
threads otherwise idle: s1's home and flats 1 to 4 on pc1 after exp159's films, its flats 5 to 9 on pc2, s2's and
s3's on pc2 after their grafts (2758, 2766), pc2's at pueue priority 1, after exp159's to exp162's runs and before
exp156's cells. Compared by arena with exp144's 3 seeds (`spider.paired`) and with their teacher's cells (exp142's).
s1's cells should be in by about 21:00, s2's and s3's in the night. A check, not a guess: s1's robust k0 deaths in
flats 1, 3, 4 and 5 are its deaths run's 35 (the same arenas).

**Expected** (the 3 seeds' mean over the 20 cells; exp144's pupils: robust 6.589, nominal 8.298; their teacher 7.850
and 8.651), written at 17:19:

- Robust: it beats exp144's pupils (the paired difference over twice its error): 65 %.
- Nominal: it does not lose to them (the paired difference not below minus twice its error): 55 %.
- Robust: its gap to the teacher is under half exp144's pupils' (1.261): 35 %.
- It dies in fewer than 120 of the 640 robust k0 arenas, a seed on average (exp144's seeds 141, 137 and 171; the
  teacher 84): 65 %.

**Decision** (set now). If it beats exp144's pupils in the robust world and does not lose in the nominal world,
`--skip-lying-motion` joins every distil from then on. If it wins robust but loses nominal, the flag stays and the
nominal deaths come first (exp159's films: lying down away from a plate). If it does not win robust, its fewer
deaths have not bought energy, and its fits say what it does instead.

**s1's cells** (all 20 in by 18:45; `spider.paired --cells`; `/tmp/x113/fig163.py`, new; figure): against exp144's 3
pupils it gains +1.046 ± 0.108 robust (16 cells won, none lost) and +0.285 ± 0.103 nominal (3 won, none lost); its
teacher leads it by only 0.216 ± 0.114 robust (exp144's pupils by 1.261) and 0.067 ± 0.125 nominal. Against exp144's
s1 alone (the same seed) it gains +0.869 ± 0.139 robust and loses nothing nominal (−0.010 ± 0.118). It dies in 75 of
the 640 robust k0 arenas (exp144's seeds 141, 137 and 171; the teacher 84) and in 60 nominal (44, 75 and 75; the
teacher 57). The check holds: its robust k0 deaths in flats 1, 3, 4 and 5 are its deaths run's 35, arena by arena. On
s1 alone each of the 4 items holds; the Expected are of the 3 seeds' mean, and s2's and s3's cells run on pc2 in the
night (3 running, 37 queued).

![exp163's s1 per cell against exp144's pupils, with their teacher, and the deaths at k0](images/exp163-s1.png)

## 164. A teacher that looks at a plate held dark once it may have relit (2026-12-21, done: it gambles; not joined)

**Question.** In exp159's films each of the 5 lie-downs the robot died in had nothing to go for: no frontier left, no
plate held lit, and the plates held dark not shown, as it knew fewer than `--dark-fed`'s 3 (none, 1 or 2; its battery
0.34 to 0.41). The memory holds a plate dark for the world's longest dark time (1200 s after its emptying, longer
after each miss), so the robot learnt of a relight too late: in flat 1's arena 2000153 the teacher lay down at 379 s,
3.96 m from plate 1, which relit at 663 s, when it still had 0.266 of its battery (the memory expected the relight at
1241 s), and it died at 1195 s. B50L05, the newest teacher, dies the same way there (exp150: asleep from 378 s, dead
at 1195 s). Does a teacher that goes to look at a plate held dark once it may have relit die less often, and score no
less?

**Seen before this plan** (18:06 on 21.12): exp159's films and their traces, exp150's deaths of B50L05 (the
baseline); none of exp164's runs.

**Setup.** `--dark-early S` (a59a4c6; flags[33], arm letter J): when no plate held lit is shown and the battery lasts
the walk to and the wait at none of the plates held dark (priced as `--dark-reserve` prices them), the senses show the
nearest plate held dark for S s or more (a new aim, "early"), hungry or not. S = 600 s is the world's shortest dark
time (600 to 1200 s), so the plate shown may have relit; if it has not, the robot lies there, nearer its relight than
anywhere else, and as its battery and the wait shrink alike it stays shown. A robot whose battery lasts some plate
held dark does what B50L05 does: it waits for that plate.

Pilot: J600 (X0U3WF8DKCRMIFOD5KG35B50L05J600) against exp150's B50L05 in exp150's 5 flats (home, 1, 4, 5 and 8):
spider.deaths at k0, the 64 arenas from 2000100 over 21600 s in both worlds, with exp150's arguments
(`/tmp/x113/q164.sh`, new), on the Mac at pueue priority 1 (tasks 1257 to 1261); and the nominal films (traces) of
flat 1's arena 2000153 for both, 1800 s (1262 and 1263). In by about 20:30.

**Expected** (B50L05 in the 5 flats: nominal 59 deaths of 320, 47 asleep and 12 astray; robust 66, 34 asleep, 29
astray and 3 other; mean energy nominal 9.953, robust 9.354), written at 18:06:

- J600 dies less often than B50L05, both worlds together (fewer than 125 deaths): 60 %.
- Its deaths asleep, on a plate or off it, fall by a quarter or more (from 81 to 60 or fewer): 50 %.
- Its deaths astray rise by 5 or fewer (from 41 to 46 or fewer): 55 %.
- Its energy, paired by arena (flat, world and seed), is not below B50L05's by more than twice the error: 70 %.
- In flat 1's arena 2000153 (nominal) it lives past 1195 s, where B50L05 died: 75 %.

**Decision** (set now). If it dies less often and scores no less, J600 joins the teacher, and its pupil is distilled
over 6 hours as exp160's. If it dies less often but scores less, a later look (S = 900 s) is tried against it. If it
does not die less often, the films say why (the plate it looked at was still dark, or the walk took the battery), and
the memory has to learn the relight sooner (exp152).

**Actual** (the deaths ended at 19:01 to 19:43 on the Mac; `spider.deaths_compare`, `/tmp/x113/away166.py`, the
films): 2 of the 5 items as expected. J600 dies 141 times against B50L05's 125 (robust 74 against 66, nominal 67
against 59; item 1 ✗), asleep 94 against 81 (item 2 ✗) and astray 44 against 41 (item 3 ✓). Paired by arena, its
energy is −0.29±0.13 below B50L05's in both worlds (robust −0.26±0.21, nominal −0.33±0.17), 2.2 errors (item 4 ✗).
In flat 1's arena 2000153 it lives the film's 1800 s with 5 meals (item 5 ✓): it lies down at 379 s, its frontier
lost, as B50L05 does, gets up at 643 s (600 s after it emptied plate 1) with the aim "early", walks 4 m to plate 1,
which relights at 663 s, docks at 675 s with 0.19 of its battery, and from then lies on its plates and charges at each
relight (figure, with exp166's R).

![Flat 1's arena 2000153, nominal: B50L05 lies down at 379 s and dies; J600 gets up at 643 s and lives; R explores on](images/exp164-166-films.png)

What it was for, it does: its deaths asleep away from a plate fall from B50L05's 9 to 2. But it dies in 34 arenas
where B50L05 lives (17 in each world) and lives in 18 where B50L05 dies. In all 34 it last got up from a plate held
dark that it lay on (within 0.10 m of it), 23 times before 1000 s (the median 724 s, with 0.34 of its battery), and 29
of the 34 die asleep on the plate it walked to. Of the 18 it saves, 15 were B50L05's deaths asleep on a plate too and
1 away from one (2000153). Two films where it dies and B50L05 lives (figure) show the gamble. In home's arena
2000128 both lie down on dark plate 0 at 485 s. B50L05 stays; the plate relights at 1094 s, when it has 0.12 of its
battery left, and it lives. J600 gets up at 676 s for plate 2 (emptied at 74 s), walks 6.5 m, which takes its
battery from 0.32 to 0.15, finds the plate still dark and dies there at 1029 s. In flat 1's arena 2000144 it leaves
dark plate 0 at 649 s for plate 3 (emptied at 47 s, 2.6 m off; its battery from 0.24 to 0.17); plate 0 relights at
826 s, where B50L05 charges with 0.15 left, and J600 dies on plate 3 at 1012 s.

![exp164's deaths by kind: B50L05 and J600 in flats home, 1, 4, 5 and 8](images/exp164-deaths.png)

![Two arenas where J600 dies and B50L05 lives: it leaves its dark plate for an older one, which is still dark](images/exp164-films-gamble.png)

**Lessons.** For a robot lying away from a plate with nothing to go for, the early look works (2000153). But most
robots it gets up are lying on a dark plate already, and for them it is a gamble. A plate's dark time is 600 to
1200 s, so a plate dark for 600 s has seldom relit; the plate the robot leaves may relight first; and the walk takes a
fifth of a battery that is already low. It lost 34 arenas that way and won 18.

**Decision** (by the plan's): J600 does not die less often, so it does not join the teacher. The films say why: the
plate it looked at was still dark, and the walk took the battery. The memory cannot learn of a relight sooner without
seeing the plate. What it can know is which plate is likelier to relight before the battery runs out, the walk
counted. So two ways remain, both for later: the early look only for a robot lying away from a plate (the 7 deaths it
saves without the gamble), and choosing the plate to wait at by its chance of relighting in time. exp166's R may
make the first moot: in its film it does not lie down away from a plate.

## 165. The newest teacher's pupil over 3 seeds and 6 hours (2026-12-21, done: 5 of 5; it copies its teacher)

**Question.** exp160's pupil UT (PWF8DKCRSMIFOD5KG35B50L05UT: the newest teacher B50L05's, with
`--skip-lying-motion`) dies as often as its teacher in flats 1, 3, 4 and 5 and gathers as much energy, but on one
seed. Neither J600 (exp164) nor R (exp166) joins the teacher, so this pupil stays the one to beat. Do seeds 2 and 3
copy the teacher as well, and does s1 keep up with it over the 20 cells, the judge?

**Seen before this plan** (19:52 on 21.12): exp160's Actual, exp163's s1 cells (exp159's pupil trails its teacher by
0.216 robust), exp164's Actual and exp166's deaths in 4 of its 6 flats (R dies 3.4 times as often); none of this
plan's runs.

**Setup.** `/tmp/x113/q165.sh` (q160.sh with the arm's letters J and R parsed): seeds 2 and 3 of the pupil distilled
as exp160's s1 (6 threads, 21600 s, `--skip-lying-motion`), each grafted (…UT), its distil_fit `--events --dock` in
each world (32 episodes, `runs/fit165-…-s<seed>-r<1|0>.txt`) and `spider.deaths` at k0 over 6 hours in flats 1, 3, 4
and 5 (`runs/exp165d`): s2 on pc1, s3 on the Mac, at pueue priority 2. s1's 20 cells (home and flats 1 to 9, k0 and
k0.5, 21600 s; `/tmp/x113/qcells.sh`) on pc2 at priority 1, after exp163's, to `runs/exp165`. Compared by arena with
the teacher's deaths (exp160's baseline) and cells (exp149's): `spider.deaths_compare`, `spider.paired --cells`. The
distils should end by about midnight, the deaths by about 03:00 and s1's cells by the morning.

**Expected** (the teacher in the 4 flats: robust 53 deaths, nominal 42; s1: 54 and 42), written at 19:52:

- Robust, the 3 seeds' mean is under 59 deaths (the teacher's and a tenth): 50 %.
- Nominal, the 3 seeds' mean is under 47 deaths: 50 %.
- Neither s2 nor s3 dies a fifth more often than the teacher in either world (robust over 63, nominal over 50): 55 %.
- The 3 seeds' mean energy, paired by arena with the teacher's over both worlds, is not below it by more than twice
  the error: 60 %.
- s1's 20 cells, paired with the teacher's: it trails by under 0.3 in each world (exp163's s1 trails its own teacher
  by 0.216 robust and 0.067 nominal): 55 %.

**Decision** (set now). If the first, second and fourth hold, UT is the newest teacher's pupil on 3 seeds: the
teacher's next change is weighed on the teacher first, and distilled (s1 and its cells, then seeds 2 and 3) only once
it gains. If a seed dies a fifth more often, its fits and films say what it learnt otherwise before anything else is
distilled. If s1's cells trail by more than 0.3, the flats past the 4 (home, 2, 6 to 9) say where.

**Actual** (seed 3's last deaths ended at 23:40 on the Mac, s1's cells at 23:22 on pc2; `spider.deaths_compare` over
flats 1, 3, 4 and 5, the 3 seeds also taken as one run; `spider.paired --cells`; `/tmp/x113/fig165.py`, new; written
at 23:46): all 5 items as expected. Robust, the seeds die 54 (s1), 63 (s2) and 55 (s3) times, a mean of 57.3 against the
teacher's 53 (item 1 ✓); nominal 42, 32 and 36, a mean of 36.7 against 42 (item 2 ✓). No seed dies a fifth more often
than the teacher, though s2's 63 robust deaths are on the line (item 3 ✓). The 3 seeds' energy, their mean in each
arena paired with the teacher's, is 0.262 ± 0.298 above it over both worlds (robust 0.014 ± 0.423, nominal
0.510 ± 0.419; seed by seed 0.146, 0.157 and 0.484 above; item 4 ✓). Over the 20 cells s1 trails the teacher (exp149's)
by 0.088 ± 0.149 robust, no cell won or lost, and leads it by 0.273 ± 0.137 nominal, 2 cells won and none lost (item 5
✓). It dies in 128 of the 640 robust k0 arenas (the teacher 129) and 78 nominal (77); its k0 deaths in flats 1, 3, 4
and 5 are its deaths run's, arena by arena.

![exp165: s1's cells against its teacher's, and the deaths by kind of the teacher and the 3 seeds in flats 1, 3, 4
and 5](images/exp165-actual.png)

The pupils die asleep where the teacher dies astray: robust, the teacher dies asleep 21 times and astray 29, the seeds
a mean 36 and 19 (s2 asleep 46). Their fits (`--events --dock`) agree on every seed: where the teacher gets up as a
charge stops, the pupil too at once in 0.997 to 1.000 of the times (s1 0.998), and it lies down where the teacher stays
up 2.3 to 3.9 times an episode, nearly all within 0.4 m of its plate.

**Lessons.** Distilled with `--skip-lying-motion`, B50L05's pupil copies its teacher on 3 seeds, in the deaths runs and
over the 20 cells, within the error: the distil no longer loses what the teacher has, so the teacher is what to mend.
The kind of death moves from astray to asleep: lying down by its plate where the teacher would walk on, the pupil skips
walks the teacher dies on and dies lying instead. The seeds spread by about 5 deaths around the teacher's 53 robust, so
one seed dying a tenth more or less than its teacher says little.

**Decision** (by the plan's): the first, second and fourth hold, so UT is the newest teacher's pupil on 3 seeds. The
teacher's next change is weighed on the teacher first and distilled only once it gains: Z60 (exp167) gained, its s1 is
distilled (exp169), and its seeds 2 and 3 and cells follow if that holds.

## 166. A teacher that walks to the frontier over any floor when none borders the free (2026-12-21, done: not joined)

**Question.** A probe of flat 1 (spider.deaths of the 64 arenas from 2000100 over 1500 s, with the frontier columns of
05833b8) found that each death asleep away from a plate, of exp159's pupil (4) and of exp147's teacher (2), came with
no frontier the way over the free floor reaches (`--frontier-free`), while one the way over any floor reaches was 1.0
to 4.5 m off. Knowing fewer than 3 plates, the teacher explores at any battery, but only while a frontier is sensed, so
it lay down for good with a room unexplored (exp159's films: "no frontier left"). The maps (figure) show two ways the
free floor gets walled in at a doorway: a band of cells looked at but unknown (blind: the look's rays went on past
walls mapped stray, as `--occlude-depth` and `--occlude-known` have them do), and blocks looked at enough to be closed
(UNLOOKED), whose last cells not looked at, across the doorway, are then no frontier. The newest teacher, B50L05, dies
asleep away from a plate 9 times in exp150's and exp160's 6 flats (5 nominal, 4 robust; lain down at 265 to 877 s,
dead by 1195 s), flat 1's arenas 2000138 and 2000153 among them. Does a teacher that, when the way over the free floor
reaches no frontier, walks to the one the way over any floor reaches die less often, and score no less?

![The frontier cut in flat 1: a blind band at a doorway (left), closed blocks at a doorway (right)](images/exp166-cut.png)

**Seen before this plan** (18:50 on 21.12): the probe's deaths and maps (runs/probe159b), exp150's and exp160's deaths
of B50L05 (the baseline); none of exp166's runs.

**Setup.** `--frontier-fallback` (15b2ef0; flags[16] 3, arm letter R): with `--frontier-free`, when the way over the
floor held free reaches no frontier, the frontier is the one cheapest to walk to over any cells the map does not hold
an obstacle (unknown ones at `--unknown-cost`), as without `--frontier-free`. Its risk: with closed blocks at the
doorway (the figure's right) that frontier is at an outer corner, not at the doorway, and the robot may walk there for
nothing.

Pilot: R (X0U3WF8DKCRMIFOD5KG35B50L05R) against B50L05 in 6 flats, home, 1, 3, 4, 5 and 8 (exp150's and exp160's runs
of B50L05, alike to the last digit in flats 1, 4 and 5): spider.deaths at k0, the 64 arenas from 2000100 over 21600 s
in both worlds, with exp150's arguments (`/tmp/x113/q164.sh`, R added), on the Mac, pc1 and pc2; the nominal film
(trace) of flat 1's arena 2000153 (1800 s); and the probe again with exp147's teacher and R, against probe159b's. In by
about 22:00.

**Expected** (B50L05 in the 6 flats: nominal 60 deaths of 384, 48 asleep and 12 astray; robust 80, 39 asleep, 37
astray, 2 stuck and 2 out of reach; 9 deaths asleep away from a plate, lain down farther than 0.3 m from one; mean
energy nominal 10.443, robust 9.423), written at 18:50:

- R's deaths asleep away from a plate fall from 9 to 4 or fewer: 60 %.
- R dies less often, both worlds together (fewer than 140 deaths): 50 %.
- Its deaths astray rise by 5 or fewer (from 49 to 54 or fewer): 55 %.
- Its energy, paired by arena (flat, world and seed), is not below B50L05's by more than twice the error: 75 %.
- In flat 1's arena 2000153 (nominal) it lives past 1195 s, where B50L05 died: 75 %.
- In the probe, exp147's teacher with R lives the 1500 s in both arenas it died in asleep with the frontier cut
  (nominal 2000138 and 2000153): 60 %.

**Decision** (set now). If its deaths away from a plate fall, it dies no more often and scores no less, R joins the
teacher (with J600 if exp164 passes it), and that teacher's pupil is distilled. If those deaths fall but its deaths
astray rise by more than 5, the fallback's frontier leads nowhere (outer corners): the closed block is fixed instead
(a cell not looked at in a closed block beside one in an open block stays frontier). If those deaths do not fall, the
film and the probe's maps say why.

**Actual** (the deaths ended by 20:27 on pc1 and pc2; `spider.deaths_compare`, `/tmp/x113/away166.py`, the films and
the probe; written at 20:30): 2 of the 6 items as expected. R dies asleep away from a plate 0 times against B50L05's
9 (item 1 ✓), but it dies 352 times against 140 (robust 196 against 80, nominal 156 against 60; item 2 ✗) and astray
87 times against 49 (item 3 ✗). Its energy, paired by arena, is 9.38 ± 0.40 below B50L05's (robust −9.22 ± 0.61,
nominal −9.54 ± 0.51; item 4 ✗). In flat 1's arena 2000153 it lives the film's 1800 s, with 7 dockings (item 5 ✓;
exp164's film figure). In the probe, exp147's teacher with R lives in 2000153, but in 2000138 it dies astray at 649 s
after walking 40 m for a frontier 4.6 m off over floor not held free (item 6 ✗; 5 deaths against probe159b's 6).

![exp166's deaths by kind: B50L05 and R in flats home, 1, 3, 4, 5 and 8](images/exp166-deaths.png)

R dies asleep 220 times against 87, always on a plate, and at all but 2 of them a frontier over the free floor was
still left. It dies in 220 arenas where B50L05 lives, and lives in 8 where B50L05 dies. Two films where it dies and
B50L05 lives the 3000 s (figure; nominal, flat 1's arena 2000120 and home's 2000100): it walks to frontiers B50L05 has
not got, ends up holding every plate it knows dark, lies down on one with 0.45 and 0.36 of its battery, and dies at 2537
and 2544 s, before the relights its memory expects (2806 and 2835 s).

![Two arenas where R dies and B50L05 lives: it walks to frontiers B50L05 has not got and lies down on a dark plate with
too little battery](images/exp166-films.png)

**Lessons.** The fallback does what it was for: no robot lies down away from a plate. But with it the frontier never
ends: over floor not held an obstacle one is nearly always left, so the robot never settles and spends its battery on
frontiers it cannot reach or that lead nowhere. A frontier is worth its walk only if the robot can spare the battery,
and neither R nor the teacher checks that. The deaths also gave the larger finding behind exp167: the teacher explores
only when it knows no lit plate. At J600's deaths asleep that knew fewer than every plate, a frontier over the free
floor was left in 25 of 31 (robust) and 29 of 35 (nominal), and at B50L05's in home and flat 1 (exp166f's frontier
columns) in 9 of 15; so most robots dying with few plates known were not walled in by the map, they did not go.

**Decision** (by the plan's): R dies far more often, so it does not join the teacher. Its deaths away from a plate fell
and its deaths astray rose by more than 5, so by the plan the closed block is to be fixed instead (a cell not looked at
in a closed block beside one in an open block stays frontier). That waits behind exp167, which aims at the larger
share: 107 of B50L05's 140 deaths knew fewer than every plate, 9 lay down away from one.

## 167. A teacher that explores fed while its battery spares the walk to a frontier (2026-12-21, done: dies less; joins)

**Question.** The teacher explores only when it knows no lit plate (`teach()` sets its roam only with no food sensed):
fed, and knowing one lit plate, it never looks for another. Most of B50L05's deaths knew few plates: of its 140 in
exp166d's 6 flats, 107 knew fewer than every plate (88 of them 3 or fewer, of 4 to 10), while at each death's time 62
to 65 % of the arenas still alive knew every plate (23 to 24 % of the dying). At J600's deaths asleep that knew fewer
than every plate (exp164, with the frontier columns), a frontier over the free floor was left in 25 of 31 (robust) and
29 of 35 (nominal): the map had not walled it off, the teacher had not gone. Does a teacher that explores fed, while
its battery reaches a frontier with some to spare, die less often, and score no less? (Issue
[40](https://github.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/issues/40)'s "explore whenever charged"; exp110's
teacher explored while fed only with no plate held lit, and lost energy once it knew the chargers.)

![B50L05's deaths in exp166d's 6 flats by whether it knew every plate; the plates unknown at them, by whether the floor
before their tags was held](images/exp167-known-b50l05.png)

**Seen before this plan** (20:16 on 21.12): B50L05's deaths and the plates they knew (exp166d), J600's frontier
columns (exp164); none of exp167's runs.

**Setup.** `--lit-explore BATTERY` (d400bb1; arm letter Z, Zn for 0.n): while a frontier is left that the battery
reaches with BATTERY to spare (fast_reflex.WALK seconds of lying a metre, as the crow flies), the senses do not show
the plates the memory holds lit. So the fed teacher explores (`--teach-explore-fed 0.5`), gets up from a plate when its
charge stops, and goes back to eat once its battery runs below that. Arms: Z60 (bold) and Z80 (mild) on B50L05
(X0U3WF8DKCRMIFOD5KG35B50L05Z60 and Z80) against B50L05 in the 6 flats, home, 1, 3, 4, 5 and 8 (exp166d's runs):
spider.deaths at k0, the 64 arenas from 2000100 over 21600 s in both worlds, with exp150's arguments
(`/tmp/x113/q164.sh`, Z added), on pc2; and each arm's nominal film of flat 1's arena 2000153 (1800 s), where B50L05
lay down at 378 s and died at 1195 s. The deaths by class and energy from `spider.deaths_compare`, the plates known
at them from `spider.deaths_known` (4dbdf4f). In by about 23:30.

**Expected** (B50L05: 140 deaths, 87 asleep and 49 astray; 107 knew fewer than every plate; mean energy nominal
10.443, robust 9.423), written at 20:16:

- Z60's deaths asleep fall by a quarter or more (from 87 to 65 or fewer): 50 %.
- Z60's deaths that knew fewer than every plate fall by a quarter or more (from 107 to 80 or fewer): 50 %.
- Z60 dies less often, both worlds together (fewer than 140 deaths): 50 %.
- Z60's deaths astray rise by 10 or fewer (from 49 to 59 or fewer): 60 %.
- Z60's energy, paired by arena (flat, world and seed), is not below B50L05's by more than twice the error: 65 %.
- Z80's deaths asleep lie between Z60's and B50L05's, both included: 60 %.
- In the film, Z60 lives past 1195 s: 60 %.

**Decision** (set now). If an arm dies less often, with fewer deaths asleep, and scores no less, it joins the teacher
(the one with fewer deaths if both do) and its pupil is distilled as exp165's (3 seeds, 6 hours). If deaths asleep fall
but deaths astray rise by more than 10, the spare does not cover the way back: it is to count the walk from the
frontier back to the nearest lit plate too. If deaths asleep do not fall, the films and the plates known at death say
why (no frontier left, none within the spare's reach, or the plates dark on the way back).

**Actual** (Z60's deaths ended by 21:25 on pc2, Z80's by 21:43; `spider.deaths_compare`, `spider.deaths_known` (with
aa16a5a's deaths asleep away from a plate and plates known where the other lives) and the films; written at 21:27, Z80's
last flats added at 21:44): 6 of the 7 items as expected. Z60 dies 98 times against B50L05's 140 (robust 66 against 80,
nominal 32 against 60; item 3 ✓), asleep 60 times against 87 (item 1 ✓) and astray 34 times against 49 (item 4 ✓). 83 of
its deaths knew fewer than every plate, against 107 (item 2 ✗: a fall of 22 %, not a quarter). Its energy, paired by
arena, is 0.60 ± 0.22 above B50L05's (robust +0.45 ± 0.31, nominal +0.75 ± 0.31; item 5 ✓). Z80's deaths asleep, 76, lie
between Z60's 60 and B50L05's 87 (item 6 ✓); it dies 127 times, nominal nearly as often as B50L05 (56 against 60), and
its energy is 0.38 ± 0.19 above B50L05's. In flat 1's arena 2000153 Z60 lives the film's 1800 s with 6 dockings, where
B50L05 and Z80 die at 1195 s (item 7 ✓).

![exp167's deaths by kind: B50L05, Z60 and Z80 in flats home, 1, 3, 4, 5 and 8](images/exp167-deaths.png)

How many plates the robot knows decides who lives. Z60 lives in 79 arenas where B50L05 dies, and there it knew more
plates by the time B50L05 died (nominal 4.68 against 3.78, more in 23 of 41 arenas and fewer in 3; robust 5.11 against
4.32, more in 18 of 38 and fewer in 2). It dies in 37 where B50L05 lives, and there it knew fewer by its own death
(nominal 3.15 against 6.15, robust 3.00 against 5.17: fewer in 29 of the 37, more in none); in 12 of them no frontier
was left. Of its 60 deaths asleep, 8 lay away from a plate, all with no frontier left (the closed block of issue
[58](https://github.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/issues/58)); 52 lay by a plate, 46 of them with a
frontier still left.

![The plates known at the deaths of B50L05 and Z60, and the plates unknown at them by whether the floor before their
tags was held](images/exp167-known.png)

The films of home's two nominal arenas where Z60 dies and B50L05 lives (2000105 and 2000161, 1400 s) show how a robot
comes to know too few. Z60 ate twice, explored fed, and by 485 and 415 s held both plates it knew dark and had no
frontier left: it lay down where it stood, 2.2 m from a plate in 2000105, with 0.36 and 0.45 of its battery and no aim,
because below three plates known its senses show no plate held dark (`--dark-fed 0.50 3`). It died at 1205 and 1293 s
(in 2000161 it got up at the end and fell 2.6 m short of a lit plate): its memory expected the first relight at 1527 and
1471 s, while plates it knew truly relit from 1090 and 875 s on, unseen as it lay. B50L05 knew 3 and 4 plates, walked to
a dark plate, lay down on it and waited there until it relit (1231 and 1374 s). Flat 1's 2000153 went the other way: Z60
found at 127 s a third plate that B50L05 and Z80 never found, and lived on the three in turn.

![Home's arenas 2000105 and 2000161: Z60 lies down with no aim and dies, B50L05 waits on a dark plate and lives
](images/exp167-films-home.png)

**Lessons.** Exploring fed, while the battery spares the walk to a frontier, is what the teacher lacked: Z60 dies 30 %
less often, fewer times both asleep and astray, and gathers more energy, because it knows more plates when they count.
The spare has to be bold: with 0.80 (Z80) the robot dies nominal nearly as often as B50L05 (56 against 60). Where Z60
dies and B50L05 lives, Z60 knew fewer plates, and in 12 of the 37 no frontier was left: the closed block cuts its
exploring short (exp168's Z60Y tests the mend), and with fewer than three plates known it has no dark plate to wait
on, so it lies down where it stands. Most of its deaths left (46 of 60 asleep) still lay by a plate with a frontier
left: it waited for a relight where another plate might have been found.

**Decision** (by the plan's): Z60 dies less often, with fewer deaths asleep, and scores more, so it joins the teacher
(Z80 dies more often than Z60). Its pupil is distilled (exp169): s1 and its cells first, then seeds 2 and 3, the order
exp165's Decision set for the teacher's next change. exp168 tests the closed block's mend on Z60 too. The dark plates
shown only from three known (`--dark-fed`'s count) are to be weighed next if exp168's Z60Y leaves robots lying down away
from a plate.

## 168. A frontier at the border of a closed block (2026-12-21, done: more die; not joined)

**Question.** The teacher's frontier is an unlooked cell in an open block (a block of 4 by 4 cells with fewer than half
of them unknown). A doorway seen half from its room fills its block with unknown cells, the block closes, and the room
behind it is walled off for good: with nothing left to look for and no lit plate known, the teacher lies down where it
stands. Of B50L05's 26 deaths asleep in home and flat 1 (exp166f, with the death snapshots), 7 had no frontier left
(5 of them away from a plate). Does a teacher that also takes a closed block's unlooked cells beside an open block for
frontier (issue [58](https://github.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/issues/58)) die less often?

![Three of B50L05's deaths with no frontier left (exp166f): the brain's map, its closed blocks, the true walls, and the
nearest frontier --frontier-border finds](images/exp168-plan.png)

**Seen before this plan** (20:53 on 21.12): the rule replayed on death snapshots (`/tmp/x113/probe58.py`, which sorts
each frontier found by the true walls into the robot's floor, a wall beside it, outside the flat or an enclosed
hollow): of B50L05's 7 deaths with no frontier left, all 7 gain one, none outside the flat (of the 5 away from a
plate: 3 on its floor, 2 on a wall beside it); of R's 190 in 6 flats (exp166d), 73 do (49 on its floor, 24 on a wall
beside it, none outside). exp167's Z60 deaths in home and 1 exist but are not seen.

**Setup.** `--frontier-border` (ea1d3df; arm letter Y): an unlooked cell in a closed block is frontier too when one of
its 4 neighbours lies in an open block; `spider.deaths` counts the frontier left at a death by the same rule.
Arms: B50L05Y against B50L05 (exp166d's runs; exp166f's re-run of home and 1 matches them in all 256 arenas), and
Z60Y against exp167's Z60, in the 6 flats home, 1, 3, 4, 5 and 8: spider.deaths at k0, the 64 arenas from 2000100
over 21600 s in both worlds, exp150's arguments (`/tmp/x113/q164.sh`, Y added), on pc2 at pueue priority 3 (the
first started at 20:53). And B50L05Y's nominal films of home's arena 2000113 and flat 1's 2000153 (1800 s, on the
Mac), where B50L05 lay down for good at 337 s and 378 s with no frontier left and died at 846 s and 1195 s. The deaths
by class and energy from `spider.deaths_compare`; in by about 01:00 on 22.12.

**Expected** (B50L05 in the 6 flats: 140 deaths, 87 asleep, 9 of them away from a plate, 49 astray; mean energy
nominal 10.443, robust 9.423), written at 20:53:

- B50L05Y's deaths asleep away from a plate fall from 9 to 4 or fewer: 55 %.
- Its deaths asleep fall by 7 or more (to 80 or fewer): 40 %.
- It dies no more often than B50L05 (140 deaths at most, both worlds together): 60 %.
- Its deaths astray rise by 10 or fewer (to 59 or fewer): 70 %.
- Its energy, paired by arena, is not below B50L05's by more than twice the error: 75 %.
- In home and 1, its deaths asleep with no frontier left (by its own rule) are 3 or fewer (B50L05's 7): 70 %.
- In both films it lives past B50L05's death (846 s and 1195 s): 55 %.
- Z60Y dies no more often than Z60, and no more often asleep away from a plate: 55 %.

**Decision** (set now). If B50L05Y's deaths asleep fall, it dies no more often and scores no less, `--frontier-border`
joins the teacher (with Z60 too if exp167 takes Z60 and Z60Y passes the last item), and the next pupil is distilled
from that teacher. If its deaths asleep away from a plate fall but its deaths astray rise by more than 10, the border
leads it onto walls (a third of R's new frontiers lay on a wall beside the floor): the frontier is then to be only
the border cells that a free cell borders. If its deaths do not change, the cut deaths are too few to matter (7 of 26
in home and 1), and the deaths asleep on a plate with a frontier left (19 of the 26) are Z60's to mend.

**Actual** (the last deaths ended at 22:30 on pc2; `spider.deaths_compare`, `spider.deaths_known` and the films;
B50L05's runs are exp166f's, which match exp166d's in all 768 arena-worlds and have the frontier columns; written at
22:45): 3 of the 8 items as expected. B50L05Y lies down away from a plate 2 times against B50L05's 9 (item 1 ✓) and dies
astray 51 times against 49 (item 4 ✓), but dies asleep 113 times against 87 (item 2 ✗) and 169 times in all against 140
(robust 99 against 80, nominal 70 against 60; item 3 ✗). Its energy, paired by arena, is 0.31 ± 0.24 below B50L05's
(robust 0.36 ± 0.33, nominal 0.25 ± 0.34 below), within twice the error (item 5 ✓). In home and 1, 4 of its deaths
asleep had no frontier left by its own rule, against 7 (item 6 ✗). In home's film (2000113) it dies at 1634 s, past
B50L05's 846 s, but in flat 1's (2000153) at 306 s, long before B50L05's 1195 s (item 7 ✗). Z60Y dies 111 times against
Z60's 98 (robust 75 against 66, nominal 36 against 32), though asleep away from a plate 2 times against 8 (item 8 ✗);
its energy is 0.05 ± 0.22 below Z60's.

![exp168's deaths by kind: B50L05, B50L05Y, Z60 and Z60Y in flats home, 1, 3, 4, 5 and 8](images/exp168-deaths.png)

The deaths the border adds lie by a plate with a frontier left: 105 of B50L05Y's against 71 of B50L05's, 57 of Z60Y's
against 46 of Z60's. Where B50L05Y dies and B50L05 lives (92 arena-worlds), it knew fewer plates by its death (robust
3.65 against 4.65, nominal 4.09 against 5.40; fewer in 53, more in 4); where B50L05 dies and it lives (63), more (5.10
against 3.40, 4.39 against 3.21). Taken for frontier all along, not only once the open blocks are looked at, the border
changes the whole run's exploring: which plates the robot finds, and when. Of the plates unknown at the deaths, as many
had their floor held as before (B50L05Y 34 and 35, robust and nominal, against 31 and 36).

Flat 1's film shows one way it finds fewer. Plate 1, the only one B50L05Y knew, went dark at 40 s. B50L05 walked into
the living room facing its west wall, saw plate 3's tag at 110 s from 1.9 m and docked at 123 s. B50L05Y went north
along that very wall, for the border places by it: from 54 to 60 s the tag lay in its camera's field but too slantwise
(64 to 75°, above 60°), from 61 to 63 s it was slanted less but out of the field (bearing 36 to 44°, the field's edge
36.5°), and at 64 s it turned east for the next border place. It passed 0.94 m from lit plate 3 unseen and died astray
at 306 s in the hall, having made 263 decisions for frontier places by then (23 of them in a wall or fixture), against
B50L05's 186 (4) in its first 306 s.

![Flat 1's arena 2000153: B50L05Y walks north along the wall that holds plate 3's tag and never sees it (the camera's
field at 56, 59 and 62 s); B50L05 faces the wall, sees the tag at 110 s and docks](images/exp168-film.png)

**Lessons.** The closed block's mend does what it aims at: robots with the border almost never lie down away from a
plate (B50L05Y 2 times against 9, Z60Y 2 against 8). But taken for frontier all along, the border's cells change the
whole run's exploring, and the robot dies more often (169 against 140; with Z60, 111 against 98), mostly asleep by a
plate with a frontier left, knowing fewer plates where the other lives. The border's cells lie along walls, and a robot
walking along a wall sees that wall's tags too slantwise: a frontier place is worth its walk for the view it gives of
the walls' tags, not for the cell itself. The deaths the closed block causes are few (8 of Z60's 98), so a mend is worth
only as much, and only if it changes nothing else.

**Decision** (by the plan's): B50L05Y dies more often, so `--frontier-border` does not join the teacher, nor does Z60Y.
The plan's other branches do not apply: its deaths astray rose by 2, not by more than 10, and its deaths changed. The
border could come back as a fallback, once no other frontier is left (as exp166's R, but over the closed blocks' border
only), with its places looked at face-on; it waits, as it could save at most 8 of Z60's 98 deaths. The larger share
comes first: Z60's 46 deaths asleep by a plate with a frontier left, and exp169's pupil. 

## 169. The pupil of the teacher that explores fed (2026-12-21, done: it copies its teacher)

**Question.** exp167's Z60 (B50L05 with `--lit-explore 0.60`) explores fed while its battery spares the walk to a
frontier: it dies 98 times against B50L05's 140 in the 6 flats and gathers more energy, so it joins the teacher. The
pupil's senses hide the lit plates by the same rule (the distil records `lit_explore` in the pupil's args.json, the
graft copies it, and its scores read it), so it sees what B50L05's pupil saw, only more often a frontier with no plate
shown while fed. Does Z60's pupil, distilled as exp160's s1, die as rarely as its teacher in flats 1, 3, 4 and 5, and
less often than B50L05's pupil UT?

**Seen before this plan** (21:31 on 21.12): exp167's Actual; the deaths of Z60, B50L05 and UT s1 in flats 1, 3, 4 and
5 (exp167, exp166d and exp160d); a 2-round smoke distil with Z60's flags on the Mac (it runs and records `lit_explore`
0.6); none of this plan's runs.

**Setup.** `/tmp/x113/q165.sh` with EXP=exp169, S=1, TAGS=U and ARM MIFOD5KG35B50L05Z60 on pc2 at pueue priority 4
(ahead of the cells queued there; tasks 2917 to 2924): the pupil PWF8DKCRSMIFOD5KG35B50L05Z60U-s1 distilled as
exp160's s1 (6 threads, 21600 s, `--skip-lying-motion`), grafted (…Z60UT-s1), its distil_fit `--events --dock` in
each world (`runs/fit169-…-r<1|0>.txt`) and `spider.deaths` at k0 over 6 hours in flats 1, 3, 4 and 5
(`runs/exp169d`). Compared by arena with Z60's deaths in exp167 and UT s1's in exp160 (`spider.deaths_compare`), the
plates known at the deaths with `spider.deaths_known`. The distil should end by about 00:30, the deaths by about 02:30.
Z60's own 20 cells over 6 hours (the teacher's, for the Decision's cells; none existed) were queued ahead at 23:50 with
`/tmp/x113/q164.sh cells` (exp149's score of the teacher with `--each` tables, to
`runs/exp169/exp169-X0U3WF8DKCR…Z60-…`): k0 on pc1 (tasks 83 to 92) and k0.5 on the Mac (1303 to 1312, after exp170's).

**Expected** (in flats 1, 3, 4 and 5: Z60 dies 45 times robust and 23 nominal, 64 of them knowing fewer than every
plate; UT s1 54 and 42, 82; Z60's energy over both worlds 0.64 ± 0.36 above UT s1's), written at 21:31:

- The pupil dies less often than UT s1, both worlds together (fewer than 96 deaths): 55 %.
- The pupil dies no more than a fifth more often than Z60 in each world (54 robust and 27 nominal or fewer): 35 %.
- Its energy, paired by arena with Z60's over both worlds, is not below it by more than twice the error: 45 %.
- Its fit (robust, pupil driving): where the teacher gets up as a charge stops, the pupil too at once in 0.95 or more
  (UT s1: 0.998): 70 %.
- Fewer of its deaths knew fewer than every plate than UT s1's (fewer than 82): 55 %.

**Decision** (set now). If the first two hold, Z60's pupil is the one to beat: seeds 2 and 3 and s1's 20 cells (with
the teacher's) follow. If it dies a fifth more often than its teacher, its fit and films say where it parts from it
(getting up fed, the walk to the frontier, or lying down short of its plate as exp162's pupil did) before more seeds.

**Actual** (the last deaths run ended at 03:56 on 22.12 on pc2; `/tmp/x113/an169.sh`: `spider.deaths_compare`,
`spider.deaths_known` and the fits; `/tmp/x113/fig169.py`; written at 04:02): all 5 items as expected. The pupil dies
41 times robust and 23 nominal, 64 in all against UT s1's 96 (item 1 ✓) and its teacher's 45 and 23 (item 2 ✓):
15, 11, 18 and 20 times in flats 1, 3, 4 and 5, Z60 12, 12, 17 and 27. Its energy, paired by arena with Z60's over both
worlds, is 0.229 ± 0.332 above it (item 3 ✓; robust 0.160 ± 0.463, nominal 0.299 ± 0.477), and 0.866 ± 0.344 above
UT s1's. Where the teacher gets up as a charge stops, the pupil too at once in 0.999 of the times (0.998 with
`--robust 0`; item 4 ✓). 59 of its deaths knew fewer than every plate, against UT s1's 82 (item 5 ✓).

![exp169: the deaths by kind of Z60, UT s1 and Z60's pupil in flats 1, 3, 4 and 5, and the pupils' energy paired by
arena with Z60's](images/exp169-actual.png)

The kind of death moves the other way from exp165's: robust, the pupil dies asleep 17 times (Z60 26) and astray 24
(Z60 18). Where Z60 dies and the pupil lives (24 robust, 19 nominal), Z60 died asleep in 32 of the 43, knowing 3.1 and
2.8 plates, the pupil by then 5.1 and 6.5: it had found more plates. Its 31 deaths astray: 19 woke with 0.06 to 0.36
of a battery, mostly on a dark plate, and died 2 to 12 m on the way to a lit plate they held; 8 woke with 0.53 to 0.86
and died exploring, 18 to 34 m on, with no plate held lit; 4 others. Z60's 24 split 12, 9 and 3, UT s1's 26 split 19,
4 and 3: both pupils set off low for a lit plate and die short of it 19 times, the teacher 12.

**Lessons.** Distilled as UT was, the pupil copies the teacher that explores fed, within the error, in deaths and
energy, and knows more plates by the end: the recipe carries a new teacher's behaviour without change. Both pupils die
more often than their teachers walking low for a lit plate (19 against 12). Lying on a plate, L05's senses show them a
lit plate only if the battery lasts its walk with 0.05 to spare, as they show the teacher; perhaps a pupil walks a
little less straight and spends that margin on the way. Where the pupils lose, it is on such margins.

**Decision** (by the plan's): the first two hold, so Z60's pupil is the one to beat. Its seeds 2 and 3 and s1's cells
were to follow, but the teacher has since become Z60U4P (exp170, which joined after this plan), and exp165 found the
seeds spread about 5 deaths around their teacher. So the order goes on with the newest teacher (exp165's: s1 and its
20 cells, then seeds 2 and 3): U4P's pupil, exp177. Z60's pupil, 64 deaths, is what U4P's has to beat.

## 170. Waking fed, knowing three plates, all dark (2026-12-21, done: exploring until four plates are known joins)

**Question.** Z60 (exp167) dies 98 times in the 6 flats, 60 of them asleep: 8 away from a plate, all with no frontier
left, and 52 by a plate, 46 of these with a frontier left, a median 2.9 m from where it lay (`spider.deaths_known`). At
the last wake before these 46 the nearest lit plate was a median 3.9 m away by the way, yet in 31 every lit plate was
one it had not found, and 24 of the 31 knew three plates, all dark. 29 of the 31 woke with half a battery or more
(median 0.69): knowing no lit plate it explores while fed (`--teach-explore-fed 0.50`); below half a battery the dark
plates are shown (`--dark-fed 0.50 3`), and it walks to one and lies down with a median 0.41 left (about 820 s), which
the plate's dark outlasts. In 10 a plate it knew was lit, but it woke with 0.23 to 0.42 and the plate it lay on ran dry
under it; in 5 no plate was lit. Three mends, each one change on Z60, and a diagnostic:

- **Z60P** adds `--dark-idle` (exp149): with no frontier left it is hungry, so the dark plates are shown and it waits
  by one rather than lying down where it stands (the 8 away from a plate).
- **Z50** explores fed down to 0.50 rather than 0.60 (`--lit-explore 0.50`), exp167's trend taken a step further
  (B50L05 dies 140 times, Z80 127, Z60 98). It acts only while a lit plate is known, so on the 31 only by finding the
  plates sooner.
- **Z60U4P** explores until four plates are known, at any battery, and shows the dark plates only then
  (`--teach-explore-until 4 --dark-fed 0.50 4`), with P so that no frontier left still shows them: the 24.
- **Z60 k1** knows every plate from the start (`--know-chargers 1`): how many of Z60's deaths come of plates not found.

![Z60's 46 deaths asleep by a plate with a frontier left: what was lit at its last wake, how far the frontier and the
nearest lit plate were, and the battery it woke with against the time it then lay](images/exp170-question.png)

**Seen before this plan** (23:03 on 21.12): exp167's Actual, Z60's deaths.tsv and plates.tsv in the 6 flats (the
figure), a smoke run of Z60U4P and Z50 in 2 arenas over 300 s (no deaths); none of this plan's runs.

**Setup.** `/tmp/x113/q164.sh deaths` with OUT=exp170 (the letter U sets `--teach-explore-until n` and
`--dark-fed 0.50 n`; KNOW=1 sets `--know-chargers 1`): `spider.deaths` over 6 hours in flats home, 1, 3, 4, 5 and 8,
both worlds, 4 threads a run (`runs/exp170/X0U3WF8DKCRMIFOD5KG35B50L05<arm>-<flat>-k0`, `-k1` for the diagnostic).
pc1 tasks 81 and 82 (Z60P in flats 5 and 4), the Mac 1297 to 1302 (Z60P in the other 4 flats, Z50 in flats 5 and 4),
pc2 2925 to 2940 (Z50 in the other 4 flats and Z60U4P at pueue priority 3, Z60 k1 at 2: behind exp169, ahead of the
cells). Compared by arena with Z60's runs in exp167 (`spider.deaths_compare`, energy paired by arena), the deaths
asleep away from or by a plate, and what was lit at the last wake, with `spider.deaths_known` (the latter since
5916f16). The runs should end by about 05:00 on 22.12.

**Expected** (Z60 in exp167: 98 deaths, 66 robust and 32 nominal; 60 asleep, 8 of them away from a plate and 46 by
one with a frontier left), written at 23:03:

- Z60P's deaths asleep away from a plate fall from 8 to 3 or fewer: 70 %.
- Z60P dies less often than Z60 (fewer than 98 deaths): 60 %.
- Z60P's energy, paired by arena with Z60's, is not below it by more than twice the error: 75 %.
- Z50 dies less often than Z60: 50 %.
- Z50's deaths asleep by a plate with a frontier left are fewer than 46: 40 %.
- Z50's energy, paired with Z60's, is above it: 50 %.
- Z60U4P's deaths asleep by a plate with a frontier left fall to 31 or fewer: 60 %.
- Z60U4P dies less often than Z60P: 35 %.
- Z60U4P's energy, paired with Z60P's, is not below it by more than twice the error: 40 %.
- Z60 knowing every plate dies fewer than 40 times: 50 %.

**Decision** (set now). An arm joins the teacher if it dies less often than Z60 and its energy, paired by arena, is
not below Z60's by more than twice the error; of those, the one dying least, a tie within 10 deaths going to the more
energy. If none does, Z60 stays. If Z50 joins and P helps too, Z50P follows. The diagnostic joins nothing: it bounds
what finding the plates sooner could save. If U4P trades deaths asleep for deaths astray, as exp152's V did, the next
try is lying down with more battery (`--dark-fed` above 0.50) rather than exploring more.

**Actual** (the last runs ended at 00:45 on 22.12, the Mac's Z50 in flats 5 and 4; `spider.deaths_compare` and
`spider.deaths_known`; written at 00:54): 8 of the 10 items as expected, all but Z50's two. Z60P lies down away from a
plate once against Z60's 8 (item 1 ✓), dies 97 times against 98 (65 robust, 32 nominal; item 2 ✓) and gathers as much
energy (+0.002 ± 0.034, paired by arena; item 3 ✓). Z50 dies 97 times too (64 and 33; item 4 ✓), but 49 of its deaths
lie by a plate with a frontier left (item 5 ✗), and its energy is 0.012 ± 0.219 below Z60's (item 6 ✗). Z60U4P dies 87
times (62 and 25), 20 of them asleep by a plate with a frontier left (item 7 ✓): fewer than Z60P (item 8 ✓), with
0.435 ± 0.114 more energy than Z60P (item 9 ✓) and 0.437 ± 0.118 more than Z60. Z60 knowing every plate dies 29 times
(24 and 5; item 10 ✓) and gathers 2.17 ± 0.20 more.

![exp170's deaths in flats home, 1, 3, 4, 5 and 8 by kind, those asleep split by where the robot lay and whether a
frontier was left, and the energy paired by arena with Z60's](images/exp170-actual.png)

What U4P saves and what it leaves. Its deaths asleep by a plate with a frontier left fall from 46 to 20, but those with
no frontier left rise from 6 to 28; its deaths astray stay at 34. Where Z60 dies and U4P lives (20 arena-worlds), U4P
knew 5.6 plates (robust) and 7.0 (nominal) by Z60's death, against Z60's 2.9; of the 9 where U4P dies and Z60 lives, 7
had no frontier left. Exploring until four plates are known finds more plates, but in 27 arena-worlds the frontier runs
out first: the robot has looked at all the floor it can reach and still does not know every plate (exp171).

P alone changes almost nothing: Z60P dies where Z60 dies but for one. Its 7 fewer deaths away from a plate turn into
deaths by one with no frontier left (14 against 6): it waits by a dark plate rather than where it stands, and the plate
does not relight in time. Z50 dies as often as Z60, but elsewhere: in 47 arena-worlds where Z60 lives, and it lives in
48 where Z60 dies. Where it lives and Z60 dies, it knew 5.5 plates (robust) by Z60's death against Z60's 3.1; where it
dies and Z60 lives, 2.9 against 5.4. Exploring fed down to 0.50 changes which plates are found first, and the plates
found decide who lives.

**Lessons.** Exploring until four plates are known saves deaths (87 against 98), gathers more energy and trades no
deaths asleep for deaths astray. What it leaves is a frontier that runs out before the plates are found: 28 of its 87
deaths lie by a dark plate with no frontier left, 27 of them in a flat with plates it does not know. Waiting by a dark
plate (P) only moves the deaths away from a plate to beside one. Exploring fed a little longer (Z50) shuffles who lives
without saving any: the plates found decide it. The plates not found cost up to 69 of Z60's 98 deaths.

**Decision** (by the plan's): Z60P, Z50 and Z60U4P each die less often than Z60, with energy not below it by more than
twice the error; Z60U4P dies least (87; Z60P and Z50 97, and with less energy either way), so U4 and P join the
teacher, which is now Z60U4P. Z50 does not join, so no Z50P. U4P traded no deaths asleep for deaths astray (34 and 34),
so lying down with more battery does not follow. Its 28 deaths with no frontier left go to exp171.

**Held-out check** (planned at 02:00 on 22.12, before any of its runs). U4P's flags were chosen in flats home, 1, 3, 4,
5 and 8; flats 2, 6, 7 and 9 never chose anything. Flat 2 has 3 plates, so U4's "until four are known" is never met
there: knowing no lit plate, U4P explores at any battery until no frontier is left. U4P's 20 cells (exp149's score: the
ten flats at k0 and k0.5, 64 arenas, 6 hours, `--each` tables; `/tmp/x113/q164.sh cells`, k0 on pc1 and k0.5 on the Mac
at priority 1, behind the running experiments; to
`runs/exp170/exp170-X0U3WF8DKCRMIFOD5KG35B50L05Z60U4P-<flat>-k<k>-s21600.tsv`) are paired arena by arena with Z60's
cells (exp169's) by `spider.paired --cells`. They are also the cells U4P's pupil will be paired with.

**Expected** (written at 02:00):

- Over the 20 cells U4P gathers more energy than Z60: 75 %; by more than twice the error: 50 %.
- Over the 8 held-out cells (flats 2, 6, 7 and 9) it gathers more: 60 %.
- In flat 2 at k0 it gathers less: 50 %.
- It gains more over Z60 at k0 than at k0.5 (knowing half the plates from the start, U4 is met sooner): 65 %.

**Decision** (set now). If U4P is not below Z60 by more than twice the error over the held-out cells, U4 stands and
these cells are the teacher's for its pupil. If it is below, or in flat 2 alone, "four" is fitted to the training flats:
the count to explore until becomes the flat's own (its plates, one per 12 m² of rooms) before the next teacher is
distilled.

Added at 05:26 on 22.12, before any of its results: U4P's and Z60's deaths in flat 2 at k0 over 6 hours
(`OUT=exp170h pc/teacher.sh deaths pc1`, tasks 122 and 123, to `runs/exp170h`), to say how U4P dies where four plates
are never known. Expected: U4P dies more often than Z60 there: 50 %; its extra deaths are astray: 60 %. Added at 05:40,
before any of their results: the same in flats 6, 7 and 9 (pc1, tasks 124 to 129; flat 7 moved at 05:58 to the idle
Mac, tasks 1341 and 1342), to say by what kind of death U4P gains or loses in the held-out flats.

**Held-out Actual** (the last cell ended at 05:55 on 22.12 on the Mac; `/tmp/x113/an170c.py` and `an170h.sh`): 5 of
the 7 items as expected. Over the 20 cells U4P gathers more than Z60, by more than twice the error: +0.151 ± 0.037 an
arena (items 1 and 2 ✓); beyond twice the error it wins 3 cells (flats 4 and 5 at k0, flat 6 at k0.5) and loses 2
(flat 7 at both k). Over the 8 held-out cells it gathers more, within the error: +0.029 ± 0.022 (item 3 ✓). In flat 2
at k0 it gathers less, within the error: −0.020 ± 0.026 (item 4 ✓ by the mean). Its gain at k0 is above its gain at
k0.5: +0.268 ± 0.071 against +0.034 ± 0.017 (item 5 ✓). In flat 2 the two die 6 times each (4 robust, 2 nominal), in
the same arena-worlds (items 6 and 7 ✗); robust, one of Z60's deaths asleep is U4P's astray.

![exp170's held-out check: U4P's energy paired by arena with Z60's in every flat at k0 and k0.5, robust and nominal,
the flats held out grey](images/exp170-heldout.png)

The plan's premise was wrong: every flat has at least `--foods` plates (4; `flat.chargers`), so flat 2 has 4, not the
3 its 33.5 m² of rooms give, and U4 is met in every flat. In six of the ten flats (home, 1, 2, 6, 8 and 9) four plates
are all the plates; flats 3 and 7 have 6, flat 4 has 7 and flat 5 has 10.

![exp170's deaths in flat 2 at k0 by kind, and U4P's energy paired by arena with Z60's](images/exp170h-2.png)

**Lessons.** U4P's gain comes from the flats that chose it, and most from flats 4 and 5 at k0 (+0.732 and +1.694), the
largest flats (7 and 10 plates), where the robot knows no plate at the start. In the held-out flats it is a tie but
for flat 7 (6 plates), which it loses at both k. A plan that rests on a flat's plates should count them in the world,
not from its rooms alone.

**Decision** (by the plan's): U4P is not below Z60 by more than twice the error over the held-out cells, nor in flat 2
alone, so U4 stands, the count stays four, and these cells are the teacher's for its pupil (exp177's and exp179's are
paired with them). Flat 7's loss goes to the deaths in flats 6, 7 and 9, added here when they end.

**Held-out deaths** (the last ended at 06:24 on 22.12 on the Mac; `FETCH=1 PNG=1 bash /tmp/x113/an170h.sh`; written at
06:41). Over the four held-out flats U4P dies 42 times and Z60 43 (robust 35 and 36, nominal 7 and 7), and its energy
is +0.015 ± 0.036 an arena above Z60's (both worlds). Robust, U4P dies asleep 15 times against 22, astray 18 against 13
and stuck 2 against 1. By flat, the deaths and the energy: flat 2 6 and 6, −0.020 ± 0.026; flat 6 11 and 12, +0.190 ±
0.112, of which +0.178 from the 3 arena-worlds where Z60 dies and U4P lives; flat 7 10 and 10, in the same arena-worlds
(U4P asleep 1, astray 7, stuck 2; Z60 4, 5 and 1), −0.092 ± 0.043; flat 9 15 and 15, −0.017 ± 0.070.

![exp170's deaths in the four held-out flats by kind, and U4P's energy paired by arena with
Z60's](images/exp170h-four.png)

Flat 7 is lost where both live: −0.091 of its −0.092 comes from the 118 arena-worlds where both live, and in only 19
of them U4P gathers more. The cells' `--each` tables hold the same arenas (seeds 2000100 to 2000163, the same energy in
each), so they tell where it went (`/tmp/x113/each_life.py`). Where both live, U4P takes 0.069 ± 0.060 battery less
from the plates an arena, spends 0.020 ± 0.018 more, pays 0.010 more for touching (4.2 s more awake and 0.06 more
blows), and the plates' store holds 0.063 ± 0.034 more when the 6 hours end (at k0.5 0.071 ± 0.035). Its meals, the
plates it eats from, its time awake and the floor it sees are the same as Z60's. So most of flat 7's loss is charge
left in the plates at the end, which the energy score counts as lost
([issue 54](https://github.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/issues/54)), not deaths nor exploring's
cost. Lesson: two runs that die alike may still differ in energy; where both live, the whole-life columns tell why.
Since 19b753f every row of `deaths.tsv` carries them (meals, metres walked and score's taken, spent, left, asleep,
seen, contact_awake and hits), and `spider.deaths_compare` prints their differences where both runs live.

## 171. A frontier renewed while the flat has plates the robot does not know (2026-12-22, done: it trades; not joined)

**Question.** Z60U4P, the teacher since exp170, dies 87 times in the 6 flats; 28 of these deaths lie asleep by a plate
with no frontier left, and in 27 of them the flat had plates it did not know (1 to 9). A block of 16 cells closes once
half its cells are looked at, and a cell counts as looked once a camera ray crosses it within 2 m, whereas a tag is read
only from 2 m or nearer, within the camera's field and at most 60° slantwise: the floor can all count as looked while
some tags were never faced. Since its last wake, a tag of a plate it did not know lay in the camera's sight in only 1
of the 28. `--frontier-renew GAP BATTERY` (66c0c70) forgets the floor looked at once no frontier is left, while the
robot knows fewer plates than its flat has and its battery is BATTERY or more, at most once every GAP seconds (the
first at any time); the frontier it then finds goes quiet once its battery falls below BATTERY or it knows every plate.
`--frontier-reopen` (9a07aeb) forgets only the blocks' counts: the floor looked at stays so, and the cells not looked
at in closed blocks, as along the walls where the camera's rays stopped, are frontier again. Does a frontier renewed
save these deaths, and at what cost elsewhere? Both are told how many plates the flat has, as an owner could tell the
robot how many chargers there are. Three arms on Z60U4P, each at most once every 30 minutes:

- **C30b0** forgets all the floor looked at, at any battery.
- **C30b0r** reopens the closed blocks, at any battery.
- **C30b30r** reopens them with 0.30 of a battery or more; below, it waits by a dark plate as before.

![U4P's 28 deaths asleep by a plate with no frontier left: the battery it lay down with (or charged to, lying) against
the time it lay down, with the arms' gates; and where it died, the way to the nearest frontier once the blocks' counts
are forgotten against the way to the nearest plate it did not know](images/exp171-plan.png)

**Seen before this plan** (00:54 on 22.12): exp170's Actual; U4P's deaths.tsv, plates.tsv and death snapshots in the 6
flats; films of the first design (`--frontier-renew 1800 0.60`) in flat 1's nominal arena 2000133 and home's 2000161,
and of C30b0 and C30b0r in home's 2000161; none of this plan's runs. Lying costs a battery in about 2000 s, so the time
it lay until its death gives the battery it lay down with, or charged to on a plate that relit: 0.30 or more in 15 of
the 27, 0.60 or more in 1 (the figure, left). The first design, gated at 0.60, renewed for neither film's robot, which
died as U4P's did (at 1019 s and 1156 s); C30b0 and C30b0r renewed at 414 s in home's (battery 0.45, knowing 2 of 4
plates), and the robot lived the film's hour. In all 28 snapshots a frontier lies 1.1 to 7.5 m away by the way once
the blocks' counts are forgotten, and 65 of the 66 plates it did not know have an open way over its own map, the
nearest 1.6 to 8.9 m away (the figure, right): its map walls off none but one.

**Setup.** `/tmp/x113/q164.sh deaths` with OUT=exp171 (the letter C30 sets `--frontier-renew 1800 B`, b0 and b30 the
battery B as 0 and 0.30, r `--frontier-reopen`): `spider.deaths` over 6 hours in flats home, 1, 3, 4, 5 and 8, both
worlds, k0, 4 threads a run (`runs/exp171/X0U3WF8DKCRMIFOD5KG35B50L05Z60U4P<arm>-<flat>-k0`), on pc2 at pueue
priority 3 (tasks 2941 to 2958: behind exp169's, ahead of exp156's cells). Compared by arena with Z60U4P's runs in
exp170 (`spider.deaths_compare`, energy paired by arena) and with `spider.deaths_known`. The runs should end by about
07:00.

**Expected** (Z60U4P in exp170: 87 deaths, 62 robust and 25 nominal; 28 asleep by a plate with no frontier left, 20
with one left, 34 astray), written at 00:54:

- C30b0r's deaths asleep by a plate with no frontier left fall from 28 to 14 or fewer: 55 %.
- C30b0r dies less often than Z60U4P (fewer than 87 deaths): 60 %.
- C30b0r dies in 15 or fewer arena-worlds where Z60U4P lives: 50 %.
- C30b0 dies more often than C30b0r: 60 %.
- C30b0 dies astray 39 times or more (5 above Z60U4P): 45 %.
- C30b30r dies astray less often than C30b0r: 60 %.
- C30b30r dies less often than Z60U4P: 50 %.
- The arm dying least gathers energy, paired by arena with Z60U4P's, not below it by more than twice the error: 70 %.

**Decision** (set now). An arm joins the teacher if it dies less often than Z60U4P and its energy, paired by arena, is
not below Z60U4P's by more than twice the error; of those, the one dying least, a tie within 10 deaths going to the more
energy. If none does and the renewal trades deaths asleep for deaths astray (its deaths with no frontier left fall, its
deaths astray rise about as much), the next try gates it by the way rather than by a fixed battery: renew only while
the battery spares the walk to the frontier and on to a plate. If its deaths with no frontier left do not fall, the
frontier is not what is missing, and the films of those deaths say what is.

**Actual** (the last runs ended at 02:18 on 22.12 on pc2; `/tmp/x113/an171.sh`: `spider.deaths_compare` and
`spider.deaths_known`; written at 02:26): 4 of the 8 items as expected. C30b0r's deaths asleep by a plate with no
frontier left fall from 28 to 1 (item 1 ✓), but it dies 94 times (66 robust, 28 nominal; item 2 ✗), 18 of them in
arena-worlds where Z60U4P lives (item 3 ✗). C30b0 dies 94 times too (64 and 30; item 4 ✗), 67 of them astray (item 5
✓). C30b30r dies astray 36 times against C30b0r's 64 (item 6 ✓), but 104 times in all (72 and 32; item 7 ✗). C30b0 and
C30b0r, dying least, gather 0.316 ± 0.089 and 0.407 ± 0.086 more energy than Z60U4P, paired by arena (item 8 ✓);
C30b30r 0.263 ± 0.077 more.

![exp171's deaths in flats home, 1, 3, 4, 5 and 8 split by what the renewal trades, the arena-worlds lived knowing every
plate, and the energy paired by arena with Z60U4P's](images/exp171-actual.png)

What the renewal trades. Renewed at any battery, the frontier saves nearly all the deaths it was aimed at (28 to 1),
and the robot lives knowing every plate in 671 (C30b0) and 662 (C30b0r) of the 768 arena-worlds, against Z60U4P's 591.
But its deaths astray while exploring rise from 17 to 47 and 46: making for no plate (its memory held none lit),
knowing fewer than four plates. 43 of C30b0r's 46 woke from a meal on the plate just emptied, with a median 0.84 of a
battery (Z60U4P's 17: 0.74), and walked a median 30 m for the frontier until the battery ran out, the nearest lit plate
(which it did not hold lit) a median 5.4 m away by the way from where it woke. Knowing fewer than four plates, the
teacher explores at any battery (U4): Z60U4P stopped once no frontier was left and lay down by its dark plate to wait,
but a renewed frontier does not run out. C30b0r lives in 11 arena-worlds where Z60U4P dies and dies in 18 where it
lives. Gated at 0.30 (C30b30r), the renewed frontier goes quiet before the battery runs out, so its deaths astray stay
at 36, but its deaths asleep rise from 49 to 64. Of the 22 where it dies asleep and Z60U4P lives, it woke with a median
0.63, was up a median 120 s, and lay down with about 0.26 (0 to 0.52; its time lying, at 2000 s a battery), by a dark
plate in 19. Both arms lose where the renewed frontier is followed with no plate held lit: if it finds nothing, the
battery spent on it is the one the walk back or the wait needed.

**Lessons.** A frontier renewed while plates are unknown finds them: the deaths it was aimed at go, 71 to 80 more
arena-worlds end knowing every plate, and the energy rises by 3.6 to 4.7 errors. But it kills about as many as it saves,
because the teacher's rules assumed a frontier that runs out: knowing fewer than four plates, it explores at any
battery, and a renewed frontier keeps it walking until it dies. A fixed battery gate stops those walks but spends the
battery a wait by a dark plate needs. The errand of a renewed frontier is a fed robot's, with a plate it holds lit to go
back to.

**Decision** (by the plan's): none dies less often than Z60U4P (94, 94 and 104 against 87), so none joins and Z60U4P
stays the teacher. C30b0r trades deaths asleep for deaths astray (28 to 1 with no frontier left; 34 to 64 astray), so
the next try gates the renewal by the way: the renewed frontier is followed only while the battery spares the walk to it
and on to the nearest plate held lit; with none held lit it goes quiet, and the robot waits by its plate as Z60U4P does
(exp175).

## 172. A dearer walk from a dark plate to a lit one (2026-12-22, done: they die lying instead; not joined)

**Question.** Of Z60U4P's 87 deaths in the 6 flats (exp170), 34 are astray, and in 13 of these it woke lying on a dark
plate and walked straight for a plate it held lit: 11 after their first 1000 s, with 0.18 to 0.37 of a battery, and 2
early (at 218 s and 366 s, with 0.36 and 0.42) that walked 14 and 16 m round walls their maps did not hold yet. All 13
died 0.2 to 4.0 m short of the plate, 56 to 133 s after waking. Lying on a plate, `--lit-afford 0.05` (exp148) does
not show a plate held lit whose walk (50 s of lying a metre as the crow flies, from exp142's walks) the battery does
not last with 0.05 to spare. These 13 walks spent 73 to 334 s of lying a straight metre gained, 92 the median (the
figure, right): they wound round furniture and walls, and home's two were 2.4 and 3.0 m straight but 7.4 and 7.8 m by
the way. `--lit-afford-price SECONDS` (f54665d) sets the price of a metre. Does a dearer price or a larger margin keep
the robot lying until its plate relights, and at what cost where the walk would have saved it? Three arms on Z60U4P:

- **L15**: 50 s a metre with 0.15 to spare; it would have stayed in 9 of the 13.
- **L25**: 50 s a metre with 0.25 to spare; in 12 of the 13.
- **L05p75**: 75 s a metre with 0.05 to spare; in 9 of the 13, and for walks under 8 m it goes with less than L15.

A control, L05p50, is Z60U4P through the new flag: in flat 8 it should repeat exp170's deaths.tsv to the byte.

![U4P's astray deaths that woke on a dark plate and made for a plate held lit: the battery at the wake against the
straight metres to the plate, with the arms' lines (below a line the arm stays); and the battery the 13 direct walks
spent a straight metre gained, in seconds of lying](images/exp172-plan.png)

**Seen before this plan** (01:12 on 22.12): exp170's Actual; U4P's deaths.tsv and death snapshots in the 6 flats; none
of this plan's runs, and no films of them. The snapshots hold a plate held dark with no relight time, so whether its
own plate would have relit in time is not known: had they stayed, the 11 late ones had 350 to 730 s of lying left at
the wake, and a plate that runs out relights 600 to 1200 s later (refilled to half its reserve at 1200 to 2400 s a
reserve), so staying saves only a robot whose plate had been dark a while. The 2 that explored before walking (woke
at 67 and 74 s with 0.89 and 0.91) are shown grey: no arm would have stopped them.

**Setup.** `/tmp/x113/q164.sh deaths` with OUT=exp172 (the letters Lnpm set `--lit-afford 0.n --lit-afford-price m`):
`spider.deaths` over 6 hours in flats home, 1, 3, 4, 5 and 8, both worlds, k0, 4 threads a run
(`runs/exp172/X0U3WF8DKCRMIFOD5KG35B50<arm>Z60U4P-<flat>-k0`), at pueue priority 3: flats 1, 4 and 5 on pc1 (tasks 93
to 101), home, 3 and 8 on the Mac (1313 to 1321), and the control on pc2 (2959), where exp170's Z60U4P ran, so that no
two machines' arithmetic can differ. Compared by arena with Z60U4P's runs in exp170 (`spider.deaths_compare`, energy
paired by arena) and by the deaths' classes. The arms' runs should end by about 05:00, the control by about 08:00.

**Expected** (Z60U4P in exp170: 87 deaths, 62 robust and 25 nominal; 34 astray, 13 of them walking straight from a
dark plate to a lit one; 49 asleep), written at 01:12:

- The control repeats exp170's Z60U4P deaths.tsv in flat 8 to the byte: 85 %.
- L25 dies astray 26 or fewer times (8 fewer than Z60U4P): 55 %.
- L15 and L05p75 each die astray less often than Z60U4P (fewer than 34): 60 %.
- L25 dies asleep more often than Z60U4P (more than 49): 65 %.
- Of the 12 arena-worlds where L25 would have stayed, L25 lives the 6 hours in 6 or more: 45 %.
- At least one arm dies less often than Z60U4P (fewer than 87 deaths): 55 %.
- L05p75 dies less often than Z60U4P: 50 %.
- The arm dying least gathers energy, paired by arena with Z60U4P's, not below it by more than twice the error: 70 %.

**Decision** (set now). If the control differs from exp170, the arms are compared with Z60U4P run again at this commit
rather than with exp170. An arm joins the teacher if it dies less often than Z60U4P and its energy, paired by arena, is
not below Z60U4P's by more than twice the error; of those, the one dying least, a tie within 10 deaths going to the
more energy. If an arm of exp171 joins too, the two are run together next, as they mend different deaths (asleep with
no frontier left, astray). If the arms' deaths astray fall but their deaths asleep rise about as much, its plate did
not relight in time, and the next try weighs the walk against the wait: stay while the battery lasts the relight the
memory expects, else walk. If their deaths astray do not fall, films of those deaths say why.

**Actual** (the control's run had ended by 02:12 on pc2, the arms' last at 03:28 on pc1; `/tmp/x113/an172.sh` at
03:30: `spider.deaths_compare` and `spider.deaths_known` against exp170's Z60U4P, and `/tmp/x113/walks172.py` for the
13 walks): 4 of 8 items as expected. The control repeats exp170's Z60U4P in flat 8 to the byte, deaths.tsv and
plates.tsv (item 1 ✓). Each arm dies astray less often, L15 24 times, L25 23 and L05p75 26 against 34 (items 2 and 3
✓), and on a direct walk from a dark plate to one held lit 3, 2 and 5 times against 13. But each dies asleep more
often, 80, 163 and 68 times against 49 (item 4 ✓), so each dies more often in all: L15 108 times, L25 188 and L05p75
97 against 87 (items 6 and 7 ✗). L05p75, dying least, gathers 0.131 ± 0.056 less energy paired by arena, below by more
than twice the error (item 8 ✗); L15 0.334 ± 0.085 less and L25 1.323 ± 0.150. Of the 12 arena-worlds where L25's
margin keeps the robot lying, it lives the 6 hours in 1 (home, robust, 2000161): 10 die asleep by their plate with a
frontier left, one later on another walk (item 5 ✗). Where Z60U4P lives, the arms die asleep in 23 arena-worlds (L15),
102 (L25) and 10 (L05p75); where it dies, they live in 2, 1 and 0. The memory holds a plate that runs out under the
robot dark for 1200 s (exp93-memory's forgetting: 889 s, times e^0.3 for the miss), the world's longest dark time;
the 13 had 350 to 844 s of lying left.

![exp172: the deaths by kind in the 6 flats over 6 hours, robust and nominal, of Z60U4P (exp170) and the three arms,
and each arm's energy paired by arena with Z60U4P's (bars: twice the error)](images/exp172-deaths.png)

**Lessons.** Priced dearer, the walk from a dark plate to one held lit is given up far more often where it would have
saved the robot than where it kills it: Z60U4P's walk is mostly right. Where it died walking, lying on is no better:
its plate relights too late, and the memory, holding a plate dark for the world's longest dark time, cannot tell the
few that relight in time. No price on the walk mends these 13 deaths; knowing a plate held lit nearer might (exp173's
tags).

**Decision** (by the plan's). The control repeats exp170, so the arms stand against exp170's Z60U4P. None dies less
often, so none joins and `--lit-afford-price` stays off; no arm of exp171 joined either, so nothing is combined. The
deaths astray fell but those asleep rose more: the plate did not relight in time. The try the plan names next, lying
on while the battery lasts the relight the memory expects, is not run: the memory expects 1200 s, which none of the
13 robots' battery lasted, so each would walk as Z60U4P does, and lying on saved 1 of L25's 12.

## 173. Reading the tags farther or more slantwise (2026-12-22, done: reading both wider saves 40 of 87 deaths)

**Question.** The camera reads a tag within 2 m and at most 60° off its face: an assumption (Flat-world's table), not
measured with these tags, and the robot holds its detector to it (`robot/live_brain.py`). At 640 × 480 px across the
73° field, a 16 cm tag is about 35 px wide at 2 m and 23 px at 3 m, half as wide 60° off its face and a quarter 75°
off. The drift session (12.12) read the kit's 3.5 cm tag to about 0.8 m with the frames as taken (`tag_camera.py`'s
note): by the tag's size in the image, a 16 cm one to about 3.7 m head-on; how far off its face, nobody has measured
(added at 01:36, before any of this plan's runs ended). The same detector on frames drawn by the pinhole camera reads
a 16 cm tag to 3-3.5 m at 60° and now and then to 1.5-2.5 m at 75° if the image is sharp, but to 1.5 m at 60° and
under 1 m at 75° with 1.5 px of blur ([Tags session](Robot-sessions), prepared to measure it; added at 01:46, before
any of this plan's runs ended). Plates not found decide most of the teacher's deaths: Z60
knowing every plate from the start dies 29 times against 98 (exp170). Of Z60U4P's 87 deaths in the 6 flats (exp170),
71 come with plates it did not know (the figure, right): in 39 its map held the floor before such a plate's tag as
looked at (`floor_at`), so its frontier no longer led there, and in 32 it had never looked at their floor. How many
would reading the tags farther or more slantwise save? A diagnostic on Z60U4P, joining nothing, with
`SPIDER_TAG_REACH` (m) and `SPIDER_TAG_SLANT` (degrees; 8303d23). The arenas' tags are placed by the assumed 2 m and
60°, and the frontier's look and the camera's walls go out to the assumed 2 m all the same, so only the reading
changes:

- **r3**: within 3 m, at most 60° off (9.4 m² of floor before a tag, against 4.2): short of what the drift session's
  note gives head-on, or a 24 cm tag if a 16 cm one reads to 2 m only.
- **s75**: within 2 m, at most 75° off (5.2 m²): a tag on each face of a wedge turned 15° from the wall either way.
- **r3s75**: both (11.8 m²).

![Where the camera reads a tag from in each arm, and Z60U4P's 87 deaths in exp170 by what it had seen of the plates it
did not know](images/exp173-plan.png)

**Seen before this plan** (01:33 on 22.12): exp170's Actual; Z60U4P's deaths.tsv and plates.tsv in the 6 flats (the
figure, right); a smoke run of Z60U4P in flat 5's first 3 arenas, both worlds, over 1800 s, 1 thread: at the defaults
byte for byte as at f54665d (2 deaths), with r3s75 none, each plate's way the same and the plates known earlier. None
of this plan's runs.

**Setup.** `/tmp/x113/q164.sh deaths` with OUT=exp173 and TAGS=r3, s75 or r3s75 (setting `SPIDER_TAG_REACH` and
`SPIDER_TAG_SLANT`): `spider.deaths` over 6 hours in flats home, 1, 3, 4, 5 and 8, both worlds, k0, 4 threads a run
(`runs/exp173/X0U3WF8DKCRMIFOD5KG35B50L05Z60U4P-<flat>-k0-<arm>`), at pueue priority 2 (behind exp169, exp171 and
exp172, ahead of the cells): flats 1, 3, 4 and 5 on pc2 (tasks 2960 to 2971), home and 8 on the Mac (1322 to 1327).
Compared by arena with Z60U4P's runs in exp170 (`spider.deaths_compare`, energy paired by arena), by the deaths'
classes and by the plates known (`spider.deaths_known`). The runs should end by about 06:00.

**Expected** (Z60U4P in exp170: 87 deaths, 62 robust and 25 nominal; 71 with plates it did not know, 39 of them with
such a plate's floor looked at), written at 01:33:

- r3 dies less often than Z60U4P (fewer than 87 deaths): 75 %.
- s75 dies less often than Z60U4P: 65 %.
- r3 dies less often than s75: 60 %.
- r3s75 dies 72 times or fewer (15 fewer than Z60U4P): 60 %.
- r3s75's deaths with plates it does not know fall from 71 to 50 or fewer: 55 %.
- Of the 39 arena-worlds where Z60U4P died having looked at an unknown plate's floor, r3s75 lives the 6 hours in 15
  or more: 50 %.
- r3s75's energy, paired by arena with Z60U4P's, is above it by more than twice the error: 75 %.

**Decision** (set now). The diagnostic joins nothing: how far the camera reads is the world's, not the brain's. If
r3s75 dies 72 times or fewer, the reading matters as much as a mend of the teacher: the next robot session measures
it (a tag on a wall, the robot standing and walking 1 to 4 m from it, 0° to 75° off its face), and the world takes the
measured reading in place of the assumption. If the measured reading is no wider than the assumption, whichever of r3
and s75 saves more says which change to the flat to propose: bigger tags (r3) or tags on wedges (s75). If r3s75 dies
73 times or more, the plates go unfound because the frontier does not lead near them rather than because their tags
are misread: the measuring waits, and the frontier's mends (exp171) go on.

**Actual** (the last run ended at 04:04 on 22.12 on the Mac; `/tmp/x113/an173.sh`:
`spider.deaths_compare`, `spider.deaths_known` and `/tmp/x113/an173.py`; `/tmp/x113/astray173.py`;
`/tmp/x113/fig173.py`; written at 04:08): 6 of the 7 items as expected. In the six flats r3 dies 73 times (51 robust,
22 nominal; item 1 ✓), s75 64 (46 and 18; item 2 ✓) and r3s75 47 (32 and 15; item 4 ✓), against Z60U4P's 87 (62 and
25): reading farther saves fewer than reading more slantwise (item 3 ✗). Paired by arena with Z60U4P's over both
worlds, the energy is 0.513 ± 0.148 above it with r3, 0.709 ± 0.142 with s75 and 1.095 ± 0.159 with r3s75 (item 7 ✓).
r3s75's deaths with plates it did not know fall from 71 to 28 (item 5 ✓), and of the 39 arena-worlds where Z60U4P died
having looked at an unknown plate's floor, it lives the 6 hours in 30 (item 6 ✓; r3 in 21, s75 in 23).

![exp173: the deaths by kind and the energy paired by arena with Z60U4P's (top); the deaths by what each knew of the
plates as it died, and where Z60U4P died, how often each arm lives (bottom)](images/exp173-actual.png)

Where Z60U4P had never looked at an unknown plate's floor (32 deaths), r3 and s75 live in 6 each and r3s75 in 14;
where it knew every plate (16), in 3, 0 and 4. The arms die where Z60U4P lives 16 times (r3; 7 knowing every plate),
6 (s75) and 8 (r3s75; 5 knowing every plate). Where Z60U4P dies and r3s75 lives (32 robust, 16 nominal), Z60U4P knew
2.97 and 3.19 plates by then, r3s75 4.78 and 5.88. Both kinds of death fall with r3s75: asleep from 49 to 22, astray
from 34 to 22. r3 trades them (asleep 34, astray 36), s75 cuts both (35 and 26). Of Z60U4P's 17 deaths astray making
for no plate, r3 lives in 6, s75 in 7 and r3s75 in 9. Its deaths asleep by a plate with a frontier left and every lit
plate unknown fall from 10 to 1.

**Lessons.** How far and how slantwise the camera reads decides more deaths than any mend of the teacher so far:
reading both wider saves 40 of Z60U4P's 87 deaths, where exploring fed and until four plates are known saved 53 of
B50L05's 140 between them. Knowing every plate from the start, Z60 dies 29 times (exp170). The plates go unfound
mostly because their tags go unread from where the robot looked, not because the frontier keeps away: where it had
looked at an unknown plate's floor, r3s75 lives in 30 of 39. Slant counts for more than reach: s75 adds 1 m² of
floor before a tag where r3 adds 5.2 m², yet saves more (23 deaths against 14); a robot walking along a wall sees its
tags slantwise (exp168's note). The world's assumed 2 m and 60° is thus one of the largest unknowns: every mend of the
teacher is weighed in it.

**Decision** (by the plan's): r3s75 dies 47 times, 72 or fewer, so the next robot session measures the reading: the
[Tags session](Robot-sessions#tags-session-how-far-and-how-slantwise-the-camera-reads-a-tag-prepared-2026-12-22)
(`session.py --tags`, about 12 minutes, a 16 cm tag on a wall and a tape), and the world takes the measured reading in
place of the assumption; the teacher's baselines are run again in it. If the measured reading is no wider than the
assumption, s75 saves more than r3 (64 deaths against 73, its energy 0.709 against 0.513 above Z60U4P's), so the
change to the flat to propose is tags on wedges, turned 15° from the wall either way. Until the session the teacher's
mends go on in the assumed world.

## 174. Exploring until every plate is known (2026-12-22, done: the waits' deaths go, more die exploring)

**Question.** Z60U4P (exp170) explores, hungry, until it knows four plates (`--teach-explore-until 4 --dark-fed 0.50
4`): then, below half a battery with no plate it knows lit, it walks to the nearest plate it holds dark and waits there
for the relight. Home and flats 1 and 8 have four plates, but flats 3, 4 and 5 have 6, 7 and 10 (one per 12 m² of
rooms; the figure, left). There U4P dies 45 times of its 87 (33 robust, 12 nominal): 19 astray, 3 stuck, 9 asleep with
no frontier left and 14 asleep by a plate with a frontier left (the figure, right; `spider.deaths_known`). In 10 of the
14 every plate lit at its last wake was one it had not found, and it knew 4 plates (9) or 5 (1): it waited by a dark
plate that did not relight in time while lit ones were still to be found. Would it live if it explored until it knew
every plate? A diagnostic, as the robot cannot know how many plates a flat has unless its owner tells it:

- **UN**: U4P exploring until it knows the flat's N plates (`--teach-explore-until N --dark-fed 0.50 N`): U6P in
  flat 3, U7P in flat 4 and U10P in flat 5. In home and flats 1 and 8, N is 4: UN is U4P there, and exp170's runs
  stand for it. Below half a battery, knowing fewer than N plates and none lit, it explores rather than waits, at any
  battery: it may die exploring (astray) where U4P died waiting (asleep).

![Plates in each flat against U4P's four, and U4P's 45 deaths in flats 3, 4 and 5 by kind, those asleep by a plate
with a frontier left split by what was lit at its last wake](images/exp174-plan.png)

**Seen before this plan** (02:13 on 22.12): exp170's Actual; U4P's deaths.tsv and plates.tsv in flats 3, 4 and 5 (the
figure); the plates in each flat (`flat.chargers`); a smoke run of U4P and U10P in flat 5's first 3 arenas, both
worlds, over 1800 s, 1 thread: the same death astray in one arena (before it knew four plates), and in another U4P
dies asleep knowing 5 plates where U10P lives knowing 9. None of this plan's runs.

**Setup.** `/tmp/x113/q164.sh deaths` with OUT=exp174: `spider.deaths` over 6 hours in flats 3, 4 and 5, both worlds,
k0, 4 threads a run (`runs/exp174/X0U3WF8DKCRMIFOD5KG35B50L05Z60U<N>P-<flat>-k0`), pc2 tasks 2972 to 2974 at pueue
priority 2 (behind exp169's graft and deaths, after exp173). Compared by arena with U4P's runs in exp170 in the same
flats (`spider.deaths_compare`, energy paired by arena; `spider.deaths_known`). The runs should end by about 06:00.

**Expected** (U4P in flats 3, 4 and 5: 45 deaths, 33 robust and 12 nominal; 19 astray, 3 stuck, 23 asleep, 9 of them
with no frontier left and 14 by a plate with one left, 10 of these with every lit plate unknown; it lives the 6 hours
in 339 of the 384 arena-worlds, knowing every plate in 280), written at 02:14:

- UN's deaths asleep by a plate with a frontier left and every lit plate unknown fall from 10 to 4 or fewer: 60 %.
- UN dies astray more than 19 times: 55 %.
- UN dies less often than U4P (fewer than 45 deaths): 50 %.
- UN dies 40 times or fewer: 35 %.
- UN's energy, paired by arena with U4P's, is above it: 55 %; by more than twice the error: 25 %.
- UN lives the 6 hours knowing every plate in more arena-worlds than U4P (more than 280): 70 %.

**Decision** (set now). The diagnostic joins nothing by itself: how many plates a flat has is the owner's to tell. If
UN dies 40 times or fewer and its energy, paired by arena, is not below U4P's by more than twice the error, the report
asks whether the robot may be told its flat's plate count; if it may, the teacher explores until it knows them all,
and its pupil senses the plates known over the count (`KNOWN_SCALE`, now four) before the next distil. If UN's deaths
astray rise by at least as many as its deaths asleep fall, the next try explores until the count only above a battery
floor (`--teach-explore X`: below X the dark plates are shown whatever it knows). Otherwise four stays, and the count
is not asked for.

**Actual** (the last run ended at 03:33 on 22.12 on pc2; `/tmp/x113/an174.sh`: `spider.deaths_compare` and
`spider.deaths_known`; written at 03:45): 3 of the 7 items as expected. UN's deaths asleep by a plate with a frontier
left and every lit plate unknown fall from 10 to 0 (item 1 ✓), and so do all 14 of its deaths asleep with a frontier
left; but it dies astray 33 times against U4P's 19 (item 2 ✓), and 50 times in all against 45 (35 robust and 15
nominal; items 3 and 4 ✗): 14 against 12 in flat 3, 18 against 14 in flat 4 and 18 against 19 in flat 5. Its energy,
paired by arena, is 0.126 ± 0.201 below U4P's (items 5 and 6 ✗). It lives the 6 hours knowing every plate in 281
arena-worlds against 280 (item 7 ✓, by one).

![exp174's deaths in flats 3, 4 and 5 by kind, U4P's and UN's, and UN's energy paired by arena with
U4P's](images/exp174-deaths.png)

What the count trades. Where U4P dies and UN lives (8 arena-worlds), U4P died asleep by a plate with a frontier left,
knowing 4.1 plates on average, and UN knew 7.6 by then: exploring on below half a battery, it found the lit plates U4P
waited without. Where UN dies and U4P lives (13: 8 astray, 4 asleep, 1 stuck), UN knew 5.2 plates and U4P 4.8. The 8
astray woke on a dark plate, 7 of them with 0.70 to 1.00 of a battery and one with 0.35, knew 4 to 6 of the flat's 7
or 10 plates, and walked 14 to 45 m (median 30) for the frontier until the battery ran out, 111 to 319 s after waking;
3 were by then making for a lit plate found too late. U4P, knowing four, stops exploring below half a battery to wait
by a dark plate; there it lived. UN's 14 deaths asleep all came with no frontier left and fewer than every plate
known. (`/tmp/x113/astray174.py` lists the deaths astray.)

**Lessons.** Exploring on below half a battery finds the lit plates a wait by a dark plate misses, but spends the
battery the wait needs: in flats of 6 to 10 plates the walks that find nothing kill more than the waits did, and the
energy does not rise. Knowing how many plates are missing tells the robot neither where they are nor whether its
battery lasts to find them; U4P's four is as good a stop as the flat's own count.

**Decision** (by the plan's): UN dies 50 times, more than 40, so the count is not asked for on this ground. Its deaths
astray rise by 14 (19 to 33) and its deaths asleep fall by 9 (23 to 14), so the next try explores until the count only
above a battery floor (`--teach-explore X`): exp176.

## 175. The renewed frontier only with a plate to go back to (2026-12-22, done: the same deaths, more energy)

**Question.** exp171's renewal (`--frontier-renew 1800 0 --frontier-reopen`, C30b0r) shows the frontier again while the
flat has plates the robot does not know. With it, the deaths asleep with no plate held lit as the robot died fell from
Z60U4P's 22 to 3, but those astray with none held lit rose from 17 to 46 (the figure): 43 of the 46 woke from a meal on
the plate just emptied and, knowing fewer than four plates, followed the renewed frontier with nothing lit to go back to
until the battery ran out. Would the renewal save lives if the renewed frontier were followed only with a plate to go
back to? `--frontier-renew-way S` (2f13d5e; flags[40], arm letter w): the frontier left since the floor was forgotten
goes quiet unless the battery spares the walk to it, the walk on from it to the nearest plate held lit (as the crow
flies, 50 s of lying a metre) and S of a battery; with none held lit it is quiet, and the robot waits by its plate as
Z60U4P does. Until the floor is first forgotten, the frontier is not gated. Three arms on Z60U4P:

- **C30b0rw05**: C30b0r gated with 0.05 of a battery to spare. With a plate held lit, Z60's `--lit-explore 0.60` already
  shows the frontier only while the battery spares the walk to it and 0.60, so this gate binds first only when the plate
  lies more than about 22 m beyond the frontier ((0.60 − 0.05) of a battery at 40 m a battery): it acts mainly with none
  held lit.
- **C10b0rw05**: the same, renewed every 10 minutes rather than 30.
- **C30b0rw50**: 0.50 to spare: it binds before `--lit-explore` once the plate lies more than about 4 m beyond the
  frontier, so the renewed frontier is followed only near a plate held lit.

![Deaths in flats home, 1, 3, 4, 5 and 8 by kind and by whether the memory held a plate lit as the robot died: Z60U4P
and exp171's arms](images/exp175-plan.png)

**Seen before this plan** (02:51 on 22.12): exp171's Actual and its deaths.tsv split by whether the memory held a plate
lit as the robot died (the figure; deaths.tsv's goal); the gate's unit test (tests/test_brains.py: quiet with none held
lit, shown with one, the battery's threshold to 0.005); a check that the flag reaches the reflex from the command line
(`planner2d.settings` keeps it, `make_reflex` passes it on); smoke runs in flat 1's arenas 117 and 133, both worlds,
over 1800 s, 1 thread (pc2 tasks 2975 to 2978): in arena 117 C30b0r and C30b0rw05 both live; in arena 133 C30b0r dies
astray in both worlds (at 626 s and 646 s), having woken on its plate, dark then, with 0.93 and 0.73 of a battery, and
walked 36 m and 24 m; C30b0rw05's run there had not ended. None of this plan's runs.

**Setup.** `/tmp/x113/q164.sh deaths` with OUT=exp175 (letters C30b0rw05, C10b0rw05 and C30b0rw50 on
`MIFOD5KG35B50L05Z60U4P`): `spider.deaths` over 6 hours in flats home, 1, 3, 4, 5 and 8, both worlds, k0, 4 threads a
run (`runs/exp175/X0U3WF8DKCRMIFOD5KG35B50L05Z60U4P<arm>-<flat>-k0`), pc2 tasks 2979 to 2996 at pueue priority 3 (behind
exp169's tasks at 4, before exp156's cells at 0). Compared by arena with exp170's Z60U4P and exp171's C30b0r
(`spider.deaths_compare`, energy paired by arena; `spider.deaths_known`; the deaths split as in the figure:
`/tmp/x113/an175.sh`). The runs should end by about 09:00.

**Expected** (Z60U4P: 87 deaths, 34 astray and 49 asleep; with no plate held lit as it died, 17 astray and 22 asleep; it
lives the 6 hours knowing every plate in 591 of the 768 arena-worlds. C30b0r: 94 deaths; with none held lit, 46 astray
and 3 asleep; 662 arena-worlds knowing every plate; energy 0.407 ± 0.086 above Z60U4P's, paired by arena), written at
02:51:

- C30b0rw05 dies astray with no plate held lit 22 times or fewer: 70 %.
- C30b0rw05's deaths asleep with no plate held lit stay below Z60U4P's 22: 55 %.
- They are 11 or fewer: 20 %.
- C30b0rw05 dies less often than C30b0r (fewer than 94 deaths): 70 %.
- C30b0rw05 dies less often than Z60U4P (fewer than 87 deaths): 45 %.
- C30b0rw05 lives the 6 hours knowing every plate in more arena-worlds than Z60U4P (more than 591): 75 %.
- C30b0rw05's energy, paired by arena with Z60U4P's, is above it: 70 %.
- It is above it by more than twice the error: 40 %.
- C10b0rw05 dies less often than C30b0rw05: 45 %.
- C30b0rw50 dies within 5 deaths of C30b0rw05: 55 %.

**Decision** (set now). An arm joins if it dies less often than Z60U4P (fewer than 87 deaths) and its energy, paired by
arena, is not below Z60U4P's by more than twice the error; of those that pass, the one dying least joins, and within 10
deaths of it the one gathering the most energy. If none joins and C30b0rw05's deaths asleep with no plate held lit are
18 or more, the gate gives back what the renewal saved: the renewal helps only where a plate is held lit, and the waits
by a dark plate need the plates found sooner (exp173's tags, exp174's count). Otherwise the films of the arena-worlds
where C30b0rw05 dies and Z60U4P lives say what is missing. Either way, the report asks whether the robot may be told how
many plates its flat has: the renewal stops once its memory knows as many (`renew[r, 0]`).

**Actual** (the last run ended at 04:51 on 22.12 on pc2; `/tmp/x113/an175.sh`: `spider.deaths_compare`,
`spider.deaths_known` and the deaths split by the plate held lit; `/tmp/x113/fig175a.py`; written at 04:56): 7 of the
10 items as expected. C30b0rw05 dies 87 times (61 robust, 26 nominal): fewer than C30b0r's 94 (item 4 ✓), but as
often as Z60U4P (item 5 ✗). With no plate held lit as it died, it dies astray 17 times (item 1 ✓) and asleep 21 (item
2 ✓, by one; item 3 ✗). Its deaths are Z60U4P's but for one each way: it lives in one arena-world where Z60U4P dies
asleep (robust) and dies asleep in one where Z60U4P lives (nominal). It lives the 6 hours knowing every plate in 653
arena-worlds against 591 (item 6 ✓; C30b0r 662). Its energy, paired by arena with Z60U4P's over both worlds, is 0.263
± 0.064 above it (items 7 and 8 ✓; C30b0r's 0.407 ± 0.086). C10b0rw05 dies in the very arena-worlds C30b0rw05 dies in
(87; item 9 ✗), its energy 0.002 ± 0.002 below. C30b0rw50 dies 88 times (item 10 ✓), one more asleep; its energy is
0.221 ± 0.067 above Z60U4P's. The smoke run pending at the plan: in flat 1's arena 133, C30b0rw05 dies asleep by its
dark plate in both worlds (at 858 s and 676 s), where C30b0r died astray.

![exp175: the deaths in the six flats by kind and by what the memory held lit as the robot died (left); the energy
paired by arena with Z60U4P's (right)](images/exp175-actual.png)

The renewed frontier is there but quiet where the robot dies asleep: of C30b0rw05's 48 deaths asleep by a plate, 47
have a frontier left (Z60U4P: 20 of 48). In 30 of these 47, every plate lit at the last wake was one it did not know
(Z60U4P: 10), and in 20 of the 30 it knew fewer than four plates.

**Lessons.** Gated by the battery, the renewal leaves the deaths as they were (one saved, one cost): every death
exp171's renewal saved, and every one it cost, came from following the renewed frontier where the gate now stops it,
with no plate held lit or one too far to go back to. With one held lit, the renewed frontier finds plates sooner in the
lives (62 more arena-worlds knowing every plate, about two thirds of C30b0r's energy gain), but there the robot has a
plate to go back to and lives anyway. The deaths lie where the memory holds nothing lit, and there neither waiting by
the dark plate (Z60U4P: 22 asleep) nor exploring (C30b0r: 46 astray) is right without knowing where a lit plate is:
the plates must be found before the robot needs them, as exp173's wider reading does (it saves 40 of the 87). How
often the frontier is renewed (every 10 or 30 minutes) changes nothing. The rule asked for fewer deaths and did not
say what a tie with more energy does: the next rules should.

**Decision** (by the plan's): no arm dies fewer than 87 times, so none joins. C30b0rw05's deaths asleep with no plate
held lit are 21, 18 or more: the renewal helps only where a plate is held lit, and the waits by a dark plate need the
plates found sooner: exp173's reading (the Tags session) and the count (the report asks whether the robot may be told
how many plates its flat has). C30b0rw05's energy at equal deaths is to be weighed again when the teacher's baselines
are run in the measured world (exp173's decision).

## 176. A battery floor under the hungry exploring (2026-12-22, done: no floor; 52 more deaths asleep, 19 fewer astray)

**Question.** Hungry, below half a battery, U4P explores while it knows fewer than four plates, at any battery
(`--teach-explore 0 --teach-explore-until 4`). Exploring on until the flat's own count (exp174's UN) saved its deaths
asleep by a plate with a frontier left in flats 3, 4 and 5, but more died exploring: in 8 arena-worlds where U4P lived,
UN woke on a dark plate with 0.70 to 1.00 of a battery (7 of them) and explored until the battery ran out. U4P's own
17 deaths astray making for no plate are the same walk, knowing fewer than four. Would a floor under the hungry
exploring keep the saves and stop the walks? With `--teach-explore X`, below X the senses show the plates it holds dark
whatever it knows: it goes back to the nearest and waits there (exp110's X8 was such a floor, at 0.8).

- **U4PX35**: U4P with `--teach-explore 0.35`, in the six flats; it needs no count.
- **UNX35**: UN with `--teach-explore 0.35` in flats 3, 4 and 5 (U6PX35, U7PX35, U10PX35), exp174's rule's next try;
  in home and flats 1 and 8, N is 4 and UNX35 is U4PX35.

With U4P (exp170) and UN (exp174) they make two by two in flats 3, 4 and 5: the count, and the floor. Why 0.35: in
the smoke films the walk back to the nearest dark plate took up to 0.19 of a battery, and a plate relights 600 to
1200 s after it runs out, while lying drains a battery in 2000 s; much lower, the robot would lie down with too little
left for the wait. Distil passes the floor to the pupil's senses (`dark_below`), so a teacher with it needs no new
sense.

**Seen before this plan** (03:48 on 22.12): exp174's Actual and its deaths astray (`/tmp/x113/astray174.py`); 8 smoke
films (nominal, 1800 s; pc2 tasks 2997 to 3004, `runs/smoke176`) of UN and UNX35 in 4 arena-worlds where UN died
astray and U4P lived (flat 4's arenas 2000104, 2000105 and 2000140, flat 5's 2000161). UN's films die at exp174's
times (1294, 1091, 963 and 1167 s). UNX35 turns for a dark plate at 0.35 in all four and lies down with 0.16 to 0.32;
it eats again in three and lives the 1800 s in two. In 2000140 the walk back took 0.19 and it dies asleep at 1227 s;
in 2000161 it eats, explores again from 0.43 and dies asleep at 1657 s. None of this plan's runs.

**Setup.** `OUT=exp176 P=2 pc/teacher.sh deaths pc2 ""` with the arms `MIFOD5KG35B50L05Z60U4PX35` in flats home, 1,
3, 4, 5 and 8, and `MIFOD5KG35B50L05Z60U<N>PX35` in flats 3, 4 and 5 (the letter Xn: `pc/teacher_flags.sh`, 4fe7203):
`spider.deaths` over 6 hours, both worlds, k0, 4 threads a run, into
`runs/exp176/X0U3WF8DKCRMIFOD5KG35B50L05Z60U<n>PX35-<flat>-k0`; pc2 at pueue priority 2, after exp175. Compared by
arena with exp170's U4P and exp174's UN (`spider.deaths_compare`, energy paired by arena; `spider.deaths_known`).
The runs should end by about 07:00.

**Expected** (U4P in the six flats: 87 deaths, 62 robust and 25 nominal; 34 astray, 17 of them making for no plate;
49 asleep, 20 by a plate with a frontier left; energy 10.972. In flats 3, 4 and 5: U4P 45 deaths, 19 astray and 23
asleep; UN 50, 33 astray and 14 asleep), written at 03:48:

- U4PX35 dies astray fewer times than U4P (fewer than 34): 85 %.
- U4PX35 dies astray making for no plate fewer than 10 times (U4P 17): 70 %.
- U4PX35 dies asleep more often than U4P (more than 49): 75 %.
- U4PX35 dies less often than U4P (fewer than 87): 35 %.
- U4PX35's energy, paired by arena, is above U4P's: 40 %.
- UNX35 dies astray fewer than 25 times in flats 3, 4 and 5 (UN 33): 75 %.
- UNX35 dies less often than U4P in flats 3, 4 and 5 (fewer than 45): 30 %.
- UNX35 dies less often than U4PX35 in flats 3, 4 and 5: 45 %.

**Decision** (set now). If U4PX35 dies fewer than 87 times and its energy, paired by arena, is not below U4P's by more
than twice the error, it joins: U4PX35 is the teacher. If UNX35 dies less often than both U4P and U4PX35 in flats 3, 4
and 5, its energy not below either's by more than twice the error, the report asks whether the robot may be told its
flat's plate count. If U4PX35's deaths asleep rise by at least as many as its deaths astray fall, the floor spends the
battery the wait needs: no floor, and the next mends of U4P's walks astray are the tags' reading (exp173) and the
renewed frontier (exp175). Otherwise the films of U4PX35's new deaths come first.

**Actual** (the runs ended at 05:14 on 22.12 on pc2, two hours early; `/tmp/x113/an176.sh`, figures). 4 of the 8 items
as expected. The floor does what it was for: U4PX35 dies astray 15 times against U4P's 34 ✓, making for no plate 5
times against 17 ✓. But it dies asleep 101 times against 49 ✓, so 118 times in all against 87 ✗ (robust 76 against
62, nominal 42 against 25), and its energy, paired by arena, is below U4P's by 0.598 ± 0.118 ✗. Where it dies and U4P
lives (15 robust arena-worlds and 17 nominal), it knew 1.9 and 2.1 plates when it died against U4P's 5.1 and 5.2: the
floor stopped the hungry walk before it found a second or a third plate. It dies asleep by a plate with a frontier
left 86 times (53 robust, 33 nominal; U4P 20), with every lit plate unknown in 77 of them. In flats 3, 4 and 5, UNX35
dies astray 7 times against UN's 33 ✓, but 72 times in all, against U4P's 45 ✗ and U4PX35's 66 ✗; its energy is below
U4P's by 1.173 ± 0.289 (UN's by 0.126 ± 0.201; against U4PX35 −0.145 ± 0.180).

![exp176: deaths by kind of U4P and U4PX35 in the six flats, and energy paired by arena](images/exp176-six.png)

![exp176: U4P, U4PX35, UN and UNX35 in flats 3, 4 and 5](images/exp176-345.png)

**Lessons.**

- The hungry walk at any battery pays: it dies astray now and then, but far more often it finds the plate that spares
  the wait. A floor at 0.35 trades 19 deaths astray for 52 asleep.
- A floor brings the robot to the wait by a dark plate sooner, but knowing fewer plates, so it waits more often and
  dies waiting. The plates must be found sooner (exp175's lesson), not the battery kept for the wait.
- With the floor, the flat's count does not help: UNX35 dies more often than U4PX35 in flats 3, 4 and 5 (72 against
  66).

**Decision** (by the plan's). U4PX35 dies more often than U4P (118 against 87), so it does not join. UNX35 does not
beat U4P and U4PX35 in flats 3, 4 and 5, so the count's question stays exp174's. Its deaths asleep rise by 52 while
those astray fall by 19: no floor. The next mends of U4P's walks astray are the tags' reading (exp173: the Tags session,
the user's) and the renewed frontier (exp175, which did not join either). Meanwhile exp178 tries, in the simulation,
to find the plates sooner by facing the walls the camera has not faced while the memory knows fewer than four.

## 177. The pupil of the teacher that explores until it knows four plates (2026-12-22, done: 88 deaths to U4P's 101)

**Question.** exp170's Z60U4P, the teacher now, explores until it knows four plates, at any battery, before it waits by
a dark plate: in flats 1, 3, 4 and 5 it dies 59 times against Z60's 68, and none of its deaths lie by a plate with a
frontier left knowing fewer than four plates (Z60's pupil: 10, all knowing three). Its pupil senses the plates its
memory knows over four (`KNOWN_SCALE`, at most 1), and its scores read U4P's `--dark-fed 0.50 4` from its args.json,
so the senses carry what U4 needs. Distilled as Z60's (exp169), does U4P's pupil copy it, in its deaths and over the
20 cells?

**Seen before this plan** (04:04 on 22.12): exp169's Actual; U4P's deaths in flats 1, 3, 4 and 5 (exp170); none of
U4P's 20 cells (exp170's held-out check, still running) and none of this plan's runs.

**Setup.** `EXP=exp177 CELLS=1 P=3 pc/pupil.sh pc2 "" MIFOD5KG35B50L05Z60U4P` on pc2 at pueue priority 3 (tasks 3014
to 3041): the pupil PWF8DKCRSMIFOD5KG35B50L05Z60U4PU-s1 distilled as exp169's (6 threads, 21600 s,
`--skip-lying-motion`), grafted (…U4PUT-s1), its distil_fit `--events --dock` in each world
(`runs/fit177-…-r<1|0>.txt`), `spider.deaths` at k0 over 6 hours in flats 1, 3, 4 and 5 (`runs/exp177d`) and its 20
cells (`pc/cells.sh`, new in f0b4c1f: exp149's score with `--each` tables, as `/tmp/x113/qcells.sh` queued them for
exp165; to `runs/exp177`). Compared by arena with U4P's deaths (exp170) and Z60's pupil's (exp169d) by
`spider.deaths_compare` and `spider.deaths_known`, the cells with U4P's
(`runs/exp170/exp170-X0U3WF8DKCRMIFOD5KG35B50L05Z60U4P-<flat>-k<k>-s21600`) by `spider.paired --cells`. The distil
should end by about 10:00, the deaths by about 11:30 and the cells by about 13:30.

**Expected** (in flats 1, 3, 4 and 5: U4P dies 44 times robust and 15 nominal, 55 of them knowing fewer than every
plate; Z60's pupil 41 and 23, 59, its energy 0.390 ± 0.310 below U4P's over both worlds), written at 04:04:

- The pupil dies less often than Z60's pupil, both worlds together (fewer than 64 deaths): 55 %.
- It dies no more than a fifth more often than U4P in each world (52 robust and 18 nominal or fewer): 35 %.
- Its energy, paired by arena with U4P's over both worlds, is not below it by more than twice the error: 45 %.
- It dies asleep by a plate with a frontier left, every lit plate unknown, knowing fewer than four plates at most 3
  times (U4P none, Z60's pupil 10): 60 %.
- Its fit (robust, pupil driving): where the teacher gets up as a charge stops, the pupil too at once in 0.95 or more
  (Z60's pupil: 0.999): 80 %.
- Over the 20 cells, paired with U4P's, it trails by under 0.3 in each world (exp165's UT s1: 0.088 robust, 0.273
  ahead nominal): 50 %.

**Decision** (set now). If the second and third hold, U4P's pupil is the newest teacher's pupil: its seeds 2 and 3
follow (exp165's order), and a teacher that joins meanwhile (exp176) is distilled after them in the same order. If it
dies a fifth more often than U4P, its deaths asleep knowing fewer than four plates and its fit say whether it learnt
U4's exploring, before more seeds. If its cells trail by more than 0.3 in a world, the flats past the four say where.

Changed at 05:26 on 22.12, before any results: by exp156's decision this pupil and the seeds its rule adds keep
distil's 0.5 (`ROBUST=0.5 pc/pupil.sh`), so that they compare; exp179 distils its twin with `--robust 1`.

**Held-out deaths** (planned at 08:02 on 22.12, none of this experiment's results seen; the distil ended at 07:45).
U4 was tuned in flats home, 1, 3, 4, 5 and 8; in flats 2, 6, 7 and 9 U4P dies 42 times (35 robust, 7 nominal;
exp170's held-out check, rerun with the store columns as `runs/exp170e`). The pupil learnt in flats 1 to 9 (home
held out), so the four test the teacher's rule, not the pupil's training. Its `spider.deaths` at k0 over 6 hours in
flats 2, 6, 7 and 9 (pupil.sh's command, to `runs/exp177d`; pc1 and the Mac, the grafted brain sent from pc2),
compared by arena with U4P's (`runs/exp170e`) by `spider.deaths_compare`. Expected:

- It dies at most 50 times there (U4P's 42 and a fifth): 50 %.
- Its energy, paired by arena with U4P's over both worlds, is not below it by more than twice the error: 45 %.

No decision of its own: it adds the four flats to the Actual's deaths, so that the pupil is judged in eight flats.

**Actual** (the last cell ended at 08:56 on 22.12 on pc2; `FETCH=1 PNG=1 bash /tmp/x113/an177.sh`, the held-out and
the eight flats by `spider.deaths_compare` against `runs/exp170e`; written at 09:05): all 6 items as expected, and
both held-out ones. In flats 1, 3, 4 and 5 the pupil dies 42 times, against Z60's pupil's 64 (item 1 ✓) and U4P's
59: 30 times robust and 12 nominal, against U4P's 44 and 15 (item 2 ✓). Its energy, paired by arena with U4P's over
both worlds, is above it, +0.446 ± 0.298 an arena (robust +0.744 ± 0.472, nominal +0.148 ± 0.365; item 3 ✓), and
above Z60's pupil's by +0.836 ± 0.311. It dies asleep by a plate with a frontier left, every lit plate unknown, 5
times, each knowing four plates: none knowing fewer (item 4 ✓). Its fit robust: where the teacher gets up as a charge
stops, the pupil does too at once in 0.995 (nominal 0.998; item 5 ✓). Over the 20 cells, paired with U4P's, it does
not trail: +0.000 ± 0.101 an arena nominal and +0.189 ± 0.125 robust (item 6 ✓). In flats 2, 6, 7 and 9 it dies 46
times against U4P's 42 (at most 50 ✓), and its energy is below U4P's by 0.282 ± 0.157, 1.8 errors (✓).

![exp177's pupil's deaths in the eight flats by kind, robust and nominal, against U4P's, and its energy paired by
arena with U4P's](images/exp177-actual.png)

Robust the pupil finds more plates. Where U4P dies and it lives (29 arenas in flats 1, 3, 4 and 5) it knew 4.66
plates by U4P's death, U4P 2.86, and its deaths asleep fall from U4P's 23 to 7 (astray 18 to 22). Over the eight
flats it dies 60 times robust against U4P's 79, but 28 times nominal against 22: in the held-out flats 16 times
against 7, 14 of them asleep. Its energy there is −0.653 ± 0.219 nominal and +0.090 ± 0.222 robust, and over the
eight +0.082 ± 0.169 (robust +0.417 ± 0.261, nominal −0.252 ± 0.213). Of the 14 held-out arenas where it dies
nominal and U4P lives, it knew 2.21 plates by its death, U4P 4.21, and its frontier was cut off (inf) in 13. In 7 it
lay down on a lit plate that ran dry under it, while its memory held another lit 1.8 to 6.1 m off; in 5 it lay by a
dark plate holding none lit, the unlooked floor 0.9 to 3.4 m off over floor its map did not hold free (issue 58). Over
the eight flats U4P dies on a plate that ran dry, holding another lit, 9 times robust and 2 nominal; the pupil once
robust and 9 times nominal. Its fit shows the same: where the teacher gets up as a charge stops, the pupil lies on
0.28 times an episode robust and 0.16 nominal (32 episodes of 6 hours each), 927 and 863 s after each.

**Lessons.** Distilled as Z60's, U4P's pupil copies what U4 adds: none of its deaths lies by a plate knowing fewer
than four, and in four of the six flats U4 was tuned in it dies less often than its teacher, both worlds. In the four
held out of U4's tuning its energy is within twice the error over both worlds but loses nominal, by two ways of dying
asleep: it lies on where a plate it charges on runs dry, which the fit sees too, once in 200 times the teacher gets
up, for 15 minutes; and it knows fewer plates, its frontier cut off by its own map. One seed says little (exp156):
seeds 2 and 3 say whether the nominal loss in the held-out flats is the recipe's or seed 1's.

**Decision** (by the plan's): the second and third hold, so U4P's pupil is the newest teacher's pupil and its seeds 2
and 3 follow (queued at 08:34, while the machines were idle: the Mac 1359 to 1366 and pc1 137 to 144, at 0.5 by the
change note; their cells by `pc/cells.sh` once grafted). No teacher joined meanwhile (exp176, exp178, exp180). Beyond
the rule: a film of one of the 7 arenas (flat 9's 150) says what the pupil reads as a charge stops on a plate that ran
dry, before weighing those moments in the distil.

Added at 09:37 on 22.12: the films of flat 9's arena 150 and flat 6's 140 (`runs/exp177f`) say the moments are not
the cause. In both the pupil's map held no frontier from about 5 minutes on (345 and 301 s): a band of cells looked
at but never mapped sealed a doorway, so it knew two plates of four, both in one part of the flat, and lived on them
until they ran dry under it (U4P, which lives in both, knew all four by 506 s). Most of flat 6's band came from
camera rays at the near limit, which mark nothing but looked on to 2 m: exp181 mends that before any weighing.

**Addition: seeds 2 and 3** (written at 12:06 on 22.12; their deaths in flats 1, 3, 4 and 5 by
`spider.deaths_compare` against U4P's in `runs/exp170e`, their 20 cells by `spider.paired --cells` against U4P's in
`runs/exp170`, then the 8 cells of flats 2, 6, 7 and 9 alone; `/tmp/x113/fig177seeds.py`). Seed 1's win is the
seed's. In flats 1, 3, 4 and 5 seeds 2 and 3 die 62 and 66 times against U4P's 59 (seed 1: 42), 44 and 41 of them
robust, 18 and 25 nominal; their energy, paired by arena with U4P's over both worlds, is −0.204 ± 0.316 and
−0.527 ± 0.318 an arena (seed 1: +0.446 ± 0.298). Over the 20 cells each trails U4P's by less than 0.3 in each world:
−0.136 ± 0.111 and −0.181 ± 0.111 nominal, −0.005 ± 0.125 and −0.115 ± 0.127 robust. In the 8 cells of the flats
held out of U4's tuning all three seeds trail nominal (−0.295 ± 0.133, −0.215 ± 0.130 and −0.129 ± 0.119) and none
robust (+0.076, +0.053 and +0.115, each within its error of about 0.14).

![U4P's pupil's three seeds: deaths in flats 1, 3, 4 and 5 against U4P's, and the cells paired with U4P's, over all
20 and over the 8 held out of U4's tuning](images/exp177-seeds.png)

**Lessons.** The recipe copies its teacher, no better: its three seeds die 42 to 66 times where the teacher dies 59,
so one seed's 17 fewer deaths said nothing of the recipe (exp156's lesson again). The nominal loss in the held-out
flats is the recipe's, every seed shows it: in the films above the pupil's map sealed a doorway, which `--look-near`
mends (exp181), and exp182 distils the teacher that has it.

**Decision.** exp182's pupil is judged against its teacher, U4Pn (its plan's items 2 and 3); against exp177's seed 1
(item 4) it meets the best of three seeds, so a loss there says little. A pupil that beats its teacher in one seed
gets seeds 2 and 3 before the win is claimed.

## 178. Walls the camera has not faced, only until four plates are known (2026-12-22, done: none joins; WIu4 trades)

**Question.** exp151 to exp157's teacher walked to viewpoints of the walls its camera had not faced
(`--frontier-face`) and found the plates sooner, but walked on to them for hours once it knew every plate and lost:
over 6 hours WI died 37 times against B50L05's 21 (exp157). Of the teacher's (U4P's) 87 deaths in the six flats, 71
come with plates it did not know: at the deaths, 47 unknown plates had their floor held looked at, their tags unread,
and 221 their floor never held. With `--face-until 4` (dd90b8a, letter `u`) the viewpoints are frontier only while
the memory knows fewer than four plates, as long as U4P explores hungry. Does facing the walls then find the plates
the deaths lack, without exp157's cost?

**Seen before this plan** (05:26 on 22.12): exp157's Actual; U4P's deaths in the six flats (exp170, exp176's
analysis); the smoke runs `runs/smoke178` (pc1, one arena each, both worlds, 3600 s) and two films of arena 133 of
flat 1 (`/tmp/x113/smoke178.py`), chosen where U4P dies:

- In arena 133 of flat 1 every arm (WIu4, W10u4, W3u4) dies astray at about 625 s nominal and 650 s robust, where
  U4P dies asleep (1019 and 745 s). The films are the same until 347 s; then WIu4 walks to viewpoints, at any battery,
  into the far room, while U4P walks the floor frontier until 549 s and waits by a dark plate. The plate it needs
  lies in a bay 1 m off the corridor both walked: its floor held from 107 s, its tag never read by either.
- WIu4 lives in both worlds of arena 117 of flat 1, where W3u4 dies astray twice and U4P asleep robust; W3u4 lives in
  both worlds of arena 157 of flat 8, where WIu4 dies astray robust and U4P asleep robust, and in both of arena 162
  of flat 1, where U4P dies asleep nominal.

**Setup.** `OUT=exp178 P=2 pc/teacher.sh deaths pc2 "" <arm>:<flat>` for the arms MIFOD5KG35B50L05Z60U4P with WIu4
(`--frontier-face --face-price inf --face-until 4`: viewpoints only once no floor frontier is left), W3u4 (3 m
dearer than their way) and Wu4 (at par), in flats home, 1, 3, 4, 5 and 8 (pc2, tasks 3070 to 3087), k0, 6 hours, to
`runs/exp178`. Compared by arena with U4P's (`runs/exp170`) by `spider.deaths_compare` (with the energy, paired) and
`spider.deaths_known`: `FETCH=1 PNG=1 bash /tmp/x113/an178.sh`. The runs should end by about 08:30 (Wu4's last five
wait for room).

**Expected** (U4P in the six flats: 87 deaths, 62 robust and 25 nominal, 49 asleep and 34 astray; energy 10.972;
47 unknown plates with their floor held at the deaths, 0.54 a death), written at 05:26:

- WIu4 dies fewer than 87 times: 35 %. W3u4: 30 %. Wu4: 25 %.
- Some arm's energy, paired by arena over both worlds, above U4P's: 40 %; by more than twice the error: 20 %.
- Each arm dies astray more often than U4P (more than 34): 65 %.
- Each arm dies asleep less often than U4P (fewer than 49): 55 %.
- At WIu4's deaths, fewer unknown plates with their floor held a death than at U4P's (0.54): 60 %.
- The dearer the viewpoints, the fewer the deaths (WIu4 fewer than W3u4, W3u4 fewer than Wu4): 40 %.

**Decision** (set now). An arm that dies fewer than 87 times, its energy not below U4P's by more than twice the
error, joins: the teacher is U4P with it (of several, the fewest deaths; within 10 of each other, the most energy).
If none joins and the arm with the fewest deaths trades deaths asleep for more deaths astray, the viewpoints are
walked with too little battery: exp180 gates them as exp175 gated the renewed frontier (only while the battery spares
the walk to the viewpoint and on to a plate held lit). Otherwise W stays off with `--face-until` too, and finding the
plates sooner is left to the tags' reading (exp173, the Tags session).

**Actual** (the last run ended at 06:49 on 22.12 on pc2; `FETCH=1 PNG=1 bash /tmp/x113/an178.sh`; written at 06:50):
4 of the 9 items as expected. No arm dies fewer than 87 times: WIu4 dies 100 times, W3u4 118 and Wu4 223 (items 1 to
3 ✗). WIu4's energy, paired by arena over both worlds, is above U4P's, +0.123 ± 0.064 an arena (item 4 ✓), but by
less than twice the error (item 5 ✗); W3u4's is −0.238 ± 0.207 and Wu4's −2.163 ± 0.280. Each arm dies astray more
often than U4P (74, 82 and 189 against 34; item 6 ✓) and asleep less often (21, 30 and 25 against 49; item 7 ✓). At
WIu4's deaths 0.58 unknown plates a death had their floor held, not fewer than at U4P's 0.54 (58 in 100 deaths; item
8 ✗). The dearer the viewpoints, the fewer the deaths: 100, 118 and 223 (item 9 ✓).

![exp178's deaths in the six flats by kind, robust and nominal, and each arm's energy paired by arena with
U4P's](images/exp178-six.png)

WIu4 dies where U4P lives in 21 arena-worlds (20 astray, 1 stuck) and lives where U4P dies in 8 (all asleep). In
those 8, by U4P's death WIu4 knew 4.9 plates on average and U4P 1.9; in the 21 both knew about 3. Of WIu4's 74 deaths
astray, 56 make for no plate (U4P's: 17 of 34): it dies walking to viewpoints. It loses flat 1 (21 deaths against 14,
all 21 astray) and flat 8 (19 against 14), and ties the others (home 14 and 14, flat 3 14 and 12, flat 4 13 and 14,
flat 5 19 and 19). Where both live (660 of the 768 arena-worlds) it gathers more: those arenas hold +0.130 of its
+0.123.

**Lessons.** Facing the walls finds the plates: where U4P dies and WIu4 lives, WIu4 knew more than twice the plates,
and where both live it gathers more. But walked at any battery once the floor frontier is spent, the viewpoints kill:
most of WIu4's deaths astray make for no plate. Pricing the viewpoints lower (3 m dearer, or at par) only sends the
robot to them sooner, while the floor frontier is still open, and kills more. What the viewpoints cost is battery,
not distance.

**Decision** (by the plan's): no arm joins. The arm with the fewest deaths, WIu4, trades deaths asleep (49 to 21) for
more deaths astray (34 to 74): the viewpoints are walked with too little battery, so exp180 gates them by the battery
(planned at 06:14 and running since 06:16).

## 179. U4P's pupil distilled in the robust world alone (2026-12-22, done: loses robust; pupils keep 0.5)

**Question.** exp156's pupil, distilled in the robust world alone (`--robust 1`, R1), beat exp144's (0.5) over 6
hours robust by 0.576 ± 0.084 an arena and did not lose nominal, so `pc/pupil.sh` distils with it now; but it was
distilled without exp159's untaught lying motion (U), which exp177's pupil of U4P has. Do the two add up: does U4P's
pupil distilled with both (UR1) beat exp177's (U, 0.5)?

**Seen before this plan** (05:26 on 22.12): exp156's Actual; exp177's plan; none of exp177's results (its distil runs)
nor of this plan's.

**Setup.** `EXP=exp179 CELLS=1 P=3 pc/pupil.sh pc2 "" MIFOD5KG35B50L05Z60U4P` on pc2 (tasks 3042 to 3069): the pupil
PWF8DKCRSMIFOD5KG35B50L05Z60U4PUR1-s1, distilled as exp177's but with `--robust 1` (seed 1 too), grafted (…UR1T-s1),
its fits in each world (`runs/fit179-…`), its deaths at k0 over 6 hours in flats 1, 3, 4 and 5 (`runs/exp179d`) and
its 20 cells (`runs/exp179`). Compared by arena with exp177's pupil (deaths by `spider.deaths_compare`, cells by
`spider.paired --cells`) and with U4P (exp170). The distil should end by about 11:00, the deaths by about 12:30 and
the cells by about 15:00.

**Expected** (written at 05:26; exp156's R1 against exp144's, mean of 3 seeds: +0.576 ± 0.084 robust, +0.143 ±
0.074 nominal over 6 hours; seed 1 alone +0.224 and −0.277):

- Over the 20 cells, paired with exp177's pupil, it wins robust: 65 %; by more than twice the error: 40 %.
- It does not lose nominal by more than twice the error: 70 %.
- It dies less often than exp177's pupil in flats 1, 3, 4 and 5, both worlds together: 55 %.
- Its fit robust: where the teacher gets up as a charge stops, it gets up at once in 0.95 or more: 80 %.

**Decision** (set now). If it wins robust over the 20 cells and loses nominal by no more than twice the error, UR1 is
the recipe for the next pupils (exp177's seeds stay 0.5 to compare with its s1; UR1's seeds 2 and 3 follow if exp177's
rule holds). If it loses robust, R1 and U do not add up: the next pupils keep U at 0.5 (exp177's) and R1 waits for a
pupil without U. One seed says little (exp156's lesson): a result within twice the error is no result, and seeds 2
and 3 decide.

**Actual** (the last run ended at 09:32 on 22.12 on pc2; `FETCH=1 PNG=1 bash /tmp/x113/an179.sh`, figure
`/tmp/x113/fig179.py`; written at 09:41): 2 of the 5 items as expected. Over the 20 cells, paired with exp177's
pupil, UR1 loses robust, −0.295 ± 0.127 an arena, by more than twice the error (items 1 and 2 ✗; no cell won, 1
lost), and nominal −0.198 ± 0.101, just within twice the error (item 3 ✓; 2 cells lost). In flats 1, 3, 4 and 5 it
dies 61 times against UT's 42: 42 robust (asleep 15, out of reach 1, stuck 8, astray 18) against 30 (7, 0, 1, 22)
and 19 nominal against 12 (item 4 ✗); its energy there, paired with UT's over both worlds, is −0.319 ± 0.269. Its
fit robust: where the teacher gets up as a charge stops, it gets up at once in 0.997 (item 5 ✓).

![exp179's deaths in flats 1, 3, 4 and 5 by kind against exp177's pupil (UT) and U4P, and over the 20 cells UR1's
energy paired by arena with UT's, each world](images/exp179-actual.png)

What R1 changed is not where the fit looks. Driving in the fit robust, UR1 stands past its plate 0.09 times an
episode against UT's 0.41 and lies down where the teacher stays up 1.69 times against 3.09, as exp156's R1 did; it
matches the teacher awake as UT does (within 0.1 in 0.773 of the decisions, UT 0.770). The deaths it adds are stuck
(11 against 1) and cut off (issue 58: 17 robust and 10 nominal, against UT's 5 and 3): its map shuts it out of rooms
more often, and over the cells it eats 1.9 fewer meals an arena robust and lives 515 ± 185 s less.

**Lessons.** For U4P's pupil the robust world alone does not add to the untaught lying motion: one seed loses robust
beyond twice the error, where exp156's three seeds of an older teacher's pupil (…G35), without U, won. The fit's
standing and lying improve as they did there, so its loss lies elsewhere: in where it walks, which the fit at the
plate does not see.

**Decision** (by the plan's): it loses robust beyond twice the error, so R1 and U do not add up: the next pupils keep
U at 0.5, as exp177's, and `pc/pupil.sh` distils at 0.5 again (`ROBUST`). R1 waits for a pupil without U.

## 180. Viewpoints only while the battery spares the walk back to a known plate (2026-12-22, done: deaths asleep again)

**Question.** exp178's WIu4 walked to the viewpoints of the walls its camera had not faced once no floor frontier was
left, and died astray where U4P died asleep: woken on a dark plate with 0.6 to 1.0 of its battery, making for no
plate, it walked 20 to 47 m from viewpoint to viewpoint until its battery ran out. With `--face-way B` (6388b86,
letter `v`) a viewpoint is frontier only while the battery, less B, spares the walk to it and on, as the crow flies,
to the nearest plate the memory knows, lit or dark (a metre costs 50 s of lying, 0.025 of a battery). Does WIu4 so
gated keep what the viewpoints find and lose fewer robots astray?

The plate is any the memory knows, not one held lit as exp178's Decision put it: U4 explores hungry while it knows
fewer than four plates, as when it wakes on a dark plate knowing no lit one. Gated by a plate held lit, the viewpoints
would be quiet just then, and WIu4 would be U4P; gated by any known plate, it keeps the battery to walk back to the
dark plate and wait there for the relight, as U4P does.

**Seen before this plan** (06:14 on 22.12): exp178's runs so far, not its Actual. In flats home, 1, 3, 4 and 8 WIu4
died 81 times (asleep 14, astray 63, 48 of them making for no plate) against U4P's 68 (asleep 41, astray 24, 10 making
for no plate); W3u4 died 96 times, and Wu4 29 times in home (U4P 14). WIu4 can join only by dying at most 5 times in
flat 5, where U4P died 19 times, so exp178's rule leads here, and the runs start before its Actual.

**Setup.** `OUT=exp180 P=2 pc/teacher.sh deaths HOST "" <arm>:<flat>` for MIFOD5KG35B50L05Z60U4PWIu4 with v10
(`--face-way 0.10`: 0.10 of a battery, 200 s of lying, kept beyond the walk) and v40 (0.40, 800 s), in flats home, 1, 3,
4, 5 and 8, k0, 6 hours, to `runs/exp180` (pc2 tasks 3088 to 3095: v10's six flats and v40's 1 and 3; pc1 130 and 131:
v40's 4 and 5; the Mac 1343 and 1344: v40's home and 8). Compared by arena with WIu4 (`runs/exp178`) and U4P
(`runs/exp170`) by `spider.deaths_compare` (with the energy, paired) and `spider.deaths_known`: `FETCH=1 PNG=1 bash
/tmp/x113/an180.sh`. The runs should end by about 11:30. At 06:20 pc2's first ten went without the arm (in
`$A{v10:home,…}` bash expands the braces before the variable): killed within minutes, their dirs deleted, queued again;
`pc/teacher.sh` now refuses an empty arm.

**Expected** (U4P in the six flats: 87 deaths, 49 asleep and 34 astray; energy 10.972; WIu4 as seen above), written
at 06:14:

- WIu4v40 dies fewer than 87 times: 30 %. WIu4v10: 20 %.
- Each arm dies less often than WIu4 in the six flats: 65 %.
- Each arm dies astray less often than WIu4, and asleep more often: 70 %.
- Each arm's astray deaths making for no plate are fewer than half of WIu4's: 60 %.
- Some arm's energy, paired by arena over both worlds, above U4P's: 35 %; by more than twice the error: 15 %.
- v40 dies less often than v10: 55 %.

**Decision** (set now). An arm that dies fewer than 87 times, its energy not below U4P's by more than twice the
error, joins: the teacher is U4PWIu4 with it (of the two, the fewer deaths; within 10 of each other, the more energy).
Otherwise W stays off, and finding the plates sooner is left to the tags' reading (exp173, the Tags session); if an
arm dies no less often than WIu4, a film of arena 133 of flat 1 shows first whether the gate works as meant.

**Actual** (the last run ended at 07:14 on 22.12 on pc2; `FETCH=1 PNG=1 bash /tmp/x113/an180.sh`; the films ended at
07:19; written at 07:20): 5 of the 8 items as expected. Neither arm dies fewer than 87 times: v40 dies 95 times and
v10 103 (items 1 and 2 ✗), v40 less often than WIu4's 100 but v10 more (item 3 ✗). Both die astray less often than
WIu4 (38 and 39 against 74) and asleep more often (53 and 60 against 21; item 4 ✓), and of their deaths astray fewer
than half of WIu4's 56 make for no plate (17 and 22; item 5 ✓). v40's energy, paired by arena over both worlds, is
above U4P's, +0.149 ± 0.051 an arena, by more than twice the error (items 6 and 7 ✓); v10's is +0.075 ± 0.059. v40
dies less often than v10 (item 8 ✓).

![exp180's deaths in the six flats by kind, robust and nominal, and each arm's energy paired by arena with
U4P's](images/exp180-six.png)

Both arms die asleep more often than U4P itself (49). v40 dies where U4P lives in 11 arena-worlds (7 asleep, 4
astray) and lives where U4P dies in 3 (all asleep); v10 in 22 (19 asleep, 3 astray) and 6. The extra deaths come in
the flats with four plates: v40 dies 19 times in flat 8 (U4P 14), 17 in flat 1 (14) and 15 in home (14), and 11 in
flat 3 (12), with six. In flats 4 and 5, with seven and ten plates, both arms die as often as U4P, by kind too (14
and 19). Where both live (670 of the 768 arena-worlds) v40 gathers more: those arenas hold +0.139 of its +0.149.

v10 dies no less often than WIu4, so the nominal films of arena 133 of flat 1 (`pc/teacher.sh films`, `runs/exp180`)
show whether the gate works as meant. They repeat the deaths' rows: U4P dies asleep at 1018 s, WIu4 astray at 629 s
and v10 asleep at 753 s, and the three are the same until 347 s. U4P walks the floor frontier until 549 s, makes for
a dark plate with 0.25 of its battery and lies there 460 s, dying before it refills. v10 walks on to viewpoints until
591 s, when its battery, 0.12, no longer spares 0.10 beyond the walk back; it makes for the same plate, reaches it
with 0.07 and dies there 265 s sooner than U4P. WIu4 walks to viewpoints until its battery is spent. v40's rows in
this arena are U4P's (asleep at 1018.6 and 744.7 s): with 0.25 at 549 s it could spare 0.40 beyond no viewpoint.

**Lessons.** The gate works as meant: the robot keeps the battery to walk back to a known plate, and the deaths
astray making for no plate fall from 56 to 17. The viewpoints still find plates: where both live v40 gathers more
than U4P, and its energy is above U4P's by nearly three errors. But the battery they spend is what a wait at a dark
plate needs, so the deaths go back to asleep. A battery is 2000 s of lying and a plate refills from empty in 1200 to
2400 s (`--refill`): a margin that kept the wait would leave nothing for viewpoints while the known plate is dark. In
the flats with four plates the viewpoints and the wait compete for one battery; tags read from farther find the
plates without the walk (exp173).

**Decision** (by the plan's): neither arm joins (95 and 103 deaths). W stays off, and finding the plates sooner is
left to the tags' reading (exp173, the Tags session). The film was due (v10's 103 against WIu4's 100): the gate works
as meant.

## 181. A look that stops at the camera's near limit (2026-12-22, done: n joins, 108 deaths to U4P's 129)

**Question.** Of the 14 held-out arenas where exp177's pupil dies nominal and U4P lives, its frontier was cut off in
13: none left over the floor its map held free, while floor it never mapped was left (issue 58). Its films in two of
them (`runs/exp177f`) show why: by a doorway a band of cells looked at but never mapped (map_diag's lavender "blind"
cells) seals the next room, and with `--frontier-free` no frontier is left from about 5 minutes on. Most of the band
comes from camera rays at the near limit: with `--camera-near` a ray whose reading is no farther than the nearest the
camera sees (0.43 m at the sides, 0.63 m ahead) marks nothing in the map, yet the robot's look went on through what
stood there to the tags' reach, 2 m. With `--look-near` (28f2d7c, letter `n`) such a ray looks no farther than its
reading. Does the teacher die less often with it, and does exp177's pupil, its map made with it?

U4P's deaths are cut off too: `spider.deaths_compare` now counts the deaths whose frontier over the floor held free
was gone while one over any floor was left (`frontier` inf and `frontier_loose` finite in deaths.tsv). Of U4P's 87
deaths in the six flats U4 was tuned in, 31 are (21 robust, 10 nominal); of its 42 in the four held out, 24 (17 and
7); of exp177's pupil's 88 in its eight flats, 36 (18 and 18), against U4P's 42 of 101 there.

**Seen before this plan** (09:37 on 22.12): exp177's Actual and films; the pupil's map in its two filmed arenas just
before no frontier was left, without and with `--look-near` (`/tmp/x113/blind_why.py`: map_diag's film, each blind
cell put down to the camera ray that first looked at it); none of this plan's runs.

- Flat 6, arena 2000140, at 303 s (no frontier from 301 s on, dead asleep at 6579 s, knowing two of the four plates):
  539 blind cells, 185 of them looked at first by a ray at the near limit, 71 of those in the doorway; 1 frontier
  cell. With `--look-near` 333 blind cells, 25 from rays at the near limit, 10 in the doorway, and 120 frontier
  cells, the doorway's among them; a frontier to go for to the end.
- Flat 9, arena 2000150, at 347 s (no frontier from 345 s on, dead asleep at 4088 s, knowing two of four): 776 blind
  cells, 11 in the doorway from rays at the near limit; 3 frontier cells. With it 759, none of the doorway's from
  them, and 168 frontier cells. Most of flat 9's band is the margin a ray leaves free of marks before its reading
  (`--camera-margin 0.35`, 430 cells), which is meant.

![The pupil's map in arena 2000140 of flat 6 at 303 s, without and with --look-near: blind cells lavender, frontier
orange](images/exp181-smoke.png)

**Setup.** U4P with `--look-near` (MIFOD5KG35B50L05Z60U4Pn): `OUT=exp181 P=2 pc/teacher.sh deaths HOST ""
MIFOD5KG35B50L05Z60U4Pn:<flat>`, all ten flats, k0, 6 hours, to `runs/exp181`: the Mac 1376 and 1377 (flats 5 and 7,
where U4P's exp170e runs were the Mac's, which does not give the PCs' results) and pc2 3119 to 3126 (the other
eight). exp177's pupil (…U4PUT-s1) scored as in exp177d with `--look-near`, to `runs/exp181d` (…U4PUTn-s1): the Mac
1378 and 1379 (flats 7 and 9, as exp177d's) and pc2 3127 to 3132 (flats 1, 3, 4, 5, 2 and 6; exp177d's 2 and 6 ran on
pc1, which gives pc2's results). Compared by arena with U4P's (`runs/exp170e`) and the pupil's own (`runs/exp177d`) by
`spider.deaths_compare` and `spider.deaths_known`. The runs should end by about 10:45.

**Expected** (U4P in the ten flats: 129 deaths, 87 in the six, 62 robust and 25 nominal, and 42 in the four, 35 and
7; 70 asleep, 53 astray; 55 cut off. exp177's pupil in its eight: 88 deaths, 36 cut off), written at 09:37:

- U4Pn dies cut off less often than U4P in the ten flats (fewer than 55 times): 85 %; at most half as often (27
  times or fewer): 45 %.
- It dies fewer than 87 times in the six flats: 55 %.
- It dies fewer than 42 times in the four held out: 50 %.
- Its energy, paired by arena with U4P's over both worlds in the ten flats, is above U4P's: 55 %; by more than twice
  the error: 25 %.
- It dies astray more often than U4P in the ten flats (more than 53 times): 55 %.
- The pupil with it dies cut off fewer than 36 times in its eight flats: 80 %.
- It dies fewer than 88 times there: 55 %.
- Its energy, paired by arena with its own without (exp177d), is not below it by more than twice the error: 80 %.

**Decision** (set now). If U4Pn dies fewer than 87 times in the six flats, its energy not below U4P's by more than
twice the error, `n` joins the teacher, and its pupil is distilled anew by exp177's recipe. If the pupil with it dies
fewer than 88 times in its eight flats, its energy not below its own by more than twice the error, the pupil's map is
made with `--look-near` from now on (the flag is the map's: the network is the same). If the cut-off deaths fall by
less than a third (U4Pn more than 36), the band's other source comes next: the margin before a reading, or a blind
cell taken for frontier once no other is left. If they fall and the deaths do not, films of arenas where U4Pn dies
and U4P lives say what the new frontier costs.

**Actual** (the last run ended at 10:02 on 22.12 on the Mac; `spider.deaths_compare` over the ten flats against
`runs/exp170e` and over the pupil's eight against `runs/exp177d`; written at 10:12): 6 of the 10 items as expected.
U4Pn dies cut off 42 times in the ten flats against U4P's 55 (25 robust and 17 nominal against 38 and 17): less
often (item 1 ✓), not half as often (item 2 ✗). It dies 77 times in the six flats against 87 (item 3 ✓) and 31 in
the four held out against 42 (item 4 ✓): 108 in the ten against 129, 81 robust and 27 nominal against 97 and 32. Its
energy, paired by arena over both worlds in the ten flats, is above U4P's, +0.195 ± 0.122 an arena (item 5 ✓), by
1.6 times the error (item 6 ✗). It dies astray 52 times against 53 (item 7 ✗): the deaths it saves are asleep (70
to 54) and stuck (5 to 2). exp177's pupil with it dies cut off 30 times in its eight flats against 36 (item 8 ✓),
but dies 90 times there against 88 (item 9 ✗), 68 robust and 22 nominal against 60 and 28; its energy, paired by
arena with its own without, is +0.079 ± 0.132 (item 10 ✓): −0.195 ± 0.197 robust, +0.352 ± 0.175 nominal.

![U4P's and U4Pn's deaths in the ten flats by kind, robust and nominal, and U4Pn's energy paired by arena with
U4P's](images/exp181-ten.png)

Where both live (1108 of the 1280 arena-worlds), U4Pn walks 9.6 m more an arena, lies 79 s less and eats 0.55
meals more: the floor past the doorways left to its frontier finds it plates. In the pupil's eight flats U4Pn dies 82
times (63 robust, 19 nominal; 28 cut off) against U4P's 101 (79, 22; 42): the teacher now dies less often than
exp177's pupil (88; 60, 28; 36).

![exp177's pupil's deaths in its eight flats without and with --look-near, and its energy with it paired by arena
with its own without](images/exp181-pupil.png)

The pupil with `--look-near` saves its cut-off deaths only nominal (18 to 12; robust 18 and 18). Robust it dies
asleep more often (21 to 30) and stuck (2 to 5). Where both live (895 of 1024) it walks 8.4 m more, lies 73 s less
and eats 0.72 meals more, but touches things awake 22 ± 3 s more an arena and is hit 0.45 ± 0.07 times more: the
frontier the shorter look leaves behind what it stood close to draws a network that never met such maps to it.

**Lessons.** A look that stops at a near reading saves the teacher a sixth of its deaths (129 to 108), most of them
asleep: the next room's floor stays frontier, and the plates there are found. Its cut-off deaths fall by a quarter
only, the rest from the band's other sources: the margin a ray leaves free before its reading (0.35 m, meant), or
cells no ray reached. The same network with its map made with the flag gains nominal and loses robust: a change to
the pupil's inputs needs its teaching to change too.

**Decision** (by the plan's). U4Pn dies fewer than 87 times in the six flats (77), its energy above U4P's: `n`
joins the teacher, and its pupil is distilled anew by exp177's recipe (exp182, running). The pupil with the flag
dies 90 times, not fewer than 88: exp177's pupil's map stays without it. The cut-off deaths fall by less than a
third (42, more than 36): the band's other source comes next. Which one is said by U4Pn's cut-off deaths: films of
two of them, each blind cell put down to the ray that first looked at it.

**Addition** (10:45 on 22.12: the films of two of U4Pn's cut-off deaths, `runs/exp181b` by `spider.blind_why`; its
cut-off deaths split by the floor they had seen, `spider.deaths_compare`'s new sealed line, against U4P's in
`runs/exp170e`; their plates from `plates.tsv`). Most cut-off deaths are not the band's. In both films the flat was
looked over and the frontier gone; of their blind cells the near limit gave only 41 and 25, the margin band before a
reading 455 and 423, the floor behind the reading 291 and 352 (the pupil's film without the flag: 185, 153 and
201). Of U4Pn's 42 cut-off deaths only 9 had seen less than 95 % of the floor (sealed: 7 robust, 2 nominal),
against U4P's 24 of 55: the shorter look unsealed most flats. The other 33 (U4P's 31) died in flats looked over,
23 of them knowing 3 of their 4 plates, and 28 of them (U4P's 24) with a lit plate whose floor their map held while
its tag went unread, lit so for 283 s to 12010 s (median 914 s).

![U4P's and U4Pn's deaths in the ten flats: not cut off, cut off sealed (under 95 % of the floor seen), and cut off
in a flat looked over, with a lit plate's tag unread or without one](images/exp181-cut.png)

So the band's other source could save at most U4Pn's 9 sealed deaths. The 33 in flats looked over need the tags
read: reading them within 3 m and 75° off, U4P died 47 times in its six flats against 87 (exp173).

**Decision** (changed by the addition). The band waits; the tags' reading comes first: the robot session that
measures it (`session.py --tags`, [Tags session](Robot-sessions)), then the teacher with the reading measured, or
tags on wedges if it is no wider than the assumption.

## 182. The pupil of the teacher whose look stops at the camera's near limit (2026-12-22, done: dies more, tags unread)

**Question.** With `--look-near` the teacher dies 108 times in the ten flats against U4P's 129, and 77 times against
87 in the six flats U4 was tuned in, its energy above U4P's (exp181), so by exp181's Decision `n` joins the teacher:
U4Pn (MIFOD5KG35B50L05Z60U4Pn). exp177's pupil, its map made with `--look-near` but distilled without it, gains
nothing from it: in flats 1 to 6 it dies 67 times against its own 58, and 18 times cut off against 16. Distilled by
exp177's recipe from U4Pn, does the pupil copy its teacher, in its deaths in the eight flats and over the 20 cells?

**Seen before this plan** (10:02 on 22.12): exp181's runs, but for the pupil's in flats 7 and 9 (the Mac, ending
about 10:45); none of this plan's runs.

**Setup.** `EXP=exp182 CELLS=1 P=2 FLATS="1 3 4 5 2 6 7 9" pc/pupil.sh pc2 "" MIFOD5KG35B50L05Z60U4Pn` on pc2 at
pueue priority 2 (tasks 3133 to 3160 and 3181 to 3184): the pupil PWF8DKCRSMIFOD5KG35B50L05Z60U4PnU-s1 distilled as
exp177's (`--look-near` comes with the teacher's letters, and the pupil's scores read it from its args.json), grafted
(…U4PnUT-s1), its distil_fit in each world (`runs/fit182-…`), `spider.deaths` at k0 over 6 hours in the eight flats
exp177's pupil was judged in (`runs/exp182d`) and its 20 cells (`runs/exp182`). FLATS narrowed pupil.sh's cells to
the eight, so home's and flat 8's were queued apart; pupil.sh no longer passes FLATS on to them. U4Pn's own 20 cells
(`OUT=exp182 P=1 pc/teacher.sh cells pc2 "" MIFOD5KG35B50L05Z60U4Pn:all`, tasks 3161 to 3180) to pair them with.
Compared by arena with U4Pn's deaths (`runs/exp181`) and exp177's pupil's (`runs/exp177d`) by
`spider.deaths_compare` and `spider.deaths_known`, the cells by `spider.paired --cells`. The distil should end by
about 13:00, the deaths by about 14:30 and the cells by about 16:00.

**Expected** (in the eight flats U4Pn dies 82 times, 63 robust and 19 nominal, 28 of them cut off; exp177's pupil 88,
60 and 28, 36 cut off), written at 10:02:

- The pupil dies fewer than 88 times in the eight flats: 50 %.
- It dies no more than a fifth more often than U4Pn in each world (75 robust and 22 nominal or fewer): 35 %.
- Its energy, paired by arena with U4Pn's over both worlds in the eight flats, is not below it by more than twice the
  error: 50 %.
- Paired by arena with exp177's pupil's over both worlds there, its energy is above it: 50 %.
- It dies cut off fewer than 36 times: 55 %.
- Its fit robust: where the teacher gets up as a charge stops, the pupil does too at once in 0.95 or more: 80 %.
- Over the 20 cells, paired with U4Pn's, it trails by under 0.3 in each world: 50 %.

**Decision** (set now). If the second and third hold, U4Pn's pupil is the newest teacher's pupil, and its seeds 2 and
3 follow; exp177's seeds 2 and 3 (running since 08:34) then say only how far the seeds spread. If it dies more than a
fifth more often than U4Pn in a world, its deaths where U4Pn lives (`spider.deaths_known`, cut off or not, films of
two) say what it did not learn, before more seeds. If its cells trail by more than 0.3 in a world, the flats past the
eight say where.

**Actual** (the last run ended at 12:21 on 22.12 on pc2; `spider.deaths_compare` and `spider.deaths_known` over the
eight flats against U4Pn's runs on pc2, exp181's and, for flats 5 and 7, exp183's reruns; `spider.paired --cells` over
the 20 cells; written at 12:35): 4 of the 7 items as expected. The pupil dies 95 times in the eight flats, 69 robust
and 26 nominal, against U4Pn's 82 (63 and 19) and exp177's pupil's 88 (60 and 28) (item 1 ✗). Nominal it dies more
than a fifth more often than U4Pn, 26 times against 22 at most (item 2 ✗). Its energy, paired by arena with U4Pn's
over both worlds, is −0.125 ± 0.157 an arena (item 3 ✓; robust −0.257 ± 0.233, nominal +0.007 ± 0.210), and paired
with exp177's pupil's +0.023 ± 0.153 (item 4 ✓, a tie). It dies cut off 41 times, 23 robust and 18 nominal, against
U4Pn's 28 and exp177's pupil's 36 (item 5 ✗). Where the teacher gets up as a charge stops, it does too at once in
0.990 robust (item 6 ✓) and 0.986 nominal. Over the 20 cells, paired with U4Pn's, it trails by 0.068 ± 0.125 robust
and leads by 0.143 ± 0.105 nominal, winning one cell (flat 3 at k0.5) and losing none (item 7 ✓).

![exp182: U4Pn's, its pupil's and exp177's pupil's deaths in the eight flats by kind, robust and nominal, and the
pupils' energy paired by arena with U4Pn's](images/exp182-deaths.png)

Where U4Pn lives, the pupil dies 36 times robust and 21 nominal (14 of them asleep). By those deaths it knew 3.69
plates robust and 3.52 nominal, where U4Pn knew 5.25 and 5.14 by the same time, and its map held no frontier over the
floor held free in 17 and 14 of them. In each of the 14 nominal ones a frontier was left over floor not held free, the
map cut off, and in 13 of them it had seen 95 % of the floor or more. Knowing fewer plates is how either of them dies:
where U4Pn dies and the pupil lives (30 robust, 14 nominal), U4Pn knew 3.00 and 2.86 plates, the pupil 4.17 and
4.36. Of the pupil's 18 nominal deaths asleep, 14 were by a plate with no frontier left (U4Pn's: 8 of 12). Where both
live (885 of the 1024 arena-worlds) the pupil walks 6.3 m less over a life and spends 15 s more touching awake, and
these arenas hold only 0.064 of its energy difference: what it lacks, it loses where one of them dies. In the fit,
where the teacher gets up as a charge stops the pupil lies on 0.53 times an episode robust and 0.94 nominal (32
episodes of 6 hours each), 1056 and 1017 s each time, against exp177's pupil's 0.28 and 0.16; it lies down where the
teacher stays up 6.4 and 5.5 times an episode (exp177's pupil 3.1 and 1.6), nearly all within 0.4 m of its plate.
Of exp177's pupil's runs, flats 2 and 6 ran on pc1 and flats 7 and 9 on the Mac: the teacher's runs give the same
bytes on the Mac and on pc2 (exp183), a pupil's were not checked.

**Lessons.** Distilled by exp177's recipe from U4Pn, the pupil copies its teacher's energy and its cells (it leads
them nominal), not its deaths: it dies 13 times more often, most of the extra nominal, asleep by a dark plate,
knowing fewer plates than its teacher by then, its map's frontier cut off. The teacher's `--look-near`, which took
the cut-off deaths from 55 to 42 in the ten flats (exp181), does not do so for its pupil: 41 in the eight flats
against exp177's pupil's 36. Both pupils are cut off more often than their teachers with the same map: what they do
while mapping, not the map's rules alone, leaves floor unheld across a way. The fit adds that this pupil lies on
after a charge twice to six times as often as exp177's, a smaller loss than the cut-off deaths.

**Decision** (by the plan's). Nominal it dies more than a fifth more often than U4Pn, so before more seeds its deaths
where U4Pn lives say what it did not learn: by `spider.deaths_known` it knew fewer plates, its map cut off. Films of
two of those 14 nominal arenas, flat 1's 2000134 (a flat U4 was tuned in) and flat 9's 2000115 (held out), where it
dies asleep knowing 3 of 4 plates and U4Pn knew all 4 (pc2 3219 to 3222 by the new `pc/pupil_films.sh`, 8cf32f7;
`runs/exp182f`), with its map drawn by `spider.map_diag` as its frontier ran out and as it died, say how the map got
cut off. Its cells trail by less than 0.3 in each world, so the flats past the eight are not needed. U4Pn's pupil is
not yet the newest teacher's pupil.

**Addition: the films** (written at 13:22 on 22.12; `/tmp/x113/film182.py`, `unread182.py`, `unread182b.py`,
`fig182films.py`). No map was cut off. In both films the pupil had looked over the floor, 3761 and 3947 free cells,
all but 9 and 12, and its last aim at a frontier was at 584 s in flat 1 and 779 s in flat 9. What frontier its map
held at death lay at or in the walls: 15 cells in flat 1, 93 % of them within 0.1 m of a true surface and 8 in the
outer wall (the camera's readings past the walls, issue 57), none in flat 9. That is what the Actual's "cut off"
counted. What the pupil missed was a plate's tag. In flat 1 it knew plates 3, 2 and 0 by 241 s, and its map held
plate 1's floor from 106 s, but it never read its tag: plate 1 was lit for 1136 s of its life so held. Its last
frontier aim gone, it went to a plate held dark, lay down at 626 s with 0.31 and died asleep at 1242 s, on plate 0
gone dark, with plates 3 and 2 relit by then. U4Pn read plate 1's tag at 107 s and knew all four. In flat 9 it knew
plates 0, 1 and 2 by 277 s and held plate 3's floor from 616 s, lit for 826 s of its life so held, but never read its
tag; it lay down by a plate held dark at 795 s with 0.32 and died at 1441 s. U4Pn read plate 3's tag first, at 181 s.

![exp182's films: the pupil's map as it dies in flat 1's arena 2000134 and flat 9's 2000115, each with a lit plate
whose floor its map held and whose tag it never read](images/exp182-films.png)

The same lottery kills U4Pn. Where the pupil dies and U4Pn lives, a plate's floor held and its tag unread is in 13 of
the 36 robust deaths and 12 of the 21 nominal; where U4Pn dies and the pupil lives, in 16 of 30 and 6 of 14. Over
all 512 arenas a world, the pupil ends its lives with 81 such plates robust and 75 nominal, U4Pn with 68 and 68:
paired by arena +0.025 ± 0.020 and +0.014 ± 0.023, within twice the error. Tags are almost never read before their
floor is held (1 or 2 cases). The pupil's 57 deaths where U4Pn lives against U4Pn's 44 where it lives are about 1.3
errors apart.

**Lessons.** The pupil reads tags no worse than its teacher; its routes differ, and a route that passes a plate
without reading its tag kills either of them. The Actual's cut-off deaths were frontier cells at or in the walls, not
floor sealed off behind a doorway.

**Decision.** Seeds 2 and 3 (exp185) say whether seed 1's 95 deaths are the seed's or the recipe's. What both brains
need is the tags' reading: the robot session that measures it stays first.

## 183. The teacher sets out sooner for a lit plate far along its way (2026-12-22, done: neither joins, more die)

**Question.** Of U4Pn's 108 deaths in the ten flats (exp181), 52 are astray, 30 of them walking for a plate held lit.
9 of those 30 woke on a dark plate at the battery `--teach-wait 0.3` waits down to (0.296: lying on a plate that has
charged it, the teacher waits there for it to relight while its battery is above 0.3, then gets up for a plate held
lit), walked 6.8 to 10.3 m for the lit plate and died 0.12 to 2.69 m short. The teacher waits down to the same battery
however far the plate it would get up for lies. Priced dearer, the walk was given up and more died lying on (exp172);
setting out sooner was never tried. With `--teach-wait-far B` (63b26ef, letter `f`) it waits only above B when that
plate lies 4 m or farther along its way: the way's length as the pupil senses it, capped at 4 m, so that a pupil can
copy the rule. Below B it sets out. Does the teacher die less often with B 0.4 or 0.5, and what do the relights it no
longer waits for cost it?

**Seen before this plan** (11:14 on 22.12): exp181's runs (U4Pn's deaths.tsv in the ten flats, listed by
`/tmp/x113/wake183c.py`); none of this plan's runs. The 9 (flat, world, arena): 9 robust 2000161, home robust
2000161, 9 robust 2000163, 4 nominal 2000140, 5 robust 2000163, 6 robust 2000158, 5 robust 2000121, 3 robust 2000158
and 7 robust 2000158. Each lived 92 to 95 s after it woke, at 0.072 to 0.110 m/s, its battery falling 0.0031 to
0.0032 a second. At that pace and drain, setting out at 0.4 instead would have carried each 2.4 to 3.6 m farther,
past its shortfall, and at 0.5 4.7 to 7.1 m, if its way was 4 m or longer as it woke: all 9 walked 6.8 m or more,
but two woke 3.6 and 3.9 m from their goal as the crow flies. Of the other 21, 14 woke lower (0.14 to 0.28), 2 at 0.34
and 0.36, and 5 in their first 500 s at 0.42 to 0.85; the rule is not aimed at them. The price: lying, the robot
spends about 0.0005 of its battery a second, so the rule gives up about 200 s of waiting for the plate to relight at
0.4 and 400 s at 0.5, and a robot whose plate would have relit then walks 4 m or more instead.

![U4Pn's 30 deaths astray making for a lit plate, the battery as each last woke against how far short it died; for
the 9 woken at the wait's 0.3, how far setting out at 0.4 or 0.5 would have carried each](images/exp183-wakes.png)

**Setup.** U4Pn with `--teach-wait-far 0.4` and `0.5` (MIFOD5KG35B50L05Z60U4Pnf40 and …f50): `OUT=exp183 P=2
pc/teacher.sh deaths pc2 "" MIFOD5KG35B50L05Z60U4Pnf40:all MIFOD5KG35B50L05Z60U4Pnf50:all MIFOD5KG35B50L05Z60U4Pn:5
MIFOD5KG35B50L05Z60U4Pn:7`, all ten flats, k0, 6 hours, to `runs/exp183`, on pc2 (tasks 3185 to 3206). U4Pn's flats
5 and 7 are rerun there because exp181's ran on the Mac, which does not give the PCs' results. Compared by arena with
U4Pn's (`runs/exp181`, flats 5 and 7 from `runs/exp183`) by `spider.deaths_compare` and `spider.deaths_known`. The runs
should end by about 12:30.

**Expected** (U4Pn in the ten flats as exp181 ran them: 108 deaths, 81 robust and 27 nominal; 54 asleep, 52 astray
and 2 stuck; 30 astray making for a lit plate, 9 of them woken at the wait's 0.3; the rerun of flats 5 and 7 may move
these a little), written at 11:14:

- Each arm lives in at least half of the arenas (by world) where U4Pn died astray woken at the wait's 0.3: f40 60 %,
  f50 65 %.
- Each dies astray making for a lit plate less often than U4Pn: f40 70 %, f50 65 %.
- Each dies less often than U4Pn in the ten flats: f40 55 %, f50 45 %.
- Each one's energy, paired by arena with U4Pn's over both worlds in the ten flats, is not below it by more than twice
  the error: f40 85 %, f50 75 %. Above it: f40 50 %, f50 40 %.
- Each dies asleep no more than 5 times more often than U4Pn: f40 75 %, f50 60 %.
- f40 dies less often than f50: 55 %.

**Decision** (set now). Of the two arms, the one that dies less often joins the teacher, if it dies less often than
U4Pn in the ten flats and its energy is not below U4Pn's by more than twice the error; ties within 5 deaths go to the
higher energy. Its pupil then waits for exp182's Actual (whether U4Pn's pupil copies U4Pn). If neither joins, but the
arms live where U4Pn died woken at 0.3, films of two arenas where an arm dies and U4Pn lives say what setting out
sooner costs. If they do not live there either, films of two of the 9 say why. The tags' reading (exp181's Decision)
stays first for the robot session either way.

**Actual** (the last run ended at 11:39 on 22.12 on pc2; `spider.deaths_compare` over the ten flats against U4Pn,
`/tmp/x113/an183.py` for the 9; written at 11:50): 3 of the 13 items as expected. U4Pn's flats 5 and 7 rerun on pc2
gave the same bytes as exp181's on the Mac (`deaths.tsv`), so its counts stand: 108 deaths, 30 astray making for a
lit plate, the same 9 woken at 0.3. Neither arm lives in any of the 9 (item 1 ✗ ✗): f40 dies there astray 6 times
and asleep 3 times, f50 astray 4 times, asleep 4 times and stuck once. Each dies astray making for a lit plate less
often, f40 29 times and f50 27 against 30 (item 2 ✓ ✓), none and one of them woken at 0.3. Each dies more often than
U4Pn, f40 114 times (86 robust, 28 nominal) and f50 116 (89, 27) against 108 (81, 27) (item 3 ✗ ✗). Their energy,
paired by arena with U4Pn's over both worlds, is below it by more than twice the error: f40 −0.079 ± 0.029 an arena,
f50 −0.666 ± 0.041 (item 4 ✗ ✗ ✗ ✗). They die asleep 61 and 64 times against 54 (item 5 ✗ ✗). f40 dies less often
than f50 (item 6 ✓).

![U4Pn's, f40's and f50's deaths in the ten flats by kind, robust and nominal, and the arms' energy paired by arena
with U4Pn's](images/exp183-ten.png)

Where both live (1163 and 1161 of the 1280 arena-worlds), f40 walks 1.5 m more an arena and lies 11 s less; f50
walks 43.6 m more, lies 319 s less, and spends 0.85 of a battery more for 0.28 more taken. A lit plate 4 m or more
along the way is what most waits on a dark plate have in these flats: at 0.5 the teacher gives up most of its waits
for a relight and walks, and the walks cost more than the waits saved. In the 9 the deaths move rather than go. In
3 robust 2000158 f40 set out at 0.42, but its life had parted from U4Pn's at an earlier wait, and its lit plate was
9.6 m off, not 3.6: it died 0.5 m short after 10 m. In 9 robust 2000161 it set out at 0.40, 3.0 m from the lit
plate as the crow flies, walked 9.1 m and died lying 6.8 m from it.

**Lessons.** Setting out sooner does not save the robots that die walking 7 to 10 m for a lit plate: their deaths
move to other times, or to lying down short of it. A rule keyed to a lit plate 4 m along the way fires at most waits
in these flats, not at the few it was aimed at, and each relight given up costs a walk. What the 9 die of, the way
or the battery, is for the films to say.

**Decision** (by the plan's). Neither arm joins: both die more often than U4Pn (114 and 116 against 108), their
energy below U4Pn's by more than twice the error. They do not live in the 9 either: films of two of them, 3 robust
2000158 and 9 robust 2000161, U4Pn's and f40's in the robust world (pc2 3207 to 3210, `runs/exp183/*-robust.csv`),
say why. U4Pn stays the teacher (exp182 distils its pupil), and the tags' reading stays first for the robot session.

**Addition: the films** (written at 11:55 on 22.12; `/tmp/x113/fig183films.py`). In both arenas f40 lives as U4Pn does
until it gets up from a dark plate at 0.40, where U4Pn lies on to 0.29, 200 s more. Setting out sooner, f40 reaches the
plate it sets out for, the only one held lit then (7.1 and 7.5 m off as the crow flies), with 0.08 and 0.03 left; but
the plate holds 0.35 and 0.31, about what the walk to it cost (0.32 and 0.37), and goes dark under it. In flat 3 the
charge stops at 0.42, above the far wait, and the teacher gets up as a charge stops: it sets out at once for a plate 9.6
m along the way and dies 0.55 m short. In flat 9 the charge stops at 0.34 with no plate held lit: it lies on and dies
asleep at 2755 s. Two plates relit at 2441 and 2461 s, 6.3 and 6.8 m off, when it had 0.15 left, too little for the
walk, and its memory held one lit only at 2697 s, with 0.03. (The Actual took the plate held lit as it died, 3.0 m from
where it set out, for the one it set out for.) U4Pn, setting out at 0.29, dies 0.70 m short of another plate, 3.6 m off
through a doorway, in flat 3, and 2.1 m short of f40's in flat 9.

![exp183's films: U4Pn's and f40's tracks after they part, on flat 3 and flat 9, and their batteries from 1400 s
on](images/exp183-films.png)

**Lessons.** In both arenas the plate f40 reaches lies 4.6 m or more from every other, and holds about what the walk to
it costs (7 to 10 m of way, 0.3 to 0.4 of a battery); and the robot had spent the flat's store by then (flat 9's four
plates held 1.43 at the start and 0.52 as the arms part, flat 3's six 1.82 and 1.30). When it sets out decides only
where it dies. One plate refills 1.04 batteries an hour and a robot lying uses 1.80 (the world audit, exp129), so it
must go round three or more, and a round with a far plate in it costs about what it brings. The `trace_plot` map drew
flat 3's arena with 4 plates, not the film's 6 (the `--charger-area` count): it now takes the count from the trace.

**Decision.** No more rules on when to get up: pricing the walk (exp172) and setting out sooner (exp183) only move these
deaths.

## 184. A teacher that waits at the plate its battery lasts (2026-12-22, done: does not join, slow walks cost more)

**Question.** Of U4Pn's 54 deaths asleep in the ten flats (exp181), 22 had a frontier left, and in 21 of those the
plate held lit as it died was truly lit, 2.3 to 13.7 m off as the crow flies. Films of five of them (`runs/exp181a`,
4 robust and 1 nominal; `/tmp/x113/film181a.py`, `plates181a.py`, `check184.py`) tell one story. The robot lies down
on a plate with almost no battery and charges 0.26 to 0.28 of one before the plate runs dry (or it lies down by a
dark plate with 0.30 or 0.32). It is left with 0.29 to 0.41 of a battery, 580 to 810 s of lying, and every plate it
knows held dark. The nearest of them is the one it lies on, and the memory's wait there (1200 s; 681 and 981 s at the
two dark plates) is longer than its battery lasts. The memory holds a plate dark for 1200 s after the robot emptied it
or found it dark, the world's longest dark time; but a plate relights once half refilled, 600 to 1200 s after it
emptied, each at its own pace (615 to 1146 s in these films). So the first plate the memory holds lit had relit 151
to 572 s before, and by then the battery cannot pay the walk with `--lit-afford`'s 0.05 to spare. The robot lies on
until it dies.

`--dark-relight 50 --dark-afford` (the letters E50A; exp145 and exp146, commit 31ad39f) shows instead, of the plates
held dark, the nearest whose walk (50 s of lying a metre, as the crow flies) and the wait the memory leaves on arrival
its battery lasts lying; and, if it lasts none, the cheapest. The memory's wait is the world's longest, so a plate the
battery lasts will have relit before it runs out, unless the walk costs more than priced; the cheapest is the
likeliest to relight in time. By hand, as the charge stops or the robot lies down in each film, it shows another
plate than the one the robot lies on, and that plate had relit or relit in time (figure): in flat 3 plate 0, 2.41 m
off, at a cost of 767 s of the 810 the battery lasts, relit 234 s later; in flat 4 plate 2, 569 s of 581, lit for
70 s already; in flat 6 plate 2, 570 s of 632, lit for 102 s; at home plate 1, 505 s of 585, relit 37 s later; in
flat 5 none lasts, and the cheapest, plate 6 (695 s of 603), had been lit for 98 s. The teacher gets up for it: as
a charge stops, and at a plate that never charged it, `--teach-wait` keeps it lying for no plate shown elsewhere.

E50 alone, always the cheapest, lost (exp145: it ate more often but stored less, walked more and died more often).
E50A was dropped at exp146's two-arena pilot, on the teacher before B50, L05, Z60, U4, P and n, and never run at
scale. J600 (exp164) showed the nearest plate held dark for 600 s or more, which had seldom relit: a gamble that lost.
E50A walks only to a plate sure to relight before the battery runs out, the walk counted, or failing one to the
likeliest. It is not a rule on when to get up (exp183's Decision) but on which plate to wait at, the second way
exp164's Decision left. Does U4Pn with E50A die less often, and score no less?

**Seen before this plan** (12:17 on 22.12): exp181's deaths.tsv of U4Pn in the ten flats, the five films of
`runs/exp181a` and their traces, exp145's, exp146's and exp164's Actuals; none of this plan's runs.

![U4Pn's five films of deaths asleep with a plate held lit: the battery from before the last lie-down to death, when
the first plate held lit after it truly relit and when the memory held it lit, what --lit-afford needed for it, and
E50A's pick by hand](images/exp184-films.png)

**Setup.** MIFOD5KG35B50L05Z60U4PnE50A, `pc/teacher.sh deaths` at k0 over 6 hours, both worlds, to `runs/exp184`,
each flat on the machine that ran U4Pn's in exp181 (the Mac does not give the PCs' results): home, 1, 2, 3, 4, 6, 8
and 9 on pc2, 5 and 7 on the Mac. Its films of the five arenas over 3600 s on pc1, where U4Pn's ran
(`FILM_WORLD=robust` for the four robust ones). Compared by arena with U4Pn's `runs/exp181` by `spider.deaths_compare`
and `/tmp/x113/asleep181.py`. exp181's runs took 11 to 22 minutes, so these should end by about 13:00.

**Expected** (U4Pn in the ten flats: 108 deaths, 81 robust and 27 nominal; 54 asleep, 52 astray and 2 stuck), written
at 12:17:

- In at least 3 of the five filmed arena-worlds E50A outlives U4Pn's death (2762, 3216, 1480, 3118 and 1560 s): 70 %.
- Of the 21 arena-worlds where U4Pn died asleep with a plate held lit and a frontier left, E50A lives in at least 10:
  55 %.
- E50A dies less often than U4Pn in the ten flats: 60 %.
- Its deaths asleep fall by 10 or more (to 44 or fewer): 55 %.
- Its deaths astray rise by 5 or fewer (to 57 or fewer): 55 %.
- Its energy, paired by arena with U4Pn's over both worlds in the ten flats, is not below it by more than twice the
  error: 70 %. Above it: 50 %.

**Decision** (set now). If E50A dies less often than U4Pn in the ten flats and its energy is not below U4Pn's by more
than twice the error, it joins the teacher: its 20 cells run against U4Pn's (exp182's), and its pupil waits for
exp182's Actual. Else films of two arenas where it dies and U4Pn lives say why: the plate it chose still dark, the
walk dearer than priced, or a choice that flips as the battery falls on the way.

**Actual** (the last run ended at 12:34 on 22.12; `spider.deaths_compare` over the ten flats against U4Pn's exp181
runs, `/tmp/x113/an184.py` for the 21 and the five filmed arena-worlds; written at 13:19): 3 of the 7 items as
expected. E50A outlives U4Pn's death in 3 of the five filmed arena-worlds (item 1 ✓), but lives in only 9 of the 21
where U4Pn died asleep with a plate held lit and a frontier left (item 2 ✗). It dies 112 times (81 robust and 31
nominal) against U4Pn's 108 (81 and 27) (item 3 ✗): asleep 59 times against 54 (item 4 ✗), astray 48 against 52
(item 5 ✓), stuck twice as U4Pn, and 3 times out of reach (no plate lit as it last woke was within its reach by the
true way), which U4Pn never is. Its energy, paired by arena with U4Pn's over both worlds, is −0.053 ± 0.051 an arena:
not below U4Pn's by more than twice the error (item 6 ✓), nor above it (✗). Where both live (1151 of the 1280
arena-worlds), E50A eats 0.15 more meals an arena and walks 1.5 m more.

![E50A's and U4Pn's deaths in the ten flats by kind, robust and nominal, and E50A's energy paired by arena with
U4Pn's](images/exp184-ten.png)

Films of two robust arenas where E50A dies and U4Pn lives (pc1, tasks 175 to 178, `runs/exp184/*-robust.csv`;
`/tmp/x113/film184b.py`, `walks184.py` and `fig184films.py`) say the walk cost more than it was priced. In flat 8,
arena 2000106, E50A went at 1126 s to the farther dark plate 2. At 1341 s plate 0, 7.38 m off as the crow flies, was
held lit, its walk priced 0.185 with `--lit-afford`'s 0.05 to spare against the battery's 0.255; the walk, 7.5 m in
80 s, cost 0.248. It arrived with 0.007, never got above 0.33 again and died at 2355 s; U4Pn lives through the film
(2700 s). In flat 6, arena 2000121, its last walk, to plate 0 1.43 m off as the crow flies, was priced 0.036 but took
5.8 m of way in 63 s and cost 0.201. It lay down with 0.292, 584 s of lying, where the memory's wait was 721 s; the
plate relit about 45 s after it died at 2576 s. Each time E50A chose the right plate. Both robots walk slowly (forward
gain 0.65; 1 is the real robot on the parquet), and so do all the robust films: over every teacher's film so far with
walks to a plate in it (`/tmp/x113/pace_gain.py`), the median of the 226 nominal ones (forward gain 1.02 on average)
walks 7.2 s a metre and spends 51.3 s of lying a metre as the crow flies, about WALK's 50, while the median of the 16
robust ones (gain 0.63) walks 11.0 s a metre and spends 88.8 s of lying. In the robust films the pace follows the
forward gain (correlation −0.99).

![exp184's films: U4Pn's and E50A's batteries in flat 8's arena 2000106 and flat 6's arena 2000121, E50A's walks to a
plate drawn thick, with what the fatal ones cost](images/exp184-e50a-films.png)

**Lessons.** E50A picks the right plate to wait at, but every price the teacher sets is a nominal robot's: a slow
robot's walk costs up to about twice its price, and a detour costs the way walked, not the crow line. Waiting at the
plate the battery lasts traded deaths astray for deaths asleep (59 asleep against 54, 48 astray against 52).

**Decision** (by the plan's). E50A does not join: it dies more often than U4Pn (112 against 108), though its energy is
not below U4Pn's by more than twice the error. The films say the walk is dearer than priced for a slow robot, so
exp186 prices each robot's walks at its own pace, from the forward gain it learns, rather than dearer for every robot
(exp172's L15 and L25 lost).

## 185. Seeds 2 and 3 of U4Pn's pupil (2026-12-22, done: seeds die 95–118 vs 82; the pupil misses getting up)

**Question.** exp182's pupil of U4Pn, seed 1, dies 95 times in the eight flats against its teacher's 82, most of the
extra nominal (26 against 19), yet ties it on energy and over the 20 cells. Its films (exp182's Addition) show no map
sealed: it passed plates without reading their tags, a lottery that kills U4Pn too where the pupil lives, 44 deaths
against the pupil's 57, about 1.3 errors apart. exp177's seeds of U4P's pupil died 42, 62 and 66 times where U4P died
59 (exp177's Addition): one seed says little. Is seed 1's 95 the seed's or the recipe's?

**Seen before this plan** (12:50 on 22.12): exp182's Actual and its films, exp177's seeds; none of this plan's runs
(their distils started at 12:42).

**Setup.** exp182's recipe (exp177's) with seeds 2 and 3: `EXP=exp185 S=2 CELLS=1 P=2 FLATS="1 3 4 5 2 6 7 9"
pc/pupil.sh pc2 "" MIFOD5KG35B50L05Z60U4Pn` and the same with `S=3`, queued at 12:42 on pc2: distils 3229 and 3261,
grafts 3230 and 3262, fits 3231, 3232, 3263 and 3264, deaths in the eight flats 3233 to 3240 and 3265 to 3272
(`runs/exp185d`), cells 3241 to 3260 and 3273 to 3292 (`runs/exp185`). exp182's distil took 114 minutes, so the
deaths should end by about 15:00 and the cells by about 16:00. Compared by `spider.deaths_compare` with U4Pn's runs on
pc2 (exp181's, and exp183's reruns for flats 5 and 7) and with seed 1's (`runs/exp182d`); the cells by
`spider.paired --cells` against U4Pn's in `runs/exp182`.

**Expected** (U4Pn in the eight flats: 82 deaths, 63 robust and 19 nominal; seed 1: 95, 69 and 26), written at 12:50:

- The mean of seeds 2 and 3 is over 82 deaths: 60 %.
- The mean of the three seeds is 87 or fewer: 40 %.
- Each of seeds 2 and 3 dies more often nominal than U4Pn's 19: 55 %.
- The energy of each, paired by arena with U4Pn's over both worlds, is not below it by more than twice the error:
  70 %.
- Each trails U4Pn's cells by less than 0.3 in each world: 70 %.
- The three seeds span 15 deaths or more: 50 %.

**Decision** (set now). If the three seeds' mean is within 5 of 82 and no seed's energy is below U4Pn's by more than
twice the error, the recipe copies U4Pn: the seed with the fewest deaths in flats 1, 3, 4 and 5 (those U4 was tuned
in) becomes the newest teacher's pupil, flats 2, 6, 7 and 9 its check, and it is the brain for the robot until the
tags' reading changes the teacher. Else the seeds' fits and `spider.deaths_known` say what the distil misses.

**Actual** (written at 15:29 on 22.12). 3 of 6 held. The three seeds die 95, 98 and 118 times in the eight flats
against U4Pn's 82, 103.7 on average: seed 1's excess is the recipe's, not the seed's. Seed 3 also loses on energy and
in the robust cells. What the distil misses is mostly getting up: 0.5 to 1 times an episode the pupil lies on for about
1000 s where its teacher gets up as a charge stops.

| | U4Pn | s1 (exp182) | s2 | s3 |
|---|---|---|---|---|
| deaths | 82 | 95 | 98 | 118 |
| robust: asleep, astray | 63: 28, 35 | 69: 33, 30 | 72: 24, 42 | 87: 48, 33 |
| nominal: asleep | 19: 12 | 26: 18 | 26: 19 | 31: 22 |
| energy against U4Pn, both worlds | | −0.125 ± 0.157 | −0.176 ± 0.154 | −0.508 ± 0.166 |
| 20 cells against U4Pn, nominal | | +0.143 ± 0.105 | +0.048 ± 0.109 | −0.151 ± 0.122 |
| 20 cells against U4Pn, robust | | −0.068 ± 0.125 | −0.246 ± 0.119 | −0.860 ± 0.144 |

- The mean of seeds 2 and 3 is over 82 deaths ✓ (60 %): 108.
- The mean of the three seeds is 87 or fewer ✗ (40 %): 103.7.
- Each of seeds 2 and 3 dies more often nominal than U4Pn's 19 ✓ (55 %): 26 and 31.
- The energy of each is not below U4Pn's by more than twice the error ✗ (70 %): seed 2's is not; seed 3's is, by 3.1
  errors.
- Each trails U4Pn's cells by less than 0.3 in each world ✗ (70 %): seed 2 does (robust −0.246); seed 3 trails the
  robust cells by 0.860 and loses 5 of them.
- The three seeds span 15 deaths or more ✓ (50 %): 23.

![exp185: deaths of the three seeds of U4Pn's pupil and of U4Pn in the eight flats, and their
energy](images/exp185-deaths.png)

*Left and middle: the deaths in the eight flats by kind, robust and nominal. Right: each seed's energy, paired by arena
with U4Pn's over both worlds; the bars are twice the error.*

What the distil misses, from `spider.distil_fit --events` (32 episodes of 6 hours in each world, the pupil driving;
`runs/fit182-*-s1-r[01].txt` and `runs/fit185-*-s[23]-r[01].txt`):

| an episode, the pupil driving | s1 nominal | s1 robust | s2 nominal | s2 robust | s3 nominal | s3 robust |
|---|---|---|---|---|---|---|
| the teacher gets up as a charge stops | 65.78 | 52.97 | 61.94 | 58.09 | 61.03 | 53.00 |
| of them, the pupil gets up late | 0.94 | 0.53 | 1.00 | 1.00 | 0.94 | 0.84 |
| it lies on after each late one (s) | 1017 | 1056 | 1103 | 1018 | 913 | 1098 |
| it lies down where the teacher stays up | 5.47 | 6.41 | 3.41 | 6.94 | 5.22 | 10.19 |
| it sleeps where the teacher does not, before any charge | 17.8 % | 0.0 % | 0.0 % | 0.2 % | 5.2 % | 12.0 % |

The pupil gets up at once at 98 to 99 % of the teacher's calls as a charge stops; the late ones cost it 560 to 1100 s
of lying on an episode. Nearly all its lie-downs where the teacher stays up are within 0.4 m of its plate. Where the
teacher gets up after a charge with the battery at its wait (0.3) or below, 0.2 to 0.7 times an episode, the pupil is
nearly always late, but only by 19 to 119 s. `spider.deaths_known`, robust: U4Pn dies asleep knowing every plate 5
times, the seeds 9, 6 and 27; asleep by a plate with a frontier left, U4Pn 15 times and seed 3 29 times. Where one of
U4Pn and a seed dies and the other lives, the one that dies knew fewer plates.

Lessons:

- One seed says little: the three span 23 deaths. A change to the distil must be judged over three seeds.
- The late get-ups are back. exp131 found them rare (0.08 an episode of 2 hours); with U4Pn's teacher they are 0.5 to
  1.0 an episode of 6 hours. As exp131 found, the teacher calls to get up only at the decision the charge stops and to
  lie on at the two decisions of getting up after it, which the world ignores and whose inputs are nearly the stop's;
  a pupil that lay on past the stop is told to lie on.
- The excess deaths are asleep in seeds 1 and 3 (11 of 13, 30 of 36) and nominal asleep in all three (18, 19 and 22
  against 12), as lying on would make them; seed 2's robust excess is not (asleep 24 against 28).

**Decision** (by the rule). The seeds' mean, 103.7, is not within 5 of 82, so the fits and `spider.deaths_known` say
what the distil misses: getting up as a charge stops. exp191 tries to mend it without changing the teacher: the sleep
output is not taught at the decisions of getting up, where the world ignores it, so the stop's call to get up no
longer meets two calls to lie on with nearly its inputs (exp131's hold made them calls to get up, and the pupil lay on
more).

## 186. A teacher that prices its walks at its own pace (2026-12-22, done: does not join, slow robots die asleep)

**Question.** U4Pn's robust deaths gather in the slow robots. The robust world gives each arena its own gains,
1 + 0.3 of a normal clipped to 0.5 to 1.5 (`world2d.robust_sensor`; forward 1 is the real robot on the parquet, 0.150
m/s), the nominal world 1 ± 0.1. In the ten flats (exp181) U4Pn dies in 50 of the 100 robust arena-worlds whose
forward gain is below 0.7, against 31 of the other 540 robust ones and 27 of the 640 nominal (figure, a). The three
seeds at the clip's 0.5 die in 27 of their 30: 4 asleep and 23 astray, 15 of those making for a lit plate (7 woke at
the wait's 0.296, walked 6.8 to 7.3 m and died 0.03 to 2.0 m short) and 8 with none held lit, exploring from 0.45 to
1.0. Yet the teacher prices every walk as a nominal robot's: WALK, 50 s of lying a metre as the crow flies, and PACE,
8 s a metre, are the medians of the walks in exp142's films, all nominal, and exp184's films found a slow robot's walk
costing up to twice its price.

`--walk-gain G` (commit 27a7784, letter `g`) prices each robot's walks at its own pace: WALK and PACE times (G / ĝ)²,
where ĝ is the forward gain the robot has learnt of its body so far. The gains learn about the square root of the
body's (issue 59), so the square follows the body: with G 0.83, the forward gain learnt on average in both worlds, the
price of a metre 900 s in lies on how much slower than gain 1 the robot walks (figure, b; correlation 0.98 nominal,
0.99 robust). Of U4Pn's rules two read the price: `--lit-afford` (L05) shows a plate held lit only if the battery pays
the walk to it with 0.05 to spare, and `--lit-explore` (Z60) explores fed only while a frontier is left that the
battery reaches with 0.60 to spare. A slow robot lying on a dark plate is then no longer shown a far lit plate it
cannot pay for: with `--teach-wait 0.3` it waits on for the relight, which may turn deaths astray into deaths asleep.
Fed, it explores less far. A fast robot is shown farther plates and explores more readily. Without the flag the runs
are byte for byte U4Pn's (checked on flat 7). Does U4Pn with `--walk-gain 0.83` die less often, the slow robots most?

**Seen before this plan** (13:19 on 22.12): exp181's deaths.tsv of U4Pn in the ten flats (`/tmp/x113/gain_deaths.py`,
`gain_kinds.py`), exp184's films, the gains learnt in a 900 s score of flat 1 (`/tmp/x113/fig186plan.py`); none of
this plan's runs.

![(a) U4Pn's deaths in the ten flats by the arena's forward gain, each world; (b) the price of a metre with
--walk-gain 0.83 900 s in, against how much slower than gain 1 the robot walks](images/exp186-plan.png)

**Setup.** MIFOD5KG35B50L05Z60U4Png83, `OUT=exp186 P=3 pc/teacher.sh deaths pc2 "" MIFOD5KG35B50L05Z60U4Png83:F` for
F in home, 1, 2, 3, 4, 6, 8 and 9 (pc2 tasks 3293 to 3300) and the same on the Mac for 5 and 7 (1414 and 1415), k0,
6 hours, both worlds, to `runs/exp186`, queued at 13:13. The Mac gives the PCs' bytes (exp183's reruns), so U4Pn's
exp181 runs are the baseline: compared by arena by `spider.deaths_compare --flats` and by gain by
`/tmp/x113/gain_deaths.py`. exp181's runs took 11 to 22 minutes, so these should end by about 14:00.

**Expected** (U4Pn in the ten flats: 108 deaths, 81 robust and 27 nominal; in the robust arena-worlds below gain 0.7
50 deaths, 33 astray, 17 asleep; at gain 1 or more 7), written at 13:19:

- In the robust arena-worlds below gain 0.7 it dies less often than U4Pn's 50: 65 %. Fewer than 40: 35 %.
- Its deaths astray there fall below 33: 60 %.
- In the robust arena-worlds at gain 1 or more it dies 12 times or fewer: 75 %.
- It dies less often than U4Pn in the ten flats: 55 %.
- It dies 32 times or fewer nominal: 70 %.
- Its energy, paired by arena with U4Pn's over both worlds in the ten flats, is not below it by more than twice the
  error: 75 %. Above it: 45 %.

**Decision** (set now). If it dies less often than U4Pn in the ten flats and its energy is not below U4Pn's by more
than twice the error, g83 joins the teacher: its 20 cells run against U4Pn's (exp182's), and its pupil follows. Else,
if its deaths fall below gain 0.7 but rise at gain 1 or more, a one-sided price (never below WALK and PACE) is next.
Else pricing is not what kills the slow robots: films of two slow arenas say what does, and the report asks the user
whether a robot at half the parquet speed is one to plan for (a narrower robust spread of the gains).

**Actual** (the last run ended at 13:26 on 22.12; `spider.deaths_compare --flats` over the ten flats against U4Pn's
exp181 runs, `/tmp/x113/an186.sh` and `gain_deaths.py` by the arena's forward gain; written at 13:44): 3 of the 8
items as expected. In the robust arena-worlds below gain 0.7 g83 dies 54 times against U4Pn's 50 (items 1 and 2 ✗),
astray only 24 times against 33 (item 3 ✓) but asleep 30 times against 17. At gain 1 or more it dies 8 times against
7 (item 4 ✓). Over the ten flats it dies 124 times against 108 (item 5 ✗): robust 86 (52 asleep, 33 astray, 1 stuck)
against 81 (36, 44, 1), nominal 38 (28, 8, 2) against 27 (18, 8, 1) (item 6 ✗). Its energy, paired by arena with
U4Pn's over both worlds, is −0.147 ± 0.092 an arena: not below U4Pn's by more than twice the error (item 7 ✓), nor
above it (item 8 ✗); robust alone −0.015 ± 0.145, nominal alone −0.280 ± 0.114, 2.5 errors below. The deaths mostly
move: where U4Pn lives g83 dies in 26 robust arena-worlds (20 of them asleep) and 16 nominal, where U4Pn dies it
lives in 21 and 5. Where both live (1130 of the 1280 arena-worlds), g83 walks 1.7 m less and lies 13.7 s more.

![g83's and U4Pn's deaths in the ten flats by kind, robust and nominal, and g83's energy paired by arena with
U4Pn's](images/exp186-ten.png)

Films of two slow arenas where g83 dies and U4Pn lives, their traces now with the gains learnt (commit 5eba3ad; Mac
tasks 1421 to 1424, `runs/film186`, `/tmp/x113/fig186films.py`), part the two where the robot's plate empties near
0.5. In flat 5, arena 2000101 (forward gain 0.66, learnt 0.67, so g83's walks are priced 1.55 times), the two had
come to different plates. g83's plate 3 emptied at 862 s with 0.525, its frontier 4.2 m off; below 0.5 at 873 s,
knowing four plates, all held dark, it no longer explored and lay down by plate 3 at 881 s with 0.475, about 950 s
of lying, where the memory's wait was 1182 s. It died asleep at 1830 s. U4Pn's plate 9 emptied at 875 s with 0.551,
a frontier 0.9 m off: it saw plate 6 lit 1.6 m off at 881 s and lived through the film's 2000 s with 10 meals. In flat
3, arena 2000161 (gain 0.50, learnt 0.60, priced 1.91 times), the two went the same way for 700 s. At 708 s U4Pn
walked for a frontier 5 m off, saw plate 5 lit at 732 s, came to know all six plates and went round them. g83 turned
among frontier bits within 2.3 m for 30 s, and at 762 s, 0.7 m from where U4Pn had seen plate 5, it was below 0.5
knowing four plates: it went back to lie by a dark one. From then on it lived by that plate alone, and each wait cost
more than the meal after it (−0.29 then +0.24, −0.34 then +0.24): an emptied plate relights once it has refilled half
its store, 600 to 1200 s later, and lying that long costs 0.3 to 0.6. It died at 2668 s. The gains learnt agree with
issue 59: 0.67 and 0.60 against bodies of 0.43 and 0.33 (0.65 of the arena's gain under `--real`), whose square roots
are 0.65 and 0.57.

![exp186's films: U4Pn's and g83's batteries in flat 5's arena 2000101 and flat 3's arena 2000161, g83's lying by a
plate held dark drawn thick](images/exp186-films.png)

**Lessons.** Priced at its own pace, a slow robot no longer sets out for lit plates it cannot reach (astray 33 to 24
below gain 0.7) but lies by a dark plate instead (asleep 17 to 30), as the plan feared, and the price moves which
arena-worlds die more than how many. The films show exp184's trap: below 0.5, four plates known and all held dark, the
robot lies down by one with a battery that cannot last the memory's own wait, and a plate lived by alone gives back
less than the wait costs. U4Pn lived where it found one more plate while above 0.5, in a place g83, its walks dearer,
had not gone to: a slow robot lives by knowing more plates, and a dearer walk makes it explore less. Nominal, where the
gains differ by a tenth, g83 died more often too (38 against 27; 16 arena-worlds against 5).

**Decision** (by the plan's). g83 does not join: it dies more often than U4Pn (124 against 108), though its energy
over both worlds is not below U4Pn's by more than twice the error. Its deaths below gain 0.7 did not fall (54 against
50), so no one-sided price either: pricing is not what kills the slow robots. The films say what does, four plates
known being too few for a slow robot that lives by waiting, so the report asks the user whether a robot at half the
parquet speed is one to plan for (a narrower robust spread of the gains), and exp187 measures how many deaths, the
slow robots' among them, are left when every plate is known from the start.

## 187. How much finding the plates is worth to U4Pn (2026-12-22, done: 62 of 108 deaths, slow robots die anyway)

**Question.** The goal is a robot that explores of itself, and the teacher's mends since exp171 trade deaths asleep
for deaths astray. How many of U4Pn's deaths come of plates not found, so how many could a better exploring save at
most? exp170 measured it for Z60 in six flats: knowing from the start where every plate is (`--know-chargers 1`: the
place, not whether it is lit, as a robot that has lived in the flat would know), Z60 died 29 times against 98. U4Pn
explores until it knows four plates, looks no farther than its camera's near limit (exp181) and dies 108 times in the
ten flats, 26 of them knowing every plate as they died (table). The slow robots, robust forward gain below 0.7, die in
50 of their 100 arena-worlds, 18 of them knowing every plate, and exp186's films found them lying at plates held dark
with a battery that could last neither the wait nor the walk. Does U4Pn knowing every plate from the start still die
in the slow arena-worlds?

U4Pn's deaths in the ten flats (exp181) by world and the arena's forward gain, and how many knew every plate as they
died (`/tmp/x113/known187.py`):

| arena-worlds | number | deaths | knowing every plate | asleep | astray | stuck |
|---|---|---|---|---|---|---|
| robust, gain below 0.7 | 100 | 50 | 18 | 17 | 33 | 0 |
| robust, 0.7 to 1 | 170 | 24 | 5 | 12 | 11 | 1 |
| robust, 1 or more | 370 | 7 | 0 | 7 | 0 | 0 |
| nominal | 640 | 27 | 3 | 18 | 8 | 1 |

**Seen before this plan** (13:41 on 22.12): exp181's deaths.tsv and plates.tsv of U4Pn, exp186's films; none of this
plan's runs.

**Setup.** U4Pn knowing every plate, `KNOW=1 OUT=exp187 P=3 pc/teacher.sh deaths HOST "" MIFOD5KG35B50L05Z60U4Pn:F`,
flats 1, 2, 3, 4 and 6 on pc1 (tasks 180 to 184) and 5, 7, home, 8 and 9 on the Mac (1425 to 1429), 6 hours, both
worlds, to `runs/exp187` (the names end in -k1), queued at 13:39. Teachers' runs are the same byte for byte on the
three machines (exp183), so U4Pn's exp181 runs are the baseline: compared by arena by `spider.deaths_compare --flats`
and by gain band by `/tmp/x113/known187.py`.

**Expected** (U4Pn: 108 deaths, 81 robust and 27 nominal), written at 13:41:

- It dies fewer than 54 times in the ten flats, half of U4Pn's: 80 %. Fewer than 40: 55 %.
- In the robust arena-worlds below gain 0.7 it dies fewer than 25 times, half of U4Pn's 50: 50 %.
- In those at gain 1 or more it dies twice or less (U4Pn 7): 60 %.
- Nominal it dies 8 times or fewer (U4Pn 27): 65 %.
- In the 26 arena-worlds where U4Pn died knowing every plate it still dies in 13 or more: 60 %.
- Its energy, paired by arena with U4Pn's over both worlds, is above it by more than twice the error: 85 %.

**Decision** (set now). The deaths it keeps are those finding the plates cannot mend: 108 less its deaths is the most
a better exploring can save, for Goals and plan and the report. If it still dies in 25 or more of the 100 slow robust
arena-worlds, the slow robots die of the plates' supply against their pace, not of exploring: the report asks the
user whether a robot at half the parquet speed is one to plan for (exp186's question, now with this number), and
the mends of exploring are compared at gain 0.7 and above as well as over all. Else the slow robots die of plates
found too late, as the rest do, and the tags' reading stays the lever for them too.

**Actual** (the last run ended at 13:57 on 22.12; `spider.deaths_compare --flats` over the ten flats against U4Pn's
exp181 runs, `/tmp/x113/an187.py` by the arena's forward gain and `slow187.py` for the slow robots; written at
14:03): 5 of the 7 items as expected. Knowing every plate, U4Pn dies 46 times in the ten flats against 108 (item 1
✓, item 2 ✗): robust 43 (14 asleep, 27 astray, 2 stuck) against 81 (36, 44, 1), nominal 3 (2, 0, 1) against 27 (18,
8, 1) (item 5 ✓). Below gain 0.7 it dies 37 times against 50 (item 3 ✗), at gain 1 or more never against 7 (item 4
✓), from 0.7 to 1 6 times against 24. In the 26 arena-worlds where U4Pn died knowing every plate it still dies in
15 (9 astray, 5 asleep, 1 stuck; item 6 ✓). Its energy, paired by arena with U4Pn's over both worlds, is +1.062 ±
0.111 an arena (item 7 ✓; robust +1.100 ± 0.176, nominal +1.024 ± 0.135); half of it (+0.508) comes from the 1155
arena-worlds where both live, where it eats 1.6 meals more and walks 5.6 m more. It lives in 79 arena-worlds where
U4Pn dies and dies in 17 where U4Pn lives, 11 of those slow.

The slow robots are two groups (figure): the three seeds at the clip 0.5, half the parquet speed, and seven from
0.65 to 0.7. At the clip k1 dies in 23 of the 30 arena-worlds, against 27: 17 astray, each making for a plate held
lit and dying 0.1 to 3.5 m short of it, 16 of them having woken by a dark plate with 0.12 to 0.43 of the battery and
walked 2 to 10 m since. Awake, the battery lasts some 100 s from 0.3, and at half speed that is 7 m. From
0.65 to 0.7 k1 dies 14 times against 23: it lives in 19 arena-worlds where U4Pn dies but dies in 10 where U4Pn
lives, 6 of them astray. Z60 knowing every plate (exp170) dies 29 times in the six flats it ran, 20 of them slow;
U4Pn knowing every plate dies 25 and 19 there, its energy 0.205 ± 0.095 below Z60's: once every plate is known, the
teacher's later rules change little, and the slow robots die alike.

![U4Pn's deaths, and U4Pn's knowing every plate from the start, in the ten flats by the robust arena's forward gain
(the slow robots split at the clip 0.5 and from 0.65 to 0.7) and nominal, by kind](images/exp187-bands.png)

**Lessons.** Finding the plates is worth at most 62 of U4Pn's 108 deaths: 49 at gain 0.7 or more and nominal, where
knowing every plate leaves 9, and only 13 of the slow robots' 50. A robot at half the parquet speed dies knowing
every plate: the wait at a dark plate ends at 0.3, which carries it 7 m, and the plate held lit lies farther. From
0.65 to 0.7, knowing every plate saves some and kills others: in 6 of the 10 arena-worlds where it dies and U4Pn
lives, it died astray, short of a plate held lit.

**Decision** (by the plan's). It still dies in 37 of the 100 slow robust arena-worlds, so the slow robots die of the
plates' supply against their pace, not of exploring: the report asks the user whether a robot at half the parquet
speed is one to plan for (at the clip 0.5 it dies in 23 of 30 arena-worlds knowing every plate), and the mends of
exploring are compared at gain 0.7 and above as well as over all; exp188 does so for the tags' reading. 62 deaths,
49 of them at gain 0.7 or more and nominal, are the most a better exploring can save (Goals and plan, the report).

## 188. How much of the plates' finding the tags' reading gives U4Pn (2026-12-22, done: 28 of 49)

**Question.** Knowing every plate from the start, U4Pn dies 9 times in the robust arena-worlds at forward gain 0.7
or more and the nominal ones, against 58 (exp187): there a better finding of the plates could save up to 49 deaths.
Of the 43 deaths there that k1 saved in the first seven flats to end, 27 died asleep, 29 had seen 95 % of the floor
or more, and 20 knew three of their flat's four plates: the robot looked the flat over, never read the fourth
plate's tag and died by a plate held dark. The mends of the exploring tried on U4P die there as often or more
(exp171, exp175, exp180: 54 to 62 times against U4P's 54 in six flats), and none of the arms on U4Pn (exp183, exp184,
exp186) dies less there either. Only the tags' reading did: read within 3 m and 75° off the tag's face (exp173's
r3s75), U4P died 22 times there, read 75° off alone (s75, tags on wedges) 32. The camera's reading, 2 m and 60° by
assumption, has never been measured (the Tags session in [Robot sessions](Robot-sessions)). How much of the 49 does
the reading close for U4Pn, and how much is left to the exploring?

**Seen before this plan** (14:01 on 22.12): exp187's, exp181's and exp173's runs; none of this plan's.

**Setup.** U4Pn with the tags read within 3 m and 75° (`TAGS=r3s75`) and 75° alone (`TAGS=s75`),
`TAGS=.. OUT=exp188 P=3 pc/teacher.sh deaths HOST "" MIFOD5KG35B50L05Z60U4Pn:F`, flats 1, 2, 3, 4 and 6 on pc1 and
5, 7, home, 8 and 9 on the Mac, 6 hours, both worlds, k0, to `runs/exp188` (the names end in -r3s75 and -s75; r3s75
pc1 tasks 185 to 189 and Mac 1430 to 1434, s75 190 to 194 and 1435 to 1439, queued at 14:02).
Compared by arena with U4Pn's exp181 runs and k1's exp187 runs by `spider.deaths_compare --flats` (its gain bands).

**Expected** (U4Pn in the ten flats: 108 deaths, 58 of them at gain 0.7 or more and nominal, 50 below 0.7; k1: 9
and 37), written at 14:01:

- r3s75 dies fewer than 80 times in the ten flats: 75 %. Fewer than 65: 50 %.
- r3s75 dies fewer than 30 times at gain 0.7 or more and nominal: 65 %. 19 or fewer, within 10 of k1's 9: 30 %.
- s75 dies fewer than 40 times there: 60 %.
- r3s75 dies 37 or more times below gain 0.7, as k1 does: 65 %.
- r3s75's energy, paired by arena with U4Pn's over both worlds, is above it by more than twice the error: 90 %.
  s75's: 75 %.

**Decision** (set now). If r3s75 dies 19 times or fewer at gain 0.7 or more and nominal, the tags' reading is
nearly all a better finding of the plates could win there: the Tags session comes before any further mend of the
exploring, and the report asks for it. Else the arena-worlds there where k1 lives and r3s75 dies are the exploring's
own: their deaths are profiled (plates known, floor seen, cut off, tags passed by) to pick the next mend. s75's
number goes to the report as what tags on wedges would give, should the session find the reading no wider than
assumed.

**Actual** (the last run ended at 14:33 on 22.12; `spider.deaths_compare --flats` over the ten flats against U4Pn's
exp181 runs and k1's exp187 runs, `/tmp/x113/an188.py` by the arena's forward gain and by why each robot died where k1
lives; written at 14:37): 4 of the 8 items as expected. Reading the tags within 3 m and 75° off their face, U4Pn dies 76
times in the ten flats against 108 (item 1 ✓, item 2 ✗): robust 62 (23 asleep, 37 astray, 2 stuck) against 81, nominal
14 (11 asleep, 3 astray) against 27. At gain 0.7 or more and nominal it dies 30 times against U4Pn's 58 and k1's 9
(items 3 and 4 ✗), below 0.7 46 times against 50 and 37 (item 6 ✓), at the clip 0.5 28 times against 27. Reading them
75° off alone, it dies 90 times (robust 72, nominal 18), 41 of them at gain 0.7 or more and nominal (item 5 ✗) and 49
below. Paired by arena with U4Pn's over both worlds, r3s75's energy is +0.718 ± 0.097 an arena (item 7 ✓; robust +0.658
± 0.132, nominal +0.779 ± 0.141; +0.416 of it from the 1151 arena-worlds where both live, where it eats a meal more),
s75's +0.439 ± 0.086 (item 8 ✓), k1's +1.062 ± 0.111. At gain 0.7 or more and nominal r3s75 lives in 41 arena-worlds
where U4Pn dies and dies in 13 where U4Pn lives (11 of them asleep), s75 in 24 and 7. Cut off (issue 58), r3s75 dies 20
times and s75 25, against U4Pn's 42.

![U4Pn's deaths in the ten flats reading the tags within 3 m and 75° off their face (r3s75), 75° off alone (s75) and
knowing every plate from the start (k1), robust and nominal by class, and their energy paired by arena with
U4Pn's](images/exp188-deaths.png)

![The same deaths by the robust arena's forward gain (the slow robots at the clip 0.5 and from 0.65 to 0.7) and nominal,
by class](images/exp188-bands.png)

By the rule, the 26 arena-worlds at gain 0.7 or more and nominal where k1 lives and r3s75 dies were profiled (figure):
in 9 it knew every plate (U4Pn lives in 7 of them: the relights' lottery, as in k1's own 9 deaths there); in 7 a plate's
floor was held and its tag never read (the tag passed by, issue 53); 6 were cut off, 4 of them sealed with under 95 % of
the floor seen; 4 still had a frontier, exploring. 19 died asleep, 6 astray, 1 stuck. U4Pn's own such deaths are 55: 36
tags passed by, 7 knew all, 6 cut off, 6 exploring; s75's 37: 15, 11, 6 and 5. The wider reading closes 29 of the 36
tags passed by and leaves the other kinds as they were.

![Deaths at gain 0.7 or more and nominal where knowing every plate lives, by kind: U4Pn, s75 and
r3s75](images/exp188-kinds.png)

**Lessons.** The wider reading wins 28 of the 49 deaths a better finding of the plates could save at gain 0.7 or more
and nominal, nearly all of them tags passed by. What it leaves is spread over kinds of 4 to 9 deaths, each about as many
as it moves by chance (13 the other way), and each kind's mend has been tried and lost: W for the tags passed by
(exp151, exp157, exp178, exp180), the border for the cut off (exp168), the renewed frontier for the exploring (exp171,
exp175). Reading 75° off alone, as tags on wedges would with the reach as assumed, closes 21 of the 36 and gives 60 % of
r3s75's energy. Below gain 0.7 the reading saves 4 of 50 deaths and none at the clip: the slow robots die of their pace.

**Decision** (by the plan's). r3s75 dies 30 times at gain 0.7 or more and nominal, more than 19, and the profile of the
rest finds no kind worth a mend of its own: the report asks for the Tags session, with s75's numbers (90 deaths against
108, 41 at gain 0.7 or more and nominal, energy +0.439 ± 0.086) as what tags on wedges would give should the reading be
no wider than assumed. The tags passed by are the kind the reading closes, so exp189 asks where U4Pn stood when it
passed them by: if it stood within the reach and the slant of a tag and only looked away, a turn where it stands could
read it with the camera as assumed.

## 189. Where U4Pn stood when it passed tags by (2026-12-22, done: 30 of 36 a turn away; glance next)

**Question.** Of U4Pn's 55 deaths at gain 0.7 or more and nominal where knowing every plate lives, 36 had a plate whose
floor its map held and whose tag it never read (exp188's tags passed by, issue 53); reading the tags within 3 m and 75°
off their face closes 29 of them. By assumption the camera reads a tag within 2 m, at most 60° off its face and within
its field, 73° wide. Did the robot stand within the reach and the slant of those tags and only look the other way, so
that a turn where it stood would have read them with the camera as assumed? Or did it never stand so, and only a walk
(W, lost four times) or a wider reading reads them?

**Seen before this plan** (14:39 on 22.12): exp188's runs and its profile; none of this plan's.

**Setup.** `spider.deaths` writes three more columns in plates.tsv, counted at the robot's decisions awake with the
plate lit, from the start to when its memory first knew the plate, its death or the end: `placed` (s), where its camera,
turned to the tag where the robot stood, would have had it within the reach and the slant and not behind a post
(`sight`'s test without the field); `placed_at`, the first such decision (s; inf: never); and `faced` (s), those with
the tag within the field as the robot was heading (`sight`'s test as it is). U4Pn's ten flats (exp181's arm, k0, both
worlds, 6 hours) are run again with them, `OUT=exp189 P=1 pc/teacher.sh deaths HOST "" MIFOD5KG35B50L05Z60U4Pn:F`, flats
1, 2, 3, 4 and 6 on pc1 and home, 5, 7, 8 and 9 on the Mac, to `runs/exp189`; their deaths.tsv and plates.tsv's old
columns must be exp181's, byte for byte. A plate passed by is one its robot did not know as it died and whose floor its
map held before (an188.py's kind).

**Expected** (written at 14:39):

- deaths.tsv and plates.tsv's old columns are exp181's in all ten flats: 90 %.
- `faced` is 0 for at least 95 % of the plates their robot did not know by its death or the end (the check of the
  mirror: a tag in the field is read at 90 % of the decisions): 80 %.
- Of the 36 deaths with a tag passed by, 18 or more had a plate passed by placed before the death: 55 %. 27 or more:
  25 %.
- The plates passed by and placed were placed 5 s or more (the median): 60 %.

**Decision** (set now). If 18 or more of the 36 had a plate passed by placed, a turn where the robot stands could read
those tags with the camera as assumed: exp190 tries a glance, a turn to a wall the camera has not faced from where the
robot stands, without the walk W makes, on U4Pn. Else the tags passed by need a walk or a wider reading: no further mend
of the exploring before the Tags session, and the work turns to the pupil (exp185) and the speed.

**Actual** (written at 15:07 on 22.12). 5 of 5 held. In 30 of the 36 deaths U4Pn had stood where a turn would have
read a tag it passed by, for a median 27 s: the camera as assumed reads them if the robot turns, so exp190 tries the
glance.

- deaths.tsv and plates.tsv's old columns are exp181's in all ten flats ✓ (90 %).
- `faced` is 0 for 376 of the 390 plates never known by the death or the end (96.4 %; the other 14 for 1 or 2 s) ✓
  (80 %).
- Of the 36 deaths with a tag passed by, 30 had a plate passed by placed ✓ (55 %), so 27 or more too ✓ (25 %). Over
  all 108 deaths, 49 had a tag passed by and 40 of them a plate passed by placed.
- The plates passed by and placed (34 of the 43 passed by in the 36 deaths) were placed for a median 27 s, quartiles
  18 to 40 s ✓ (60 %).

![exp189: deaths with a tag passed by and where U4Pn stood](images/exp189-placed.png)

*Left: of the deaths with a plate whose floor the map held and whose tag was never read, those with such a plate a turn
away at some decision (green). Right: the seconds each plate passed by was a turn away, over all 108 deaths.*

Lessons:

- The tags passed by are missed by the heading, not by the reach or the slant: the robot stood a turn away from them
  for half a minute, looking the other way, mostly as it first held their floor (`placed_at` near `floor_at`).
- At the first decision placed, 28 of the 30 robots knew fewer than four plates (11 none, 11 one, 4 two, 2 three;
  `/tmp/x113/count189.py`), so a glance while fewer than four are known, U4's own count, reaches them.
- 6 of the 36 were never placed: for them only a walk (W) or a wider reading helps.
- The mirror holds: a tag within the field is read (`faced` 0 for 96 % of the plates never known).

**Decision** (by the rule): 30 of the 36 had a plate passed by placed, 18 or more, so exp190 tries a glance on U4Pn: a
turn on the spot to a wall the camera has not faced, without the walk W makes.

## 190. A glance: U4Pn turns to the walls it has not faced (2026-12-22, done: none joins, the turns cost more)

**Question.** In 30 of U4Pn's 36 deaths with a tag passed by (at gain 0.7 or more and nominal, where knowing every
plate lives), the robot had stood a turn away from the tag for a median 27 s, looking the other way (exp189). Does a
turn on the spot to the walls its camera has not faced, while it knows fewer than four plates, read those tags and save
those robots, and does that pay for the turning? Is it better to glance wherever a wall is not yet faced, or in sweeps,
one a metre or two walked?

**Seen before this plan** (15:23 on 22.12): exp189's Actual and the smokes in `runs/smoke190`, none of this plan's
runs. In the film of arena 2000133 in flat 1, nominal, U4Pn finds a lit plate at 171 s and dies at 731 s; a4 glances
at 40 % of its decisions awake, in 49 bouts of 1 to 14 s, finds a lit plate only at 322 s and dies at 330 s. Run alone
the arena draws other noise than in score's batch (one stream for the batch, `forage2d.py`; the film draws the batch's),
and there a4 dies at 730 s nominal and 738 s robust, a4s10 at 660 s and 723 s, U4Pn at 730 s and 672 s. In flat 7,
`pc/same_bits.sh` gives U4Pn's runs bit for bit without the flag.

**Setup.** `--glance N` (letter `aN`, flags[45]; commit cb0c832): exploring (up, with no plate to make for) and
knowing fewer than N plates, the robot turns on the spot to the side of a wall its camera has not faced that the least
turn faces, before it goes on. `glance` casts 72 rays round the eye turned with the robot, at 0°, ±5° and on, to the
first obstacle; a side counts within 60° of its face (the slant), with a free cell before it and an obstacle beside it
along the wall, unless it was faced before. Sides within half the field are marked faced, as are those passed in view
(`face_walls`). With no side left the sweep ends; `--glance-every M` (letter `sK`, K = 10 M, flags[46]) then waits until
the robot has walked M metres before the next. While it glances, the way's target is 0.3 m along the turn and the
digest teacher only turns. Three arms on U4Pn (exp181's, k0, both worlds, 6 hours, ten flats): `a4`, glancing
wherever a wall is not yet faced; `a4s10`, a sweep every metre walked; `a4s20`, every two metres. `OUT=exp190 P=1
pc/teacher.sh deaths HOST "" MIFOD5KG35B50L05Z60U4Pna4:F` and the like (aa54528), a4 and a4s10 in all ten flats on
pc2, a4s20 in flats 1, 2, 3, 4 and 6 on pc1 and in home, 5, 7, 8 and 9 on the Mac, to `runs/exp190`. Compared with
U4Pn (exp181) by `spider.deaths_compare`, and by kinds of death where k1 (exp187) lives, as in exp188
(`/tmp/x113/an190.py`).

**Expected** (U4Pn in the ten flats: 108 deaths, 81 robust and 27 nominal; 58 not slow, at gain 0.7 or more and
nominal, of which 55 where k1 lives: 36 with a tag passed by, 7 knowing every plate, 6 cut off, 6 exploring), written at
15:23:

- a4 dies fewer than 108 times: 45 %. a4s10: 55 %. a4s20: 55 %.
- The arm with the fewest deaths has 18 or fewer deaths with a tag passed by, not slow, where k1 lives: 45 %.
- Its energy, paired by arena with U4Pn's over both worlds, is above U4Pn's: 55 %; not below it by more than twice
  the error: 75 %.
- a4s10 dies fewer times than a4: 60 %.
- Each arm dies, not slow, in 10 or more arena-worlds where U4Pn lives (what the turns cost): 50 %.

**Decision** (set now). If an arm dies fewer than 108 times and its energy is not below U4Pn's by more than twice the
error, the arm with the fewest deaths (ties within 10 go to the energy) joins the teacher, and its 20 cells are run
against U4Pn's (exp182). Else, if an arm's deaths with a tag passed by fall to 24 or fewer but its other deaths rise,
films of its new deaths show what the turns cost, and a cheaper glance follows. Else films show why the tags a turn
away were still not read.

**Actual** (the last run ended at 15:50 on 22.12; `spider.deaths_compare --flats` over the ten flats against U4Pn's
exp181 runs, `/tmp/x113/an190.py` by the arena's forward gain and by kind where k1 lives, then 62 films; written at
16:23): 2 of the 8 items as expected. Every glance kills more: a4 dies 320 times in the ten flats (robust 198, nominal
122), a4s10 196 (120, 76) and a4s20 140 (95, 45), against U4Pn's 108 (81, 27) (items 1 to 3 ✗). Not slow, they die
257, 140 and 88 times, against U4Pn's 58 and k1's 9. Paired by arena with U4Pn's over both worlds, the energy is
−2.373 ± 0.192 an arena for a4, −0.975 ± 0.160 for a4s10 and −0.389 ± 0.142 for a4s20, 2.7 errors below (items 5 and
6 ✗). a4s10 dies fewer times than a4 (item 7 ✓), and each arm dies, not slow, in 10 or more arena-worlds where U4Pn
lives (item 8 ✓): a4 in 229, a4s10 in 116, a4s20 in 73 (39 asleep, 30 astray, 4 stuck), and lives in 30, 34 and 43
where U4Pn dies (a4s20's net 30 ± 11 deaths more). a4s20 dies about as often as U4Pn below the robust gain 1 (28
against 27 at the clip 0.5, 24 against 23 from 0.65 to 0.7, 22 against 24 from 0.7 to 1), and more where U4Pn was
safest: 21 against 7 at gain 1 and above, 45 against 27 nominal. Where both live (1083 of 1280 arena-worlds) a4s20
eats 0.43 ± 0.18 meals more, spends 0.092 ± 0.031 of a battery more, lies asleep 63 ± 12 s less and touches walls
awake 10 ± 3 s longer; these arenas add +0.104 to its energy difference, so its loss is all in its deaths.

Where k1 lives and the robot is not slow, U4Pn dies 55 times (36 with a tag passed by, 6 exploring, 7 knowing every
plate, 6 cut off), a4 252 times (69, 143, 27, 13), a4s10 137 (42, 55, 27, 13) and a4s20 86 (36, 31, 17, 2). a4s20,
the arm with the fewest deaths, keeps 36 tags passed by, not 18 or fewer (item 4 ✗). They are as many as U4Pn's but
lie in other arena-worlds: a4s20 lives in 27 of U4Pn's 36 (a4 and a4s10 in 22 each).

![U4Pn's deaths in the ten flats glancing at every wall not yet faced (a4), in sweeps a metre (a4s10) or two metres
(a4s20) walked apart, robust and nominal by class, and their energy paired by arena with U4Pn's](images/exp190-ten.png)

![The same deaths and k1's by the robust arena's forward gain (clip 0.5, 0.65 to 0.7, mid 0.7 to 1, fast 1 and
above) and nominal, by class](images/exp190-kinds.png)

By the rule (no arm joins, and no arm's tags passed by fall to 24 or fewer), films show why the tags a turn away were
still not read: every death of a4 and a4s20, not slow, where k1 lives and a plate's tag was a turn away at some decision
(`spider.deaths`' placed), 38 of a4's (38 plates) and 24 of a4s20's (26 plates), filmed with the robot's map at each of
those decisions (`film --maps`, commit 96d157b). Before a tag was first a turn away, the camera had never had it in its
field (a4 38 of 38, a4s20 24 of 26; the other 2 had been in view once, lit, and were missed, as the camera misses one
look in ten). At the 694 decisions a4 spent a turn away from such a tag, it explored with no wall left to glance at
(357, 51 %), glanced at another wall (239, 34 %), made for a plate (62) or knew four plates (36). At its 440, a4s20
waited for its next sweep (195, 44 %), knew four plates (78), explored with no wall left (70), glanced at another wall
(49) or made for a plate (48).

![What a4 and a4s20 did at the decisions a turn away from an unread tag, and each death by what it did most
there](images/exp190-films.png)

![Before each unread tag was first a turn away: had it been in the camera's field?](images/exp190-faced.png)

Toward the tag, the map at those decisions (a4; a4s20) held no wall yet (190, 27 %; 202, 46 %); another obstacle on
the line to the tag, 0.28 to 0.66 m short of it (from the tenth to the ninetieth percentile; median 0.36 m), where the
flat's own line of sight was clear (189, 27 %; 61, 14 %); the tag's face already marked faced (241, 35 %; 111, 25 %);
the wall there too thick for a free cell before it (26; none); a lone obstacle cell, no wall to the glance (48; 37);
or a side the glance would take (none; 29, 18 of them while a4s20 waited for its sweep). The glance turns only to
walls its map holds, unblocked and not yet marked faced: the tag's wall was one at none of a4's 694 decisions and at
29 of a4s20's 440. By each death's most common class, a4's 38 had the face marked faced 13 times, no wall 10, an
obstacle first 8, a lone cell 4 and a thick wall 3; a4s20's 24 no wall 11, faced 5, an obstacle 4, a lone cell 3 and
a side it would take 1.

![The map toward the unread tag at each decision a turn away from it, by what the robot did](images/exp190-maps.png)

The faced marks are looser than the camera's reading. `face_walls` marks a side faced when a ray meets its cell within
2 m and 60° off the side's face, but the camera reads a tag by the tag's own point, which can lie farther or more
slantwise. Two films with a map every second show it. In flat 7's robust arena 2000145, at 60 s, a4 had the tag 0.82 m
away, 31° off its heading and just over 60° off its face, unread, while three rays met the tag's cell 54° to 58° off
and marked it faced. In flat 6's nominal arena 2000153, at 83 s, a4s20 had the tag 2.02 m from its eye, beyond the
reach, and the cell's near edge 1.95 m away. Of the 16 plates whose face was marked faced by their first decision a
turn away, 14 had stood just outside the reading before, mostly 60° to 66° off their face within 2 m; the other 2 had
been in view once. A mark is never cleared, so the glance never turned back to them
([issue 60](https://github.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/issues/60)).

**Lessons.** The glance aims by the map, and at the 1134 decisions a turn away from an unread tag the map held the
tag's wall as one to turn to only 29 times: the wall was not mapped yet, blocked by an obstacle the flat's line of
sight passes, or marked faced from just outside the reading. Its turns cost battery everywhere else: the arm that turns
least loses 0.39 of a battery an arena and dies more where U4Pn was safest, the fast robots and the nominal. It moves
the tags passed by rather than lessening them: a4s20 reads 27 of U4Pn's 36 and passes 36 others by. Each mend the
films point to (walls the glance may turn to before they are mapped, the map's obstacles, a sure envelope for the
faced marks) means more turns, the very thing that kills; a wider reading would make each turn read more.

**Decision** (by the plan's). No arm joins, and no arm's tags passed by fell to 24 or fewer: the films above show why
the tags a turn away went unread. The glance closes until the Tags session measures the reading, whose envelope the
faced marks should keep within too (issue 60). Next, exp192 maps U4Pn's deaths over the reading's reach and slant, so
that the session's measure turns into the teacher's deaths at once, including if the reading is narrower than assumed.

## 191. The pupil not taught the sleep while it gets up (2026-12-22, done: a tie, it joins; late get-ups not mended)

**Question.** exp185's three seeds of U4Pn's pupil die 95, 98 and 118 times in eight flats against U4Pn's 82; 0.5 to
1 times an episode the pupil lies on for about 1000 s where its teacher gets up as a charge stops. At every stop the
teacher calls to get up once and then to lie on at the two decisions of getting up, where the world ignores the call
(`forage2d`: the robot lies down only once it has got up) and whose inputs are nearly the stop's. Does a pupil not
taught the sleep at those decisions get up late less often and die less?

**Seen before this plan** (15:38 on 22.12): exp185's Actual and fits; `fast_reflex.teach`, whose `stopped` holds only
at the decision the charge stops, so at the two after it, with the battery above the wait (0.3) on a plate that has
charged the robot, it says "lie on"; none of this plan's runs.

**Setup.** `spider.distil --skip-rising-sleep` (commit 545eb28): the sleep output is not taught at the decisions where
the robot senses itself asleep and, alive, senses itself awake within the next two (`forage2d.WAKE` over the decision's
second): the two decisions of getting up. The motion is taught as U's (`--skip-lying-motion`).
`spider.distil_fit --events` now also prints at what share of the decisions getting up the teacher calls to lie on.
Three seeds of U4Pn's pupil, tag Ut, else as exp182's and exp185's:
`EXP=exp191 S=1 TAGS=Ut P=2 FLATS="1 3 4 5 2 6 7 9" pc/pupil.sh pc2 "" MIFOD5KG35B50L05Z60U4Pn`, and S=2 and S=3,
without cells, to `runs/exp191-*`, `runs/fit191-*` and `runs/exp191d`.
Each seed is compared with U's seed of the same number (s1 in `runs/exp182d`, s2 and s3 in `runs/exp185d`) by
`spider.deaths_compare --flats` (the energy paired by arena over both worlds), and in the fits.

**Expected** (U's seeds: 95, 98 and 118 deaths, 103.7 on average; nominal asleep 18, 19 and 22; late get-ups as a
charge stops, the pupil driving, 0.875 an episode over the six fits; U4Pn 82), written at 15:38:

- The teacher, driving, calls to lie on at 0.8 or more of the decisions getting up, in each fit: 80 %.
- Ut's late get-ups as a charge stops, over its six fits, fall below half of U's (0.44 an episode): 50 %.
- Ut's seeds die fewer times than U's on average (below 103.7): 65 %. By 10 or more (93.7 or fewer): 35 %.
- Ut's seeds die asleep nominal fewer times than U's on average (19.7): 60 %.
- The mean over the seeds of Ut's energy, each paired by arena with U's seed of its number, is above U's: 60 %; not
  below it by more than twice its error: 85 %.

**Decision** (set now). If Ut's seeds die no more often than U's on average and their energy is not below U's by more
than twice the error, `--skip-rising-sleep` joins the pupil's recipe (`pc/pupil.sh`'s default tag becomes Ut). Then,
if its late get-ups fell below half of U's, the next pupil mend is the next miss in the fits (its lie-downs where the
teacher stays up by its plate); else the pupil needs an input to tell the stop by (whether it was charging at the last
decision, as the teacher's own state holds). Else films of a Ut death where U lives show what the untaught sleep does.

**Lost** (at 17:01 on 22.12, with every run: [Computing on PCs](Computing-on-PCs), the loss of 22.12). The three
distils had done six of their eight rounds when they were stopped at 17:20 (their logs are on pc2 in `~/rescue`). U's
seeds (`runs/exp182d`, `runs/exp185d`) and the pupils' start brain (`runs/exp93-evolve-from-pupil-s1`) are lost too,
so exp191 waits for a new start brain, and U's seeds are distilled again from it before Ut's.

**Run again** (planned at 17:40 on 22.12, before any of its results). The start brain is recovered to within 0.003
a weight (`gaits/pupil-start.npz`, commit 4d6e452, [Reproducing results](Reproducing-results)). Seed 1 of U and of
Ut are distilled from it on pc2 ahead of the reruns of exp181, exp187, exp188, exp192 and exp193:
`EXP=exp191 S=1 TAGS="U Ut" P=4 FLATS="1 3 4 5 2 6 7 9" pc/pupil.sh pc2 "" MIFOD5KG35B50L05Z60U4Pn`.
Seeds 2 and 3 would end after 22:40, when the machines may be off, so they wait. The items stand, each judged
against the new U seed of its number in place of the old (exp182's and exp185's): seed 1 alone until seeds 2 and 3
are in. Two more, for the start brain:

- Round 0, the teacher driving alone, gives Ut s1 the epoch-0 loss of the lost run (0.6174, in `~/rescue` on pc2)
  within 0.01: 85 %.
- U s1 dies again between 85 and 128 times in the eight flats (the old seeds' 95 to 118, widened by 10): 80 %; within
  10 of exp182's 95: 45 %.

Either way Ut is judged against the new U seeds. If round 0's loss is off by more, or U s1 dies outside 85 to 128
times, the pupils' old numbers (exp182 to exp191) no longer stand for the new start brain, and the report says so.

Seeds 2 and 3 were queued at 18:40 after all, as pc2 had threads to spare (`S=2` and `S=3`, `P=0`, tasks 3527 to 3574:
a distil, a graft, two fits and eight deaths runs for each seed of U and of Ut); they end overnight if the machines
stay on.

**Actual** (22:49 on 22.12; `FETCH=1 PNG=1 bash /tmp/x113/an191.sh`): 5 of 10. Ut ties U, and it gets up late more
often, not less. Its seeds die 87, 98 and 104 times in the eight flats against U's 115, 101 and 86 (96.3 against
100.7 on average; paired by arena −28 ± 11.0, −3 ± 10.0 and +18 ± 10.2). Its energy, each seed paired by arena with
U's seed of its number over both worlds, is +0.253 ± 0.170, −0.075 ± 0.151 and −0.322 ± 0.164: −0.048 ± 0.098 on
average. Over its six fits, the pupil driving, it gets up late as a charge stops 0.995 times an episode against U's
0.708. U4Pn, the teacher, dies 82 times.

![exp191: Ut against U seed by seed: deaths, energy, late get-ups](images/exp191-seeds.png)

- The teacher, driving, calls to lie on at 0.8 or more of the decisions getting up, in each fit: ✓ (0.969 to 0.971
  in all twelve).
- Ut's late get-ups fall below half of U's (0.354 an episode, against the new seeds): ✗ (0.995 against 0.708).
- Ut's seeds die fewer times than U's on average: ✓ (96.3 against 100.7). By 10 or more: ✗.
- Ut's seeds die asleep nominal fewer times than U's on average: ✗ (18.3 against 17.0).
- Ut's energy above U's, averaged over the seeds: ✗ (−0.048 ± 0.098). Not below by more than twice its error: ✓.
- Round 0 gives Ut s1 the lost run's epoch-0 loss within 0.01: ✓ (0.6129 against 0.6174).
- U s1 dies between 85 and 128 times: ✓ (115). Within 10 of exp182's 95: ✗.

The new start brain holds: round 0's loss and U s1's deaths are within their bands, so exp182's to exp191's old
numbers stand for it (the new U seeds die 100.7 times on average against the old 103.7).

**Lessons.** The seeds differ more than the arms: U's three die 86 to 115 times and Ut's paired difference runs from
−28 to +18, so one seed (exp191's first preview, −28) said little. Leaving the sleep untaught at the two decisions of
getting up does not stop the late get-ups: the pupil then takes its sleep there from the decisions around them, lying
on while charging, which say to lie on.

**Decision.** By the rule, Ut joins the pupil's recipe on a tie: `pc/pupil.sh`'s default tag becomes Ut. As the late
get-ups did not fall below half of U's, the next pupil mend is an input to tell the stop by: whether the robot was
charging at the last decision, as the teacher's own state holds.

## 192. U4Pn's deaths over the tags' reading, narrower and wider (2026-12-22, done: narrower kills 2.5 times as many)

**Question.** The tags' reading is the one lever found for the deaths with plates unknown (exp173, exp188), but its
envelope, 2 m and 60° off the tag's face, is assumed, never measured. On drawn frames the detector reads a 16 cm tag
to about 4 m head-on and 3 to 3.5 m at 60° when the image is sharp, and half as far with 1.5 px of blur: the walking
robot may read narrower than assumed, or wider. How do U4Pn's deaths go over the reach and the slant, so that the Tags
session's measure turns into the teacher's deaths at once? Which matters more, the reach (bigger tags, a sharper
image) or the slant (tags on wedges)? And how many more die if the reading is narrower than assumed?

**Seen before this plan** (16:24 on 22.12): exp181's, exp187's and exp188's runs; none of this plan's.

**Setup.** U4Pn with the camera reading the tags within 3 m and 60° (`TAGS=r3`), 1.5 m and 60° (`r1.5`), 2 m and 45°
(`s45`), and 1.5 m and 45° (`r1.5s45`). The robot's look and its map stay as they are (out to 2 m), as in exp173 and
exp188, so each arm is the teacher as it is with another camera. The plates are placed by the assumed reading, so the
arenas are the same and pair with U4Pn's (2 m, 60°; exp181), s75's (2 m, 75°) and r3s75's (3 m, 75°; exp188). `TAGS=..
OUT=exp192 P=1 pc/teacher.sh deaths HOST "" MIFOD5KG35B50L05Z60U4Pn:F`, ten flats, 6 hours, both worlds, k0, to
`runs/exp192` (the names end in -r3, -r1.5, -s45 and -r1.5s45): flats 1, 2, 3, 4 and 6 on pc1 (tasks 215 to 234, five a
tag reading in that order) and 5, 7, home, 8 and 9 on the Mac (1535 to 1554), queued at 16:26. Compared by arena with
U4Pn's, s75's, r3s75's and k1's (exp187) by `spider.deaths_compare --flats`, and by kind where k1 lives as in exp188.

**Expected** (U4Pn in the ten flats: 108 deaths, 58 not slow, at gain 0.7 or more and nominal, and 50 below 0.7; s75
90 and 41 not slow; r3s75 76 and 30; in exp173's six flats U4P died 87 times, r3 73, s75 64, r3s75 47), written at
16:24:

- r3 dies fewer than 108 times: 85 %. Fewer than s75's 90: 35 %.
- r3's energy, paired by arena with U4Pn's over both worlds, is above it by more than twice the error: 75 %.
- r1.5 dies more than 108 times: 85 %. 130 times or more: 50 %.
- s45 dies more than 108 times: 85 %. 130 times or more: 50 %.
- s45 dies more times than r1.5: 50 %.
- r1.5s45 dies 160 times or more: 50 %. Its energy is below U4Pn's by more than twice the error: 85 %.
- Not slow, r1.5s45 dies more than 87 times, half as many again as U4Pn: 50 %.
- Below gain 0.7, every arm dies within 8 of U4Pn's 50: 45 %.

**Decision** (set now). The deaths over the reach and the slant, with s75's and r3s75's, go into the report with the
ask for the Tags session. If r3 dies fewer times than s75 by more than twice the error of the deaths paired by arena,
the report proposes bigger tags before wedges; if more, wedges first; else either. If r1.5 dies at least 30 times more
than r3, the reach matters: the session measures the reading walking as well as standing (blur halves the reach on
drawn frames), the camera's model takes both, and a teacher that stands still to read is the next mend to try.

**Run again** (17:30 on 22.12). The runs were lost at 17:01, with every run ([Computing on PCs](Computing-on-PCs), the
loss of 22.12): the Mac's and pc1's done, pc2's half done, none of them looked at. All 40 run again on pc2, with the
baselines lost too: U4Pn's ten flats (exp181's) and r3s75's (exp188's) on pc2, s75's flats 1, 2, 3, 4 and 6 on pc1
and the others on pc2, k1's (exp187's) on the Mac, a teacher's runs being the same bits on each machine. U4Pn's
must give exp181's 108 deaths again, 77 in the six flats and 31 in the four held out, and r1.5s45's flat 5 the 25
nominal deaths its log had printed before the loss, line for line: the check of the teacher's brain recovered. It
held at 17:46: the 25 lines came out the same to the byte.

**Actual** (the last run ended at 18:44 on 22.12; `spider.deaths_compare --flats` over the ten flats against U4Pn's
exp181 runs, `/tmp/x113/an192.py` by the arena's forward gain and by kind where k1 lives; written at 18:52): 9 of the
12 items as expected. A narrower reading kills far more than a wider one saves. Reading the tags within 1.5 m, U4Pn
dies 270 times in the ten flats (robust 163, nominal 107), within 45° of the tag's face 257 times (162, 95), and with
both 476 (259, 217), against 108 (81, 27) (items 4 to 7 and 9 ✓); paired by arena with U4Pn's deaths, +162 ± 14.4,
+149 ± 13.2 and +368 ± 19.9. Within 3 m it dies 91 times (69, 22), −17 ± 8.5 (item 1 ✓), as often as within 75°
(s75, exp188: 90; item 2 ✗), and with both 76 (r3s75). s45 dies fewer times than r1.5, 257 against 270 (item 8 ✗).
Paired by arena with U4Pn's over both worlds, the energy is +0.293 ± 0.099 an arena for r3 (item 3 ✓), +0.439 ± 0.086
for s75, +0.718 ± 0.097 for r3s75 and +1.062 ± 0.111 for k1; −2.370 ± 0.134 for r1.5, −2.230 ± 0.138 for s45 and
−5.065 ± 0.176 for r1.5s45 (item 10 ✓).

Not slow (gain 0.7 or more, and nominal: 1180 arena-worlds), U4Pn dies 58 times, r3 47, s75 41, r3s75 30 and k1 9, but
r1.5 203, s45 198 and r1.5s45 395 (item 11 ✓). Below gain 0.7 (100 arena-worlds) U4Pn dies 50 times, r3 44, s75 49
and r3s75 46, but r1.5 67, s45 59 and r1.5s45 81 (item 12 ✗): a wider reading saves none of the slow robots, and a
narrower one kills more of them too.

![U4Pn's deaths in the ten flats over the tags' reach and slant, robust and nominal by class, and their energy paired
by arena with U4Pn's](images/exp192-ten.png)

![The deaths over the reach and the slant, all and not slow, each with its deaths paired by arena with
U4Pn's](images/exp192-grid.png)

Where k1 lives and the robot is not slow, U4Pn dies 55 times, 36 of them with a tag passed by (a plate's floor held
looked at, its tag unread); r1.5 196 times with 181, s45 194 with 177, r1.5s45 388 with 373; r3 42 with 22, s75 37
with 15 and r3s75 26 with 7. The other kinds (knowing every plate, cut off, exploring) stay at 3 to 11 deaths each in
every arm: the reading moves the tags passed by alone. Counted as in issue 58 (no frontier left over the floor held
free), r1.5 dies cut off 126 times against U4Pn's 42: the look marks the floor held looked at out to 2 m, the tags 1.5
to 2 m off go unread there, and no frontier leads back to them (exp194's question).

![The deaths at gain 0.7 or more and nominal where k1 lives, by kind, over the tags' reading](images/exp192-kinds.png)

The baselines run again after the loss came out as before it: U4Pn 108 (77 in the six flats, 31 in the four held
out), s75 90 (41 not slow), r3s75 76 (30) and k1 46 (9). s75's flats home, 7 and 9 moved from pc2 to the Mac at 18:00
(tasks 1562 to 1564), a teacher's runs being the same bits on each machine.

**Lessons.** The reading's envelope is lopsided: half a metre less reach or 15° less slant kills two and a half times
as many robots, while a metre more or 15° more saves 17 or 18 of the 108, and both 32. The flats are mapped by a look
that assumes 2 m, so a camera that reads less leaves tags unread on floor the map holds looked at. Should the robot read
less than assumed, the teacher would die more than twice as often as the simulator says: the Tags session's measure
matters more than any mend that comes before it. At the wide end the reach and the slant buy the same (r3 and s75
within one death paired by arena), and neither saves the slow robots.

**Decision** (by the plan's). r3 against s75, paired by arena over both worlds: r3 dies where s75 lives 34 times and
lives where s75 dies 33 times, +1 ± 8.2 (not slow +6 ± 7.1): the report says either, bigger tags or wedges. r1.5 dies
179 times more than r3 (paired +179 ± 14.9), 30 or more: the reach matters, so the session measures the reading
walking as well as standing, the camera's model takes both, and a teacher that stands still to read is the next mend
to try. Before it, exp194 (planned at 18:17, after r1.5's ten flats) tries the mend the cut-off count points to: a
look that stops where the tags are read.

## 193. U4Pn turns its camera, not its body, to either side (2026-12-22, done: the pan joins the teacher)

**Question.** U4Pn passed tags by that its camera, looking ahead, never had in its field (exp190's films: 38 of 38),
and turning the body to the walls cost more battery than the tags it read gave back (exp190). The arm's base turns the
camera ±38° freely, at rest and in the camera's walking pose (servo 21, [Robot sessions](Robot-sessions), 13.12), so
the camera can cover 150° without the body turning. A tag on a wall beside the way is read only from 30° off the
heading (its slant limit, 60°) to the field's edge, 36.5°, and not at all beyond 1.2 m to the side; turned 38°, the
camera reads it out to 74.5° and 1.9 m. Does a camera looking to either side in turn read those tags and save those
robots, at no cost in turns, and does it add to a wider reading (wedges)?

**Seen before this plan** (16:55 on 22.12): exp189's and exp190's Actuals and the new tests; none of this plan's runs.

**Setup.** `--pan D` (letter `cD`; commit 1de0173): the brain's commands get a fifth column, the camera's turn off the
body's heading for its next look, which the world clips to ±38° (`forage2d.PAN_LIMIT`). The camera's rays, its
reading of the tags, the map's look and walls follow the turned camera; the bearing it gives is off the body's heading,
so the memory places a tag where it is. The teacher turns it ahead, right, ahead and left, a decision (1 s) each, while
it is awake and farther than 1 m from every plate it knows; lying, or nearer a known plate, it looks ahead, so that
docking, a plate's check and the dark count go as before. Assumed: the servo costs no battery, the turn is done (in
about 0.2 s) before the next look, the image is as sharp as looking ahead, and the camera swings round the body's
centre. Two arms on U4Pn (exp181's, k0, both worlds, 6 hours, ten flats): `c38`, and `c38` reading tags within 75° of
their face (`TAGS=s75`, exp188's wedges). `OUT=exp193 P=1 pc/teacher.sh deaths HOST ""
MIFOD5KG35B50L05Z60U4Pnc38:F`, c38 in flats 1, 2, 3, 4 and 6 on pc1 and home, 5, 7, 8 and 9 on the Mac, c38s75 in all
ten on pc2, to `runs/exp193`. Compared by arena with U4Pn (exp181) and s75 (exp188) by `spider.deaths_compare --flats`
(the deaths paired by arena with their error, as in exp190's Actual), and by kind where k1 (exp187) lives, as in exp190.

**Expected** (U4Pn in the ten flats: 108 deaths, 58 not slow, at gain 0.7 or more and nominal, of which 55 where k1
lives: 36 with a tag passed by; s75 90, not slow 41), written at 16:55:

- c38 dies fewer than 108 times: 70 %. 90 or fewer: 35 %.
- Not slow, c38 dies fewer than 58 times: 70 %. 41 or fewer: 30 %.
- Paired by arena, c38's deaths are below U4Pn's by more than twice their error: 40 %.
- c38's energy, paired by arena with U4Pn's over both worlds, is above it by more than twice the error: 45 %; not
  below it by more than twice the error: 85 %.
- Not slow, where k1 lives, c38 dies with a tag passed by 25 times or fewer: 55 %.
- c38 dies fewer times than s75 (90): 35 %.
- c38s75 dies fewer times than s75: 60 %; below it, paired by arena, by more than twice the error: 30 %.

**Decision** (set now). If c38 dies fewer than 108 times and its energy is not below U4Pn's by more than twice the
error, the pan joins the teacher (U4Pnc38): the robot's brain turns servo 21 as its commands say, and the pupil, whose
memory is the teacher's, gets the same sweep before its next distillation. Then the report proposes the pan before
wedges if c38 is within twice the paired error of s75, and says the two add up if c38s75 is below s75 by more than
twice the error. Else the pan stays off, and films of arenas where c38 dies and U4Pn lives show what the side looks
cost.

**Queued** (17:30 on 22.12, after the loss of every run at 17:01: [Computing on PCs](Computing-on-PCs)) as planned,
with the baselines run again as in exp192's note: U4Pn's (exp181's) on pc2, s75's on pc1 and pc2, k1's on the Mac.

**Actual** (the last run ended at 18:41 on 22.12; `spider.deaths_compare --flats` over the ten flats against U4Pn's
exp181 runs and s75's exp188 runs, `/tmp/x113/an193.py` by the arena's forward gain and by kind where k1 lives;
written at 18:53): 9 of the 11 items as expected. The pan joins the teacher. c38 dies 89 times in the ten flats (robust
65, nominal 24) against U4Pn's 108 (81, 27) and s75's 90 (items 1, 2 and 9 ✓); paired by arena with U4Pn's, −19 ±
10.0, 1.9 errors (item 5 ✗). Not slow it dies 38 times against 58 (items 3 and 4 ✓), −20 ± 8.5 paired. Its energy,
paired by arena with U4Pn's over both worlds, is +0.414 ± 0.110 an arena (items 6 and 7 ✓). Where k1 lives and the
robot is not slow, c38 dies 36 times, 16 of them with a tag passed by (item 8 ✓; U4Pn 36 of 55). c38s75 dies 78 times
(60, 18), fewer than s75 (item 10 ✓), −12 ± 9.1 paired by arena with s75's (item 11 ✗); its energy is above s75's by
+0.285 ± 0.102 and above U4Pn's by +0.724 ± 0.113.

The pan reads the tags beside the way: of U4Pn's 36 deaths with a tag passed by (not slow, where k1 lives), c38 lives
in 28 and c38s75 in 31, where s75, reading wider without the pan, lives in 20. The deaths it leaves are mostly with
every plate known: 42 of c38's 89 and 45 of c38s75's 78, against 26 of U4Pn's 108 (tags passed by 29 and 14 against
49). Its gain lies where the robot is not slow: from gain 0.7 to 1 it dies 10 times against U4Pn's 24, at 1 and above
4 against 7, nominal 24 against 27, and below 0.7 51 against 50.

![U4Pn's deaths in the ten flats turning its camera to either side (c38), with the tags read within 75° (c38s75) and
reading within 75° alone (s75), robust and nominal by class, and their energy paired by arena with
U4Pn's](images/exp193-ten.png)

![The same deaths and k1's by the robust arena's forward gain, and nominal, by class](images/exp193-kinds.png)

It costs the body. Looking aside at half its decisions, c38 meets walls it has not seen ahead: where both live (1131
of 1280 arena-worlds) it hits them 1.27 ± 0.14 times more a life than U4Pn and touches them awake 31 ± 2.7 s longer
(c38s75 1.04 ± 0.22 and 29 ± 4 s; s75 0.12 ± 0.28 and 2 ± 4 s). Those arenas still eat 0.74 ± 0.18 meals more and
hold +0.208 of its energy difference. c38s75's flats home, 2, 6, 7 and 9 moved from pc2 to pc1 at 18:00 (tasks 231 to
235).

**Lessons.** Turning the camera, not the body, reads the tags beside the way at no cost in turns: it saves more of the
robots that passed tags by than reading 15° wider does, and what kills after it is less finding the plates than living
on them. Its price is the walls: the look ahead is the robot's eye for its way, and a camera turned aside half the time
lets the robot walk into walls it has not seen, which on the real robot means wear. A sweep that looks ahead when the
way ahead is not held free might keep the reading and lose the hits.

**Decision** (by the plan's). c38 dies fewer than 108 times and its energy is above U4Pn's: the pan joins the teacher
(U4Pnc38). The robot's brain turns servo 21 as its commands say
([issue 62](https://github.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/issues/62)), and the pupil gets the same
sweep before its next distillation (exp195). c38 is within twice the paired error of s75 (−1 ± 9.3), so the report
proposes the pan before wedges. c38s75 is below s75 by 12 ± 9.1 deaths, not twice the error, so the report does not say
the two add up, though their energies do (+0.285 ± 0.102).

## 194. U4Pn's look stops where the tags are read (2026-12-22, done: the look wins back 36 of 162)

**Question.** The brain marks the floor looked at out to 2 m (`forage2d.TAG_REACH`), the reading it assumes, whatever
the camera reads. With the tags read only within 1.5 m (exp192's r1.5), U4Pn died 270 times in the ten flats against
108, 162 ± 14.4 more paired by arena: the floor 1.5 to 2 m off is held looked at while its tags go unread, so no
frontier leads back to them. Does a look that stops where the camera reads win those deaths back? And what does a look
shorter than the reading cost, if the brain takes the camera to read less far than it does (a cautious measure)?

**Seen before this plan** (18:17 on 22.12): exp192's r1.5 in all ten flats (270 deaths: robust 163, nominal 107;
paired with U4Pn's, +162 ± 14.4) and k1's (exp187) run again (46, as before); none of this plan's runs.

**Setup.** `--look-reach M` (letter `lN`, N/10 m; commit 5cb599f): the brain's look, the walls it faces and its
glances go no farther than M m; for U4Pn only the look counts, as it neither faces walls nor glances. Unset, the walks
are the same bits (each limit is the least of infinity and its own), and `l20`, the look's own reach, must give U4Pn's
bits: checked on flat 6 (Mac task 1565, to `runs/check194`). Two arms on U4Pn, k0, both worlds, 6 hours, ten flats,
to `runs/exp194`: `l15` with the tags read within 1.5 m (`TAGS=r1.5`, the names end in -r1.5; Mac tasks 1566 to
1575), and `l15` with the reading assumed, 2 m (flats 1, 2, 3, 4 and 6 on pc1, tasks 236 to 240; 5, 7, home, 8 and 9
on the Mac, 1576 to 1580): `[TAGS=r1.5] OUT=exp194 pc/teacher.sh deaths HOST "" MIFOD5KG35B50L05Z60U4Pnl15:F`,
queued at 18:17. The first is paired by arena with r1.5 (exp192: the same camera, the look out to 2 m), and both with
U4Pn (exp181), by `spider.deaths_compare --flats`.

**Expected** (U4Pn: 108 deaths in the ten flats, 81 robust and 27 nominal, 58 not slow; r1.5: 270, 163 and 107),
written at 18:17:

- l15 at r1.5 dies fewer times than r1.5, paired by arena, by more than twice the error: 90 %.
- l15 at r1.5 wins back at least half of r1.5's 162 deaths beyond U4Pn's (dies 189 times or fewer): 75 %. Dies 140
  times or fewer: 45 %. Fewer than U4Pn's 108: 7 %.
- l15 at r1.5's energy, paired by arena, is above r1.5's by more than twice the error: 85 %.
- Nominal, l15 at r1.5 dies 50 times or fewer: 55 %.
- l15 at 2 m dies more times than U4Pn: 55 %; more, paired by arena, by more than twice the error: 25 %.
- l15 at 2 m's energy is below U4Pn's by more than twice the error: 40 %.

**Decision** (set now). If l15 at r1.5 wins back at least half of r1.5's 162 deaths, the look must stop where the
camera reads: `--look-reach` goes with the reading wherever it is set, and the Tags session's measure sets both (the
report says so with exp192's ask). Then, if l15 at 2 m dies no more than U4Pn by more than twice the paired error and
its energy is not below U4Pn's by more than twice the error, a look shorter than the reading costs little: l15 joins
the teacher until the session (the pupil gets it at its next distillation), and the robot takes the shorter of the
reaches the session measures, walking or standing. Else the look must be the measured reach as near as can be, and the
session measures it walking as well as standing. If l15 at r1.5 wins back less than half, the reach kills by more than
the look: films of arenas where r1.5 dies and U4Pn lives show how, and a teacher that stands still to read
(exp192's Decision) is next.

**Actual** (the last run ended at 18:56 on 22.12; `spider.deaths_compare --flats` over the ten flats against U4Pn's
exp181 runs and r1.5's exp192 runs, `/tmp/x113/an194.sh`; written at 19:02): 3 of the 9 items as expected. The look that
stops at 1.5 m wins back 36 of r1.5's 162 deaths. l15 at r1.5 dies 234 times (robust 152, nominal 82) against r1.5's
270 (163, 107): −36 ± 15.9 paired by arena, 2.3 errors (item 1 ✓), but more than 189, 140 and 108 (items 2, 3 and 4
✗) and 82 times nominal (item 6 ✗). Its energy is above r1.5's by +0.669 ± 0.157 an arena over both worlds (item 5
✓), still 1.702 ± 0.136 below U4Pn's. Not slow it dies 163 times against r1.5's 203 and U4Pn's 58 (−40 ± 14.8 and
+105 ± 12.9 paired). l15 at 2 m dies 129 times (92, 37) against U4Pn's 108 (item 7 ✓), +21 ± 10.8 paired, 1.9 errors
(item 8 ✗), and its energy is 0.258 ± 0.134 below U4Pn's, also 1.9 errors (item 9 ✗); not slow 77 against 58.

The win is all in the deaths cut off from the frontier. r1.5 is cut off 126 times (robust 66, nominal 60) against
U4Pn's 42, and l15 at r1.5 88 times (50, 38): the look matched to the reading keeps a frontier over the floor whose
tags it has not read, as meant, and wins back 38 of the 84 cut-off deaths beyond U4Pn's. r1.5's other 78 extra deaths
come with a frontier left (144 against U4Pn's 66), and l15 leaves them as they were (146). Where both live (902 of
1280 arena-worlds) l15 at r1.5 walks 18.8 ± 2.2 m more a life than r1.5, eats 1.9 ± 0.29 meals more and lies 150 ± 18
s less: the frontiers it keeps send it back to look. At 2 m the shorter look trades one death for another: it is cut
off 32 times against U4Pn's 42, but dies 97 times with a frontier left against 66. Where both live (1103) it walks
11.3 ± 1.8 m more a life for 0.63 ± 0.17 meals more: it walks back to floor whose tags it had read.

![U4Pn's deaths in the ten flats with the tags read within 1.5 m (r1.5), the look stopped there too (l15r1.5) and the
look stopped at 1.5 m with the tags read within 2 m (l15), robust and nominal by class, and their energy paired by
arena with U4Pn's](images/exp194-ten.png)

![The same with the tags read within 1.5 m, paired with r1.5](images/exp194-r15.png)

The check before the runs (Mac tasks 1565 and 1581, `runs/check194`): `l20` and the reach unset give U4Pn's
`deaths.tsv` and `plates.tsv` in flat 6 byte for byte. l15 at 2 m's flats 8 and 9 moved from the Mac (1579, 1580) to
pc2 (3525, 3526) at 18:39. The films the Decision asks for were queued at 18:51: on pc1, 90 films to `runs/film194` of
30 arena-worlds drawn from the 52 where, not slow, r1.5 and l15 at r1.5 both die while U4Pn and k1 live, each as U4Pn,
r1.5 and l15 at r1.5, with the robot's memory 2 s before each narrow arm's death.

**Lessons.** A narrow reading kills two ways: the brain holds floor looked at whose tags it has not read, so no
frontier leads back to them, and the robot passes tags by while frontiers are still open elsewhere. A look matched to
the reading mends half the first and none of the second. The cut-off deaths beyond U4Pn's (84 of the 162) were in
exp192's runs before this plan, and bounded what a look could win; 75 % on winning 81 back was too much, and items 2,
3 and 6 were one bet. A look shorter than the reading is not free either: the floor it read but holds unlooked costs
walks.

**Decision** (by the plan's). l15 at r1.5 wins back less than half of the 162: the reach kills by more than the look.
The films are running (above). The teacher that stands still to read needs the reach standing, which only the Tags
session measures: without it, its reading would be a guess. Meanwhile exp196 runs the teacher as it is now, with the
pan (exp193), at the narrow reading, with and without l15: the sweep reads the tags beside the way, where the deaths
with a frontier left may lie. The plan's second branch is not reached; l15 at 2 m would have passed it by a hair (1.9
errors in deaths and in energy), and does not join: under the reading assumed it only costs.

**Addition: the films** (written at 19:14 on 22.12; `/tmp/x113/film194.py`, `film194b.py`; exp196's plan was written
before any of these films was seen). The films are the deaths runs: at all 60 of the narrow arms' deaths the film's
battery is at 0.003 or below, and at each of U4Pn's 126 first reads of a plate in these arena-worlds the film has the
tag in the camera's field within 2 m. For each plate a narrow arm had not read as it died though its map held the
plate's floor, the script takes the robot's decisions awake with the plate lit and the tag facing the camera within the
slant and no post between, and gives the plate the first of these classes it has decisions in: in the field within 1.5
m (unread by the 10 % miss), within 1.5 m beside the field but within 38° of it (where exp193's sweep turns the field),
in the field 1.5 to 2 m off (where the reading assumed reaches), and within 1.5 m beyond the sweep (only a turn of the
body reads it); a plate with none was never near.

Most of the narrow arms' deaths passed a tag within 1.5 m with the camera looking aside, where the sweep reaches. Of
the 38 plates r1.5 passed by, 21 were beside the field within the sweep, 9 in the field beyond 1.5 m, 4 only a turn
away, 3 in the field within 1.5 m and 1 never near; of l15r1.5's 31, 24, 5, 1, 0 and 1. By the best plate it passed
by, 18 of r1.5's 30 deaths and 22 of l15r1.5's 30 are the sweep's, 3 and 2 the reach's; the rest were in the field (3,
r1.5 only), a turn away (2 and 1), never near (1 and 1), knew every plate (1 and 1) or passed no plate by (2 and 3).
The look stopped at 1.5 m brings the robot nearer the tags but not in front of them: beyond 1.5 m in the field it
passes 5 plates against 9, beside it within the sweep 24 against 21. U4Pn read 36 of the 38 plates r1.5 passed by, 34
of them first from 1.5 m or more (median 1.88 m). The sweep looks to each side one decision in four: of the sweep
deaths' best plates, 12 of 18 (r1.5) and 14 of 22 (l15r1.5) stay within it for 4 decisions or more, and the sum of 1 −
0.75ⁿ over them, n the decisions within it, is 12.7 and 15.2 tags, were the paths unchanged.

![exp194's films: the plates each narrow arm passed by unread, by what reading them needed; its deaths by the best of
them; and how far U4Pn was from each tag r1.5 passed by as it first read it](images/exp194-films.png)

**Lessons.** The reach kills through the field's width. A tag on a wall alongside the way is in the field and within
its slant only while it lies 1.35 to 1.73 times its distance to the side ahead of the camera: within 2 m the camera
reads such tags on walls up to 1.19 m to the side, within 1.5 m only up to 0.89 m, and for a shorter stretch of the
way (at 0.8 m to the side 0.19 m of it against 0.31 m). Where U4Pn read the tag from about 1.9 m, the narrow arms come
level with it unread, and a look matched to the reading brings them nearer the walls, not in front of the tags.
Turned 38°, the camera reads such a tag within 1.5 m out to 1.44 m to the side: the deaths the narrow reading adds
are mostly ones the sweep may win back.

**Decision.** Nothing new: exp196, planned before these films, runs the sweep at the narrow reading, and its Expected
stands as written. Its Actual takes these 30 arena-worlds' deaths one by one.

## 195. The pupil of the teacher that turns its camera (2026-12-22, done: it copies its teacher, 59 deaths to 63)

**Question.** The pan joined the teacher (exp193): U4Pnc38 dies 89 times in the ten flats against U4Pn's 108, and 63
against 82 in the pupils' eight flats (1, 3, 4, 5, 2, 6, 7 and 9). The pupil copies the teacher's walking and lying;
its memory and the camera's sweep stay hand-made, the teacher's own. Does U4Pnc38's pupil keep the pan's gain over
U4Pn's pupil, or does a camera looking aside half the time, and the walls it meets more often, make the teacher harder
to copy?

**Seen before this plan** (18:55 on 22.12): exp192's and exp193's Actuals (in the eight flats c38 dies 63 times, robust
49 and nominal 14, against U4Pn's 82, 63 and 19: paired −19 ± 8.4; energy +0.480 ± 0.130), exp194's l15 at r1.5 in the
ten flats, the rounds 0 to 3 of exp191's seed 1 (U and Ut) and the smoke distillation with the pan (pc2 tasks 3523
and 3524: the pupil's film turns the camera ±38° awake and looks ahead lying); none of this plan's runs.

**Setup.** `distil --pan 38` (commit 5057848; the teacher's letter `c38` gives it): the teacher drives with the sweep,
the pupil's rounds keep it, and the grafted pupil carries it in its args.json into every run of it. Three seeds,
`EXP=exp195 S=N TAGS=U P=2 FLATS="1 3 4 5 2 6 7 9" pc/pupil.sh pc2 "" MIFOD5KG35B50L05Z60U4Pnc38` for N = 1, 2
and 3: each distilled from the pupils' start brain as exp191's U seeds are (`gaits/pupil-start.npz`, distil
`--skip-lying-motion`), grafted, fitted and run by `spider.deaths` at k0 over 6 hours in the eight flats to
`runs/exp195d`. Each seed is paired by arena with exp191's U seed of its number (U4Pn's pupil, the same start brain
and recipe), and with the teacher (exp193's c38) and U4Pn (exp181), by `spider.deaths_compare --flats`. The runs end
after 22:40: overnight if the machines stay on, else after the pause.

**Expected** (U4Pn's pupils of the lost start brain died 95, 98 and 118 times in the eight flats against the
teacher's 82, 22 more on average; exp191's new U seeds are not in yet), written at 18:55:

- Averaged over the seeds, the pupil dies fewer times than exp191's U seeds: 70 %. Fewer by 10 or more: 40 %.
- Averaged, it dies 85 times or fewer, the teacher's 63 and the old pupils' 22: 40 %.
- Its energy, paired by arena with the U seed of its number over both worlds, is above it, averaged over the seeds:
  70 %. No seed's is below by more than twice the error: 80 %.
- Where both live, the pupil hits walls more times a life than the U seed of its number, in each seed: 75 %.

**Decision** (set now). If, averaged over the seeds, the pupil dies no more often than exp191's U seeds and no seed's
energy is below by more than twice the error, the pupil keeps the sweep: the next pupils are U4Pnc38's, and the
robot's brain turns servo 21 (issue 62) before a pupil runs on the robot. Else films of arenas where the pupil dies and
the U seed lives show what the sweep costs the copy, and until they explain it the sweep stays the teacher's alone.

**Queued** (18:56 on 22.12, commit 5057848): pc2 tasks 3575 to 3610 at priority 2, twelve a seed (distil, graft, the
two fits and the deaths in the eight flats). The distils run beside exp191's seeds, so they end after 22:40.

**Actual** (22:49 on 22.12; `FETCH=1 PNG=1 bash /tmp/x113/an195.sh`): 6 of 6. The pupil keeps the sweep and copies
its teacher. Its seeds die 58, 58 and 62 times in the eight flats (robust 43, 46 and 48, nominal 15, 12 and 14)
against its teacher's 63 (49 and 14) and exp191's U seeds' 115, 101 and 86. Paired by arena with its teacher, each
seed dies −5 ± 7.0, −5 ± 7.7 and −1 ± 8.4 times, and the three as one gather +0.004 ± 0.101 of energy over both
worlds: a pupil as good as its teacher. Paired with U's seed of its number, each dies 57 ± 10.0, 43 ± 9.3 and 24 ± 9.3
times fewer, with +0.976 ± 0.140, +0.746 ± 0.138 and +0.402 ± 0.150 of energy (+0.708 ± 0.084 as one, the teacher's
+0.704 ± 0.113). Not slow (robust at forward gain 0.7 and above, and nominal) it dies 28, 28 and 31 times against the
teacher's 23 and the U seeds' 66, 59 and 45.

![exp195: deaths by world and kind, and energy against U, of c38's pupil, c38 and U4Pn](images/exp195-deaths.png)

- Averaged over the seeds, the pupil dies fewer times than exp191's U seeds: ✓ (59.3 against 100.7). Fewer by 10 or
  more: ✓.
- Averaged, it dies 85 times or fewer: ✓ (59.3).
- Its energy, paired with the U seed of its number, is above it, averaged over the seeds: ✓ (+0.708 ± 0.084). No
  seed's is below by more than twice the error: ✓ (the least +0.402 ± 0.150).
- Where both live, the pupil hits walls more times a life than the U seed of its number, in each seed: ✓ (+1.76 ±
  0.09, +1.80 ± 0.09 and +1.34 ± 0.08).

**Lessons.** The pan's gain passes to the pupil whole: the camera turning aside half the time does not make the
teacher harder to copy, while U4Pn's pupil dies 19 times more than its teacher (100.7 against 82). The recipe is the
same (U), so the difference is in the teacher; why is not measured here. In the fits, the pupil driving, c38's pupil
gets up late as a charge stops 0.44 times an episode against U's 0.71 (U's seed 1 at 1.22 in both its fits), the
stops as many (52 to 66 an episode against 47 to 65). The hits are the pan's price, its teacher's too (+2.0 to +2.4
a life against U).

**Decision.** By the rule, the next pupils are the newest teacher's, c38e10 (exp200; with the last walk), and the
robot's brain turns servo 21 (issue 62) before a pupil runs on the robot.

## 196. The teacher with the pan where the tags are read within 1.5 m (2026-12-22, done: the sweep wins back 150 of 162)

**Question.** If the robot's camera reads the tags only within 1.5 m, U4Pn dies 270 times in the ten flats against
108 (exp192), and a look that stops at 1.5 m wins back only 36 of the 162 (exp194). Since then the pan joined the
teacher (exp193): the camera sweeps ±38° and the deaths with a tag passed by fell from 49 to 29. The Tags session
decides whether the robot needs bigger tags; what it is worth depends on how the teacher as it is now, U4Pnc38, lives
with the narrow reading. Does the sweep, which reads more of the floor the robot passes, win back what the narrow
reading costs? And, since the sweep also marks more floor looked at out to 2 m, does a look stopping at 1.5 m help it
more than it helped U4Pn?

**Seen before this plan** (18:59 on 22.12): all of exp194 (l15 at r1.5 234 deaths, robust 152 and nominal 82,
against r1.5's 270, −36 ± 15.9 paired; energy +0.669 ± 0.157; l15 at 2 m 129 against U4Pn's 108, +21 ± 10.8) and
exp193's Actual; none of exp194's films (pc1, runs/film194) and none of this plan's runs.

**Setup.** Two arms on U4Pnc38 with the tags read within 1.5 m (`TAGS=r1.5`), k0, both worlds, 6 hours, ten flats,
to `runs/exp196`: `c38` (U4Pnc38, the teacher) and `c38l15` (with `--look-reach 1.5`, exp194's letter):
`TAGS=r1.5 OUT=exp196 pc/teacher.sh deaths HOST "" MIFOD5KG35B50L05Z60U4Pnc38[l15]:F`, c38 on the Mac and c38l15 on
pc1 after its films. Both are paired by arena with r1.5 (exp192) and c38 at 2 m (exp193), and c38l15 with l15 at
r1.5 (exp194) and with c38 at r1.5, by `spider.deaths_compare --flats`.

**Expected** (r1.5: 270 deaths, 163 robust and 107 nominal, 203 not slow; c38 at 2 m: 89, 38 not slow), written at
18:59:

- c38 at r1.5 dies fewer times than r1.5, paired by arena, by more than twice the error: 80 %.
- c38 at r1.5 wins back at least half of r1.5's 162 deaths beyond U4Pn's (dies 189 times or fewer): 40 %.
- c38l15 at r1.5 dies fewer times than c38 at r1.5, paired by arena, by more than twice the error: 55 %.
- c38l15 at r1.5 dies 189 times or fewer: 55 %. Within 50 of c38 at 2 m (139 or fewer): 15 %.
- c38l15 at r1.5's energy, paired by arena, is above c38 at r1.5's by more than twice the error: 60 %.

**Decision** (set now). If c38l15 at r1.5 dies 139 times or fewer, the sweep with a look matched to the reading makes
a 1.5 m reading nearly as safe as 2 m: the Tags session measures the reach and the look follows it, with no need for
bigger tags. Else, if c38l15 at r1.5 dies fewer than c38 at r1.5 by more than twice the paired error, the look follows
the reading (as exp194 says) but the reach still kills: the report asks the session for bigger tags as well as the
measures walking and standing, and the teacher that stands still to read waits for the standing measure. Else films
of arenas where c38l15 at r1.5 dies and c38 at 2 m lives, beside exp194's.

**Queued** (19:00 on 22.12, commit 5057848): c38 on the Mac, tasks 1582 to 1591, and c38l15 on pc1, tasks 331
to 340, both at priority 1 in the flats' order 5, 7, 8, 9, 4, 6, 3, 2, 1 and home.

**Actual** (the last run ended at 19:47 on 22.12; `spider.deaths_compare --flats` over the ten flats against r1.5's
exp192 runs and against c38 at r1.5, `/tmp/x113/an196.sh`; written at 19:53): 6 of the 6 items as expected, two by a
hair. With the sweep the narrow reading costs little. c38 at r1.5 dies 144 times (robust 97, nominal 47) against
r1.5's 270 (163, 107): −126 ± 15.9 paired by arena (item 1 ✓), and 189 times or fewer (item 2 ✓). c38l15 at r1.5
dies 120 times (83, 37): −24 ± 11.6 paired with c38 at r1.5, 2.1 errors (item 3 ✓), −150 ± 15.9 with r1.5 and
−114 ± 14.5 with l15 at r1.5 (exp194); 189 and 139 times or fewer (items 4 and 5 ✓). Its energy is above c38 at
r1.5's by +0.255 ± 0.122 an arena over both worlds, 2.1 errors (item 6 ✓). Against c38 at 2 m (exp193) c38l15 at
r1.5 dies +31 ± 10.3 more, robust +18 ± 7.7 and nominal +13 ± 6.9, with 0.802 ± 0.115 less energy; not slow it dies
65 times against c38's 38 and U4Pn's 58 (+27 ± 9.1 paired with c38).

The sweep wins in both ways a narrow reading kills (exp194's Lessons). Cut off from the frontier, r1.5 dies 126
times, c38 at r1.5 64 and c38l15 at r1.5 48 (c38 at 2 m 25); with a frontier left, 144, 80 and 72 (c38 at 2 m 64).
So 23 of the 31 deaths c38l15 at r1.5 dies beyond c38 at 2 m are cut off, and 39 of its 48 cut-off deaths are
asleep; the look stopped at 1.5 m saves the robust ones (39 to 24) but not the nominal (25 to 24). Where both live
(1081 of 1280 arena-worlds) c38l15 at r1.5 walks 12.6 ± 1.8 m more a life than c38 at r1.5, eats 1.0 ± 0.2 meals
more and lies 100 ± 14 s less: as in exp194, the frontiers it keeps send it back to look. The slow robots die as
before: below gain 0.7 (100 robust arena-worlds) c38 at r1.5 dies 60 times, c38l15 at r1.5 55 and c38 at 2 m 51.

Against exp194's films (seen after this plan; `/tmp/x113/an196b.py`): of the 30 filmed arena-worlds where r1.5 died,
c38 at r1.5 lives in 26, in 15 of the 18 where the best plate r1.5 passed by lay beside the field within the sweep
and in 11 of the other 12; of l15 at r1.5's 30, c38l15 at r1.5 lives in 25, in 20 of 22 and in 5 of 8. The sweep
saves the deaths the films gave it, and most of the others too: a robot that reads one plate sooner walks another way.

![The deaths in the ten flats with the tags read within 1.5 m: U4Pn (r1.5), its look stopped there too (l15r1.5),
the teacher with the pan (c38r1.5), its look stopped there too (c38l15r1.5) and the pan with the tags read within 2 m
(c38), robust and nominal by class, and their energy paired by arena with r1.5's](images/exp196-r15.png)

![The same for the pan's three arms, paired with c38 at r1.5](images/exp196-c38.png)

c38l15's flats 2, 1 and home moved from pc1 (tasks 338 to 340, removed while queued) to the Mac (1592 to 1594) at
19:16, the same command byte for byte; pc1 ran flats 5, 7, 8, 9, 4, 6 and 3 (331 to 337).

**Lessons.** The camera's sweep does most of what bigger tags would: at a 1.5 m reading the teacher with it dies 144
times against 270 without it, and with its look stopped at the reading 120, 31 ± 10.3 more than at 2 m. Items 2 and
5 (40 % and 15 %) were too timid: exp194's films, seen after this plan, put most of the narrow reading's deaths
beside the field within the sweep, and exp193's Actual already said as much, the sweep cutting the deaths with a tag
passed by from 49 to 29. The look matched to the reading helps the sweep about as much in share as it helped U4Pn
(17 % of 144 against 13 % of 270), not more; items 3 and 6 passed by 2.1 errors, a hair.

**Decision** (by the plan's). c38l15 at r1.5 dies 120 times, 139 or fewer: the sweep with a look matched to the
reading makes a 1.5 m reading nearly as safe as 2 m. The Tags session measures the reach, walking and standing, and
the look follows it (`--look-reach`, letter `l`); bigger tags are not asked for. A reach below 1.5 m is untested: if
the session measures one, the teacher runs at it before any tags change. Until the session the teacher stays U4Pnc38
with its look at the reading assumed (2 m), and its pupil (exp195) is distilled as planned.

## 197. How much finding the plates is still worth to the teacher with the pan (2026-12-22, done: 36 of 89)

**Question.** The pan joined the teacher (exp193): U4Pnc38 dies 89 times in the ten flats against U4Pn's 108, and 42
of its 89 deaths knew every plate as they died, against 26 of U4Pn's. Knowing from the start where every plate is,
U4Pn died 46 times (exp187), so a better exploring could have saved at most 62 of U4Pn's deaths. How many of c38's
89 could it still save? And does the pan cost deaths where finding the plates is moot? Looking aside at half its
decisions, c38 hits walls 1.27 ± 0.14 times more a life than U4Pn where both live (exp193), and its sweep reads the
tags beside the way, which a robot knowing every plate no longer needs.

**Seen before this plan** (20:05 on 22.12): exp193's and exp196's Actuals, exp187's runs; none of this plan's runs.

**Setup.** U4Pnc38 knowing every plate (`--know-chargers 1`: the place, not whether it is lit), `KNOW=1 OUT=exp197
P=1 pc/teacher.sh deaths HOST "" MIFOD5KG35B50L05Z60U4Pnc38:F`, flats 1, 2, 3 and 4 on pc1 and home, 5, 6, 7, 8 and
9 on the Mac, 6 hours, both worlds, to `runs/exp197` (the names end in -k1). Compared by arena by
`spider.deaths_compare --flats` with U4Pn knowing every plate (exp187's runs, run again after the loss) and with
c38 (exp193), the not-slow line (robust at gain 0.7 and above, and nominal) and where both live (hits, touching
awake) as printed.

**Expected** (U4Pn knowing every plate: 46 deaths, 43 robust and 3 nominal, 9 not slow; c38: 89, 65 and 24, 38 not
slow), written at 20:05:

- c38 knowing every plate dies fewer than 54 times: 75 %. Fewer than U4Pn knowing every plate (46): 35 %.
- Paired by arena with U4Pn knowing every plate, its deaths are within twice their error: 70 %.
- Not slow it dies 12 times or fewer: 65 %.
- Where both live, it hits walls more a life than U4Pn knowing every plate by more than twice the error: 75 %.
- Its energy, paired by arena with U4Pn knowing every plate over both worlds, is within twice the error: 60 %.
- Paired by arena with c38, its deaths are below by more than twice their error: 95 %.

**Decision** (set now). 89 less its deaths is the most a better exploring can still save the teacher (Goals and
plan, the report). If it dies more than U4Pn knowing every plate by more than twice the paired error, the pan costs
deaths where finding the plates is moot: films of arenas where c38 hits walls most against U4Pn show where, and a pan
gated on the way ahead (looking aside only while a look ahead would add nothing to the map) is designed from them.
Else the pan's price is the knocks alone, which the robot will show once its brain turns the camera
([issue 62](https://github.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/issues/62)), and the teacher's next
step waits on the Tags session.

**Queued** (20:06 on 22.12, commit 094588e): flats 1 to 4 on pc1, tasks 338 to 341, and home, 5, 6, 7, 8 and 9 on
the Mac, tasks 1595 to 1600, all at priority 1.

**Actual** (the last run ended at 20:24 on 22.12; `spider.deaths_compare --flats` over the ten flats against U4Pn
knowing every plate (k1, exp187's runs) and against c38 (exp193), `/tmp/x113/an197.sh`; written at 20:35): 5 of the
7 items as expected. Knowing every plate, the teacher with the pan dies about as often as U4Pn: 53 times (robust 46,
nominal 7) against k1's 46 (43, 3), +7 ± 6.7 paired by arena (robust +3 ± 5.9, nominal +4 ± 3.2): fewer than 54
(item 1 ✓), not fewer than 46 (item 2 ✗), within twice the paired error (item 3 ✓). Not slow it dies 18 times
against k1's 9, +9 ± 5.0 (item 4 ✗), 15 of the 18 asleep against 5 of the 9. Where both live (1208 of 1280
arena-worlds) it hits walls 1.02 ± 0.26 times more a life than k1 (item 5 ✓), touches them 26 ± 4.5 s more awake,
lies 42 ± 14 s more, walks 5.0 ± 1.3 m less and eats 0.14 ± 0.06 meals more. Its energy is 0.026 ± 0.073 below
k1's an arena over both worlds (item 6 ✓; robust +0.036 ± 0.122, nominal −0.087 ± 0.081). Paired with c38 it dies
36 ± 9.1 fewer times (robust −19 ± 7.4, nominal −17 ± 5.2; item 7 ✓) and stores 0.622 ± 0.095 more an arena. Cut
off from the frontier it dies 4 times, against c38's 25 and k1's 7.

So a better exploring can still save at most 89 − 53 = 36 of the teacher's deaths, against 62 of U4Pn's (exp187).
Of the 53 it dies knowing every plate, 35 are robust below forward gain 0.7, where k1 dies 37 and c38 51: the slow
robots die whatever they know. The pan's knocks are paid for in the score: it takes 0.1 of a battery a knock and
0.001 a second of touching (`--hit 1` and `--collision 0.01` over a 600 s life), some 0.13 a life where both live,
and there c38k1 takes 0.04 ± 0.02 more from the plates and spends 0.11 ± 0.03 less, its energy level with k1's.

![The deaths in the ten flats of U4Pn knowing every plate (k1), the teacher with the pan knowing every plate (c38k1)
and not (c38), robust and nominal by class, and their energy paired by arena with k1's](images/exp197-ten.png)

**The death on a dark plate** (beyond the items; `/tmp/x113/dark197.py`). Most of the asleep deaths are of one kind,
with the pan or without: the robot lies down on a dark plate and dies there while its memory holds a plate lit that
is lit, 1.9 to 5.6 m away when it knows every plate. Alike: with 4 meals, dead before 2000 s.

| Run | Asleep deaths | On a dark plate, a lit one held | Of them alike |
|---|---|---|---|
| U4Pn knowing every plate (k1, exp187) | 16 | 10 | 6 |
| c38 knowing every plate (c38k1) | 17 | 15 | 9 |
| U4Pn (exp181) | 54 | 16 | 9 |
| c38 (exp193) | 42 | 22 | 15 |

Of c38k1's 26 deaths where k1 lives, 14 are asleep and 13 of them are such. The alike ones run the same way. The
robot eats 4 meals on the plate it starts on, which then goes dark, and gets up on it at 352 to 635 s with 0.80 to
0.996 of a battery, no plate in the flat lit then, 1.8 to 5.1 m from the plate held lit at the end. It walks 13 to
29 m in 110 to 220 s, touching walls 21 to 52 s with 1 to 8 blows, lies down on a dark plate at 541 to 855 s and dies
there 550 to 930 s later without getting up. In seven of c38k1's nine U4Pn lives, knowing every plate and not (home
nominal and robust 2000127, flat 1 nominal 2000135 and robust 2000149, flat 8 nominal 2000100 and robust 2000123,
flat 9 robust 2000100); c38 not knowing dies in two of them (flat 1 nominal 2000135, flat 8 robust 2000123) at the
same second, so knowing changed nothing there. It looks like exp152's death: there, in 37 of 47 deaths asleep the
memory flipped another plate lit a median 633 s after the lie-down, 349 s after the plate had truly relit, when the
battery no longer lasted the walk to it (`--lit-afford`: 0.05 and 0.025 a metre), so that the senses hid it; neither
a shorter dark hold nor exploring rather than waiting for a relight the battery does not last (`--dark-lasts`) passed.

**Lessons.** Where finding the plates is moot the pan costs knocks, not deaths: 1.02 ± 0.26 more a life, which its
meals pay for in the score and the real robot will pay for in its servos (issue 62). Item 4 (65 %) took k1's 9
not-slow deaths for the pan's floor, but the pan's extra ones are asleep, and 13 of the 14 asleep where k1 lives are
the death on a dark plate. That death is the teacher's own, not exploring's: U4Pn knowing every plate dies it 10
times. exp152 found its likely mechanism and no mend; since then the teacher learnt to explore, and of the deaths
left once every plate is known and the robot is not slow, it is now most. The bound for exploring fell from 62 to 36:
the pan found most of what knowing every plate gives.

**Decision** (by the plan's). c38k1 dies 7 ± 6.7 times more than k1, within twice the error: the pan's price is the
knocks alone (issue 62), and the teacher's next step on exploring waits on the Tags session. Beyond the plan: the
death on a dark plate is a mend apart, so films of all of them knowing every plate (exp198) check that it is exp152's
and measure what a mend must beat: how long before the memory's flip the plate had truly relit, and whether the
battery as it lay down lasted the relight its memory expected.

## 198. Why the teacher dies on a dark plate with a lit one held (2026-12-22, done: it waits at the plate emptied last)

**Question.** Knowing every plate, the teacher with the pan dies asleep 17 times in the ten flats, 15 of them lying on
a dark plate while its memory holds a plate lit that is lit (exp197); U4Pn knowing every plate dies so 10 times of 16.
exp152 found such deaths in an older teacher: its memory flipped the plate lit a median 633 s after the robot lay
down, 349 s after the plate had truly relit, when the battery no longer lasted the walk there (`--lit-afford` hid
it). Is it the same death now? What would a mend have to beat: how long before the memory's flip had the plate
relit, and did the battery the robot lay down with last the relight its memory expected? And in the seven arenas
where c38k1 dies alike and U4Pn knowing every plate lives, what does U4Pn do instead?

**Seen before this plan** (20:40 on 22.12): exp197's runs and their deaths' lines, exp152's Actual, the teacher's
rule (`fast_reflex.teach`) and the trace's columns; no film of these arenas.

**Setup.** Films with every plate known, `KNOW=1 OUT=film198 FLEN=S [FILM_WORLD=robust] pc/teacher.sh films mac ""
ARM:FLAT:ARENA`, each 20 s longer than the life in the deaths run, on the Mac: c38k1's 15 deaths on a dark plate
(arm `MIFOD5KG35B50L05Z60U4Pnc38`), k1's 10 (`MIFOD5KG35B50L05Z60U4Pn`), and U4Pn knowing every plate in the seven
arenas, as long as c38k1's films there. `/tmp/x113/film198.py` reads the traces: the plate it dies making for (the
deaths' goal), when its memory flipped it lit (held) and when it truly relit (dark), the battery as it lay down and
at the flip against `--lit-afford`'s line (0.05 and 0.025 a metre of lit_near), and the relight its memory expected
as it lay down (relight) against what the battery lasts lying (2000 s a battery).

**Expected** (written at 20:40):

- Each death film dies within a second of its deaths run: 90 %.
- In at least 20 of the 25 deaths the memory flips that plate lit only after the robot lay down, with the battery
  below `--lit-afford`'s line from then on: 75 %.
- The plate had truly relit a median 200 s or more before the memory flipped it: 70 %.
- As it lay down, the battery lasted the relight its memory expected in at most 8 of the 25: 65 %.
- In at least 5 of the seven arenas U4Pn lies down after its wake with more battery than c38k1: 55 %.

**Decision** (set now). If items 2 and 3 hold, it is exp152's death, and the mend is a last walk: lying on a plate
whose relight its memory expects after its battery ends, the teacher gets up while the battery still lasts the walk
to the plate held dark whose relight it expects soonest, a gamble taken only by a robot its memory says will die
waiting; it is built as a teacher flag and judged over the ten flats by exp149's rule. Else the films show another
death, and its mend is designed from them.

**Note** (added at 20:44, when 26 of the 32 films had ended and none had been read). The last walk is near two mends
that lost. exp164's J600 got up for a plate held dark for 600 s: a gamble that lost 34 arenas and won 18. exp184's
E50A got up, as a charge stopped, for the plate held dark whose walk and wait the battery lasted, or else the
cheapest: 112 deaths against U4Pn's 108, as a slow robot's walk costs up to twice its price. The last walk differs
from both only in when it gets up: last, so that the plate it lies on has the most time to relight, and so has the
one it walks to. So `film198.py` also finds, in each death that is exp152's (items 2 and 3), the last decision at
which the battery lasts the walk to the plate held dark whose relight the memory expects soonest (as `--lit-afford`
prices it: 0.05 and 0.025 a metre as the crow flies), and whether that plate was lit when the walk would have ended
(PACE, 8 s a metre as the crow flies). And it tells where the battery went between the last wake and the lie-down,
by the aims in the trace (the arm's leading MI: fed above 0.5, it explores while a frontier is left, though it knows
every plate). One more item, written now:

- The last walk's plate was lit when the walk would have ended in at least half of exp152's deaths: 40 %.

The last walk is built only if that holds; else no getting up mends these deaths, and the walks before the lie-down
say whether lying down sooner would have (the plate count, which the report asks about, would end the exploring).

**Actual** (the films ended at 20:44 on 22.12, Mac tasks 1602 to 1633; `/tmp/x113/film198.py`, `pair198.py`; the
plates' docks checked against the films: every second charging is within 0.10 m of one): all 5 items as expected,
and the note's one too. It is exp152's death, but the films show what leads to it: the robot waits at the plate it
emptied last.

- Item 1 ✓: all 25 films die within a second of their deaths runs.
- Item 2 ✓: in all 25 the memory flips the plate lit only after the robot lay down (434 to 851 s after, the median
  723 s), with the battery below `--lit-afford`'s line from then on.
- Item 3 ✓: the plate had truly relit a median 331 s before the flip (19 to 569 s).
- Item 4 ✓: in none of the 25 did the battery as it lay down (0.27 to 0.48, 549 to 952 s of lying) last the relight
  its memory expected at the plate it lay on (685 to 1168 s off).
- Item 5 ✓: U4Pn lies down after its wake with more battery than c38k1 in 6 of the 7 arenas. But that lie-down is a
  charge at a lit plate in 4 of them; at its first lie-down on a dark plate it too has more in 6 of 7, by a median
  of only 0.02 (−0.02 to +0.25).
- The note's item ✓: the plate a last walk would have walked to was lit when the walk would have ended in 23 of the
  25 (it would have got up 194 to 443 s before the death, for 1.9 to 6.9 m; in 15 for the plate the memory later
  flipped).

**The plate it waits at.** In 19 of the 25 deaths the robot lay down on the plate it had emptied last of the four, in
4 on the third and in 2 on the second. Where U4Pn lives in the seven arenas, it lay down on none it had emptied last
(on the first in 2, the second in 3, the third in 2). The memory expects a plate to relight 1200 s after the robot
emptied it, and the plate emptied last is the last to relight. Lying down, the teacher waits at the nearest plate it
holds dark (`--dark-relight` unset), and in 24 of the 25 every plate was dark when it last woke. It woke with 0.54
to 0.995 of a battery (in the 15 alike deaths 0.80 to 0.995), then walked 2 to 29 m before it lay down, 77 % of that
time with the aim frontier: fed, the arm's leading MI explores while a frontier is left, though it knows every plate.
It lay down near where the walk had left it, most often at the plate it had just emptied. U4Pn explores alike and
lies down with about as much battery; it lives because its walk left it nearer a plate it had emptied sooner.

![exp198's 25 deaths from the last wake: when the goal plate relit, when the memory held it lit, and when a last walk
would have gone; and which plate the robot waits at, as it emptied them, against U4Pn where U4Pn
lives](images/exp198-films.png)

**Lessons.** The memory learns of a relight a median 331 s late, as exp152 found, but the robot would not need it to
if it waited at the right plate: it waits at the nearest held dark, which after its fed exploring is most often the
one it emptied last, the last to relight. In these deaths a last walk would have found its plate lit 23 times of 25.
What it costs is where the robot lives: it may walk away from a plate that would have relit in time, and a slow
robot pays up to twice the walk's price (exp184), so it may die on the way. Choosing the plate to wait at as the
robot lies down (exp184's E50A) did not join (112 deaths against 108); the last walk leaves the choice to the last
moment, when the battery says it must.

**Decision** (by the plan's and the note's). Items 2 and 3 hold and the last walk's plate was lit in 23 of 25, so the
last walk is built as a teacher flag: lying on a plate held dark whose relight the memory expects after the battery
runs out, once the battery only just lasts the walk (as `--lit-afford` prices it, with its spare) to the plate held
dark whose relight the memory expects soonest, the senses show that plate and the teacher gets up for it. It is
judged over the ten flats against U4Pnc38 (exp193) by exp149's rule (exp199).

## 199. The teacher's last walk (2026-12-22, done: joins, 79 of 89)

**Question.** Lying on a dark plate, most often the one it emptied last, the teacher dies waiting for a relight its
memory expects after its battery runs out, while a plate it emptied sooner has relit (exp198: the plate a last walk
would have reached was lit in 23 of 25 such deaths). Does getting up for that plate once the battery only just lasts
the walk mend these deaths without new ones on the way, and does it join the teacher by exp149's rule?

**Seen before this plan** (21:06 on 22.12): exp198's films and Actual, the deaths of c38 (exp193) and c38k1 (exp197),
and the flag's test; no run with the flag.

**Setup.** `--dark-last 0.05` (letter `e05`, commit a635222). Lying on a plate held dark whose relight the memory
expects after its battery would run out lying (2000 s a battery), with another plate held dark whose relight it
expects sooner, once the battery lasts the walk to the soonest of them as `--lit-afford` prices it (0.025 a metre as
the crow flies) with less than 0.05 to spare, the senses show that plate and the teacher gets up for it; up, it keeps
walking there till it lies down again or a plate held lit is shown. Unset, the flag gives the same bits by
construction. The arm `MIFOD5KG35B50L05Z60U4Pnc38e05` (c38e05) dies in the ten flats not knowing the plates (k0,
paired with c38) and knowing every plate (k1, paired with c38k1), `OUT=exp199 P=N pc/teacher.sh deaths HOST ""
ARM:FLAT`: flats 1 to 4 on pc1 and the others on the Mac, k0 at priority 2 and k1 at 1. And films knowing every
plate of c38k1's 15 deaths on a dark plate (exp198's list), each 300 s longer than the life it died, `KNOW=1
OUT=film199 FLEN=S [FILM_WORLD=robust] pc/teacher.sh films mac "" ARM:FLAT:ARENA` at priority 3: whether the robot
got up for a last walk (the trace's aim `last`), and where the walk ended. Deaths paired by arena with
`spider.deaths_compare` (`/tmp/x113/an199.sh`); the deaths on a dark plate with a lit one held counted as in exp197
(`/tmp/x113/dark197.py`).

**Expected** (written at 21:06):

- c38e05 dies fewer times than c38's 89 in the ten flats: 75 %.
- It dies at most 79 times: 50 %.
- Its deaths asleep on a dark plate with a lit one held fall from c38's 22 to at most 11: 55 %.
- It dies astray at least 3 times where c38 lives (a last walk run out on the way): 50 %.
- Its energy is not below c38's by twice the paired error: 85 %; it is above: 60 %.
- Knowing every plate it dies fewer times than c38k1's 53: 80 %; at most 45 times: 50 %.
- Knowing every plate it lives the whole 6 hours in at least 10 of the 15 arenas where c38k1 died on a dark plate:
  50 %.
- In at least 13 of the 15 films the robot gets up for a last walk: 80 %; in at least 11 the walk ends with a charge
  at the plate it walked to: 60 %.

**Decision** (set now). By exp149's rule over the ten flats not knowing the plates: if c38e05 dies fewer times than
c38 and its energy is not below c38's by twice the paired error, the last walk joins the teacher, U4Pnc38e05 is the
teacher a pupil learns from next, and c38e05 less c38e05 knowing every plate is what exploring can still save. Else,
if the films show the walks taken but run out on the way, the walk is priced by the path and the robot's learnt
gain (as `--walk-gain` prices it), or given more to spare, and tried again; if the walks are not taken, the trigger
is mended first.

**Actual** (k0's last run ended at 21:28 on 22.12, k1's at 21:42; `spider.deaths_compare --flats` over the ten flats, k0
against c38 (exp193) and k1 against c38k1 (exp197), `/tmp/x113/an199.sh`, the deaths on a dark plate by
`/tmp/x113/dark199.py`; written at 21:42): 8 of the 11 items as expected. Not knowing the plates the teacher with the
last walk dies 79 times (robust 64, nominal 15) against c38's 89 (65, 24), −10 ± 3.7 paired by arena (robust −1 ± 2.2,
nominal −9 ± 3.0): fewer than 89 (item 1 ✓), at most 79 (item 2 ✓). Its deaths asleep on a dark plate with a lit one
held fall from 22 to none (item 3 ✓). Where c38 lives it dies twice, once astray and once out of reach (item 4 ✗). Its
energy is 0.032 ± 0.020 above c38's an arena over both worlds (items 5 and 6 ✓; robust −0.000 ± 0.028, nominal +0.064 ±
0.030). Not slow it dies 28 times against c38's 38, −10 ± 3.5, with 0.041 ± 0.018 more energy. Knowing every plate it
dies 46 times (robust 40, nominal 6) against c38k1's 53 (46, 7), −7 ± 3.9 paired: fewer than 53 (item 7 ✓), not at most
45 (item 8 ✗); not slow 9 times against 18, −9 ± 3.6, its energy +0.018 ± 0.019. Of the 15 arenas where c38k1 died on a
dark plate it lives the whole 6 hours in 10 (item 9 ✓) and dies astray in 5, the films' five, each within a second of
its film.

The walk does not save robots slower than the parquet: robust below forward gain 0.7 it dies 51 times, as c38 does, but
47 of them astray against 31 (asleep 2 against 18). In 23 arenas where c38 died asleep it died astray, each time after
getting up from a dark plate with 0.10 to 0.35 of a battery; in 22 of them it died 168 to 1950 s sooner than c38 (a
median 284 s), in one 1361 s later. Where it gains, it gains on the plate: it lives in 12 arenas where c38 dies (9
nominal), all of them asleep in c38.

![The deaths in the ten flats of c38 and the teacher with the last walk (c38e05), robust and nominal by class, and
c38e05's energy paired by arena with c38's](images/exp199-k0.png)

![The deaths in the ten flats knowing every plate of c38 (c38k1) and the teacher with the last walk (c38e05k1), robust
and nominal by class, and c38e05k1's energy paired by arena with c38k1's](images/exp199-k1.png)

**The films** (c38k1's 15 deaths on a dark plate, knowing every plate, each 300 s longer than the old life;
`/tmp/x113/film199.py`, `fig199.py`). In all 15 the robot got up for a last walk (item 10 ✓), at the top of the
trigger's band (0.073 to 0.220 left, 2.7 to 6.9 m from the plate as the crow flies). In 9 the walk ended with a charge
at the plate it walked to (item 11 ✗), and in 1 (home, robust, arena 2000128) its own plate relit as it got up and it
charged where it lay; these 10 were alive at the film's end. In 5 it died on the way, 0.27 to 0.67 m short of the plate
(flat 6, robust, arena 2000143: 2.72 m): the walk took all its battery, 1.26 to 1.62 times the price as the crow flies,
where the walks that ended with a charge took 0.80 to 1.37 times it. The robots that died on the way had a lower learnt
forward gain as they got up (0.58 to 0.78) than those that charged (0.73 to 0.99). Four of the five died 200 to 370 s
sooner than without the walk, the fifth (flat 6, robust, 2000143) at 1179 s instead of 2659 s.

![exp199's films](images/exp199-films.png)

*Left: the battery as the robot got up for the last walk against the distance to the plate it got up for, with the price
and the trigger's band. Right: the battery the walk took (to the charge, or all of it where the robot died on the way).
Green: charged at the plate it walked to; blue: charged where it lay; red: died on the way.*

**Queued twice.** I ran the queue script twice by mistake; the second run's tasks (Mac 1661 to 1677, pc1 350 and 351)
were removed before they started, so every run here ran once.

**Lessons.** The last walk mends the death it was made for, knowing the plates or not: none dies on a dark plate with a
lit one held (22 and 15 before), and the robots that are not slow die a quarter less not knowing the plates (38 to 28)
and half as often knowing them (18 to 9). It does not save the slow ones: their death moves from the plate to the way,
where the walk costs more than its price as the crow flies (in the films 1.26 to 1.62 times it and more, at a learnt
forward gain of 0.58 to 0.78). Item 4 (50 %) took the walks run out for new deaths; they ran out in 23 arenas, but
nearly all where c38 died anyway. Item 11 (60 %) and the films' five deaths say the same: 0.05 to spare is too little
for a walk at less than the parquet's pace. The films and the deaths runs agree to the second, as the
same bits should.

**Decision** (by the plan's). c38e05 dies fewer times than c38 and its energy is not below c38's: the last walk joins
the teacher. Knowing every plate it dies 46 times, so a better exploring can still save at most 79 − 46 = 33 of its
deaths (36 before, exp197). With what spare it joins is exp200's to decide (planned after the films, before these
deaths): it tries 0.10. Of the 79 deaths left, 51 are robust below forward gain 0.7, and knowing every plate 37 of those
still die: the slow robots are now most of what is left, and their last walks run out on the way. So the next try prices
the last walk by the robot's learnt gain, as `--walk-gain` prices the others (exp186); whether a robot at half the
parquet's pace is one to plan for is a question for the user.

## 200. More to spare for the last walk (2026-12-22, done: joins, 73 of 89)

**Question.** In exp199's films the last walk died on the way in 5 of 15: it cost 1.26 to 1.62 times its price as
the crow flies, more than its 0.05 to spare covered. Does getting up with 0.10 to spare save such walks without
losing more where the robot would have lived waiting?

**Seen before this plan** (21:11 on 22.12): exp199's 15 films, and none of exp199's deaths runs.

**Setup.** `--dark-last 0.10` (letter `e10`): exp199's arm with twice the spare, so the robot gets up some 100 s of
lying sooner, for a walk that may cost up to 1.6 to 2.6 times its price at 7 to 2.5 m. The arm
`MIFOD5KG35B50L05Z60U4Pnc38e10` (c38e10) dies in the ten flats not knowing the plates (k0) on pc2, where 22 threads
were free, `OUT=exp200 P=5 pc/teacher.sh deaths pc2 "" ARM:FLAT`, paired by arena with c38 (exp193) and c38e05
(exp199) by `spider.deaths_compare`.

**Expected** (written at 21:11):

- c38e10 dies fewer times than c38's 89: 75 %.
- It dies fewer times than c38e05: 60 %.
- It dies astray where c38 lives fewer times than c38e05 does: 55 %.
- Its energy is not below c38e05's by twice the paired error: 85 %.

**Decision** (set now). Of c38e05 and c38e10, those that pass exp149's rule against c38 (fewer deaths, the energy not
below by twice the paired error), the one with fewer deaths joins the teacher; within the paired error of each other,
the one with more energy. If neither passes, the last walk is priced by the way to the plate and the robot's learnt
gain before it is tried again.

**Actual** (the last run ended at 21:45 on 22.12; `spider.deaths_compare --flats` over the ten flats against c38
(exp193) and c38e05 (exp199), `/tmp/x113/an200.sh`, the deaths on a dark plate by `/tmp/x113/dark199.py e10`; written at
21:48): 4 of the 4 items as expected. With 0.10 to spare the teacher dies 73 times (robust 58, nominal 15): against
c38's 89, −16 ± 4.9 paired by arena (item 1 ✓), and against c38e05's 79, −6 ± 3.7 (robust −6 ± 3.2, nominal +0 ± 2.0;
item 2 ✓). Where c38 lives it dies 4 times, never astray (twice asleep, twice out of reach), where c38e05 died astray
once (item 3 ✓). Its energy is 0.035 ± 0.025 above c38e05's an arena over both worlds (item 4 ✓) and 0.067 ± 0.026 above
c38's. None of its deaths is on a dark plate with a lit one held. The gain is in the slow robots: robust below forward
gain 0.7 it dies 45 times, against 51 for c38 and c38e05; not slow it dies 28 times as c38e05 does (+0 ± 2.4), but 11 of
them asleep against 5 and 14 astray against 21.

Of the 23 arenas where c38 died asleep and c38e05 astray, c38e10 lives in 5, dies astray in 11, out of reach in 1 and
asleep in 6, each of the 6 on a dark plate with none held lit. It also lives in 4 arenas where c38 and c38e05 both died
astray, and dies in 4 where c38e05 lives (twice asleep, twice out of reach).

![The deaths in the ten flats of c38, the teacher with the last walk (c38e05) and with 0.10 to spare (c38e10), robust
and nominal by class, and their energy paired by arena with c38's](images/exp200-ten.png)

**Lessons.** More to spare is what the slow robots needed: it lives in 10 arenas where c38e05 dies, at the price of 4
where c38e05 lives, and the robots that are not slow die as often, more of them asleep. The trigger walks for the plate
expected to relight soonest without asking whether the battery left on arrival lasts until then
(`spider/fast_reflex.py`); with more left on arrival the robot may reach that plate and die on it waiting, which the 6
asleep deaths above may be. Films of those 6 (Mac, `runs/film200`, 3000 s each; written at 21:50 and pushed before they
were queued): in at least 4 of them it got up for a last walk, reached the plate it walked for and died lying on it,
still dark: 70 %.

**Decision** (by the plan's). Both pass exp149's rule against c38, and c38e10 dies 6 ± 3.7 times fewer than c38e05,
beyond the paired error though within twice it, with more energy too: the last walk joins with 0.10 to spare, and
U4Pnc38e10 is the teacher. Next: the films; if they show the robot dying on the plate it walked for, a trigger that
walks only for a plate relighting before the battery left on arrival ends, against c38e10; else the walk priced at the
learnt gain. And c38e10 knowing every plate, for what exploring can still save.

**Films** (Mac 1661–1666, `runs/film200`, 3000 s each; `/tmp/x113/film200.py`; written at 22:07): the item as expected,
6 of 6. In each film the robot's last lying down ends a last walk, 0.02–0.09 m from the plate it walked for, and it dies
there without charging, within a second of its death row; in 3 of them (home, flats 2 and 3) earlier last walks had
charged it. The trigger priced each final walk to leave about 196 s of lying (the top of the 0.10 band), but the walk
cost 1.17–2.47 times its price: the robot walked 1.2–2.1 times the crow's metres, its learnt forward gain 0.58–0.85. It
arrived with 2–93 s left. The relight its memory expected there came later than that in all 6: in 3 within the 196 s
priced (60–104 s), so a true price would have had it get up in time, if its memory was right; in the other 3 beyond them
too (355–509 s), so only asking for the relight within the battery left on arrival would have kept it from that walk.

![c38e10's final last walk in the 6 films: the lying seconds left on arrival as priced and as walked, and the relight
its memory expected there](images/exp200-films.png)

**Decision** (the films'). Both mends: the next try prices the last walk by the way the robot will walk, at its learnt
gain, instead of the crow's metres at the full gain, and walks only for a plate relighting before the battery so priced
runs out. Where no plate does, what to do instead (lie on, or explore for a plate not yet known) is that plan's
question.

## 201. Getting up sooner for the last walk (2026-12-22, done: 0.20 joins, 66 deaths to 73)

**Question.** The films under exp200 asked for a true price for the last walk and a check that the plate walked for
relights before the battery so priced runs out. But lying, the robot's battery (in seconds of lying) and the time
until a plate's expected relight both fall by a second a second, so whether a plate relights before the battery left
on arrival ends does not change while it waits. Getting up sooner only spares it the walk's overrun, and gives up the
chance that its own plate relights sooner than its memory expects. Then a larger spare does what a true price would:
with 0.20 to spare (about 396 s of lying at the start of the walk), the 3 films whose plate was to relight 60–104 s
after arrival would have arrived with some 206–266 s left by each walk's own cost; the other 3 (355–509 s) die
whatever the spare, and the check alone would only change where (lying on its own plate). Does getting up sooner
lower the deaths, and how soon is best?

**Seen before this plan** (22:22 on 22.12): exp200's deaths and films; none of this plan's runs has ended.

**Setup.** `--dark-last 0.20`, `0.40` and `0.99` (letters `e20`, `e40` and `e99`; 0.99 gets up as soon as its own
plate's relight is beyond the battery, a battery never holding more) on U4Pnc38: c38e20, c38e40 and c38e99, the ten
flats not knowing the plates (k0). Mac 1667–1686 (c38e20, c38e40) and pc1 350–359 (c38e99), both idle,
`OUT=exp201 P=5 pc/teacher.sh deaths HOST "" ARM:all`, paired by arena with c38e10 (exp200) by
`spider.deaths_compare` (`FETCH=1 PNG=1 bash /tmp/x113/an201.sh`).

**Expected** (written at 22:22):

- c38e20 dies fewer times than c38e10's 73: 65 %.
- The arm dying least dies at least 5 times fewer than c38e10: 45 %.
- c38e99 dies at most 3 times more than c38e20: 60 %.
- Not slow (robust at forward gain 0.7 and above, and nominal), no arm dies more than 3 times above c38e10's 28: 65 %.
- No arm's energy is below c38e10's by twice the paired error: 80 %.

**Decision** (set now). Of the three, those passing exp149's rule against c38e10 (fewer deaths, the energy not below by
twice the paired error), the one dying least joins the teacher; within the paired error of each other, the one with
more energy, then the smaller spare. If none passes, the overrun is not what kills: films of c38e20's deaths after a
last walk. Either way, the hopeless case next (exp202): where no known plate relights before the battery runs out, it
explores for a plate not yet known instead of lying on.

Added at 22:24, before any of the runs ended: exp152's V0 explored rather than wait when no wait looked lasting, and
traded deaths asleep for deaths on a walk; the memory holds a plate dark for the world's longest dark time, so lying
on often pays. So exp202 first counts, in c38e10's deaths lying where no known plate was to relight in time, how often
one truly relit in time, and only then chooses between exploring and a less pessimistic relight for the last walk.

**Actual** (the last run ended at 22:57 on 22.12; `FETCH=1 PNG=1 bash /tmp/x113/an201.sh`, the deaths asleep where
c38e10 lives by `/tmp/x113/asleep201.py`; written at 23:03): 2 of the 5 items as expected. At 22:37 the runs not yet
started (Mac 1678–1686, pc1 357–359) were moved to pc2 (3634–3645), the same commands byte for byte, to finish
sooner. c38e20 dies 66 times (robust 51, nominal 15) against c38e10's 73, 7 ± 3.3 fewer paired by arena: it dies in
no arena where c38e10 lives robust, and lives in 7 where c38e10 dies (items 1 and 2 ✓). Its energy is 0.056 ± 0.028
above c38e10's an arena over both worlds. c38e40 dies 94 times (+21 ± 5.9) and c38e99 89 (+16 ± 5.8), 23 more than
c38e20 (item 3 ✗); not slow they die 43 and 36 times against c38e10's 28 (item 4 ✗), and their energy is below by
0.158 ± 0.051 and 0.117 ± 0.051 (item 5 ✗). The rise is asleep: robust 10 for c38e10, 13 for c38e20, 37 and 32 for
c38e40 and c38e99. In each of the 23 and 19 arenas where they die asleep and c38e10 lives, the robot woke on a dark
plate with 0.24 to 0.53 of a battery, walked 3.1 to 9.3 m and died lying on a dark plate: the last walk, got up with
that much to spare, left a plate for another that did not relight in time.

![The deaths in the ten flats of c38e10 and of the last walk getting up with 0.20, 0.40 and 0.99 to spare, robust and
nominal by class, and their energy paired by arena with c38e10's](images/exp201-ten.png)

**Lessons.** A little more spare pays for the walk's overrun: c38e20's gain is robust below forward gain 0.7 (45
deaths to 40, astray 35 to 25). More gives up the plate the robot lies on, whose relight the memory expects late (the
world's longest dark time) but which often comes sooner: exp202's count over c38e10's deaths asleep says the same, the
plate lain on would have relit in time in 12 of 17. So the last walk wants a truer relight more than a larger spare.

**Decision** (by the plan's). c38e20 passes exp149's rule against c38e10, the only arm to: the last walk gets up with
0.20 to spare, and U4Pnc38e20 is the teacher. exp203 tries its mends on c38e20.

## 202. What could have saved the robots that die asleep (2026-12-22, done: a known plate, in 16 of 17)

**Question.** exp201's note: before exploring rather than lying on, count what could have saved the robots that die
asleep. c38e10 (exp200, ten flats, k0) dies asleep 17 times, 13 of them with no frontier left over the floor its map
holds free, only over cells it does not (cut off, issue 58). At a lie-down with L seconds of lying left (lying keeps
the battery × 2000 + t constant), a plate d m off as the crow flies, walked at f times the price (WALK, 50 s of lying a
metre, and PACE, 8 s a metre; f for the true way's and the gain's toll), could have saved the robot only if it was
truly lit at some moment from the earliest arrival, t0 + 8fd, to the last moment the battery left after the walk
lasts lying there, t0 + L − 42fd, whenever it got up. No policy knows when a plate truly relights, so the count bounds
what a last walk (to a plate the memory knows) or a search (for one it does not) could save. Which could save more?

**Seen before this plan** (22:32 on 22.12): exp200's six films (`runs/film200`, the deaths after a last walk) and this
count over them (`/tmp/x113/hope202.py`). At the first lie-down since the last charge (each as a charge stopped,
with 0.32 to 1.0 of a battery), a known plate could have saved 1 (flat 9's robust 2000147: plate 3, held dark,
relit in time), only a plate not known 5, none 0, the same at f 1 and 2. In 4 of the 6 the battery was short of the
memory's wait (1200 s). Of the other 11 (`runs/film202`, pc2 3623–3633, `/tmp/x113/q202f.sh`), only their rows in
deaths.tsv (9 of them cut off).

**Expected** (written at 22:32), of the 11 films not seen, at the first lie-down since the last charge, at f 1:

- A known plate could have saved at most 3: 70 %.
- Only a plate not known could have saved at least 5: 60 %.
- None could have saved at most 3: 65 %.
- At least 7 lay down with the battery short of the relight the memory expected (hopeless): 65 %.

**Decision** (set now). Over all 17: if only a plate not known could have saved at least 9, most of them cut off, the
next mend is a search when hopeless. When the battery lasts no wait the memory holds and no floor frontier is left,
the walls the camera has not faced become the frontier (W's viewpoints, issue 53), giving up the gamble on its own
plate. If a known plate could have saved at least 6, the last walk takes the world's shortest dark time (600 s) for
the plates it may walk to, instead of the memory's. Else the deaths asleep are left to the tags' reading (the Tags
session).

**Actual** (the 11 films, pc2 3623–3633, ended at 22:28 on 22.12; counted by `/tmp/x113/hope202b.py`, drawn by
`/tmp/x113/stops202.py`; written at 23:08): 1 of the 4 items as expected. hope202.py, whose numbers are seen before
this plan, had two bugs: it left out the plate the robot lies on, and it read the relights only until the film's end.
hope202b.py takes each plate's true dark time, half its period, from the world's seed (`rng([seed, 59])`, periods
1200 to 2400 s); it hits the 44 relights the films show within 0.9 s. Of the 11 films not seen, at f 1, a known plate
could have saved 10 (item 1 ✗): the plate the robot lay on 9, another known plate 1. Only a plate not known could
have saved 1 (item 2 ✗), none 0 (item 3 ✓); 3 lay down hopeless (item 4 ✗), and 9 were cut off. The 6 seen, counted
again: its own plate 3, another known plate 3, only a plate not known 0. Over all 17: its own plate 12, another known
plate 4, only a plate not known 1, none 0 (7 hopeless, 13 cut off); at f 2, its own 12, another known 1, only a plate
not known 4.

![c38e10's 17 deaths asleep in exp200, from the first lie-down after the last charge: the lying left then, the death,
the true relight of the plate lain on, and what could have saved each](images/exp202-lying.png)

The films show how the robots came to lie there. 11 of the 17 got up at once as their plate ran dry under them, with
0.59 to 0.99 of a battery, to explore: 7 knew 3 plates and explored under U4 at any battery, down to 0.16 to 0.48; 4
knew 4 or more and explored while fed, down to the 0.50 line. Each then walked to a plate held dark, with less battery
than its wait, while lying on would have outlasted its own plate's relight: that came 709 to 1139 s after the charge
stopped, and the battery left then lasted 1192 to 1996 s of lying. The other 6 lay on, with 0.25 to 0.45 of a
battery; 5 of them took a last walk and died. 13 of the 17 took a last walk.

![What each of the 17 did from its last charge stopping to its death, with the battery at each change: lying,
exploring, walking to a plate held dark or lit, and the last walk](images/exp202-stops.png)

**Lessons.** The deaths asleep do not want a search: a plate not known could have saved only 1 of the 17. They start
with exploring away from a plate about to relight (11 of 17), and end with a last walk that gives up the plate lain
on (13 of 17), when lying on would have saved 12. The memory holds a plate found dark for at least the world's
longest dark time (1200 s), twice the shortest, so the robot leaves a plate as if it were gone for good.

**Decision** (by the plan's). A known plate could have saved 16 of the 17, at least 6: the last walk takes the world's
shortest dark time, 600 s, for the plates it may walk to and for the one it lies on (exp203's A). The films add a
second mend: a robot holding no plate lit explores only while its battery lasts the walk to the nearest plate held
dark and that plate's wait, at any count of plates known (exp203's B). Both are tried on c38e20, which joined in
exp201.

## 203. A truer relight for the last walk, and exploring only while the wait lasts (2026-12-22, done: none joins)

**Question.** exp202: of c38e10's 17 deaths asleep, a known plate could have saved 16, the plate lain on 12, and a
plate not known only 1. Two habits gave those plates up. The last walk took the memory's relight, at least the world's
longest dark time (1200 s) after the memory found a plate dark, so the robot got up from a plate that would relight
sooner for another that did not (13 of the 17 took a last walk). And as its plate ran dry under it, the robot got up
at once to explore, at any battery while it knew fewer than four plates (U4) and while fed beyond, then lay down on
another plate held dark with less battery than its wait (11 of 17). exp201 put c38e20 in c38e10's place, so both
mends are tried on it. Which of them, or both, makes c38e20 die less?

The arms, each c38e20 (`MIFOD5KG35B50L05Z60U4Pnc38e20`) and its letters (commit 66f6405):

- t600 (`--dark-last-relight 600`): the last walk expects a plate the memory found dark to relight 600 s after it was
  found dark, the world's shortest dark time, instead of at the memory's wait: both for the plate lain on (whether to
  get up at all) and for the plates it may walk to (which relights soonest). Lying on past those 600 s, it no longer
  gets up for a last walk.
- t900: the same at 900 s, the middle of the world's dark times (600 to 1200 s): a dose.
- h05 (`--dark-reserve-any 0.05`): holding no plate lit, the robot turns back to wait when its battery falls below the
  walk to the nearest plate held dark, plus that plate's wait as the memory holds it (less the walk's own time), plus
  0.05, at any count of plates known (`--dark-reserve` did so only from four plates on). From a plate just run dry,
  with 0.93 of a battery, it explores about 54 s, then lies back down on it.
- h20: the same with 0.20.
- t600h05: both mends.

Each in the ten flats at k0, both worlds, paired by arena with exp201's c38e20: 66 deaths, robust 51 (asleep 13, out
of reach 5, stuck 1, astray 32) and nominal 15 (asleep 9, stuck 1, astray 5); not slow 26.

**Expected** (written at 23:12, before any run ended):

- t600 dies fewer than 66 times: 70 %.
- t600 dies asleep at most 15 times, robust and nominal, against c38e20's 22: 50 %.
- t900 dies no fewer times than t600: 55 %.
- h05 dies fewer than 66 times: 55 %.
- h05's energy is not below c38e20's by more than twice the error (it explores less, so it may know fewer plates and
  eat less): 50 %.
- h20's energy is below h05's: 65 %.
- t600h05 dies the fewest of the five arms: 40 %.
- Not slow, no arm dies more than 3 times above c38e20's 26: 45 %.

**Decision** (set now), exp149's rule: of the arms dying fewer than c38e20 with energy not below by more than twice
the error, the one dying fewest joins the teacher; within the error of each other, the one with more energy. If none
passes, films of the deaths of the arm dying fewest, where c38e20 lives, show what its mend costs before another try.
Whichever joins, exp204's pupil stays c38e20's; the mend goes to the next pupil.

**Queued** (23:10 on 22.12, commit 66f6405, `OUT=exp203 P=3 pc/teacher.sh deaths HOST "" ARM:FLAT...`): pc2 tasks
3646 to 3685 (t600, t900, h05 and t600h05, ten flats each, home and 1 to 9 in that order), the Mac's 1678 to 1682
(h20 in home, 5, 7, 8 and 9) and pc1's 357 to 361 (h20 in 1, 2, 3, 4 and 6); pueue gave again the ids of exp201's
runs removed at 22:37. The runs go to `runs/exp203`. Analysis: `FETCH=1 PNG=1 bash /tmp/x113/an203.sh`
(deaths_compare against exp201's c38e20; the figure exp203-ten.png).

**Addition** (23:40 on 22.12, before any result of h05 or t600h05 was looked at). Seen by then: h20 in the Mac's five
flats (350 deaths against c38e20's 33 there, 315 of them knowing a single plate) and t600 and t900 in home, 1 and 2
(6 ± 2.4 and 7 ± 2.6 deaths more than c38e20, paired by arena). h20's trap: the h line counts a plate's wait as the
memory holds it, at least 1200 s after a miss (0.6 of a battery of lying), so with 0.20 more the robot turns back
almost at once from the plate it ran dry, and knowing one plate it never finds a second, though one plate refills
1.04 batteries an hour while lying on it uses 1.80. h05's line is 0.15 lower, still above 0.65 after a miss, so the
same trap, if milder:

- h05 dies more than 150 times in the ten flats: 85 %.
- h05 dies fewer times than h20: 80 %.
- t600h05 dies more than 150 times (t600 changes the last walk, not the h line): 80 %.

**Actual** (the last run, pc2's 3681, ended at 23:53 on 22.12; `FETCH=1 PNG=1 bash /tmp/x113/an203.sh`, the plates
known as each robot died by `/tmp/x113/fig203.py`, the deaths where c38e20 lives by `/tmp/x113/pairs203.py`; written
at 00:08 on 23.12): 1 of the 8 items as expected, and the Addition's 3 of 3. No arm joins: each dies more than c38e20,
paired by arena, and has less energy.

| arm | deaths | robust | nominal | paired with c38e20 | not slow | energy, both worlds, paired |
|---|---|---|---|---|---|---|
| c38e20 (exp201) | 66 | 51 | 15 | | 26 | 10.617 |
| t600 | 88 | 65 | 23 | +22 ± 5.1 | 37 | −0.115 ± 0.034 |
| t900 | 83 | 62 | 21 | +17 ± 4.6 | 35 | −0.084 ± 0.028 |
| h05 | 407 | 214 | 193 | +341 ± 19.0 | 342 | −3.671 ± 0.195 |
| h20 | 679 | 347 | 332 | +613 ± 25.1 | 610 | −6.242 ± 0.218 |
| t600h05 | 405 | 212 | 193 | +339 ± 19.0 | 340 | −3.704 ± 0.196 |

t600 dies 88 times (item 1 ✗), 38 of them asleep (item 2 ✗), and t900 83, 5 ± 2.6 fewer paired by arena (item 3 ✗).
h05 dies 407 times (item 4 ✗) with 3.671 ± 0.195 less energy an arena (item 5 ✗), and h20 has less still (item 6 ✓).
t600h05 dies 405 times, not the fewest (item 7 ✗). Not slow, t600 and t900 die 37 and 35 times (item 8 ✗). The
Addition: h05 dies more than 150 times ✓, fewer than h20 ✓, and t600h05 more than 150 times ✓.

![The deaths in the ten flats of c38e20 and the five arms, robust and nominal by class, and their energy paired by
arena with c38e20's](images/exp203-ten.png)

The plates each robot knew as it died tell the two mends' costs apart. t600's and t900's extra deaths all knew four
plates (44 and 40 against c38e20's 22; at every other count as many as c38e20's), in the six flats of four plates the
whole flat. h05, h20 and t600h05 died knowing a single plate 319, 612 and 319 times: the trap the Addition read.

![How many plates each robot knew as it died, by class, in the ten flats, for c38e20 and the five
arms](images/exp203-known.png)

The trap of t600 and t900 is in the last walk's test (`spider/fast_reflex.py`): lying on a plate held dark, the robot
gets up only while the memory expects that plate to relight after its battery runs out lying. With t600 or t900 the
expected relight is fixed, 600 or 900 s after the memory found the plate dark; once that moment passes and the plate
is still dark, it counts as relighting at once, and the robot never gets up, though the plate may relight up to 1200 s
after it went dark. Of t900's 19 deaths where c38e20 lives (robust 12, nominal 7), 18 knew four plates. 11 died
asleep, 858 to 1058 s after they last woke with 0.39 to 1.0 of a battery, all but one on a dark plate, with a lit plate
held elsewhere. 8, all robust, died astray 38 to 68 s after getting up with 0.11 to 0.21 of a battery for a last walk
to a lit plate; why c38e20 lives there, the films will show.

**Lessons.** A fixed relight, the world's shortest or its middle, is wrong for most plates, and the last walk's test
cannot tell when it has failed: a relight expected in the past keeps the robot lying on. The memory's wait, the
longest, at least lets it get up. A clock must hold each plate's own dark time. That time is fixed for the episode, so
one relight seen bounds it from above, and such a bound never fails; exp206's oracle measures what it could save at
most. The h line counts the memory's hold, at least 1200 s after a miss, more than half a battery of lying, so the
robot turns back from the plate it ran dry before it finds a second, and dies knowing one: exploring only while the
wait lasts needs the true wait too.

**Decision** (by the plan's). No arm passes exp149's rule. The films of the deaths of the arm dying fewest, t900,
where c38e20 lives (19) are queued: pc1 388–406 at 00:05 on 23.12, `runs/film203` (`/tmp/x113/film203-list.txt`:
flat, seed, world, length). The next mend waits on exp206: if knowing each plate's relight saves at least 10 deaths,
a clock per plate (exp206's Decision); the h line would then count the clock's wait, not the memory's hold.

**Addition: the films** (written at 00:31 on 23.12; `/tmp/x113/film203.py`). The films of t900's 19 deaths where c38e20
lives and c38e20's films of the same arenas were moved from pc1 (388 to 425) to pc2 at 00:11 on 23.12, before any had
started, with the same commands byte for byte (pc2's 3722 to 3759, `runs/film203`). In all 19 the two robots live
alike until one decision: both lie on the plate they ran dry last (0.00 to 0.10 m off it, dark for 203 to 599 s), with
0.24 to 0.40 of a battery. There c38e20 gets up for its last walk, its memory expecting the plate to relight after its
battery runs out lying, and in all 19 it eats at the plate it made for, 28 to 411 s later. t900 lies on: it expects the
relight 900 s after the plate went dark, while its battery lasts.

8 (5 nominal, 3 robust) died lying. Their plates stayed dark 972 to 1183 s, 72 to 283 s longer than t900 expected, and
they died 14 to 124 s before the relight, as the battery ran out (lying, a battery lasts 2000 s; at the parting it
would have lasted till the relight in none of them). The trap the Actual read decided none of them: as the expected
relight passed they had 0.08 of a battery at most, 26 s awake, and c38e20's walks from there took 62 s or more. 6, all
robust, got up 42 to 291 s before the relight t900 expected, with 0.11 to 0.21 of a battery, as the memory's wait at
another plate lapsed (the memory then holds that plate lit); they made for it, 2.5 to 5.2 m off, and died on the way 36
to 66 s later, 0.25 to 2.13 m short. Each of those plates had relit 84 to 483 s before its wait lapsed, 3 of them
before the parting, and lying on, 5 of the 6 would have outlasted their own plate's relight by 110 to 168 s (the
sixth's had not relit when its film ended). 1, robust, got up the same way 63 s after c38e20 set out, with 0.26, ate
403 s later and died 1355 s after getting up. 4 (2 nominal, 2 robust) ate where they lay, their plate relit 671 to 723
s after it went dark, and died 1624 to 2794 s after the parting, of later decisions.

![t900's 19 deaths where c38e20 lives, from the decision where the two part: t900 to its death (a dot where it eats, a
triangle where it gets up), c38e20 to its next meal, and the relight of the plate lain on, as t900 expected it and
as it came](images/exp203-films.png)

**Lessons.** The fixed relight is wrong both ways, plate by plate: 72 to 283 s too early for the 8 that lay on till
they died, 177 to 229 s too late for the 4 that ate where they lay. The 8 died of the guess at the parting, not of the
trap: once the battery would not last till the plate relit, only getting up then, with a quarter to two fifths of a
battery, carried a robot to another plate. The 6 walks died of the memory's own guess for the plate they made for: it
held that plate dark long after it relit, so they learnt of it with too little battery for a slow robot's walk.
Knowing the true relights answers both: the 8 would get up at the parting, their plate relighting after the battery
runs out, and the 6 would hold the plate they made for lit as it relit, 3 of them by the parting.

**Decision.** Nothing new: exp206, planned before these films, measures what knowing each plate's relight saves at
most. A clock must then hold the relight of every plate known, the one walked to as well as the one lain on.

## 204. The pupil of the teacher with the last walk (2026-12-22, planned)

**Question.** exp195: U4Pnc38's pupil copies its teacher (59 deaths a seed in the pupils' eight flats against 63),
and its Decision made the newest teacher's the next pupils: c38e20 since exp201, the last walk getting up with 0.20
to spare. exp191 made Ut the pupils' recipe. In the eight flats (1, 3, 4, 5, 2, 6, 7 and 9) c38e20 dies 51 times,
12 ± 4.0 fewer than c38 paired by arena. Does its pupil keep that gain, dying less than c38's pupil?

**Expected** (written at 23:12):

- Averaged over its three seeds, the pupil dies fewer than c38's pupil's 59 times: 55 %.
- Averaged, it dies at most 56 times (c38e20's 51 and a tenth): 45 %.
- No seed's energy is below c38e20's by more than twice the error: 45 %.
- The seeds' deaths span at most 15: 40 %.

**Decision** (set now). If, averaged over the seeds, the pupil dies fewer than c38's pupil and no seed's energy is
below its teacher's by more than twice the error, the pupil keeps the last walk: the next pupil mend is exp191's (an
input telling whether the robot was charging at the last decision), on the teacher of the day. Else films of arenas
where the pupil dies and c38e20 lives show whether it misses the last walk, before the next pupil.

**Queued** (23:11 on 22.12, commit 66f6405): `EXP=exp204 S=SEED P=4 FUSED=1 FLATS="1 3 4 5 2 6 7 9" pc/pupil.sh pc2
"" MIFOD5KG35B50L05Z60U4Pnc38e20` for seeds 1 to 3, the first pupils trained with FUSED (their bits are not the
loop's): pc2 tasks 3686 to 3721, twelve a seed (distil, graft, the two fits and the deaths in the eight flats), to
`runs/exp204-*`, `runs/fit204-*` and `runs/exp204d`. Analysis: `FETCH=1 PNG=1 bash /tmp/x113/an204.sh` (each seed
against c38e20 and exp195's c38 pupil of its number, then the seeds as one).

## 205. How much finding the plates is still worth to the teacher with 0.20 to spare (2026-12-22, done: 26 of 66)

**Question.** Knowing from the start where every plate is, c38e05 died 46 times (exp199), so a better exploring could
save at most about 20 of c38e20's 66 deaths. But more to spare for the last walk (exp200, exp201) mends deaths that
finding the plates does not touch: knowing every plate, the slow robots' last walks ran out on the way (exp199's
films), and getting up with more to spare may save some of them too. How many of c38e20's 66 deaths could a better
exploring still save?

**Seen before this plan** (23:19 on 22.12): exp201's Actual and runs, exp199's runs knowing every plate; of exp203,
h20's runs in home, 5, 7, 8 and 9 (not knowing the plates).

**Setup.** c38e20 knowing every plate (`--know-chargers 1`), `KNOW=1 OUT=exp205 P=1 pc/teacher.sh deaths HOST ""
MIFOD5KG35B50L05Z60U4Pnc38e20:F`, home, 5, 6, 7, 8 and 9 on the Mac and 1 to 4 on pc1, 6 hours, both worlds, to
`runs/exp205` (the names end in -k1). Compared by arena by `spider.deaths_compare --flats` with c38e05 knowing every
plate (exp199) and with c38e20 not knowing them (exp201), the not-slow line as printed.

**Expected** (c38e05 knowing every plate: 46 deaths, robust 40 and nominal 6, 9 not slow; c38e20: 66, 51 and 15, 26 not
slow), written at 23:19:

- c38e20 knowing every plate dies fewer than 46 times: 70 %. At most 40 times: 45 %.
- Paired by arena with c38e05 knowing every plate, its deaths are below by more than twice their error: 35 %.
- Not slow it dies 9 times or fewer: 60 %.
- Its energy, paired by arena with c38e05 knowing every plate over both worlds, is not below by more than twice the
  error: 85 %.
- Paired by arena with c38e20, its deaths are below by more than twice their error: 95 %.

**Decision** (set now). 66 less its deaths is the most a better exploring can still save the teacher (Goals and plan,
the report). If that is 25 or more, the next teacher mend after exp203 is an exploring one, and films of arenas where
c38e20 dies and knowing every plate it lives show what its exploring misses; else the next mend goes to the deaths
knowing every plate (the slow robots' walks, the waits at dark plates), with films of those first.

**Queued** (23:20 on 22.12, commit 66f6405): the Mac's tasks 1683 to 1688 (home, 5, 6, 7, 8 and 9) and pc1's 362 to
365 (1 to 4). Analysis: `FETCH=1 PNG=1 bash /tmp/x113/an205.sh` (the figure exp205-k1.png).

**Actual** (the last run ended at 23:45 on 22.12; `spider.deaths_compare --flats` over the ten flats,
`/tmp/x113/kinds205.py` and `/tmp/x113/passed205.py` for why c38e20 died where knowing every plate it lives; written
at 23:49): 6 of the 6 items as expected. Knowing every plate, c38e20 dies 40 times in the ten flats against c38e05's
46 (items 1 and 2 ✓): robust 39 (9 asleep, 24 astray, 5 stuck, 1 out of reach) against 40 (36 astray, 4 stuck),
nominal 1 (out of reach) against 6 (astray). Paired by arena with c38e05 knowing every plate, its deaths are 6 ± 2.8
below (item 3 ✓, by 0.4), not slow 5 against 9 (item 4 ✓; −4 ± 2.4), and its energy +0.007 ± 0.017 an arena (item 5
✓). Paired with c38e20 not knowing the plates, it dies 26 ± 7.5 times fewer (item 6 ✓): it lives in 41 arena-worlds
where c38e20 dies (27 robust, 14 nominal) and dies in 15 where c38e20 lives (all robust, 11 of them slow); not slow,
5 deaths against 26 (−21 ± 5.4); energy +0.524 ± 0.087 an arena. 35 of its 40 deaths are robust and slow (forward gain
below 0.7).

![c38e20 knowing every plate (c38e20k1) against c38e05 knowing every plate (c38e05k1) in the ten flats: deaths robust
and nominal by class, and the energy paired by arena](images/exp205-k1.png)

By the Decision, the 41 arena-worlds where c38e20 dies and knowing every plate it lives were profiled from its
deaths.tsv and plates.tsv as in exp188 (figure; films below). In 25 a plate's floor was held and its tag never read
(the tag passed by, issue 53: 7 robust and not slow, 10 nominal, 8 slow); in 9 it knew every plate (the relights'
lottery, exp206's question); 3 were cut off and 4 still had a frontier, exploring. In 15 of the 25 the map was done:
the floor all seen, no frontier left, two or three of the flat's four plates known (flats home, 1, 2, 8 and 9), so U4
(explore until four are known) had nowhere left to go; 11 of the 15 died asleep. Of the 27 tags passed by in the 25,
14 were a turn away (exp189's placed: turned to the tag where it stood, the camera would have had it within the reach
and the slant, for 7 to 37 s) and 13 never were.

![The 41 arena-worlds where c38e20 dies and knowing every plate it lives, by why c38e20 died (it knew every plate, a
tag passed by, cut off, exploring) and by class: robust not slow, nominal, robust slow](images/exp205-kinds.png)

**Lessons.** What a better exploring can still save the teacher is 26 of its 66 deaths, and at gain 0.7 or more and
nominal 21 of its 26: there, not finding the plates is nearly all that still kills it. Slow, knowing every plate saves
little (40 deaths to 35): the slow robots die of their pace. The tags passed by are the main kind again, 25 of the 41,
as they were for U4Pn before the pan (exp188: 36 of 55). 15 robots died after seeing the whole floor, knowing two or
three plates of four: U4's count was not reached, but the frontier is the floor's, and the floor had been seen from
where the tags could not be read.

**Decision** (by the plan's). 26 is 25 or more, so the next teacher mend after exp203 is an exploring one. Films of the
15 arena-worlds where the map was done with a tag never read (queued at 23:48: the Mac's tasks 1707 to 1721, nominal and
robust as they died, to `runs/film205`, with the robot's memory 20 s after the unread plate's floor was first held and
60 s before it died) show where it stood and what its map held of the tag's wall. The mend they point to acts only
where nothing else is left to do: with the floor's frontier spent and fewer than four plates known, the robot walks to
the walls its camera has not faced. Unlike exp190's glance, it costs nothing to the robots still exploring or charging;
like it, it rests on the faced marks (issue 60), so on the reading's envelope that the Tags session measures. It goes
to the report as the question for the pause.

**Addition: the films** (written at 00:33 on 23.12; `/tmp/x113/film205.py`). The first queue gave each arena as its
number, which pc/teacher.sh took for the world's seed, so every film would have failed; they were requeued with the
seeds (pc/teacher.sh takes either since 6e24479) and moved from the Mac (1707 to 1721) to pc1 (373 to 387) at 00:03 on
23.12, before any had started, with the same commands byte for byte. In the 15 films the floor's frontier ran out at a
median 607 s with a median 0.31 of a battery (0.06 the least), and the robot lived a median 194 s more. For each of the
17 plates whose floor the map held and whose tag it never read, the script sorts the robot's decisions awake with the
plate lit by what reading the tag needed, as in exp194's films: in the camera's field, within 2 m, clear and within
the slant, 4 plates (for 1 or 2 decisions each); beside the field within the pan's reach, 1; only a turn of the body
away, 5; within 2 m and clear but too slantwise, 2; a post between, 5; never near, none. By the best plate each passed
by, the 15 deaths are 4 in the field, 1 the pan's, 4 a turn away, 2 too slantwise and 4 behind a post.

Replayed over the films, W's look (which c38e20 does not run) had marked 12 of the 17 tags' walls faced before the
floor's frontier ran out; 3 walls were held and still unfaced as the robot died, and 2 were not held at all. A walk to
the walls not faced, once the floor's frontier is spent, would reach at most 5 of the 17 plates, in 5 of the 15 deaths.

![exp205's films: the 17 plates c38e20 passed by unread with its floor all seen, by what reading them needed; its 15
deaths by the best of them; and each unread tag's wall as W's look marks it](images/exp205-films.png)

**Lessons.** The floor all seen, what these robots lacked was a reading of the walls, not more floor: 12 of the 17
walls had been faced by W's measure with their tags still unread, 5 behind a post, 3 a turn away, 3 in the field for a
decision or two and 1 too slantwise. On the loose marks (issue 60) the mend the plan named reaches at most 5 plates. It
needs the marks to mean "a tag here would have been read", the reading's envelope, which only the Tags session
measures.

**Decision.** The exploring mend waits on the Tags session: with the envelope measured, the faced marks become the
walls read (issue 60), and the robot, its floor's frontier spent with fewer than four plates known, walks to the walls
not read. To the report.

## 206. How much knowing when each plate relights is worth to the teacher (2026-12-22, planned)

**Question.** exp202: of c38e10's 17 deaths asleep, the plate lain on would have relit in time in 12, but the memory's
wait (889 s from a plate run dry, 1200 s after a miss, where the world's dark times are 600 to 1200 s) said it would
not. exp203 guesses better with one number for every plate (t600, t900) and, in home, 1 and 2, loses. But each plate
refills at its own constant rate, drawn once per arena, so its dark time is its own and fixed, and a robot could learn
it from what it sees. How many of c38e20's 66 deaths could knowing when each plate relights save, alone and with every
plate known?

**Setup.** An oracle, `--know-relight` (letter o): the memory holds each plate it knows that is truly dark till its
true relight, the world's, so it sees a plate lit again at once, and the last walk weighs the true relights; of the
plates lit it keeps its own hold (as after eating). The arms, c38e20o (`MIFOD5KG35B50L05Z60U4Pnc38e20o`) in the ten
flats, 6 hours, both worlds:

- o, not knowing the plates (k0), against exp201's c38e20: 66 deaths, robust 51 and nominal 15, asleep 22, astray
  37, not slow 26.
- ko, knowing every plate (k1), against exp205's c38e20 knowing every plate.

Paired by arena by `spider.deaths_compare --flats`, the not-slow line as printed.

**Seen before this plan** (23:40 on 22.12): exp201, exp202 and its films, exp203's t600 and t900 in home, 1 and 2 and
its h20 in the Mac's five flats. Not exp205, whose Mac runs have ended, nor h05.

**Expected** (written at 23:40):

- o dies fewer than 66 times: 85 %.
- o dies at most 56 times, the clock saving at least 10: 60 %.
- Paired by arena, o's deaths are below c38e20's by more than twice their error: 55 %.
- o dies asleep at most 11 times, half c38e20's 22: 50 %.
- o's energy is not below c38e20's by more than twice the error: 90 %.
- ko dies fewer times than c38e20 knowing every plate (exp205): 75 %.
- The clock saves fewer deaths knowing every plate than not (exp205's less ko's below 66 less o's): 55 %.

**Decision** (set now). 66 less o's deaths is the most that knowing the plates' clocks can save, and ko's deaths what
neither finding the plates nor their clocks can (Goals, the report). If the clock saves 10 or more, the next teacher
mend learns each plate's dark time from what the robot sees (from finding it dark to seeing it lit again), after films
of arenas where c38e20 dies and o lives show which habit the clock changes. Else the plates' clocks are not the
problem, and films of ko's deaths show what is.

**Queued** (23:42 on 22.12, commit 6d09928): o as the Mac's tasks 1691 to 1700 (flats 5, 7, 9, 8, 3, 4, 1, 2, 6 and
home), ko as the Mac's 1701 to 1706 (5, 7, 9, 8, 6 and home) and pc1's 366 to 369 (3, 4, 1 and 2), to `runs/exp206`
(the names end in -k0 and -k1). That the new code changes nothing without the letter is checked by c38e20 again in
home and 6 (the Mac's 1689 and 1690, to `runs/check206`), byte for byte against exp201's runs. Analysis:
`FETCH=1 PNG=1 bash /tmp/x113/an206.sh` (the check first, then the figures exp206-k0.png and exp206-k1.png).

## What the literature says

Moved to [Goals and plan](Goals-and-plan), "Methods to try", with the later surveys.

## What next

As of 2026-12-22, afternoon. The plan agreed on 2026-12-10 (a changing world, the frontier, forgetting, a way over the
map, a hand-written baseline, a held-out test) ran as experiments 5–9. The way now is a hand-made teacher, its flags
tested one by one, distilled into the brain; the wider picture is on [Goals and plan](Goals-and-plan), "Where we are".

- **The lazy teacher** (exp166, exp167, exp170): the teacher explored only when it knew no lit plate (of B50L05's 140
  deaths in 6 flats, 107 knew fewer than every plate). exp167's Z60 (`--lit-explore 0.60`) explores fed while its
  battery spares the walk to a frontier: it dies 98 times; its pupil copies it (exp169). exp170's Z60U4P explores
  until four plates are known, at any battery, and waits by a dark plate once no frontier is left: it dies 87 times,
  gathers more energy and is the teacher now; in the four flats that chose nothing it ties Z60 (42 deaths against
  43), and it loses flat 7 only by the charge it leaves in the plates at the end (exp170's held-out check). Knowing
  every plate from the start, Z60 would die 29 times. Of U4P's
  deaths, 28 lie by a dark plate with no frontier left, 27 in a flat with plates it does not know: exp171's renewed
  frontier (`--frontier-renew`, `--frontier-reopen`) saved them but, followed with no plate held lit, left as many
  astray; followed only with a plate to go back to (exp175, `--frontier-renew-way`), it saves one death and costs
  one, but finds plates sooner (0.263 ± 0.064 more energy): the deaths lie where nothing is held lit, and there the
  plates must be found before the robot needs them (exp173). In 13 of U4P's 34 deaths astray it walked straight
  from a dark plate for a lit one and died short; priced dearer (exp172), the walk was given up, but
  the robot died lying on, its plate relighting too late, and more died where the walk would have saved them: not
  joined. U4Pn died so 9 times setting out at the wait's 0.3; setting out sooner when the plate lies 4 m or farther
  along the way (exp183, `--teach-wait-far`) saves none of them, their deaths only move, and firing at most waits it
  costs deaths (114 and 116 against 108) and energy: not joined. In its films the plates walked for hold about what the
  walk to them costs, the flat's store spent. In flats 3, 4 and 5, with 6 to 10 plates, 10 of U4P's deaths lie by a dark
  plate while lit ones are still to be found; exploring until every plate is known (exp174, the count told) saves them,
  but more die exploring (19 to 33 astray): not joined. A battery floor under the hungry exploring (exp176, 0.35) trades
  19 deaths astray for 52 asleep, knowing fewer plates: no floor. The plates must be found sooner.
- **The slow robots** (exp184, exp186, exp187): the robust world draws each arena's forward gain from 0.5 to 1.5 (1 is
  the real robot on the parquet), and U4Pn dies in 50 of the 100 robust arena-worlds below 0.7. Their walks cost up to
  twice the teacher's price (exp184's films); priced at their own pace (exp186, `--walk-gain`), they die as often,
  asleep instead of astray: below 0.5 with four plates known and all held dark, the robot lies down by one with a
  battery that cannot last the memory's wait, and a plate lived by alone gives back less than the wait costs. Knowing
  every plate from the start (exp187), they still die in 37 of the 100, and in 23 of the 30 at the clip 0.5, half the
  parquet speed: setting out from a dark plate at the wait's 0.3, which carries such a robot 7 m, for a lit plate
  farther off. Finding the plates is worth at most 62 of U4Pn's 108 deaths, 49 of them at gain 0.7 or more and
  nominal, so the mends of the exploring are judged there too. Whether a robot at half the parquet speed is one to
  plan for is a question for the user.
- **The tags' reading** (exp173, exp188): the camera reads a tag within 2 m and 60° off its face by assumption, never
  measured. 71 of Z60U4P's 87 deaths come with plates it did not know; reading them within 3 m and 75° off, it dies 47
  times (exp173), more slantwise alone 64, farther alone 73: more than any mend of the teacher, and the only lever found
  at gain 0.7 or more and nominal. For U4Pn it wins 28 of the 49 deaths finding the plates could win there (exp188: 76
  deaths against 108, energy +0.718 ± 0.097 an arena), 75° off alone 17 (90). So the next robot session measures the
  reading: `session.py --tags` (12 min on the robot) and `robot/tag_reach.py` ([Tags session](Robot-sessions)); the same
  detector on drawn frames reads a 16 cm tag to about 4 m head-on and 3-3.5 m at 60° if the image is sharp, half as far
  with 1.5 px of blur. If the real reading is no wider than the assumption, tags on wedges are the change to the flat to
  propose. Narrower costs more than wider wins: read within 1.5 m, the tags kill 162 more of U4Pn's (exp192), a look
  stopped there too wins back 36 (exp194), but the camera's sweep (exp193) wins back most: U4Pnc38 at 1.5 m dies 144
  times, with its look stopped at 1.5 m 120, 31 ± 10.3 more than its 89 at 2 m (exp196). So the look follows the
  reach the session measures (`--look-reach`), and bigger tags are not needed unless the reach is below 1.5 m, untried.
- **The frontier cut at doorways**
  ([issue 58](https://github.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/issues/58)): a closed block's cells
  not looked at are no frontier, so a room past a doorway can go unexplored. Walking to the frontier over any floor
  instead (exp166's R) died 2.5 times as often. `--frontier-border` (ea1d3df) takes a closed block's unlooked cells
  beside an open block for frontier. In exp168 robots with it almost never lie down away from a plate (2 against 9),
  but die more often (169 against 140; with Z60, 111 against 98): taken for frontier all along, the border's cells
  along walls change the whole run's exploring, and a robot walking along a wall sees its tags too slantwise. Not
  joined; as a fallback once no other frontier is left it could save at most 8 of Z60's 98 deaths, so it waits.
- **The newest teacher's pupil** (exp165, exp169, exp177, exp179): UT (`--skip-lying-motion`, exp159) copies B50L05 on
  3 seeds and over s1's 20 cells, within the error, dying asleep where its teacher dies astray: the teacher is what to
  mend. Z60's pupil copies Z60 too (64 deaths against 68 in flats 1, 3, 4 and 5), dying short of a lit plate more
  often; U4P's pupil copies U4P too (exp177: 88 deaths against 101 in eight flats, energy within the error), but in
  the flats held out of U4's tuning it dies more often nominal, where its films show a doorway sealed by its own map
  (issue 58, exp181); its seeds 2 and 3 die 62 and 66 times against U4P's 59 in flats 1, 3, 4 and 5 (seed 1: 42),
  and every seed loses nominal in the held-out flats: the recipe copies its teacher, no better. Its twin distilled in
  the robust world alone (exp179) loses there beyond twice the error (61 deaths against 42 in flats 1, 3, 4 and 5, 11
  of them stuck against 1), so pupils keep `--robust 0.5`. Weighing the docking (exp161) docks better but dies astray
  more; leaving the motion untaught while the robot lies too (exp162) docks better but lies down short of the plate.
- **exp159's pupil over 6 hours** (exp163): s1 nears its teacher; the cells of s2 and s3 run.
- **Walls the camera has not faced**
  ([issue 53](https://github.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/issues/53)):
  exp151's teacher lost by them over 2 hours because nothing said when to stop; patience did not save it (exp155),
  and over 6 hours it lost more (exp157): W stays off. exp178 faced them only until four plates are known
  (`--face-until 4`), at three prices: none joined; WIu4 (viewpoints only once no floor frontier is left) found more
  plates and gathered more energy, but died astray walking to viewpoints (100 deaths against 87). exp180 walked them
  only while the battery spared the way on to a known plate (`--face-way`): the deaths astray fell back to U4P's (38
  against 34), but the battery a wait at a dark plate needs went with them (v40: 95 deaths, its energy above U4P's
  by nearly three errors). W stays off; the tags' reading comes first.
- **The look at the camera's near limit** (exp181): a camera ray reading an object nearer than the camera sees
  marked nothing, but looked on through it to 2 m, and by doorways the next room's floor was left looked at, never
  mapped, so the frontier was cut off (issue 58): 55 of U4P's 129 deaths in ten flats and 36 of its pupil's 88 end
  so. `--look-near` stops such a ray's look at its reading: with it U4P dies 108 times against 129, 42 of them cut
  off, and joins as U4Pn; its pupil is distilled anew (exp182). The pupil given the flag without new teaching dies
  90 times against 88, so its map stays without it. Of U4Pn's 42 cut-off deaths only 9 had seen less than 95 % of
  the floor; the other 33 died in flats looked over, 28 with a lit plate whose tag they never read: the rest of the
  band waits, the tags' reading comes first.
- **The map:** walls put in the floor close doorways
  ([issue 48](https://github.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/issues/48));
  readings too far map floor past walls
  ([issue 57](https://github.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/issues/57));
  the way goes through a known wall where the doorways round it are narrow
  ([issue 49](https://github.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/issues/49)).
- **The score** pays for emptying the plates' store, which a robot that lives on would eat later
  ([issue 54](https://github.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/issues/54)).
