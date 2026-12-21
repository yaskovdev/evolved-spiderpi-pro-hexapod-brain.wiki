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
[Experiments 51 to 100](Experiments-51-to-100): GitHub shows only the first 512,000 bytes of a wiki page.
`python -m spider.wiki_check WIKI --issues` finds a page near that, a link that no longer resolves and, among the
lines not pushed yet, one longer than 120 characters or a wrapped line that GitHub would show as a list item.
`python -m spider.paired --cells A-{}-s7200.tsv B-{}-s7200.tsv ...` pairs arms per arena in each cell (`{}`: the flat
and k, home-k0 to 9-k05), then averages over the cells, with the cells each arm won and lost by twice their error
(`--columns fitness,meals,...` for more than fitness and lived; seeds joined with `+` are one arm; 7ea26cd).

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

**Actual (the Ladder's rows).** At 9e2dc77 on pc2 (`runs/exp108/ladder-*`); exp95's teacher in flat 5 run again gives
its table to the digit (all 32 rows). Nominal (robust), the deaths of the 16 nominal and 16 robust arenas; the
differences paired arena by arena, ± SE:

| Brain, its walls | Home | Flat 2 | Flat 4 | Flat 5 | Four flats |
|---|---|---|---|---|---|
| the teacher, its own map (exp95) | +0.473 (+0.066), 3 + 5 | +0.817 (+0.652), 1 + 2 | −0.594 (−0.917), 11 + 13 | −0.654 (−0.942), 10 + 12 | +0.011 (−0.285) |
| the teacher, the ranges | +1.183 (+1.107), 0 + 0 | +1.216 (+1.166), 0 + 0 | +0.701 (+0.623), 0 + 0 | +0.341 (+0.310), 3 + 1 | +0.860 (+0.802) |
| the teacher, the walls known (exp96) | +1.153 (+0.948), 0 + 0 | +1.198 (+1.105), 0 + 0 | +0.759 (+0.061), 0 + 2 | +0.706 (+0.371), 0 + 0 | +0.954 (+0.621) |
| the ranges − its own map | +0.710 ± 0.168 (+1.041 ± 0.252) | +0.399 ± 0.103 (+0.514 ± 0.181) | +1.295 ± 0.172 (+1.540 ± 0.175) | +0.995 ± 0.197 (+1.252 ± 0.159) | +0.850 ± 0.090 (+1.087 ± 0.106) |
| the walls known − the ranges | −0.030 ± 0.088 (−0.159 ± 0.086) | −0.019 ± 0.047 (−0.061 ± 0.083) | +0.058 ± 0.083 (−0.562 ± 0.456) | +0.365 ± 0.126 (+0.061 ± 0.156) | +0.094 ± 0.049 (−0.180 ± 0.125) |
| generation 599, its own map (exp93) | +0.969 (+0.576), 0 + 2 | +1.303 (+0.908), 0 + 1 | +0.399 (−0.029), 0 + 5 | −0.129 (−0.297), 4 + 6 | +0.636 (+0.290) |
| generation 599, the ranges | +1.261 (+1.248), 0 + 0 | +1.401 (+1.146), 0 + 0 | +0.666 (+0.714), 0 + 0 | +0.557 (+0.370), 0 + 2 | +0.971 (+0.869) |
| generation 599, the walls known (exp96) | +1.315 (+1.103), 0 + 0 | +1.154 (+1.236), 0 + 0 | +1.021 (+0.773), 0 + 0 | +0.707 (+0.665), 1 + 1 | +1.049 (+0.944) |
| the ranges − its own map | +0.292 ± 0.120 (+0.671 ± 0.183) | +0.098 ± 0.056 (+0.238 ± 0.172) | +0.266 ± 0.135 (+0.743 ± 0.184) | +0.686 ± 0.123 (+0.666 ± 0.139) | +0.336 ± 0.061 (+0.580 ± 0.087) |
| the walls known − the ranges | +0.054 ± 0.077 (−0.145 ± 0.114) | −0.247 ± 0.194 (+0.089 ± 0.106) | +0.355 ± 0.190 (+0.059 ± 0.107) | +0.149 ± 0.132 (+0.296 ± 0.177) | +0.078 ± 0.081 (+0.075 ± 0.066) |

Against the Expected:

- the teacher with the ranges at least 0.3 above its own map in both flats 4 and 5 (80 %): yes, +1.295 ± 0.172 and
  +0.995 ± 0.197;
- its deaths in flats 4 and 5 at most 2 of the 32 (75 %): no, 3, all in flat 5;
- the teacher with the ranges within 0.2 of the walls known in every flat (40 %): no, within 0.06 at home and in flats 2
  and 4, but 0.365 ± 0.126 below them in flat 5;
- the ranges give the teacher at least 70 % of what the walls known give over the four flats (65 %): yes, 90 % (+0.850
  of +0.943);
- generation 599 with the ranges above its own map in every flat (55 %): yes, flat 2's +0.098 ± 0.056 the least.

**Conclusions (the Ladder's rows).** On the Ladder's arenas, with the way's defaults, the ranges lift the teacher as
much as on exp108's arenas (+0.850 ± 0.090 over the four flats), to within 0.1 of the walls known; what is left is flat
5's, where it still dies in 3 of the 16. Robust, it is even above the walls known (+0.802 against +0.621), which die
twice in flat 4. Here it touches as long as with the walls known (63.1 s an episode, nominal, against 64.8 s), so
exp108's longer touching does not hold everywhere; its blows are 3.8 times theirs (7.23 against 1.88), as in exp108 (3.2
times). Generation 599 takes +0.336 ± 0.061 (+0.580 ± 0.087) from them untaught, to +0.971, 0.078 ± 0.081 below the
walls known.

**Beyond the plan: what the gap to the walls known is made of** (K − D above split by the score's terms, from the runs'
TSVs, after the scores, so with no Expected). A score is the energy taken less the energy spent, less 0.001 a second
touching, less 0.1 for each blow at full speed (its speed², summed: forage2d's hits). K − D over the four flats' 256
arenas, nominal (robust), ± SE:

| Term | K − D |
|---|---|
| Energy taken − spent | +0.007 ± 0.008 (−0.032 ± 0.012) |
| Touching | +0.045 ± 0.008 (+0.034 ± 0.005) |
| Blows | +0.077 ± 0.006 (+0.085 ± 0.007) |
| Score | +0.128 ± 0.015 (+0.087 ± 0.017) |

- With the ranges the teacher takes as much energy as with the walls known (robust 0.032 more); the touching and the
  blows are 95 % of the gap (robust 137 %: all of it and more).
- Its blows are no harder (0.16 of a full-speed blow each, against K's 0.18; robust 0.19 both), only 3.2 times as many
  (robust 2.9).
- So what is left is not the way to the chargers but where its map's walls are as it walks: does it hit walls its map
  does not hold yet (out of the camera's 73°, behind or beside it), or walls its map holds a cell off? Each blow's map
  at that moment would tell (deaths.py's spy, per blow).

## 109. Whether the teacher's map held what it struck (2026-12-19, done: it did, 97 % with the camera's ranges)

**Question.** In exp108 the camera's ranges cut the teacher's blows an episode from 11.3 (C) to 7.3 (D), but knowing the
walls (K) cuts them to 2.3. Are D's remaining blows on walls its map still lacks (the senses fail), or on walls its map
holds (the way or the walk fails)? The answer says whether a better camera or a better way is worth more.

**Setup.** `spider.blows` (7858452) runs score's arenas as score does and, at each blow, takes the true contact point
and whether the brain's map at its last decision held an obstacle cell within one cell of it. The teacher's C, D and K
of exp108, flats home, 2, 4 and 5, the same 64 development arenas (`--episodes 64 --first 100`), nominal and robust: 12
runs on pc2. Checks: the per-arena fitness must equal exp108's `--each` tables, and K's blows must be on the map. The
brain's pose is the true pose in the sim, so a blow off the map is a map failure, not drift.

**Expected** (pooled over the four flats, both worlds). A trial before this plan on flat 5's first 4 arenas (not the 64
here) gave on the map: K 100 % (14 blows), D 95 % and 100 % (77), C 64 % and 77 % (87). A hint only, so:

- K's blows on its map: at least 95 %: 90 %.
- D's blows on its map: at least 80 % (its way or walk fails, not the camera): 70 %.
- C's share on the map below D's by at least 10 points: 70 %.
- The checks hold (fitness to the digit as exp108's `--each`): 90 %.

If D's blows are mostly on its map, the next step is the way (its margin to walls the map holds) or the walk, not the
camera; if mostly off, the map's walls from the camera are too thin.

**Actual.** Blows on the brain's map, of all blows, the four flats pooled (`runs/exp109/<arm>-<flat>/arenas.tsv`):

| Arm | Nominal | Robust |
|---|---|---|
| C (sonar only) | 83.1 % of 2901 | 81.5 % of 2833 |
| D (and the camera's ranges) | 97.9 % of 1865 | 97.3 % of 1808 |
| K (walls known) | 100 % of 585 | 100 % of 625 |

By flat, nominal: C 80, 80, 85, 85 %; D 94, 99, 98, 99 % (home, 2, 4, 5). Every blow was on a post: the flats' walls
are posts too.

- K's blows on its map, at least 95 %: yes, 100 %.
- D's, at least 80 %: yes, 97–98 %.
- C below D by at least 10 points: yes, by 13–19 points in each flat and world.
- The checks: fitness and blows equal exp108's `--each` tables to the digit in all 128 arenas of each table there is:
  D and K in all four flats, C in flat 5 only (exp108 kept C's 64-arena tables for flat 5 alone).

Left: blows an episode by flat, hatched off the brain's map. Right: where C, D and K struck in the home flat, blue on
the map, red off it.

![exp109: blows on and off the brain's map](images/exp109-blows-on-the-brains-map.png)

**Conclusion.** With the camera's ranges the teacher's map holds almost every post it strikes (98 %), as with the walls
known (100 %); so D's 4.4 to 10.5 blows an episode, against K's 1.4 to 3.1, are not the senses' failures but the way's
or the walk's: it runs or rubs along posts it knows. The way's margin round known posts (exp104: margin 3 pays with a
clean map) and the walk's drift are the next steps for blows, not a better camera. The sim's camera is far kinder than
the real one, though (Robot-sessions, the ranges session: 35–38 % range error from the colour floor model), so on the
robot the camera's share will be lower. Why D still blows about three times as often as K with almost the same posts on
its map is open: K's map has the posts whole from the start, so its way never runs into a post it has seen only in part.

## 110. A teacher that explores while it is fed (2026-12-19, done: it pays only to a newcomer in long lives)

**Question.** Issue #40 asks the robot to explore, not only to find food when it is hungry. In exp87, with strong
chargers and every charger known, exploring while charged paid in no flat. The case it is for was never tried: a
newcomer, who knows few chargers or none, with weak ones (a plate holds 0.5 of a battery and refills in 20 to 40
minutes), so one charger cannot feed it. Does an explorer teacher then beat the digest teacher, who waits on the first
charger it finds? If it does, it is the teacher to distil a pupil from and to evolve with a curriculum that forgets the
chargers step by step.

**Setup.** The digest teacher (`fast_reflex.teach`) with `--teach-explore E` (cc8c761): with no plate it holds lit, a
frontier on its map and its battery above E, it walks to the frontier instead of lying down, and it gets up from a
plate that stopped charging it. With its battery below E and no plate it holds lit, it goes to the nearest plate it
holds dark and waits there. `--frontier-turn 1` (077f3c7) picks the frontier block by its distance plus 1 m a radian
off the heading. Without it the explorer spun on the spot: turning to the nearest block made the camera mark that block
looked, and the next nearest lay behind it. Two bugs found on the way are fixed:

- The tutor's last plate distance started at 0. So a teacher knowing no charger (`--know-chargers 0`) lay down at its
  first step and slept all episode. It now starts at inf; with `--know-chargers 1` the scores are unchanged to the
  digit.
- The explorer, hungry, saw its dark plates even when it held lit ones. So it slept on the emptied plate under it.

The arms:

- W0 is the digest teacher as in exp108's C.
- W1 adds `--frontier-turn 1`.
- X8 is the explorer with E = 0.8, X6 with E = 0.6, both with the turn.

The flats are home, 2, 4 and 5, with `--know-chargers` 0, 0.5 and 1, 30-minute and 2-hour episodes, on the 64
development arenas (`--episodes 64 --first 100`), nominal and robust: 96 runs. The flags are exp109's C plus `--seconds
1800` or `7200`. The measure is the score (`--fitness energy`), paired per arena; X against W1 isolates exploring.

A sweep before this plan, on 16 arenas with the first bug fixed but not the second (`runs/x110`), nominal, X8 against
the waiter W0:

| | home, k0 | home, k0.5 | flat 5, k0 | flat 5, k0.5 |
|---|---|---|---|---|
| 30 min | −0.42 vs −0.47 | −0.34 vs −0.04 | −0.68 vs −0.55 | −0.54 vs −0.47 |
| 2 h | −0.69 vs −0.80 | −0.64 vs −0.14 | −0.95 vs −0.82 | −0.73 vs −0.43 |

After the second fix, home k0.5 2 h: X8 −0.21 against −0.14, with more meals (13.8 against 11.4) and more chargers found
(2.5 against 2.1), but 12.9 blows an episode against 5.2.

**Expected** (paired, X8 − W1, nominal, by flat; "wins" means by more than twice its standard error):

- With all chargers known (k1), X8 wins in no flat, either length: 85 %. There is nothing to find.
- 30 minutes, k0: X8 wins in at most one flat of four: 70 %. The episode is too short for a charger found to pay back
  a refill's wait.
- 2 hours, k0 or k0.5: X8 wins in at least two flats of four, at either k: 40 %. Its blows may eat what it finds.
- X6 does worse than X8 in most cells: 65 %. Exploring at a lower battery risks the way back.
- W1 is at least W0 at k0 in three flats of four: 55 %.

If the explorer wins somewhere, a pupil is distilled from it and evolved with a curriculum on `--know-chargers`. If it
wins nowhere, the reasons are its blows (more walking in the unknown) or the world, where a newcomer finds its chargers
while hungry anyway. The next steps would then be the #40 fitness term (the fresh share seen) or longer lives.

**Actual.** All 96 runs (`runs/exp110`), paired per arena against W1, nominal (robust), the mean difference ± its
standard error; * marks those beyond twice it.

X8 − W1:

| Known, length | home | flat 2 | flat 4 | flat 5 |
|---|---|---|---|---|
| k0, 30 min | −0.05 ± 0.05 (−0.07*) | +0.07 ± 0.05 (+0.10) | −0.09 ± 0.03* (−0.09*) | −0.08 ± 0.02* (−0.10*) |
| k0.5, 30 min | −0.20 ± 0.05* (−0.17*) | −0.21 ± 0.05* (−0.27*) | −0.11 ± 0.04* (−0.13*) | −0.11 ± 0.02* (−0.06*) |
| k1, 30 min | −0.48 ± 0.03* (−0.41*) | −0.56 ± 0.03* (−0.53*) | −0.21 ± 0.04* (−0.21*) | −0.15 ± 0.04* (−0.15*) |
| k0, 2 h | +0.13 ± 0.07 (+0.17*) | +0.41 ± 0.08* (+0.22*) | +0.06 ± 0.05 (+0.00) | +0.02 ± 0.02 (+0.00) |
| k0.5, 2 h | −0.52 ± 0.11* (−0.50*) | −0.85 ± 0.16* (−0.83*) | −0.34 ± 0.09* (−0.27*) | −0.23 ± 0.07* (−0.10) |
| k1, 2 h | −2.04 ± 0.08* (−1.73*) | −2.21 ± 0.08* (−2.22*) | −0.79 ± 0.12* (−0.74*) | −0.49 ± 0.10* (−0.51*) |

![exp110: the explorers X8 and X6 against the waiter W1, paired, nominal](images/exp110-explorer-minus-waiter.png)

What the explorer does, means of the 64 arenas, nominal, 2 h, W1 against X8:

- Home, k1: it has seen 82 % of the floor against 98 %, been awake 812 s against 1436 s, struck 11.3 times against 30.0,
  and spent 5.68 batteries against 7.29 for about the same intake (8.22 against 8.38).
- Home, k0: 0.97 chargers found against 1.50; it lives 3772 s against 4115 s.
- Flat 2, k0: 1.02 chargers against 2.28; it lives 4193 s against 5375 s, takes 1.48 batteries against 4.19, and strikes
  0.4 times against 12.8.

In half of flat 2's k0 arenas the two do the same: the explorer never had its battery above 0.8 with no plate lit.
Its gain comes from a few arenas, up to +2.1 each.

- With all chargers known, X8 wins in no flat: yes. It loses in all 8 cells, by up to 2.2 in 2 h: it explores the
  whole flat for nothing and strikes much more.
- 30 minutes, k0, X8 wins in at most one flat: yes, in none. It loses in flats 4 and 5.
- 2 hours, X8 wins in at least two flats at k0 or k0.5: no. At k0 it wins in flat 2 only (robust in home and 2); at
  k0.5 it loses in every flat.
- X6 worse than X8 in most cells: yes, in all 24, each beyond twice its error.
- W1 at least W0 at k0 in three flats of four: at 30 minutes yes (home −0.02, 2 +0.04, 4 +0.07, 5 +0.08), at 2 h no (2
  of 4); none beyond twice its error. W1 and W0 differ only when the waiter roams, so only at k0.

Films of flat 2's arena 2000102 at k0, 2 h. The film's batch is the one arena, so it is not the run behind the table's
row (+1.96 there; issue #52). The explorer: +0.20, 14 dockings, 3 blows. The waiter: −0.66, 11 dockings.

![exp110: the explorer X8, a newcomer in flat 2, 2 h, arena 2000102](https://raw.githubusercontent.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/master/films/exp110-explorer-X8-newcomer-flat-2-2h-arena-2000102.gif)

![exp110: the waiter W1, the same arena](https://raw.githubusercontent.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/master/films/exp110-waiter-W1-newcomer-flat-2-2h-arena-2000102.gif)

**Conclusion.** Exploring while fed pays only where the plan expected least: a newcomer who knows no charger and has
two hours, and even then only in some flats (2 nominal; home and 2 robust). As soon as the robot knows half the
chargers, two or so, they keep it alive, and the rest are not worth the walking and the blows. With all known it loses
up to 2 batteries in 2 h. So the explorer must stop exploring once it knows enough plates; it does not know when.
That is the next experiment: the teacher stops exploring once it knows N plates (`--teach-explore-until N`). If that
keeps k0's gain and loses nothing at k0.5 and k1, the pupil needs a sense of how many plates it knows. The blows also
show the explorer's walk into the unknown is costly: 30 blows against 11 at home, k1. On the side: an arena's score
depends on the batch it runs in (issue #52), so a film of one arena is not the run of its table's row.

## 111. An explorer that stops once it knows enough plates (2026-12-19, done: stopping at 3 pays)

**Question.** In exp110 exploring while fed paid only to a newcomer who knows no charger, and cost much once it knew
two or so. Does an explorer that stops exploring once it knows N plates keep the newcomer's gain and lose nothing
when it knows enough?

**Setup.** exp110's X8 (`--teach-explore 0.8 --frontier-turn 1`) plus `--teach-explore-until N` (4d4f5fa): it explores
only while its memory knows fewer than N plates, lit or dark. For now the teacher reads that count from its memory,
which no input shows. If the rule pays, the pupil needs a sense for it. The arms are U1, U2 and U3 (N = 1, 2, 3).
Everything else is exp110's: flats home, 2, 4 and 5; k0, k0.5 and k1; 30 minutes and 2 hours; the 64 development
arenas, nominal and robust; 72 runs. Each arm is paired per arena with exp110's W1 and X8 (the same batches).

**Expected** (paired against W1, nominal, by flat; "wins" and "loses" are beyond twice the standard error):

- At k1 (it knows all four plates from the start), every U equals W1 to the digit: 95 %.
- 2 hours, k0: U2 keeps at least half of X8's gain over W1 in home and flat 2: 55 %.
- 2 hours, k0.5: U2 loses to W1 in at most one flat: 60 %.
- U1 at k0 is close to W1, within twice the error, in every flat. Knowing one plate it stops, as the waiter does: 60 %.
- The best N, summed over the k0 and k0.5 cells at 2 h: 2: 45 %; 3: 30 %; 1: 25 %.

If some N keeps the k0 gain without the k0.5 loss, the next step is a sense of the plates known (a new input), and
then distilling the explorer into a pupil (`spider.distil` takes the teacher's flags since c584548).

**Actual.** All 72 runs (`runs/exp111`), paired per arena against exp110's W1, nominal (robust), the mean difference
± its standard error; * marks those beyond twice it. U1 equals W1 to the digit in all 24 tables, and U2 and U3 equal it
at k1 in all 16: they are left out.

| Known, length | Arm | home | flat 2 | flat 4 | flat 5 |
|---|---|---|---|---|---|
| k0, 30 min | X8 | −0.05 ± 0.05 (−0.07*) | +0.07 ± 0.05 (+0.10) | −0.09 ± 0.03* (−0.09*) | −0.08 ± 0.02* (−0.10*) |
| | U2 | +0.03 ± 0.05 (+0.03) | +0.17 ± 0.04* (+0.18*) | −0.06 ± 0.04 (−0.07*) | −0.06 ± 0.02* (−0.09*) |
| | U3 | −0.03 ± 0.06 (−0.06) | +0.18 ± 0.06* (+0.20*) | −0.08 ± 0.04* (−0.07*) | −0.07 ± 0.02* (−0.09*) |
| k0.5, 30 min | X8 | −0.20 ± 0.05* (−0.17*) | −0.21 ± 0.05* (−0.27*) | −0.11 ± 0.04* (−0.13*) | −0.11 ± 0.02* (−0.06*) |
| | U2 | −0.02 ± 0.03 (−0.02) | +0.01 ± 0.02 (+0.02) | −0.03 ± 0.01* (−0.02) | −0.01 ± 0.01 (−0.01) |
| | U3 | −0.06 ± 0.05 (−0.01) | +0.00 ± 0.04 (+0.02) | −0.01 ± 0.04 (−0.05) | −0.01 ± 0.02 (−0.02*) |
| k0, 2 h | X8 | +0.13 ± 0.07 (+0.17*) | +0.41 ± 0.08* (+0.22*) | +0.06 ± 0.05 (+0.00) | +0.02 ± 0.02 (+0.00) |
| | U2 | +0.29 ± 0.09* (+0.30*) | +0.54 ± 0.09* (+0.39*) | +0.11 ± 0.06 (+0.02) | +0.06 ± 0.03 (+0.02) |
| | U3 | +0.27 ± 0.11* (+0.22*) | +0.83 ± 0.14* (+0.67*) | +0.10 ± 0.07 (+0.03) | +0.05 ± 0.04 (+0.03) |
| k0.5, 2 h | X8 | −0.52 ± 0.11* (−0.50*) | −0.85 ± 0.16* (−0.83*) | −0.34 ± 0.09* (−0.27*) | −0.23 ± 0.07* (−0.10) |
| | U2 | +0.00 ± 0.05 (+0.04) | +0.07 ± 0.04 (+0.05) | −0.01 ± 0.01 (−0.00) | +0.00 ± 0.00 (−0.00) |
| | U3 | +0.01 ± 0.07 (+0.05) | +0.18 ± 0.10 (+0.20*) | +0.05 ± 0.06 (+0.03) | +0.03 ± 0.04 (−0.02) |

![exp111: the explorers that stop at N plates against the waiter W1, paired, nominal](images/exp111-explorers-that-stop-minus-waiter.png)

What they do, means of the 64 arenas, nominal, flat 2, k0, 2 h, W1, X8, U2 and U3: chargers found 1.02, 2.28, 1.67 and
2.02; blows 0.4, 12.8, 2.4 and 5.0; lived 4193 s, 5375 s, 5374 s and 5430 s. U3 finds nearly as many chargers as X8,
lives as long, and strikes less than half as often. At k0.5 it strikes 9.7 times against X8's 26.5 (W1: 7.4).

- At k1 every U equals W1 to the digit: yes, all 12 tables (U1 in all 24).
- 2 hours, k0, U2 keeps at least half of X8's gain in home and flat 2: yes, more than all of it (+0.29 against +0.13,
  +0.54 against +0.41).
- 2 hours, k0.5, U2 loses in at most one flat: yes, in none.
- U1 at k0 close to W1: yes, the same to the digit. Knowing no plate the waiter explores too, and knowing one it stops:
  U1 is the waiter.
- The best N summed over k0 and k0.5 at 2 h: 3 (+1.50; U2 +1.06; U1 0), which I gave 30 %.

**Conclusion.** Stopping at three known plates keeps all of the explorer's gain and drops nearly all of its losses:
at 2 hours U3 wins in home and flat 2 as a newcomer (+0.27, +0.83) and loses nowhere, beyond twice the error, at
k0.5 or k1. Exploring past what it needs was what cost X8, mostly by blows. Two weaknesses are left: at 30 minutes in
flats 4 and 5 a newcomer still loses a little (−0.07), as X8 did (and U3 −0.02, robust, in flat 5 at k0.5), and in
flats 4 and 5 it gains nothing at 2 h. So the teacher worth copying is U3. The next step is the pupil's sense of
how many plates it knows (a new input; the teacher then reads it instead of its memory), then distilling U3 into the
pupil and evolving it with a curriculum on `--know-chargers`.

## 112. The explorer that stops at three plates in flats it was not chosen on (2026-12-19, done: it holds)

**Question.** exp111 chose N = 3 on four flats (home, 2, 4 and 5), so its gain there is partly picked. Does U3 still
beat the waiter W1 in the six flats not used to choose it?

**Setup.** exp111's arms U3 and exp110's W1, unchanged, in flats 1, 3, 6, 7, 8 and 9 (`worlds/train`); k0 and k0.5
(at k1 they are the same by construction); 30 minutes (pc1) and 2 hours (pc2); the 64 development arenas, nominal and
robust; 48 runs, in `runs/exp112/exp112-<arm>-<flat>-k<0|05>-s<sec>.{tsv,txt}`. Paired per arena, U3 against W1.

**Expected** (nominal; "wins" and "loses" beyond twice the standard error):

- 2 hours, k0: U3 wins in at least three of the six flats: 55 %.
- 2 hours, k0: the mean over the six flats of U3 − W1 is above 0: 80 %.
- 2 hours, k0.5: U3 loses in at most one flat: 70 %.
- 30 minutes, k0: U3 loses in at most two flats (it lost in two of four in exp111): 60 %.
- At 2 hours, k0, the flats with 4 or 5 rooms (1, 6, 8, 9) gain more on average than those with 7 (3, 7): 55 %.

If U3 holds up, it is the teacher for the pupil with a sense of the plates it knows. If it does not, N = 3 was luck of
the four flats, and the pupil's teacher should be U2, the safer of the two.

**Actual.** All 48 runs (`runs/exp112`). U3 − W1, paired per arena, nominal (robust), ± the standard error; * beyond
twice it:

| Known, length | flat 1 | flat 3 | flat 6 | flat 7 | flat 8 | flat 9 |
|---|---|---|---|---|---|---|
| k0, 30 min | +0.13 ± 0.06* (+0.06) | −0.04 ± 0.04 (−0.05) | +0.05 ± 0.04 (−0.00) | −0.05 ± 0.04 (−0.06) | −0.02 ± 0.05 (−0.04) | +0.07 ± 0.05 (+0.04) |
| k0.5, 30 min | +0.03 ± 0.04 (+0.06) | +0.03 ± 0.04 (+0.08) | +0.05 ± 0.04 (+0.02) | −0.02 ± 0.03 (−0.06*) | +0.03 ± 0.04 (−0.03) | −0.00 ± 0.03 (+0.03) |
| k0, 2 h | +0.56 ± 0.15* (+0.40*) | +0.17 ± 0.09 (+0.19*) | +0.31 ± 0.08* (+0.18*) | +0.20 ± 0.08* (+0.17*) | +0.21 ± 0.09* (+0.18*) | +0.41 ± 0.10* (+0.37*) |
| k0.5, 2 h | +0.20 ± 0.09* (+0.29*) | +0.18 ± 0.08* (+0.26*) | +0.22 ± 0.08* (+0.18*) | +0.08 ± 0.07 (−0.00) | +0.16 ± 0.08* (+0.06) | +0.15 ± 0.07* (+0.18*) |

![exp112: U3 against the waiter W1 in the six held-out flats, paired](images/exp112-stopping-explorer-in-held-out-flats.png)

As a newcomer for 2 hours U3 finds 1.1–1.6 chargers against W1's 0.9–1.0 and sees 38–52 % of the floor against
29–34 %, for 1–2 more blows.

- 2 hours, k0, U3 wins in at least three of six: yes, in five (flat 3 +0.17 ± 0.09 nominal; robust it wins there too).
- 2 hours, k0, the mean over six above 0: yes, +0.31.
- 2 hours, k0.5, U3 loses in at most one flat: yes, in none; it wins in five of six.
- 30 minutes, k0, U3 loses in at most two flats: yes, in none (it wins in flat 1).
- The flats of 4 or 5 rooms gain more at 2 hours, k0: yes, +0.37 on average (1, 6, 8, 9) against +0.19 (3, 7).

**Conclusion.** U3's gain is not luck of the four flats it was chosen on. In the six others it is larger: at 2 hours it
wins as a newcomer in every flat but one (nominal), and, unlike in exp111, also when it knows half the chargers. In
these smaller flats the fourth plate is perhaps near enough to pay (a guess, not checked). At 30 minutes it neither wins
nor loses. U3 is the teacher for the pupil (exp113).

## 113. A pupil of the explorer that stops at three plates (2026-12-19, done: it beats its teacher)

**Question.** exp111's U3 teacher explores while fed until it knows three plates, and beats the waiter W1 as a
newcomer in long lives. Can the brain's network copy it, now that it senses how many plates its memory knows?

**Setup.** A new sense (81fa86c, `planner2d.KNOWN_INPUTS`): the plates its memory knows, lit or dark, over 4 (at most
1), after the sleep senses (`--plates-known`); with it the teacher reads the count from that input, not the memory, and
scores the same to the digit (16 arenas of flat 2). Grown into a brain with zero weights, it changes nothing.

DAgger as exp93 (8 rounds of 64 episodes in the training flats, the teacher's share halving from 1, 40 epochs, 16
held-out episodes), from exp93's CMA-ES champion (`runs/exp93-evolve-from-pupil-s1`, generation 340) grown with the
sense, in exp111's world: 2 hours, `--know-chargers 0.5`, the map and way flags of exp110. Two teachers, seeds 1 and 2:

- PU: U3 (`--teach-explore 0.8 --frontier-turn 1 --teach-explore-until 3`), `runs/exp113-PU-sS`;
- PW: W1 (`--frontier-turn 1`), the control, `runs/exp113-PW-sS`.

Added before any result: seed 3 of both, on pc1, which was idle.

The round with the best `test` (rounds.csv) of each is scored as exp111: flats home, 2, 4 and 5, k0 and k0.5, 2 hours,
the 64 development arenas, nominal and robust. PU against PW, and each against its teacher, paired.

**Expected** (nominal, summed or by flat as said; "wins" and "loses" beyond twice the standard error):

- PU within 0.3 of U3 on average over the 8 cells (each pupil seed): 40 %.
- PU beats PW at k0 in home and flat 2 (the seeds' mean): 45 %.
- PU loses to PW at k0.5 in at most one flat: 55 %.
- PW within 0.3 of W1 on average over the 8 cells: 55 %.
- PU explores more than PW as a newcomer (the share of the floor seen at k0, home): 70 %.

If PU copies the explorer, it is the start for CMA-ES with a curriculum on `--know-chargers` from 0.5 down to 0. If
not, the fits (fitN.json) and films show what it misses: the stopping (the new sense) or the exploring itself.

**Actual.** All 6 distils and 48 scores (`runs/exp113-P{U,W}-s{1,2,3}`, `runs/exp113`; s2 on pc2, s3 on pc1). Each
pupil's champion (its best round test) was scored. Paired per arena, nominal, ± the standard error; * beyond twice it.
Seeds 1, 2 and 3 in turn:

| Known, flat | U3 − W1 (exp111) | PU − U3 | PW − W1 | PU − PW |
|---|---|---|---|---|
| k0, home | +0.27 ± 0.11* | +1.20*, +1.38*, +1.30* | +0.02, +0.09, +0.08 | +1.45*, +1.55*, +1.49* |
| k0, flat 2 | +0.83 ± 0.14* | +0.88*, +1.00*, +0.82* | −0.09, −0.09, −0.00 | +1.79*, +1.91*, +1.65* |
| k0, flat 4 | +0.10 ± 0.07 | +0.24, +0.22, +0.30* | +0.06, −0.04, +0.10 | +0.27*, +0.36*, +0.29* |
| k0, flat 5 | +0.05 ± 0.04 | +0.08, +0.13, −0.07 | −0.03, −0.04, +0.01 | +0.15, +0.21, −0.04 |
| k0.5, home | +0.01 ± 0.07 | +1.22*, +0.97*, +1.04* | +0.20, +0.27*, +0.25* | +1.03*, +0.72*, +0.80* |
| k0.5, flat 2 | +0.18 ± 0.10 | +0.84*, +0.75*, +0.61* | +0.25*, +0.22*, +0.21 | +0.76*, +0.71*, +0.58* |
| k0.5, flat 4 | +0.05 ± 0.06 | +0.52*, +0.37*, +0.33* | +0.22*, +0.19*, +0.05 | +0.35*, +0.22*, +0.34* |
| k0.5, flat 5 | +0.03 ± 0.04 | +0.27*, +0.40*, +0.12 | +0.27*, +0.22*, +0.23* | +0.03, +0.21*, −0.08 |

Robust, the same signs, a little smaller; PU − PW loses nowhere.

![exp113: the pupils of the explorer and of the waiter, against their teachers and each other](images/exp113-pupils-of-explorer-and-waiter.png)

The pupil of the explorer does not copy it: it beats it, in every seed. As a newcomer at home (k0, nominal, seed 2) it
stays awake 590 s of its life against U3's 185 s, finds 2.9 chargers against 1.5, eats 15 times against 7 and lives
102 minutes against 69; it sees 72–78 % of the floor against U3's 49 % and W1's 30 %. The price is the blows: 9
against U3's 2. In the big flats 4 and 5 as a newcomer it dies sooner than both teachers (21–48 minutes against
45–58), and still scores no worse, since it gains more energy before.

The films, a newcomer at home, arena 2000112 (the median of PU-s2 − U3 there; each film scores as its table, to the
digit). The pupil docks in turn at two plates, in the left room and in the middle one, 16 times, and is at 91 % after
2 hours; it strikes 11 times. U3 docks 6 times, all at the one plate of the left room, and dies at 3779 s.

![exp113: the pupil PU-s2, a newcomer at home, 2 h, arena 2000112](https://raw.githubusercontent.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/master/films/exp113-pupil-PU-s2-newcomer-home-2h-arena-2000112.gif)

![exp113: its teacher U3, the same arena](https://raw.githubusercontent.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/master/films/exp113-teacher-U3-newcomer-home-2h-arena-2000112.gif)

The home flat is the one flat of the ten that the distils did not train in (`SPIDER_FLAT=worlds/train` is flats 1–9,
`spider/flat.py`'s worlds), and there the pupil gains most over its teacher.

- PU within 0.3 of U3 on average over the 8 cells: no, above it by 0.66, 0.65 and 0.56.
- PU beats PW at k0 in home and flat 2: yes, by 1.45–1.91 in every seed.
- PU loses to PW at k0.5 in at most one flat: yes, in none.
- PW within 0.3 of W1 on average over the 8 cells: yes, +0.11, +0.10 and +0.11.
- PU sees more of the floor than PW at k0, home: yes, 72–78 % against 31–32 %.

**Conclusion.** DAgger from the explorer gave a brain that explores far more than the teacher and gains more from it:
+1.2 to +1.4 batteries over its teacher and +1.5 over the waiter's pupil as a newcomer at home, the same in three
seeds. Why the pupil does better than its teacher is not checked. A guess: it explores longer than U3, which stops at
three plates known while it has seen only some of the flat, and the network, started from a CMA-ES champion, keeps
that champion's better docking and sleeping. The cost is the blows and, in the big flats, shorter lives; the pupil is
the start of exp114.

**Note** (after exp116). Why: the pupil was scored without some of the senses it learnt with. Below 0.8, holding no
plate lit, its teacher senses the plates it holds dark and lies down by the nearest; scored without them, the pupil,
hungry with its plates dark, senses no plate and explores. Given them (exp116) it copies U3 as a newcomer, within 0.06
on average over the ten flats; with half the chargers known it still beats U3 by 0.25, without exploring more.

## 114. Evolving the explorer's pupil while it forgets the chargers (2026-12-19, done: evolution gains nothing)

**Question.** exp113's pupil PU explores as a newcomer. Can CMA-ES improve it as a newcomer (k0), and does it help to
start where it knows half the chargers and forget them gradually, as a robot that lives in the flat?

**Setup.** A new flag (d498753): evolve's `--know-ramp G` fades `--know-chargers` linearly to 0 by generation G; the
test (every 10 generations, the champion) then judges with none known. CMA-ES as exp93's evolution from the pupil
(`--hidden 16`, sigma 0.02, `--sleep --plates-known`, the map and way flags of exp110, `SPIDER_FLAT=worlds/train`),
but 2-hour lives, population 32, 8 episodes, 300 generations, 15 threads each, on pc2. From exp113's PU-s2 champion
(the best pupil in its round tests and in the first scores):

- R: `--know-chargers 0.5 --know-ramp 150`, `runs/exp114-R-sS`;
- Z: `--know-chargers 0` from the start, `runs/exp114-Z-sS`;

seeds 1 and 2. The champions are scored as exp113 (home, 2, 4 and 5; k0 and k0.5; 2 hours; 64 development arenas),
paired against the pupil PU-s2 and each other.

**Expected** (nominal; the seeds' mean; "wins" beyond twice the standard error):

- The champion's test rises above generation 0's in at least three of the four runs: 65 %.
- Z beats the pupil at k0, averaged over the four flats: 40 %.
- R beats the pupil at k0, averaged over the four flats: 45 %.
- R beats Z at k0, averaged over the four flats: 40 %.
- Neither loses to the pupil by more than 0.1 at k0.5, averaged over the four flats: 60 %.

If evolution gains, the exploring brain is the base for the next steps (the real camera's ranges, the robot). If it
does not, the pupil is already near what this network can do in this world, and the next gain is in its senses.

**Note while it runs** (generation 17). Generation 0's test is taken after CMA-ES's first step, so it is not the
pupil's: the pupil itself tests at −0.12 in the same test (16 arenas, 2 hours, none known; its exp113 test of 1.05 was
with half known). Generation 0 tests at 0.58, 0.28, 0.05 and 0.04 (R-s1, R-s2, Z-s1, Z-s2). The test is noisy: its
arenas' standard deviation is 1.56, so its standard error is 0.39, and the champion is picked nearly by luck among
brains within the noise. The first prediction therefore says little; the scores on the 64 development arenas decide.

**Actual (14:30 on 20.12).** Evolution gains nothing: after 300 generations neither champion beats the pupil it started
from, as a newcomer (k0) or with half the plates known (k0.5), and neither loses to it either. Paired per arena with
PU-s2 (its exp113 tables: exp117's rescore reproduced the k0.5 ones, and the commits since add flags only), the two
seeds' mean, averaged over home and flats 2, 4 and 5 (`spider.paired --cells`):

| arms | nominal, k0 | nominal, k0.5 | robust, k0 | robust, k0.5 |
|---|---|---|---|---|
| Z − PU-s2 | −0.031 ± 0.067 | −0.026 ± 0.063 | +0.118 ± 0.068 | +0.102 ± 0.062 |
| R − PU-s2 | −0.037 ± 0.068 | −0.024 ± 0.059 | +0.062 ± 0.067 | +0.148 ± 0.060 |
| R − Z | −0.006 ± 0.051 | +0.002 ± 0.043 | −0.057 ± 0.050 | +0.046 ± 0.052 |

- Per seed (nominal, against PU-s2, k0 and k0.5): Z-s1 −0.107 ± 0.077 and −0.175 ± 0.072, Z-s2 +0.045 ± 0.076 and +0.122
  ± 0.072, R-s1 −0.077 ± 0.077 and −0.126 ± 0.070, R-s2 +0.002 ± 0.078 and +0.078 ± 0.067. Only Z-s1 at k0.5 differs
  beyond twice its error (it loses), and seed 2 is ahead of seed 1 in both arms.
- Evolution judged its brains half in the robust world (`robust 0.5` in args.json), and the robust world is where the
  champions lean ahead (+0.06 to +0.15; R at k0.5 beyond twice its error); in the nominal one they lean behind.
- At k0 the champions eat 0.5–0.6 fewer meals (Z −0.53 ± 0.44, R −0.62 ± 0.42) and strike fewer blows (Z −1.36 ± 0.52, R
  −0.68 ± 0.41) than the pupil; Z-s2 strikes 2.6 ± 0.4 fewer.
- The tests (the figure's left; 16 arenas, none known): generation 0 tested 0.58, 0.28, 0.05 and 0.04 (R-s1, R-s2, Z-s1,
  Z-s2), the champions, each run's best test of 31, 0.66 (generation 299), 0.88 (40), 0.80 (200) and 1.09 (260). The
  pupil tests at −0.12, yet on the 64 development arenas no champion is above it: as the note while it ran foresaw, a
  test with a standard error of 0.39 picked each champion by luck.

Judged now:

- The champion's test rises above generation 0's in at least three of the four runs: yes, in all four (65 %); but the
  best of 31 noisy tests would rise anyway.
- Z beats the pupil at k0: no, −0.031 ± 0.067 (40 %).
- R beats the pupil at k0: no, −0.037 ± 0.068 (45 %).
- R beats Z at k0: no, −0.006 ± 0.051 (40 %).
- Neither loses to the pupil by more than 0.1 at k0.5: yes, −0.026 and −0.024 (60 %).

By the plan's rule evolution does not gain, so the pupil is already near what this network can do in this world, and the
next gain is in its senses. Experiments since bear it out: PU's gain over its teachers was its senses (exp116), and one
more sense, the charge since it lay down, gave a pupil +0.30 (exp126).

![exp114: the tests while evolving the explorer's pupil, and the champions paired per arena against the pupil](images/exp114-evolving-the-pupil.png)

**Lessons.**

- 300 generations of CMA-ES (76,800 two-hour lives a run) did not move a distilled pupil: in this world the network's
  gains came from what it senses and from the teacher it copies, not from tuning its weights by evolution.
- A champion is only as good as the test that picks it: with a standard error of 0.39, the pick among brains within 0.1
  of each other is luck. Telling 0.1 apart takes hundreds of arenas: the scores' 256 at each k still give ± 0.06.
- Forgetting the plates gradually (R) neither helped nor hurt against knowing none from the start (Z).

## 115. The explorer's pupil in the six other flats (2026-12-19, done: it beats both teachers there)

**Question.** exp113's pupil PU beat its teacher U3 and the waiter W1 in four flats (home, 2, 4, 5). Does it in the six
others (1, 3, 6, 7, 8, 9), where exp112 scored U3 and W1? It trained in them, as in 2, 4 and 5, but on other arenas.

**Setup.** exp113's three PU champions, scored as exp112 (flats 1, 3, 6, 7, 8, 9; k0 and k0.5; 2 hours; the 64
development arenas, nominal and robust), 36 runs in `runs/exp115/exp115-PU-sS-<flat>-k<0|05>-s7200.{tsv,txt}`; seed 1
on the Mac, 2 and 3 on pc1 (pc2 runs exp114). Paired per arena against exp112's U3 and W1 tables.

**Expected** (nominal, the seeds' mean; "wins" and "loses" beyond twice the standard error):

- PU beats W1 at k0 in at least five of the six flats: 65 %.
- PU beats U3 at k0 on average over the six flats: 70 %.
- PU loses to W1 at k0.5 in no flat: 70 %.
- PU − U3 at k0 is larger in the flats of 4 or 5 rooms (1, 6, 8, 9) than in those of 7 (3, 7): 55 %.
- PU sees more of the floor than U3 at k0 in every flat: 85 %.

If it holds, the pupil is the better explorer in all ten flats, and exp114's evolution starts from a brain that is
better than its teacher everywhere. If it fails in some flats, their rooms and the films say where it goes wrong.

**Actual.** All 36 runs (`runs/exp115`). The seeds' mean, paired per arena against exp112's tables, nominal, ± the
standard error; * beyond twice it. The flats' rooms in brackets:

| Flat | k0: U3 − W1 | k0: PU − U3 | k0: PU − W1 | k0.5: PU − U3 | k0.5: PU − W1 |
|---|---|---|---|---|---|
| 1 (5) | +0.56 ± 0.15* | +0.78 ± 0.15* | +1.34 ± 0.15* | +0.33 ± 0.10* | +0.54 ± 0.11* |
| 3 (7) | +0.17 ± 0.09 | +0.19 ± 0.11 | +0.36 ± 0.09* | +0.39 ± 0.12* | +0.56 ± 0.11* |
| 6 (5) | +0.31 ± 0.08* | +1.10 ± 0.13* | +1.41 ± 0.11* | +0.54 ± 0.10* | +0.76 ± 0.11* |
| 7 (7) | +0.20 ± 0.08* | +0.44 ± 0.13* | +0.64 ± 0.12* | +0.54 ± 0.11* | +0.63 ± 0.12* |
| 8 (4) | +0.21 ± 0.09* | +0.91 ± 0.11* | +1.12 ± 0.10* | +0.50 ± 0.11* | +0.66 ± 0.12* |
| 9 (4) | +0.41 ± 0.10* | +0.70 ± 0.14* | +1.11 ± 0.12* | +0.61 ± 0.12* | +0.75 ± 0.13* |
| Mean | | +0.69 ± 0.05* | +1.00 ± 0.05* | +0.48 ± 0.04* | +0.65 ± 0.05* |

Robust, the means are +0.47, +0.72, +0.39 and +0.55, each beyond twice its error; PU − U3 at k0 is not beyond it in
flats 3 and 7. Each seed beats W1 in every cell, nominal.

![exp115: the explorer's pupil PU in the six other flats, against its teacher U3 and the waiter W1](images/exp115-pupil-in-six-other-flats.png)

As a newcomer (k0, nominal) PU sees 55–81 % of the floor against U3's 38–52 % and finds 1.8–2.9 chargers
against 1.1–1.6. In the flats of 4 or 5 rooms it also lives longer (79–103 minutes against U3's 64–75); in those of 7
it lives no longer (44–65 against 55–61) and strikes 9–12 times against 3.

- PU beats W1 at k0 in at least five of the six flats: yes, in all six, in every seed.
- PU beats U3 at k0 on average over the six flats: yes, by 0.69 ± 0.05.
- PU loses to W1 at k0.5 in no flat: yes; it beats it in all six, by 0.54–0.76.
- PU − U3 at k0 is larger in the flats of 4 or 5 rooms than in those of 7: yes, +0.87 against +0.32.
- PU sees more of the floor than U3 at k0 in every flat: yes, in every flat and seed.

Where it does worst, the big flats 4 and 5 (exp113), its robots that find a charger and die anyway die young: at 9–16
minutes on average (k0, nominal), U3's at 49–52 and W1's at 56–62. Films of a newcomer in flat 4, arena 2000126 (the
films score as the tables' rows, to the digit): PU-s2 docks once, walks off through the rooms at the top as its battery
runs down, striking 9 times, and dies at 392 s (−0.78). U3 docks 12 times and lives the 2 hours (−0.12).

![exp115: the pupil PU-s2, a newcomer in flat 4, 2 h, arena 2000126](https://raw.githubusercontent.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/master/films/exp115-pupil-PU-s2-newcomer-flat4-2h-arena-2000126.gif)

![exp115: its teacher U3, the same arena](https://raw.githubusercontent.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/master/films/exp115-teacher-U3-newcomer-flat4-2h-arena-2000126.gif)

Looking into why it walks off, a mismatch was found: the explorer teacher's senses show the plates its memory holds
dark when its battery is below 0.8, and the pupil learnt with them, but it was scored (exp113, exp115) and evolved
(exp114) without them. So, hungry, its plates dark, it senses none and explores, where its teacher would lie down by
one. exp116 scores it with the senses it learnt with.

**Conclusion.** With exp113, the pupil beats its teacher as a newcomer in eight of the ten flats (not in flats 3 and
5, where it matches it) and with half the chargers known in all ten; it explores far more. Its gain is smallest in the
flats of 7 rooms, where it strikes most. What it does is not what it was taught, though: exp116 checks whether the
gain comes from the senses it was scored with.

## 116. The explorer's pupil with the senses it learnt with (2026-12-19, done: the senses were its gain)

**Question.** The explorer teacher's explore battery (0.8) also sets its senses: below it, holding no plate lit, they
show the plates its memory holds dark, and it goes to the nearest of them and lies down to wait. Its DAgger pupils PU
learnt with those senses, but exp113–115 tested, scored and evolved them without: there a hungry pupil whose plates
have gone dark senses no plate at all and explores. Is that where PU's gain over its teacher comes from?

**Setup.** A new flag (78a1e19): `--dark-below B` gives a brain the explorer's senses below battery B. distil now
records the digest teacher's explore as the run's `dark_below`, so new pupils are tested, scored and evolved with the
senses they learn with; older runs lack it and score as before. exp113's three PU champions are scored with
`--dark-below 0.8` (PUd), otherwise as exp113 and exp115: all ten flats (home, 1–9), k0 and k0.5, 2 hours, the 64
development arenas, nominal and robust. 60 runs, `runs/exp116/exp116-PUd-sS-<flat>-k<0|05>-s7200.{tsv,txt}`: seeds 1
and 2 on the Mac, 3 on pc1. Paired per arena against the same seed's PU tables (exp113, exp115) and against U3 and W1
(exp110–112).

Seen before this plan:

- In flats 4 and 5 (k0, nominal), PU's robots that found a charger and died anyway lived 9–16 minutes on average,
  U3's 49–52 and W1's 56–62.
- exp115's films of a newcomer in flat 4 (arena 2000126): PU-s2 docks once, walks off through the rooms at the top
  as its battery runs down and dies at 392 s; U3 docks 12 times and lives 2 hours.
- A rough check (a script in `/tmp`: PU-s2 driving inside distil's recorder, so with the teacher's senses; the first
  16 arenas, k0). It spends 95 % of its life below 0.8, sensing a plate, asleep 98–99 % of that time, and lives 51
  minutes on average both at home and in flat 4. On the same arenas PU-s2's score tables have it living 2 hours in all
  16 at home and 60 minutes in flat 4 (2 hours in 8, under 10 minutes in 7), U3's 60 and 52 minutes.

**Expected** (nominal, the seeds' mean unless said; "wins" and "loses" beyond twice the standard error):

- PUd loses to PU at k0 at home, in every seed: 90 %.
- PUd loses to PU on average over the 20 cells (ten flats, k0 and k0.5): 80 %.
- PUd within 0.3 of U3 on average over the 20 cells: 60 %.
- PUd beats U3 at k0 at home: 25 %.
- PUd lives longer than PU at k0 in both flats 4 and 5 (the mean life): 50 %.

If PUd loses to PU and is near U3, the pupil copies its teacher, and its gain was the senses: hungry, its plates
dark, it explores rather than lies down by one. These worlds reward that: a plate holds half a battery and refills in
20–40 minutes, and a robot lying down at 0.8 lasts 27. The next teacher then explores while hungry too, and its pupil
learns with the senses it is scored with. PU stays a valid brain, scored and evolved (exp114) with the same senses
throughout, but it does what it was not taught. If PUd holds against PU, the senses are not the cause.

**Actual.** All 60 runs (`runs/exp116`). The seeds' mean, paired per arena, averaged over the ten flats, nominal, ±
the standard error; * beyond twice it:

| Known | PUd − PU | PUd − U3 | PUd − W1 | PU − U3 |
|---|---|---|---|---|
| k0 | −0.72 ± 0.03* | −0.06 ± 0.03 | +0.25 ± 0.03* | +0.66 ± 0.04* |
| k0.5 | −0.29 ± 0.02* | +0.25 ± 0.03* | +0.38 ± 0.03* | +0.54 ± 0.03* |
| All 20 cells | −0.50 ± 0.02* | +0.10 ± 0.02* | +0.31 ± 0.02* | +0.60 ± 0.03* |

Robust, the same signs: −0.36, +0.06, +0.25 and +0.42 over the 20 cells. PUd loses to PU beyond twice the error in
19 of the 20 cells (not k0, flat 5: −0.07 ± 0.05).

![exp116: the explorer's pupil scored with the senses it learnt with](images/exp116-pupil-with-its-teachers-senses.png)

As a newcomer (k0, nominal) PUd does what U3 does. It sees 25–63 % of the floor against U3's 26–69 %, finds 0.8–1.7
chargers against 0.9–2.0 and strikes 1.9–3.6 times against 1.8–5.0; at home it sees 49 % (U3 49 %), eats 6.9 times
(6.7) and strikes 2.2 times (2.2). In the big flats 3, 4 and 5 it lives longer than PU, by 6.8 ± 4.1, 6.3 ± 3.8 and
17.0 ± 3.1 minutes; in the other seven, 7–30 minutes less.

With half the chargers known it beats U3 beyond twice the error in eight flats (not 1 and 3), by 0.25 on average: it
lives longer (in flat 5 59 minutes against 44, in flat 7 91 against 78) and eats more, with about as many blows. That
is not exploring: it sees as much of the floor as U3 there (32–75 % against 30–76 %). Perhaps it is the docking and
sleeping of exp93's champion it started from, or that it learnt with half known; not checked.

- PUd loses to PU at k0 at home, in every seed: yes, by 0.93, 1.14 and 1.31.
- PUd loses to PU on average over the 20 cells: yes, by 0.50 ± 0.02.
- PUd within 0.3 of U3 on average over the 20 cells: yes, +0.10 ± 0.02.
- PUd beats U3 at k0 at home: no, +0.17 ± 0.10.
- PUd lives longer than PU at k0 in both flats 4 and 5: yes, by 6 and 17 minutes on average (in flat 4 within the
  noise).

**Conclusion.** The senses were the pupil's gain. Given the senses it learnt with, it copies its teacher as a
newcomer: within 0.06 of U3 on average, with the same share of the floor seen, meals and blows; of its 0.66 over U3
at k0 it loses all. PU beat its teacher because, scored without the dark plates, hungry with its plates dark, it
sensed no plate and explored where U3 lies down by a dark plate to wait. In these worlds that pays, so exp117 tests a
teacher that does it. Once the senses match, DAgger copies the teacher closely, and a pupil is about as good as its
teacher: improve the teacher, then distil, then evolve. PU stays a valid brain, scored and evolved (exp114) with the
same senses throughout.

## 117. A teacher that explores while hungry (2026-12-19, done: X0U3 is the next teacher)

**Question.** As exp113–115 scored it, the explorer's pupil PU senses no plate once all its plates have gone dark,
at any battery, and explores; its teacher U3, hungry, walks to the nearest dark plate and lies down there to wait. PU
beats U3 by 0.60 on average over the 20 cells (ten flats, k0 and k0.5), and exp116's first cells say the senses are
why. Does a teacher that does what PU does, as scored, do as well? If so, it is the teacher for the next pupil, which
then learns with the senses it is scored with.

**Setup.** The digest teacher (`runs/exp93-memory/champion.npz --teach`, as U3) with `--teach-explore 0`: its battery
is always above E, so it explores while no plate it holds is lit and a frontier is left, and it never senses dark
plates. With no frontier left (or enough plates known, below) it lies down where it is, and gets up for a plate its
memory holds lit. The arms:

- X0U3: `--teach-explore 0 --teach-explore-until 3`, with U3's stop at three plates. PU senses the plates it knows
  (`--plates-known`) and copied that stop above 0.8.
- X0: `--teach-explore 0`, which never stops.

Everything else is U3's (exp111, exp112) and PU's (exp113, exp115): all ten flats, k0 and k0.5, 2 hours, the 64
development arenas, nominal and robust. 40 runs, `runs/exp117/exp117-<arm>-<flat>-k<0|05>-s7200.{tsv,txt}`: X0U3 on
pc1 and X0 on the Mac, after exp116. Paired per arena against U3, W1 and the mean of the three PU seeds. A check
first: U3, run again at this commit in one cell (home, k0, all 64 arenas), must equal exp111's table to the digit.
The world's noise depends on how many episodes run together (`world2d.py:174`), so a run of fewer arenas differs: U3
on the first two home arenas alone gave −0.775 and −0.629 where exp111's table has −0.790 and −0.614.

**Expected** (nominal; "wins" and "loses" beyond twice the standard error; averages over the 20 cells):

- X0U3 beats U3 on average: 75 %.
- X0U3 within 0.3 of PU on average: 55 %.
- X0U3 beats U3 at home, k0, where PU gained most (+1.29): 80 %.
- X0 loses to X0U3 on average over the ten k0.5 cells: 75 %. In exp111 the explorer that never stopped (X8) lost to
  U3 at k0.5, by its blows.
- At k0, X0U3 beats U3 in neither flat 4 nor flat 5, where PU gained +0.25 and +0.04: 60 %.

Seen after these were written, before the runs: X0U3 on the same two home arenas alone (k0, nominal) scored +0.650
and +0.137, living the 2 hours with 16 and 15 meals at 3 chargers.

If X0U3 beats U3 and is near PU, it is the next teacher: exp118 distils its pupil, whose senses then match its
teacher's (distil records `dark_below` 0: none), and CMA-ES evolves that pupil. If X0U3 falls short of PU, the pupil
does something its teacher's rule lacks, and the per-arena tables and films should show what. If X0 beats X0U3,
stopping at three plates no longer pays once hunger no longer sends the robot to a dark plate.

**Actual.** All 40 runs (`runs/exp117`). Paired per arena, averaged over the ten flats, nominal, ± the standard
error; * beyond twice it:

| Known | X0U3 − U3 | X0U3 − PU | X0U3 − W1 | X0 − U3 | X0 − X0U3 |
|---|---|---|---|---|---|
| k0 | +0.53 ± 0.04* | −0.13 ± 0.04* | +0.84 ± 0.04* | −0.63 ± 0.03* | −1.17 ± 0.04* |
| k0.5 | +0.22 ± 0.03* | −0.32 ± 0.03* | +0.34 ± 0.03* | −1.17 ± 0.04* | −1.39 ± 0.04* |
| All 20 cells | +0.38 ± 0.02* | −0.22 ± 0.03* | +0.59 ± 0.03* | −0.90 ± 0.03* | −1.28 ± 0.03* |

Robust, the same signs: +0.26, −0.16, +0.44, −0.82 and −1.08 over the 20 cells. The check passed: U3 run again at
this commit (home, k0, all 64 arenas; `runs/chk117/U3-home-full.tsv`) equals exp111's table in all 128 rows.

![exp117: teachers that explore while hungry against U3 and the pupil PU](images/exp117-teachers-that-explore-while-hungry.png)

X0U3 beats U3 beyond twice the error in 14 of the 20 cells and loses in none. The other six are the three biggest
flats, 3, 4 and 5, at both k, where it is within the noise (−0.01 to +0.19). There, as a newcomer, it sees more of the
floor than U3 (40–60 % against 26–38 %) and finds more chargers, but dies sooner: it lives 45.0, 29.5 and 20.9
minutes against U3's 55.4, 51.5 and 45.0, and eats no more often (6.5, 4.3 and 3.1 meals against 5.0, 4.3 and 3.7).
In the other seven flats it lives longer than U3 (66–110 minutes against 61–91) and eats more (9.5–16.1 meals against
5.7–10.5). It strikes 2–5 times as often as U3 at k0 (8.5–11.5 blows against 1.8–5.0), as PU does (7.4–11.2), which
costs little: `--hit 1` prices a blow's weight at 0.1 of a battery, so the film's 9 blows below cost 0.13.

X0U3 loses to PU beyond twice the error in 10 of the 20 cells, 8 of them at k0.5, and beats it in none. At k0.5 PU
lives longer than X0U3 in all ten flats (by 2–16 minutes) and eats more, seeing about as much of the floor (37–81 %
against 33–83 %).

X0 loses to both U3 and X0U3 in all 20 cells. It lives 7.4–12.6 minutes, sees more of the floor than any other arm in
every cell (39–99 %) and strikes 9–26 times. Its meals equal the chargers it found (1.3–3.7, to 0.1): it eats once at
each and dies exploring before it eats at one again (a plate relights 600–1200 s after it is emptied, half its
refill). Exploring whenever no plate it knows is lit, at any battery, it walks till the battery is gone.

A film of X0U3 as a newcomer in flat 4, in the arena exp115 filmed (2000126; it scores as its table row, to the
digit): it docks 3 times in the first 15 minutes, finds all 4 chargers, docks 21 times in all, sleeps 6473 of the
7200 s and strikes 9 times (+2.85). There U3 docked 12 times at 2 chargers (−0.12), and PU-s2 died at 392 s
(−0.78). It is a good arena for X0U3: over all of flat 4's arenas it only equals U3 (+0.01 ± 0.09).

![exp117: the teacher X0U3, a newcomer in flat 4, 2 h, arena 2000126](https://raw.githubusercontent.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/master/films/exp117-teacher-X0U3-newcomer-flat4-2h-arena-2000126.gif)

- X0U3 beats U3 on average: yes, by 0.38 ± 0.02.
- X0U3 within 0.3 of PU on average: yes, −0.22 ± 0.03.
- X0U3 beats U3 at home, k0: yes, by 1.00 ± 0.17.
- X0 loses to X0U3 on average over the ten k0.5 cells: yes, by 1.39 ± 0.04.
- At k0, X0U3 beats U3 in neither flat 4 nor flat 5: yes, +0.01 ± 0.09 and −0.01 ± 0.07.

**Conclusion.** A teacher that explores at any battery until it knows three plates gains over U3 about two thirds of
what the pupil PU gained (+0.38 against +0.60): everywhere but the three biggest flats, where it dies exploring. So
exploring while hungry was most of PU's gain. The rest (0.22) is mostly at k0.5 (0.32 there, 0.13 at k0), where PU
lives longer and eats more without seeing more of the floor: the same unexplained extra as PUd's 0.25 over U3 there
(exp116), not exploring. The stop at three plates is what keeps the explorer alive: without it (X0) it eats once at
each charger and dies within 13 minutes. X0U3 is the next teacher; exp118 distils it, and exp119 looks for the
battery below which it had better stop exploring, for the big flats.

**Later: what the rest is** (2026-12-20; these tables and exp113–116's, nominal, all ten flats). Dying less and
harvesting more, not exploring more. A plate relights holding a quarter of a battery (half its reserve) 600–1200 s
after it is emptied, and lying drains 0.3–0.6 of a battery in that time: waiting on one or two plates starves a robot
slowly. At k0.5, 40 % of U3's robots die within the 2 hours; they found 1.5 chargers and lay asleep 86 % of their
lives, waiting below 0.8. 32 % of X0U3's die, and those that found fewer than three chargers were asleep 15 % of
theirs: exploring at any battery, they walk till it is gone. 26 % of PU's die, asleep 30 % of theirs: between the
two. PU's survivors eat as often as X0U3's (18.1 and 17.7 meals at 3.2 chargers) but take more (6.98 against 6.70
batteries) and end the 2 hours fuller (0.90 against 0.68). Of PU's 0.32 over X0U3 at k0.5, 0.13 is its fewer deaths
and 0.16 its survivors; of PUd's 0.25 over U3 there, 0.08 and 0.15 (its survivors end at 0.84 against U3's 0.63).
Why the pupils' survivors end fuller, the tables do not say. At k0, PU and X0U3 die as often (45 and 46 %), PU's dead
later (16.8 against 10.9 minutes).

**Later still: traces (plan, 2026-12-20).** To see where X0U3's survivors lose what PU's keep, `planner2d film` now
writes a trace of every decision (`--trace`, commit 5743b54): the battery, the offspring, lying and charging, and what
each plate holds (figures of traces: `python -m spider.trace_plot panels` for those over time, `map` for the tracks on
the flat's map; commit 27505f1). Eight traces, k0.5, nominal, each arena as score ran it: X0U3 and PU-s2 at home in
2000101, 2000110 (where X0U3 dies after one meal) and 2000118, and in flat 2 in 2000140. In each, PU-s2 lives and ends
at 0.89–0.95, X0U3 ends at 0.17–0.38 or dies. A full plate wastes its refill (0.75–1.5 batteries an hour), and lying
drains 1.8 an hour. Both brains' survivors eat at 3.2 chargers on average, so the gap is in how they use the plates they
find. Expected: X0U3 lets more refill go to waste at full plates than PU-s2 does (85 %); most of that extra is at plates
it has already eaten from, so it comes back to them too late rather than finding too few (55 %); X0U3 lies uncharged for
longer (55 %).

**Actual (traces).** All three hold, but the waste is not the gap. In the three arenas where both live, X0U3 wastes
2.51 against 2.44, 2.45 against 2.37 and 2.54 against 2.35 batteries (2000101, 2000118, flat 2). Nearly all of it, for
both, is the plate neither finds in the 2 hours (2.34–2.37 each); X0U3's extra (0.08, 0.08 and 0.19) is all at plates
after its first meal there, where PU-s2 wastes nothing. X0U3 lies uncharged longer: 5878 against 5712, 6030 against
5927 and 5812 against 5625 s.

What the traces show instead: between rounds both lie on the plate they emptied last, facing its tag. PU-s2 lies on
until that plate relights, in all 15 of its later rounds, charges there and only then gets up for the other two, lit
by then: a round every 22 minutes, 18 meals, its battery filled and the rest put into offspring. The teacher gets up as
soon as its memory holds another plate lit (`fast_reflex.teach`): in 12 of X0U3's 15 rounds that is 0.1–2.2 minutes
before its own plate relights, and it eats at the other two only, leaving that one to the next round (a round every
20 minutes). After the first round its battery dips to 0.04–0.16 before a round and gets to 0.84–1 after one, PU-s2's
to 0.43–0.48 and 1, and the difference waits in X0U3's plates: at the end they hold 1.43–1.47 batteries, PU-s2's
0.69–0.74. That is 81–92 % of the gaps in what the two take (0.83, 0.77 and 0.95), X0U3's extra waste the rest. The
energy fitness counts a charge in the battery, not one waiting in a plate: with what is left in the plates added, X0U3
is ahead by 0.07 in 2000101 and by 0.23 in flat 2, behind by 0.12 in 2000118. In 2000110 X0U3 dies exploring at 406 s
after one meal; PU-s2 lives.

In flat 2's arena both lie touching on one plate for most of their touching (2174 of X0U3's 2274 s, 2419 of PU-s2's
2564 s), which costs each about 2.2–2.4 there: that plate's centre is 0.32 m from a post's edge, the robot's radius
0.28 m.

![Traces of X0U3 and PU-s2 in three arenas: battery, offspring, and each plate's fill (dotted while dark)](images/exp117-traces-X0U3-and-PU-s2.png)

**Conclusion (traces).** The pupil learnt to wait on its plate until it relights, which its teachers' rule does not do
(the same for U3 and X0U3): so it eats at all its plates each round and its battery stays full. In these arenas, most
of what that gains by the end of the 2 hours is reserve (X0U3 runs lower, the difference in its plates); X0U3 loses
only its extra waste (0.08–0.19 in 2 hours) for good. Neither brain finds the fourth plate there, which wastes 2.3–2.4
batteries in each: the most left to gain by exploring further.

**Rescore (plan, 2026-12-20).** `planner2d score` now also reports what the plates lose while full (`wasted`, and
`wasted_before`, the part before the robot first charged at that plate) and hold at the end (`left`; commit bfc110d):
what they held at the start and their refill is what was taken, wasted and left. X0U3, U3 and PU-s1, s2 and s3
rescored with them at k0.5 at home and in flats 2, 4 and 5 (the fitness comes out as before). Expected: PU's survivors'
gain over X0U3's survivors in fitness + left is under half their gain in fitness (75 %), and over U3's survivors too
(60 %); X0U3 wastes under 0.2 a battery more than PU after its first meal at a plate, on average (80 %); for every
brain, most of the waste is before its first meal at a plate (90 %).

**Rescore (actual).** X0U3, U3 and PU-s1, s2 and s3 (`runs/waste`). PU-s1's four came in after this was first written
with s2 and s3 alone: the numbers below have all three seeds (those with two end the next paragraph). Every arena's
fitness comes out as in the first scores, but for 4 of PU-s1's 512, all where the robot dies, which move by up to 0.06.
The survivors, paired per arena where both live the 2 hours, pooled over the four flats and the three seeds,
nominal, ± the standard error ("touching" is what touching and blows cost):

| PU − | arenas | fitness | fitness + left | taken | left | wasted | spent | touching |
|---|---|---|---|---|---|---|---|---|
| X0U3 | 453 | +0.39 ± 0.04 | −0.10 ± 0.04 | +0.34 ± 0.03 | −0.48 ± 0.01 | +0.15 ± 0.02 | −0.12 ± 0.01 | +0.07 ± 0.03 |
| U3 | 388 | +0.62 ± 0.05 | +0.11 ± 0.05 | +0.73 ± 0.05 | −0.51 ± 0.01 | −0.22 ± 0.04 | 0.00 ± 0.02 | +0.12 ± 0.03 |

What the plates held at the start and their refill is what was taken, wasted and left, and the fitness is what was taken
less what was spent and what touching cost. So for a robot that lives the 2 hours, fitness + left is the plates' start
and refill less what was wasted, spent and paid for touching: energy moved from the plates to the battery does not
change it, and only what is lost for good lowers it. PU's survivors leave 0.48 less in the plates than X0U3's, and their
plates waste 0.15 more (all after the first meal at a plate: 0.14 ± 0.01 after it, 0.00 ± 0.02 before), so they take
0.34 more. Their whole gain in fitness is the plates' store: counting what is still in the plates, X0U3's survivors are
0.10 ± 0.04 ahead (of PU-s1's by 0.02 ± 0.06, of PU-s2's by 0.04 ± 0.06, of PU-s3's by 0.24 ± 0.08). Over U3, PU's
survivors find their plates sooner (0.36 ± 0.04 less wasted before the first meal at a plate) but lose 0.14 ± 0.01 more
after it and pay 0.12 more for touching: +0.11 ± 0.05 in fitness + left. Robust, the same: PU − X0U3 +0.15 ± 0.06 in
fitness and −0.31 ± 0.05 in fitness + left; PU − U3 +0.37 ± 0.06 and −0.12 ± 0.05. With s2 and s3 alone, as first
written, X0U3's survivors were 0.14 ± 0.05 ahead in fitness + left, and PU's 0.07 ± 0.06 ahead of U3's.

- PU's survivors' gain over X0U3's in fitness + left is under half their gain in fitness: yes, −0.10 ± 0.04 against
  their gain of 0.39 ± 0.04 (75 %).
- The same over U3: yes, +0.11 ± 0.05 against 0.62 ± 0.05 (60 %).
- X0U3 wastes under 0.2 more than PU after its first meal at a plate: yes, it wastes 0.14 ± 0.01 less where both live,
  and as much over all arenas (+0.03 ± 0.05) (80 %).
- For every brain, most of the waste is before its first meal at a plate: yes, 73–80 % of it over all arenas and
  85–94 % over the survivors (90 %).

![The rescore: PU's survivors' gains over X0U3 and U3 in fitness and in fitness + left, and where the plates' energy goes](images/exp117-rescore.png)

**Conclusion (rescore).** Within 2 hours the energy score pays a brain for emptying the plates' store, which a robot
that lives on would eat later anyway. For a survivor, fitness + left counts only what is lost for good: by it PU's
waiting gains nothing over X0U3, as PU's survivors lose more to full plates after their first meal and to touching.
PX's gain over X0U3 may be the same; its tables (exp118) are older than these stats, so it is rescored as here (exp118,
below). exp120's and exp122's tables have them, so their Actuals give fitness + left beside the fitness. Plain
fitness + left cannot be the score: after a robot dies its plates refill, so dying would pay. What to train and judge
by instead is [issue 54](https://github.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/issues/54).

## 118. A pupil of the teacher that explores while hungry (2026-12-19, done: it beats its teacher and PU)

**Question.** exp117's first cells say the teacher that explores at any battery until it knows three plates (X0U3)
gains over U3 nearly as much as the pupil PU did. Its pupil learns with the senses it is scored with: it never senses
dark plates, as its teacher. Does it copy its teacher, as PU, given the senses it learnt with, copied U3 (exp116)? If
so, it does what PU does, without the mismatch.

**Setup.** DAgger as exp113 (8 rounds of 64 episodes in the training flats, the teacher's share halving from 1, 40
epochs, 16 held-out episodes; 2 hours, `--know-chargers 0.5`; from exp93's CMA-ES champion grown with
`--plates-known`), with X0U3 as the teacher: `--teach-explore 0 --teach-explore-until 3`. distil records `dark_below`
0, so the pupil PX senses no dark plates in the distil, the scores and any evolution, like its teacher. Seeds 1 and 3
on pc1, 2 on the Mac: `runs/exp118-PX-sS`. Each champion (its best round test) is scored as exp116 and exp117: all
ten flats, k0 and k0.5, 2 hours, the 64 development arenas, nominal and robust. 60 runs,
`runs/exp118/exp118-PX-sS-<flat>-k<0|05>-s7200.{tsv,txt}`. Paired per arena against X0U3 (exp117), the mean of the
three PU seeds (exp113, exp115) and U3 (exp111, exp112).

Seen before this plan:

- exp117's X0U3 in 8 of the 20 cells (home and flats 1–3, k0 and k0.5; nominal): it beats U3 by 0.50 ± 0.04 on
  average and loses to PU by 0.22 ± 0.05. It sees as much of the floor as PU (59–89 % against 58–81 %) and strikes
  about as often.
- exp116 in 5 cells, all three seeds: PU with the senses it learnt with is within 0.07 ± 0.05 of U3 on average.

**Expected** (nominal, the seeds' mean, averages over the 20 cells; "wins" and "loses" beyond twice the standard
error):

- PX within 0.3 of X0U3 on average: 75 %.
- PX beats U3 on average: 80 %.
- PX within 0.3 of PU on average: 60 %.
- PX beats X0U3 on average: 20 %.
- PX beats U3 at home, k0, in every seed: 80 %.

If PX copies X0U3, the explorer has a pupil whose senses are the same when it learns, is scored and evolves, and
CMA-ES evolves it next (as exp114, on pc2 once exp114 ends). If it falls short of X0U3, the network misses some of the
rule, and its fits and films show what. If it beats X0U3 by much, look for another difference between the senses of
the teacher and of the pupil before trusting the gain.

**Actual.** All 60 runs (`runs/exp118`; the distils `runs/exp118-PX-s{1,2,3}`). The seeds' mean, paired per arena,
averaged over the ten flats, nominal, ± the standard error; * beyond twice it:

| Known | PX − X0U3 | PX − U3 | PX − PU | X0U3 − U3 (exp117) |
|---|---|---|---|---|
| k0 | +0.27 ± 0.04* | +0.81 ± 0.04* | +0.15 ± 0.03* | +0.53 ± 0.04* |
| k0.5 | +0.39 ± 0.03* | +0.61 ± 0.04* | +0.07 ± 0.02* | +0.22 ± 0.03* |
| All 20 cells | +0.33 ± 0.03* | +0.71 ± 0.03* | +0.11 ± 0.02* | +0.38 ± 0.02* |

Robust, the same signs: +0.28, +0.54, +0.12 and +0.26 over the 20 cells. Each seed beats X0U3 on its own: s1 by +0.40,
s2 by +0.33 and s3 by +0.27 (± 0.03 each).

![exp118: the pupil PX against its teacher X0U3, U3 and PU](images/exp118-pupil-of-the-teacher-that-explores-while-hungry.png)

The pupil beats its teacher, as PU beat U3 (exp113). PX beats X0U3 beyond twice the error in 14 of the 20 cells (9 of
the 10 at k0.5) and loses in none. At k0.5 it lives longer than X0U3 in all ten flats, by 3–16 minutes, and eats more
(e.g. 17.1 meals against 15.8 at home), at as many chargers (2.2–3.2 against 1.9–3.2) and seeing as much of the floor.
PX also beats PU, the best brain till now, by 0.11: in 5 of the 20 cells beyond twice the error, losing in none. Like
its teacher, it gains nothing in the biggest flats as a newcomer: at k0 in flats 4 and 5 it is within the noise of U3
(+0.17 ± 0.09 and +0.06 ± 0.06) and dies sooner (34.1 and 21.3 minutes against U3's 51.5 and 45.0).

- PX within 0.3 of X0U3 on average: no, it is 0.33 ± 0.03 above, one standard error past (75 %).
- PX beats U3 on average: yes, +0.71 ± 0.03 (80 %).
- PX within 0.3 of PU on average: yes, +0.11 ± 0.02 (60 %).
- PX beats X0U3 on average: yes (20 %).
- PX beats U3 at home, k0, in every seed: yes, +1.41, +1.32 and +1.43, each beyond twice the error (80 %).

The plan said to look, before trusting a big gain, for another difference between the senses of the teacher and of the
pupil. There is none to find in the settings: distil recorded `dark_below` 0 (neither senses dark plates) and the same
flags as the teacher's. The likeliest cause is PU's: it lies on the plate it emptied until the plate relights (exp117's
traces), and the rescore (exp117, above) finds that PU's gain over X0U3 is all from the store X0U3 leaves in its
plates. A trace of PX-s1 in exp120's check arena (`runs/trace/trace-PX-s1-home-a2000118.csv`) cannot show it: that arena
is one of PX's losses. PX starts 0.7 m from plate 3, facing away, eats at plates 2 and 0 by 204 s, then explores on a
full battery through the bedroom and the bathroom and takes 12 blows; at 504 s, with 0.10 left, it heads east across the
living room and dies 0.32 m short of plate 3 at 536 s (fitness −0.98, as in its score; X0U3 and PU-s2 live the 2 hours
there). Over all its arenas (three seeds, 20 cells, nominal) PX lives the 2 hours more often than any brain before it:
58 % of them at k0 (X0U3 54 %, PU 55 %, U3 26 %) and 75 % at k0.5 (68 %, 74 %, 60 %); its survivors score 0.29 more than
X0U3's at both and eat 0.5 meals more (17.8 against 17.3 at k0). They lie as long (6540–6560 s of the 7200) and as often
(13.6–14.1 times) as X0U3's and PU's, but those means cannot tell waiting on a plate from lying down at the next one. PX
is the best brain so far: CMA-ES evolves it next (as exp114, once pc2 is free), and exp120's W tries the waiting in the
teacher itself.

![PX-s1 at home in arena 2000118: it eats at plates 2 and 0, explores the bedroom and the bathroom and dies 0.32 m short of plate 3](images/exp118-trace-PX-s1-home-2000118.png)

**Rescore (plan, 2026-12-20).** exp117's rescore finds PU's gain over X0U3 all from the plates' store. PX-s1, s2 and
s3 are rescored as there (k0.5, home and flats 2, 4 and 5; `runs/waste`, on pc2), paired per arena with X0U3 and with
PU-s2 and s3 where both live the 2 hours. Expected (nominal, the seeds pooled): PX's survivors' gain over X0U3's in
fitness + left is under half their gain in fitness (70 %); PX's survivors beat X0U3's in fitness + left (20 %); PX's
survivors are within 0.15 of PU's in fitness + left (60 %).

**Rescore (actual).** PX-s1, s2 and s3 (`runs/waste`, on pc2), paired with X0U3, U3 and PU-s1, s2 and s3 as in exp117's
rescore (PU-s1's came in after this was first written with s2 and s3 alone; the numbers with two follow the table).
PX-s1's and s3's fitness comes out as in their first scores (on pc1) in every arena. PX-s2's, first scored on the Mac,
comes out the same in 505 of its 512: the Mac's ARM and pc2's x86 round differently, which moves 4 arenas by under 0.001
and 3 robust ones, where the robot dies, by up to 0.17 (nominal, one arena by 0.0004). The survivors, paired per arena
where both live the 2 hours, pooled over the four flats and the seeds, nominal, ± the standard error:

| PX − | arenas | fitness | fitness + left | taken | left | wasted | spent | touching |
|---|---|---|---|---|---|---|---|---|
| X0U3 | 452 | +0.46 ± 0.04 | −0.04 ± 0.04 | +0.39 ± 0.03 | −0.50 ± 0.01 | +0.11 ± 0.02 | −0.09 ± 0.01 | +0.02 ± 0.03 |
| PU | 1442 | +0.08 ± 0.02 | +0.07 ± 0.02 | +0.05 ± 0.02 | −0.01 ± 0.00 | −0.03 ± 0.01 | +0.04 ± 0.01 | −0.07 ± 0.02 |
| U3 | 385 | +0.74 ± 0.05 | +0.21 ± 0.05 | +0.80 ± 0.05 | −0.53 ± 0.01 | −0.28 ± 0.05 | +0.03 ± 0.02 | +0.04 ± 0.03 |

PX's survivors leave 0.50 less in the plates than X0U3's, and their plates waste 0.11 more, all of it after the first
meal at a plate (0.14 ± 0.01 after it), so they take 0.39 more. As with PU, their whole gain in fitness over X0U3 is the
plates' store: counting what is left, X0U3's survivors are 0.04 ± 0.04 ahead (per arena, the seeds' mean, 0.05 ± 0.05).
Over PU the gain is not the store: PX's survivors leave about as much in the plates and pay 0.07 ± 0.02 less for
touching, so they are ahead by both scores, 0.08 ± 0.02 in fitness and 0.07 ± 0.02 in fitness + left. But the pairs
share arenas: per arena (the seeds' mean) the gain is 0.06 and 0.05 ± 0.04, and by seed in fitness + left s1
+0.12 ± 0.04, s2 +0.04 ± 0.04 and s3 +0.03 ± 0.04. Robust: PX − X0U3 +0.29 ± 0.05 in fitness and −0.18 ± 0.05 in
fitness + left; PX − PU +0.12 ± 0.03 in both (per arena +0.15 and +0.14 ± 0.05); PX − U3 +0.51 ± 0.05 and +0.01 ± 0.05.
With PU-s2 and s3 alone, as first written, PX − PU was +0.12 ± 0.03 in both nominal (per arena +0.11 and +0.10 ± 0.04)
and +0.21 and +0.20 ± 0.04 robust: PU-s1, the best of PU's seeds in these four flats, takes about half of that away.

The pairing leaves out the arenas where only one of the two lives, and there PX is ahead of X0U3. Each seed lives the 2
hours in 179 or 180 of the 256 arenas (X0U3 in 163, PU-s1 in 185, PU-s2 and s3 in 176 each, U3 in 138): it lives where
X0U3 dies in 25–31 arenas, and X0U3 where it dies in 9–14. Against PU it is about even (13–24 arenas either way).

- PX's survivors' gain over X0U3's in fitness + left is under half their gain in fitness: yes, −0.04 ± 0.04 against
  +0.46 ± 0.04 (70 %).
- PX's survivors beat X0U3's in fitness + left: no, −0.04 ± 0.04 (20 %).
- PX's survivors are within 0.15 of PU's in fitness + left: yes, 0.07 ± 0.02 above them (60 %).

![The rescore of PX: its survivors' gains over X0U3 and PU in fitness and in fitness + left, where the plates' energy goes, and who lives the 2 hours](images/exp118-rescore.png)

**Conclusion (rescore).** As with PU, what PX's survivors gain over its teacher's is the plates' store: by
fitness + left, X0U3's survivors are as good. What the store does not explain is that PX lives the 2 hours more often
than X0U3 (180 arenas of 256 against 163). Over PU, PX's gain is the same by both scores, as it pays less for touching,
but small: 0.07 ± 0.02 in fitness + left (per arena 0.05 ± 0.04), as in its fitness at k0.5 over all ten flats
(+0.07 ± 0.02, above). So PX stays the best brain, by less than its fitness says: under 0.1 over PU, not 0.46 over its
teacher. How to stop paying a brain for emptying the store is
[issue 54](https://github.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/issues/54).

## 119. How low a battery the explorer explores on (2026-12-20, done: waiting pays at no battery)

**Question.** X0U3 (exp117) explores at any battery until it knows three plates, and beats U3, which explores only
above 0.8 and below walks to a dark plate it knows to wait there, by 0.38 on average over the 20 cells. At k0 in the
two biggest flats, 4 and 5, it gains nothing: it lives 29.5 and 20.9 minutes there against U3's 51.5 and 45.0, and
eats as often (4.3 and 3.1 meals against 4.3 and 3.7). Is there a battery between 0 and 0.8 below which the explorer
had better stop and wait, keeping X0U3's gain in the small flats and U3's lives in the big ones?

**Setup.** The digest teacher as X0U3 (`runs/exp93-memory/champion.npz --teach --teach-explore-until 3`) with
`--teach-explore E` for E = 0.2, 0.4 and 0.6: the arms X2U3, X4U3 and X6U3 (X0U3 is E = 0, U3 is E = 0.8). Above E
it explores as X0U3; below E, with no plate it knows lit, its senses show the plates its memory holds dark, so it walks
to the nearest and lies down there till it relights, as U3 does below 0.8. Lying drains 0.3 of treading in place
(`forage2d.LYING_DRAIN`), so a full battery lasts 2000 s lying, and a plate relights 600–1200 s after it is emptied,
holding a quarter of a battery (this plan first said 1200–2400 s, the whole refill; the predictions were made with
that): E = 0.2 leaves 400 s of waiting, 0.6 leaves 1200 s. Everything else is exp117's: all ten flats, k0 and k0.5,
2 hours, the 64 development arenas, nominal and robust. 60 runs on the Mac, after exp118's:
`runs/exp119/exp119-<arm>-<flat>-k<0|05>-s7200.{tsv,txt}`. Paired per arena against X0U3 (exp117), U3 (exp111,
exp112) and the mean of PU's three seeds (exp113, exp115).

Seen before this plan: all of exp117's X0U3 and 11 of X0's 20 cells (exp117), nothing of these arms.

**Expected** (nominal; "wins" and "loses" beyond twice the standard error; averages over the 20 cells):

- Every arm beats U3 on average: 80 %.
- Some arm beats X0U3 on average: 40 %.
- The best of X0U3, X2U3, X4U3 and X6U3 on average: X0U3 35 %, X2U3 35 %, X4U3 20 %, X6U3 10 %.
- At k0, X6U3 lives longer than X0U3 in both flat 4 and flat 5: 85 %.
- At k0, some arm beats both X0U3 and U3 in flat 4 or in flat 5: 45 %.

If an arm beats X0U3, it is the next teacher, and exp118's distil runs again with it (distil records `dark_below` E,
so its pupil senses the dark plates when hungry, as its teacher). If none does, waiting on a dark plate pays at no
battery, X0U3 stays the teacher, and what it loses in the big flats needs a rule that knows the way back to a plate.

**Actual.** All 60 runs (`runs/exp119`). Paired per arena against X0U3 (exp117), U3 (exp111, exp112) and the mean of
PU's three seeds (exp113, exp115), averaged over the ten flats, nominal, ± the standard error; * beyond twice it:

| Arm (E) | − X0U3, k0 | − X0U3, k0.5 | − X0U3 | − U3 | − PU |
|---|---|---|---|---|---|
| X0U3 (0) | — | — | — | +0.38 ± 0.02* | −0.22 ± 0.03* |
| X2U3 (0.2) | −0.01 ± 0.02 | +0.00 ± 0.00 | −0.00 ± 0.01 | +0.37 ± 0.02* | −0.23 ± 0.03* |
| X4U3 (0.4) | −0.12 ± 0.03* | −0.04 ± 0.01* | −0.08 ± 0.01* | +0.29 ± 0.02* | −0.30 ± 0.03* |
| X6U3 (0.6) | −0.29 ± 0.03* | −0.12 ± 0.02* | −0.21 ± 0.02* | +0.17 ± 0.02* | −0.43 ± 0.03* |

Robust, the same: X2U3 ties X0U3 (+0.00 ± 0.01), X4U3 and X6U3 lose to it by 0.06 ± 0.02 and 0.14 ± 0.02; against
U3 the four arms gain 0.26, 0.26, 0.20 and 0.12, against PU they lose 0.16, 0.16, 0.22 and 0.30.

![exp119: the explorer that stops exploring below a battery E, against U3, by flat at k0, and its life](images/exp119-the-battery-the-explorer-explores-down-to.png)

The higher the battery it stops exploring at, the worse. E = 0.2 changes nothing (X2U3 − X0U3 is −0.002 ± 0.008; it
wins 2 cells by 0.01 and loses none); E = 0.4 loses 4 cells and E = 0.6 loses 10, 6 of them at k0; neither wins one.
Stopping sooner, it finds fewer chargers and eats less, and in the seven smallest flats at k0 it lives 4–26 minutes
less: at home X6U3 finds 2.0 chargers, eats 8.7 times and lives 70.8 minutes, X0U3 2.8, 13.0 and 88.4, U3 1.5, 6.7
and 68.6. It strikes less (5.3 blows against 9.5), which costs little (exp117).

In the two biggest flats at k0 waiting buys life, not food. X6U3 lives 10.6 ± 4.9 minutes longer than X0U3 in flat 4
and 14.4 ± 4.6 in flat 5 (40.1 and 35.4 minutes against 29.5 and 20.9; still 11.4 ± 2.1 and 9.7 ± 2.6 less than U3),
but eats no more (3.9 and 3.3 meals against 4.3 and 3.1) and scores the same: +0.01 ± 0.08 and +0.06 ± 0.06 over
X0U3, +0.02 ± 0.05 and +0.06 ± 0.05 over U3. No arm beats X0U3 or U3 there beyond twice the error (the closest is
X4U3 in flat 4: +0.06 ± 0.04 over X0U3 and +0.07 ± 0.08 over U3). Robust, X2U3 and X4U3 beat X0U3 in both flats at
k0 (by 0.02–0.10) but not U3 (−0.01 to +0.06).

By fitness + left (exp117's rescore; k0.5 at home and in flats 2, 4 and 5, paired per arena where both live the 2
hours), the order holds: X6U3 − X0U3 is −0.073 ± 0.030 over 147 arenas against −0.080 ± 0.032 by fitness (it wastes
0.11 ± 0.04 more of the plates' store; robust −0.053 ± 0.029 and −0.057 ± 0.031), and X4U3 − X0U3 is +0.000 ± 0.002
over 154. 17 of X2U3's 20 tables were made before the scorer wrote the plates' columns, so it is not in this check.

- Every arm beats U3 on average: yes, by 0.37, 0.29 and 0.17.
- Some arm beats X0U3 on average: no. X2U3 ties it; X4U3 and X6U3 lose.
- The best of the four on average: X0U3 and X2U3, tied, which I gave 35 % each; X4U3 and X6U3 lose to both.
- At k0, X6U3 lives longer than X0U3 in both flat 4 and flat 5: yes, by 10.6 ± 4.9 and 14.4 ± 4.6 minutes.
- At k0, some arm beats both X0U3 and U3 in flat 4 or in flat 5: no; none beats either.

**Conclusion.** Waiting on a dark plate pays at no battery: the explorer had better explore until it knows three plates,
however hungry. Stopping at 0.2 changes nothing; at 0.4 and 0.6 it finds fewer plates and loses on average. Only in the
two biggest flats at k0 does stopping at 0.6 buy life (10–14 minutes), and no more meals. X0U3 stays the teacher. What
it loses in the big flats needs a rule that knows the way back to a plate (exp120, exp122). A newcomer there finds too
few plates to wait on (X0U3 finds 1.7 and 1.3 chargers at k0 in flats 4 and 5, 2.4–3.1 in the seven smallest), so where
it explores may matter more there than when it stops
([issue 53](https://github.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/issues/53)).

## 120. A teacher that waits on its plate and looks for the fourth (2026-12-20, done: waiting pays, exploring fed loses)

**Question.** exp117's traces show where the pupil PU gains over its teacher X0U3. Between rounds PU lies on the plate
it emptied last until that plate relights, so each round it eats at all three plates it knows; X0U3 gets up as soon as
its memory holds another plate lit, 0.1–2.2 minutes too early, and eats at two. Neither finds the fourth plate there,
which wastes 2.3–2.4 batteries in 2 hours. Does a teacher that waits as PU does (W) gain what PU gains? Does one that,
fed, goes on exploring until it knows four plates (F) find the fourth, and does that pay?

**Setup.** X0U3 (`runs/exp93-memory/champion.npz --teach --teach-explore 0 --teach-explore-until 3`) with two new
rules (`fast_reflex.teach`, commit 2333606):

- W, `--teach-wait 0.3`: on a plate that has charged it since it lay down, it gets up only at the moment the charge
  stops, for a plate its memory holds lit (or, with F, to explore); after that it lies on until the plate relights and
  charges it again, unless its battery falls to 0.3.
- F, `--teach-explore-fed B --teach-explore-fed-until 4`: with no plate it knows lit, it explores while its battery is
  above B and it knows fewer than four plates, as X0U3 does at any battery below three; then it lies down where it is.

The arms: X0U3W (W), X0U3WF8 (W and F with B = 0.8) and X0U3WF5 (W and F with B = 0.5). Everything else as
exp117–119: all ten flats, k0 and k0.5, 2 hours, the 64 development arenas, nominal and robust. 60 runs on pc2's spare
threads, pc1 and the Mac, after the runs queued there: `runs/exp120/exp120-<arm>-<flat>-k<0|05>-s7200.{tsv,txt}`.
Paired per arena against X0U3 (exp117) and the mean of PU's three seeds (exp113, exp115).

Seen before this plan: one arena, home 2000118 at k0.5, nominal, run alone rather than in its batch of 64 (so not
quite as score runs it; issue #52), with `film --trace` (the figures by `spider.trace_plot`):

- X0U3 scores −0.30 with 13 meals, X0U3W 0.31 with 18. X0U3W eats at all three plates each round: its battery is
  0.43–0.48 as a round starts and 0.99–1 after it, X0U3's 0.11–0.31 and 0.72–0.76.
- X0U3WF8 scores −0.36 with 13 meals. F explores once, for 63 s after the first round (the battery 0.99 to 0.80), from
  plate 0 in the hall into the bathroom and the hall's far end, and it lies down there, not on a plate. From then on
  it gets to its plates one at a time, as its memory guesses them lit, with 0.02–0.39 left; after a meal its battery
  falls to 0.3 before the plate relights, so it stops waiting, the rounds never come together again, and its battery
  never gets above 0.8 again.
- None of the three finds the fourth plate, 0.7 m east of the start on the living room's east wall: they walk west to
  the two plates they know and never come back. Exploring goes to the nearest 0.4 m block of floor less than half
  looked at (`fast_reflex.step`), and from the hall that is not the living room's east side.

![The three teachers' tracks at home in arena 2000118: the fourth plate (3) is never found](images/exp120-check-map.png)

![The three teachers' battery, offspring and plates in arena 2000118](images/exp120-check-traces.png)

**Expected** (nominal; averages over the 20 cells; "beats" beyond twice the standard error):

- X0U3W beats X0U3 on average: 85 %.
- X0U3W within 0.2 of PU on average, or above it: 65 %.
- X0U3W beats PU on average: 30 %.
- X0U3WF8 beats X0U3W on average: 15 %.
- X0U3WF5 beats X0U3W on average: 25 %.
- X0U3WF5 eats at more chargers than X0U3W on average: 80 %.
- X0U3WF5 takes more blows than X0U3W on average: 70 %.

If X0U3W beats X0U3, it is the next teacher: exp118's distil runs again with it, and its pupil is scored as exp118's.
If an F arm also beats X0U3W, F goes into the teacher too. If F loses, exploring fed has to end on a plate (walking
back to one it knows to wait there) or look where plates can be (the walls the camera has not faced), not at the
nearest floor; that is the next rule to try.

**Actual.** All 60 runs (`runs/exp120`). Paired per arena against X0U3 (exp117), U3 (exp111, exp112) and the means of
PU's three seeds (exp113, exp115) and of PX's (exp118), averaged over the ten flats, nominal, ± the standard error; *
beyond twice it:

| Arm | − X0U3, k0 | − X0U3, k0.5 | − X0U3 | − U3 | − PU | − PX | − X0U3W |
|---|---|---|---|---|---|---|---|
| X0U3W | +0.13 ± 0.02* | +0.20 ± 0.02* | +0.17 ± 0.01* | +0.54 ± 0.03* | −0.06 ± 0.03 | −0.16 ± 0.03* | — |
| X0U3WF8 | −0.23 ± 0.05* | −0.22 ± 0.05* | −0.22 ± 0.04* | +0.15 ± 0.04* | −0.45 ± 0.04* | −0.56 ± 0.04* | −0.39 ± 0.04* |
| X0U3WF5 | −0.13 ± 0.06* | −0.19 ± 0.06* | −0.16 ± 0.04* | +0.22 ± 0.04* | −0.38 ± 0.04* | −0.49 ± 0.04* | −0.33 ± 0.04* |

Robust, the same: X0U3W beats X0U3 by 0.12 ± 0.02 and U3 by 0.38 ± 0.03, ties PU (−0.04 ± 0.03) and loses to PX by
0.16 ± 0.03; X0U3WF8 and X0U3WF5 lose to X0U3W by 0.30 ± 0.03 and 0.24 ± 0.04.

![exp120: the teachers that wait (W) and explore fed (F8, F5) against X0U3 by flat, their life at k0, and the survivors by fitness + left](images/exp120-waiting-and-exploring-fed.png)

X0U3W wins 13 of the 20 cells against X0U3 and loses none. Against PU it ties at k0 (+0.00 ± 0.05) and loses at k0.5
(−0.12 ± 0.04, one cell lost); against PX it loses 4 cells and wins none. Over X0U3 it eats 0.13 ± 0.06 more meals,
takes 0.61 ± 0.07 fewer blows and lives 1.2 ± 0.3 minutes longer. It is awake 1.1–1.4 minutes less and lies down 1.3–1.6
fewer times, so it spends 0.14–0.18 of a battery less, and it takes as much from the plates (−0.02 ± 0.03 at k0,
+0.01 ± 0.03 at k0.5).

Exploring fed finds more plates: both F arms eat at 0.23 ± 0.01 more chargers than X0U3W. X0U3WF8 eats as often
(+0.01 ± 0.09 meals) and lives nearly as long (2.1 ± 0.4 minutes less), but it takes 3.6 ± 0.2 more blows and touches
things 3.6 minutes (217 ± 16 s) longer; at k0 it takes 0.35 ± 0.04 more from the plates and spends 0.40 ± 0.03 more. It
loses 16 cells to X0U3W and wins none. X0U3WF5 dies sooner: it lives 27.6 ± 1.2 minutes less and eats 2.8 ± 0.2 fewer
meals; at k0 it lives 10–36 minutes less than X0U3W in every flat, about half as long in flats 4 and 5. It loses 9 cells
and wins none.

By fitness + left (exp117's rescore; k0.5 at home and in flats 2, 4 and 5, paired per arena where both live the 2
hours, PU's and PX's seeds averaged per arena; "touching" is what touching and blows cost):

| | arenas | fitness | fitness + left | taken | left | wasted | spent | touching |
|---|---|---|---|---|---|---|---|---|
| X0U3W − X0U3 | 163 | +0.27 ± 0.05 | +0.05 ± 0.04 | −0.08 ± 0.05 | −0.22 ± 0.03 | +0.29 ± 0.03 | −0.35 ± 0.02 | +0.01 ± 0.03 |
| X0U3W − PU | 166 | −0.14 ± 0.06 | +0.14 ± 0.06 | −0.41 ± 0.05 | +0.27 ± 0.03 | +0.14 ± 0.04 | −0.22 ± 0.02 | −0.06 ± 0.04 |
| X0U3W − PX | 166 | −0.19 ± 0.07 | +0.10 ± 0.06 | −0.45 ± 0.06 | +0.29 ± 0.03 | +0.16 ± 0.04 | −0.26 ± 0.02 | −0.00 ± 0.04 |
| X0U3WF8 − X0U3W | 161 | −0.50 ± 0.13 | −0.61 ± 0.12 | +0.62 ± 0.08 | −0.11 ± 0.04 | −0.51 ± 0.06 | +0.70 ± 0.04 | +0.42 ± 0.07 |
| X0U3WF5 − X0U3W | 85 | +0.79 ± 0.09 | +0.62 ± 0.08 | +1.41 ± 0.11 | −0.17 ± 0.05 | −1.23 ± 0.09 | +0.49 ± 0.04 | +0.13 ± 0.03 |

X0U3W's survivors take no more than X0U3's and spend 0.35 less, lying on a plate rather than walking; but their plates
lose 0.29 more of their refill while full, all of it after the robot's first meal there (+0.28 ± 0.03 after,
+0.02 ± 0.02 before): while it waits on one plate, the plates it knows fill up. So by fitness + left X0U3W only ties
X0U3. The pupils go the other way: PU and PX take 0.41–0.45 more than X0U3W and leave 0.27–0.29 less in the plates, so
by fitness + left X0U3W is ahead of PU (+0.14 ± 0.06) and ties PX (+0.10 ± 0.06). The F arms' plates waste less only
before their first meal there (−0.51 ± 0.06 and −1.24 ± 0.09): they find plates sooner. Where X0U3WF8 lives, it takes
0.62 more, but it spends 0.70 more and pays 0.42 more for touching. X0U3WF5 lives in 87 of the 256 arenas, against
X0U3W's 171 (X0U3's 163, X0U3WF8's 161, PU's seeds' 176–185, PX's 179–180); in the 85 where both live it takes 1.41
more, a gain of 0.62 ± 0.08 in fitness + left. Those are the arenas where its exploring went well, so that is what
exploring fed can bring, not what it brings.

- X0U3W beats X0U3 on average: yes, by 0.17 ± 0.01 (85 %).
- X0U3W within 0.2 of PU on average, or above it: yes, −0.06 ± 0.03 (65 %).
- X0U3W beats PU on average: no, it ties it (30 %).
- X0U3WF8 beats X0U3W on average: no, it loses by 0.39 ± 0.04 (15 %).
- X0U3WF5 beats X0U3W on average: no, it loses by 0.33 ± 0.04 (25 %).
- X0U3WF5 eats at more chargers than X0U3W on average: yes, at 0.23 ± 0.01 more (80 %).
- X0U3WF5 takes more blows than X0U3W on average: yes, 2.36 ± 0.12 more (70 %).

**Conclusion.** Waiting on its plate makes a better teacher by fitness: X0U3W beats X0U3 by 0.17 (13 cells won, none
lost) and ties PU, as it lies rather than walks. By fitness + left it only ties X0U3, as the plates it knows overflow
while it waits, and it is ahead of PU and level with PX; which teacher is best by a score that does not pay for emptying
the plates is [issue 54](https://github.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/issues/54). By the plan's rule
W goes into the teacher: exp123 distils it with the memory's fault fixed (X0U3WK, exp122). Exploring fed, as tried here,
loses: both arms find more plates, but X0U3WF8 pays more for the walking and the blows than its plates give, and X0U3WF5
dies in half the arenas X0U3W lives through. Where X0U3WF5 lives, finding plates sooner gains 0.62 by fitness + left, so
exploring is worth it when the way back is safe: the next rules are going back to a plate as the battery falls (D,
exp122) and looking where plates can be, at the walls the camera has not faced
([issue 53](https://github.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/issues/53)).

## 121. A teacher that explores fed and goes back to a plate as it gets hungry (2026-12-20, withdrawn: see exp122)

**Question.** Knowing every plate is worth more than anything tried since exp111: U3 that knows all four plates from the
start (`--know-chargers 1`) beats U3 that knows half (k0.5) by 1.95 ± 0.16 at home and 1.66 ± 0.15 in flat 2, and by
0.44 ± 0.16 and 0.28 ± 0.15 in the big flats 4 and 5 (nominal, 64 arenas, `runs/exp111`). exp120's F explores while fed
to find the fourth plate, but in its check arena it lay down where its exploring ended, far from any plate, and its
rounds never came together again. Does F pay if, as its battery falls, it goes back to the nearest plate it knows and
waits there?

**Setup.** A new flag, `--dark-fed B N` (planner2d evolve, score, show and film; distil records it; commit c9b1030):
below battery B, once the memory knows N plates, the senses show the plates the memory holds dark, as `--dark-below`
does below its battery (exp116). With no plate it knows lit, the digest teacher then walks to the nearest plate it knows
and lies on it till it relights, rather than lying down where it is; a plate it knows lit still comes first. The arms
(D): X0U3WF8D, exp120's X0U3WF8 with `--dark-fed 0.8 3`, and X0U3WF5D, X0U3WF5 with `--dark-fed 0.5 3`. Above B, knowing
fewer than four plates and none lit, they explore; below B they go back to a plate. While they know fewer than three
plates, X0's exploring at any battery is unchanged. Everything else as exp120: all ten flats, k0 and k0.5, 2 hours, the
64 development arenas, nominal and robust. 40 runs, X0U3WF8D on the Mac and X0U3WF5D on pc1, after exp120's runs there:
`runs/exp121/exp121-<arm>-<flat>-k<0|05>-s7200.{tsv,txt}`. Paired per arena against exp120's arms and X0U3 (exp117).

Seen before this plan: exp120's check (above) and the ceiling; nothing of exp120's results or of these arms. Queued as
checks: WF5, WF5D and WF8D in exp120's check arena (home 2000118, k0.5, nominal; `runs/chk121`).

**Expected** (nominal; averages over the 20 cells; "beats" beyond twice the standard error):

- X0U3WF8D beats X0U3WF8: 75 %.
- X0U3WF5D beats X0U3WF5: 65 %.
- X0U3WF8D or X0U3WF5D beats X0U3W: 35 %.
- X0U3WF8D or X0U3WF5D beats X0U3: 70 %.
- X0U3WF8D eats at more chargers than X0U3W: 80 %.
- The best of X0U3W, X0U3WF8D and X0U3WF5D: X0U3W 55 %, X0U3WF8D 20 %, X0U3WF5D 25 %.

If a D arm beats X0U3W, it is the next teacher: distil runs as exp118 with it (recording `dark_fed`, so the pupil senses
as its teacher), and its pupil is scored as exp118's. If D beats F but not W, the fourth plate is found too seldom to
pay for the walking: exploring has to aim where plates can be (the walls the camera has not faced) rather than at the
nearest floor less than half looked at. If D does not beat F, the checks' traces show why.

**Checks (after the plan).** In exp120's check arena (home 2000118, k0.5, nominal; `film --trace`, `runs/chk121`) all
three die, while X0U3, X0U3W and X0U3WF8 live the 2 hours there:

| arm | died at | meals |
|---|---|---|
| X0U3WF5 | 1318 s | 3 |
| X0U3WF5D | 1249 s | 3 |
| X0U3WF8D | 2524 s | 5 |

Each eats at plates 1, 2 and 0 first; the charges stop at 88, 225 and 292 s, and the plates relight 1032, 1035 and 1131
s later. The memory holds a plate whose charge stopped dark for 889·e^0.3 = 1200 s (the exp93 champion's regrow and
growth, which the teacher uses): the longest a plate takes to relight (half of a refill of 1200–2400 s).

- WF5 explores fed down to 0.50 and lies down in the open at 452 s. It gets up at 1295 s, for plate 1, with 0.07 left,
  and dies 23 s later.
- WF5D: D sends it back to plate 2 at 489 s with 0.38. Lying costs 0.0005/s, so it is empty at 1249 s, 11 s before
  plate 2 relights. D cannot save F5: exploring down to 0.5 leaves too little to wait out a plate.
- WF8D shows a fault in the memory. D sends it back to plate 0 at 381 s (0.73), where it lies facing the tag till 1295
  s, when its memory guesses plate 1 relit. A plate is found dark when the robot is within 0.25 m of it, facing its
  tag, and has not seen the tag for 4 decisions (`fast_reflex.step`), and each finding started the wait again: so it
  left plate 0 holding it dark until 2495 s, 1200 s after it got up, though plate 0 relit at 1423 s. It eats at plate
  1 (to 0.41) and plate 2 (to 0.48); then D keeps it on plate 2, the plate nearest, till plate 0's guess. It gets up
  at 2499 s with 0.08 and dies 0.12 m short of plate 0 at 2524 s. WF8, which lay down in the open, held plate 0 dark
  only until 1492 s.
- W meets the same fault, more mildly: when it gets up from a plate it waited on (its battery at 0.3), its memory holds
  that plate dark for 1200 s from then, not from the charge's end.

![exp121's checks: the tracks of WF8, WF8D, WF5 and WF5D at home in arena 2000118](images/exp121-check-map.png)

![exp121's checks: battery, offspring and plates of WF8, WF8D, WF5 and WF5D](images/exp121-check-traces.png)

**Withdrawn.** None of the 40 runs ran: they were taken off the queues before any started. The memory's fix and the arms
without F5 are exp122.

## 122. The teachers with the memory's fault fixed (2026-12-20, done: K pays a little, D more; exploring still loses)

**Question.** exp121's checks found a fault in the memory: a plate found dark again started its wait for the plate to
relight again, so a robot that had lain by a plate held it dark for 1200 s after it left. With it fixed, does W gain,
does exploring fed (F8) pay, and does going back to a plate as the battery falls (D) pay?

**Setup.** A new flag, `--keep-relight` (K; planner2d evolve, score, show and film; distil records it; commits d15200a
and 97165a8): a plate found dark while the memory already holds it dark keeps the relight the memory expects; a charge
that stops still starts the wait from its end. Off by default, so every brain before scores as it did. As a plate
relights at most 1200 s after its charge stops, and the teacher's wait is 1200 s, with K the memory's guess is never
early (for a robot alone). The arms: X0U3WK (exp120's X0U3W with K), X0U3WF8K (exp120's X0U3WF8 with K) and X0U3WF8DK
(exp121's X0U3WF8D with K). F5 is dropped: exploring down to 0.5 leaves too little to wait out a plate, which K does not
change. Everything else as exp120: all ten flats, k0 and k0.5, 2 hours, the 64 development arenas, nominal and robust.
60 runs, X0U3WK on pc1, X0U3WF8K on the Mac and X0U3WF8DK on pc2, each after exp120's runs there:
`runs/exp122/exp122-<arm>-<flat>-k<0|05>-s7200.{tsv,txt}`. Paired per arena against exp120's arms, X0U3 (exp117) and
each other.

Seen before this plan: exp121's checks (above), and exp120's X0U3W in 4 of its 20 cells (home and flat 1, k0 and k0.5;
nominal, X0U3W − X0U3 +0.21 ± 0.03 and X0U3W − PU −0.07 ± 0.07). Queued as checks: X0U3WK, X0U3WF8K and X0U3WF8DK in
the check arena (`runs/chk121/chk121b-*`).

**Expected** (nominal; averages over the 20 cells; "beats" beyond twice the standard error):

- X0U3WK beats X0U3W: 50 %.
- X0U3WK loses to X0U3W: 5 %.
- X0U3WF8K beats X0U3WF8: 55 %.
- X0U3WF8DK beats X0U3WF8K: 60 %.
- X0U3WF8DK beats X0U3WK: 30 %.
- X0U3WF8DK eats at more chargers than X0U3WK: 75 %.
- In the check arena, X0U3WF8DK lives the 2 hours: 80 %.
- The best of the three: X0U3WK 55 %, X0U3WF8K 10 %, X0U3WF8DK 35 %.

If X0U3WK does not lose to X0U3W, K goes into every later teacher and pupil (and exp120's distil, if X0U3W beats X0U3,
runs with X0U3WK). If X0U3WF8DK beats X0U3WK, it is the next teacher: distil runs as exp118 with it (recording
`dark_fed` and `keep_relight`, so the pupil senses and remembers as its teacher). If X0U3WF8DK beats X0U3WF8K but not
X0U3WK, the fourth plate is found too seldom to pay for the walking: exploring has to aim where plates can be (the walls
the camera has not faced) rather than at the nearest floor less than half looked at. If it does not beat X0U3WF8K, the
checks' traces show why.

**Checks (after the plan).** In the check arena (`runs/chk121/chk121b-*`; X0U3 lives the 2 hours there with a
fitness of −0.27 and PU-s2 with +0.53, `runs/trace`):

| arm | lived | meals | fitness | touching |
|---|---|---|---|---|
| X0U3WK | 2 hours | 18 | +0.43 | 46 s |
| X0U3WF8K | 2 hours | 16 | −1.39 | 1023 s |
| X0U3WF8DK | 5208 s | 12 | −0.65 | 61 s |

K does what it should: after plate 2's charge stops at 1701 s, WF8DK goes on to plate 0 (lit since 1423 s) and eats
there at 1734 s, where WF8D waited on plate 2 and died. All three then eat at plates 1, 2 and 0 in rounds of
1220–1440 s and waste nothing at them. What is wasted is plate 3's 2.37 batteries (1.70 till WF8DK dies), 0.7 m east of
the start, which none of them finds, nor X0U3, PU-s2 or PX-s1. A round's three meals take what the plates refilled
(0.80–0.87 a battery an hour each), however full the battery, and pay for little more than the round's lying and
walking: so a battery starts each round about as low as it started the first.

- WK lies on the plate it emptied last until it relights, then eats at all three in about 200 s. It starts every round
  at 0.44–0.49 and ends it full, the rest going to the offspring (0.58 by the end).
- WF8K explores fed after its first round, from 0.99 down to 0.80, and lies down where that leaves it: in the bathroom
  against the toilet (0.27 m from its edge; the body's radius is 0.28 m), from 359 to 1292 s. That is 933 s of its
  1023 s touching. It starts every later round at 0.13–0.16.
- WF8DK spends as much exploring, and D takes it back to plate 0 (0.73 at 381 s). It starts its rounds at 0.13, 0.13
  and 0.06, and dies 0.55 m short of plate 1 at 5208 s.

Judged now:

- In the check arena, X0U3WF8DK lives the 2 hours: no, it dies at 5208 s, 2684 s later than WF8D (80 %).

The 60 runs are queued as planned. WF8K and WF8DK lie down where exploring fed stops, as exp120's WF8 does (the teacher
lies down where it stands when no plate it knows is lit), so WF8K − WF8 still measures K alone.

![exp122's checks: the tracks of WK, WF8K and WF8DK at home in arena 2000118](images/exp122-check-map.png)

![exp122's checks: battery, offspring and plates of WK, WF8K and WF8DK](images/exp122-check-traces.png)

**Actual (partial, 04:10 on 20.12: X0U3WK and X0U3WF8K done; X0U3WF8DK runs on pc2 till about 06:00).** As expected so
far: X0U3WK beats X0U3W, if by the least that counts, and X0U3WF8K beats X0U3WF8; the rest waits for X0U3WF8DK. Nominal,
paired per arena, averaged over the 20 cells (`spider.paired --cells`):

- X0U3WK − X0U3W: +0.02 ± 0.01 (k0 +0.02 ± 0.01, k0.5 +0.03 ± 0.01; won 3 cells, lost none); robust +0.01 ± 0.01. It
  eats 0.20 ± 0.04 more meals and 0.14 ± 0.03 more blows and lives 0.5 ± 0.3 min longer; it eats at no more chargers and
  touches no more (+1 ± 2 s).
- X0U3WK − X0U3: +0.19 ± 0.01 (won 15, lost 0); − PU: −0.03 ± 0.03; − PX: −0.14 ± 0.03 (lost 2).
- X0U3WF8K − X0U3WF8: +0.08 ± 0.02 (won 2, lost 0); robust +0.04 ± 0.02. It eats 0.53 ± 0.07 more meals, lives 0.9 ± 0.4
  min longer and touches 26 ± 13 s less.
- X0U3WF8K − X0U3WK: −0.34 ± 0.03 (lost 14 cells), about as exp120's WF8 − W (−0.39 ± 0.04).

Judged now:

- X0U3WK beats X0U3W: yes, by the least that counts, +0.02 ± 0.01 (50 %).
- X0U3WK loses to X0U3W: no (5 %).
- X0U3WF8K beats X0U3WF8: yes, +0.08 ± 0.02 (55 %).
- The best of the three is not X0U3WF8K (10 %): it loses to X0U3WK by 0.34.

So the memory's fault cost the teacher that waits little, as it would if W seldom finds a plate dark again before it
relights, and the one that explores fed more. By the plan's rule K goes into every later teacher and pupil, as exp123's
pupils of X0U3WK already have it. With K, exploring fed still loses to waiting by about as much as in exp120, so the
fault was not why F lost. X0U3WF8DK is judged when pc2 finishes.

Why none of them finds plate 3 in the check arena is in
[issue 53](https://github.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/issues/53), from their traces with
`SPIDER_FLAT=worlds/flat.json python -m spider.plate_sight SEED TRACE.csv ...` (when a trace could read each plate's
tag, echo its wall and look at the floor in front of it): the teachers stop exploring before they face its wall (at
three plates known, or with too little battery). Of the teachers, exp121's WF5 and WF5D come nearest, 2.13 m from its
tag at 452 s; of all the traces only PX-s1 reads it, in the last 10 s before it dies.

![exp122: K paired per arena by flat, WK − W and WF8K − WF8](images/exp122-k-paired.png)

**Actual (complete, 05:34 on 20.12).** Partly as expected: D pays the explorer, but exploring still loses to waiting, so
by the plan's rule exploring has to aim where plates can be. Worse than the plan knew, it does not even aim at the
floor: its frontier is the nearest of all the map's 0.4 m blocks less than half looked at, inside the flat or not
([issue 55](https://github.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/issues/55)). Nominal, paired per arena,
averaged over the 20 cells (`spider.paired --cells`):

- X0U3WF8DK − X0U3WF8K: +0.18 ± 0.03 (won 10 cells, lost none); robust +0.14 ± 0.03 (won 6). D takes it back to a plate
  as its battery falls, instead of lying down where exploring stops: it touches 164 ± 14 s less, eats 0.26 ± 0.06 more
  meals and takes 0.25 ± 0.12 fewer blows. It eats at no more chargers (+0.01 ± 0.01) and is awake as long (+4 ± 3 s).
- X0U3WF8DK − X0U3WK: −0.16 ± 0.03 (won 1, lost 9); robust −0.13 ± 0.03 (lost 7). It eats at 0.27 ± 0.01 more chargers
  and 0.61 ± 0.07 more meals, so it takes 0.38 ± 0.03 batteries more from the plates; but it is awake 182 ± 6 s longer
  and spends 0.43 ± 0.02 more. So its energy is −0.05 ± 0.02, its 0.87 ± 0.04 more hits cost 0.09 and its 26 ± 9 s more
  touching 0.03 (the figure's right), and it dies 105 ± 19 s sooner.
- X0U3WF8DK − X0U3: +0.03 ± 0.03 (won 3, lost 3).
- Per awake hour all three take as many blows (74–76); what differs is how long they are awake: X0U3WK 478 s on average,
  X0U3WF8K 656 s, X0U3WF8DK 660 s.
- Where exploring finds plates, it pays: at home and in flats 1 and 2, X0U3WF8DK eats at 0.30–0.64 more chargers than
  X0U3WK and ends 0.10–0.40 batteries richer. In flats 3, 4 and 5 it finds 0.02–0.11 more and ends 0.10–0.30 poorer; in
  flats 6 to 9, 0.13–0.38 more, and still ends poorer, by up to 0.23 (but in flat 9 at k0.5, +0.07).

Judged now:

- X0U3WF8DK beats X0U3WF8K: yes, +0.18 ± 0.03 (60 %).
- X0U3WF8DK beats X0U3WK: no, −0.16 ± 0.03 (30 %).
- X0U3WF8DK eats at more chargers than X0U3WK: yes, +0.27 ± 0.01 (75 %).
- The best of the three is X0U3WK (55 %): by 0.16 over X0U3WF8DK and 0.34 over X0U3WF8K.

By the plan's rule K goes into every later teacher (exp123's and exp124's have it), and the fourth plate is found too
seldom to pay for the walking. Where the explorer walks, map_diag's drawing of the teacher's last decision showed in
exp124's checks: the camera's rays pass through walls (without `--occlude`), so blocks behind a wall or inside a fixture
are never looked at, and the digest teacher never gives one up. With the nearest unlooked block at every awake second of
exp122's check traces (`runs/chk121/chk121b-*`) placed in `worlds/flat.json`: it lies outside the flat in 23 % of
X0U3WF8DK's awake seconds (22 % of X0U3WF8K's, 12 % of X0U3WK's), and inside a fixture (mostly the bath) or a wall in
another 5 % (11 % of X0U3WK's). The next step is a frontier of only the blocks the robot can reach, behind a flag (issue
55); then exploring aimed at the walls the camera has not faced ([issue
53](https://github.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/issues/53)).

![exp122 (20 cells): K, D and exploring paired per arena by flat; X0U3WF8DK − X0U3WK split into its parts](images/exp122-full.png)

**Lessons.**

- Read a rule's target from the code, not from its intent: the plan said "the nearest floor less than half looked at",
  while the code takes any block, beyond the walls too. Drawing the rule's target on the map (map_diag) showed it at
  once.
- Split a difference into its parts: the explorer's extra plates do pay (0.38 batteries), but walking to them costs more
  (0.43), so a frontier that wastes less walking may turn the sign.
- The memory's fault (K) cost the teachers little (+0.02 waiting, +0.08 exploring fed): the explorer's losses come from
  where it walks.

## 123. A pupil of the teacher that waits on its plate (2026-12-20, done: it cannot copy the waiting, and loses)

**Question.** exp120's teacher that lies on the plate it emptied till it relights (X0U3W) beats X0U3 and ties PU, but
loses to X0U3's pupil PX, which beat its own teacher by 0.33 (exp118). The likeliest cause of that gain was the waiting
(exp118), which W now does by rule. Does a pupil of X0U3WK (W with exp122's fix of the memory) still gain over its
teacher, and so beat PX? Or was the waiting all PX had found, so that it only ties PX?

**Setup.** As exp118, with X0U3WK as the teacher: `--teach-explore 0 --teach-explore-until 3 --teach-wait 0.3
--keep-relight`. distil records `keep_relight`, so the pupil's memory keeps a plate's relight as its teacher's does, in
the distil and in the scores (`teach_wait` is the teacher's alone). Seed 1 on pc1 after exp122's X0U3WK, seeds 2 and 3
on the Mac after X0U3WF8K: `runs/exp123-PWK-sS`. Each champion is scored as exp118: all ten flats, k0 and k0.5, 2 hours,
the 64 development arenas, nominal and robust. 60 runs, each after its distil on the same machine:
`runs/exp123/exp123-PWK-sS-<flat>-k<0|05>-s7200.{tsv,txt}`. Paired per arena against X0U3WK (exp122), X0U3 (exp117), PX
(exp118) and PU (exp113, exp115). The tables hold what the plates have left at the end, so fitness + left is compared
too: at k0.5 at home and in flats 2, 4 and 5, against `runs/waste` (X0U3, PU, PX), where both live the 2 hours.

Queued before exp122's results, to keep the machines busy: exp122's rule puts K into the next distil unless X0U3WK
loses to X0U3W (5 %). If it does, or if X0U3WF8DK beats X0U3WK, these pupils stay as a check and the distil runs again
with the teacher exp122 names.

Seen before this plan:

- exp120's X0U3W in all 20 cells (nominal): − X0U3 +0.17 ± 0.01*, − PU −0.06 ± 0.03, − PX −0.16 ± 0.03* (robust
  +0.12*, −0.04, −0.16*). Where both live the 2 hours (k0.5; home, flats 2, 4 and 5), its gain over X0U3 is
  +0.27 ± 0.05 in fitness but +0.05 ± 0.04 in fitness + left: mostly the store it empties
  ([issue 54](https://github.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/issues/54)).
- exp118's rescore, seeds 1 and 3 (the same cells, both alive): PX − X0U3 +0.46 ± 0.05 in fitness and −0.04 ± 0.05 in
  fitness + left; PX − PU +0.13 ± 0.04 in both.

**Expected** (nominal, the seeds' mean, averages over the 20 cells; "beats" beyond twice the standard error):

- PWK beats X0U3: 85 %.
- PWK beats X0U3WK: 45 %.
- PWK within 0.1 of PX: 55 %.
- PWK beats PX: 25 %.
- In fitness + left (the seeds pooled, both alive), PWK within 0.1 of X0U3: 60 %.

If PWK beats PX, it is the best brain so far and CMA-ES evolves it next (as exp114). If it ties PX, the waiting was
what PX had already learnt, and the next gain has to come from the teacher's exploring: aimed where plates can be, the
walls the camera has not faced ([issue 53](https://github.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/issues/53)).
If it loses to PX, its fits and films show what it misses of its teacher. If its gain over X0U3 is in fitness and not in
fitness + left, it is the store again (issue 54).

**Actual (05:55 on 20.12).** Worse than every expectation: the seeds' mean loses to X0U3, to its teacher X0U3WK and to
PX, and the best seed only ties X0U3. Paired per arena, averaged over the 20 cells (`spider.paired --cells`; the three
seeds' mean in each arena):

| PWK − | nominal | cells won, lost | robust | cells won, lost |
|---|---|---|---|---|
| X0U3 (exp117) | −0.17 ± 0.03 | 0, 7 | −0.16 ± 0.03 | 1, 8 |
| X0U3WK, its teacher (exp122) | −0.36 ± 0.03 | 0, 14 | −0.29 ± 0.03 | 0, 10 |
| PU (exp113, exp115) | −0.39 ± 0.02 | 0, 18 | −0.32 ± 0.02 | 0, 14 |
| PX (exp118) | −0.50 ± 0.02 | 0, 18 | −0.44 ± 0.02 | 0, 18 |

- By seed (nominal), against X0U3, X0U3WK and PX: seed 1 −0.27 ± 0.03, −0.47 ± 0.04 and −0.61 ± 0.03; seed 2 −0.27 ±
  0.03, −0.46 ± 0.03 and −0.60 ± 0.03; seed 3 +0.03 ± 0.03, −0.16 ± 0.03 and −0.30 ± 0.03.
- Against its teacher, the seeds' mean sleeps 1.10 ± 0.12 times fewer, eats 1.63 ± 0.18 fewer meals (at 0.07 ± 0.02
  fewer chargers) and takes 0.58 ± 0.07 batteries less from the plates; it touches 44 ± 9 s more, is awake as long (+9 ±
  5 s) and lives as long (−32 ± 75 s).
- In fitness + left (k0.5 at home and in flats 2, 4 and 5, where both live the 2 hours; the seeds pooled): − X0U3 −0.16
  ± 0.05 (in fitness −0.02 ± 0.05, as it leaves 0.14 ± 0.02 less on the plates), − X0U3WK −0.21 ± 0.05, − PX −0.10 ±
  0.03, − PU −0.02 ± 0.03. Seed 3 alone, − X0U3: +0.02 ± 0.06.
- In the check arena (home, arena 2000118, k0.5; `runs/chk123/`), where X0U3WK lives the 2 hours with +0.43: seed 3
  lives them with +1.38 (20 dockings); seeds 1 and 2 die at 1776 and 1746 s (−2.01, touching for 1285 s, and −0.99);
  PX-s1 dies at 536 s.

Judged now:

- PWK beats X0U3: no, −0.17 ± 0.03 (85 %).
- PWK beats X0U3WK: no, −0.36 ± 0.03 (45 %).
- PWK within 0.1 of PX: no, −0.50 ± 0.02 (55 %).
- PWK beats PX: no (25 %).
- In fitness + left, PWK within 0.1 of X0U3: no, −0.16 ± 0.05 (60 %).

By the plan's rule its fits show what it misses of its teacher. distil's fit (`fit*.json`: the share of decisions with
every command within 0.1 of the teacher's, over all the rounds' episodes) falls as the pupil drives more: seed 1's from
0.91 to 0.75–0.83, seed 2's from 0.95 to 0.71–0.79 after round 3, seed 3's from 0.94 to 0.87–0.91; PX's rises from
0.92–0.95 to 0.96 (the figure's right). On the held-out episodes, which the teacher alone drives and the pupil is never
trained on, seed 1's falls too, from 0.92 to 0.82. The champions are from rounds 6, 4 and 7 (tests 0.24, 0.34, 0.64).

`spider.distil_fit` (new) shows where they part. It records distil's episodes twice, once with the teacher driving and
once with the pupil, and sets the pupil's sleep command (output 3 above 0) against the teacher's by what the robot is
doing (`runs/distil_fit-exp123*.txt`). Asleep and not charging, three quarters or more of the decisions, PX agrees with
X0U3 in every one whoever drives, and awake in 99.5 % or more (16 episodes each). With its teacher driving, seed 1 would
get up where W lies on in 5.6 % of those decisions (32 episodes), seed 3 in 2.0 % (16). Driving itself, seed 1 lies on
where W would get up in 5.2 % of them and stays up where W would lie down in 22 % of its awake decisions; seed 3 in 0.3
% and 3.4 %. Errors both ways in the same state are what one expects of a label read from something the pupil does not
sense; seed 3, the best, errs least.

Why: the teacher's waiting reads what the pupil does not sense. Asleep with its battery above 0.3 (`--teach-wait 0.3`,
`fast_reflex.teach`), on a plate that has charged it since it lay down, W gets up (for a plate its memory holds lit, or
to explore) only at the decision a charge stops, and else lies on till the plate relights; on one that has not charged
it, it gets up for a lit plate at once. The pupil senses whether it is asleep and whether it is charging now, but not
whether it has charged since it lay down, which may be thousands of decisions back, while distil trains its hidden units
through windows of 50 decisions (`--window 50`). So asleep and not charging, with a lit plate known elsewhere, the same
inputs get both labels. X0U3, PX's teacher, reads nothing the pupil does not sense, and PX's own waiting (exp118) grew
from what it senses.

![exp123: PWK paired per arena by flat against X0U3, X0U3WK and PX; distil's fit by round, PX and PWK](images/exp123-pupil.png)

Next: give the pupil what W reads, "charged since it lay down" (a body sense the robot has: its battery has risen since
it lay down), as a third sleep input behind a flag, and distil again; or let W wait on what the pupil senses.

**Lessons.**

- A teacher's rule must read only what its pupil senses, or what the pupil can carry within distil's window: W's
  "charged since it lay down" is neither.
- A fit that falls round by round as the pupil drives more flags such a rule: read `fit*.json` before scoring a pupil in
  60 cells (here it fell from round 1, before any score ran). `spider.distil_fit` shows where the pupil and its teacher
  part.
- One check arena misleads: seed 3 beat its teacher there by 0.95, and over the 20 cells it loses to it by 0.16.

## 124. Whether exploring pays with a good map (2026-12-20, done: the map pays both; with it exploring ties waiting)

**Question.** In exp122's first 8 cells the teacher that explores fed and goes back to a plate as its battery falls
(X0U3WF8DK) gains more energy than the one that waits on its plate (X0U3WK), +0.09 ± 0.04 batteries an episode, but pays
more for its blows, 0.11 ± 0.01, and its touching, 0.04 ± 0.02: it strikes 14.3 times an episode against 9.8. Both map
with the sonar alone. In exp108 the camera's ranges cut that teacher's blows from 11.3 to 7.3 an episode and its deaths
from 162 to 5, and its map then held 98 % of the posts it struck, against 83 % with the sonar (exp109). Does exploring
pay once the map is that good: does X0U3WF8DK with the camera's ranges beat X0U3WK with them?

**Setup.** exp122's X0U3WK and X0U3WF8DK with `--camera-walls --camera-near` (C, as exp108: 7 rays across the camera's
73° field, up to 2 m, off by 5 %, none nearer than `forage2d.WALL_NEAR`): X0U3WKC and X0U3WF8DKC. Everything else as
exp122: all ten flats, k0 and k0.5, 2 hours, the 64 development arenas, nominal and robust. 40 runs on pc2 after
exp122's X0U3WF8DK: `runs/exp124/exp124-<arm>-<flat>-k<0|05>-s7200.{tsv,txt}`, paired per arena against exp122's arms
and each other (`spider.paired --cells`). Checks first: both arms in exp122's check arena (home, arena 2000118, k0.5,
nominal; `runs/chk124/chk124-*`).

The camera's ranges are still an assumed sense: on the robot they wait for the floor detector ([Robot
sessions](Robot-sessions)). So this asks what a good map is worth to exploring, not which brain goes on the robot.

Seen before this plan: exp122's X0U3WF8DK in 8 of its 20 cells (home and flats 1 to 3, k0 and k0.5), against X0U3WK
−0.06 ± 0.05 (as above). In the check arena 2 of its 9 blows fall while it explores (at 312 and 358 s); 7 fall within
0.6 m of one point about 1 m south of plate 2, mostly on its later rounds, where X0U3WK takes all 5 of its own. Per hour
awake the three teachers strike about as often (74 to 77 blows in those cells): X0U3WF8DK strikes more because it is
awake longer, 685 s an episode against 475 s, not because exploring strikes more often.

**Expected** (nominal; averages over the 20 cells; "beats" beyond twice the standard error):

- X0U3WKC beats X0U3WK: 85 %.
- X0U3WF8DKC beats X0U3WF8DK: 85 %.
- X0U3WF8DKC − X0U3WKC above X0U3WF8DK − X0U3WK (the explorer gains more from the map): 50 %.
- X0U3WF8DKC beats X0U3WKC: 30 %.
- X0U3WF8DKC's blows over X0U3WKC's under half of X0U3WF8DK's over X0U3WK's: 40 %.
- In the check arena, X0U3WF8DKC lives the 2 hours: 50 %.

If X0U3WF8DKC beats X0U3WKC, exploring pays once the map holds the walls: the camera's ranges on the robot become what
makes exploring worth teaching, and the next teacher explores with them once the robot's ranges hold up. If it gains
more from the map than X0U3WKC but does not beat it, the thin map is part of exploring's cost but not all of it; if it
does not gain more, the map is not why exploring does not pay. Either way, exploring has to find more for its walking:
aimed at the walls the camera has not faced, where plates can be ([issue
53](https://github.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/issues/53)).

**Checks (after the plan).** In the check arena (`runs/chk124/chk124-*`; exp122's checks of the same teachers without
the camera's ranges are `runs/chk121/chk121b-*`):

| arm | lived | meals | fitness | touching | blows |
|---|---|---|---|---|---|
| X0U3WK | 2 hours | 18 | +0.43 | 46 s | 5 |
| X0U3WKC | 2 hours | 17 | +0.87 | 88 s | 9 |
| X0U3WF8DK | 5208 s | 12 | −0.65 | 61 s | 9 |
| X0U3WF8DKC | 2 hours | 17 | −0.74 | 248 s | 41 |

With the camera's ranges both teachers find plate 3, 0.7 m east of the start, which none found in exp122's checks. Their
map changes their way from the ninth second: to plate 2 round the bedroom doorway's east jamb, not to plate 1 across the
living room. Having emptied plates 2 and 0 they explore for a third (U3), through the bathroom and the bedroom, and find
plate 3 at 6 minutes; then they know three and stop. Plate 1 they never find (1.57 batteries wasted there), not even
X0U3WF8DKC, which explores fed for a fourth. Plate 3 refills fastest (1.22 batteries an hour, the others 0.80 to 0.87),
so X0U3WKC's offspring is 1.13 against X0U3WK's 0.58.

X0U3WF8DKC lives the 2 hours, yet scores below X0U3WF8DK: its 41 blows weigh 7.88 (0.79 of its fitness) and it touches
for 248 s. 22 of the blows and 120 s of the touching fall in the bathroom, which it enters three times exploring (at 185
s for a third plate, as X0U3WKC does then; at 2195 and 5560 s fed, for a fourth) and where it is caught in the pocket
between the toilet, the washbasin and the west wall (about 0.76 by 0.89 m for a body 0.56 m across), where exp122's
X0U3WF8K lay down. Why it goes there the trace cannot tell: a replay of its camera's looks puts the nearest unlooked
floor 5 to 6 m east then, by plate 1 and the kitchen block, so it had given those up or its way to them led west ([issue
55](https://github.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/issues/55): the trace should record what the teacher
goes for). Its other 19 blows: 7 at the bathroom doorway's south jamb, 6 at the bedroom doorway's east jamb, 4 at the
west end of the kitchen's wall in the hall, 1 each at the kitchen block and the fridge. X0U3WKC strikes 5 times at the
bedroom doorway's east jamb and 4 elsewhere. The camera's ranges do not stop the blows at wall ends: each of the four
teachers strikes that jamb 5 to 7 times.

Judged now:

- In the check arena, X0U3WF8DKC lives the 2 hours: yes (50 %), with 17 meals; but at −0.74 it scores below X0U3WF8DK's
  −0.65.

In this arena X0U3WF8DKC strikes 32 times more than X0U3WKC, against 4 without the camera's ranges: the opposite of the
fifth item, if the 20 cells say the same. The 40 runs were queued at 04:30, once both checks had run cleanly for a
minute, not after they ended as "checks first" meant; nothing in the checks argues against them.

![exp124's checks: the four teachers' tracks at home in arena 2000118](images/exp124-check-map.png)

![exp124's checks: the four teachers' battery, offspring and plates](images/exp124-check-traces.png)

**Actual (06:10 on 20.12).** Mostly as expected, but larger: the camera's ranges pay both teachers, +0.56 and +0.74
batteries an episode, more than the teachers' changes of exp120 to exp122 did (+0.02 to +0.18), and the explorer more
than the waiter; yet with them exploring only ties waiting, and its excess blows grow. Paired per arena, averaged over
the 20 cells (`spider.paired --cells`; X0U3WK and X0U3WF8DK from exp122):

| arms | nominal | cells won, lost | robust | cells won, lost |
|---|---|---|---|---|
| X0U3WKC − X0U3WK (C, waiting) | +0.56 ± 0.03 | 17, 0 | +0.72 ± 0.04 | 17, 0 |
| X0U3WF8DKC − X0U3WF8DK (C, exploring) | +0.74 ± 0.04 | 18, 0 | +0.82 ± 0.05 | 18, 0 |
| X0U3WF8DKC − X0U3WKC (exploring − waiting, with C) | +0.02 ± 0.03 | 5, 6 | −0.04 ± 0.03 | 3, 8 |
| X0U3WF8DK − X0U3WK (exploring − waiting, without) | −0.16 ± 0.03 | 1, 9 | −0.13 ± 0.03 | 0, 7 |
| (X0U3WF8DKC − X0U3WKC) − (X0U3WF8DK − X0U3WK) | +0.18 ± 0.04 | 6, 0 | +0.10 ± 0.04 | 3, 2 |

- Per arm (nominal, the 1280 arenas): X0U3WKC lives 6279 s an episode against X0U3WK's 4802 s, X0U3WF8DKC 6181 s against
  X0U3WF8DK's 4697 s. With the camera's ranges both find more plates (2.94 and 3.39 chargers against 2.56 and 2.83) and
  eat more (15.3 and 16.7 meals against 11.8 and 12.4). Per episode the waiter strikes a little less (9.6 blows against
  10.0) and the explorer, up longer (713 s against 660 s), a little more (14.9 against 13.6), but both more lightly
  (their hits weigh 1.64 and 2.63 against 2.28 and 3.15); they touch longer (135 and 179 s against 107 and 133 s).
- Exploring − waiting in parts (the figure's right): with the camera's ranges the explorer gains 0.16 ± 0.03 batteries
  more energy than the waiter (without them −0.05 ± 0.02), as it finds 0.45 ± 0.01 more chargers (0.27 ± 0.01 without).
  Its blows take that back: it strikes 5.2 ± 0.2 times more an episode (3.6 ± 0.2 without), which costs 0.099 ± 0.004,
  and its touching costs 0.045 ± 0.010.
- Per hour awake all four strike 72 to 75 times; the explorer is awake 713 s an episode, the waiter 479 s. As in exp122,
  it strikes more because it is up longer, and the camera's ranges do not change that.
- By flat (the figure's left): with the camera's ranges exploring beats waiting at home and in flats 1 and 9 (+0.26 to
  +0.39), is ahead in flat 2 (+0.23 ± 0.12), ties in flats 6 and 8 and loses in flats 3, 4, 5 and 7 (−0.20 to −0.37).
  Without them it beats waiting in no flat, is ahead in flat 2 (+0.19 ± 0.11) and loses in flats 3 to 9.

Judged now:

- X0U3WKC beats X0U3WK: yes, +0.56 ± 0.03 (85 %).
- X0U3WF8DKC beats X0U3WF8DK: yes, +0.74 ± 0.04 (85 %).
- X0U3WF8DKC − X0U3WKC above X0U3WF8DK − X0U3WK: yes, by 0.18 ± 0.04 (50 %); robust by 0.10 ± 0.04.
- X0U3WF8DKC beats X0U3WKC: no, +0.02 ± 0.03 (30 %).
- X0U3WF8DKC's blows over X0U3WKC's under half of X0U3WF8DK's over X0U3WK's: no, 5.2 ± 0.2 against 3.6 ± 0.2 (40 %).

By the plan's rule, the explorer gains more from the map than the waiter but does not beat it: the thin map is part of
exploring's cost but not all of it. With a good map exploring pays for its walking in energy; it loses what it gains to
the blows of the time it is up.

The checks, corrected. Their replay of the camera's looks, which put the nearest unlooked floor 5 to 6 m east, ran
without the flat (no `SPIDER_FLAT`: a map reaching 2.8 m from the start) and was wrong. `spider.map_diag` (9979974)
shows what X0U3WF8DKC went for in the check arena: at 169 s a frontier block inside the bath, at 2189 s one 0.92 m
beyond the bathroom's west wall, outside the flat. The frontier is any 0.4 m block the camera has not looked at, behind
walls and inside fixtures too ([issue 55](https://github.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/issues/55)).
In the check arena X0U3WF8DKC's frontier lies outside the flat in 50 % of its 949 s awake, and in a fixture or a wall in
3 %; X0U3WKC's in 32 % and 5 %. So it goes into the bathroom for floor that is not there. The 40 runs ran on pc1, pc2
and the Mac, not on pc2 alone, and ended at 06:04.

![exp124: the camera's ranges paired per arena by flat; exploring − waiting in parts, without and with them](images/exp124-camera.png)

Next: a frontier of the blocks the robot can reach inside the flat (issue 55, behind a flag), then X0U3WF8DKC against
X0U3WKC again; and the camera's ranges on the robot (the floor detector, [Robot sessions](Robot-sessions)), now the
sense worth most.

**Lessons.**

- A sense can be worth more than the choice of teacher: the camera's ranges add 0.56 and 0.74 an episode to the two
  teachers, while exploring instead of waiting moves the score by −0.16 without them and by +0.02 with them.
- Blows go with the time awake: per hour awake every teacher strikes about as often, whatever it does. A teacher that
  stays up longer must find more than its blows cost, or strike less an hour.
- A replay must run in the run's flat (`SPIDER_FLAT`): without it the checks' replay answered for another map.

## 125. The frontier along the way (2026-12-20, done: it pays both; with it exploring beats waiting)

**Question.** In exp124 the camera's ranges paid both teachers, yet with them the explorer (X0U3WF8DKC) only tied the
waiter (X0U3WKC), +0.02 ± 0.03 batteries an episode, and struck 5.2 times an episode more. Its frontier was the nearest
0.4 m block the camera had not looked at, as the crow flies: in the check arena it lay outside the flat in 50 % of the
explorer's 949 s awake, and the explorer went into the bathroom for floor that is not there ([issue
55](https://github.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/issues/55)). Does a frontier the robot can walk to
make exploring pay?

**Setup.** `--frontier-reach` (6c90b34, `fast_reflex.reach`): the frontier is the unlooked cell, in a block less than
half looked at, cheapest to walk to over the brain's own map, at the way's prices (`--unknown-cost 3`, `--way-margin
2`), plus the turn cost (`--frontier-turn 1`). The flood never enters a cell the map holds as an obstacle, nor cuts a
corner between two, except within the body's radius of where the robot stands. So floor behind a mapped wall, inside a
mapped fixture or outside the flat's mapped walls is not frontier until the map shows a way to it; where the map is
still open, the way may still lead out. Off, the code chooses as before: exp124's X0U3WF8DKC in flat 5 at k0, rerun,
gives the same 128 rows. The arms: exp124's two with the flag, X0U3WKCR and X0U3WF8DKCR; all ten flats, k0 and k0.5, 2
hours, the 64 development arenas, nominal and robust. 40 runs on the Mac, pc1 and pc2:
`runs/exp125/exp125-<arm>-<flat>-k<0|05>-s7200.{tsv,txt}`, paired per arena against exp124's arms and each other
(`spider.paired --cells`). Checks: the four teachers in exp124's check arena (home, arena 2000118, k0.5, nominal) with
`spider.map_diag`, which now tallies where the frontier the teacher went for lay while it was awake (outside the flat,
in a fixture, a wall or a closed door, or on the floor; `runs/chk125/`).

Seen before this plan:

- The rerun's arm with the flag (flat 5, k0): +0.04 ± 0.14 nominal (36 arenas won, 28 lost), +0.46 ± 0.12 robust; it
  lives 3357 s an episode against 1783 s.
- In a 400 s try in the check arena (a batch of 2, so other noise than score's) the explorer's frontier lay on the floor
  72 % of its awake time without the flag (outside the flat 17 %, in fixtures and walls 11 %), 99 % with it.

**Expected** (nominal; averages over the 20 cells; "beats" beyond twice the standard error):

- In the check arena, X0U3WF8DKCR's frontier lies outside the flat under 10 % of its time awake: 80 %.
- X0U3WF8DKCR beats X0U3WF8DKC: 65 %.
- X0U3WKCR beats X0U3WKC: 55 %.
- X0U3WF8DKCR beats X0U3WKCR: 40 %.
- X0U3WF8DKCR strikes under 4.5 times an episode more than X0U3WKCR (exp124's pair: 5.2): 50 %.

If both arms gain, the flag becomes the teachers' and the next pupil learns from them. If the explorer then beats the
waiter, exploring pays once it goes for floor it can reach, and the next teacher explores fed; if not, exploring must
also cost fewer blows (it strikes as often an hour as the waiter, but is up longer). If neither gains, the frontier's
place was not what made exploring lose.

**Actual (12:30 on 20.12).** Every expectation came true: the frontier along the way pays both teachers, the explorer
(+0.48 batteries an episode) more than the waiter (+0.21), and with it exploring beats waiting by +0.29 ± 0.03, where
with the frontier as the crow flies it tied (+0.02 ± 0.03, exp124). Paired per arena, averaged over the 20 cells
(`spider.paired --cells`; X0U3WKC and X0U3WF8DKC from exp124):

| arms | nominal | cells won, lost | robust | cells won, lost |
|---|---|---|---|---|
| X0U3WKCR − X0U3WKC (R, waiting) | +0.21 ± 0.02 | 6, 0 | +0.28 ± 0.03 | 8, 0 |
| X0U3WF8DKCR − X0U3WF8DKC (R, exploring) | +0.48 ± 0.04 | 13, 0 | +0.53 ± 0.04 | 16, 0 |
| X0U3WF8DKCR − X0U3WKCR (exploring − waiting, with R) | +0.29 ± 0.03 | 12, 5 | +0.21 ± 0.03 | 11, 2 |
| X0U3WF8DKC − X0U3WKC (exploring − waiting, without; exp124) | +0.02 ± 0.03 | 5, 6 | −0.04 ± 0.03 | 3, 8 |

- Per arm (nominal, the 1280 arenas): with R the waiter lives 6755 s an episode against 6279 s, the explorer 6631 s
  against 6181 s. Both find more plates (3.05 and 3.61 chargers against 2.94 and 3.39), eat more (16.5 and 18.3 meals
  against 15.3 and 16.7) and strike less (8.4 and 12.6 blows against 9.6 and 14.9), awake as long as before (481 and 706
  s against 479 and 713 s). Per hour awake they strike 62.8 and 64.1 times against 72.5 and 75.0: a frontier behind a
  wall had sent them into it.
- What they look at: at k0 the explorer sees 0.918 of the floor against 0.875 without R, the waiter 0.814 against 0.788.
- Exploring − waiting in parts (the figure's bottom right): with R the explorer gains 0.40 ± 0.03 batteries more energy
  than the waiter (0.16 ± 0.03 without), as it finds 0.56 ± 0.01 more chargers (0.45 ± 0.01 without). Its 4.2 ± 0.1 more
  blows an episode cost 0.062 ± 0.002 (without R 5.2 cost 0.099), its touching 0.045 ± 0.012, as before.
- By flat (the figure's bottom left, k0 and k0.5 averaged): with R exploring beats waiting at home and in flats 1, 2, 6,
  8 and 9 (+0.43 to +0.74), ties in flat 7 (+0.13) and loses in flats 3, 4 and 5 (−0.29 to −0.35), where it lost without
  R too. These are the three biggest flats (outlines of 78, 97 and 144 m², three to five rooms; the others 44 to 70 m²).
  There the explorer finds only 0.11 to 0.31 more chargers than the waiter (0.48 to 0.81 elsewhere) and lives 203 to 539
  s less an episode. The fourth biggest, flat 7 (70 m², three rooms), gains least of the rest (+0.13); in these four the
  waiter too lives less (4773 to 6831 s; 7085 to 7200 s in the rest) and sees less of the floor (0.55 to 0.72; 0.77 to
  0.85).
- The check arena (home, arena 2000118, k0.5, nominal; `runs/chk125/`): X0U3WF8DKCR's frontier lies on the floor 97 % of
  its 616 s awake, outside the flat 3 % (50 % without R); it scores 2.72 against −0.74, with 16 blows against 41 and 22
  meals against 17. X0U3WKCR's lies outside 4 % of its 454 s awake (32 % without), and it scores 1.16 against 0.87.

Judged now:

- In the check arena, X0U3WF8DKCR's frontier lies outside the flat under 10 % of its time awake: yes, 3 % (80 %).
- X0U3WF8DKCR beats X0U3WF8DKC: yes, +0.48 ± 0.04 (65 %).
- X0U3WKCR beats X0U3WKC: yes, +0.21 ± 0.02 (55 %).
- X0U3WF8DKCR beats X0U3WKCR: yes, +0.29 ± 0.03 (40 %).
- X0U3WF8DKCR strikes under 4.5 times an episode more than X0U3WKCR: yes, 4.18 ± 0.14 (50 %).

By the plan's rule both arms gain, so the flag becomes the teachers', and the explorer beats the waiter, so exploring
pays once it goes for floor it can reach and the next teacher explores fed: exp127's pupils learn from X0U3WF8DKCR and
X0U3WKCR.

![exp125: the frontier along the way, in the check arena and paired per arena](images/exp125-frontier-along-the-way.png)

Next: the pupils of both teachers (exp127, running), and the teachers under the camera's measured errors instead of a 5
% noise (exp128).

**Lessons.**

- Where the explorer goes matters as much as whether it explores: the same teacher went from tying the waiter to beating
  it by 0.29 once its frontier was floor it could walk to.
- A goal the robot cannot reach costs blows, not only time: going for floor behind walls, both teachers struck about 10
  times more an hour awake.
- Exploring fed pays in the flats of one or two rooms, like the robot's home, and loses in the three biggest: there its
  trips find too few more plates to pay for themselves. A plain battery threshold did not save X0U3 in the big flats
  (exp119); what might is a bound on how far it goes from the plates it knows.

**Diagnosis (13:20 on 20.12): why exploring loses in the big flats.** `spider.map_diag` on the arena of flat 4 and of
flat 5 where X0U3WF8DKCR loses most to X0U3WKCR (nominal, 2 hours; `runs/dg125/`):

| arena | brain | fitness | touching | blows | meals |
|---|---|---|---|---|---|
| flat 4, k0.5, 2000157 | X0U3WF8DKCR, the explorer | 0.061 | 151 s | 28 | 16 |
| flat 4, k0.5, 2000157 | X0U3WKCR, the waiter | 2.432 | 48 s | 10 | 19 |
| flat 5, k0, 2000110 | X0U3WF8DKCR, the explorer | −1.492 | 1488 s | 17 | 17 |
| flat 5, k0, 2000110 | X0U3WKCR, the waiter | 1.245 | 81 s | 11 | 19 |

- Neither brain finds the fourth plate: in flat 4 plate 3 at (3.25, 1.83), in flat 5 plate 1 at (−0.12, −12.01). So the
  explorer, which explores fed till it knows four plates (F8), goes on fed trips all its life. In flat 4 its frontier
  while awake lies on the floor 77 % of the time, on the kitchen counter 10 %, the toilet 8 % and outside the flat 5 %.
- Both teachers lie on a plate that has charged them since they lay down, as W tells them, while others relight out of
  sight: in flat 4 the explorer lies on plate 0 from 480 to 1830 s, its battery falling from 0.72 to 0.32 (the plate
  relights once, at 1020 s), while plates 2 and 1 relight at 720 and 1170 s.
- In flat 5 it lies so on plate 0 from 2190 to 3540 s, touching all the while: 1350 s of touching, which costs 1.35 of
  its 2.74 loss to the waiter. The touching counts asleep too (`forage2d.run`: `touched = discs.move(command) & alive`;
  the blows leave out a robot that lies still), so a robot that lies against something pays as if it pushed it.
- Over exp125's lives (nominal) the waiter touches 141 s a life on average and the explorer 186 s (medians 61 and 90 s);
  3.3 and 5.2 % of the lives touch over 500 s.

Whether touching should count while the robot lies still, and whether the plates lie so that exploring can pay in any
flat, is what the world's audit checks.

## 126. A pupil that senses the charge since it lay down (2026-12-20, done: it copies the waiting; still short of PX)

**Question.** exp123's pupil of X0U3WK (PWK) could not copy its teacher's waiting. Asleep and not charging, the teacher
lies on if its plate has charged it since it lay down, which the pupil did not sense; the pupil lost to X0U3 by 0.17 and
to its teacher by 0.36. Given that sense, does the pupil copy the waiting, and does it then beat X0U3, tie its teacher,
or even beat PX, as PX beat its own teacher?

**Setup.** `--sense-charged` (c5bcbef): the pupil senses whether its plate has charged it since it lay down, as the
teacher keeps it (`fast_reflex.teach`'s state[9]): 1 from the first charge asleep till it gets up (`CHARGED_INPUTS`, the
last input, after the plates known). distil and evolve record it in args.json, so score reads it; the init's params get
zero weights from it, so a grown brain behaves as before. The distils are exp123's with the flag and the same seeds:
`runs/exp126-PWKS-sS`, seed 1 on pc1 after exp125's cells there, seeds 2 and 3 on pc2 after exp114. Each champion is
scored as exp123's: all ten flats, k0 and k0.5, 2 hours, the 64 development arenas, nominal and robust. 60 runs, each
after its distil on the same machine: `runs/exp126/exp126-PWKS-sS-<flat>-k<0|05>-s7200.{tsv,txt}`. Paired per arena
against PWK (exp123), X0U3WK (exp122), X0U3 (exp117) and PX (exp118). `spider.distil_fit` now splits the decisions
asleep and not charging by whether the plate has charged the robot since it lay down; it runs on PWK's three seeds (the
Mac) and on PWKS's (after each distil), 16 episodes for each driver: `runs/distil_fit-exp126-<pupil>-sS.txt`.

Seen before this plan:

- PWK, the seeds' mean (nominal, 20 cells): − X0U3 −0.17 ± 0.03, − X0U3WK −0.36 ± 0.03, − PX −0.50 ± 0.02; its best seed
  (3) − X0U3 +0.03 ± 0.03.
- `spider.distil_fit` (exp123): asleep and not charging, 74–81 % of the decisions, PWK's sleep command is its teacher's
  in 0.943 (seed 1, its teacher driving) to 0.997 of them (seed 3, itself driving); PX's in all of them.
- A 2-round distil with the flag (4 episodes of 600 s) records it, scores and runs in distil_fit.

**Expected** (nominal, the seeds' mean, averages over the 20 cells; "beats" beyond twice the standard error):

- PWK's sleep commands that differ from its teacher's while asleep and not charging (distil_fit, itself driving, the
  seeds pooled) come after a charge in at least 80 % of cases: 75 %.
- With itself driving, PWKS's sleep command is its teacher's after a charge in at least 0.99 of those decisions, in
  every seed: 60 %.
- PWKS beats PWK: 75 %.
- PWKS beats X0U3: 50 %.
- PWKS within 0.1 of X0U3WK, or above it: 40 %.
- PWKS beats PX: 10 %.

If PWKS copies the waiting (after a charge as PX does) and ties or beats X0U3WK, the sense was what the pupil lacked,
and the next pupil learns with it from exp125's best teacher. If it copies the waiting yet still loses to its teacher,
the gap lies elsewhere: awake, where PWK's commands were within 0.1 of the teacher's in only 0.38–0.56 of the decisions.
If it does not copy the waiting either, the training is at fault (the window of 50 decisions, the rounds), not the
sense.

**Actual (14:30 on 20.12).** The sense was what the pupil lacked to copy the waiting: with it PWKS's sleep command is
its teacher's in 0.999 of the decisions after a charge and 0.997 before any, in every seed, and it beats PWK by 0.30 and
X0U3 by 0.13. It still loses to its teacher by 0.07 and to PX by 0.21. Paired per arena (PWKS the 3 seeds' mean,
averaged over the 20 cells, `spider.paired --cells`):

| arms | nominal | cells won, lost | robust | cells won, lost |
|---|---|---|---|---|
| PWKS − PWK (exp123, the 3 seeds' mean) | +0.296 ± 0.020 | 17, 0 | +0.200 ± 0.021 | 8, 0 |
| PWKS − X0U3 (exp117) | +0.126 ± 0.027 | 4, 0 | +0.041 ± 0.029 | 4, 0 |
| PWKS − X0U3WK (exp122, its teacher) | −0.065 ± 0.028 | 1, 1 | −0.088 ± 0.031 | 2, 4 |
| PWKS − PX (exp118, the 3 seeds' mean) | −0.207 ± 0.021 | 0, 12 | −0.239 ± 0.021 | 0, 11 |

- Per seed (nominal; against PWK's and PX's same seed), against PWK, X0U3, X0U3WK and PX: seed 1 +0.376 ± 0.034, +0.101
  ± 0.033, −0.090 ± 0.034 and −0.303 ± 0.034; seed 2 +0.410 ± 0.033, +0.139 ± 0.033, −0.052 ± 0.034 and −0.188 ± 0.036;
  seed 3 +0.103 ± 0.033, +0.137 ± 0.032, −0.054 ± 0.034 and −0.131 ± 0.034. Seed 3 gains least over its PWK, which of
  the three had copied the waiting best (exp123); in the robust world it loses to it (−0.114 ± 0.036) and to its teacher
  (−0.194 ± 0.039).
- Per arm (nominal, the 1280 arenas): PWKS 0.346 (seeds 0.322, 0.359 and 0.357), PWK 0.050, X0U3 0.220, X0U3WK 0.411, PX
  0.553.
- Against PWK, PWKS eats 1.39 ± 0.12 more meals, at 0.15 ± 0.02 more plates, gives 0.26 ± 0.01 more batteries to
  offspring and lives 348 ± 52 s longer an episode, all of it asleep.
- Against its teacher it lives 316 ± 73 s longer, all of it asleep (awake −3 ± 5 s), yet eats 0.24 ± 0.18 fewer meals
  and gives 0.081 ± 0.018 batteries less to offspring (its battery ends 0.016 ± 0.009 fuller). Its 66 ± 9 s more
  touching (−0.066) and 0.66 ± 0.04 fewer hits (+0.066) cancel: the gap is the energy it takes, not the blows.
- Against PX it finds as many plates (−0.01 ± 0.02) but eats 1.14 ± 0.13 fewer meals, lies down 2.10 ± 0.09 fewer times
  and is awake 99 ± 4 s less; it gives 0.114 ± 0.014 less to offspring and ends 0.110 ± 0.007 emptier.

`spider.distil_fit` with the pupil driving (16 episodes of 2 hours a seed; the seeds' mean, each seed in brackets where
they differ much). Asleep and charging, both copy their teacher in every decision.

| decisions | PWK: sleep as the teacher | PWKS | PWK: every command within 0.1 | PWKS |
|---|---|---|---|---|
| awake | 0.834 (0.696, 0.843, 0.964) | 0.994 | 0.428 (0.326, 0.430, 0.529) | 0.588 (0.564, 0.599, 0.602) |
| asleep, not charging, after a charge | 0.992 | 0.999 | 0.906 | 0.993 |
| asleep, not charging, before any charge | 0.633 (0.785, 0.149, 0.966) | 0.997 | 0.370 (0.105, 0.124, 0.881) | 0.980 |

Of PWK's sleep commands that differ from its teacher's asleep and not charging, only 61 % come after a charge (the seeds
pooled; 77 %, 56 % and 97 %; 58–63 % if the printed shares are off by their rounding). The rest come before any charge:
its teacher gets up from a plate that has not charged it, and PWK lies on (seed 2 in 0.81 of those decisions). The sense
fixed both.

Judged now:

- PWK's sleep commands that differ from its teacher's asleep and not charging come after a charge in at least 80 % of
  cases: no, 61 % (75 %).
- With itself driving, PWKS's sleep command is its teacher's after a charge in at least 0.99 of those decisions, in
  every seed: yes, 0.999 in each (60 %).
- PWKS beats PWK: yes, +0.296 ± 0.020 (75 %).
- PWKS beats X0U3: yes, +0.126 ± 0.027 (50 %).
- PWKS within 0.1 of X0U3WK, or above it: yes, −0.065 ± 0.028 (40 %).
- PWKS beats PX: no, −0.207 ± 0.021 (10 %).

By the plan's rule PWKS copies the waiting yet still loses to its teacher (−0.065 ± 0.028, just beyond twice the error),
so the gap lies elsewhere: awake, where its commands are within 0.1 of the teacher's in 0.56–0.60 of the decisions, and
in the energy it takes there. The sense stays: exp127's pupils learn with it from exp125's teachers.

![exp126: PWKS paired per arena against PWK, X0U3, its teacher and PX, by flat; distil_fit's agreement by state](images/exp126-sense-charged.png)

Next: exp127's pupils (running), with the sense, of the explorer and the waiter with the frontier along the way.

**Lessons.**

- A pupil cannot copy a rule that turns on what it does not sense: one input, whether the plate has charged it since it
  lay down, took its sleep agreement before any charge from 0.63 to 0.997 and its fitness up by 0.30.
- The plan looked for the fault after a charge; 39 % of it was before any. Splitting the decisions by the hidden state
  (distil_fit) showed where the pupil failed before guessing at the cure.
- Copying the sleep closed most of the gap to its teacher (−0.36 to −0.07), but not the gap to PX (−0.21), which eats
  more often at as many plates. What is left is awake.

## 127. The pupils of the explorer and the waiter in the camera's world (2026-12-20, done: the explorer's pupil wins)

**Question.** In exp125 the frontier along the way paid both teachers, and in the camera's world the explorer
X0U3WF8DKCR scores 1.47 batteries an episode, more than any brain so far; PX, the best pupil (of X0U3, without the
camera), scores 0.55. But the robot will run a pupil, not the planner. Can a pupil, with exp126's sense of the charge
since it lay down, copy the explorer? Does it beat PX in the same world, and the pupil of the waiter X0U3WKCR?

**Setup.** The distils are exp126's with each teacher's flags, among them the camera's ranges and blind zone
(`--camera-walls --camera-near`, which distil takes since 20f4387 and records in args.json, so score reads them) and the
frontier along the way; `--sense-charged` in both. Two pupils, with exp126's seeds: PWF8DKCRS, of the explorer (seed 1
on pc1, 2 on the Mac, 3 on pc2), and PWKCRS, of the waiter (seeds 1 and 3 on pc2, 2 on the Mac):
`runs/exp127-<pupil>-sS`. The control PXCR is exp118's PX scored with the camera and the frontier along the way: what a
pupil gains from the camera's world without learning in it. Each champion is scored as exp125's teachers: all ten flats,
k0 and k0.5, 2 hours, the 64 development arenas, nominal and robust. 180 runs, each pupil's after its distil on the same
machine, PXCR's on pc2: `runs/exp127/exp127-<arm>-sS-<flat>-k<0|05>-s7200.{tsv,txt}`. `spider.distil_fit` after each
distil, 16 episodes for each driver: `runs/distil_fit-exp127-<pupil>-sS.txt`. Paired per arena (the seeds' mean) against
each other, PX (exp118) and the teachers (exp125).

Seen before this plan:

- exp125 with 14 of the waiter's 20 cells: X0U3WF8DKCR − X0U3WKCR +0.22 ± 0.04 nominal (8 cells won, 5 lost); it strikes
  4.2 times an episode more and looks at 12 points more of the floor. At k0, over all 20 cells, X0U3WF8DKCR looks at 92
  % of the floor; without the camera X0U3 looks at 70 % and PX at 72 %.
- The camera's ranges paid the waiter: X0U3WKC − X0U3WK +0.56 ± 0.04 nominal (exp124 against exp122; 17 cells won, 0
  lost).
- exp126's first seed, 7 cells: PWKS-s1 − PWK-s1 +0.43 ± 0.07 nominal (5 won, 0 lost), − X0U3WK −0.17 ± 0.06, − PX-s1
  −0.41 ± 0.06. With itself driving, asleep and not charging after a charge (77.8 % of the decisions), its sleep command
  is its teacher's in 0.999 of them; awake, its commands are within 0.1 of the teacher's in only 0.56.
- A one-round distil (4 episodes of 600 s) with the explorer's flags records the camera's, the frontier's and the
  sense's flags.

**Expected** (nominal, the seeds' mean, averages over the 20 cells; "beats" beyond twice the standard error):

- PXCR beats PX: 65 %.
- PWF8DKCRS beats PXCR: 45 %.
- PWF8DKCRS beats PWKCRS: 40 %.
- PWF8DKCRS within 0.1 of its teacher, or above: 15 %.
- At k0, PWF8DKCRS looks at 87 % of the floor or more (its teacher 92 %): 35 %.

If the explorer's pupil beats both PXCR and the waiter's pupil, it is the brain to take to the robot once the floor
detector gives the camera's ranges; the next step is to check it against the measured camera's errors. If it beats PXCR
but not the waiter's pupil, the camera's world and the sense pay a pupil, but exploring does not yet. If it loses to
PXCR, distil_fit shows which decisions it fails to copy: most likely the awake ones, where the explorer spends more of
its time than the waiter.

**Actual (15:40 on 20.12).** The explorer's pupil copies the exploring: at k0 it looks at 91.6 % of the floor (its
teacher 91.8 %), finds as many plates as its teacher, and beats PXCR by 0.30 and the waiter's pupil by 0.34. It falls
0.12 short of its teacher, just beyond the 0.1 hoped for: like the waiter's pupil, it lies down about once an episode
less than its teacher and takes 0.35 batteries less from the plates. Paired per arena (the pupils, PXCR and PX the 3
seeds' mean; averaged over the 20 cells, `spider.paired --cells`):

| arms | nominal | cells won, lost | robust | cells won, lost |
|---|---|---|---|---|
| PXCR − PX (exp118) | +0.505 ± 0.022 | 18, 0 | +0.537 ± 0.025 | 19, 0 |
| PWF8DKCRS − PXCR | +0.295 ± 0.025 | 12, 2 | +0.304 ± 0.027 | 12, 2 |
| PWF8DKCRS − PWKCRS | +0.342 ± 0.025 | 12, 3 | +0.334 ± 0.027 | 12, 3 |
| PWF8DKCRS − X0U3WF8DKCR (exp125, its teacher) | −0.119 ± 0.031 | 0, 1 | −0.223 ± 0.030 | 0, 9 |
| PWF8DKCRS − X0U3WKCR (exp125, the waiter) | +0.175 ± 0.028 | 12, 5 | −0.008 ± 0.030 | 4, 6 |
| PWF8DKCRS − PX | +0.801 ± 0.030 | 19, 0 | +0.841 ± 0.031 | 19, 0 |
| PWKCRS − PXCR | −0.047 ± 0.018 | 0, 1 | −0.029 ± 0.019 | 0, 2 |
| PWKCRS − X0U3WKCR (its teacher) | −0.167 ± 0.020 | 0, 12 | −0.342 ± 0.025 | 0, 18 |

- Per arm (nominal, the 1280 arenas): PWF8DKCRS 1.354 (seeds 1.365, 1.360 and 1.335), PWKCRS 1.011 (0.983, 1.032 and
  1.019), PXCR 1.058 (1.157, 1.180 and 0.838), X0U3WF8DKCR 1.472, X0U3WKCR 1.179, PX 0.553.
- Per seed (nominal), PWF8DKCRS against PXCR's same seed, its teacher and the waiter: seed 1 +0.209 ± 0.034, −0.107 ±
  0.036 and +0.187 ± 0.034; seed 2 +0.180 ± 0.034, −0.112 ± 0.036 and +0.181 ± 0.035; seed 3 +0.497 ± 0.037, −0.137 ±
  0.036 and +0.157 ± 0.035. The three copy their teacher alike; seed 3 gains most over PXCR because PXCR's seed 3 is
  the weakest. PWKCRS against PXCR's same seed: −0.174 ± 0.025, −0.148 ± 0.024 and +0.181 ± 0.029.
- By flat (k0 and k0.5 averaged), PWF8DKCRS − PXCR: the home +0.65, flat 1 +0.43, 2 +0.61, 3 −0.09, 4 −0.16, 5 −0.32,
  6 +0.55, 7 +0.16, 8 +0.52, 9 +0.60. Like its teacher against the waiter in exp125, the pupil loses in the big flats
  3–5, the ones exp129 gives more chargers.
- Against PXCR the explorer's pupil finds 0.60 ± 0.01 more plates, looks at 0.139 ± 0.004 more of the floor and eats
  0.79 ± 0.10 more meals; it is awake 104 ± 5 s longer, strikes 0.98 ± 0.13 more blows and lives 136 ± 31 s less.
- Against its teacher it finds as many plates (−0.002 ± 0.014) and looks at as much floor (+0.001 ± 0.002), but lies
  down 1.15 ± 0.10 fewer times, eats 1.26 ± 0.11 fewer meals and takes 0.35 ± 0.04 batteries less from the plates
  (spending 0.19 ± 0.03 less): 0.129 ± 0.025 less to offspring and 0.027 ± 0.006 less in the battery at the end; its
  0.96 ± 0.14 fewer blows give back 0.025. The waiter's pupil against its teacher misses the same: 1.39 ± 0.10 fewer
  meals, 0.91 ± 0.07 fewer lie-downs and 0.35 ± 0.04 less taken, with as many plates (−0.009 ± 0.011).
- In the robust world (each episode its own sonar, speeds and lag; half of distil's episodes are such) both pupils lose
  about twice as much to their teachers: −0.223 and −0.342 against −0.119 and −0.167 nominal. In exp126 PWKS lost
  0.065 and 0.088.
- Six of PWKCRS seed 2's cells (flats 5–7, k0 and k0.5) ran from the Mac's clone while it stood at the branch
  `charger-density` (exp129's code). With 4 chargers that code gives master's rows: the pupil in flat 7, k0.5, 8 arenas
  of 30 minutes, gave the same 16 rows on both. The cells stand.

`spider.distil_fit` with the pupil driving (16 episodes of 2 hours a seed; the seeds' mean, each seed in brackets where
they differ much). Asleep and charging, both copy their teacher in every decision.

| decisions | PWKCRS: sleep as the teacher | PWF8DKCRS | PWKCRS: every command within 0.1 | PWF8DKCRS |
|---|---|---|---|---|
| awake | 0.993 | 0.981 (0.991, 0.992, 0.959) | 0.714 | 0.641 |
| asleep, not charging, after a charge | 0.997 | 0.991 | 0.991 | 0.973 |
| asleep, not charging, before any charge | 0.953 (1.000, 0.860, 1.000) | 0.973 | 0.781 (0.981, 0.382, 0.981) | 0.962 |

The explorer's pupil is awake in 11.4 % of its decisions and lies before any charge in 12.1 % (its teacher driving,
11.2 % and 9.7 %); the waiter's pupil in 7.6 % and 0.3 %. Awake, the waiter's pupil copies more of its teacher's
commands with the camera than exp126's PWKS did without it (0.714 against 0.588).

Judged now:

- PXCR beats PX: yes, +0.505 ± 0.022 (65 %).
- PWF8DKCRS beats PXCR: yes, +0.295 ± 0.025 (45 %).
- PWF8DKCRS beats PWKCRS: yes, +0.342 ± 0.025 (40 %).
- PWF8DKCRS within 0.1 of its teacher, or above: no, −0.119 ± 0.031 (15 %).
- At k0, PWF8DKCRS looks at 87 % of the floor or more: yes, 91.6 %, its teacher 91.8 % (35 %).

By the plan's rule the explorer's pupil, which beats both PXCR and the waiter's pupil, is the brain to take to the robot
once the floor detector gives the camera's ranges, and the next step is to check it against the measured camera's
errors (exp128 does so for the teachers). Both pupils miss the same thing: they find their teachers' plates but lie
down on them about once an episode less, and in the robust world it costs them twice as much.

![exp127: the pupils paired per arena against PXCR, each other and their teachers by flat; distil_fit's agreement; the floor looked at at k0](images/exp127-camera-pupils.png)

**Lessons.**

- With the camera's ranges, the frontier along the way and the sense of the charge, a pupil copies exploring: it looks
  at as much floor and finds as many plates as its teacher. What both pupils fail to copy is how often to lie down.
- A control in the new world is worth its runs: of the explorer's pupil's +0.80 over PX, +0.51 is PX's own gain in the
  camera's world (PXCR).
- Never move a clone's branch while it has tasks queued: a task runs whatever commit its clone holds when it starts.
  Six cells here needed an identity check to stand.

## 128. The teachers under the camera's measured errors (2026-12-20, done: it keeps about three quarters of the gain)

**Question.** The camera's ranges are the sense worth most so far: +0.56 batteries an episode to the waiter (exp124),
and with the frontier along the way the explorer X0U3WF8DKCR scores 1.47, the best brain yet (exp125). But the simulated
camera errs by 5 % a frame, a new error every frame, so the map averages its errors out. The real one (SegFormer's
floor, measured on 2026-12-19, [Robot sessions](Robot-sessions)) errs by about 17 % at a place, the same at every look,
and beyond 1.5 m it misses some walls at every look. Such errors do not average out: a wall read too far has its cells
freed, one read too near puts a false wall in front of it, which can narrow a doorway. Do the camera's ranges still pay
with the real camera's errors, and does exploring still beat waiting?

**Setup.** `--camera-measured` (0754e39, `forage2d.CameraErrors`): a ray reads its true range times 1 + 0.027 + 0.174
z + 0.033 e, with z a standard normal field over the floor drawn for each arena (a value every 0.5 m, bilinear between
them: two places 0.25 m apart are correlated 0.74, 0.5 m apart 0.29, 1 m apart not at all) and e new every frame. A
wall 1.5 m away or more is missed (read as none) in the places where a second such field is below its median, half of
them, at every look. Off, the camera is as before (the tests' pinned numbers hold). The arms (M: `--camera-measured`):
exp125's two teachers under the measured camera, X0U3WKCRM and X0U3WF8DKCRM; and both without the camera's ranges but
with the frontier along the way, X0U3WKR and X0U3WF8DKR, to measure what the camera adds now. All ten flats, k0 and
k0.5, 2 hours, the 64 development arenas, nominal and robust. 80 runs, the M arms on the Mac and the others on pc2:
`runs/exp128/exp128-<arm>-<flat>-k<0|05>-s7200.{tsv,txt}`, paired per arena against exp125's arms and each other
(`spider.paired --cells`). Check: X0U3WKCR and X0U3WKCRM in exp124's check arena (home, arena 2000118, k0.5, nominal)
with `spider.map_diag`: the map's occupied cells by how far they lie from a true surface, and where the frontier lay;
`runs/chk128/`.

The measured errors come from one room: 7 scenes nearer than 1.5 m and 4 films of two walls beyond; how far a place's
error reaches (0.5 m) is a guess. The model is a first copy of the real camera, not a calibration.

Seen before this plan:

- At random places on a wall 1 m away the readings are 2.5 % too far on average, with a spread of 17.7 %; on one 1.6 m
  away 55 % read none (half by the misses, the rest read beyond 2 m). The same look twice differs by 4.9 % (the frame's
  3.3 % twice).
- In the home flat's 64 development arenas, from where the robots start, at random headings: of the rays to walls 1.5 to
  2 m away 69 % read none (the real camera: 201 of 256 frames, 79 %), of those to nearer walls 0.2 %.

**Expected** (nominal; averages over the 20 cells; "beats" beyond twice the standard error):

- In the check arena, more of X0U3WKCRM's occupied cells lie 0.1 m or more from a true surface than X0U3WKCR's (5 % in
  exp125's check): 80 %.
- X0U3WKCRM loses to X0U3WKCR: 80 %.
- X0U3WKCRM beats X0U3WKR: 65 %.
- X0U3WKCRM keeps more than half of what the camera adds to the waiter (X0U3WKCRM − X0U3WKR above half of X0U3WKCR −
  X0U3WKR): 40 %.
- X0U3WF8DKCRM beats X0U3WKCRM: 40 %.
- X0U3WKCRM strikes more often an episode than X0U3WKCR: 75 %.
- X0U3WF8DKR beats X0U3WKR: 25 %.

If the measured camera keeps more than half of the camera's gain, it goes on the robot as it is (SegFormer streamed to
the Mac first, on the Pi 5 later), and the next pupils learn under it. If it pays but keeps less, the map trusts a
single look too much: next, a map that takes the camera's walls only from nearer than 1.5 m, or weighs them less than
the sonar's, and the detector's work where it erred (the radiator read too near, the dark wall missed). If it does not
pay, the robot explores with the sonar alone for now, and the last item says which teacher then.

**Actual (16:00 on 20.12).** 6 of the 7 Expected hold. The measured camera costs the waiter 0.15 and the explorer 0.25
batteries an episode, yet it keeps about three quarters of what the camera adds: +0.46 of +0.62 to the waiter (75 %),
+0.65 of +0.90 to the explorer (72 %). Under it the explorer still beats the waiter, by +0.19 (+0.29 with the exact
camera), losing in flats 3–5. The one miss: without the camera, exploring gains nothing. Paired per arena, averaged
over the 20 cells (`spider.paired --cells`; C the exact camera, M the measured one, R none):

| arms | nominal | cells won, lost | robust | cells won, lost |
|---|---|---|---|---|
| the waiter, M − C (X0U3WKCRM − X0U3WKCR) | −0.154 ± 0.022 | 0, 7 | −0.218 ± 0.025 | 0, 13 |
| the explorer, M − C (X0U3WF8DKCRM − X0U3WF8DKCR) | −0.254 ± 0.036 | 0, 7 | −0.319 ± 0.036 | 0, 11 |
| the waiter, M − R | +0.464 ± 0.031 | 17, 0 | +0.597 ± 0.035 | 18, 0 |
| the explorer, M − R | +0.646 ± 0.041 | 18, 0 | +0.805 ± 0.044 | 17, 0 |
| the waiter, C − R | +0.618 ± 0.032 | 19, 0 | +0.815 ± 0.035 | 19, 0 |
| the explorer, C − R | +0.900 ± 0.042 | 19, 0 | +1.124 ± 0.044 | 20, 0 |
| the waiter, M − (C + R)/2 | +0.155 ± 0.022 | 9, 0 | +0.190 ± 0.025 | 7, 0 |
| the explorer, M − (C + R)/2 | +0.196 ± 0.033 | 5, 0 | +0.243 ± 0.033 | 10, 0 |
| explorer − waiter, M | +0.194 ± 0.033 | 10, 4 | +0.114 ± 0.033 | 7, 5 |
| explorer − waiter, R | +0.012 ± 0.028 | 2, 4 | −0.094 ± 0.026 | 2, 6 |

| arm (means over the 20 cells) | fitness | robust | lived (s) | blows | floor looked at |
|---|---|---|---|---|---|
| X0U3WKR | 0.560 | 0.262 | 5098 | 8.32 | 0.679 |
| X0U3WKCR (exp125) | 1.179 | 1.077 | 6755 | 8.39 | 0.741 |
| X0U3WKCRM | 1.024 | 0.859 | 6484 | 10.24 | 0.728 |
| X0U3WF8DKR | 0.572 | 0.168 | 4987 | 10.48 | 0.758 |
| X0U3WF8DKCR (exp125) | 1.472 | 1.292 | 6631 | 12.57 | 0.871 |
| X0U3WF8DKCRM | 1.218 | 0.973 | 6358 | 15.08 | 0.849 |

- The waiter's loss to M, 0.154, is 0.097 ± 0.020 less energy (it eats at 0.063 ± 0.016 fewer chargers and lives
  271 ± 48 s less), 0.051 ± 0.003 in blows (1.85 ± 0.15 more an episode) and 0.006 in touching. The explorer loses
  more: 2.51 ± 0.20 more blows, 0.10 ± 0.02 fewer chargers, 2.2 ± 0.3 points less of the floor looked at.
- By cell, the waiter loses nothing to M in the home (+0.00 at k0, −0.03 at k0.5) and in flats 8 and 9 at k0.5
  (+0.02, +0.00), and most in flat 3 (−0.47 at k0, −0.40 at k0.5). The explorer loses 0.05 to 0.55 in every cell but
  flat 1 at k0.5 (+0.16).
- Under M the explorer loses to the waiter in flats 3 (−0.19 at k0, −0.26 at k0.5), 4 (−0.26, −0.33) and 5 (−0.25,
  −0.43), as with the exact camera in exp125, and a little in flat 7 at k0.5 (−0.09); exp129 gives flats 3–5 more
  chargers. It finds 0.52 ± 0.01 more plates and strikes 4.84 ± 0.17 more blows.
- Without the camera the explorer finds 0.33 ± 0.01 more plates than the waiter but strikes 2.16 ± 0.12 more blows,
  and gains +0.012 ± 0.028 (robust −0.094 ± 0.026).
- The check (the home, arena 2000118, k0.5, nominal; `runs/chk128`): with the exact camera the waiter's map holds 352
  occupied cells, 5 % of them 0.1 m or more from a true surface (score 1.160, exp125's check's); with the measured
  camera 301 cells, 15 % (14 % at 0.1 to 0.3 m, 1 % at 0.3 to 0.6 m), score 1.092. Its walls blur and the right
  room's lower wall is mostly missing (from beyond 1.5 m the measured camera misses half of the places, at every
  look), but it eats at the same plates by the same route. Awake, its frontier lay on the floor 93 % of the time (96 %
  with the exact camera).

Judged now:

- In the check arena more of X0U3WKCRM's occupied cells lie 0.1 m or more from a true surface: yes, 15 % against 5 %
  (80 %).
- X0U3WKCRM loses to X0U3WKCR: yes, −0.154 ± 0.022 (80 %).
- X0U3WKCRM beats X0U3WKR: yes, +0.464 ± 0.031 (65 %).
- X0U3WKCRM keeps more than half of what the camera adds to the waiter: yes, three quarters (+0.464 of +0.618; M −
  (C + R)/2 +0.155 ± 0.022) (40 %).
- X0U3WF8DKCRM beats X0U3WKCRM: yes, +0.194 ± 0.033 (40 %).
- X0U3WKCRM strikes more often an episode than X0U3WKCR: yes, 1.85 ± 0.15 more blows (75 %).
- X0U3WF8DKR beats X0U3WKR: no, +0.012 ± 0.028 (25 %).

By the plan's rule the measured camera, keeping more than half of the camera's gain, goes on the robot as it is
(SegFormer streamed to the Mac first, on the Pi 5 later), and the next pupils learn under it: from exp130 on,
`--camera-measured` is part of the world, with exp129's chargers.

![exp128: what the exact and the measured camera add over none, by flat, for the waiter and the explorer; each arm's fitness and blows](images/exp128-measured-camera.png)

![exp128's check: the waiter's map in the home's arena 2000118 with the exact and with the measured camera (red: the map's occupied cells; grey: the true surfaces)](images/exp128-measured-camera-map.png)

**Lessons.**

- The map stands a camera whose errors do not average out better than I expected (40 % on keeping half of its gain;
  it kept about three quarters). The errors cost life (the waiter lives 271 s less) and blows; the plates found fall
  by only 0.06 to 0.10 an episode.
- Exploring pays through the camera: without it the explorer finds a third of a plate more and gains nothing.

## 129. A charger per 12 m² of rooms (2026-12-20, done: exploring pays in every flat; adopted)

**Question.** Every flat has 4 chargers, whatever its size: from 8.4 m² of rooms per charger in flat 2 to 30.2 m² in
flat 5; the home has 11.7 m². In exp125 the explorer (X0U3WF8DKCR) scored more than the waiter (X0U3WKCR) in the home
and the five flats of about its density (8.4 to 13.4 m² a charger), by +0.37 to +0.96 batteries a cell, but less in
flats 3, 4 and 5 (16.7 to 30.2 m²; −0.19 to −0.40), and in flat 7 (16.6 m²) it was not clearly ahead (+0.03 and
+0.24). Should the world be set so that exploring pays in any flat, whatever its plan, say with every two chargers at
most some distance apart? A study of the world's set-up (the world audit, by a background agent; below) says yes to
the aim but no to that rule: give every flat the home's density. With as many chargers as its floor needs, does
exploring pay in the big flats too?

Seen before this plan, from the world audit (its numbers checked against its files and exp125's tables):

- The placement works as written: every plate is reachable, and `--apart` kept the tags out of each other's sight in
  all 640 of exp125's arenas.
- One plate cannot keep a robot: it refills 1.04 batteries an hour, and a robot lying uses 1.80. In the audit's model
  a robot that knows only the plate nearest its start dies in 92–97 % of the arenas; knowing the two nearest, it still
  scores below zero in every flat but flat 2, and it takes three to gain. So the picture of a desert with two oases,
  where the best is to find the nearest and live by it, does not hold here: the robot has to know three.
- Exploring loses in flats 3–5 mostly because its search succeeds too rarely. Among the arenas where both teachers
  live the 2 hours, the explorer eats from more plates than the waiter in 37 %, 41 % and 22 % of them in flats 3, 4
  and 5, against 73 % in the six small flats; to break even it needs 58–60 %. Had its search there succeeded as often
  as in the small flats, Δ in flats 3–5 would be +0.21 instead of −0.33; had a find been worth as much, −0.15.
- A rule like "every two chargers within 8 or 10 m of path of each other" bunches the chargers. In flats 4 and 5,
  34–41 % of the floor then lies in spaces (rooms joined without a door) that hold no charger, against 29–30 % now,
  and the start lies 4.0 to 5.5 m from the nearest plate (median), against 2.9 and 3.5 m now. And in exp125's own
  compact arenas of flats 3 and 4 (a tour of the 4 plates under 20 m, as in the small flats) exploring still lost:
  Δ −0.06 over 28 paired lives. Rejected.
- Recommended: the home's density everywhere, N = max(4, round(rooms m² / 12)). The home and flats 1, 2, 6, 8 and 9
  keep 4 chargers and their arenas; flats 3 and 7 get 6, flat 4 7, flat 5 10. The start then lies 1.7 to 2.3 m from
  the nearest plate (median), and two predictors fitted on exp125's ten flats put Δ (explorer − waiter) in the four
  changed flats at +0.33 to +0.65.
- Touching costs even while the robot lies asleep: anything within 0.34 m of a wall counts, and a plate is 0.42 m from
  its wall, while charging works up to 0.15 m off it. Lying, its servos released, the robot rubs nothing, so that cost
  is invented. In the 37 of exp125's 640 arenas with a plate that touches at its centre, each teacher touched about
  1100 s a life (1.1 batteries), at least 620 to 840 s of it not awake.
- The memory had 4 slots for plates (`planner2d.TAG_LIMIT`): the fifth tag and later ones shared the fourth's slot.

![exp125: exploring's gain by flat against the reachable floor per charger (green: each flat's with a charger per 12 m² of rooms), and against the model's worth of a 4th plate](images/exp129-gain-per-floor.png)

My checks before the runs:

- The code (branch `charger-density`, 9356c1b and fa120c6): the memory has 12 slots; score's tables get
  `contact_awake`, the seconds touching while up and awake; `flat.arena` says so when no draw keeps the tags out of
  each other's sight. With 4 chargers it gives master's rows exactly (the home, k0.5, the explorer, 8 arenas of 15
  minutes); the 84 tests pass.
- `--apart` holds at the new counts too: no tag draw fell back in the 64 development arenas of any flat, at 4 chargers
  or at N.
- A robot that walks into a wall and lies there (the new test, 2 minutes) touches 113 s, under 1 s of them awake; one
  that keeps pressing on touches as long, all of it awake.
- A smoke in flat 5 with 10 chargers, k0, 8 arenas of 30 minutes: the waiter +0.49 ± 0.14, the explorer +0.86 ± 0.15;
  the explorer ate at 4 or 5 plates in 7 of the 8.

**Setup.** `--foods N`, the chargers in the flat (4 by default): flats 3 and 7 with 6, flat 4 with 7, flat 5 with 10.
exp125's two teachers with exp125's command and `--foods N`: k0 and k0.5, 2 hours, the 64 development arenas, nominal
and robust; 16 runs on pc2, from a second clone at the branch. The other twelve cells stay exp125's, their arenas
unchanged. Check: both teachers in the home at k0 with 4 chargers, on the Mac like exp125's: their rows must be
exp125's but for the new column. `runs/exp129/exp129-<arm>-<flat>-k<0|05>-s7200.{tsv,txt}`; in each cell the explorer
against the waiter, paired per arena (`spider.paired --cells`), and each teacher against itself in exp125, paired by
seed (the same start, other chargers). The explorer still stops its fed search once it knows 4 plates. With more
chargers the flat holds more charge, so both teachers should score more; Δ compares them in the same world.

**Expected** (nominal; per cell; "beats" beyond twice the standard error):

- The home check gives exp125's rows: 85 %.
- The waiter scores more than in exp125 in all 8 changed cells: 85 %.
- In flat 5 at k0 the waiter dies in under 25 % of the arenas (56 % in exp125): 75 %.
- At k0 the explorer scores more than the waiter (Δ > 0): flat 3 70 %, flat 4 70 %, flat 5 65 %, flat 7 75 %.
- At k0 the explorer beats the waiter in at least 3 of the 4 flats: 50 %.
- Over the 8 changed cells Δ averages +0.2 to +0.7: 50 %.
- In flat 5 at k0.5 (each plate known from the start with a chance of a half: 5 of the 10 on average) |Δ| < 0.2: 70 %.
- In flat 5 at k0 the explorer eats from 4 plates or more in at least 60 % of the arenas (8 % in exp125): 85 %.
- With exp125's twelve other cells, Δ averages more than exp125's +0.29 over the 20: 85 %.
- Leaving out the touching asleep (the fitness plus 0.001 a second of `contact − contact_awake`) moves Δ by less than
  0.1 in every changed cell: 70 %.

If the waiter gains and exploring pays at k0 in 3 of the 4 flats, the density goes into the world for training:
`flat.worlds` takes a count per flat (padding the tag arrays), the branch merges, and the next teachers and pupils
learn in the denser world. If the waiter gains but exploring still loses, the search itself fails, not only for want of
chargers: next, a teacher whose fed search gives up after a while, and `spider.map_diag` on where the failed searches
go. If the waiter does not gain, something else is wrong: `map_diag` first. If the home check fails, find out why
before reading the rest. If leaving out the touching asleep moves Δ by 0.1 or more anywhere, the score leaves it out
from the next experiments on, in training and judging alike.

**Actual (16:05 on 20.12).** 9 of the 10 Expected hold. With a charger per 12 m² of rooms exploring pays in all four
big flats: at k0 the explorer beats the waiter in each, by +0.63 to +0.82, where in exp125 it lost or tied. Over the 8
changed cells Δ goes from −0.21 ± 0.05 to +0.50 ± 0.05, and over all 20 cells from +0.29 to +0.58 ± 0.03. Both teachers
gain, the explorer more, and in flat 5 at k0 the waiter dies in 9 % of the arenas instead of 56 %. The one miss: in
flat 3 at k0, leaving out the touching asleep moves Δ by −0.104 ± 0.068, just past the 0.1 the plan set. The explorer
against the waiter, paired per arena:

| cell | chargers | Δ, exp125 | Δ, exp129 | robust, exp129 | the explorer at 4 plates or more, exp125 → exp129 |
|---|---|---|---|---|---|
| 3 k0 | 6 | −0.38 ± 0.12 | +0.65 ± 0.20 | +0.82 ± 0.17 | 45 → 77 % |
| 3 k0.5 | 6 | −0.29 ± 0.14 | +0.25 ± 0.09 | +0.42 ± 0.11 | 56 → 94 % |
| 4 k0 | 7 | −0.19 ± 0.13 | +0.63 ± 0.16 | +0.60 ± 0.16 | 41 → 81 % |
| 4 k0.5 | 7 | −0.40 ± 0.12 | +0.45 ± 0.12 | +0.37 ± 0.09 | 45 → 97 % |
| 5 k0 | 10 | −0.39 ± 0.09 | +0.75 ± 0.14 | +0.64 ± 0.16 | 8 → 78 % |
| 5 k0.5 | 10 | −0.31 ± 0.12 | −0.04 ± 0.03 | −0.06 ± 0.06 | 25 → 94 % |
| 7 k0 | 6 | +0.03 ± 0.16 | +0.82 ± 0.14 | +0.86 ± 0.15 | 53 → 84 % |
| 7 k0.5 | 6 | +0.24 ± 0.17 | +0.51 ± 0.13 | +0.46 ± 0.14 | 64 → 94 % |
| the 8 cells | | −0.21 ± 0.05 | +0.50 ± 0.05 | +0.51 ± 0.05 | |
| the 20 cells (12 unchanged) | | +0.29 ± 0.03 | +0.58 ± 0.03 | +0.50 ± 0.03 | |

Each teacher against itself in exp125 (nominal means; the gain paired by seed: the same start, other chargers):

| cell | the waiter | it died | the explorer | it died |
|---|---|---|---|---|
| 3 k0 | 1.06 → 1.31, +0.26 ± 0.16 | 9 → 2 % | 0.67 → 1.96, +1.29 ± 0.27 | 16 → 2 % |
| 3 k0.5 | 1.31 → 2.51, +1.21 ± 0.21 | 5 → 0 % | 1.01 → 2.76, +1.74 ± 0.26 | 12 → 3 % |
| 4 k0 | 0.49 → 1.34, +0.86 ± 0.21 | 20 → 3 % | 0.30 → 1.98, +1.68 ± 0.26 | 27 → 8 % |
| 4 k0.5 | 0.92 → 3.00, +2.08 ± 0.28 | 12 → 3 % | 0.52 → 3.44, +2.92 ± 0.24 | 20 → 2 % |
| 5 k0 | −0.28 → 1.14, +1.42 ± 0.16 | 56 → 9 % | −0.67 → 1.89, +2.56 ± 0.20 | 67 → 12 % |
| 5 k0.5 | 0.37 → 4.50, +4.13 ± 0.33 | 27 → 3 % | 0.06 → 4.46, +4.41 ± 0.35 | 39 → 5 % |
| 7 k0 | 0.79 → 1.44, +0.66 ± 0.17 | 14 → 2 % | 0.81 → 2.27, +1.45 ± 0.31 | 17 → 3 % |
| 7 k0.5 | 1.11 → 2.39, +1.29 ± 0.24 | 5 → 2 % | 1.34 → 2.90, +1.56 ± 0.23 | 9 → 2 % |

- Why the search pays now, in the world audit's terms (arenas where both teachers live the 2 hours): at k0 it succeeds
  (the explorer eats from more plates than the waiter) in 65, 73, 79 and 82 % of them in flats 3, 4, 5 and 7, against
  35, 49, 19 and 55 % in exp125. A success is worth +1.2 to +1.4 batteries (+0.04 to +0.96 before), and a failure
  costs 0.56 to 0.78 (0.89 to 1.02). So the share it must reach to break even falls from 0.52–0.96 to 0.30–0.39, and
  it clears it by 0.3 to 0.45. Pooled with k0.5, as the audit pooled, that share falls from 0.47–0.60 to 0.09–0.18,
  but partly for a dull reason: at k0.5 the explorer often knows 4 plates from the start and does not search, and an
  arena without a search counts as a failure that costs nothing.
- So in flat 5 at k0.5 (5 of its 10 plates known from the start, on average) the explorer's rows equal the waiter's in
  60 of the 64 arenas (59 robust): its fed search stops at 4 plates. Δ ≈ 0 there says nothing of exploring.
- Pooled over k0 and k0.5, Δ is +0.45 in flat 3, +0.54 in flat 4, +0.35 in flat 5 and +0.66 in flat 7; the audit's
  two predictors gave +0.37 to +0.65, +0.33 to +0.57, +0.37 to +0.46 and +0.36 to +0.65. The four flats now sit among
  the six small ones (right of the figure).
- Leaving out the touching asleep (`contact − contact_awake`) raises the waiter's score by 0.02 to 0.22 a cell and the
  explorer's by 0.02 to 0.14. Δ moves by −0.104 ± 0.068 in flat 3 at k0 and by less than 0.07 in the other cells
  (robust: +0.100 ± 0.075 in flat 4 at k0, less than 0.07 elsewhere).
- The home check (the Mac, the branch's code, 4 chargers): each teacher's 128 rows (64 arenas, nominal and robust) are
  exp125's on all 27 of its columns; only the new `contact_awake` is added.

Judged now:

- The home check gives exp125's rows: yes, 128 of 128 for each teacher (85 %).
- The waiter scores more than in exp125 in all 8 changed cells: yes, by +0.26 ± 0.16 (flat 3, k0) to +4.13 ± 0.33
  (flat 5, k0.5) (85 %).
- In flat 5 at k0 the waiter dies in under 25 % of the arenas: yes, 9 % (75 %).
- At k0 the explorer scores more than the waiter: yes in all four, flat 3 +0.65 (70 %), flat 4 +0.63 (70 %), flat 5
  +0.75 (65 %), flat 7 +0.82 (75 %).
- At k0 the explorer beats the waiter in at least 3 of the 4 flats: yes, in all 4, by 3.2 to 5.7 standard errors
  (50 %).
- Over the 8 changed cells Δ averages +0.2 to +0.7: yes, +0.50 ± 0.05 (50 %).
- In flat 5 at k0.5 |Δ| < 0.2: yes, −0.04 ± 0.03, but only because the explorer seldom searches there (70 %).
- In flat 5 at k0 the explorer eats from 4 plates or more in at least 60 % of the arenas: yes, 78 % (85 %).
- With exp125's twelve other cells, Δ averages more than exp125's +0.29 over the 20: yes, +0.58 ± 0.03 (85 %).
- Leaving out the touching asleep moves Δ by less than 0.1 in every changed cell: no, −0.104 ± 0.068 in flat 3 at k0
  (70 %).

By the plan's rules both changes go into the world, in b7684df (merged into master): `--charger-area 12` gives a flat
max(4, round(its rooms' m² / 12)) chargers (the home and flats 1, 2, 6, 8 and 9 keep 4; flats 3 and 7 get 6, flat 4 7,
flat 5 10; `flat.worlds` pads a batch's tag arrays with absent tags, never known and holding no charge), and
`--touch-awake` charges the touching only while the robot is up. Both are flags, so the old commands give their old
rows: flat 3 with `--charger-area 12` gives `--foods 6`'s rows byte for byte. From exp130 on, training and judging use
both, with exp128's measured camera.

![exp129: exploring's gain in the four big flats with 4 chargers and with a charger per 12 m² of rooms; each teacher's score; the gain against the reachable floor per charger](images/exp129-charger-density.png)

**Lessons.**

- The audit's numbers found the fix, not its picture: a desert with two oases suggested living by the nearest plate,
  but one plate refills 1.04 batteries an hour and a robot lying uses 1.80, so it takes three plates to gain.
- A break-even has two sides. In the big flats the search did not only fail too often: a find was worth too little.
  More chargers raised both, at k0 the share of searches that succeed from 0.19–0.55 to 0.65–0.82 and what a success
  is worth from +0.04–0.96 to +1.2–1.4.
- Before pooling cells, check that every arena runs what is measured: in flat 5 at k0.5 the explorer hardly ever
  searched, and its arenas made the pooled break-even look better than any search earned.

## 130. The explorer's pupil in the adopted world (2026-12-20, done: it beats exp127's pupil; the new candidate)

**Question.** Since exp128 and exp129 the world for training and judging has a charger per 12 m² of rooms
(`--charger-area 12`), counts touching only while the robot is up and awake (`--touch-awake`) and gives the robot the
measured camera (`--camera-measured`). exp127's explorer's pupil, PWF8DKCRS, learned in the old world: 4 chargers in
every flat, the exact camera, touching charged while asleep too. Does a pupil distilled from the same teacher in the
new world do better there than exp127's? How close does it come to its teacher, and does it still beat the waiter?

Seen before this plan:

- In exp127 (the old world) PWF8DKCRS scored 1.354 (its seeds 1–3, their mean, over the 20 cells) and its teacher
  X0U3WF8DKCR 1.472: −0.119 ± 0.031. It beat the waiter X0U3WKCR by +0.175 ± 0.028 and the waiter's pupil by
  +0.342 ± 0.025. It looked at as much floor as its teacher (0.872 and 0.871; at k0 0.916 and 0.918) and ate at as
  many plates (3.61 and 3.61). It lost by eating less: 1.26 meals an episode fewer, 1.15 ± 0.10 lie-downs fewer,
  0.35 ± 0.04 batteries taken less.
- In exp128 (4 chargers) the measured camera cost the explorer 0.25 and the waiter 0.15; under it the explorer beat the
  waiter by +0.194 ± 0.033 over the 20 cells, losing in flats 3–5.
- In exp129 (the exact camera) the explorer beat the waiter by +0.579 ± 0.032 over the 20 cells with a charger per
  12 m².
- The code (master at b7684df): exp127's pupil gives the same rows there as at 546ff11, before the change (flat 7,
  k0.5, 4 chargers, 2 arenas of 2 hours). An arena's row depends on the batch it runs in, though, since the noise comes
  from one generator per batch: the same arena gives other rows in a batch of 2 than in one of 4. So such a check must
  repeat the batch; exp127's rows came from batches of 64, and every arm here runs in those.
- A short distil in the training flats with the three flags runs, and its arguments record them.

**Setup.** Every arm scored in the new world: exp127's scoring command with `--charger-area 12 --touch-awake
--camera-measured`; 20 cells (the home and flats 1–9, k0 and k0.5), the 64 development arenas of 2 hours, nominal and
robust; `runs/exp130/exp130-<arm>-<flat>-k<0|05>-s7200.{tsv,txt}`.

- PWF8DKCRSM: exp127's distil of the explorer (its teacher's flags, `--plates-known --sense-charged`, seeds 1–3) with
  the three flags; on pc2, each followed by its distil_fit and its 20 cells.
- PWF8DKCRS: exp127's three pupils as they are (pc2: s1 and s3; the Mac: s2).
- The two teachers in the new world, X0U3WF8DKCRM and X0U3WKCRM (exp128's names), on pc2.

Pupils count as the mean of their 3 seeds, paired per arena (`spider.paired --cells`). The waiter's pupil is left out:
in exp127 it lost to the explorer's by 0.34, and the new world favours exploring more. The bar for the explorer's
pupil is the waiter itself.

**Expected** (nominal; over the 20 cells; "beats" beyond twice the standard error):

- The explorer beats the waiter: 95 %; by +0.3 to +0.6: 65 %.
- At k0 the explorer beats the waiter in each of flats 3, 4 and 5: 50 %.
- The new pupil beats the waiter: 85 %.
- The new pupil beats exp127's: 55 %.
- The new pupil comes within 0.1 of its teacher: 25 %.
- exp127's pupil falls further behind the teacher than in exp127 (below −0.119): 70 %.
- At k0 the new pupil looks at as much floor as its teacher (within 0.03): 80 %.
- The new pupil still lies down less often than its teacher, by 0.5 an episode or more: 80 %.

If the new pupil beats exp127's, it becomes the candidate for the robot's brain. If not, exp127's pupil stays the
candidate: distilling again in the new world does not pay by itself. If the new pupil does not beat the waiter, the
exploring gets lost in the distilling under the measured camera; its distil_fit and the cells show where. Either way
the next step is the missing lie-downs, which cost exp127's pupil about 0.35 batteries an episode.

**Actual (17:20 on 20.12).** 7 of the 8 Expected hold; the one that fails was the long shot. Distilled in the adopted
world, the explorer's pupil PWF8DKCRSM beats exp127's there by +0.077 ± 0.021 and becomes the candidate for the robot's
brain. Like exp127's, it trails its teacher, by 0.14, lying down and eating less. Nominal, over the 20 cells, paired per
arena; a pupil is the mean of its 3 seeds:

| pair | fitness | cells won, lost | meals | lie-downs | batteries taken | lived |
|---|---|---|---|---|---|---|
| the explorer − the waiter | +0.471 ± 0.031 | 18, 0 | +2.263 ± 0.081 | +4.288 ± 0.081 | +1.080 ± 0.031 | −33 ± 11 s |
| the new pupil − the waiter | +0.330 ± 0.028 | 13, 0 | +0.919 ± 0.097 | +2.881 ± 0.087 | +0.723 ± 0.038 | −26 ± 25 s |
| the new pupil − exp127's | +0.077 ± 0.021 | 4, 0 | +0.235 ± 0.070 | −0.161 ± 0.061 | +0.087 ± 0.028 | +86 ± 21 s |
| the new pupil − the explorer | −0.141 ± 0.031 | 0, 5 | −1.344 ± 0.102 | −1.407 ± 0.090 | −0.357 ± 0.040 | +7 ± 27 s |
| exp127's − the explorer | −0.218 ± 0.032 | 0, 8 | −1.580 ± 0.106 | −1.246 ± 0.094 | −0.444 ± 0.042 | −79 ± 30 s |

- The explorer beats the waiter (95 %): yes, by +0.471 ± 0.031. By +0.3 to +0.6 (65 %): yes.
- At k0 it beats the waiter in each of flats 3, 4 and 5 (50 %): yes, by +0.421 ± 0.151, +0.806 ± 0.129 and
  +0.378 ± 0.137.
- The new pupil beats the waiter (85 %): yes, by +0.330 ± 0.028; each seed by +0.32 to +0.34.
- The new pupil beats exp127's (55 %): yes, by +0.077 ± 0.021. Each new seed trails the teacher by less (0.129 to
  0.148) than any of exp127's (0.161 to 0.263).
- The new pupil comes within 0.1 of its teacher (25 %): no, −0.141 ± 0.031.
- exp127's pupil falls further behind its teacher than −0.119 (70 %): yes, −0.218 ± 0.032.
- At k0 the new pupil looks at as much floor as its teacher (80 %): yes, 0.839 and 0.836 (the waiter 0.728).
- The new pupil lies down less often than its teacher by 0.5 an episode or more (80 %): yes, by 1.407 ± 0.090, 15.62
  times an episode against 17.03.

More:

- The robust world agrees: the new pupil beats the waiter by +0.210 ± 0.029 and exp127's by +0.059 ± 0.023, and trails
  its teacher by 0.129 ± 0.032.
- The new pupil lives longer than exp127's: as long as its teacher (+7 ± 27 s), where exp127's dies sooner
  (−79 ± 30 s).
- With the pupil driving (`spider.distil_fit`), its commands are within 0.1 of the teacher's in 0.654 of the decisions
  awake (exp127's, in the old world: 0.641) and 0.985 of those asleep after a charge (0.973). Before any charge s1 lies
  on where the teacher would get up in 0.217 of those decisions (6.5 % of all); s2 and s3 do not, and s1 scores as
  they do.
- The explorer's gain over the waiter fell from +0.579 ± 0.032 in exp129 (the exact camera, touching charged asleep
  too) to +0.471 ± 0.031, about what exp128's camera costs (0.25 to the explorer, 0.15 to the waiter) predict.

![exp130: the new pupil against the waiter, exp127's pupil and its teacher, the explorer against the waiter and
exp127's pupil against the teacher, by flat; distil_fit with the pupil driving; the floor looked at, at k0; the
lie-downs an episode](images/exp130-pupils-in-the-adopted-world.png)

**Lessons.**

- A pupil should be distilled again in each new world: here that paid +0.077 and a longer life, though the teacher and
  the pupil's inputs stayed the same.
- What the pupil loses to its teacher did not change with the world: about 1.4 lie-downs and 1.3 meals an episode.
  exp131 tests whether a teacher whose calls do not clash closes it.

## 131. The teacher holds its call to get up (2026-12-20, done: the pupil lies on more, not less; dropped)

**Question.** exp127's explorer's pupils sometimes lie on after a charge stops where their teacher gets up to go to
a plate lit elsewhere, and then lie there for a quarter of an hour. The teacher calls to get up only at the decision
the charge stops; on the next decisions (the robot getting up, or a pupil that lay on) it says "lie on and wait", as
it does in its waits. So each such meal shows the pupil one call to get up next to two calls to lie on with nearly
the same inputs, and a pupil that missed the call is told to lie on. Does a teacher that holds its call for 10
decisions more while the robot still lies (`--teach-hold-rise 10`, 928280b) give a pupil that misses fewer of them
and eats more?

Seen before this plan:

- `spider.distil_fit --events` (4f3f5b0) on exp127's pupils PWF8DKCRS s1–s3, 32 episodes of 2 hours in the training
  flats (4 chargers, the old world), each driver:

  | an episode | teacher | s1 | s2 | s3 |
  |---|---|---|---|---|
  | meals | 15.75 | 15.44 | 16.03 | 14.62 |
  | lie-downs | 13.44 | 13.81 | 13.78 | 13.41 |
  | calls to get up as a charge stops | 10.22 | 10.69 | 10.56 | 10.00 |
  | of them got up late | — | 0.19 | 0.03 | 0.50 |
  | lying on after each late one (s) | — | 1158 | 879 | 930 |
  | rises where the teacher lies on | 0 | 0.56 | 0.88 | 1.38 |
  | lies down where the teacher stays up | 0 | 2.44 | 1.69 | 2.75 |

  The late get-ups are the largest loss that can be fixed: about 465 s of lying on an episode in s3, 220 s in s1,
  26 s in s2. The lie-downs where the teacher stays up all happen within 0.4 m of a plate and cost seconds each.
- Where the pupil's error lies (exp127 s3, 8 episodes): the sleep output holds 71 % of its squared error when the
  teacher drives (0.0118 of 0.0166 a decision, 0.0093 of it while lying) and 67 % when the pupil drives. Weighting
  the sleep output more would not resolve calls that contradict each other, so there is no such arm.
- How the calls clash (the explorer driving, 8 episodes in the training flats, 57,600 decisions): lying after a
  charge, not charging, with a lit plate known farther than 0.1 m, it called to get up at all 116 decisions where a
  charge stopped, and to lie on at the 232 decisions of getting up after them, which differ from the stop's inputs
  only in the sonar (by 0.24 of its range on average; the battery is 0.88 in all three). Later it called to lie on
  (its waits), all but 18 times: 345 decisions 11–100 after a stop (the battery 0.73), 11,260 later (0.54). A pupil
  that lies on past the stop keeps the stop's inputs and is told to lie on, so a single decision teaches it to get
  up. With the hold the 232 become calls to get up, and nothing else changes while the teacher drives.
- The hold cannot change the teacher's own driving: the world ignores the wish while the robot gets up, and the
  memory's emptied rule reads the call made while the charge was on. Checked on pc1: the explorer teacher scored with
  and without the hold, flat 1, k0.5, 8 arenas, must give the same table.
- The control is exp130's PWF8DKCRSM, distilled at b7684df. The code since then changed only `spider.distil_fit` and
  the distil without `--like`, so with the hold off a distil is the same.
- A hold longer than 10 decisions would also overrule the teacher's waits: lying on after a charge, it stays even
  when a plate elsewhere comes due to relight, and such a wait looks to the pupil like the decisions after a stop.

**Setup.** In the adopted world, scored as in exp130 (its 20 cells, nominal and robust;
`runs/exp131/exp131-<arm>-s<seed>-<flat>-k<0|05>-s7200.{tsv,txt}`):

- PWF8DKCRSMH: exp130's distil of PWF8DKCRSM with `--teach-hold-rise 10`, seeds 1–6 (the Mac: s1, s2; pc1: s3;
  pc2: s4–s6).
- PWF8DKCRSM, the control: exp130's seeds 1–3 (their cells from exp130) and seeds 4–6 distilled here on pc2 with the
  same command.
- Every pupil gets `spider.distil_fit --events` (32 episodes; its teacher from its own run, so the holding one for
  PWF8DKCRSMH).

The arms count as the mean of their 6 seeds, paired per arena (`spider.paired --cells`).

**Expected** (nominal; over the 20 cells; "beats" beyond twice the standard error):

- The hold leaves the teacher's driving as it was: the check's two tables are equal, and so are the teacher's events
  in the distil_fit of each arm's seeds 4–6 (all on pc2): 95 %.
- The control lies on after late get-ups at a stop (late ones × lying on after each) for 100 s an episode or more in
  at least half of its seeds: 60 %.
- PWF8DKCRSMH lies on after late get-ups at a stop for 60 s an episode or less in every seed: 50 %.
- PWF8DKCRSMH lies on after late get-ups at a stop less than the control, mean over the seeds: 80 %.
- PWF8DKCRSMH rises where its teacher lies on more often than the control, by 0.5 an episode or more: 25 %.
- PWF8DKCRSMH eats more than the control in distil_fit (pupil driving, mean over the seeds): 65 %.
- PWF8DKCRSMH scores higher than the control: 65 %; beats it: 20 %; loses to it: 10 %.

If PWF8DKCRSMH lies on less after a stop and does not score lower than the control, the hold joins the distil's
flags. If it lies on as much, the calls also clash in the waits, beyond the 10 decisions; the next try would tell the
pupil how long ago the charge stopped, or score a teacher that gets up during a wait when a plate elsewhere comes due.
If it scores lower, its distil_fit shows where it rises where the teacher lies on.

**Actual (20:10 on 20.12).** Most of the Expected fail. The hold makes the pupils lie on more after a stop, not less,
and they score a little lower. The hold does not join the distil's flags. The control seldom got up late to begin
with: 0.08 times an episode in this world, so there was little to win here.

`spider.distil_fit --events`, the pupil driving, 32 episodes of 2 hours in the training flats; the mean of the 6 seeds
(the teacher, driving the same episodes, is the same in all 12 runs):

| an episode | teacher | PWF8DKCRSM (the control) | PWF8DKCRSMH |
|---|---|---|---|
| meals | 20.44 | 20.61 | 19.71 |
| lie-downs | 16.69 | 17.07 | 16.80 |
| got up late as a charge stops | — | 0.08 | 0.31 |
| lying on after late get-ups (s) | — | 50 | 183 |
| rises where the teacher lies on | 0 | 0.46 | 1.02 |
| lies down where the teacher stays up | 0 | 2.27 | 3.95 |

The seconds lain on after late get-ups, per seed s1–s6: the control 79, 0, 17, 32, 120 and 50; PWF8DKCRSMH 84, 180,
45, 0, 415 and 374.

The scores, over the 20 cells, paired per arena; the arms are the mean of their 6 seeds:

| pair | nominal | cells won, lost | robust | meals | lived (s) |
|---|---|---|---|---|---|
| PWF8DKCRSMH − PWF8DKCRSM | −0.032 ± 0.015 | 1, 2 | +0.007 ± 0.015 | −0.161 ± 0.050 | −45 ± 14 |
| PWF8DKCRSMH − X0U3WF8DKCRM | −0.188 ± 0.030 | 0, 8 | −0.117 ± 0.031 | −1.552 ± 0.096 | −53 ± 24 |
| PWF8DKCRSM − X0U3WF8DKCRM | −0.156 ± 0.030 | 0, 6 | −0.124 ± 0.031 | −1.391 ± 0.098 | −8 ± 25 |

Per seed, PWF8DKCRSMH − PWF8DKCRSM (nominal) is −0.047, −0.017, −0.046, +0.035, +0.026 and −0.143 (each ± 0.035 to
0.038; s6 lost 5 cells, the others at most one). So the seeds spread more than the arenas: over the seeds the mean is
−0.032 ± 0.026.

- The hold leaves the teacher's driving as it was (95 %): yes. The check's two tables are the same, and so are the
  teacher's lines in all 12 distil_fits, on three machines.
- The control lies on for 100 s an episode or more in at least half its seeds (60 %): no, in one of six (s5, 120 s).
  exp127's pupils lay on for up to 465 s an episode, but in the old world with 4 chargers.
- PWF8DKCRSMH lies on for 60 s an episode or less in every seed (50 %): no, in two of six.
- PWF8DKCRSMH lies on less than the control (80 %): no, 183 s against 50 s; it gets up late 0.31 times an episode
  against 0.08.
- PWF8DKCRSMH rises where its teacher lies on more often than the control, by 0.5 an episode or more (25 %): yes,
  1.02 against 0.46.
- PWF8DKCRSMH eats more in distil_fit (65 %): no, 19.71 meals against 20.61.
- PWF8DKCRSMH scores higher than the control (65 %): no; beats it (20 %): no; loses to it (10 %): yes, nominal, by
  −0.032 ± 0.015, 2.2 errors (over the seeds, 1.2). The robust world ties.

![exp131: per seed, the pupil whose teacher held its call to get up against the control and each against the explorer;
the difference by flat; in distil_fit, the late get-ups as a charge stops and the seconds lain on after them, per seed;
the lie-downs and meals in the cells](images/exp131-the-teacher-holds-its-call.png)

**Lessons.**

- Measure a loss on the control, in the world the experiment runs in, before aiming a fix at it. The late get-ups were
  measured on exp127's pupils in the old world; exp130's pupils, in the adopted world, seldom get up late. The gap to
  the teacher was in the memory (exp132).
- In DAgger the pupil also drives, and the teacher labels what it would do. A pupil that lies on past a stop is then
  told "get up" for 10 decisions and "lie on" from the 11th, with the same inputs. It cannot tell the two apart,
  and likely learns a call between them: it rises more where the teacher lies on, and gets up late more. A hold needs
  an input that tells how long the call has held.

## 132. The pupil with its teacher's memory (2026-12-20, done: it ties its teacher; the new candidate)

**Question.** exp130's pupil PWF8DKCRSM trails its teacher, the explorer X0U3WF8DKCRM, by 0.141 in the cells: about
1.3 meals and 1.3 sleeps fewer an episode, its sleeps longer. In `spider.distil_fit` it eats nearly as much as the
teacher there. The teacher scored in the cells drives exp93-memory's brain, so it remembers with that brain's
forgetting params; in `spider.distil` and `spider.distil_fit` the teacher drives the pupil's own memory, whose
forgetting params come from the pupil's `--init` (exp93-evolve-from-pupil-s1). The two memories differ: a plate found
dark is held dark 889.0 s, × 1.350 a miss, in exp93-memory's, and 890.5 s, × 1.499 a miss, in the pupil's (growth
0.300 against 0.405). A plate that runs out under the robot counts as a miss (`--dark-when-emptied`), so the
teacher's memory holds it dark for 1200 s and the pupil's for 1335 s, while an emptied charger shows again after
600–1200 s (half of its 1200–2400 s refill). Does the pupil given exp93-memory's memory catch up with its teacher, and
does the teacher given the pupil's memory fall back to the pupil?

Seen before this plan:

- In distil_fit (32 episodes in flats 1–9 at k0.5, half of them robust; exp131's fits of exp130's pupils) the teacher
  drives to 20.44 meals an episode, the pupils s1–s3 to 20.06, 20.09 and 20.19. In exp130's cells at k0.5, flats 1–9,
  the mean of nominal and robust, the pupils eat 20.11, 20.09 and 20.08, as in distil_fit, but the teacher eats
  21.59: 1.15 meals more than the teacher in distil_fit.
- The two teachers differ only in the memory. They run the same rules with the same flags in the same world (the
  distil's args.json against exp93-memory's and the cells' flags). The senses the distil's pupil has beyond
  exp93-memory's (the plates known, the charge since it lay down) are inputs the rules do not read.
- `spider.graft_memory` (a4312c4) writes a brain with another brain's forgetting params (its last two).

**Setup.** On pc2, scored as in exp130 (its 20 cells, nominal and robust;
`runs/exp132/exp132-<arm>-<flat>-k<0|05>-s7200.{tsv,txt}`):

- PWF8DKCRSMT s1–s3: exp130's pupils with exp93-memory's forgetting params.
- X0U3WF8DKCRMP: the explorer teacher of exp130 (`runs/exp93-memory/champion.npz --teach` with the explorer's flags)
  on exp93-memory's brain with the pupils' forgetting params.
- The controls are exp130's cells of PWF8DKCRSM s1–s3 and X0U3WF8DKCRM. The check: PWF8DKCRSM s1 and X0U3WF8DKCRM
  scored again on flat 1 at k0.5.

Paired per arena (`spider.paired --cells`); the pupils count as the mean of their 3 seeds.

**Expected** (nominal; over the 20 cells; "beats" beyond twice the standard error):

- The check gives exp130's tables: 95 %.
- PWF8DKCRSMT eats more than PWF8DKCRSM: 85 %; by 0.7 meals an episode or more: 60 %.
- Its sleeps are shorter (asleep over sleeps) than PWF8DKCRSM's: 75 %.
- PWF8DKCRSMT scores higher than PWF8DKCRSM: 85 %; beats it: 65 %.
- X0U3WF8DKCRMP scores lower than X0U3WF8DKCRM: 85 %; loses to it: 65 %.
- With the same memory the pupil trails its teacher by less than half of exp130's 0.141 (PWF8DKCRSMT − X0U3WF8DKCRM
  and PWF8DKCRSM − X0U3WF8DKCRMP both above −0.07): 55 %.

If PWF8DKCRSMT beats PWF8DKCRSM, the memory was most of the gap: PWF8DKCRSMT becomes the candidate, the distil takes
the memory of the brain its teacher is scored with, and the memory's two numbers can be tuned for this world (the
first wait against the 600–1200 s an emptied charger takes to show again). If it does not, distil_fit's 32 episodes
are too few to show the gap, and the next step is distil_fit with more of them.

**Actual (18:55 on 20.12).** All the Expected hold. The memory was the whole gap: with exp93-memory's forgetting
params each pupil gains 0.15–0.17 and ties its teacher, and the teacher given the pupils' memory falls back by as much.
PWF8DKCRSMT becomes the candidate. Nominal, over the 20 cells, paired per arena; the pupils are the mean of their 3
seeds. The memories are named as in exp133: m1200x135 is exp93-memory's (1200 s at first, × 1.350 a miss more),
m1335x150 the pupils' (1335 s, × 1.499):

| pair | memories | fitness | cells won, lost | meals | lie-downs |
|---|---|---|---|---|---|
| PWF8DKCRSMT − PWF8DKCRSM | m1200x135 − m1335x150 | +0.163 ± 0.013 | 15, 0 | +1.215 ± 0.048 | +1.353 ± 0.049 |
| X0U3WF8DKCRMP − X0U3WF8DKCRM | m1335x150 − m1200x135 | −0.171 ± 0.018 | 0, 12 | −1.241 ± 0.064 | −1.352 ± 0.062 |
| PWF8DKCRSMT − X0U3WF8DKCRM | both m1200x135 | +0.022 ± 0.031 | 1, 0 | −0.130 ± 0.098 | −0.054 ± 0.084 |
| PWF8DKCRSM − X0U3WF8DKCRMP | both m1335x150 | +0.030 ± 0.028 | 1, 1 | −0.103 ± 0.090 | −0.055 ± 0.077 |
| PWF8DKCRSM − X0U3WF8DKCRM (exp130) | m1335x150 − m1200x135 | −0.141 ± 0.031 | 0, 5 | −1.344 ± 0.102 | −1.407 ± 0.090 |

- The check gives exp130's tables (95 %): yes, both tables are the same files byte for byte.
- PWF8DKCRSMT eats more than PWF8DKCRSM (85 %): yes, by 1.215 ± 0.048 meals an episode; by 0.7 or more (60 %): yes.
- Its sleeps are shorter (75 %): yes, 369 s a lie-down against 405 s.
- PWF8DKCRSMT scores higher than PWF8DKCRSM (85 %) and beats it (65 %): yes, by +0.163 ± 0.013; each seed by
  +0.154 ± 0.017, +0.168 ± 0.018 and +0.166 ± 0.018 (cells won 9, 11 and 13, lost none).
- X0U3WF8DKCRMP scores lower than X0U3WF8DKCRM (85 %) and loses to it (65 %): yes, by −0.171 ± 0.018.
- With the same memory the pupil trails its teacher by less than 0.07 (55 %): yes, it does not trail at all:
  +0.022 ± 0.031 with exp93-memory's memory and +0.030 ± 0.028 with the pupils'.

More:

- The robust world agrees: +0.155 ± 0.012 (won 15, lost 0) and −0.151 ± 0.018 (0, 8); with the same memory the pupil
  against its teacher +0.026 ± 0.032 and +0.023 ± 0.030.
- The means (nominal): PWF8DKCRSMT scores 2.272 against its teacher's 2.250, with 20.79 meals against 20.92 and 16.98
  lie-downs against 17.03. Either brain with the pupils' memory lies down for 405 s a time, with exp93-memory's for
  369–370 s.
- With the same memory the pupil hits things less often than its teacher: 0.80 ± 0.16 blows an episode fewer.

![exp132: the wait the two memories hold a plate dark after each miss in a row, against the time an emptied charger
takes to show again; each brain with the other's memory against itself, and the pupil against its teacher with
different and with the same memories, per seed and the mean; the meals, lie-downs and the mean sleep of each
arm](images/exp132-pupil-with-teachers-memory.png)

**Lessons.**

- The pupil copies its teacher as it drove in the distil, and there the teacher drove the pupil's own memory, a
  teacher 0.171 weaker than the one scored alone. Compare the teacher in `spider.distil` with the teacher scored, not
  only the pupil with the teacher scored.
- The hint was in distil_fit: the teacher ate 1.15 meals an episode fewer there than in the cells. A gap between the
  two teachers is worth chasing before the pupil.
- The memory's two numbers matter as much as all else the pupil missed: a first wait 135 s longer with a steeper
  factor cost 0.17. They were evolved in another world (exp93's), so they are tuned for this one next (exp133); a
  distil's `--init` takes the memory of the brain its teacher is scored with.

## 133. The memory's first wait and its growth (2026-12-20, done: exp93's memory stays; 1200 s is the slowest return)

**Question.** The memory holds a plate found dark regrow · e^(growth · misses) s (`fast_reflex.py`): a plate that
runs out under the robot, or is found dark, gets a miss, and a lit tag seen there clears them. So a plate emptied once
is held dark for its first wait, regrow · e^growth, and each miss more makes the wait e^growth times longer: the
factor. exp93-memory's memory waits 1200 s at first, × 1.350 a miss more; the pupils' (from their `--init`) waits
1335 s, × 1.499. Both were evolved in exp93 (1800 s episodes), where a charge that stops was no miss (no
`--dark-when-emptied`): a plate's wait began only once the robot came back and found it dark. Here it begins when the
plate runs out, and the charger shows again 600–1200 s later. exp132 shows that the score is steep in these numbers.
Which first wait and which factor score best, for the teacher and for the pupil, and does the pupil follow its
teacher?

Seen before this plan (exp132's arms that have ended; its pupils s2 and s3 still run):

- X0U3WF8DKCRMP (the teacher with the pupils' memory) − X0U3WF8DKCRM: −0.171 ± 0.018 over the 20 cells (won 0, lost
  12); meals −1.24, sleeps −1.35, asleep +59 s an episode.
- PWF8DKCRSMT s1 (exp130's pupil s1 with exp93-memory's memory) − PWF8DKCRSM s1: +0.154 ± 0.017 (won 9, lost 0);
  meals +1.15. Against the teacher X0U3WF8DKCRM it scores +0.006 ± 0.038.
- At a fixed first wait the factor changes only the waits after a plate is found still dark once its first wait is
  over (a second miss).

**Setup.** `spider.graft_memory` (with `--hold` and `--factor` since 568a99c) makes the brains from two:

- the teacher: exp93-memory's brain, scored with `--teach` and the explorer's flags, as X0U3WF8DKCRM;
- the pupil: PWF8DKCRSMT s1 (`runs/exp132-PWF8DKCRSMT-s1`).

Each gets five memories, named `<brain>-m<first wait>x<100 × factor>`:

- first wait 600, 900 and 1500 s at the factor 1.350 (`--hold` only; growth 0.300 kept): m600x135, m900x135,
  m1500x135;
- factor 1.0 and 1.8 at the first wait 1200 s (`--factor` only): m1200x100, m1200x180.

Two memories are already scored: m1200x135 is X0U3WF8DKCRM (exp130) and PWF8DKCRSMT s1 (exp132), and m1335x150 is
X0U3WF8DKCRMP (exp132) and PWF8DKCRSM s1 (exp130). The 10 brains are scored as in exp130 (its 20 cells, nominal and
robust; `runs/exp133/exp133-<name>-<flat>-k<0|05>-s7200.{tsv,txt}`): the teacher's on pc2, the pupil's on pc1 and
pc2. Each is paired per arena (`spider.paired --cells`) with m1200x135 of the same brain.

**Expected** (nominal; over the 20 cells; "beats" beyond twice the standard error):

- m1500x135 scores lower than m1200x135 for both brains: 90 %; loses for both: 75 %.
- m1500x135 sleeps fewer and longer sleeps than m1200x135 for both brains: 85 %.
- m900x135 scores higher than m1200x135, for the teacher: 50 %; for the pupil: 50 %.
- m600x135 scores higher than m1200x135, for either brain: 30 %.
- Of the four first waits at the factor 1.350, the best for the teacher is 900 or 1200 s: 75 %.
- The factor matters little at the first wait 1200 s: m1200x100 and m1200x180 within 0.03 of m1200x135 for both
  brains: 65 %.
- The pupil follows its teacher: each of the five memories moves both brains the same way: 70 %.

A memory that beats m1200x135 for the pupil and does not lose for the teacher is grafted into PWF8DKCRSMT s2 and s3 and
scored; if the three seeds beat PWF8DKCRSMT, it is adopted, and the distil's `--init` takes it. If none beats it,
exp93-memory's memory stays; the next memory to score is the best one's neighbour.

**Actual (20:45 on 20.12).** Six of the seven Expected hold; m900x135 does not score higher for either brain. No
memory tried scores higher than exp93-memory's, bar one pupil's +0.002: its first wait of 1200 s is the best of five,
and at 1200 s the factor changes almost nothing. Nominal, over the 20 cells, each memory paired per arena against
m1200x135 of the same brain (in the base's row its mean score); the lie-downs and the mean sleep are the teacher's,
then the pupil's:

| memory | the teacher | won, lost | the pupil PWF8DKCRSMT s1 | won, lost | lie-downs | mean sleep |
|---|---|---|---|---|---|---|
| m600x135 | −0.341 ± 0.032 | 0, 10 | −0.426 ± 0.033 | 0, 15 | 19.7, 18.8 | 269 s, 270 s |
| m900x135 | −0.067 ± 0.022 | 0, 1 | −0.047 ± 0.022 | 0, 2 | 19.7, 19.5 | 302 s, 303 s |
| m1200x135 (the base) | 2.250 | | 2.256 | | 17.0, 16.9 | 370 s, 371 s |
| m1335x150 (exp132, exp130) | −0.171 ± 0.018 | 0, 12 | −0.154 ± 0.017 | 0, 9 | 15.7, 15.6 | 405 s, 405 s |
| m1500x135 | −0.414 ± 0.021 | 0, 20 | −0.398 ± 0.020 | 0, 20 | 14.4, 14.4 | 444 s, 444 s |
| m1200x100 | the same tables | 0, 0 | +0.002 ± 0.001 | 0, 0 | 17.0, 16.9 | 370 s, 371 s |
| m1200x180 | the same tables | 0, 0 | −0.001 ± 0.001 | 0, 0 | 17.0, 16.9 | 370 s, 371 s |

- m1500x135 scores lower than m1200x135 for both brains (90 %) and loses for both (75 %): yes, in all 20 cells each.
- It sleeps fewer and longer sleeps for both (85 %): yes, 14.4 lie-downs an episode of 444 s against 17.0 of 370 s.
- m900x135 scores higher, for the teacher (50 %) and for the pupil (50 %): no, for neither; it loses to the base by
  just over twice the error.
- m600x135 scores higher for either brain (30 %): no; it is the teacher's second worst and the pupil's worst.
- Of the first waits at the factor 1.350 the teacher's best is 900 or 1200 s (75 %): yes, 1200 s.
- m1200x100 and m1200x180 within 0.03 of m1200x135 for both brains (65 %): yes. The teacher's 20 tables are the same
  files byte for byte as exp130's, with either factor.
- The pupil follows its teacher, each memory moving both the same way (70 %): yes; the three first waits lower both
  by about as much, and the factor moves neither.

More:

- The robust world agrees: for m600x135, m900x135, m1500x135 and m1335x150 the teacher −0.381, −0.098, −0.373 and
  −0.151, the pupil −0.343, −0.059, −0.370 and −0.161.
- m900x135 (the teacher) eats 1.31 meals more and empties 1.32 chargers more; it lies down 2.7 times more for 336 s
  less asleep, is awake 84 s longer, takes 1.66 more blows and lives 252 s less of the 7200. The pupil alike.
- m600x135 lives 950 s less (the pupil 1115 s). m1500x135 eats 2.50 meals fewer, is awake 88 s less, takes 1.94
  blows fewer and lives 25 s longer.
- The pupil's m1200x100 passes the bar on paper: +0.0022 ± 0.0010, 2.2 errors (robust +0.0049 ± 0.0022). But only 11
  of its 1280 nominal arenas change, 8 up and 3 down (a sign test: p = 0.23; robust 23 of 35 up, p = 0.09).

![exp133: each memory's wait after each miss in a row, against the 600–1200 s an emptied charger takes to show again;
the score against the first wait and against the factor, minus the base's, for the teacher and the pupil; the
lie-downs and the mean sleep of each memory and brain](images/exp133-memory-sweep.png)

**Lessons.**

- The best first wait is the chargers' slowest return. An emptied charger shows again once it has refilled half its
  reserve (`forage2d.REAPPEAR`), 600–1200 s after it ran out with `--refill 1200 2400`. Waiting longer holds lit
  plates dark: about 0.13 lost for each 100 s past 1200 s. Waiting less sends the robot back to plates that may still
  be dark or have only just come back: m900x135 eats more but empties as many more chargers, sleeps in shorter
  pieces, hits more and dies sooner. exp93's memory, evolved in another world, landed on this world's best value; a
  world with other refill times would want another wait.
- With the first wait at the slowest return no plate is found dark twice, so the factor never acts: the teacher never
  meets a second miss, the pupil in 11 arenas of 1280. The factor is for a charger that stays dark much longer
  (unplugged, say), which this world does not have.
- The pupil and its teacher react to a memory alike (exp132 showed it for one memory, here for five), so a memory
  tuned on either holds for the other.

**Decision.** m1200x135 stays, in the teacher and the candidate. By the plan the pupil's m1200x100 would now be
grafted into PWF8DKCRSMT s2 and s3; it is not. Its +0.002 is 1/70 of what this memory gained over the pupils'
(+0.154), it rests on 11 arenas whose signs a sign test does not tell from chance, the teacher's tables do not change,
and the factor 1.0 would drop the growth a charger dark for long needs. Nor is a neighbour scored: the base's are
900 s and 1335 s, both scored and both lose, and the world's own numbers put the best at 1200 s.

## 134. The pupil distilled with its teacher's memory (2026-12-20, done: no better pupil; one seed of three worse)

**Question.** exp132's candidate PWF8DKCRSMT is exp130's pupil PWF8DKCRSM given exp93-memory's memory (m1200x135 in
exp133's names) after its distil. In the distil its teacher drove the pupil's own memory, from the `--init`
(m1335x150), so the pupil copied a teacher 0.171 weaker than the one it is scored against (exp132): it learnt from the
states of a robot that held an emptied plate dark 135 s longer. Distilled from an `--init` that holds m1200x135, the
pupil learns from the teacher it is judged against. Does it do better than the pupil given that memory only after its
distil?

Seen before this plan:

- distil_fit of PWF8DKCRSMT s1 (32 episodes in flats 1–9 at k0.5, half of them robust): the teacher, now driving
  m1200x135, eats 22.59 meals an episode and lies down 18.69 times, against 20.44 and 16.69 with m1335x150 (exp131's
  fit of PWF8DKCRSM s1). The pupil eats 21.47 (PWF8DKCRSM s1: 20.06), so there it trails its teacher by 1.12 meals,
  where PWF8DKCRSM trailed its own by 0.38. In the cells, though, PWF8DKCRSMT ties the teacher: +0.022 ± 0.031, meals
  −0.130 ± 0.098 (exp132).
- exp133 (the pupil's last cells still run): for the teacher no memory tried scores higher than m1200x135. A first
  wait of 900 s scores −0.067 ± 0.022, 600 s −0.341 ± 0.032 and 1500 s −0.414 ± 0.021; at 1200 s the factor (1.0 or
  1.8) changes no table.

**Setup.**

- The init: `spider.graft_memory runs/exp93-evolve-from-pupil-s1/champion.npz runs/exp93-memory/champion.npz
  runs/exp134-init` on each machine, exp130's `--init` with exp93-memory's forgetting params (1335 s at first, × 1.499
  a miss more, becomes 1200 s, × 1.350).
- PWF8DKCRSMI s1–s3 ("I": the init holds the memory): exp130's distil with the same flags and seeds, but `--init
  runs/exp134-init/champion.npz`; s1 on the Mac, s2 on pc1, s3 on pc2. Each gets its distil_fit `--events` (32
  episodes) and its 20 cells as in exp130 (`runs/exp134/exp134-PWF8DKCRSMI-s<seed>-<flat>-k<0|05>-s7200.{tsv,txt}`);
  s2's flats 5–9 are scored on pc2.
- The controls: PWF8DKCRSMT s1–s3 (exp132's cells, and their distil_fit `--events`) and the teacher X0U3WF8DKCRM
  (exp130's cells).

Paired per arena (`spider.paired --cells`): seed by seed (PWF8DKCRSMI s1 against PWF8DKCRSMT s1, which started from
the same net with the same seed), and the mean of the 3 seeds.

**Expected** (nominal; over the 20 cells; "beats" beyond twice the standard error):

- In distil_fit the teacher drives as in PWF8DKCRSMT's fit of the same seed (the same meals and lie-downs): 80 %.
- In distil_fit PWF8DKCRSMI eats more than PWF8DKCRSMT of the same seed, for at least 2 of the 3 seeds: 75 %. On the
  mean of the 3 seeds it eats within 0.5 meals of its teacher: 55 %.
- PWF8DKCRSMI (the mean of its 3 seeds) scores higher than PWF8DKCRSMT: 55 %; beats it: 15 %; loses to it: 10 %.
- It ties the teacher X0U3WF8DKCRM (within twice the standard error): 75 %; beats it: 10 %.

If PWF8DKCRSMI scores higher than PWF8DKCRSMT and does not lose to the teacher, it becomes the candidate: a pupil made
the way it is scored. Unless it loses to PWF8DKCRSMT, the distils from now on take an `--init` with the memory of the
brain their teacher is scored with.

**Actual (21:55 on 20.12).** Two of the eight Expected happen, one of them the 10 % one: PWF8DKCRSMI loses to
PWF8DKCRSMT, by 0.114 ± 0.022 (the means of the 3 seeds, nominal; 1 cell won, 5 lost), and to the teacher, by
0.093 ± 0.032 (3 cells lost). Most of it is one seed: s2 loses 0.274 ± 0.038 to its control, while s1 and s3 tie
theirs. Per seed, paired per arena over the 20 cells, and distil_fit's meals an episode with the pupil driving
(PWF8DKCRSMT's in brackets; the teacher's are 22.59 in every fit):

| seed | − PWF8DKCRSMT, nominal | robust | − the teacher, nominal | robust | distil_fit meals |
|---|---|---|---|---|---|
| s1 | −0.006 ± 0.036 | −0.007 ± 0.038 | −0.000 ± 0.038 | +0.041 ± 0.039 | 22.50 (21.47) |
| s2 | −0.274 ± 0.038 | −0.226 ± 0.041 | −0.252 ± 0.040 | −0.224 ± 0.042 | 20.47 (21.88) |
| s3 | −0.063 ± 0.038 | +0.071 ± 0.038 | −0.026 ± 0.039 | +0.098 ± 0.039 | 20.50 (21.66) |
| mean | −0.114 ± 0.022 | −0.054 ± 0.022 | −0.093 ± 0.032 | −0.028 ± 0.033 | 21.16 (21.67) |

- In distil_fit the teacher drives as in PWF8DKCRSMT's fits (80 %): yes, the same lines in all six (22.59 meals and
  18.69 lie-downs an episode).
- PWF8DKCRSMI eats more than PWF8DKCRSMT of the same seed for at least 2 of the 3 seeds (75 %): no, only for s1. On
  the mean of the 3 it eats within 0.5 meals of its teacher (55 %): no, 1.43 fewer.
- It scores higher than PWF8DKCRSMT (55 %), beats it (15 %): no; loses to it (10 %): yes, robust too.
- It ties the teacher (75 %): no, it loses nominal (robust it ties); beats it (10 %): no.

More:

- The means of the 20 cells, nominal: the teacher 2.250 (20.92 meals), PWF8DKCRSMT 2.272 (20.79), PWF8DKCRSMI 2.157
  (20.56).
- In distil_fit s2's pupil lies down without charging 0.97 times an episode (its teacher 0.38, the other five pupils
  0.28 to 0.62), and its outputs are within 0.1 of the teacher's in 65.7 % of the awake decisions the teacher drives
  (the others 68.8 to 73.2 %). Its distil ended with the lowest test loss of the six (1.52; the others 1.63 to 1.94).
- distil_fit's meals did not foretell the cells: s3's pupil ate 1.16 meals fewer than its control there, as s2's did
  1.41, yet ties its control in the cells.

![exp134: per cell, the pupil distilled with its teacher's memory (the mean of 3 seeds) against the pupil given that
memory after its distil and against the teacher; over the 20 cells per seed and the means, nominal and robust; and
distil_fit's meals an episode per seed](images/exp134-distilled-with-memory.png)

**Lessons.**

- Distilling with the memory the pupil is scored with made no better pupil: two seeds tie their controls and one is
  worse. The pupil that learnt from a teacher holding plates dark 135 s longer, and got the memory after, ties the
  teacher, so the mismatch exp132 found costs nothing measurable.
- Seeds of one distil differ by more (0.27 here) than most changes the distils are tested for, and neither the test
  loss nor distil_fit's 32 episodes tells the bad seed from the good: a change to the distil needs all 3 seeds'
  cells, as here.

**Decision.** By the rule PWF8DKCRSMT stays the candidate, and the distils keep exp130's `--init`, the memory grafted
after them (as PWF8DKCRSMT's).

## 135. What finding the plates costs (2026-12-20, done: knowing every plate doubles the store; the stop at 4 first)

**Question.** How much more would the robot store if it knew every plate from the start (`--know-chargers 1`, k1)? No
way of finding plates sooner, such as looking at the walls first
([issue 53](https://github.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/issues/53)), can win more than k1 wins over
k0, so this is the prize of exploring better, flat by flat. It is also where a plan that starts with the plates on the
map and forgets them step by step would begin.

Seen before this plan:

- In exp130's and exp132's cells, knowing each plate with a chance of 0.5 (k0.5) against none (k0) is worth
  +0.624 ± 0.071 to the teacher X0U3WF8DKCRM (4 cells won, 0 lost) and +0.615 ± 0.072 to the candidate PWF8DKCRSMT s1
  (nominal; robust +0.455 and +0.547). The teacher gains most in the big flats: flat 5 +2.49, flat 4 +1.19, flat 3
  +0.92; at home and in flats 1, 2, 6 and 8 it gains less than 0.35. At k0.5 it eats 2.3 meals more, is awake 53 s
  longer, takes 4.4 more blows and looks at 5.6 points less of the floor.
- With a charger per 12 m² of rooms (exp129) the flats have 4 plates (home, flats 1, 2, 6, 8 and 9), 6 (flats 3 and
  7), 7 (flat 4) and 10 (flat 5). The teacher explores until it knows 3 plates, and while its battery is above 0.8
  until it knows 4: at k1 it never explores.
- exp111, in the old world (four plates in every flat): U3 at k1 beat U3 at k0.5 by 1.95 ± 0.16 at home and
  1.66 ± 0.15 in flat 2, by 0.44 and 0.28 in flats 4 and 5.

**Setup.** The teacher X0U3WF8DKCRM (exp93-memory's brain with `--teach` and the explorer's flags) and the candidate
PWF8DKCRSMT s1, scored in exp130's 10 flats with `--know-chargers 1` and exp130's score otherwise (64 arenas, nominal
and robust, 2 hours): `runs/exp135/exp135-<arm>-<flat>-k1-s7200.{tsv,txt}`, on pc2's oracle group. Each is paired per
arena against its own k0 and k0.5 cells (exp130, exp132) with `spider.paired --cells`, the cell being the flat.

**Expected** (nominal; over the 10 flats; "beats" beyond twice the standard error):

- The teacher at k1 beats itself at k0: 95 %; its gain is +0.8 to +1.6: 55 %.
- It beats itself at k0.5: 85 %; by +0.2 or more: 75 %.
- Its gain over k0 is larger in the flats of 6 to 10 plates (3, 4, 5 and 7) than in those of 4, on their means: 85 %;
  largest in flat 5: 70 %.
- At k1 it eats at least 3 meals more than at k0: 60 %.
- The candidate PWF8DKCRSMT s1 gains within 0.3 of the teacher's gain: 65 %; at k1 it ties the teacher: 70 %.

If the teacher gains +0.8 or more, finding plates is where most is left to win: "What next" puts #53's faced-wall
frontier first, tried first in the flats that gain most. If it gains less, the plates the robot finds by itself are
nearly as good as knowing them all, and "What next" puts other weaknesses first.

**Actual (20:55 on 20.12).** Eight of the nine Expected hold; the gain is not +0.8 to +1.6 but +2.42. Knowing every
plate more than doubles the teacher's store: 1.94 at k0, 2.56 at k0.5, 4.36 at k1 (nominal means). Per flat, each arm
paired per arena against itself at k0 (64 arenas a flat, nominal); the different plates it eats at and the floor it
looks at are the teacher's, at k0 and at k1:

| flat | plates | the teacher, k0.5 | the teacher, k1 | the pupil, k1 | plates eaten at | floor looked at |
|---|---|---|---|---|---|---|
| home | 4 | +0.24 | +1.21 | +1.21 | 3.78, 4.00 | 97 %, 78 % |
| flat 1 | 4 | +0.15 | +1.02 | +1.22 | 3.83, 4.00 | 94 %, 72 % |
| flat 2 | 4 | +0.34 | +1.07 | +0.96 | 3.83, 4.00 | 97 %, 85 % |
| flat 6 | 4 | −0.11 | +1.03 | +1.13 | 3.83, 4.00 | 95 %, 70 % |
| flat 8 | 4 | +0.15 | +1.24 | +1.15 | 3.73, 4.00 | 96 %, 73 % |
| flat 9 | 4 | +0.50 | +1.45 | +0.85 | 3.75, 4.00 | 96 %, 74 % |
| flat 3 | 6 | +0.92 | +3.55 | +3.64 | 3.84, 6.00 | 74 %, 77 % |
| flat 7 | 6 | +0.38 | +3.00 | +3.02 | 4.03, 5.98 | 78 %, 79 % |
| flat 4 | 7 | +1.19 | +4.13 | +4.61 | 4.00, 7.00 | 62 %, 75 % |
| flat 5 | 10 | +2.49 | +6.54 | +6.46 | 3.72, 9.72 | 48 %, 73 % |
| all | | +0.624 ± 0.071 | +2.424 ± 0.062 | +2.424 ± 0.061 | 3.83, 5.27 | 84 %, 76 % |

- The teacher at k1 beats itself at k0 (95 %): yes, in all ten flats.
- Its gain is +0.8 to +1.6 (55 %): no, +2.42; only the flats of 4 plates gain that little (+1.02 to +1.45).
- It beats itself at k0.5 (85 %), by +0.2 or more (75 %): yes, by 1.800 ± 0.065, in all ten flats.
- Its gain is larger in the flats of 6 to 10 plates than in those of 4 (85 %): yes, +4.30 against +1.17 on their
  means; largest in flat 5 (70 %): yes, +6.54.
- At k1 it eats at least 3 meals more than at k0 (60 %): yes, 6.87 ± 0.21 more (26.6 against 19.8).
- The candidate PWF8DKCRSMT s1 gains within 0.3 of the teacher (65 %): yes, the same to the third decimal; at k1 it
  ties the teacher (70 %): yes, +0.010 ± 0.043, no flat won or lost.

More:

- Robust, the same: the teacher +2.378 ± 0.061 over k0 and +1.922 ± 0.068 over k0.5, the pupil +2.316 ± 0.070 and
  +1.769 ± 0.071, every flat won.
- At k0 the teacher eats at about 4 plates in every flat (3.72–4.03): in the flats of 6 to 10 it stops exploring
  once it knows 4 (`--teach-explore-fed-until 4`) and leaves 22–52 % of the floor unlooked at. At k1 it eats at all of
  them and walks between them: awake 141 ± 9 s longer, 7.0 ± 0.3 more blows.
- In the flats of 4 plates it looks at 94–97 % of the floor at k0 and eats at 3.73–3.83 of the 4 plates. Knowing them
  saves it about 145 s awake (550 s against 695 s on the six flats' means) and adds about 2 meals, and it dies in none
  of their arenas (at k0 it lives 7064 s of the 7200 on average).
- At k1 the pupil eats 0.35 ± 0.18 meals fewer than the teacher, is awake 33 s longer and takes 0.92 fewer blows;
  robust it ties (−0.059 ± 0.049, flat 4 lost).

![exp135: per flat, ordered by its plates, what knowing half the plates and every plate adds over knowing none, to the
teacher and to the pupil: the score, the meals, and the floor looked at by each at k0, k0.5 and
k1](images/exp135-knowing-every-plate.png)

**Lessons.**

- What the robot does not know costs it more than anything else measured: the teacher more than doubles its store
  when it knows every plate. Most of that is in the big flats, and there the cause is not where it looks but when it
  stops looking: once it knows 4 plates (exp120's number, chosen when every flat had 4; since exp129 they have 4 to
  10). Raising that stop is one flag.
- Where the teacher finds all 4 plates by itself, knowing them is still worth about +1.2: some 145 s less awake, 2
  more meals and no deaths. That is the most that finding them sooner, as #53's faced-wall frontier would, can win
  there.
- The pupil copies its teacher's exploring so closely that knowing the plates changes both alike, so a teacher that
  explores better should make a pupil that does too.

**Decision.** The rule puts #53's faced-wall frontier first, tried first in the flats that gain most. Those flats (3,
4, 5 and 7) gain most because the teacher stops exploring there with plates and floor left, not because it looks in
the wrong places; so the stop goes first, as exp136, and #53 second, for the flats of 4 plates. This departs from the
rule's letter.

## 136. The teacher that goes on exploring fed (2026-12-20, done: it loses 0.98; its frontier leads out of the flat)

**Question.** Fed (its battery above 0.8) and with no plate it knows lit, the teacher X0U3WF8DKCRM explores only while
it knows fewer than 4 plates (`--teach-explore-fed-until 4`). In the flats of 6 to 10 plates that leaves plates
unfound, and knowing them all is worth +3.0 to +6.5 there (exp135). Does a teacher that goes on exploring fed while
floor is left, however many plates it knows (`--teach-explore-fed-until inf`), win part of that? And what does it cost
in the flats of 4, where once it knows all 4 there is nothing left to find?

Seen before this plan:

- exp135, above: the teacher eats at about 4 plates in every flat at k0; in flats 3, 4, 5 and 7 it looks at 48–78 %
  of the floor; knowing the plates is worth +1.02 to +1.45 in the flats of 4 and +3.00 to +6.54 in the others.
- exp120 (four plates in every flat): exploring fed until 4 plates found more plates (+0.23 chargers) but took 3.6
  more blows and lost to the teacher that waits by 0.39. It paid only once the map and the frontier along the way were
  fixed (exp124, exp125); with a charger per 12 m² it pays in every flat (exp129).
- Hungry, the teacher explores only while it knows fewer than 3 plates; knowing 3, with `--dark-fed 0.8 3` it is
  shown the plates it holds dark and waits on one. So raising the hungry stop alone would change nothing; it stays.

**Setup.** X0U3WF8DKCRMI: X0U3WF8DKCRM (`runs/exp93-memory/champion.npz --teach` with the explorer's flags) with
`--teach-explore-fed-until inf`, the only change (its flags diffed against exp130's queue). Scored as exp130: its 20
cells (ten flats, k0 and k0.5), 64 arenas, nominal and robust, 2 hours, on pc2's oracle group (tasks 1714–1733,
queued at 20:55, before this plan was written): `runs/exp136/exp136-X0U3WF8DKCRMI-<flat>-k<0|05>-s7200.{tsv,txt}`.
Paired per arena against X0U3WF8DKCRM (exp130) with `spider.paired --cells`. exp133's teacher tables, byte for byte
the same as exp130's, show that the code since scores it the same.

**Expected** (nominal; over the 20 cells; "beats" beyond twice the standard error):

- X0U3WF8DKCRMI scores higher than X0U3WF8DKCRM: 80 %; beats it: 65 %; by +0.3 or more: 50 %.
- It beats it at k0 in flat 5: 90 %; in each of flats 3, 4, 5 and 7 at k0: 50 %.
- It gains more in flats 3, 4, 5 and 7 than in the flats of 4 plates (on the means of their cells): 90 %.
- In the flats of 4 plates (12 cells) it scores lower: 65 %; by 0.1 or more: 35 %.
- At k0 in flat 5 it eats at 6 different plates or more (from 3.72): 55 %; it looks at 65 % of the floor or more
  (from 48 %): 65 %.
- At k0 in flats 3, 4, 5 and 7 it wins at least a quarter of what knowing every plate wins there (+1.08 of +4.30, on
  their mean): 45 %.
- The robust world agrees in sign: 80 %.

If it beats X0U3WF8DKCRM and does not lose in the robust world, it becomes the teacher: the next distil learns from it
(with the candidate's `--init`), and #53's frontier is tried on it. If it gains in the big flats but loses in the
flats of 4, the next plan stops it by what is left to look at rather than by a count, before adopting it. If it does
not score higher, flat 5's traces show why before anything else.

**Actual (21:45 on 20.12).** Five of the twelve Expected hold, none of those that decide: X0U3WF8DKCRMI loses to
X0U3WF8DKCRM by 0.984 ± 0.030 (nominal; 20 cells, 1280 arenas; no cell won, 18 lost), in every flat but flat 5, where
it ties. Per flat at k0 (64 arenas each, paired per arena, nominal): the score gained, split into its shares (more
energy taken from the plates, more spent walking, standing up and lying, and the price of more blows and touching),
and the means of the teacher that stops at 4 plates → the one that goes on:

| flat (plates) | score | energy taken | spent | blows and touching | plates eaten at | floor looked at | awake, s | blows |
|---|---|---|---|---|---|---|---|---|
| home (4) | −1.30 | +0.09 | −1.00 | −0.39 | 3.78 → 3.78 | 97 → 99 % | 688 → 1070 | 13.2 → 27.2 |
| 1 (4) | −1.31 | +0.13 | −1.11 | −0.34 | 3.83 → 3.83 | 94 → 100 % | 678 → 1105 | 11.9 → 24.5 |
| 2 (4) | −1.45 | +0.15 | −1.13 | −0.47 | 3.83 → 3.83 | 97 → 100 % | 593 → 1027 | 14.3 → 31.6 |
| 6 (4) | −1.40 | −0.08 | −1.03 | −0.29 | 3.83 → 3.83 | 95 → 99 % | 715 → 1109 | 12.6 → 22.9 |
| 8 (4) | −1.18 | +0.04 | −0.94 | −0.28 | 3.73 → 3.73 | 96 → 99 % | 742 → 1103 | 13.7 → 23.3 |
| 9 (4) | −1.11 | +0.08 | −0.93 | −0.26 | 3.75 → 3.75 | 96 → 99 % | 752 → 1105 | 14.0 → 23.7 |
| 3 (6) | −0.41 | +1.77 | −1.67 | −0.51 | 3.84 → 4.91 | 74 → 90 % | 743 → 1378 | 16.0 → 35.3 |
| 7 (6) | −0.66 | +1.68 | −1.84 | −0.49 | 4.03 → 5.05 | 78 → 96 % | 743 → 1441 | 14.2 → 33.8 |
| 4 (7) | −0.42 | +2.39 | −2.19 | −0.62 | 4.00 → 5.53 | 62 → 89 % | 713 → 1541 | 15.2 → 39.9 |
| 5 (10) | +0.21 | +2.59 | −1.93 | −0.45 | 3.72 → 5.62 | 48 → 72 % | 721 → 1467 | 13.3 → 31.9 |

- It scores higher than X0U3WF8DKCRM (80 %), beats it (65 %), by +0.3 or more (50 %): no, −0.984 ± 0.030.
- It beats it at k0 in flat 5 (90 %): no, it ties, +0.205 ± 0.225; in each of flats 3, 4, 5 and 7 at k0 (50 %): no,
  it loses in flats 3, 4 and 7.
- It gains more in flats 3, 4, 5 and 7 than in the flats of 4 plates (90 %): yes, but only as a smaller loss, −0.483
  against −1.317 on the means of their cells.
- In the flats of 4 plates it scores lower (65 %), by 0.1 or more (35 %): yes, by 1.317, losing all 12 cells.
- At k0 in flat 5 it eats at 6 different plates or more (55 %): no, 5.62 (from 3.72); it looks at 65 % of the floor
  or more (65 %): yes, 72 % (from 48 %).
- At k0 in flats 3, 4, 5 and 7 it wins at least a quarter of what knowing every plate wins there (45 %): no, it loses
  0.322 on their mean.
- The robust world agrees in sign (80 %): yes, −1.066 ± 0.033, no cell won, 18 lost.

More:

- Over the 20 cells it eats 2.24 ± 0.11 meals more, is awake 568 ± 11 s longer, takes 16.2 ± 0.4 more blows and
  touches things 103 ± 9 s longer.
- In the flats of 4 plates it eats at the same plates (3.73 to 3.83 of the 4 at k0) and takes no more energy from them
  (−0.08 to +0.15); it looks at 99–100 % of the floor instead of 94–97 %. All the loss there is spending: awake 353 to
  434 s longer and 9.6 to 17.3 more blows.
- In flats 3, 4, 5 and 7 at k0 it eats at 1.0 to 1.9 plates more and takes 1.68 to 2.59 more energy from them, but
  spends 1.67 to 2.19 more and pays 0.45 to 0.62 more for blows and touching.

![exp136: per flat, ordered by its plates, the teacher that goes on exploring fed against the one that stops at 4 known
plates: the score gained at k0 and k0.5 next to what knowing every plate wins (exp135), where the k0 gain came from,
the plates eaten at and the floor looked at](images/exp136-exploring-fed-on.png)

The films, `runs/chk136` (k0, nominal; each reproduces its arena's row of the score exactly), show where the spending
goes:

- Home, arena 2000143: the two are the same for the first 42 minutes, and both go for the frontier only in the first
  20 (179 decisions awake, 22 of them for places outside the flat). Then X0U3WF8DKCRM never does again, while
  X0U3WF8DKCRMI goes on, fed after its charges (its battery 0.90 at the median of the decisions for places outside):
  in 3 of the 5 later 20-minute spells, 246 of its 274 decisions there for places outside. Both eat at the same 4
  plates, 19 meals each; X0U3WF8DKCRMI ends at −0.008 against 1.484, with 31 blows against 10, 15 of them going for
  places outside.
- Flat 5, arena 2000103: X0U3WF8DKCRMI eats at all 10 plates (X0U3WF8DKCRM at 5), 34 meals against 24, yet ends 0.41
  lower (2.854 against 3.262). It first eats at its 6th and 7th plates at 64 and 66 minutes and at its 8th to 10th at
  111 to 114, and takes 65 blows against 27 (going for the frontier: 22 against 8 inside the flat, 16 against none
  outside). 358 of its 1040 frontier decisions go for places outside, 272 of them in the last 40 minutes.
- Flat 5, arena 2000120: it eats at 7 plates (4), the 3 new ones first at 96, 98 and 119 minutes, 27 meals against
  19, and ends 0.12 higher (2.616 against 2.500) despite 31 blows against 6 (going for the frontier inside: 18 against
  1); 80 of its 725 frontier decisions go for places outside.

Why outside: the frontier along the way (`--frontier-reach`) searches through every cell the map does not hold
blocked, crossing the cells it has no evidence of at `--unknown-cost` 3 a step. Wherever the map has not seen a
stretch of wall, the way passes out of the flat to the floor beyond, which nothing ever looks at, and the robot walks
there until the camera maps the wall, taking blows on the way.

![exp136's home film (arena 2000143, k0): the tracks of the teacher that stops at 4 plates (red) and of the one that
goes on exploring fed (green), and the places each went for as frontier (crosses; the red ones lie under the green, as
the two are the same for the first 42 minutes). 268 of the green one's 453 such decisions went for places outside the
flat](images/exp136-home-frontier.png)

**Lessons.**

- Exploring fed finds what exp135 priced (in the big flats 1 to 2 more plates and 1.7 to 2.6 more energy from them)
  but pays more for it. Much of the cost is where the frontier leads once the flat's floor is looked at: outside the
  flat, through stretches of wall the map has not seen, so each time the robot is fed again it walks to the walls and
  bumps them. A frontier should border the floor seen free, as Yamauchi's does, not the unknown.
- The plates found fed come late, after one to two hours, and a 2-hour life charges their finding in full but pays
  for little of it. A robot that lives in its flat keeps the plates it has found, so knowing every plate (k1) is its
  steady state, and the 2-hour score undervalues exploring.
- Two films found what 1280 scored arenas could show only as a loss. A plan whose rule names traces should have them
  queued with its scores.

**Decision.** By the rule, flat 5's traces (and home's) show why: the frontier leads out of the flat. X0U3WF8DKCRM
stays the teacher. exp137 gives both teachers the frontier over the floor seen free (`--frontier-free`).

## 137. The frontier over the floor seen free (2026-12-20, done: it no longer leads out of the flat, but runs out)

**Question.** In exp136 the teacher that goes on exploring fed lost 0.98, and its films show where its time went:
at home, 268 of its 453 decisions awake that went for the frontier went for places outside the flat. The frontier
along the way (`--frontier-reach`, issue 55) walks through cells the map has no evidence of (at `--unknown-cost` 3 a
step), so a gap in a wall the map does not hold yet leads out of the flat, where nothing is ever looked at. If the way
to the frontier goes on only from cells the map holds free (`--frontier-free`), so that the frontier borders the free
floor seen (Yamauchi's frontier, 1997), does the explorer stop going outside, and does exploring fed then pay?

Seen before this plan:

- exp136: X0U3WF8DKCRMI (fed, it explores while there is frontier) against X0U3WF8DKCRM (fed, until it knows 4
  plates): −0.984 ± 0.030 (0 cells won, 18 lost); −1.317 on the means of the 12 cells of the flats of 4 plates, −0.483
  on the 8 of the others; flat 5 ties (k0 +0.205 ± 0.225).
- exp136's films (`runs/chk136`, k0, nominal, each reproducing its arena's score; `trace_plot map`):
  - Home, arena 2000143: both go for the frontier alike for the first 20 minutes. Then X0U3WF8DKCRM never does
    again, while X0U3WF8DKCRMI does in 3 of the 5 later 20-minute spells, 246 of its 274 decisions there for places
    outside; 15 of its 31 blows came going for them (X0U3WF8DKCRM: 10 blows).
  - Flat 5, arena 2000103: X0U3WF8DKCRMI eats at all 10 plates (X0U3WF8DKCRM at 5), 34 meals against 24, yet ends
    0.41 lower: 65 blows against 27. It finds plates 6 to 10 at 64 to 114 minutes; 358 of its 1040 frontier decisions
    go for places outside, 272 of them in the last 40 minutes.
  - Flat 5, arena 2000120: it eats at 7 plates (4), the 3 new ones first at 96, 98 and 119 minutes, and ends 0.12
    higher; 80 of its 725 frontier decisions go for places outside.
  - X0U3WF8DKCRM too goes for places outside: 22 of its 179 frontier decisions at home, 40 of 327 and 8 of 159 in
    flat 5's two arenas, all in the first 20 minutes.
- The camera's look (the cells the frontier counts as looked at) passes walls; its range (`--camera-walls`) stops at
  them. So the map holds free only the floor the camera saw on the robot's side of a wall or through a door.

**Setup.** `--frontier-free` (commit 95a2d2c): with `--frontier-reach`, `fast_reflex.reach` goes on only from cells the
map holds free (below 0), but within the body's radius of where the robot stands; the frontier cell itself may be
unknown. A test checks that a gap the map holds unknown leads nowhere with it and a door held free leads through; off,
the full tests' pinned scores are unchanged. Two arms, the teachers of exp130 and exp136 with `--frontier-free` the
only change (their flags diffed against those queues):

- X0U3WF8DKCRMF: X0U3WF8DKCRM with `--frontier-free`.
- X0U3WF8DKCRMIF: X0U3WF8DKCRMI with `--frontier-free`.

Scored as exp130: 20 cells (ten flats, k0 and k0.5), 64 arenas, nominal and robust, 2 hours, on pc2's oracle group and
pc1: `runs/exp137/exp137-<arm>-<flat>-k<0|05>-s7200.{tsv,txt}`. Paired per arena with `spider.paired --cells`, each arm
against X0U3WF8DKCRM (exp130), X0U3WF8DKCRMIF also against X0U3WF8DKCRMI (exp136). Films of both arms in exp136's
three arenas (`runs/chk137`) count the places outside.

**Expected** (nominal; over the 20 cells; "beats" beyond twice the standard error):

- X0U3WF8DKCRMIF scores higher than X0U3WF8DKCRMI: 90 %; beats it: 85 %.
- X0U3WF8DKCRMIF scores higher than X0U3WF8DKCRM: 50 %; beats it: 30 %.
- X0U3WF8DKCRMF scores higher than X0U3WF8DKCRM: 55 %; beats it: 25 %; loses to it: 20 %.
- In the flats of 4 plates X0U3WF8DKCRMIF loses less than 0.3 to X0U3WF8DKCRM on the means of their 12 cells (exp136:
  1.317): 60 %.
- At k0 in flats 3, 4, 5 and 7 X0U3WF8DKCRMIF scores higher than X0U3WF8DKCRM on their mean (exp136: −0.322): 55 %.
- At k0 in flat 5 X0U3WF8DKCRMIF eats at 5 different plates or more (X0U3WF8DKCRM 3.72, X0U3WF8DKCRMI 5.62): 65 %.
- In the home film at most 27 of X0U3WF8DKCRMIF's frontier decisions awake go for places outside (a tenth of
  X0U3WF8DKCRMI's 268): 70 %.
- The robust world agrees in sign for X0U3WF8DKCRMIF against X0U3WF8DKCRM: 75 %.

If X0U3WF8DKCRMIF beats X0U3WF8DKCRM and does not lose in the robust world, it becomes the teacher: the next distil
learns from it (with or without the teacher's memory in `--init`, as exp134 decides). Else, if X0U3WF8DKCRMF beats
X0U3WF8DKCRM and does not lose robust, it does. If X0U3WF8DKCRMIF does not score higher but loses less than 0.3 in
the flats of 4 plates, the free frontier has stopped the waste and what is left is the 2-hour life, in which plates
found after an hour or more pay little: that goes to the user as a question about the episode's length (knowing every
plate, k1, is the steady state of a robot that lives in its flat). If neither arm scores higher, the films show why
before anything else, and the free frontier is not adopted.

**Actual (22:40 on 20.12).** Five of the twelve Expected hold, none of those that decide: neither arm scores higher
than X0U3WF8DKCRM. The free frontier no longer leads out of the flat, but on its own it runs out early and the robot
starves: X0U3WF8DKCRMF loses 0.230 ± 0.039 to X0U3WF8DKCRM (nominal; 20 cells, 1280 arenas; no cell won, 5 lost),
nearly all of it at k0, where it dies in 106 of the 640 arenas against 32.

- X0U3WF8DKCRMIF scores higher than X0U3WF8DKCRMI (90 %) and beats it (85 %): yes, +0.411 ± 0.039 (13 cells won, 0
  lost), with 11.3 ± 0.4 blows fewer; robust +0.540 ± 0.042 (16 won, 0 lost).
- X0U3WF8DKCRMIF scores higher than X0U3WF8DKCRM (50 %), beats it (30 %): no, −0.572 ± 0.042 (0 won, 15 lost).
- X0U3WF8DKCRMF scores higher than X0U3WF8DKCRM (55 %), beats it (25 %): no; loses to it (20 %): yes, −0.230 ± 0.039.
- In the flats of 4 plates X0U3WF8DKCRMIF loses less than 0.3 to X0U3WF8DKCRM (60 %): no, 0.763 on the means of
  their 12 cells (exp136: 1.317).
- At k0 in flats 3, 4, 5 and 7 X0U3WF8DKCRMIF scores higher than X0U3WF8DKCRM on their mean (55 %): no, −0.209
  (exp136: −0.322).
- At k0 in flat 5 X0U3WF8DKCRMIF eats at 5 different plates or more (65 %): yes, 5.38 (X0U3WF8DKCRM 3.72). Flat 5
  is the only flat where it scores higher: k0 +0.525 ± 0.331, k0.5 +0.034 ± 0.203.
- In the home film at most 27 of X0U3WF8DKCRMIF's frontier decisions awake go for places outside (70 %): no, 30 of
  its 228, but none beyond 0.27 m of the flat's outline (X0U3WF8DKCRMI's 268 reach 1.87 m).
- The robust world agrees in sign for X0U3WF8DKCRMIF against X0U3WF8DKCRM (75 %): yes, −0.527 ± 0.044 (0 won, 13
  lost).

More:

- Deaths (lived less than 2 hours) at k0, of the 640 nominal arenas: X0U3WF8DKCRM 32, X0U3WF8DKCRMI 34,
  X0U3WF8DKCRMF and X0U3WF8DKCRMIF 106 each, in the same arenas and at the same moments (the two differ only once fed
  with 4 plates known); at k0.5: 14, 14, 24 and 25. In the robust world at k0: 61, 80, 142 and 144.
- X0U3WF8DKCRMF − X0U3WF8DKCRM at k0: −0.397 ± 0.067, living 598 ± 85 s less and eating at 0.44 ± 0.04 plates
  fewer; in the flats of 4 plates it looks at 84 to 95 % of the floor against 94 to 97 %. At k0.5: −0.064 ± 0.039
  (robust +0.052 ± 0.043). Over the 20 cells it takes 2.1 ± 0.2 blows fewer.
- X0U3WF8DKCRMIF − X0U3WF8DKCRMF: −0.342 ± 0.025 (1 won, 15 lost): exploring fed still costs more than it finds,
  1.43 meals and 0.44 plates more for 7.0 ± 0.2 blows more.

![exp137: per flat, ordered by its plates, the frontier over the floor seen free: the score over the teacher
that stops at 4 plates (X0U3WF8DKCRM), the deaths and the plates eaten at k0, and in exp136's three film arenas
the frontier decisions awake, split by where their places lie](images/exp137-free-frontier.png)

The films (`runs/chk137`, k0, nominal; each reproduces its arena's row of the score; the places outside counted by
`spider.trace_plot aims`) next to exp136's:

| arena | teacher | score | plates eaten at | blows | frontier decisions | for places outside | the farthest |
|---|---|---|---|---|---|---|---|
| home 2000143 | X0U3WF8DKCRM | 1.484 | 4 | 10 | 179 | 22 | 1.07 m |
|  | X0U3WF8DKCRMI | −0.008 | 4 | 31 | 453 | 268 | 1.87 m |
|  | X0U3WF8DKCRMF | 1.499 | 4 | 11 | 203 | 16 | 0.27 m |
|  | X0U3WF8DKCRMIF | 1.095 | 4 | 12 | 228 | 30 | 0.27 m |
| flat 5 2000103 | X0U3WF8DKCRM | 3.262 | 5 | 27 | 327 | 40 | 0.53 m |
|  | X0U3WF8DKCRMI | 2.854 | 10 | 65 | 1040 | 358 | 1.70 m |
|  | X0U3WF8DKCRMF | 3.987 | 5 | 7 | 234 | 4 | 0.27 m |
|  | X0U3WF8DKCRMIF | 4.127 | 6 | 23 | 498 | 139 | 0.27 m |
| flat 5 2000120 | X0U3WF8DKCRM | 2.500 | 4 | 6 | 159 | 8 | 0.38 m |
|  | X0U3WF8DKCRMI | 2.616 | 7 | 31 | 725 | 80 | 1.18 m |
|  | X0U3WF8DKCRMF | 3.387 | 4 | 5 | 191 | 15 | 0.17 m |
|  | X0U3WF8DKCRMIF | 2.178 | 6 | 21 | 697 | 68 | 0.36 m |

With `--frontier-free` the frontier cell itself may be unknown, so the places outside it still goes for are the cells
of the walls (or just past them) that border the free floor before the camera has ranged them: on the walls' line,
within 0.36 m of the outline. Where the robot lives the 2 hours, the free frontier mostly pays: X0U3WF8DKCRMF ends 0.73
and 0.89 higher than X0U3WF8DKCRM in flat 5's two films, with 7 and 5 blows against 27 and 6.

The deaths are a stall. In home arena 2000134 X0U3WF8DKCRMF and X0U3WF8DKCRMIF die at 1329 s (X0U3WF8DKCRM lives the
2 hours: 3.51, 22 dockings). The film (`runs/chk137`): it charges at a plate at 88–122 s and goes for the frontier.
At 155 s, with 44 % of the floor looked at, it has no frontier left that it can walk to over the free floor; it lies
down 2.4 m from the plate with its battery at 0.60, wakes at 1323 s at 0.017 and dies at 1329 s on its way back. The
camera's look (the cells the frontier counts as looked at) passes walls, while the floor the map holds free stops at
them: the rooms beyond are looked at through the walls but never held free, so the frontier it may walk to runs out
with most of the flat unseen. The same teacher with the look that stops at walls (`--occlude`, X0U3WF8DKCRMFO) lives
the 2 hours there: 3.18, 21 dockings, 9 blows.

**Lessons.**

- The frontier over the free floor ends the walks out of the flat: every place outside it goes for lies on the walls'
  line, and exploring fed takes 11.3 blows fewer with it. But a frontier is the border of what is seen, and the look
  and the floor held free must agree on what that is: with a look that passes walls, the free frontier runs out early
  and the robot, with nothing left to explore and its plate empty, lies down until it is too late.
- Where the robot lives, the walks it no longer takes are a gain (flat 5's films: +0.73 and +0.89); the deaths hide
  it in the means. Counting deaths per arm belongs in every analysis of a change to the map.
- Exploring fed still costs more than it finds in these flats and 2 hours (−0.342 against the teacher that stops at
  4 plates with the same frontier), even without the walks outside.

**Decision.** By the rule, neither arm scores higher, so the films show why: the frontier it may walk to runs out
because the look passes walls. The free frontier is not adopted alone, and X0U3WF8DKCRM stays the teacher. exp138
gives it the look that stops at walls (`--occlude`). `spider.trace_plot aims` (new) counts a film's decisions by what
they went for and the places outside the flat with their distance beyond its outline.

## 138. The look that stops at walls (2026-12-20, done: the free frontier ties the teacher; adopted as the map)

**Question.** In exp137 the teacher that walks to the frontier over the floor seen free stopped going out of the flat,
but lost 0.23 to X0U3WF8DKCRM, nearly all of it at k0, where it died in 106 of the 640 nominal arenas (X0U3WF8DKCRM in
32). The camera's look (the cells the frontier counts as looked at) passes walls, while the floor the map holds free
stops at them: the rooms beyond get looked at through the walls but never held free, so the frontier it may walk to
runs out while much of the flat is unseen, and it lies down off the plates until it starves. With `--occlude` the look
stops where the map holds a wall, so the floor beyond stays frontier until the camera sees it through a door. Does the
free frontier with the look that stops at walls end the deaths, and does it then pay, for the teacher that stops
exploring fed at 4 plates and for the one that goes on?

Seen before this plan:

- exp137 (`spider.paired --cells`, nominal, 20 cells, 1280 arenas):
  - X0U3WF8DKCRMF − X0U3WF8DKCRM: −0.230 ± 0.039 (0 cells won, 5 lost); k0 −0.397 ± 0.067 (lived −598 s, plates
    eaten at −0.44), k0.5 −0.064 ± 0.039; robust −0.212 ± 0.040.
  - X0U3WF8DKCRMIF − X0U3WF8DKCRM: −0.572 ± 0.042 (0 won, 15 lost). Against X0U3WF8DKCRMI: +0.411 ± 0.039 (13 won, 0
    lost). Against X0U3WF8DKCRMF: −0.342 ± 0.025, with 7.0 blows and 1.4 meals more.
  - Deaths (lived less than 2 hours) at k0, of the 640 nominal arenas: X0U3WF8DKCRM 32, X0U3WF8DKCRMI 34,
    X0U3WF8DKCRMF and X0U3WF8DKCRMIF 106 each, in the same arenas; at k0.5: 14, 14, 24 and 25.
- Films (k0, nominal; `runs/chk137`):
  - Home, arena 2000134: X0U3WF8DKCRMF charges at a plate at 88–122 s. At 155 s, with 44 % of the floor looked at,
    it has no frontier it can walk to over the free floor; it lies down with its battery at 0.60 and dies at 1329 s
    on its way back to the plate. The same teacher with `--occlude` lives the 2 hours: 3.18, 21 dockings, 9 blows
    weighing 3.01 (X0U3WF8DKCRM: 3.51, 22 dockings, 7 blows weighing 1.06).
  - The free frontier's places outside the flat lie on the walls' line. In the 6 films of X0U3WF8DKCRMF and
    X0U3WF8DKCRMIF in exp136's arenas none of the frontier decisions for places outside lies beyond 0.38 m of the
    flat's outline; X0U3WF8DKCRMI's three films of exp136 have 167, 203 and 45 beyond 0.5 m, X0U3WF8DKCRM's 6, 8
    and 0.

**Setup.** `--occlude` is an old flag of evolve's: in `fast_reflex.step` a camera ray that marks the floor looked at
stops at the first cell the map holds as an obstacle (its torch twin is pinned by the tests). Score and film now take
it on the command line (commit 5a874be). Three arms, X0U3WF8DKCRM (exp130) with flags added (diffed against exp137's
queue):

- X0U3WF8DKCRMO: `--occlude`.
- X0U3WF8DKCRMFO: `--frontier-free --occlude`.
- X0U3WF8DKCRMIFO: X0U3WF8DKCRMI (exp136, exploring fed until inf) with `--frontier-free --occlude`.

Scored as exp137: 20 cells (ten flats, k0 and k0.5), 64 arenas, nominal and robust, 2 hours, on pc2's oracle group and
pc1: `runs/exp138/exp138-<arm>-<flat>-k<0|05>-s7200.{tsv,txt}`. Paired per arena with `spider.paired --cells` against
X0U3WF8DKCRM (exp130) and against the same arm without `--occlude` (X0U3WF8DKCRMF and X0U3WF8DKCRMIF, exp137). Films of
the three arms in home arenas 2000134 and 2000143 and flat 5's 2000103 and 2000120 (`runs/chk138`, k0, nominal).

**Expected** (nominal; over the 20 cells; "beats" beyond twice the standard error):

- X0U3WF8DKCRMFO scores higher than X0U3WF8DKCRMF: 85 %; beats it: 75 %.
- At k0 X0U3WF8DKCRMFO dies in at most 50 of the 640 arenas (X0U3WF8DKCRMF 106, X0U3WF8DKCRM 32): 65 %.
- X0U3WF8DKCRMFO scores higher than X0U3WF8DKCRM: 50 %; beats it: 15 %; loses to it: 25 %.
- X0U3WF8DKCRMO scores lower than X0U3WF8DKCRM: 70 %: without the free frontier the floor beyond every wall, the
  outside too, stays frontier, which it walks to through the gaps between the walls' marks. In its film in home arena
  2000143 more than 6 of its frontier decisions go for places beyond 0.5 m outside the flat: 60 %.
- X0U3WF8DKCRMIFO scores higher than X0U3WF8DKCRMIF: 65 %; beats it: 45 %.
- X0U3WF8DKCRMIFO scores higher than X0U3WF8DKCRM: 10 %; beats it: 5 %.
- At k0 in flat 5 X0U3WF8DKCRMIFO scores higher than X0U3WF8DKCRM (X0U3WF8DKCRMIF: +0.525 ± 0.331): 65 %.
- None of X0U3WF8DKCRMFO's and X0U3WF8DKCRMIFO's frontier decisions in the films goes for a place beyond 0.5 m outside
  the flat: 75 %.
- The robust world agrees with the nominal on whether X0U3WF8DKCRMFO beats, ties or loses to X0U3WF8DKCRM: 70 %.

If X0U3WF8DKCRMFO beats X0U3WF8DKCRM and does not lose in the robust world, it becomes the teacher: the next distil
learns from it (3 seeds, exp130's `--init` with the teacher's memory grafted after, as exp132), with the pupils' map
under the same two flags. Else, if X0U3WF8DKCRMIFO does, it does. If X0U3WF8DKCRMFO neither beats nor loses to
X0U3WF8DKCRM in both worlds, the free frontier with the look that stops at walls becomes the map of the explorers that
follow (issue 53's faced walls, exploring fed), as it sends the robot nowhere outside the flat at no cost, but no
distil follows. If it loses, the films show why before anything else.

**Actual (23:30 on 20.12).** Six of the fifteen Expected hold, the tie among them: X0U3WF8DKCRMFO neither beats nor
loses to X0U3WF8DKCRM, −0.058 ± 0.037 (nominal; 20 cells, 1280 arenas; no cell won, 2 lost), and the robust world
agrees. The look that stops at walls ends exp137's deaths: at k0 X0U3WF8DKCRMFO dies in 38 of the 640 arenas,
X0U3WF8DKCRMF in 106. But the teacher that goes on exploring fed loses 0.956 ± 0.037 with it: once the rooms are
seen, its frontier lies on the walls' line, and it walks the walls until the 2 hours end.

- X0U3WF8DKCRMFO scores higher than X0U3WF8DKCRMF (85 %) and beats it (75 %): yes, +0.172 ± 0.041 (5 cells won, 0
  lost); at k0 +0.317 ± 0.071, living 572 ± 86 s more, at k0.5 +0.026 ± 0.042. Robust +0.179 ± 0.041 (5 won, 0 lost).
- At k0 X0U3WF8DKCRMFO dies in at most 50 of the 640 arenas (65 %): yes, in 38.
- X0U3WF8DKCRMFO scores higher than X0U3WF8DKCRM (50 %), beats it (15 %), loses to it (25 %): no to all three, it
  ties: −0.058 ± 0.037 (0 won; 2 lost, 1-k0.5 −0.268 ± 0.112 and 4-k0 −0.495 ± 0.221).
- X0U3WF8DKCRMO scores lower than X0U3WF8DKCRM (70 %): yes, −0.094 ± 0.037 (0 won, 1 lost: 8-k0.5 −0.350 ± 0.154);
  robust it ties, −0.027 ± 0.037. In its home 2000143 film more than 6 of its frontier decisions go for places beyond
  0.5 m outside the flat (60 %): no, 2 of its 138. Its loss is not the walks the Expected gave, but energy (below).
- X0U3WF8DKCRMIFO scores higher than X0U3WF8DKCRMIF (65 %), beats it (45 %): no, −0.384 ± 0.038 (0 won, 11 lost);
  robust −0.370 ± 0.039 (0 won, 14 lost).
- X0U3WF8DKCRMIFO scores higher than X0U3WF8DKCRM (10 %), beats it (5 %): no, −0.956 ± 0.037 (0 won, 18 lost);
  robust −0.896 ± 0.039 (0 won, 17 lost).
- At k0 in flat 5 X0U3WF8DKCRMIFO scores higher than X0U3WF8DKCRM (65 %): no, −0.077 ± 0.265.
- None of X0U3WF8DKCRMFO's and X0U3WF8DKCRMIFO's frontier decisions in the films goes for a place beyond 0.5 m
  outside the flat (75 %): yes, the farthest lies 0.42 m beyond the outline.
- The robust world agrees on whether X0U3WF8DKCRMFO beats, ties or loses to X0U3WF8DKCRM (70 %): yes, it ties in
  both: robust −0.033 ± 0.037 (0 won, 1 lost: 2-k0 −0.443 ± 0.150).

Deaths (lived less than 2 hours), of the 640 arenas of each column:

| teacher | nominal k0 | nominal k0.5 | robust k0 | robust k0.5 |
|---|---|---|---|---|
| X0U3WF8DKCRM | 32 | 14 | 61 | 51 |
| X0U3WF8DKCRMI (exp136) | 34 | 14 | 80 | 73 |
| X0U3WF8DKCRMF (exp137) | 106 | 24 | 142 | 48 |
| X0U3WF8DKCRMIF (exp137) | 106 | 25 | 144 | 59 |
| X0U3WF8DKCRMO | 29 | 23 | 58 | 48 |
| X0U3WF8DKCRMFO | 38 | 17 | 72 | 47 |
| X0U3WF8DKCRMIFO | 43 | 18 | 77 | 59 |

Where the differences come from, with `spider.paired --cells --columns fitness,gained,hits,contact_awake` (gained,
the energy gained, offspring + end − start, is new: b0ac4ba). At life 600 the blows cost 0.1 × hits, their weight,
not their number, and the touching 0.001 × contact_awake in seconds (nominal, over the 20 cells):

| pair | fitness | energy gained | the blows | the touching |
|---|---|---|---|---|
| X0U3WF8DKCRMO − X0U3WF8DKCRM | −0.094 ± 0.037 | −0.069 ± 0.035 | −0.018 ± 0.004 | −0.007 ± 0.001 |
| X0U3WF8DKCRMFO − X0U3WF8DKCRM | −0.058 ± 0.037 | −0.054 ± 0.035 | −0.000 ± 0.004 | −0.004 ± 0.001 |
| X0U3WF8DKCRMFO − X0U3WF8DKCRMF | +0.172 ± 0.041 | +0.231 ± 0.041 | −0.041 ± 0.003 | −0.018 ± 0.001 |
| X0U3WF8DKCRMIFO − X0U3WF8DKCRMIF | −0.384 ± 0.038 | −0.149 ± 0.041 | −0.174 ± 0.007 | −0.061 ± 0.002 |
| X0U3WF8DKCRMIFO − X0U3WF8DKCRM | −0.956 ± 0.037 | −0.608 ± 0.037 | −0.252 ± 0.007 | −0.096 ± 0.002 |

X0U3WF8DKCRMO takes 1.0 ± 0.2 blows more than X0U3WF8DKCRM, which cost 0.018: its loss is in the energy gained, and
in the robust world it gains as much (+0.002 ± 0.035). X0U3WF8DKCRMIFO is awake 535 ± 11 s more and asleep 570 ± 30 s
less, eats 1.96 ± 0.15 meals more at 0.52 ± 0.03 plates more, and takes 14.1 ± 0.3 blows more: its walking costs
0.61 more energy than its meals bring, and its blows and touching 0.35. Per flat at k0, in the six flats of 4 plates
it looks at 97 to 100 % of the floor (X0U3WF8DKCRM 94 to 97 %), eats at as many plates (3.70 to 3.91 against 3.73 to
3.83) and loses 0.99 to 1.42; in flats 3, 4, 5 and 7 it looks at 69 to 93 % (X0U3WF8DKCRM 48 to 78 %), eats at 0.9
to 1.6 plates more and loses 0.08 to 0.64.

![exp138: per flat, ordered by its plates, the look that stops at walls: the score over the teacher that stops at 4
plates (X0U3WF8DKCRM), the deaths and the plates eaten at k0, and in the four film arenas the frontier decisions awake,
split by where their places lie](images/exp138-look-stops-at-walls.png)

The films (`runs/chk138`, k0, nominal; each reproduces its arena's row of the score; the places outside counted by
`spider.trace_plot aims`), X0U3WF8DKCRM's from exp136 and exp137:

| arena | teacher | score | dockings | blows (their weight) | frontier decisions | for places outside | the farthest |
|---|---|---|---|---|---|---|---|
| home 2000134 | X0U3WF8DKCRM | 3.506 | 22 | 7 (1.06) | 152 | 23 | 0.23 m |
|  | X0U3WF8DKCRMO | 3.156 | 21 | 9 (2.00) | 202 | 36 | 0.38 m |
|  | X0U3WF8DKCRMFO | 3.178 | 21 | 9 (3.01) | 171 | 26 | 0.38 m |
|  | X0U3WF8DKCRMIFO | 1.004 | 23 | 35 (10.59) | 577 | 290 | 0.42 m |
| home 2000143 | X0U3WF8DKCRM | 1.484 | 19 | 10 (1.82) | 179 | 22 | 1.07 m |
|  | X0U3WF8DKCRMO | 1.834 | 21 | 11 (1.88) | 138 | 5 | 0.57 m |
|  | X0U3WF8DKCRMFO | 1.676 | 20 | 9 (1.79) | 155 | 6 | 0.22 m |
|  | X0U3WF8DKCRMIFO | 0.292 | 20 | 18 (4.16) | 461 | 187 | 0.27 m |
| flat 5 2000103 | X0U3WF8DKCRM | 3.262 | 24 | 27 (5.47) | 327 | 40 | 0.53 m |
|  | X0U3WF8DKCRMO | 2.114 | 19 | 11 (2.39) | 275 | 75 | 0.53 m |
|  | X0U3WF8DKCRMFO | 1.391 | 18 | 15 (2.51) | 277 | 17 | 0.17 m |
|  | X0U3WF8DKCRMIFO | 2.946 | 28 | 37 (7.69) | 679 | 78 | 0.27 m |
| flat 5 2000120 | X0U3WF8DKCRM | 2.500 | 19 | 6 (1.04) | 159 | 8 | 0.38 m |
|  | X0U3WF8DKCRMO | 2.514 | 19 | 5 (0.85) | 167 | 12 | 0.07 m |
|  | X0U3WF8DKCRMFO | 2.517 | 20 | 5 (0.69) | 198 | 39 | 0.26 m |
|  | X0U3WF8DKCRMIFO | 1.039 | 22 | 28 (4.24) | 595 | 117 | 0.36 m |

X0U3WF8DKCRMIFO's frontier decisions in 20-minute spells, in home arena 2000134: 237, 64, 0, 63, 101 and 112, of them
for places outside the flat 37, 24, 0, 37, 101 and 91; in 2000143: 144, 133, 0, 64, 120 and 0 (outside 6, 33, 0,
28, 120 and 0). X0U3WF8DKCRMFO in 2000134 makes all its 171 in the first 20 minutes, and then has 4 plates. Once the
rooms are seen, nearly all of X0U3WF8DKCRMIFO's frontier lies on the walls' line: `spider.map_diag` after 2 hours in
2000134 finds 71 frontier cells, 65 % within 0.1 m of a true surface and 32 % at 0.1 to 0.3 m (97 at 1.5 hours); in
2000143 143 (55 % and 41 %). The look stops at the first cell of a wall the map holds, so the cells on and just past
the wall's line that border the floor held free (between the wall's marks, and where the range's noise held the floor
free past them) are never looked at. A block of 4 × 4 cells stays a candidate while fewer than half its cells are
looked at, and the hand gives one up only on arriving, crossing it or a near echo of the sonar: a walk per stretch
of wall. The teacher that stops at 4 plates leaves them (183 frontier cells at 2 hours in 2000134, 73 % within 0.1 m
of a true surface); the one that explores fed with no end walks them.

![exp138: X0U3WF8DKCRMIFO's map after 2 hours in home arena 2000134 (k0, nominal): the cells looked at (light blue),
free but not looked at (yellow), that may hold an obstacle (pink) and occupied (red), its 71 frontier cells (orange
outlines) on the walls' line, the true walls (grey), its touches (black dots), the plates (circles, orange lit) and
where it ended (cross)](images/exp138-frontier-on-the-walls.png)

**Lessons.**

- The look and the floor held free agree once the look stops at walls: the free frontier then no longer runs out
  early (the deaths at k0 fall from 106 to 38) and sends the robot nowhere far outside (no decision in the films
  beyond 0.42 m of the outline), and the teacher that stops at 4 plates ties X0U3WF8DKCRM with it in both worlds.
- A frontier needs an end. A look that stops at the wall's first cell never looks at the wall's line, so the cells
  there that border the floor held free stay frontier for good, and the teacher that explores fed with no end walks
  the walls for the rest of the 2 hours (−0.956, its walks costing energy, blows and touching).
- Split a difference before naming its cause: X0U3WF8DKCRMO's 1.0 blows more cost 0.018, as the fitness prices blows
  by their weight, and its loss was in the energy gained. `spider.paired` gives the split now (b0ac4ba).

**Decision.** By the rule, X0U3WF8DKCRMFO ties X0U3WF8DKCRM in both worlds: the free frontier with the look that
stops at walls becomes the map of the explorers that follow, and no distil follows. The walls' line comes first:
`--occlude-depth D` (3ac2ba1) lets the look go on D past a wall's first cell, so the wall's cells and those just
behind it get looked at. exp139 tries it.

## 139. The look that goes on past the wall (2026-12-20, done: ends the walls' line; the explorer still loses)

**Question.** In exp138 the teacher that explores fed with no end, with the free frontier and the look that stops at
walls (X0U3WF8DKCRMIFO), lost 0.956 ± 0.037 to X0U3WF8DKCRM: a look that stops at a wall's first cell never looks at
the wall's line, so the cells there that border the floor held free stay frontier for good, and once the rooms are
seen it walks the walls until the 2 hours end. With `--occlude-depth D` the look goes on D past the first wall cell
the map holds, so the wall's own cells and those just behind it get looked at. Does the frontier then end once the
rooms are seen, and does exploring fed then pay?

Seen before this plan (the pilot that chose D, `runs/chk139p` and `runs/dg139p`, k0, nominal, in exp138's four film
arenas; X0U3WF8DKCRMIFO with D = 0.2, 0.3 and 0.5, X0U3WF8DKCRMFO with D = 0.3):

| D | score, the 4 films' mean | the blows' weight, summed | frontier decisions for places outside | frontier cells left in home 2000134 at 2 hours |
|---|---|---|---|---|
| 0 (exp138) | 1.320 | 26.68 | 672 | 71 |
| 0.2 | 0.963 | 20.27 | 639 | 25 |
| 0.3 | 1.708 | 22.20 | 559 | 8 |
| 0.5 | 1.705 | 16.17 | 347 | 1 |

- In the home films with D = 0.5 the frontier decisions all but end after 40 minutes: in 20-minute spells 221, 65,
  0, 28, 0 and 0 in arena 2000134 and 180, 97, 0, 0, 0 and 0 in 2000143 (D = 0: 237, 64, 0, 63, 101 and 112; 144,
  133, 0, 64, 120 and 0). With D = 0.3, 115 of them still come in 2000143's last spell, and 34 of that film's go
  for places just beyond 0.5 m outside the flat (the farthest 0.52 m). D = 0.5 is chosen.
- The single films vary a lot: with D = 0.5 X0U3WF8DKCRMIFO scores 2.860 in home arena 2000134 (D = 0: 1.004,
  X0U3WF8DKCRM 3.506) but 0.848 in flat 5's 2000103 (D = 0: 2.946). X0U3WF8DKCRM's mean over the four is 2.688,
  X0U3WF8DKCRMFO's 2.190, and with D = 0.3 2.558.

**Setup.** `--occlude-depth D` (3ac2ba1): with `--occlude`, a camera ray that meets a cell the map holds as an
obstacle goes on D further, then stops (depth 0 is exp138's look, pinned by the tests). Two arms, exp138's with
`--occlude-depth 0.5` added (`/tmp/x113/q139.sh`, diffed against exp138's queue):

- X0U3WF8DKCRMFOD5: X0U3WF8DKCRMFO, the teacher that stops exploring fed at 4 plates.
- X0U3WF8DKCRMIFOD5: X0U3WF8DKCRMIFO, the one that explores fed with no end.

Scored as exp138: 20 cells (ten flats, k0 and k0.5), 64 arenas, nominal and robust, 2 hours, on pc2, pc1 and the Mac:
`runs/exp139/exp139-<arm>-<flat>-k<0|05>-s7200.{tsv,txt}`. Paired per arena with `spider.paired --cells` (with the
split into energy gained, blows and touching) against X0U3WF8DKCRM (exp130) and the same arm with D = 0 (exp138).
Films in exp138's four arenas: the pilot's (`runs/chk139p`, run with the same flags).

**Expected** (nominal; over the 20 cells; "beats" beyond twice the standard error):

- X0U3WF8DKCRMIFOD5 scores higher than X0U3WF8DKCRMIFO: 90 %; beats it: 75 %.
- X0U3WF8DKCRMIFOD5 scores higher than X0U3WF8DKCRM: 15 %; beats it: 5 %; loses to it: 75 %. Exploring the rest of a
  flat of 4 plates after its 4 plates are found still costs, now once.
- X0U3WF8DKCRMIFOD5 loses less than 0.4 to X0U3WF8DKCRM: 40 %.
- X0U3WF8DKCRMIFOD5's loss to X0U3WF8DKCRM is for the most part energy gained, not blows and touching: 70 %.
- At k0 in flats 3, 4, 5 and 7 X0U3WF8DKCRMIFOD5 scores higher than X0U3WF8DKCRM on their mean (X0U3WF8DKCRMIFO:
  −0.416): 35 %.
- X0U3WF8DKCRMFOD5 scores higher than X0U3WF8DKCRMFO: 55 %; beats it: 15 %; loses to it: 15 %.
- X0U3WF8DKCRMFOD5 scores higher than X0U3WF8DKCRM: 45 %; beats it: 10 %; loses to it: 15 %.
- At k0 neither arm dies in more of the 640 arenas than its exp138 arm (38 and 43) plus 10: 80 %.
- The robust world agrees with the nominal on whether X0U3WF8DKCRMIFOD5 beats, ties or loses to X0U3WF8DKCRMIFO: 85 %.

If X0U3WF8DKCRMIFOD5 or X0U3WF8DKCRMFOD5 beats X0U3WF8DKCRM and does not lose in the robust world, it becomes the
teacher (X0U3WF8DKCRMIFOD5 first if both do): the next distil learns from it (3 seeds, exp130's `--init` with the
teacher's memory grafted after, as exp132), with the pupils' map under the same flags. If X0U3WF8DKCRMFOD5 does not
lose to X0U3WF8DKCRMFO in either world, D = 0.5 joins the explorers' map. If X0U3WF8DKCRMIFOD5 still loses to
X0U3WF8DKCRM, the split and the per flat means show where: a loss in the flats of 4 plates is what exploring a flat
whose plates are all found costs, and the next question is when exploring fed should stop.

**Actual (23:40 on 20.12).** The look past the wall does what it was for, and exploring fed still loses: with D = 0.5
X0U3WF8DKCRMIFOD5 beats X0U3WF8DKCRMIFO by 0.285 ± 0.032 (nominal; 20 cells, 1280 arenas; 11 cells won, none lost),
but it loses 0.671 ± 0.038 to X0U3WF8DKCRM, more than the 0.4 hoped for. X0U3WF8DKCRMFOD5 ties both X0U3WF8DKCRMFO
and X0U3WF8DKCRM, in both worlds.

| Pair (nominal; robust in brackets) | Score | Energy gained | Blows | Touching | Cells won / lost |
|---|---|---|---|---|---|
| X0U3WF8DKCRMIFOD5 − X0U3WF8DKCRMIFO | **+0.285 ± 0.032** (+0.310 ± 0.033) | +0.206 | +0.062 | +0.016 | 11 / 0 |
| X0U3WF8DKCRMIFOD5 − X0U3WF8DKCRM | **−0.671 ± 0.038** (−0.586 ± 0.042) | −0.402 | −0.190 | −0.080 | 0 / 17 |
| X0U3WF8DKCRMFOD5 − X0U3WF8DKCRMFO | +0.035 ± 0.036 (+0.041 ± 0.036) | +0.023 | +0.008 | +0.004 | 1 / 0 |
| X0U3WF8DKCRMFOD5 − X0U3WF8DKCRM | −0.023 ± 0.035 (+0.009 ± 0.038) | −0.031 | +0.008 | −0.000 | 0 / 1 |

(The blows' price is 0.1 a unit of their weight, touching's 0.001 a second awake; `spider.paired --columns`.)

- X0U3WF8DKCRMIFOD5 scores higher than X0U3WF8DKCRMIFO (90 %) and beats it (75 %): yes to both, at k0 +0.330 ± 0.053
  and at k0.5 +0.240 ± 0.037; robust +0.310 ± 0.033 (13 cells won, none lost).
- X0U3WF8DKCRMIFOD5 scores higher than X0U3WF8DKCRM (15 %), beats it (5 %): no; loses to it (75 %): yes, −0.671 ±
  0.038, at k0 −0.566 ± 0.062 and at k0.5 −0.776 ± 0.044. It loses less than 0.4 (40 %): no.
- Its loss is for the most part energy gained (70 %): yes, −0.402 of the −0.671; the blows cost 0.190 (1.90 units of
  weight more), touching 0.080 (80 s more).
- At k0 in flats 3, 4, 5 and 7 it scores higher than X0U3WF8DKCRM on their mean (35 %): no, −0.263 (X0U3WF8DKCRMIFO
  −0.416); only flat 5 is above, +0.230 ± 0.272.
- X0U3WF8DKCRMFOD5 scores higher than X0U3WF8DKCRMFO (55 %): yes, +0.035 ± 0.036; it neither beats (15 %) nor loses
  (15 %): a tie, robust +0.041 ± 0.036.
- X0U3WF8DKCRMFOD5 scores higher than X0U3WF8DKCRM (45 %): no, −0.023 ± 0.035; it neither beats (10 %) nor loses
  (15 %): a tie, robust +0.009 ± 0.038.
- At k0 neither arm dies in more of the 640 arenas than its exp138 arm plus 10 (80 %): yes, X0U3WF8DKCRMFOD5 in 40
  (X0U3WF8DKCRMFO 38), X0U3WF8DKCRMIFOD5 in 41 (X0U3WF8DKCRMIFO 43); X0U3WF8DKCRM in 32.
- The robust world agrees on X0U3WF8DKCRMIFOD5 against X0U3WF8DKCRMIFO (85 %): yes, both beat.

Where X0U3WF8DKCRMIFOD5 loses to X0U3WF8DKCRM, by flat group (nominal, the cells' arenas pooled; exp138's
X0U3WF8DKCRMIFO for comparison):

| Flats | Score | Energy gained | Blows | Touching | Plates | Meals | Awake (s) | X0U3WF8DKCRMIFO's score |
|---|---|---|---|---|---|---|---|---|
| 3, 4, 5, 7 (6 to 10 plates), k0 | −0.263 ± 0.120 | +0.131 | −0.276 | −0.118 | +1.30 | +4.09 | +605 | −0.416 ± 0.111 |
| 3, 4, 5, 7, k0.5 | −0.555 ± 0.084 | −0.064 | −0.346 | −0.145 | +1.36 | +5.40 | +838 | −0.642 ± 0.082 |
| the six of 4 plates, k0 | −0.769 ± 0.066 | −0.632 | −0.096 | −0.041 | −0.05 | −0.14 | +231 | −1.217 ± 0.066 |
| the six of 4 plates, k0.5 | −0.924 ± 0.050 | −0.752 | −0.122 | −0.050 | −0.02 | +0.02 | +299 | −1.266 ± 0.053 |

The pilot's films (the figure's bottom row) show the frontier's end: with D = 0.5 the explorer's frontier decisions
at home all but stop after 40 minutes (28 later in one film, none in the other), but in flat 5 they go on to the end
of the 2 hours. Its weak film there (arena 2000103,
0.848 against D = 0's 2.946) is no fault of D: the map (`runs/dg139p`) shows that it went up to y = 4.6 m in its first
20 minutes and charged at the top, so it never reached the lower corridor and its plates 4, 1 and 5; the frontier left
at 2 hours is floor not yet seen (that corridor, and plate 6's room seen through a door).

![exp139: each arm's score over X0U3WF8DKCRM per flat at k0 and at k0.5 (nominal, bars ±2 errors), the deaths at k0
of 64 arenas, and the frontier decisions awake per 20 minutes in exp138's four film arenas at
k0](images/exp139-look-past-wall.png)

**Lessons.**

- A look that goes 0.5 m past the wall ends the frontier on the walls' line: in the flats of 4 plates the explorer's
  loss to X0U3WF8DKCRM falls from 1.24 to 0.85 (the 12 cells' mean), and at k0 its blows' price there halves.
- What is left there is the walk itself: once the 4 plates are known X0U3WF8DKCRM stops, and the explorer walks the
  rest of the flat (231 s more awake at k0) for plates that are not there. The map's looked cells are never forgotten
  (forgetting is about the plates' regrowth), so this is paid once a life.
- In the bigger flats the explorer finds 1.3 more plates and eats 4 to 5 more meals; at k0 that already pays in
  energy (+0.131), but the blows and touching on the way (−0.394) eat it. In flat 5 it is slightly ahead (+0.230 ±
  0.272 at k0), and its exploring there lasts past the 2 hours: the life ends before the exploring pays back.
- The score prices a blow and a second of touching the same whatever the life's length (`--life 600` is the
  battery's), and the energy it counts grows with the life. A cost paid once against gains that come at every meal
  after is judged by how long the life is, and 2 hours may be too short for it.

**Decision.** By the rule: no teacher beats X0U3WF8DKCRM, so no distil follows; X0U3WF8DKCRMFOD5 does not lose to
X0U3WF8DKCRMFO in either world, so D = 0.5 joins the explorers' map (`--occlude --occlude-depth 0.5`). The explorer
still loses, in the flats of 4 plates by what exploring a flat whose plates are all found costs. Before asking when
exploring fed should stop, exp140 asks whether 2 hours is long enough to judge it.

## 140. The teachers over 6 hours (2026-12-20, done: a tie; the look past the wall hides the room behind a door)

**Question.** In exp139 X0U3WF8DKCRMIFOD5, the teacher that explores fed with no end with the look 0.5 m past the wall,
lost 0.671 ± 0.038 to X0U3WF8DKCRM over the standard 2 hours. Exploring costs once a life, and the plates it finds
pay at every meal after; the score's prices of blows and touching do not grow with the life. Over a 6-hour life, does
exploring fed pay?

Seen before this plan: exp139's split by flat group (its Actual). In flats 3, 4, 5 and 7 at k0 the explorer gains
0.131 more energy than X0U3WF8DKCRM in 2 hours at 1.30 more plates and loses it on blows and touching; in the flats
of 4 plates it walks 231 s more for plates that are not there. In flat 5 it is slightly ahead already (within the
error), and its exploring there goes on past 2 hours.

**Setup.** exp139's cells with `--seconds 21600` instead of 7200 (`/tmp/x113/q140.sh`, diffed against exp139's
queue): X0U3WF8DKCRM and X0U3WF8DKCRMIFOD5, 20 cells each (ten flats, k0 and k0.5), the same 64 arenas, nominal and
robust, on pc2, pc1 and the Mac: `runs/exp140/exp140-<arm>-<flat>-k<0|05>-s21600.{tsv,txt}`. Paired per arena with
`spider.paired --cells` and the split, over the 20 cells and apart for flats 3, 4, 5 and 7 (6 to 10 plates) and the
six of 4 plates. A death is a life shorter than 21600 s.

**Expected** (nominal; over the 20 cells unless said; "beats" beyond twice the standard error):

- X0U3WF8DKCRMIFOD5 − X0U3WF8DKCRM is higher than at 2 hours (−0.671): 80 %.
- X0U3WF8DKCRMIFOD5 scores higher than X0U3WF8DKCRM: 25 %; beats it: 15 %; loses to it: 55 %. The flats of 4 plates
  are 12 of the 20 cells, and there the cost stays.
- In flats 3, 4, 5 and 7 (8 cells) X0U3WF8DKCRMIFOD5 scores higher than X0U3WF8DKCRM on their mean: 65 %; at k0
  (4 cells): 70 %.
- In the flats of 4 plates (12 cells) it still scores lower than X0U3WF8DKCRM: 85 %; within 0.3 of the 2 hours'
  −0.846 there: 55 %.
- In flats 3, 4, 5 and 7 its energy gained over X0U3WF8DKCRM is positive at both k: 65 %.
- At k0 X0U3WF8DKCRMIFOD5 dies in at most 15 more of the 640 arenas than X0U3WF8DKCRM: 70 %.
- The robust world agrees with the nominal on whether X0U3WF8DKCRMIFOD5 beats, ties or loses to X0U3WF8DKCRM: 75 %.

If X0U3WF8DKCRMIFOD5 beats X0U3WF8DKCRM over the 20 cells at 6 hours and does not lose in the robust world, the
2-hour score hides what exploring is for: I propose to the user a longer standard life for scoring and training,
weighed against its 3 times the computing, and do not change it alone. If it scores higher only in flats 3, 4, 5 and
7, exploring pays where there are plates to find, and the next question is when exploring fed should stop. If it
loses at 6 hours there too, exploring fed does not pay in these worlds even when its cost is paid once, and its cost
comes next: the blows on the way and the frontier that issue #53 would end sooner.

**Actual.** Partly as expected, and its deaths found a fault. Over 6 hours X0U3WF8DKCRMIFOD5 no longer loses to
X0U3WF8DKCRM: −0.045 ± 0.108 (2 hours: −0.671 ± 0.038), a tie in both worlds. Where there are plates to find it pays
well (flats 3, 4, 5 and 7: +1.841), and in the flats of 4 plates it loses more than at 2 hours (−1.302 against
−0.846). Most of its extra deaths are in flat 9 (8 against none), and they come from the look past the wall: it marks
the room behind a door as looked at, so the frontier never leads there.

- X0U3WF8DKCRMIFOD5 − X0U3WF8DKCRM is higher than at 2 hours (80 %): yes, −0.045 ± 0.108.
- It scores higher (25 %): no; beats it (15 %): no; loses to it (55 %): no. A tie: 5 cells won, 10 lost; at k0
  +0.150 ± 0.180, at k0.5 −0.240 ± 0.119.
- In flats 3, 4, 5 and 7 it scores higher on their mean (65 %): yes, +1.841; at k0 (70 %): yes, +2.085 ± 0.396
  (k0.5: +1.596 ± 0.269). Flat 5 at k0: +4.434 ± 0.985.
- In the flats of 4 plates it still scores lower (85 %): yes, −1.302; within 0.3 of the 2 hours' −0.846 (55 %): no,
  0.456 lower.
- In flats 3, 4, 5 and 7 its energy gained over X0U3WF8DKCRM is positive at both k (65 %): yes, +3.328 at k0 and
  +2.894 at k0.5.
- At k0 it dies in at most 15 more of the 640 arenas (70 %): yes, 51 against 37 (+14); flat 9 alone 8 against none.
- The robust world agrees (75 %): yes, a tie there too: −0.115 ± 0.121, 5 cells won, 8 lost.

By flat group (nominal, the cells' arenas pooled; exp139's score over 2 hours for comparison):

| Flats | Score | Energy gained | Blows | Touching | Plates | Meals | Awake (s) | Score over 2 hours |
|---|---|---|---|---|---|---|---|---|
| 3, 4, 5, 7 (6 to 10 plates), k0 | +2.085 ± 0.396 | +3.328 | −0.867 | −0.376 | +2.01 | +19.18 | +1968 | −0.263 ± 0.120 |
| 3, 4, 5, 7, k0.5 | +1.596 ± 0.269 | +2.894 | −0.917 | −0.381 | +1.81 | +19.62 | +2163 | −0.555 ± 0.084 |
| the six of 4 plates, k0 | −1.140 ± 0.153 | −1.009 | −0.090 | −0.041 | −0.10 | −1.41 | +245 | −0.769 ± 0.066 |
| the six of 4 plates, k0.5 | −1.464 ± 0.102 | −1.228 | −0.166 | −0.070 | −0.04 | −0.80 | +401 | −0.924 ± 0.050 |

(Plates: those it charged at. Deaths at k0 of 64 arenas, X0U3WF8DKCRM / X0U3WF8DKCRMIFOD5: home 3 / 3, flat 1 4 / 2,
2 3 / 1, 6 1 / 4, 8 5 / 7, 9 0 / 8, 3 1 / 3, 7 3 / 4, 4 6 / 10, 5 11 / 9.)

The films (the figure's bottom row) show the explorer's frontier at home ending in the first 2 hours, and in flat 5
going on for most of the 6. In flat 5's arena 2000120 it scores 17.27 against X0U3WF8DKCRM's 8.39 (136 dockings
against 58); in the other three arenas 0.47 to 0.74 less.

![exp140: per flat, X0U3WF8DKCRMIFOD5's score over X0U3WF8DKCRM at k0 and at k0.5 over 2 hours (exp139 against exp130) and over 6 hours, the deaths at k0, and the frontier decisions awake per hour in exp138's four film arenas over 6 hours at k0](images/exp140-six-hours.png)

**Why the flats of 4 plates lose more over a longer life.** exp139 thought the walk after the plates are found was
paid once a life, and the walk is: in the arenas where neither arm dies (347 of 384 at k0) the explorer is awake 255 s
more than X0U3WF8DKCRM over 2 hours and 294 s more over 6. But its loss there still grows, from −0.777 to −1.071 ±
0.139: it takes less from the plates (offspring −0.571, then −0.914), the refill lost at plates it has not charged at
yet grows (−0.026, then +0.183), and by 6 hours it has charged at 3.88 of the 4 plates against X0U3WF8DKCRM's 3.94
(at 2 hours 3.82 against 3.83). The arenas with a death in either arm make 15 % of the loss at k0 (5 % at k0.5).

**Flat 9's deaths.** Seven of the explorer's eight deaths there at k0 come in its first 23 minutes (500 to 1389 s,
with 2 or 3 meals; the eighth at 5.2 hours). map_diag reproduces all seven, and its new layer (lavender: the cells
the map knows nothing of but has looked at) shows why. The look 0.5 m past the wall marks the strip behind every
wall cell of the map as looked at, a door's jambs too, though the map knows nothing there. The blocks across a
doorway become half looked at and close, and with `--frontier-free` the unlooked cells beyond no longer touch the
floor held free: the room behind the door drops out of the frontier, and the explorer takes the flat for explored.
In arena 2000113 it never looks at the north-west room with plates 0 and 1 (3 frontier cells left, 1176 unknown
cells looked at), falls asleep hungry 1.27 m from a dark plate and dies at 988 s; in 2000148 it never enters the west
half with plates 0 and 2 (the figure's top row). X0U3WF8DKCRMIFO (no look past the wall) and X0U3WF8DKCRM live the
30 minutes in both arenas they were run in (2000113, 2000135); X0U3WF8DKCRMIFO keeps 192 and 163 frontier cells
there, with 475 and 262 unknown cells looked at. exp139's four film arenas did not show this.

The fix, `--occlude-known` (commit 599c68f): past the first obstacle the look goes on only over cells the map knows,
and stops at the first it knows nothing of. The wall's line is still looked at, the next room's floor is not. With
it the explorer explores both rooms and lives the 30 minutes (the figure's bottom row; the pilot is exp141's).

![exp140: map_diag's maps of X0U3WF8DKCRMIFOD5 in flat 9's arenas 2000113 and 2000148 over 1800 s (top), and the same with --occlude-known (bottom): lavender, the unknown cells looked at; orange squares, the frontier; amber circles are lit plates, grey ones dark; the way goes from blue to red, black where it touches, × where it ends](images/exp140-d5-blind-strip.png)

**Lessons.**

- Over 6 hours exploring fed pays where there are plates to find: in flats 3, 4, 5 and 7 at k0 the explorer charges
  at 2 more plates and makes 19 more meals, and its energy (+3.33) is far more than its blows and touching cost
  (−1.24). Over 2 hours it was −0.26 there: a 2-hour life hides most of what exploring is for.
- The look past the wall has a cost exp139 did not see: it marks the room behind a door as looked at, so the
  explorer may never go there. Most of its extra deaths come from it (flat 9), and so does the plate it finds late
  in the flats of 4 plates.
- exp139's "paid once a life" holds for the walk, not for a plate not found: that plate's refill is lost for the
  rest of the life, so the loss grows with the life.
- If the explorer's lead grew on as it did from 2 to 6 hours (+0.157 an hour), it would beat X0U3WF8DKCRM by about
  0.9 over 12 hours. Which teacher is the best depends on the life we judge them over.

**Decision.** By the rule, the second branch: the explorer scores higher only in flats 3, 4, 5 and 7, so exploring
pays where there are plates to find, and when exploring fed should stop is the next question. The look's fault
comes first: `--occlude-known` (599c68f) stops the look past the wall at the first cell the map knows nothing of, and
exp141 scores the explorer with it against X0U3WF8DKCRM over 6 hours and over 2. The standard life stays 2 hours
until the user decides.

**Also measured (01:00 on 21.12): what knowing every plate is worth over 6 hours.** X0U3WF8DKCRM at k1 against itself
at k0 over 6 hours (pc1, `runs/exp140/exp140-X0U3WF8DKCRM-<flat>-k1-s21600`): +5.904 ± 0.158, all ten cells won (2
hours, exp135: +2.424 ± 0.062); it stores 12.791 at k1 and 6.887 at k0. The prize grows with the life where there are
plates to find: +12.02 in flats 3, 4, 5 and 7 (2 hours: +4.30), +1.83 in the flats of 4 plates (+1.17). Of the big
flats' 12.02 the explorer wins +2.085 at k0: most of what exploring could win there is still to win.

![exp140: per flat, X0U3WF8DKCRM at k1 against itself at k0 over 2 hours (exp135 against exp130) and over 6 hours, and X0U3WF8DKCRMIFOD5 against X0U3WF8DKCRM at k0 over 6 hours, nominal, paired per arena; the bars are the standard errors](images/exp140-k1-prize.png)

## 141. The look past the wall that stops at the unknown (2026-12-21, done: it loses; the map has floor past walls)

**Question.** In exp140 the explorer X0U3WF8DKCRMIFOD5 tied X0U3WF8DKCRM over 6 hours: it won in flats 3, 4, 5 and 7
and lost more in the flats of 4 plates, partly because its look 0.5 m past a wall marks the room behind a door as
looked at. With `--occlude-known` (599c68f; the letter K) the look past the wall goes on only over cells the map knows
and stops at the first it knows nothing of. Does the explorer with it beat X0U3WF8DKCRM over 6 hours, and over the
standard 2?

**Seen before this plan**, the pilot (map_diag, `runs/dg141p`). Expected at 00:45, before it ran: in flat 9's seven
arenas where X0U3WF8DKCRMIFOD5 died within 24 minutes, X0U3WF8DKCRMIFOD5K lives the 30 minutes in at least 5, looks at
no more than 600 unknown cells and keeps at least 30 frontier cells; in the four film arenas over 2 hours it leaves at
most 25 frontier cells in home's 2000134, and its mean score is within 0.3 of X0U3WF8DKCRMIFOD5's 1.705. Three of the
five held.

- In flat 9 it lives the 30 minutes in 6 of the 7 arenas, with 61 to 178 frontier cells (X0U3WF8DKCRMIFOD5 at its
  death: 3 to 66), but it looks at 511 to 745 unknown cells, more than 600 in 4. In the seventh, 2000140, it dies at
  483 s: with both plates it knows dark, it goes for frontier cells by the shower and the washbasin for 112 s.
- Over 2 hours it leaves 10 frontier cells in home's 2000134 (X0U3WF8DKCRMIFOD5: 1; X0U3WF8DKCRMIFO: 71), but its mean
  score is 1.266, 0.439 below X0U3WF8DKCRMIFOD5's: −1.03 and −1.11 in home's two arenas, +0.82 and −0.43 in flat 5's.
  It goes for frontier outside the flat for 2260 s in the four (X0U3WF8DKCRMIFOD5: 763 s): past an outer wall the
  look now stops one cell out, so part of the walls' line is back. It also finds more: in flat 5's 2000103 its map
  holds 11155 cells of floor (6688), and it makes 44 meals (20), in rooms X0U3WF8DKCRMIFOD5 never entered (figure).

![exp141's pilot: map_diag's maps over 2 hours of X0U3WF8DKCRMIFOD5 (top) and of X0U3WF8DKCRMIFOD5K (bottom) in home's arena 2000134 and flat 5's 2000103: blue to red the path, black where it touches, orange squares the frontier, lavender the unknown cells looked at](images/exp141-pilot.png)

**Setup.** exp140's cells with the arm X0U3WF8DKCRMIFOD5K, X0U3WF8DKCRMIFOD5 with `--occlude-known`
(`/tmp/x113/q141.sh`, q140.sh with the letter K; queued as pc2 freed, before the pilot's second part ended): 20 cells
(ten flats, k0 and k0.5) of 64 arenas, nominal and robust, over 21600 s and over 7200 s, on pc2:
`runs/exp141/exp141-X0U3WF8DKCRMIFOD5K-<flat>-k<0|05>-s<21600|7200>.{tsv,txt}`. Paired per arena with
`spider.paired --cells`: over 6 hours with exp140's X0U3WF8DKCRM and X0U3WF8DKCRMIFOD5, over 2 hours with exp130's
X0U3WF8DKCRM and exp139's X0U3WF8DKCRMIFOD5 (`/tmp/x113/an141.sh`); the flat groups as in exp140
(`/tmp/x113/groups141.py`). Films over 6 hours in the four film arenas (`runs/chk141`).

**Expected** (nominal, over the 20 cells unless said; "beats" means by more than twice the standard error):

- Over 6 hours it scores higher than X0U3WF8DKCRMIFOD5: 50 %; beats it: 25 %; loses to it: 20 %.
- Over 6 hours it scores higher than X0U3WF8DKCRM: 45 %; beats it: 15 %; loses to it: 20 %.
- Over 2 hours it scores higher than X0U3WF8DKCRMIFOD5: 35 %; it loses to X0U3WF8DKCRM: 95 %.
- At k0 over 6 hours it dies in fewer of the 640 arenas than X0U3WF8DKCRMIFOD5 (51): 70 %; in at most 3 of flat 9's
  64 (X0U3WF8DKCRMIFOD5: 8): 65 %.
- Over 6 hours in flats 3, 4, 5 and 7 its lead over X0U3WF8DKCRM is above X0U3WF8DKCRMIFOD5's (+1.841): 60 %. In the
  flats of 4 plates its loss is smaller than X0U3WF8DKCRMIFOD5's (−1.302): 40 %; it still loses there: 95 %.
- In the flats of 4 plates over 6 hours it is awake longer than X0U3WF8DKCRMIFOD5: 75 %.
- The robust world agrees with the nominal on whether it beats, ties or loses to X0U3WF8DKCRM over 6 hours: 75 %.

If it beats X0U3WF8DKCRM over 6 hours and does not lose to it in the robust world, it is the best teacher over 6
hours: I ask the user whether to make the standard life longer, with the 2-hour result beside it. If it ties or beats
X0U3WF8DKCRMIFOD5 over 6 hours without beating X0U3WF8DKCRM, K stays in the explorer's look, and the walls' line it
brings back is the next fault to end: a look that sees a wall's far side without looking into the room behind a door.
If it loses to X0U3WF8DKCRMIFOD5, the walls' line costs more than the rooms it finds: K is dropped, and the next look
must do both.

**Actual.** Not as expected: X0U3WF8DKCRMIFOD5K loses, to X0U3WF8DKCRMIFOD5 and to X0U3WF8DKCRM, over 6 hours and
over 2. It dies less than X0U3WF8DKCRMIFOD5, but its exploring does not end. The camera's readings too far map floor
past the outer walls, and K's look leaves the unknown cells beside that floor unlooked, so they stay frontier.

- Over 6 hours it scores higher than X0U3WF8DKCRMIFOD5 (50 %): no, −1.087 ± 0.098, 0 cells won, 16 lost; beats it
  (25 %): no; loses to it (20 %): yes.
- Over 6 hours it scores higher than X0U3WF8DKCRM (45 %): no, −1.132 ± 0.101, 3 cells won, 12 lost; beats it (15 %):
  no; loses to it (20 %): yes.
- Over 2 hours it scores higher than X0U3WF8DKCRMIFOD5 (35 %): no, −0.196 ± 0.032, 0 cells won, 10 lost; it loses to
  X0U3WF8DKCRM (95 %): yes, −0.867 ± 0.038.
- At k0 over 6 hours it dies in fewer of the 640 arenas than X0U3WF8DKCRMIFOD5 (70 %): yes, 40 against 51
  (X0U3WF8DKCRM: 37); in at most 3 of flat 9's 64 (65 %): no, 4. Three of the four come in its first 22 minutes (321,
  483 and 1309 s), in arenas 2000122, 2000140 and 2000136; X0U3WF8DKCRMIFOD5 died early in seven, 2000140 among
  them.
- Over 6 hours in flats 3, 4, 5 and 7 its lead over X0U3WF8DKCRM is above X0U3WF8DKCRMIFOD5's (60 %): no, +0.678 ±
  0.217 against +1.841. In the flats of 4 plates its loss is smaller (40 %): no, −2.339 ± 0.097 against −1.302; it
  still loses there (95 %): yes.
- In the flats of 4 plates over 6 hours it is awake longer than X0U3WF8DKCRMIFOD5 (75 %): yes, 390 s more at k0 and
  318 s at k0.5.
- The robust world agrees on X0U3WF8DKCRM over 6 hours (75 %): yes, it loses there too, −1.018 ± 0.112.

By flat group, over X0U3WF8DKCRMIFOD5 (nominal, the cells' arenas pooled; over 2 hours exp139's):

| Flats | Score | Energy gained | Blows | Touching | Plates | Meals | Awake (s) | Score over 2 hours |
|---|---|---|---|---|---|---|---|---|
| 3, 4, 5, 7 (6 to 10 plates), k0 | −0.679 ± 0.368 | −0.165 | −0.391 | −0.124 | +0.20 | +4.15 | +548 | +0.002 ± 0.115 |
| 3, 4, 5, 7, k0.5 | −1.646 ± 0.197 | −1.188 | −0.351 | −0.107 | −0.01 | +1.80 | +542 | −0.082 ± 0.069 |
| the six of 4 plates, k0 | −1.076 ± 0.135 | −0.798 | −0.210 | −0.068 | +0.03 | +0.96 | +390 | −0.305 ± 0.047 |
| the six of 4 plates, k0.5 | −0.998 ± 0.101 | −0.748 | −0.191 | −0.058 | +0.04 | +0.23 | +318 | −0.295 ± 0.038 |

(Blows and touching: their price in the score. Plates: those it charged at. Deaths at k0 of 64 arenas,
X0U3WF8DKCRMIFOD5 / X0U3WF8DKCRMIFOD5K: home 3 / 5, flat 1 2 / 3, 2 1 / 2, 6 4 / 3, 8 7 / 1, 9 8 / 4, 3 3 / 2,
7 4 / 3, 4 10 / 6, 5 9 / 11.) It finds no more plates and makes more meals, yet gains less: it is awake 431 s more
over the 20 cells, and takes 13 more blows.

![exp141: per flat at k0, X0U3WF8DKCRMIFOD5 (exp140) and X0U3WF8DKCRMIFOD5K over X0U3WF8DKCRM over 6 hours, and X0U3WF8DKCRMIFOD5K over X0U3WF8DKCRMIFOD5 over 2 hours, nominal, paired per arena; below, the deaths at k0 over 6 hours](images/exp141-scores.png)

**Why its exploring does not end.** map_diag's new `--targets` (commit d07ebcf) reports what the frontier it goes for
lies on. In the four film arenas over 2 hours (`runs/dg141t`), X0U3WF8DKCRMIFOD5K went for frontier outside the flat
for 2260 s of the 7258 s it went for frontier, X0U3WF8DKCRMIFOD5 for 763 s of 4187: 1151 s of it in the outer
wall's own 0.16 m, 1007 s from 0.16 to 0.5 m past the outline, 102 s further. The map shows why (the figure): it
holds floor free 1 to 3 cells past the line of obstacles along the outer wall, and there are gaps in that line.

- The camera's readings go too far. With `--camera-measured` it reads true · (1 + error), with error 0.027 +
  0.174 · (a place's normal value) + 0.033 · (a frame's): one place in five reads 17 % too far or more, 0.35 m at 2 m.
  The map marks free up to the reading − 0.1 m, so it maps floor past the wall, and the free steps over the wall's own
  cells open gaps in its line. The sonar is accurate, and its marks agree with the walls.
- With `--frontier-free` the way to the frontier goes on from cells held free, so it gets out through the gaps.
- K's look stops at the first unknown cell past an obstacle, so the unknown cells beside that outside floor are never
  looked at, and they stay frontier. X0U3WF8DKCRMIFOD5's look goes on 0.5 m past any wall, over them.

The real camera has the same errors (they were measured), so the map, not the world, is at fault: issue #57.

![exp141: X0U3WF8DKCRMIFOD5K's map in home's arena 2000143 after 2 hours (map_diag --targets, runs/dg141t); right, the box enlarged: red, the map's obstacles along the east outer wall; pale blue, the floor the map holds free, outside the flat too; lavender, unknown cells looked at; orange squares, frontier; the magenta dot, a frontier target it went for outside the flat](images/exp141-camera-leak.png)

**Lessons.**

- Stopping the look past a wall at the first unknown cell keeps the room behind a door in the frontier (flat 9's
  deaths 8 to 4, all deaths 51 to 40), but over 6 hours it costs 1.09 more than it saves.
- X0U3WF8DKCRMIFOD5's look 0.5 m past every wall hid a fault in the map: the camera's readings too far map floor past
  the walls and gaps in their line. A look cannot be judged apart from the map it looks over.
- An exploring that does not end costs most where there is least to find: in the flats of 4 plates over 6 hours it
  loses 2.34 to X0U3WF8DKCRM, against X0U3WF8DKCRMIFOD5's 1.30.

**Decision.** By the rule, the third branch: it loses to X0U3WF8DKCRMIFOD5, so K alone is dropped, and the next look
must do both. `--occlude-wall` (commit bba650a; the letter T): past the first obstacle the look first goes on over
any cells for a wall's thickness, then by K's rule. It looks at the outer wall's far side and at the floor the camera
mapped past it, and stops at a room's unknown floor behind a door. Its pilot is exp142's. The map's fault itself is
issue #57; a margin on the camera's free marks is the fix at its source, for an experiment of its own.

## 142. A margin on the camera's range (2026-12-21, done: it pays; the explorer wins over 6 hours, loses over 2)

**Question.** exp141 found that the map holds floor free past the walls (issue #57): the camera reads one place in
five 17 % too far or more, and past 1.5 m it misses half the places and reads none, which frees floor to 1.9 m,
through a wall 1.5 to 1.9 m away. With `--camera-margin 0.35` (commit 35d9d57; the letter G35) the map takes the floor
free along a camera ray only up to a cell short of the reading over 1.35, the reading's own cell still occupied, and a
ray that reads none looks only as far as it frees. With it, is the explorer with K's look, X0U3WF8DKCRMIFOD5KG35, the
best teacher over 6 hours: does it beat X0U3WF8DKCRM? And do X0U3WF8DKCRM and X0U3WF8DKCRMIFOD5 gain from it?

**Seen before this plan.**

- The pilot of `--occlude-wall` (commit bba650a; the letter T: past the first obstacle the look goes on over any
  cells for 0.3 m (T3) or 0.2 m (T2), then stops by K's rule), map_diag `--targets` (`runs/dg142p`). Expected at
  01:40, as it started: in the four film arenas over 2 hours X0U3WF8DKCRMIFOD5KT3 goes for frontier outside the flat
  for at most half K's 2260 s, and at most X0U3WF8DKCRMIFOD5's 763 s; it scores above K's 1.266, and within 0.3 of
  X0U3WF8DKCRMIFOD5's 1.705; in flat 5's 2000103 it makes more meals than X0U3WF8DKCRMIFOD5's 20; T2's time outside
  lies between T3's and K's; it lives the 30 minutes in at least 5 of flat 9's seven arenas. Two of the seven held:
  41 meals, and 6 of the 7 alive. T3 went for frontier outside the flat for 1739 s and scored 1.035; T2 for 1593 s,
  scoring 0.520. Looking at the floor past the wall hides only part of it from the frontier: T is dropped.
- The first margin starved the explorer. In a smoke test (home's arena 2000100, 900 s) X0U3WF8DKCRMIFOD5KG35 found 3
  frontier cells, ate nothing and scored −0.563 (K: 4 meals, 0.219). Its look went on to 2 m while the floor held free
  ended near 1.38 m, so no unlooked cell bordered the free floor, and with `--frontier-free` the way to the frontier
  goes only over the free floor. So a ray that reads none now looks only as far as it frees (35d9d57): 4 meals,
  0.212, 127 frontier cells (K 159), and no cell held free or frontier past the outline (K: 66 + 30 free, 14 + 20
  frontier).
- The margin's pilot (map_diag `--targets`, `runs/dg142p`; the figure). Expected at 02:07, before it ran; five of the
  seven held, one in part.
  - X0U3WF8DKCRMIFOD5KG35's cells held free past the outline in the four film arenas, at most 30 % of K's 896 (85 %):
    yes, 4. Its frontier cells past it, at most 30 % of K's 164 (80 %): yes, 8. Its time going for frontier outside
    the flat, at most half K's 2260 s (85 %) and at most X0U3WF8DKCRMIFOD5's 763 s (70 %): yes, 53 s.
  - Its mean score over 2 hours above K's 1.266 (70 %): yes, 2.632; above X0U3WF8DKCRMIFOD5's 1.705 (45 %): yes;
    above X0U3WF8DKCRM's 2.688 (10 %): no.
  - X0U3WF8DKCRMIFOD5G35's mean score above X0U3WF8DKCRMIFOD5's 1.705 (45 %): no, 1.621. In flat 5's 2000103 it never
    leaves the first room and dies at 6609 s: with the free floor shorter, its look 0.5 m past the walls covers the
    floor beyond the doorways, so no unlooked cell borders the free floor, and no frontier is left.
  - X0U3WF8DKCRMG35's mean score within 0.3 of X0U3WF8DKCRM's 2.688 (50 %): yes, 2.797. It took 26 blows in the four
    (X0U3WF8DKCRM 50) and went for frontier outside the flat for 154 s (716 s).
  - X0U3WF8DKCRMIFOD5KG35 lives the 30 minutes in at least 5 of flat 9's seven arenas (65 %): yes, in all 7 (K 6).

![exp142's margin pilot: map_diag's maps over 2 hours of X0U3WF8DKCRMIFOD5K (left), X0U3WF8DKCRMIFOD5KG35 (middle) and X0U3WF8DKCRMIFOD5G35 (right) in flat 5's arena 2000103 (top) and home's 2000143 (bottom): blue to red the path, black where it touches, orange squares the frontier, lavender the unknown cells looked at, pale blue the floor held free](images/exp142-pilot.png)

**Setup.** exp141's cells (`/tmp/x113/q142.sh`, q141.sh with the letters T and G) with three arms, each with the
margin: X0U3WF8DKCRMIFOD5KG35, X0U3WF8DKCRMIFOD5G35 and X0U3WF8DKCRMG35. 20 cells each (ten flats, k0 and k0.5) of
64 arenas, nominal and robust, over 21600 s and over 7200 s, on pc2, pc1 and the Mac:
`runs/exp142/exp142-X0U3WF8DKCR<arm>-<flat>-k<0|05>-s<21600|7200>.{tsv,txt}`. Each is paired per arena
(`spider.paired --cells`) with its arm without the margin and with X0U3WF8DKCRM: over 6 hours exp140's and exp141's
cells, over 2 hours exp130's, exp139's and exp141's. A check that nothing else changed: X0U3WF8DKCRM's cell home k0
over 2 hours, run again at 35d9d57, must equal exp130's. Films of X0U3WF8DKCRMIFOD5KG35 over 6 hours in the four film
arenas (`runs/chk142`).

**Expected** (nominal, over the 20 cells unless said; "beats" means by more than twice the standard error):

- Over 6 hours X0U3WF8DKCRMIFOD5KG35 beats K (X0U3WF8DKCRMIFOD5K): 90 %; over 2 hours: 85 %.
- Over 6 hours it scores higher than X0U3WF8DKCRMIFOD5: 65 %; beats it: 45 %.
- Over 6 hours it scores higher than X0U3WF8DKCRM: 50 %; beats it: 30 %; loses to it: 25 %. Over 2 hours it loses to
  X0U3WF8DKCRM: 65 %.
- Over 6 hours it loses to X0U3WF8DKCRM in the flats of 4 plates: 85 %; it beats it in flats 3, 4, 5 and 7: 75 %.
- At k0 over 6 hours it dies in at most 40 of the 640 arenas (K's; X0U3WF8DKCRM's 37): 60 %.
- Over 6 hours X0U3WF8DKCRMG35 scores higher than X0U3WF8DKCRM: 55 %; beats it: 25 %; loses to it: 15 %.
- Over 6 hours X0U3WF8DKCRMIFOD5G35 loses to X0U3WF8DKCRMIFOD5: 40 %; at k0 it dies in more of the 640 arenas than
  X0U3WF8DKCRMIFOD5's 51: 60 %.
- The robust world agrees with the nominal on whether X0U3WF8DKCRMIFOD5KG35 beats, ties or loses to X0U3WF8DKCRM
  over 6 hours: 75 %.

The margin corrects the map against the measured camera, so it stays in every arm's map unless X0U3WF8DKCRMG35 loses
to X0U3WF8DKCRM over 6 hours or over 2; then its cost, by flat group, comes first. If X0U3WF8DKCRMIFOD5KG35 beats
X0U3WF8DKCRM over 6 hours and does not lose to it in the robust world, it is the best teacher over 6 hours: I ask the
user whether to make the standard life longer, with the 2-hour result beside it, and it is the next teacher to
distil. If it ties, the explorer's one-time cost in the flats of 4 plates is the next fault to cut. If it loses, the
flat groups show where.

**Actual.** Six of the eight held, one in part. With the margin the explorer with K's look, X0U3WF8DKCRMIFOD5KG35, is
the best teacher over 6 hours: it beats X0U3WF8DKCRM, in the robust world too, and X0U3WF8DKCRMG35. Over 2 hours it
loses to both, and it dies more than either. The margin pays in all three arms, over 6 hours and over 2.

- Over 6 hours X0U3WF8DKCRMIFOD5KG35 beats K (90 %): yes, +2.117 ± 0.114, 19 cells won, 0 lost; over 2 hours (85 %):
  yes, +0.579 ± 0.037, 17 won, 0 lost.
- Over 6 hours it scores higher than X0U3WF8DKCRMIFOD5 (65 %): yes, +1.030 ± 0.120, 11 cells won, 0 lost; beats it
  (45 %): yes.
- Over 6 hours it scores higher than X0U3WF8DKCRM (50 %): yes, +0.985 ± 0.121, 8 cells won, 9 lost; beats it (30 %):
  yes; loses to it (25 %): no. Over 2 hours it loses to X0U3WF8DKCRM (65 %): yes, −0.288 ± 0.042, 2 won, 9 lost.
- Over 6 hours it loses to X0U3WF8DKCRM in the flats of 4 plates (85 %): yes, −0.504 ± 0.166 at k0, −0.966 ± 0.118
  at k0.5; it beats it in flats 3, 4, 5 and 7 (75 %): yes, +3.356 ± 0.447 and +3.773 ± 0.302.
- At k0 over 6 hours it dies in at most 40 of the 640 arenas (60 %): no, 57 (X0U3WF8DKCRM 37, K 40).
- Over 6 hours X0U3WF8DKCRMG35 scores higher than X0U3WF8DKCRM (55 %): yes, +0.335 ± 0.084, 4 cells won, 0 lost;
  beats it (25 %): yes; loses to it (15 %): no. At k0 it dies in 32 arenas.
- Over 6 hours X0U3WF8DKCRMIFOD5G35 loses to X0U3WF8DKCRMIFOD5 (40 %): no, it beats it, +1.006 ± 0.125, 10 cells
  won, 0 lost; at k0 it dies in more arenas than X0U3WF8DKCRMIFOD5's 51 (60 %): yes, 73.
- The robust world agrees on X0U3WF8DKCRMIFOD5KG35 against X0U3WF8DKCRM over 6 hours (75 %): yes, it beats it there
  too, +0.980 ± 0.130.

Beside the plan:

- Over 2 hours the margin pays in the other arms too: X0U3WF8DKCRMG35 beats X0U3WF8DKCRM by 0.171 ± 0.036 (robust
  0.290 ± 0.037), X0U3WF8DKCRMIFOD5G35 beats X0U3WF8DKCRMIFOD5 by 0.499 ± 0.040.
- Both with the margin, X0U3WF8DKCRMIFOD5KG35 beats X0U3WF8DKCRMG35 over 6 hours by 0.650 ± 0.113 (robust 0.364 ±
  0.117; 7 cells won, 10 lost), making 6.9 more meals, awake 902 s more; over 2 hours it loses to it by 0.459 ± 0.038
  (robust 0.493 ± 0.038; 1 cell won, 13 lost).
- The check cell, X0U3WF8DKCRM's home k0 over 2 hours run again at 35d9d57, is byte for byte exp130's.
- The films (`runs/chk142`): over 6 hours X0U3WF8DKCRMIFOD5KG35 lives in three of the four arenas, scoring 19.67 in
  flat 5's 2000103, 8.84 and 6.73 in home's 2000134 and 2000143; in flat 5's 2000120 it dies at 13816 s, with 3.35.

By flat group, X0U3WF8DKCRMIFOD5KG35 over X0U3WF8DKCRM (nominal, the cells' arenas pooled; over 2 hours exp130's):

| Flats | Score | Energy gained | Blows | Touching | Plates | Meals | Awake (s) | Score over 2 hours |
|---|---|---|---|---|---|---|---|---|
| 3, 4, 5, 7 (6 to 10 plates), k0 | +3.356 ± 0.447 | +3.866 | −0.293 | −0.216 | +1.90 | +17.78 | +1761 | +0.167 ± 0.137 |
| 3, 4, 5, 7, k0.5 | +3.773 ± 0.302 | +4.172 | −0.187 | −0.212 | +1.96 | +22.53 | +2110 | +0.160 ± 0.095 |
| the six of 4 plates, k0 | −0.504 ± 0.166 | −0.686 | +0.155 | +0.027 | −0.11 | −1.10 | +117 | −0.472 ± 0.071 |
| the six of 4 plates, k0.5 | −0.966 ± 0.118 | −1.065 | +0.096 | +0.002 | −0.06 | −1.13 | +282 | −0.706 ± 0.055 |

(Blows and touching: their price in the score. Plates: those it charged at. Deaths at k0 of 64 arenas,
X0U3WF8DKCRM / X0U3WF8DKCRMIFOD5KG35: home 3 / 2, flat 1 4 / 7, 2 3 / 0, 3 1 / 7, 4 6 / 12, 5 11 / 12, 6 1 / 4,
7 3 / 4, 8 5 / 6, 9 0 / 3.) Where there is much to find, its exploring pays for itself several times over 6 hours,
but not yet over 2; where there is little, it costs more than it brings. How it dies: exp143's question.

![exp142: per flat at k0 over 6 hours, X0U3WF8DKCRMIFOD5KG35 over X0U3WF8DKCRM and over X0U3WF8DKCRMIFOD5K, X0U3WF8DKCRMG35 over X0U3WF8DKCRM, X0U3WF8DKCRMIFOD5G35 over X0U3WF8DKCRMIFOD5, nominal, paired per arena; below, the deaths at k0 over 6 hours of all six](images/exp142-scores.png)

**Lessons.**

- The margin corrects the map at its source (issue #57), and it pays in every arm, over 6 hours and over 2: a map
  built from a camera whose errors were measured needs margins against those errors.
- Exploring is an investment that pays back over hours. Over 6 hours the explorer gains 3.4 to 3.8 in the flats of 6
  to 10 plates and loses 0.5 to 1.0 in those of 4; over 2 hours the costs have come and the gains not yet. Which
  teacher is best depends on how long the robot lives.
- The explorer dies more (57 against 32 and 37), so its deaths hold back part of what exploring brings.
- Without K's stop, the look past the walls starves with the margin: X0U3WF8DKCRMIFOD5G35 dies in 73 arenas, as in the
  pilot's flat 5 arena 2000103, where no frontier was left at the doorways; its score still gains from the margin.

**Decision.** By the rule: the margin stays in every arm's map. X0U3WF8DKCRMIFOD5KG35 beats X0U3WF8DKCRM over 6 hours
and in the robust world, so it is the best teacher over 6 hours and the next to distil: exp143 tries a cure for its
deaths (`--teach-stay`), and exp144 distils it, with that cure or without by exp143's rule. The standard life is the
user's question, with the 2-hour result beside it: over 2 hours X0U3WF8DKCRMG35 is the best teacher (0.171 over
X0U3WF8DKCRM, 0.459 over the explorer).

## 143. A teacher that stays on its plate rather than set out far on a low battery (2026-12-21, done: it loses; dropped)

**Question.** exp142's explorer X0U3WF8DKCRMIFOD5KG35 beats X0U3WF8DKCRM over 6 hours, but at k0 it dies in 57 of
the 640 arenas (X0U3WF8DKCRM in 37, X0U3WF8DKCRMG35 in 32). map_diag in two of those deaths (flat 4's arena 2000144
and flat 1's 2000107, k0; `runs/dg142d`): it ate at the 3 plates it knew, lay down on the last, now dark, and waited
there; as its memory's wait for another plate ran out (1200 s after that one went dark) it got up for it, with about
0.27 and 0.10 of a battery, 11.6 m and 4.3 m away, and died on the way, 1.6 m short in flat 4. Its own plate would have
relit within the memory's wait (a plate relights at most 1200 s after its charge stops), and lying costs 0.0005 of a
battery a second. The teacher cannot tell how far the plate is: its sense of the distance stops at 4 m. A new flag,
`--teach-stay B` (commit b83d34f; planner2d score, show and film, distil; the letter S30 for B = 0.3): asleep and not
charging, having lain on a plate since it lay down, with its battery below B the teacher does not get up for a plate
held lit 4 m or farther; it waits for its own to relight. Does that cut the deaths and raise the score of
X0U3WF8DKCRMIFOD5KG35, and of X0U3WF8DKCRMG35?

**Seen before this plan.** All of exp142's cells of X0U3WF8DKCRMIFOD5KG35, and X0U3WF8DKCRMG35's over 6 hours (it
beats X0U3WF8DKCRM: +0.335 ± 0.084, robust +0.616 ± 0.093); part of X0U3WF8DKCRMG35's and X0U3WF8DKCRMIFOD5G35's over
2 hours. map_diag of four of X0U3WF8DKCRMIFOD5KG35's deaths in flats 1 and 4 against K's in the same arenas
(`runs/dg142d`): the two above, and two early ones (2000139 and 2000132: 0 and 1 meals) where it never ran out of
frontier (map_diag's new line, "no frontier to go for", commit b8cc8e2) but missed a plate K found. Nothing of S.

**Pilot.** map_diag `--targets` of X0U3WF8DKCRMIFOD5KG35S30 in 2000144 and 2000107 over 2400 s (`runs/dg143p`).
Expected: in 2000144 it lives past 1500 s (X0U3WF8DKCRMIFOD5KG35 died at 1369 s): 80 %; in 2000107 it lives past
1500 s (it died at 1301 s): 40 %.

**Setup.** exp142's cells (`/tmp/x113/q143.sh`, q142.sh with the letter S) with two arms: X0U3WF8DKCRMIFOD5KG35S30
and X0U3WF8DKCRMG35S30. 20 cells each (ten flats, k0 and k0.5) of 64 arenas, nominal and robust, over 21600 s and
over 7200 s, on the Mac, pc1 and pc2: `runs/exp143/exp143-X0U3WF8DKCR<arm>-<flat>-k<0|05>-s<21600|7200>.{tsv,txt}`.
Each is paired per arena (`spider.paired --cells`) with its arm without S (exp142's cells).

**Expected** (nominal, over the 20 cells unless said; "beats" means by more than twice the standard error):

- At k0 over 6 hours X0U3WF8DKCRMIFOD5KG35S30 dies in fewer of the 640 arenas than X0U3WF8DKCRMIFOD5KG35's 57:
  75 %; in at most 45: 45 %.
- Over 6 hours it scores higher than X0U3WF8DKCRMIFOD5KG35: 65 %; beats it: 30 %; loses to it: 10 %.
- Over 2 hours it scores higher than X0U3WF8DKCRMIFOD5KG35: 55 %; loses to it: 10 %.
- At k0 over 6 hours X0U3WF8DKCRMG35S30 dies in fewer of the 640 arenas than X0U3WF8DKCRMG35's 32: 60 %.
- Over 6 hours X0U3WF8DKCRMG35S30 scores higher than X0U3WF8DKCRMG35: 55 %; loses to it: 10 %.
- The robust world agrees with the nominal on whether X0U3WF8DKCRMIFOD5KG35S30 beats, ties or loses to
  X0U3WF8DKCRMIFOD5KG35 over 6 hours: 70 %.

If X0U3WF8DKCRMIFOD5KG35S30 loses to X0U3WF8DKCRMIFOD5KG35 neither over 6 hours nor over 2, and dies in fewer arenas
at k0 over 6 hours, S joins the teacher, and the next experiment distils X0U3WF8DKCRMIFOD5KG35S30 over 6 hours
(exp142's decision: the explorer is the next teacher to distil). Else it distils X0U3WF8DKCRMIFOD5KG35, and the
deaths go back to map_diag.

**Actual (05:10 on 21.12).** Not as expected: S30 keeps the teacher alive in both of the pilot's arenas, but over the
cells it dies more and loses. Against the Expected: the first ✗ ✗ (79 deaths); the second ✗, it loses (the 10 %
case); the third ✗, lower but not a loss; the fourth ✗ (36 deaths); the fifth ✓ (higher, a tie) and not a loss; the
sixth ✓ (the robust world loses too). The pilot ✓ ✓ (`runs/dg143p`): X0U3WF8DKCRMIFOD5KG35S30 lived the 2400 s in
2000144 (score 0.206; X0U3WF8DKCRMIFOD5KG35 −0.168) and in 2000107 (−0.220; −0.605).

| arm − its arm without S | world | over 6 hours | over 2 hours | deaths at k0 over 6 hours | at k0.5 |
|---|---|---|---|---|---|
| X0U3WF8DKCRMIFOD5KG35S30 − X0U3WF8DKCRMIFOD5KG35 | nominal | −0.206 ± 0.068 | −0.026 ± 0.015 | 79 (57) | 45 (21) |
| | robust | −0.186 ± 0.060 | −0.021 ± 0.015 | 103 (84) | 59 (55) |
| X0U3WF8DKCRMG35S30 − X0U3WF8DKCRMG35 | nominal | +0.039 ± 0.038 | +0.023 ± 0.012 | 36 (32) | 22 (20) |
| | robust | +0.054 ± 0.039 | +0.035 ± 0.012 | 64 (62) | 34 (37) |

The deaths are of the 640 arenas, the arm without S in brackets. Against X0U3WF8DKCRM (exp140's cells over 6 hours,
exp130's over 2; nominal): X0U3WF8DKCRMIFOD5KG35S30 +0.779 ± 0.127 and −0.314 ± 0.043, X0U3WF8DKCRMG35S30
+0.373 ± 0.087 and +0.194 ± 0.037.

- Over 6 hours S30 cost X0U3WF8DKCRMIFOD5KG35 2.1 meals (± 0.45) and 611 s of life (± 130) an arena; its 1.6 fewer
  blows gave back 0.16. It loses both in the six flats of 4 plates (k0 −0.234 ± 0.085, k0.5 −0.127 ± 0.089) and in
  the four of 6 to 10 (k0 −0.148 ± 0.236, k0.5 −0.339 ± 0.156).
- Its extra deaths come early. At k0 it died in 37 arenas where X0U3WF8DKCRMIFOD5KG35 lived the 6 hours (the
  reverse: 15); its life there: median 2988 s (quartiles 2332 s and 5385 s), its meals: median 6, where
  X0U3WF8DKCRMIFOD5KG35 ate 60. At k0.5: 32 arenas against 8.
- On X0U3WF8DKCRMG35 S30 changes little: a tie over 6 hours, 4 more deaths at k0.

![exp143: S30 against its arm without it per flat at k0 over 6 hours, and the deaths](images/exp143-cells.png)

Lessons:

- The pilot showed only what S saves, in two arenas where the arm without S died. What S costs is where that arm
  lives: at k0, 37 arenas lost against 15 saved. The cells' Expected leaned on the pilot (75 % for fewer deaths).
- Why S30 dies more was not traced. Likely: below 0.3 it waits on its own plate, run out under it, which relights
  600 to 1200 s after its charge stops, while 0.3 of a battery lasts 600 s lying; X0U3WF8DKCRMIFOD5KG35 gets up for a
  plate its memory holds lit and mostly reaches it.

**Decision.** By the rule S does not join the teacher. exp144 distils X0U3WF8DKCRMIFOD5KG35: its S30 pupils were
stopped in their first round at 05:07, and X0U3WF8DKCRMIFOD5KG35's started at 05:08 (exp144's note). The deaths go
back to map_diag: exp145's pilot, judged again against X0U3WF8DKCRMIFOD5KG35 (its corrected Decision), and exp146's.

## 144. The explorer's pupil over 6 hours (2026-12-21, running)

**Question.** exp142's explorer X0U3WF8DKCRMIFOD5KG35 beats X0U3WF8DKCRM, the teacher of the candidate pupil
PWF8DKCRSMT, over 6 hours (+0.985 ± 0.121) but loses to it over 2 (−0.288 ± 0.042); by exp142's rule it is the next
teacher to distil. In exp143's pilot `--teach-stay 0.3` keeps it alive in both arenas where it died. Does a pupil
distilled from X0U3WF8DKCRMIFOD5KG35S30 over 6 hours learn its teacher, and does it beat PWF8DKCRSMT over 6 hours?

**Seen before this plan.** exp143's pilot (it lives the 2400 s in both arenas; told in exp143's Actual), none of
exp143's cells. No pupil has been scored over 6 hours.

**Setup.** `/tmp/x113/q144.sh pc2 "" MIFOD5KG35S30`: PWF8DKCRSMIFOD5KG35S30 s1–s3, distilled on pc2 as exp130's
pupils (`--init runs/exp93-evolve-from-pupil-s1/champion.npz`, the same flags and seeds) but from
X0U3WF8DKCRMIFOD5KG35S30's teacher flags, its map's among them (`--frontier-free --occlude --occlude-depth 0.5
--occlude-known --camera-margin 0.35`), over `--seconds 21600`. Each is then given exp93-memory's forgetting params
(`spider.graft_memory`, as PWF8DKCRSMT was: PWF8DKCRSMIFOD5KG35S30T), and after that gets its distil_fit `--events`
(32 episodes) and its 20 cells over 21600 s and over 7200 s:
`runs/exp144/exp144-PWF8DKCRSMIFOD5KG35S30T-s<seed>-<flat>-k<0|05>-s<21600|7200>.{tsv,txt}`. The control:
PWF8DKCRSMT s1–s3, over 21600 s in 20 new cells each (s1 on the Mac, s2 on pc1, s3 on pc2;
`runs/exp144/exp144-PWF8DKCRSMT-s<seed>-...-s21600`), over 7200 s in exp132's. A check: PWF8DKCRSMT s1's cell in
flat 1 at k0.5 over 7200 s again, which must equal exp132's. Paired per arena (`spider.paired --cells`) seed by seed
and by the mean of the 3 seeds; the teacher's cells are exp143's. The distils start before exp143's cells end: if
exp143's rule picks X0U3WF8DKCRMIFOD5KG35 instead, its pupils follow under the same setup and the same Expected.

**Expected** (nominal, the mean of the 3 seeds over the 20 cells unless said; "beats" means by more than twice the
standard error):

- Over 6 hours PWF8DKCRSMIFOD5KG35S30T beats PWF8DKCRSMT: 60 %; loses to it: 10 %.
- Over 6 hours it trails its teacher by less than 0.3: 50 %; it ties its teacher: 30 %.
- Over 2 hours it loses to PWF8DKCRSMT: 55 %.
- Over 6 hours its best seed and its worst differ by more than 0.3: 40 %.
- At k0 over 6 hours it dies in more of the 640 arenas (the mean of the seeds) than its teacher: 70 %.
- distil_fit: the pupil eats fewer meals an episode than its teacher: 80 %.
- The check cell equals exp132's: 90 %.

If PWF8DKCRSMIFOD5KG35S30T beats PWF8DKCRSMT over 6 hours and does not lose to it in the robust world, it is the
candidate for a life of 6 hours, PWF8DKCRSMT stays the candidate for 2 hours unless the new pupil does not lose there,
and the user decides which life is the standard (exp142's question). If it ties, where it departs from its teacher
(distil_fit's events, films) is the next fault to cut. If it loses, the same comes first, before any new teacher.

**Note (05:20 on 21.12).** exp143's rule kept X0U3WF8DKCRMIFOD5KG35 (S30 loses over 6 hours), so its pupils replace
the S30 ones, as the Setup says: PWF8DKCRSMIFOD5KG35 s1–s3 (`/tmp/x113/q144.sh pc2 "" MIFOD5KG35`; the distils
started on pc2 at 05:08 to 05:10, after the S30 ones were stopped in their first round at 05:07), grafted as
PWF8DKCRSMIFOD5KG35T; their cells are `runs/exp144/exp144-PWF8DKCRSMIFOD5KG35T-s<seed>-...`, the teacher's exp142's.
The Expected stands, for PWF8DKCRSMIFOD5KG35T.

**Note (07:53 on 21.12).** The check cell (`runs/exp144/exp144-check-PWF8DKCRSMT-s1-1-k05-s7200`, the Mac) equals
exp132's row for row in all 128 arenas, nominal 2.118 ± 0.156 and robust 1.790 ± 0.176: the code since exp132 scores
the same pupil the same.

## 145. A hungry teacher that goes for the dark plate cheapest to eat from (2026-12-21, done: it loses; dropped)

**Question.** In exp143's pilot (`runs/dg143p`) `--teach-stay 0.3` kept X0U3WF8DKCRMIFOD5KG35 alive in flat 1's arena
2000107, but only just: its plate 1 ran out under it at 540 s with 0.46 of a battery, and it lay there till the plate
relit near 1350 s, its battery down to 0.07, while plate 0, 4.3 m off, had relit near 840 s. A hungry teacher that
holds every plate it knows dark is shown the nearest, most often the one just run out under it, which its memory holds
dark the longest (1200 s for a plate run out once: exp93-memory's forgetting, regrow 889 s and growth 0.3). A new flag,
`--dark-relight WALK` (commit 1348a79; planner2d evolve, score, show and film, distil; the letter E50 for WALK = 50): of
the plates its memory holds dark, the senses show the one cheapest to eat from, WALK seconds of lying a metre walked to
it as the crow flies plus the wait its memory has left on arrival, at `fast_reflex.PACE`, 8 s a metre. Both numbers
are from exp142's films (`runs/chk142`; `spider.walk_cost`, commit ad59ac8): in 198 walks to a plate longer than a
metre, a metre cost the battery of 50.2 s lying (quartiles 46.1 and 55.9) and took 8.1 s (7.5 and 9.0). Without the
flag the senses show the nearest, as before (a test). Does E50 raise the score of X0U3WF8DKCRMIFOD5KG35S30 and of
X0U3WF8DKCRMIFOD5KG35 and cut their deaths?

**Seen before this plan.** exp143's pilot (S30 lived the 2400 s in both arenas; its traces, above) and exp142's films;
none of exp143's or exp144's results. Nothing of E.

**Pilot.** map_diag `--targets` of X0U3WF8DKCRMIFOD5KG35S30E50 and X0U3WF8DKCRMIFOD5KG35E50 (S30E50 and E50 here) in
2000107 and flat 4's 2000144 at k0 over 2400 s, as exp143's (`runs/dg145p`). From the memory (in 2000107 plate 0 held
dark since about 100 s, plate 3 since about 150 s): in 2000107 at 540 s plate 0 costs about 940, plate 3 about 1043 and
its own plate 1200, so it walks to plate 0 and waits there; in 2000144 at 420 s its own plate costs 1200, plate 5 1305
and plate 4 1356, so it stays, as S30 did. Expected (written at 04:17, before any of its results):

- S30E50 in 2000107 gets up from plate 1 within 60 s of its charge stopping and lies down on plate 0: 75 %.
- S30E50 in 2000107: its lowest battery from 600 s to 2400 s (map_diag's rows at whole minutes) is above S30's
  0.072: 75 %; its score is above S30's −0.220: 65 %.
- S30E50 in 2000144 is where S30 was at every whole minute up to 1440 s: 65 %.
- E50 lives the 2400 s in 2000107 (X0U3WF8DKCRMIFOD5KG35 died at 1301 s): 70 %; in 2000144 (it died at 1369 s):
  25 %: there it should lie on plate 1 as before and get up at its memory's wait for plate 4, held lit 11.6 m off.

**Setup.** exp143's cells (`/tmp/x113/q145.sh`, q143.sh with exp145's names) with two arms:
X0U3WF8DKCRMIFOD5KG35S30E50 and X0U3WF8DKCRMIFOD5KG35E50. 20 cells each (ten flats, k0 and k0.5) of 64 arenas,
nominal and robust, over 21600 s and over 7200 s, on the Mac, pc1 and pc2:
`runs/exp145/exp145-X0U3WF8DKCR<arm>-<flat>-k<0|05>-s<21600|7200>.{tsv,txt}`. Each is paired per arena
(`spider.paired --cells`) with its arm without E: X0U3WF8DKCRMIFOD5KG35S30 (exp143's cells) and X0U3WF8DKCRMIFOD5KG35
(exp142's). Films of X0U3WF8DKCRMIFOD5KG35S30E50 in exp138's four arenas over 21600 s (`runs/chk145`).

**Expected** (nominal, over the 20 cells unless said; "beats" means by more than twice the standard error):

- Over 6 hours X0U3WF8DKCRMIFOD5KG35S30E50 scores higher than X0U3WF8DKCRMIFOD5KG35S30: 70 %; beats it: 40 %;
  loses to it: 10 %.
- Over 2 hours it scores higher than X0U3WF8DKCRMIFOD5KG35S30: 55 %; loses to it: 10 %.
- At k0 over 6 hours it dies in fewer of the 640 arenas than X0U3WF8DKCRMIFOD5KG35S30: 65 %.
- Over 6 hours X0U3WF8DKCRMIFOD5KG35E50 scores higher than X0U3WF8DKCRMIFOD5KG35: 70 %; beats it: 40 %; loses to
  it: 10 %.
- At k0 over 6 hours X0U3WF8DKCRMIFOD5KG35E50 dies in fewer of the 640 arenas than X0U3WF8DKCRMIFOD5KG35's 57: 65 %.
- Over 6 hours E's gain is larger with S30 than without: 45 %.
- The robust world agrees with the nominal on whether X0U3WF8DKCRMIFOD5KG35S30E50 beats, ties or loses to
  X0U3WF8DKCRMIFOD5KG35S30 over 6 hours: 70 %.

If, with E, the teacher exp143's rule keeps (X0U3WF8DKCRMIFOD5KG35S30 if S joins, else X0U3WF8DKCRMIFOD5KG35)
scores higher than without it over 6 hours and loses to it neither over 6 hours nor over 2, E joins the teacher, and
the next distil is from it. Else E is dropped, and the deaths go back to map_diag.

**Actual (the pilot, 05:05 on 21.12).** Mostly not as expected: E50 lives where it should, but
it loses the score in both arenas. Against the pilot's Expected: the first ✓; the second ✓ for the battery, ✗ for the
score; the third ✗; the fourth ✓ in both arenas (the 25 % one too). E50 did exactly the same with S30 as without: S
never changed a choice.

| arena | arm | score | lived | blows | touching | meals | lay on plates | energy gained |
|---|---|---|---|---|---|---|---|---|
| 2000107 | S30 (exp143's pilot) | −0.220 | 2400 s | 4 | 38.9 s | 6 | 0, 1, 3 | 0.219 |
| 2000107 | E50 = S30E50 | −0.554 | 2400 s | 11 | 80.9 s | 9 | 0, 1, 3 | 0.627 |
| 2000144 | S30 | 0.206 | 2400 s | 3 | 29.0 s | 6 | 1, 4, 5 | 0.535 |
| 2000144 | E50 = S30E50 | 0.028 | 2400 s | 4 | 29.9 s | 8 | 1, 4, 5 | 0.458 |

The energy gained is the score with its blows (0.1 each) and touching (0.001 a second) given back; "lay on" counts a
plate it lay asleep on, within 0.3 m, while its battery rose from one row to the next.

- In 2000107 the charge stopped at 540 s; at 570 s E50 was walking and by 600 s it lay on plate 0 (✓). From 600 s its
  lowest battery at whole minutes was 0.180, above S30's 0.072 (✓). Then it went round plates 0, 3 and 1, waiting on
  each for its relight and eating 0.19 to 0.24 there (a relit plate holds 0.25): 0.41 more energy than S30, but 7 more
  blows (−0.70) (✗).
- In 2000144 it parted from S30 between 360 s and 390 s: both were walking back from exploring, with 0.847 at 360 s,
  4.7 m from plate 1 and 5.6 m from plate 5. S30 went for plate 1 and E50 for plate 5 (✗). The plan's numbers took it
  lying on plate 1 at 420 s; it chose on the way there.
- Without S it lived the 2400 s in both arenas, where X0U3WF8DKCRMIFOD5KG35 died at 1301 s and 1369 s (✓, ✓).

![exp145's pilot: battery of S30 and E50 in arenas 2000107 and 2000144](images/exp145-pilot-battery.png)

Lessons:

- The wait is not a cost to the score: lying drains the battery wherever the robot lies. Only the walk costs it, and
  (as plates refill) what a full plate wastes or a death loses. E counts the wait, so it buys meals of about 0.23 at a
  relight with walks.
- Priced as the score prices it (`spider.walk_cost`, now with blows and touching, commit 8049858), a metre walked in
  exp142's films costs 80.4 s of lying: the battery 50.8, the blows and touching 29.6 (0.138 blows and 0.97 s touching
  a metre). By length: 64.7 a metre from 1 to 3 m, 93.4 from 3 to 6 m, 72.0 from 6 m.
- In both arenas the big loss is elsewhere: plates never found. In 2000107 plate 2, 1.9 m from plate 1, stays lit all
  2400 s; in 2000144 plates 0, 2, 3 and 6 do (0 is 4.4 m from plate 1, 3 is 2.0 m from plate 5), while S30 waits on
  dark plate 1 from 420 s to 1440 s. Knowing 3 plates, the teacher explores only fed, above 0.8
  (`--teach-explore-fed 0.8`; below it `--dark-fed 0.8 3` sends it back to a plate), and a plate holds at most 0.5 of
  a battery: it explores for about 0.2 of a battery after a rare full meal.
- `--dark-afford` (commit 31ad39f; with `--dark-relight WALK`): the nearest plate held dark whose cost its battery
  lasts lying (the battery times the life over `forage2d.LYING_DRAIN`, 2000 s a battery), the cheapest only if it
  lasts none, WALK being the battery's 50. By hand from E50's rows it chooses as E50 in 2000107 (after a meal, 0.42 to
  0.47, it never lasts its own plate's 1200-s wait) and goes back to plate 1 in 2000144 as S30 did (it lasts plate
  1's cost, and plate 1 is the nearest). It is piloted in exp146's pilot.

**Decision (05:05; overturned at 05:20, below).** exp145's cells are not run and E50 is dropped. The next plan
explores deeper: exp146.

**Decision, corrected (05:20 on 21.12).** The first Decision judged E50 against S30, but exp143's rule drops S. By
this plan's rule the teacher is then X0U3WF8DKCRMIFOD5KG35, and against it E50 does better in both pilot arenas: it
lives the 2400 s where X0U3WF8DKCRMIFOD5KG35 died, and scores higher (−0.554 against −0.605 in 2000107, 0.028
against −0.168 in 2000144). So X0U3WF8DKCRMIFOD5KG35E50's cells run (pc2, queued at 05:17), paired with exp142's
cells of X0U3WF8DKCRMIFOD5KG35, and its films replace S30E50's (`runs/chk145`, exp138's four arenas, as
`runs/chk142`). X0U3WF8DKCRMIFOD5KG35S30E50 is not run. Of the Expected, the items on X0U3WF8DKCRMIFOD5KG35E50 are
scored; those on S30E50 are not.

**Actual (E50's cells, 06:40 on 21.12).** Not as expected: X0U3WF8DKCRMIFOD5KG35E50 loses to
X0U3WF8DKCRMIFOD5KG35 over 6 hours and over 2, in both worlds, and dies more. Of the items scored: it scores higher
over 6 hours (70 %) ✗; beats it (40 %) ✗; loses to it (10 %): it does; it dies in fewer of the 640 arenas at k0 over 6
hours than 57 (65 %) ✗, in 80.

| E50 − X0U3WF8DKCRMIFOD5KG35 (paired per arena) | nominal | robust |
|---|---|---|
| 6 hours, the 20 cells | −0.731 ± 0.101 (cells won 0, lost 10) | −0.643 ± 0.100 (won 0, lost 8) |
| 2 hours, the 20 cells | −0.367 ± 0.031 (won 0, lost 15) | −0.290 ± 0.029 (won 0, lost 10) |
| 6 hours, flats 3, 4, 5 and 7 (6 to 10 plates), k0 | −1.034 ± 0.370 | −0.880 ± 0.349 |
| 6 hours, flats 3, 4, 5 and 7, k0.5 | +0.084 ± 0.238 | −0.534 ± 0.280 |
| 6 hours, the six flats of 4 plates, k0 | −0.817 ± 0.115 | −0.480 ± 0.106 |
| 6 hours, the six flats of 4 plates, k0.5 | −0.985 ± 0.128 | −0.720 ± 0.108 |
| deaths at k0 over 6 hours, of 640 | 80 against 57 | 112 against 84 |

Over 6 hours (nominal, a robot) E50 ate 2.85 ± 0.40 more meals, all at plates relit (darks +2.85), from 0.11 ± 0.02
fewer plates; it was awake 188 s longer and asleep 764 s shorter, and lived 576 ± 94 s shorter. Of its −0.731 the
energy gained is −0.659 ± 0.101, the blows −0.047 and the touching −0.025 (`forage2d.energy_of`). The analysis:
`/tmp/x113/an146.sh MIFOD5KG35E50 MIFOD5KG35 M` and `groups146.py MIFOD5KG35E50 MIFOD5KG35 [robust]`; the figure:
`/tmp/x113/fig145.py MIFOD5KG35E50 OUT.png`.

![exp145: per flat, X0U3WF8DKCRMIFOD5KG35E50 over X0U3WF8DKCRMIFOD5KG35 at k0 and k0.5 over 6 hours and over 2
(nominal, paired per arena), and the deaths at k0 over 6 hours](images/exp145-cells.png)

Lessons:

- Going for the plate its memory expects to relight soonest buys meals, not energy: E50 ate more often but gained
  less, walked more and died more often, losing all it would have stored after. As the pilot's Lessons said, the
  wait costs the score nothing (lying drains the battery wherever the robot lies), and E priced it.
- The pilot misled because its two arenas were picked where X0U3WF8DKCRMIFOD5KG35 died: there almost any change does
  better (regression to the mean). A pilot should hold arenas picked at random too, where the base lives.

**Decision (06:40).** E50 is dropped: by the rule it had to score higher over 6 hours and lose neither over 6 hours
nor over 2, and it loses both. `--dark-relight` stays in the code, unused. The teacher stays
X0U3WF8DKCRMIFOD5KG35; its films (`runs/chk145`) finish only for the record.

## 146. A teacher that explores fed on a lower battery (2026-12-21)

**Question.** The big loss in exp145's pilot and in X0U3WF8DKCRMIFOD5KG35's map_diag is plates never found (exp145's
Lessons): in flat 1's arena 2000107 plate 2, 1.9 m from plate 1, stays lit all 2400 s; in flat 4's 2000144 plates 0,
2, 3 and 6 do. Knowing 3 plates, the teacher explores only fed, above 0.8 (`--teach-explore-fed 0.8`; below it
`--dark-fed 0.8 3` sends it back to a plate), and a plate holds at most 0.5 of a battery: it explores for about 0.2 of
a battery after a rare full meal. The letter B(n) sets both to 0.n: B50 explores fed above 0.5, B60 above 0.6. Does
exploring on a lower battery find those plates and raise X0U3WF8DKCRMIFOD5KG35's score? And does `--dark-afford`
(commit 31ad39f, exp145's Lessons; with E50, the letters E50A) keep E50's meals without its long walks?

**Seen before this plan.** exp143's cells (S dropped), exp145's pilot (E50 lives in both arenas, scoring above
X0U3WF8DKCRMIFOD5KG35) and X0U3WF8DKCRMIFOD5KG35's map_diag there (`runs/dg142d`); none of exp144's or exp145's
cells; nothing of B or of afford. From the map_diag: in 2000107 X0U3WF8DKCRMIFOD5KG35 knows plates 0 and 3 by 180 s
and plate 1 only at 480 s, so till then it explores at any battery (`--teach-explore 0` till 3 plates), down to
0.037; plate 1 runs out under it at 540 s with 0.462, below 0.5, and it lies there till 1260 s, gets up for plate 0
with 0.10 and dies at 1301 s: B should change nothing there. In 2000144 it knows plates 4, 5 and 1 by 300 s (1.0 on
plate 1), explores fed to (−9.66, −0.53) by 360 s with 0.847, turns back below 0.8 and lies on dark plate 1 from
420 s; at about 1280 s, with 0.26, it gets up for plate 4, 11.6 m off, and dies 1.6 m short. B50 would explore on
there for about 0.35 of a battery more. E50A, by hand: in 2000107 it chooses as E50 after each meal (0.42 to 0.47
never lasts its own plate's 1200-s wait); in 2000144 below 0.8 it goes for plate 1, the nearest it lasts, and, as
X0U3WF8DKCRMIFOD5KG35, gets up for plate 4 once its memory holds it lit: afford acts only on plates held dark.

**Pilot.** map_diag `--targets` of X0U3WF8DKCRMIFOD5KG35B50, X0U3WF8DKCRMIFOD5KG35B60 and X0U3WF8DKCRMIFOD5KG35E50A
(B50, B60 and E50A here) in 2000107 and 2000144 at k0 over 2400 s (`runs/dg146p`, pc1). Expected (written at 05:15,
before any of its results):

- In 2000107 B50 and B60 are where X0U3WF8DKCRMIFOD5KG35 was at every whole minute up to its death: 80 %; they die
  there before 1400 s: 75 %.
- In 2000144 they lie on more plates than its 3 (asleep within 0.3 m, the battery rising): B50 65 %, B60 55 %.
- In 2000144 they live the 2400 s: B50 50 %, B60 45 %; they score above its −0.168: B50 65 %, B60 60 %.
- E50A in 2000107 is where E50 was at every whole minute up to 1440 s: 75 %. In 2000144 it is where
  X0U3WF8DKCRMIFOD5KG35 was at every whole minute up to 1260 s, and dies before 1500 s: 60 %.

A B arm goes to the cells if in 2000144 it lies on more plates than X0U3WF8DKCRMIFOD5KG35 and scores higher, and in
2000107 it scores no lower than its −0.605; if both do, the one scoring higher in 2000144. E50A goes to the cells,
beside exp145's E50, only if it scores above E50 in both arenas.

**Setup.** exp145's cells (`/tmp/x113/q146.sh`, q145.sh with the letters B and A) of the arms the pilot passes: 20
cells each (ten flats, k0 and k0.5) of 64 arenas, nominal and robust, over 21600 s and over 7200 s:
`runs/exp146/exp146-X0U3WF8DKCR<arm>-<flat>-k<0|05>-s<21600|7200>.{tsv,txt}`. Each is paired per arena
(`spider.paired --cells`) with exp142's cells of X0U3WF8DKCRMIFOD5KG35; E50A also with exp145's of
X0U3WF8DKCRMIFOD5KG35E50.

**Expected** (nominal, over the 20 cells unless said; "beats" means by more than twice the standard error), written
at 05:22, before any of the pilot's results:

- Over 6 hours the B arm scores higher than X0U3WF8DKCRMIFOD5KG35: 55 %; beats it: 25 %; loses to it: 20 %.
- Over 2 hours it loses to X0U3WF8DKCRMIFOD5KG35: 45 %.
- Over 6 hours in the four flats of 6 to 10 plates (k0 and k0.5) it scores higher than X0U3WF8DKCRMIFOD5KG35: 65 %.
- At k0 over 6 hours it dies in fewer of the 640 arenas than X0U3WF8DKCRMIFOD5KG35's 57: 35 %.
- The robust world agrees with the nominal on whether it beats, ties or loses over 6 hours: 70 %.
- Over 6 hours E50A scores higher than X0U3WF8DKCRMIFOD5KG35E50: 55 %; it takes fewer blows: 75 %.

If the B arm scores higher than X0U3WF8DKCRMIFOD5KG35 over 6 hours and loses to it neither over 6 hours nor over 2, B
joins the teacher (with E, if exp145's rule adds it, after a pilot of the two together); else B is dropped. E50A
replaces E50 if it scores higher than E50 over 6 hours and loses to it neither over 6 hours nor over 2.

**Actual (the pilot, 05:45 on 21.12).** As expected, and better for B50: of the pilot's Expected the first ✓ (both
parts, both arms), the second ✓ for B50 and ✗ for B60 (it lies on the same 3 plates), the third ✓ (all four), the
fourth ✓ (both arenas). By the rule B50 goes to the cells; B60 and E50A do not.

| arena | arm | score | lived | blows | touching | meals | lay on plates (first by) | energy gained |
|---|---|---|---|---|---|---|---|---|
| 2000107 | X0U3WF8DKCRMIFOD5KG35 = B50 = B60 | −0.605 | 1301 s | 4 | 38.9 s | 3 | 3 (150 s), 1 (510 s) | −0.166 |
| 2000107 | E50 = E50A | −0.554 | 2400 s | 11 | 80.9 s | 9 | 3, 1, 0 (840 s) | 0.627 |
| 2000144 | X0U3WF8DKCRMIFOD5KG35 = E50A | −0.168 | 1369 s | 1 | 14.0 s | 3 | 4 (30 s), 5 (150 s), 1 (270 s) | −0.054 |
| 2000144 | E50 | 0.028 | 2400 s | 4 | 29.9 s | 8 | 4, 5, 1 | 0.458 |
| 2000144 | B50 | 0.987 | 2400 s | 17 | 185.5 s | 14 | 4, 5, 1, 2 (510 s), 3 (660 s), 6 (750 s), 0 (2280 s) | 2.872 |
| 2000144 | B60 | 0.275 | 2400 s | 3 | 23.9 s | 7 | 4, 5, 1 | 0.599 |

The energy gained and "lay on" are as in exp145's pilot; "first by" is the row (every 30 s) by which its battery had
first risen there.

- In 2000107 B50 and B60 are X0U3WF8DKCRMIFOD5KG35 at every row to its death at 1301 s: plate 1 runs out under it at
  540 s with 0.462, below both thresholds, and it never explores fed. E50A is E50 at every row to the end.
- In 2000144 B50 and B60 part from X0U3WF8DKCRMIFOD5KG35 between 360 s and 390 s, from (−9.66, −0.53) with 0.847:
  it turns back below 0.8 for plate 1; they explore on. B50 goes down to 0.51 and lies on plate 2 from 480 s, then
  finds plates 3 and 6 by 750 s with a full battery, and plate 0 at 2280 s. B60 turns back below 0.6 having found
  none and lies on dark plate 5 from 480 s with 0.511; plate 5 relights by 1050 s, when it has 0.24, and it lives the
  2400 s, where X0U3WF8DKCRMIFOD5KG35, on dark plate 1, got up for plate 4 and died (the Question).
- B50's price is touching: 17 blows and 185.5 s (1.89 of the score), where in 2000144 the other arms take 1 to 4
  blows. Its energy gained, 2.87, is nearly five times B60's.
- E50A in 2000144 is X0U3WF8DKCRMIFOD5KG35 at every row to its death at 1369 s, as the plan's hand reading said:
  plate 1 is the nearest plate it lasts, so it stays there. E50, which went for plate 5 at 360 to 390 s and lived,
  had its gain from the walk afford forbids.

![exp146's pilot: battery of X0U3WF8DKCRMIFOD5KG35, E50, B50, B60 and E50A in arenas 2000107 and 2000144](images/exp146-pilot.png)

Lessons:

- One arena splits B50 and B60 completely: at 0.5 the teacher finds all 4 plates it never found, at 0.6 none; and
  B60 lives by luck, on a dark plate that relit in time. A pilot arena says little; exp143's pilot also gained in both
  arenas, and its cells lost.
- The cost of exploring on less battery is blows: in 2000144 B50 took over 4 times the blows of any other arm. Over 6
  hours they may outweigh what the plates found give.
- afford keeps the teacher on the nearest plate it lasts; E50's gain in 2000144 came from leaving it.

**Decision (05:45).** B50's cells run: 40 on pc2 (`-g probe`, after exp145's; queued 05:34 to 05:35) and its films
in exp138's four arenas (`runs/chk146`). B60 and E50A are dropped. The cells' Expected above (05:22) is B50's.

**Added at 07:05 on 21.12, before any of B50's cells was read: what B50 finds.** `spider.deaths` (with plates.tsv,
3f36457) of X0U3WF8DKCRMIFOD5KG35B50 at k0 over 6 hours in flats 4 and 5 on the Mac
(`runs/exp146/deaths-X0U3WF8DKCRMIFOD5KG35B50-<flat>-k0`; `--threads 7`, so that only two run at once, about 9 GB
each), against exp147's X0U3WF8DKCRMIFOD5KG35. Expected (nominal):

- Arena by arena, the fitness and life equal B50's cells' tables: 90 %.
- By 6 hours its memory knows at least 0.5 plates more than X0U3WF8DKCRMIFOD5KG35's on average, in both flats: 65 %.
- By 1 hour it already knows at least 0.3 plates more, in both flats: 50 %.
- It dies in more arenas than X0U3WF8DKCRMIFOD5KG35 in the two flats together: 55 %.

**Actual (the cells, 08:15 on 21.12).** Better than expected, at the price of deaths: of the cells' Expected the
first ✓ (higher, and beats; it does not lose), the second ✗ (it beats X0U3WF8DKCRMIFOD5KG35 over 2 hours too), the
third ✓, the fourth ✗ (109 deaths), the fifth ✓ (the robust world beats too); E50A, dropped at the pilot, had no
cells. Of the addition's the first ✓ (both flats, both worlds), the second ✗ (flat 4: 0.42 more), the third ✓, the
fourth ✓. By the rule B50 joins the teacher: X0U3WF8DKCRMIFOD5KG35B50.

| X0U3WF8DKCRMIFOD5KG35B50 − X0U3WF8DKCRMIFOD5KG35, per arena | over 6 hours | over 2 hours |
|---|---|---|
| nominal, the 20 cells | +0.997 ± 0.126 (cells won 7, lost 0) | +0.494 ± 0.041 (won 10, lost 0) |
| robust, the 20 cells | +0.675 ± 0.126 (won 4, lost 0) | +0.397 ± 0.042 (won 7, lost 0) |
| nominal, flats 3, 4, 5 and 7 (6 to 10 plates), k0 | +3.544 ± 0.436 | +1.425 ± 0.141 |
| nominal, flats 3, 4, 5 and 7, k0.5 | +1.566 ± 0.377 | +0.532 ± 0.117 |
| nominal, the six flats of 4 plates, k0 | −0.157 ± 0.143 | +0.150 ± 0.052 |
| nominal, the six flats of 4 plates, k0.5 | +0.075 ± 0.137 | +0.192 ± 0.047 |
| deaths at k0 of 640 arenas, nominal and robust | 109 and 168 (57 and 84) | |

| flats 4 and 5, k0, nominal | deaths | asleep | out of reach | astray | in the first hour | plates known by 1 h | by 6 h |
|---|---|---|---|---|---|---|---|
| X0U3WF8DKCRMIFOD5KG35 (exp147) | 24 | 2 | 3 | 19 | 20 | 4.48 of 7, 4.92 of 10 | 5.70, 7.45 |
| X0U3WF8DKCRMIFOD5KG35B50 | 30 | 4 | 8 | 18 | 27 | 6.03, 8.02 | 6.12, 8.36 |

Neither died stuck there. Analysis: `an146.sh MIFOD5KG35B50 MIFOD5KG35 M`, `groups146.py`, `fig145.py` and
`an147.py` (B50's two deaths runs added to its runs).

- B50 gains where there is much to find: 3.5 batteries more at k0 over 6 hours in the four big flats, 7.1 in flat 5.
  In the six flats of 4 plates it ties over 6 hours and gains a little over 2.
- It finds the plates in its first hour, and then hardly any more: in flat 5 its memory knows 8.02 of 10 plates by
  1 hour (X0U3WF8DKCRMIFOD5KG35 4.92) and 8.36 by 6 hours; X0U3WF8DKCRMIFOD5KG35 keeps finding into hour 5 and ends
  at 7.45. Of the plates more than 10 m from the start by the way, B50 knows 76 % and 77 % by 1 hour in flats 5 and 4
  (39 % and 51 %).
- Its price is deaths: 109 of 640 arenas at k0 over 6 hours, nearly twice X0U3WF8DKCRMIFOD5KG35's 57, and more in
  nine flats of ten (flat 3: 7 each). Most of the extra are in flats of 4 plates: home 2 to 14, flat 8 6 to 18, flat
  1 7 to 14. Over 6 hours it lives 1841 ± 182 s less per arena, so it takes fewer blows (−3.6 ± 0.7); over 2 hours
  it takes more (+1.3 ± 0.3).
- In flats 4 and 5 its deaths are of X0U3WF8DKCRMIFOD5KG35's kinds and as early (27 of 30 in the first hour, median
  life about 1340 s for both arms). Out of reach rises from 3 to 8: it sets out on less battery and ends further
  from a lit plate.

![exp146's cells: B50 over X0U3WF8DKCRMIFOD5KG35 per flat, and the deaths at k0](images/exp146-cells.png)

![exp146: the plates the memory knows over 6 hours, X0U3WF8DKCRMIFOD5KG35 and B50, flats 4 and 5](images/exp146-found.png)

Lessons:

- Exploring fed on half a battery is the proactive explorer this block is after: it finds in 40 minutes what the
  teacher found in 5 hours, and the big flats pay for it many times over.
- The score weighs a death only by the energy it no longer stores. B50 dies twice as often and still wins; a robot
  in a real flat that dies waits for a hand to carry it.
- Both arms die mostly in the first hour, before they know a plate they can reach; that is the fault to cut next
  (exp147).

**Decision (08:15).** B50 joins: the teacher is X0U3WF8DKCRMIFOD5KG35B50. exp148's arms, built on
X0U3WF8DKCRMIFOD5KG35, are judged against it as planned; whatever joins there is piloted on top of B50 before its
cells. The deaths of the first hour go to exp147's Actual.

**Added at 08:55 on 21.12: the films.** B50 over 6 hours in exp138's four arenas (`runs/chk146`, pc2;
`/tmp/x113/films146.py`) beside X0U3WF8DKCRMIFOD5KG35's films (exp142's, `runs/chk142`). It lives in all four: 17.22
(X0U3WF8DKCRMIFOD5KG35 19.67) in flat 5's 2000103, 22.27 (3.35, dead at 13816 s) in flat 5's 2000120, 9.46 (8.84) and
6.72 (6.73) in home's 2000134 and 2000143. It walks for the frontier in its first hour and hardly after (awake, in
hour 1: 1290, 911, 248 and 317 s; in hour 2: 184, 172, 41 and 0 s; none later), where X0U3WF8DKCRMIFOD5KG35 spreads
its walks over the first four hours in flat 5 (675, 188 and 376 s; 314, 252, 292 and 126 s). Both lie asleep 72 to
94 % of the 6 hours. So the films show what the cells did: B50 finds early, then lives on what it found.

![exp146's films: the battery over 6 hours of B50 and X0U3WF8DKCRMIFOD5KG35 in exp138's four arenas; the ticks below, awake and going for the frontier](images/exp146-films.png)

## 147. Why the explorer dies (2026-12-21)

**Question.** exp143's rule sends X0U3WF8DKCRMIFOD5KG35's deaths back to map_diag, which so far has traced four (in
flats 1 and 4; exp143's Question): two late ones, where it lay on its last plate, now dark, and got up for a far plate
with too little battery, and two early ones, where it explored and missed a plate. exp143's extra deaths with S30 were
not traced. Which kind are its 57 deaths at k0 over 6 hours, and S30's extra ones? `spider.deaths` (exp105) runs a
cell's arenas as score does and sorts each death by what happened from its last wake: asleep (it died asleep), out of
reach (no plate lit when it last woke was within its reach by the true way), stuck (it touched at least a quarter of
its last 300 s) or astray (the rest: a lit plate within reach, yet it did not get there).

**Seen before this plan.** exp142's and exp143's cells (the deaths per flat, exp143's Actual) and the four map_diag
traces; nothing of `spider.deaths` on X0U3WF8DKCRMIFOD5KG35.

**Setup.** `/tmp/x113/q147.sh`: `spider.deaths runs/exp147/X0U3WF8DKCR<arm>-<flat>-k0` with exp142's cells' arguments
(q145.sh's) at k0 over 21600 s, X0U3WF8DKCRMIFOD5KG35 in flats 1, 3, 4 and 5 (38 of its 57 deaths) and
X0U3WF8DKCRMIFOD5KG35S30 in flats 3 and 5 (24 deaths, 11 where X0U3WF8DKCRMIFOD5KG35 lives), on pc1 after exp144's
control cells: a deaths.tsv each and a picture of each death's way from its last wake. A smoke test first: flat 5 over
700 s on the Mac (`runs/exp147/smoke-5-k0`), whose deaths must come when the cell's do.

**Expected** (nominal unless said):

- Arena by arena, the fitness and life of every run equal its cell's table (exp142's, exp143's), both worlds: 85 %.
- Out of reach is the commonest of X0U3WF8DKCRMIFOD5KG35's classes over the four cells: 50 %.
- At least a quarter of its deaths there are asleep: 45 %.
- In flats 3 and 5 X0U3WF8DKCRMIFOD5KG35S30 dies asleep in more arenas than X0U3WF8DKCRMIFOD5KG35: 85 %; at least 6
  of its 11 deaths where X0U3WF8DKCRMIFOD5KG35 lives are asleep: 70 %.

**Added at 07:05 on 21.12, before any of the runs started: what the explorer finds.** `spider.deaths` now also writes
plates.tsv (commit 9fc01c5): for each plate, arena and world, the plate's true way from the start and when the robot's
memory first knew it. pc1 runs exp147 at 3f36457, which also frees each world's track before the next: kept, flat 5's
nominal track (4.5 GB over 6 hours) stayed in memory through the robust run. Analysis: `an147.py found` and
`an147.py found-fig`. Expected (nominal, X0U3WF8DKCRMIFOD5KG35):

- In flats 3, 4 and 5 its memory knows less than 60 % of the plates by 6 hours, on average: 70 %.
- In flat 5 it knows less than 40 % of the plates more than 10 m from the start by the way by 6 hours: 60 %.
- Of the plates it knows by 6 hours, it knew at least 70 % by 1 hour: 65 %.
- In flats 3 and 5 X0U3WF8DKCRMIFOD5KG35S30 knows within 0.3 plates as many by 6 hours: 70 %.

**Restarted (07:20).** The runs broke at their first death report: 9fc01c5's list of plate rows shared its name with
a death's plates in sight, which the smoke run, without a death, never reached. Fixed in c6c59e4 with a test that runs
`spider.deaths` over two arenas that both die; pc1's runs restarted at 07:20 (`pueue restart -i 974 975 976 977 978`),
and B50's on the Mac (exp146) had not started. Of the broken runs only the error and the one death line before it
(flat 4's 2000103, out of reach) were read.

The commonest class of X0U3WF8DKCRMIFOD5KG35's deaths is the next fault of the teacher to cut, after exp145's and
exp146's results.

**Actual (08:35 on 21.12).** Half as expected, and the guess at the commonest death was wrong: of the deaths' Expected
the first and the fourth ✓ (both parts), the second and the third ✗; of the finds' the third and the fourth ✓, the
first and the second ✗. The runs had ended on pc1 by 08:26 (fetched at 08:27; `/tmp/x113/an147.py`).

- All 8 runs (X0U3WF8DKCRMIFOD5KG35 in flats 1, 3, 4 and 5, S30 in 3 and 5, B50 in 4 and 5 for exp146) equal their
  cells' tables arena by arena, fitness and life, in both worlds: ✓.
- Of X0U3WF8DKCRMIFOD5KG35's 38 deaths over the four cells 30 are astray, 5 asleep, 3 out of reach, none stuck: out of
  reach is not the commonest (✗), and asleep is 13 %, not a quarter (✗). Robust: 39 (32, 4, 1, and 2 stuck).
- In flats 3 and 5 S30 dies asleep in 18 arenas, X0U3WF8DKCRMIFOD5KG35 in 2 (✓); 10 of S30's 11 deaths where
  X0U3WF8DKCRMIFOD5KG35 lives are asleep (✓).
- By 6 hours its memory knows 80 % of the plates in flats 3, 4 and 5 (85, 81 and 75 %; flat 1 93 %), not less than
  60 % (✗); in flat 5, 67 % of the 4.5 plates more than 10 m from the start by the way (39 % by 1 hour), not less
  than 40 % (✗). Of the plates it knows by 6 hours it knew 79 % by 1 hour (✓; flat 5 66 %). S30 knows 5.16 and 7.38
  plates by 6 hours in flats 3 and 5, X0U3WF8DKCRMIFOD5KG35 5.09 and 7.45 (✓).

What astray holds (nominal). The class counts a lit plate as within reach at full speed straight ahead, 75 m a
battery; its films walk 40 m a battery (50 s of lying a metre, exp145).

- 25 of the 30 woke with less than 0.4 (median 0.22) and died within 150 s of waking (66 s on average), 15 of them in
  the first hour. 11 of the 30 died within 1 m of the lit plate they made for, and 5 made for one while another lit
  plate was nearer by the way. 4, in flat 5 between 378 and 492 s, explored with 0.56 to 1.00 and touched walls for
  23 to 52 s.
- They wake in bunches: 7 between 1245 and 1283 s, the two map_diag traced in exp143 among them (2000107 and 2000144,
  which got up for a plate the memory held lit again), and 5 between 2493 and 2687 s.
- At L05's price (50 s of lying a metre, plus 0.05) the battery at the last wake did not pay the walk to the nearest
  lit plate by the true way in 8 of them, and paid it with less than 0.1 to spare in 12 more.
- `spider.deaths` did not keep what the robot lay on when it last woke, so L's case can only be bounded here. Since
  cd3c639 it writes woke_plate and woke_lit (the plate nearest where it last woke, and whether that plate was lit then)
  and goal_from_wake (the straight walk from there to what it made for, the walk L prices).

![exp147: the deaths of X0U3WF8DKCRMIFOD5KG35, S30 and B50 at k0 over 6 hours by class](images/exp147-deaths.png)

![exp147: the plates the memory knows over 6 hours, X0U3WF8DKCRMIFOD5KG35 and S30](images/exp147-found.png)

![exp147: flat 5's arena 2000120, the last walk from plate 3, dark, to plate 5](images/exp147-last-walk.png)

Flat 5's arena 2000120 above: the robot ate last at 12929 s, lay on plate 3 (grey: dark at its death), woke at 13718 s
with 0.32 and walked 13.8 m for plate 5, through the black stretches touching; it died 2 cm from the plate, 98 s
after waking. The red cells are its map.

Lessons:

- The explorer's commonest death is its last walk: lying on its plate gone dark with a fifth of a battery, it gets up
  for a lit plate and dies about a minute later, on the way or at the plate. The classes hid it, as they price the
  walk at nearly twice the pace it walks.
- The bunches at about 1270 and 2600 s fit the memory's dark hold (1200 s, the slowest relight) ending for plates
  eaten in the first minutes: the robot waits the whole hold on a dark plate, then walks on what is left. Beyond the
  two traced deaths that is a guess.
- It finds more than guessed, 80 % of the plates, but slowly in the big flats: 4.9 of flat 5's 10 by 1 hour, where B50
  (exp146) knows 8.0.
- S30's extra deaths are asleep (10 of 11): it lies down where it must not (S30 was dropped in exp143).

**Decision (08:35).** The last walk is the fault to cut, and L (exp148, L05's cells running) prices it. If L05 joins,
`spider.deaths` of the new teacher in flats 4 and 5, with the new columns, checks that these deaths go and shows what
replaces them. Next after L: the dark hold's length, 1200 s against relights from 600 s, for a robot that waits on a
dark plate.

## 148. Senses that weigh the walk (2026-12-21, done: L05 passes; on B50 it is exp149's B50L05)

**Question.** Two of the teacher's ways to die cost the walk nothing. Lying on its plate, now dark, it gets up for a
plate held lit however far it is and whatever its battery: in 2000107 X0U3WF8DKCRMIFOD5KG35 set out with 0.10 for plate
0, 4.25 m off, and in 2000144 with 0.27 for plate 4, 11.58 m off, and died on the way (exp143's Question). And B50
(exp146), which explores fed down to 0.5, dies at k0 in 14 of the 64 home arenas over 6 hours, 11 of them between 1230
and 1420 s, where X0U3WF8DKCRMIFOD5KG35 dies in 2 (in 2000100 B50 ate 4 times and died at 1315 s). The guess: it
comes back to a dark plate with less than the wait for the relight takes, 600 to 1200 s after the plate ran out, where
a battery is 2000 s of lying. A metre walked costs the battery about 50 s of lying (50.2 in exp142's films, exp145),
and the memory holds a plate that ran out dark for 1200 s, the slowest relight. Two senses weigh the walk (cfcfe12),
so that a pupil learns them with no new input:

- L (`--lit-afford M`): lying on a plate it knows, the senses do not show a plate held lit whose walk (50 s of lying a
  metre as the crow flies) the battery does not last with M to spare. Hungry, they show its own dark plate: it waits.
- N (`--dark-reserve M`): the battery below which the senses show the plates held dark (once it knows 3) is not
  `--dark-fed`'s 0.8 but what the walk to the nearest of them and the wait there for the relight the memory expects
  take, plus M; the teacher explores fed above that line (rather than above `--teach-explore-fed`'s 0.8). On a plate
  that has just run out the line is 0.6 + M; walking away it rises, so it turns back in time. A plate held lit is
  shown at any battery, as before.

The letters: X0U3WF8DKCRMIFOD5KG35L05 (L05 here), X0U3WF8DKCRMIFOD5KG35N05 (N05) and X0U3WF8DKCRMIFOD5KG35N05L05
(N05L05). Do they keep the teacher alive where it died, and B50's finds without its deaths?

**Seen before this plan.** exp146's pilot and B50's cells' tables (its deaths, exp146's added Expected), part of
B50's `spider.deaths` lines on the Mac (flats 4 and 5), exp142's tables and its map_diag (`runs/dg142d`); none of
exp147's deaths runs; nothing of L or N. By hand, from those traces: L hides the far plate in both arenas at any M
(200 s of lying against 212, 540 against 579), and the robot waits on its own plate. In 2000107 plate 1 ran out under
it at 540 s and was still dark at 1260 s, so it relights between 1260 and 1740 s: L lives only if that is before the
battery runs out at about 1460 s. In 2000144 plate 1 stopped charging by 300 s, so it relights by 1500 s, before the
battery runs out at about 1820 s. N changes nothing in 2000107 (from 540 s the battery is below its line). In 2000144
it leaves plate 1 full and explores on below 0.8, but back on plate 1 it lies with less than X0U3WF8DKCRMIFOD5KG35
did, and gets up for plate 4 as its memory holds it lit, unless L hides it.

**Pilot.** map_diag `--targets` over 2400 s at k0 (`/tmp/x113/q148.sh pilot`, `runs/dg148p`, pc2) of L05, N05 and
N05L05 in 2000100 (home), 2000107 (flat 1) and 2000144 (flat 4); X0U3WF8DKCRMIFOD5KG35 and B50 in 2000100, and
X0U3WF8DKCRMIFOD5KG35 again in 2000144 (cfcfe12 must not change it). Expected (written at 07:53, before any of its
results):

- X0U3WF8DKCRMIFOD5KG35 in 2000144 is exp142's map_diag (`runs/dg142d`) at every row: 95 %. In 2000100 it lives the
  2400 s and B50 dies at 1315 s, as in their cells' tables: 90 %. B50 dies there lying on a dark plate it came back
  to with less than the relight took: 60 %.
- L05 stays on plate 1 where X0U3WF8DKCRMIFOD5KG35 got up, in 2000107 and in 2000144: 90 %. It lives the 2400 s: in
  2000107 40 %, in 2000144 85 %; it scores above X0U3WF8DKCRMIFOD5KG35 in 2000144: 80 %. In 2000100 it is
  X0U3WF8DKCRMIFOD5KG35 at every whole minute: 80 %.
- N05 in 2000107 is X0U3WF8DKCRMIFOD5KG35 at every whole minute up to 1260 s: 85 %. In 2000100 it lives the 2400 s:
  75 %. In 2000144 it lies on more plates than X0U3WF8DKCRMIFOD5KG35's 3: 35 %; it lives the 2400 s: 30 %.
- N05L05 lives the 2400 s in 2000144: 70 %; in all three arenas: 25 %.

Each arm goes to the cells if it scores no lower than X0U3WF8DKCRMIFOD5KG35 in any of the three arenas and above it
in at least one: L05 75 %, N05 25 %, N05L05 45 %.

**Setup.** exp146's cells with the arms the pilot passes (`/tmp/x113/q148.sh cells`): 20 cells each (ten flats, k0
and k0.5) of 64 arenas, nominal and robust, over 21600 s and over 7200 s, `runs/exp148/exp148-X0U3WF8DKCR<arm>-
<flat>-k<0|05>-s<21600|7200>.{tsv,txt}`, paired per arena (`spider.paired --cells`) with exp142's cells of
X0U3WF8DKCRMIFOD5KG35.

**Expected** (nominal, over the 20 cells unless said; "beats" means by more than twice the standard error), written
at 07:53, before any of the pilot's results:

- Over 6 hours L05 scores higher than X0U3WF8DKCRMIFOD5KG35: 70 %; beats it: 20 %; loses to it: 5 %. It dies at k0
  in fewer of the 640 arenas than its 57: 75 %.
- Over 6 hours N05 scores higher than X0U3WF8DKCRMIFOD5KG35: 35 %; beats it: 10 %; loses to it: 30 %. Over 2 hours it
  loses to it: 30 %.
- Over 6 hours N05L05 scores higher than both L05 and N05: 45 %.
- The robust world agrees with the nominal on whether each arm beats, ties or loses over 6 hours: 75 %.

An arm joins the teacher if it scores higher than X0U3WF8DKCRMIFOD5KG35 over 6 hours and loses to it neither over 6
hours nor over 2 (of the passing arms, the one scoring highest over 6 hours); else it is dropped.

**Actual (the pilot, 08:05 on 21.12).** Mostly as expected; B50's death was not. The pilot had ended at 07:50 on pc2's
clock, but none of it was read before the Expected was written (07:53). Of the Expected:

- X0U3WF8DKCRMIFOD5KG35 in 2000144 is exp142's map_diag at all 47 rows ✓ (only the map's summary lines differ: 488
  cells held occupied against 491, and the teacher's state prints 2 more slots since b83d34f); in 2000100 it lives
  and B50 dies at 1315 s ✓. B50 dies lying on a dark plate it came back to ✗: it came back to dark plate 2 and lay
  there 750 s, but it died walking (below).
- L05 stays on plate 1 in both arenas ✓; it lives in 2000107 ✓ and in 2000144 ✓; it scores above
  X0U3WF8DKCRMIFOD5KG35 in 2000144 ✓; at home it is X0U3WF8DKCRMIFOD5KG35 at every row ✓.
- N05 is X0U3WF8DKCRMIFOD5KG35 in 2000107 to 1260 s ✓ (to its death at 1301 s); it lives at home ✓; in 2000144 it
  lies on more plates ✗ (the same 3) and lives ✗ (it dies at 1335 s).
- N05L05 lives in 2000144 ✓ and in all three arenas ✓.
- By the rule L05 goes to the cells ✓; N05 and N05L05 do not (both lose at home), as the 25 % and 45 % leaned.

| arena | arm | score | lived | blows | touching | lying off a plate | meals | lay on plates (first by) | battery at the end |
|---|---|---|---|---|---|---|---|---|---|
| 2000100 | X0U3WF8DKCRMIFOD5KG35 = L05 | 0.431 | 2400 s | 7 | 29.3 s | 0 s | 8 | 0 (60 s), 1 (150 s), 2 (180 s), 3 (1920 s) | 0.468 |
| 2000100 | B50 | −0.516 | 1315 s | 7 | 47.9 s | 0 s | 4 | 0 (60 s), 1 (150 s), 2 (180 s), 3 (330 s) | 0 |
| 2000100 | N05 | −0.392 | 2400 s | 11 | 826.4 s | 720 s | 8 | 0, 1, 2, 3 (330 s) | 0.353 |
| 2000100 | N05L05 | −0.005 | 2400 s | 12 | 577.6 s | 480 s | 8 | 0, 1, 2, 3 (330 s) | 0.470 |
| 2000107 | X0U3WF8DKCRMIFOD5KG35 = B50 = N05 | −0.605 | 1301 s | 4 | 38.9 s | 0 s | 3 | 3 (150 s), 1 (510 s) | 0 |
| 2000107 | L05 | −0.220 | 2400 s | 4 | 38.9 s | 0 s | 6 | 3, 1, 0 (1470 s) | 0.399 |
| 2000107 | N05L05 | −0.160 | 2400 s | 5 | 53.6 s | 570 s | 7 | 3, 1, 0 (1470 s), 2 (1680 s) | 0.377 |
| 2000144 | X0U3WF8DKCRMIFOD5KG35 | −0.168 | 1369 s | 1 | 14.0 s | 0 s | 3 | 4 (30 s), 5 (150 s), 1 (270 s) | 0 |
| 2000144 | B50 | 0.987 | 2400 s | 17 | 185.5 s | 0 s | 14 | 4, 5, 1, 2 (510 s), 3 (660 s), 6 (750 s), 0 (2280 s) | 0.861 |
| 2000144 | L05 | 0.206 | 2400 s | 3 | 29.0 s | 0 s | 6 | 4, 5, 1 | 0.424 |
| 2000144 | N05 | −0.145 | 1335 s | 0 | 6.5 s | 0 s | 3 | 4, 5, 1 | 0 |
| 2000144 | N05L05 | 1.121 | 2400 s | 6 | 143.9 s | 0 s | 10 | 4, 5, 1, 6 (1800 s), 3 (1920 s), 2 (2070 s), 0 (2220 s) | 0.670 |

B50 in 2000107 and 2000144 is exp146's pilot. The touching is map_diag's, lying included (the score, with
`--touch-awake`, prices only the touching awake); "lying off a plate": the rows (every 30 s) it lay more than 0.3 m
from every plate; "lay on" and "first by" as in exp146's pilot (`/tmp/x113/pilot148.py`).

- L05 stays on plate 1 at 1290 s in both arenas, where X0U3WF8DKCRMIFOD5KG35 got up. In 2000107 plate 1 relights
  between 1350 and 1380 s, with 0.057 left; in 2000144 between 1410 and 1440 s, with 0.208. At home L never hid a
  plate: L05 is X0U3WF8DKCRMIFOD5KG35 at every row.
- B50 at home came back at 540 s with 0.441 to plate 2, which had run out under it at about 225 s, and lay there.
  At about 1290 s, with 0.066, its memory let plate 0 count as lit (run out by 90 s, held dark 1200 s), and it got up
  for it, 4.68 m off (234 s of lying at 50 s a metre against the 132 s left): it died 1.98 m short at 1315 s. Plate
  1, 2.2 m from plate 2, had relit at about 1020 s, unseen. So B50's death here is L's case, not a missing reserve.
- N05 and N05L05 part from X0U3WF8DKCRMIFOD5KG35 at home at 300 s, as B50 does: above their line they explore on with
  0.758. Both lie on plate 3 at 330 s, explore, and come back to it, now dark, at 510 s with 0.561, just below the
  line (the wait to the relight its memory expects, at about 1545 s, is 0.518). At 1290 s N05 gets up for plate 0,
  5.0 m off, with 0.171, and makes it (0.085 at 1320 s, 1.9 m short); N05L05 stays (342 s of lying against 250 s
  of walk and 100 s to spare), and plate 3 relights between 1530 and 1560 s, at its memory's latest, with 0.051 left.
- N's flaw: with nothing to explore and the battery above its line, the teacher lies down where it is ("not food and
  not roam"). N05 at home, with 0.836 from plate 3 at 1590 s, bumps a wall for a minute and lies 1.5 m from it from
  1680 s to the end, touching the wall (unpriced, lying); N05L05 in 2000107 lies 0.6 m short of plate 0 from 1830 s.
  Lying drains the battery and the line alike, so it never gets hungry again and misses the relights (plate 1 at
  home relit at 2310 s). X0U3WF8DKCRMIFOD5KG35 does so only above 0.8.
- In 2000144 N05 and N05L05 part from X0U3WF8DKCRMIFOD5KG35 at 390 s and lie on plate 1 from 450 s with 0.578. N05
  gets up by 1290 s for plate 5, 7.5 m off, as X0U3WF8DKCRMIFOD5KG35 did for plate 4, and dies 0.73 m short. N05L05
  stays, as L05 does, till plate 1 relights (between 1440 and 1470 s); then, from plates 5 and 4, it explores above
  its line and finds plates 6, 3, 2 and 0 between 1800 and 2220 s, all 7, with 6 blows: 1.121, above B50's 0.987
  with 17.

![exp148's pilot: battery of X0U3WF8DKCRMIFOD5KG35, L05, N05, N05L05 and B50 in arenas 2000100, 2000107 and 2000144](images/exp148-pilot.png)

Lessons:

- L does what it was built for and nothing else: in the pilot it changed only the two walks to death. Both saves
  came close (0.057 and 0.208 at the relight): L stops the fatal walk, but the relight still has to come in time.
- N's line brings the explorer back in time (plate 3 at home: 0.051 left at the relight its memory expects), but its
  fed state has no use once there is nothing to explore, and then the teacher lies anywhere. Explorer and waiter
  need a rule for "fed and nothing left to find": go to a plate and wait.
- N needs L: alone it dies of the far walk where X0U3WF8DKCRMIFOD5KG35 does. Together they scored 1.121 in 2000144,
  above B50's 0.987, with about a third of its blows.
- B50's home death is the far walk too, so B50 with L may keep its finds without some of its deaths.

**Decision (08:05).** L05's cells run: the 20 over 6 hours on pc2 (`-g probe`, tasks 2519 to 2538, queued 07:58),
the 20 over 2 hours on the Mac (1080 to 1099, moved there at 08:01). N05 and N05L05 are dropped. Next, a sense for
N's idle flaw (with no frontier the senses show the plates held dark at any battery, so the teacher goes back to a
plate to wait) and a pilot of N05L05 with it, under its own Expected; B50 with L waits for exp146's Actual.

**Actual (the cells, 08:58 on 21.12).** As expected, if narrow: of the cells' Expected the first ✓ (higher, and beats
by 2.3 standard errors; it does not lose; 46 deaths at k0 to 57), the second and third lapse (N05 and N05L05 were
dropped at the pilot), the fourth ✗ (the robust world ties). By the rule L05 joins: higher over 6 hours, and it loses
over neither horizon.

| X0U3WF8DKCRMIFOD5KG35L05 − X0U3WF8DKCRMIFOD5KG35, per arena | over 6 hours | over 2 hours |
|---|---|---|
| nominal, the 20 cells | +0.061 ± 0.027 (cells won 0, lost 0) | +0.009 ± 0.006 (won 0, lost 0) |
| robust, the 20 cells | +0.020 ± 0.016 (won 0, lost 0) | +0.004 ± 0.004 (won 0, lost 0) |
| nominal, k0 | +0.117 ± 0.053 | +0.019 ± 0.012 |
| nominal, k0.5 | +0.006 ± 0.015 | −0.001 ± 0.002 |
| arenas changed of 1280, nominal (better, worse) | 51 (35, 16) | 41 (31, 10) |
| lives saved and lost, nominal | 14 and 0 | 15 and 1 |
| deaths at k0 of 640 arenas, nominal and robust | 46 and 77 (57 and 84) | |

Analysis: `an149.sh MIFOD5KG35L05 MIFOD5KG35` and `fig145.py MIFOD5KG35L05` (`/tmp/x113`).

- L changes few arenas, 51 of 1280 over 6 hours, mostly for the better: it saves 14 lives and loses none. Its gain
  is in the big flats at k0, where the far walks are (flat 3 +0.306, 4 +0.251, 5 +0.500); in the flats of 4 plates
  it is about nil. Its one loss, flat 4 at k0.5 (−0.119 ± 0.092), is within the noise.
- At k0 it dies in 11 fewer arenas (57 to 46): flat 5 12 to 8, flat 4 12 to 9, flat 3 7 to 5, flats 1 and 8 one
  each; in no flat more.

![exp148's cells: L05 over X0U3WF8DKCRMIFOD5KG35 per flat, and the deaths at k0](images/exp148-cells.png)

Lessons:

- A sense that weighs the walk saves lives and costs nothing measurable: L stops a fifth of the teacher's deaths at k0
  (11 of 57), 10 of them in the first hour (34 to 24). The other 46 are of kinds it does not touch.
- What L gains is small on average because it acts rarely; a small, sure gain still passes the rule.

**Decision (08:58).** L05 passes the rule on X0U3WF8DKCRMIFOD5KG35. On the teacher, B50, it is B50L05, piloted in
exp149 and now in its cells: it joins if B50L05 passes exp149's rule against B50.

## 149. Back to a plate when nothing is left to find (2026-12-21, running: the cells of B50L05 and N05L05P)

**Question.** exp148's pilot showed the teacher's idle flaw: fed, with nothing left to explore and no plate held lit,
it lies down where it is, and then misses the relights. N05L05 in 2000107 lay 0.6 m short of plate 0 from 1860 s (its
frontier gone from 1838 s), and plate 0 relit at about 2280 s unseen; at home it lay against a wall 1.9 m from plate 3
from 1920 s to the end. B50, the teacher since exp146, would do the same above 0.5. P (`--dark-idle`, c33316f): with
the frontier senses, once no frontier is left the senses show the plates held dark at any battery, so the teacher,
fed with nothing left to find, goes back to the nearest plate it knows and waits there for the relight. The food's
senses are now taken after the frontier's (which neither read nor change them), so the arms without P must be as
before. And B50 died at home walking for a far plate (exp148's pilot), L's case: so B50 with L.

The letters: X0U3WF8DKCRMIFOD5KG35B50L05 (B50L05), X0U3WF8DKCRMIFOD5KG35B50L05P (B50L05P) and
X0U3WF8DKCRMIFOD5KG35N05L05P (N05L05P; N sets B's thresholds, so B50N05L05P is N05L05P). Does P bring the fed teacher
back to a plate and to the relights it missed, and do L and P keep B50's finds without its deaths?

**Seen before this plan.** exp148's pilot (`runs/dg148p`) and exp146's (`runs/dg146p`), exp146's cells and Actual,
exp147's deaths runs of X0U3WF8DKCRMIFOD5KG35; none of L05's cells; nothing of P. From those traces: in these three
arenas the frontier ran out within 2400 s only for N05 and N05L05 (map_diag's "no frontier to go for": N05L05 from 1904
s at home, 1838 s in 2000107 and 2395 s in 2000144), never for X0U3WF8DKCRMIFOD5KG35, B50 or L05. B50 at home lay on
plate 2 (dark from about 225 s) from 540 s and set out at 1290 s with 0.066 (132 s of lying) for plate 0, 4.68 m off:
L hides it (234 s of walk). Plate 2 relights 600 to 1200 s after it ran out, so between 1290 and about 1440 s; the
battery lasts to about 1422 s. B50 in 2000107 is X0U3WF8DKCRMIFOD5KG35 up to its death, so B50L05 there is L05 at
least to plate 1's relight (1350 to 1380 s, with 0.057).

**Pilot.** map_diag `--targets` over 7200 s at k0 (nominal) of B50 (the control), B50L05, B50L05P, N05L05 (P's
control) and N05L05P in 2000100 (home), 2000107 (flat 1) and 2000144 (flat 4) (`/tmp/x113/q149.sh pilot`,
`runs/dg149p`, pc1). 7200 s rather than 2400 as P acts only once the frontier runs out, after 1800 s if at all. And
the equality check on one machine: map_diag of L05 in 2000100 and of B50 in 2000144 over 2400 s from cfcfe12 and from
c33316f on the Mac (`runs/eq149`). Expected (written at 08:27, before any of their results):

- The arms without P are as before c33316f: the Mac's pairs are equal at every row: 95 %. B50's rows to 2400 s are
  exp146's pilot's (pc1, the same machine) in 2000107 and 2000144 and exp148's (pc2) at home, and N05L05's are
  exp148's in all three: 85 %.
- B50L05 at home stays on plate 2 at 1290 s: 95 %; plate 2 relights before its battery runs out: 70 %. In 2000107 it
  is L05 to 1380 s: 90 %. In 2000144 it is B50 at every row to 2400 s: 55 %.
- With P each arm is its control at every row until its frontier first runs out: 95 %. Then, fed, it walks to a
  plate and lies there within 2 minutes, rather than lying down where it is: 85 %; it lies off a plate in no row
  after that: 70 %.
- N05L05P in 2000107 lies on plate 0 by 1890 s and charges there when it relights (about 2280 s): 85 %; at home it
  lies on a plate by 1980 s: 80 %.
- Over the 7200 s N05L05P scores above N05L05 in at least two arenas: 75 %; B50L05P above B50L05 in at least one and
  below in none: 50 %; B50L05 above B50 at home and in 2000107: 75 %. B50L05P's frontier runs out within the 7200 s
  in at least one arena: 75 %.

An arm goes to the cells if over the 7200 s it scores no lower than B50 in any of the three arenas and above it in at
least one: B50L05 80 %, B50L05P 80 %, N05L05P 70 %. If the arms without P are not as before c33316f, none goes (the
reorder is fixed first); P's arms go only if P walks the fed teacher to a plate as built.

**Setup.** exp146's cells with the arms the pilot passes (`/tmp/x113/q149.sh cells`): 20 cells each (ten flats, k0
and k0.5) of 64 arenas, nominal and robust, over 21600 s and over 7200 s,
`runs/exp149/exp149-X0U3WF8DKCR<arm>-<flat>-k<0|05>-s<21600|7200>.{tsv,txt}`, paired per arena (`spider.paired
--cells`) with exp146's cells of B50.

**Expected** (nominal, over the 20 cells unless said; "beats" means by more than twice the standard error), written
at 08:27, before any of the pilot's results:

- Over 6 hours B50L05P scores higher than B50: 75 %; beats it: 35 %; loses to it: 5 %. Over 2 hours it loses to it:
  10 %. It dies at k0 in fewer of the 640 arenas than B50's 109: 75 %; in fewer than X0U3WF8DKCRMIFOD5KG35's 57: 15 %.
- Over 6 hours B50L05P scores higher than B50L05: 55 %; beats it: 15 %; loses to it: 10 %.
- Over 6 hours N05L05P scores higher than B50: 50 %; higher than B50L05P: 40 %.
- The robust world agrees with the nominal on whether each arm beats, ties or loses to B50 over 6 hours: 75 %.

An arm joins the teacher if it scores higher than B50 over 6 hours and loses to it neither over 6 hours nor over 2
(of the passing arms, the one scoring highest over 6 hours); else it is dropped.

**The equality check (08:36 on 21.12).** ✓: the Mac's pairs differ only in the line naming their own picture, and the
pictures are byte for byte the same. So the Mac's L05 cells from task 1090 on (exp148, which ran c33316f's working
tree) stand, and pc1 and pc2 run cd3c639 (c33316f and a change to `spider.deaths` alone, exp147).

**Actual (the pilot, 08:56 on 21.12).** Mostly as expected, and P does what it was built for; B50L05P fails the rule.
Of the pilot's Expected the first ✓ (the check above, and B50's and N05L05's rows to 2400 s are the earlier pilots' at
every row they share), the second ✓ (all four parts), the third ✓ (all three), the fourth ✓ (both), the fifth ✓ but
for one part of four (B50L05P is above B50L05 in no arena: the same at home, below in the other two). By the rule
B50L05 and N05L05P go to the cells and B50L05P does not: in 2000144 it scores 0.535 to B50's 0.764.

| arena | arm | score | lived | blows | meals | lay off a plate | no frontier from | battery at the end |
|---|---|---|---|---|---|---|---|---|
| home, 2000100 | B50 | −0.516 | 1315 s | 7 | 4 | 0 s | never | 0 |
| | B50L05 = B50L05P | 1.827 | 7200 s | 11 | 24 | 0 s | 1489 s | 0.957 |
| | N05L05 | 1.208 | 7200 s | 16 | 22 | 870 s | 1904 s | 0.664 |
| | N05L05P | 1.280 | 7200 s | 17 | 22 | 0 s | 1904 s | 0.643 |
| flat 1, 2000107 | B50 | −0.605 | 1301 s | 4 | 3 | 0 s | never | 0 |
| | B50L05 | 1.329 | 7200 s | 10 | 20 | 300 s | 4262 s | 0.639 |
| | B50L05P = N05L05P | 1.133 | 7200 s | 12 | 20 | 0 s | 4559 s | 0.620 |
| | N05L05 | 1.101 | 7200 s | 10 | 19 | 780 s | 1838 s | 0.602 |
| flat 4, 2000144 | B50 = B50L05 | 0.764 | 7200 s | 102 | 40 | 0 s | 4906 s | 0.937 |
| | B50L05P | 0.535 | 7200 s | 106 | 40 | 0 s | 4921 s | 0.929 |
| | N05L05 | 4.025 | 7200 s | 34 | 31 | 780 s | 6364 s | 0.977 |
| | N05L05P | 3.702 | 7200 s | 21 | 29 | 0 s | 5645 s | 0.611 |

(Over 7200 s at k0, nominal. "=": the same in every column of every row. Lay off a plate: the 30-s rows it lay more
than 0.3 m from every plate. No frontier from: from when on map_diag's robot had none to go for, to the end.)
Analysis: `/tmp/x113/pilot149.py` (`items`, `table`) and `fig149p.py`.

- B50L05 is what the plan said. At home it lies on plate 2 at 1290 s with 0.066 and lives: plate 2 relights between
  1380 and 1410 s, with 0.021 left at 1380 (B50 set out at 1290 s for plate 0, 4.68 m off, and died at 1315 s). In
  2000107 it is L05 to 1380 s; in 2000144 it is B50 to the end.
- P leaves its control only once no frontier is left (P and map_diag's tally test the same thing: no frontier cell
  to go for). From when none is left for good it lies on a plate within 25 to 61 s, and off a plate in no row after.
  N05L05P in 2000107 lies on plate 0 by 1890 s (N05L05 lay 0.6 m short of it) and charges there at 2250 to 2280 s;
  at home it lies on plate 3 by 1950 s. N05L05 lay 780 to 870 s off a plate in each arena, N05L05P none.
- What P is worth is still open. N05L05P gains 0.072 at home and 0.032 in 2000107 and loses 0.323 in 2000144, where it
  ends on 0.611 of a battery to 0.977, with 29 meals to 31 and 21 blows to 34.
- B50 seldom lies off a plate (B50L05 300 s in 2000107, none elsewhere), so P has little to mend in it. B50L05P is
  B50L05 at home; in 2000107 it leaves it at 1830 s and is N05L05P from then on; in 2000144 it leaves it waking on
  plate 0 at 3600 to 3630 s, in its control's only second or so without a frontier before 4906 s (B50L05 had none
  for 2295 s in all, 2294 of them after 4906 s), and takes 4 blows more (106 to 102): 0.229 less, with the same 40
  meals.
- In 2000144 plate 0, at (−7.81, 3.61), stands against a wall. Lying there the robot touches it all the time,
  unpriced; awake there it touches it 25 s in 30 and takes blows, priced. B50 is awake there in 13 rows, touching
  325 s, as much as in all its other awake rows (321 s); N05L05 in 1.

![exp149's pilot: the battery over 7200 s of B50, B50L05, B50L05P, N05L05 and N05L05P in three arenas](images/exp149-pilot.png)

Lessons:

- P works as built: fed with nothing left to find, the teacher goes back to a plate and waits there. That mends N's
  idle flaw.
- B50 needs it little, as it seldom lies off a plate; but P acts in any second without a frontier, and one second
  makes the run another. One arena's 0.03 to 0.3 says little; the cells decide.
- Getting up on a plate against a wall costs blows. In 2000144 B50 eats 40 meals to N05L05's 31 and ends with about
  as much battery, yet scores 3.26 less: blows and touching decide that arena. If the cells show this too, it is the
  next thing to look at.

**Decision (08:56).** B50L05 and N05L05P go to the cells, queued at 08:50 (`/tmp/x113/q149.sh cells`): the 6-hour
cells of both on pc2 (`-g probe`, 40), the 2-hour cells of B50L05 on the Mac and of N05L05P on pc1 (20 each).
B50L05P is dropped, and the cells' Expected on it lapses. Both are paired with B50's cells, and the join rule picks.

## 150. What kills the new teacher (2026-12-21, running: deaths runs of B50L05 and N05L05P)

**Question.** exp147's Decision: once L joins, `spider.deaths` of the new teacher, with cd3c639's columns, checks
that the last walks go and shows what replaces them. exp149's cells pick B50L05 or N05L05P, and both die less than
B50 in the cells seen so far (below). Which deaths are left, and how fast do they find the plates? The commonest kind
left, or the slow finding if few die, is the next thing to build.

**Seen before this plan** (09:17 on 21.12): exp146's deaths runs of B50 in flats 4 and 5, exp147's of
X0U3WF8DKCRMIFOD5KG35 in flats 1, 3, 4 and 5, exp146's cells, and the nominal halves of 12 of exp149's 6-hour cells
(home, 1 and 2, k0 and k0.5, both arms), read only for their deaths by time.

- B50 died at k0 over 6 hours (nominal) in 14, 14, 17, 13 and 18 of 64 arenas at home and in flats 1, 4, 5 and 8, 76
  of its 109; robust 17, 11, 19, 23 and 21.
- By type (below), nominal: B50 in flats 4 and 5 A 6, B 4, C 9, D 11 (30); X0U3WF8DKCRMIFOD5KG35 in flats 1, 3, 4 and
  5 A 6, B 5, C 5, D 22 (38). Robust: B50 A 7, B 5, C 7, D 23.
- In B50's 34 D deaths (both worlds) it woke with 0.13 to 0.39 (one 0.84; median 0.24), made for a lit plate (all
  34), walked 3.7 to 29.3 m and died, 17 of them within 1 m of that plate. Flat 4's 2000158: it woke with 0.26, made
  for plate 0 and died 0.28 m short of it after 10.5 m.
- Deaths by time at home and in flats 1 and 2, k0 and k0.5, nominal (384 arenas an arm): B50 (exp146's cells) 49,
  30 of them at 1200 to 1500 s (the memory's dark hold is 1200 s); B50L05 31 and 10, N05L05P 17 and 3 (exp149's).
- B50 at k0 trails X0U3WF8DKCRM at k1 (exp140) by 3.54 an arena over 6 hours (nominal, the ten cells' 640 arenas):
  2.15 of it in the 109 arenas where B50 dies (12.6 a death), 1.39 in those where it lives.
- B50's plates found (its deaths runs' plates.tsv, the arenas that lived 6 hours): by 600 s 67 % in flat 4 and 49 % in
  flat 5, by 1200 s 84 and 76 %, by 3600 s 96 and 92 %.

**The types** (a death gets the first that fits; from deaths.tsv and plates.tsv, `/tmp/x113/types150.py`):

- B, asleep: it died asleep.
- C, woke empty: awake, it last woke with less than 0.1 of a battery.
- A, exploring: awake, its memory knew fewer than 3 plates when it died.
- D, a walk too long: the rest (awake, it last woke with 0.1 or more and knew 3 plates or more).

**Setup.** `/tmp/x113/q150.sh` (exp147's q147.sh with exp149's letters):
`spider.deaths runs/exp150/X0U3WF8DKCR<arm>-<flat>-k0` with exp149's cells' arguments at k0 over 21600 s, B50L05 and
N05L05P at home and in flats 1, 4, 5 and 8, 64 arenas, nominal and robust. The Mac runs both arms in flats 4 and 5
and B50L05 at home and in flat 8 (tasks 1124 to 1129), pc1 N05L05P at home and in flats 8 and 1 and B50L05 in flat 1
(1015 to 1018), all queued at 09:16 behind exp149's 2-hour cells. The deaths are typed as above and binned by time
(0, 700, 1200, 1500, 2400, 3600, 7200 and 21600 s); the plates found are read from plates.tsv. At 09:37, before any
of the runs started, a0012f7 (on the Mac and both PCs; the runs take it) gave plates.tsv two more columns:
`floor_at`, when the robot's map first held the floor before the plate's tag looked (the blocks 0.3 and 1 m out, so
its frontier no longer leads there), and `missed`, the seconds the plate was then lit, the robot alive and its memory
without the plate. That is issue 53's case, counted in every arena. In a check of B50L05 in flat 5 over 1800 s (2
arenas, both worlds, 40 plates; `/tmp/x113/chkfloor`) the robust 2000101's plate 1, 2.5 m from the start, was held
looked at 17 s and known only at 453 s (436 s missed); 2 more plates missed 100 s or more.

**Expected** (nominal, the five flats, 320 arenas an arm, unless said), written at 09:20, before any of the runs'
results:

- Every run equals its exp149 cell's table arena by arena, fitness and life, in both worlds: 90 %.
- B50L05 dies in fewer arenas than B50's 76: 95 %; in fewer than 50: 65 %. N05L05P dies in fewer than B50L05: 80 %.
- In flats 4 and 5 B50L05 has fewer C deaths than B50's 9: 75 %; fewer D deaths than B50's 11: 60 %.
- B50L05's commonest type is B: 40 %; D: 40 %; A: 15 %; C: 5 %. N05L05P's is D: 50 %.
- At 1200 to 1500 s B50L05 dies in more arenas than N05L05P: 85 %.
- In the first 700 s the two arms' deaths are within 2 of each other: 80 %; at least half of each arm's A deaths
  come then: 60 %.
- In flats 4 and 5 (the arenas that lived 6 hours) B50L05's share of plates known by 1200 s is within 0.05 of B50's:
  80 %; N05L05P's is more than 0.05 below B50L05's in at least one of them: 50 %.

Written at 09:42, before any of the runs started (B50L05, nominal, every plate of the arenas):

- In flats 4, 5 and 8 at least 1 plate in 10 is missed 300 s or more: 60 %; at home and in flat 1 fewer than 1 in
  20: 70 %.
- Of the plates never known in 6 hours in the arenas that lived, at least half had their floor held looked: 50 %.

**What comes next** (set now). The joiner's gap to X0U3WF8DKCRM at k1, split as above over exp149's cells: if the
part in the arenas where it lives is the larger, finding the plates sooner is the next thing to build (issue 53's
faced-wall frontier). Otherwise the commonest type of its deaths here picks it. D: the walk priced over the map's way
rather than the straight line. B: the dark hold's length (exp147's next after L) or N's return in time. A: going back
to a known plate before the battery runs short while fewer than 3 plates are known. C: L's spare. Where finding the
plates sooner is next (added at 09:42), the missed seconds say how: if the big flats miss 1 plate in 10 for 300 s or
more, the faced-wall frontier; if fewer, exploring more (not otherwise) is what finds them sooner.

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
