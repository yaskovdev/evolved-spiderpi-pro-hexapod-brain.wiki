Experiments 126–150 of the log on [Experiments](Experiments), where the newer ones are, with the log's conventions
and its first world. Moved here on 2026-12-21: GitHub shows only the first 512,000 bytes of a wiki page. Experiments
144, 149 and 150 were still running then; their Actuals are written here.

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

## 144. The explorer's pupil over 6 hours (2026-12-21, done: it wins nominal, loses robust; not adopted)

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

**Actual (12:40 on 21.12).** Half as hoped: as expected the pupil beats the control over 6 hours in the nominal world,
but it loses to it in the robust one, so by the rule above it is not the candidate for 6 hours. Of the Expected 7 of 9
✓: it beats PWF8DKCRSMT over 6 hours ✓ and does not lose to it ✓; it trails its teacher by 0.353, not less than 0.3 ✗,
and does not tie it ✗; over 2 hours it loses to PWF8DKCRSMT ✓; its seeds differ by 0.431 ✓; it dies more than its
teacher ✓; it eats fewer meals in distil_fit ✓; the check ✓ (07:53). The last cells ended on pc2 at 12:23 (fetched by
12:32; `/tmp/x113/an144.sh`, `/tmp/x113/fig144.py`).

PWF8DKCRSMIFOD5KG35T (the mean of its 3 seeds) minus the control PWF8DKCRSMT (the mean of 3) and minus its teacher
X0U3WF8DKCRMIFOD5KG35, over the 20 cells (in brackets the cells won and lost):

| minus | 6 h nominal | 6 h robust | 2 h nominal | 2 h robust |
|---|---|---|---|---|
| PWF8DKCRSMT | +0.673 ± 0.088 (8, 12) | −0.226 ± 0.103 (4, 11) | −0.390 ± 0.030 (1, 13) | −0.516 ± 0.031 (0, 15) |
| its teacher | −0.353 ± 0.105 (0, 2) | −1.261 ± 0.115 (0, 15) | −0.081 ± 0.034 (0, 2) | −0.287 ± 0.035 (0, 10) |

![exp144's cells](images/exp144-cells.png)

- By seed over 6 hours, minus PWF8DKCRSMT: s1 +0.948 ± 0.112, s2 +0.517 ± 0.119 and s3 +0.553 ± 0.122 nominal;
  −0.050 ± 0.133, −0.296 ± 0.126 and −0.331 ± 0.141 robust. Over 2 hours every seed loses in both worlds (−0.306 to
  −0.562).
- It has its teacher's flats. Over 6 hours (nominal) it beats PWF8DKCRSMT by 1.8 to 5.5 a cell in flats 3, 4, 5 and 7
  and loses 0.7 to 1.6 in the six others: the mirror of PWF8DKCRSMT against the teacher (−2.5 to −6.2 in flats 3, 4,
  5 and 7, +0.4 to +1.1 in the others). Against PWF8DKCRSMT it finds 0.69 more plates, looks at 0.146 more of the
  floor and eats 5.9 more meals, but strikes 6.7 more blows and lives 488 ± 89 s less.
- The robust world is where it leaves its teacher: there it trails it by 1.261 over 6 hours, against 0.353 nominal,
  with 7.2 fewer meals, and lives 1785 ± 161 s less (278 ± 120 s nominal). At k0 over 6 hours it dies in 141, 137 and
  171 of the 640 robust arenas (the mean 150) against its teacher's 84 and PWF8DKCRSMT's 81, 92 and 69; nominal in 44,
  75 and 75 (65) against 57, and 43, 32 and 33.
- distil_fit (32 episodes of 6 hours each driven by the pupil and by the teacher): 63.0, 62.9 and 65.6 meals an
  episode against the teacher's 68.4. Where the pupil drives, it lies down where its teacher would stay up 9.9, 18.1
  and 12.5 times an episode, nearly all within 0.4 m of its plate, and after a charge stops it lies on 0.44, 0.59 and
  0.16 times an episode, for 808, 1238 and 927 s each; of its awake decisions 0.73, 0.70 and 0.73 are within 0.1 of
  its teacher's.

**Lessons.**

1. Distilling over 6 hours works in the nominal world: the pupil takes its teacher's flats and trails it by 0.35 over
   6 hours and 0.08 over 2, so a teacher that wins over 6 hours gives a pupil that wins over 6 hours there.
2. The robust world is the pupil's weak point, and the longer the life the more it costs: the gap to the teacher grows
   from 0.29 over 2 hours to 1.26 over 6, and the pupil dies nearly twice as often. exp127's pupils already lost about
   twice as much in the robust world as in the nominal one; over 6 hours this now decides.
3. The rule's three branches (beats, ties, loses) did not foresee a pupil that wins in one world and loses in the
   other; the robust check in the first branch decided it.

**Decision (12:40).** By the rule PWF8DKCRSMIFOD5KG35T is not the candidate for 6 hours, and PWF8DKCRSMT stays the
candidate pupil. As the rule says for a pupil that does not win, where it departs from its teacher comes first, before
any new teacher's pupil: here its deaths in the robust world (exp154: `spider.deaths` of the pupil and its teacher,
robust, at k0 over 6 hours, in the flats where the gap is largest).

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

## 146. A teacher that explores fed on a lower battery (2026-12-21, done: B50 joins, the teacher)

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

## 147. Why the explorer dies (2026-12-21, done: astray, on its last walk; L prices that walk)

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

## 149. Back to a plate when nothing is left to find (2026-12-21, done: B50L05 joins, the teacher)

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

**Actual (the cells, 11:33 on 21.12).** As expected where it still applies, and B50L05 joins. Of the cells' Expected
the first two lapse (B50L05P was dropped); the third ✓ for its part left (N05L05P is higher than B50 over 6 hours);
the fourth ✗: B50L05 beats B50 in both worlds, but N05L05P only ties it in the nominal (+0.207 ± 0.121) and beats
it in the robust (+0.329 ± 0.129).

| arm − B50 | world | over 6 hours | cells won, lost | over 2 hours | cells won, lost | deaths at k0, 6 hours |
|---|---|---|---|---|---|---|
| B50L05 | nominal | +0.352 ± 0.081 | 7, 0 | +0.103 ± 0.019 | 5, 0 | 77 (B50 109) |
| | robust | +0.498 ± 0.082 | 4, 0 | +0.130 ± 0.021 | 4, 0 | 129 (B50 168) |
| N05L05P | nominal | +0.207 ± 0.121 | 3, 0 | −0.002 ± 0.036 | 1, 1 | 65 |
| | robust | +0.329 ± 0.129 | 3, 0 | +0.024 ± 0.037 | 0, 0 | 98 |

(Fitness an arena over the 20 cells of 64 arenas, paired arena by arena with exp146's cells of B50 (`spider.paired
--cells`, `/tmp/x113/an149.sh`); a cell is won or lost by more than twice its standard error. Deaths: of the 640
arenas at k0; X0U3WF8DKCRMIFOD5KG35's (exp142) 57 and 84.)

- B50L05 is above B50 in 17 of the 20 cells over 6 hours in the nominal world and in 19 in the robust. The nominal's
  three below are flats 2, 4 and 5 at k0 (−0.10, −0.49, −0.23, none lost); in the robust world flats 4 and 5 at k0
  are its largest gains (+1.45*, +2.00).
- N05L05P eats more (+3.08 meals an arena over 6 hours, B50L05 +2.53) and dies less, yet gains less: it loses most
  in flat 5 (−1.72 at k0 over 6 hours; −0.95* over 2, its one lost cell), where exp150 shows it finding the plates
  slower.
- By the rule both are higher than B50 over 6 hours and lose to it neither over 6 hours nor over 2; B50L05 scores
  higher (+0.352 to +0.207) and loses no cell.

![exp149's cells: B50L05 and N05L05P minus B50 per cell, nominal and robust, over 6 and 2 hours](images/exp149-cells.png)

Lessons:

- L on the teacher is a steady gain: no cell lost at either length, and fewer deaths at k0 (77 to 109 nominal, 129
  to 168 robust). It still dies more than X0U3WF8DKCRMIFOD5KG35 (77 to 57), which exp150 takes up.
- N's earlier return with P eats more and dies less but finds less where the plates are many and far.

**Decision (11:33).** B50L05 joins: the teacher is X0U3WF8DKCRMIFOD5KG35B50L05. N05L05P is dropped. exp150's deaths
runs pick what to build next.

## 150. What kills the new teacher (2026-12-21, done: it dies asleep, waiting for relights)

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

**Actual (11:34 on 21.12).** Mostly as expected, with two misses: B50L05 still dies in 59 of its 320 arenas, and
N05L05P's commonest death is B, as B50L05's, not D. Of the Expected the first ✓ (each run's 128 rows equal its exp149
cell's, both arms, five flats); the second ✓ for two parts of three (B50L05 dies in 59 to B50's 76, not fewer than
50; N05L05P in 43); the third ✓ (C 0 to B50's 9, D 4 to 11); of the fourth B50L05's commonest is B (47 of 59) and
N05L05P's B too (26; ✗, D 11); the fifth ✓ (19 to 6); the sixth ✓ (7 and 7; all 6 A deaths of each come then); the
seventh ✓ (B50L05 0.851 to B50's 0.845 in flat 4, 0.766 to 0.757 in flat 5; N05L05P 0.734 and 0.586). Of the 09:42
Expected the first ✗ (flats 4, 5 and 8 miss 0.065, 0.067 and 0.051 of their plates 300 s or more, none 1 in 10;
home 0.039, flat 1 0.066), the second ✓ (25 of the 36 plates B50L05 never knew had their floor looked at; N05L05P 37
of 78).

| arm | world | deaths | A | B | C | D | 0–700 s | 700–1200 | 1200–1500 | 1500–2400 | 2400–3600 | 3600–7200 | 7200–21600 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| B50L05 | nominal | 59 | 6 | 47 | 1 | 5 | 7 | 6 | 19 | 8 | 10 | 9 | 0 |
| | robust | 66 | 13 | 34 | 2 | 17 | 12 | 9 | 11 | 16 | 10 | 8 | 0 |
| N05L05P | nominal | 43 | 6 | 26 | 0 | 11 | 7 | 2 | 6 | 8 | 7 | 10 | 3 |
| | robust | 53 | 14 | 23 | 0 | 16 | 13 | 4 | 9 | 9 | 5 | 10 | 3 |

(Deaths of the 320 arenas at k0 over 6 hours, by type (A exploring, B asleep, C woke empty, D a walk too long) and
by when. B50L05 by flat, nominal: home B 6; flat 1 B 8; flat 4 A 2, B 14, D 3; flat 5 A 4, B 9, D 1; flat 8 B 10, C
1, D 1. Analysis: `/tmp/x113/an150.py`, `types150.py`.)

- What comes next, as set: B50L05's gap at k0 to X0U3WF8DKCRM at k1 is +3.16 an arena over the ten 6-hour cells
  (nominal), +1.70 of it in the 77 arenas where it dies (+14.1 a death) and +1.46 in those where it lives (B50 +2.15
  and +1.39; N05L05P +1.43 and +2.00; `/tmp/x113/gap150.py`). The dying part is the larger, and the commonest type,
  B, picks the dark hold.
- B50L05 dies asleep at every time, a third of these deaths at 1200 to 1500 s, the memory's first hold. N05L05P,
  back on a plate when nothing is left to find, dies less (43), but finds the plates slower: of flat 5's plates it
  knows 0.586 by 1200 s to B50L05's 0.766, and its gap where it lives is the larger.
- Plates missed 300 s or more are 1 in 15 to 1 in 26 a flat, and most of the plates never known had their floor
  looked at: the faced-wall frontier would find a few. If finding sooner comes next, exploring more is the way.
- The films of all 47 of B50L05's B deaths (nominal; exp152's "Seen before this plan"): 31 lie down on a plate
  already dark and wait for a relight later than their battery lasts; 11 lie down on a lit plate that goes dark under
  them; 5 lie down off a plate after going for the frontier.

![exp150: deaths by time and type, plates missed 300 s or more, and plates known by then](images/exp150-deaths.png)

Lessons:

- L took most of B50's last walks (flats 4 and 5: C 0 to 9, D 4 to 11). What is left is the sleep: the new teacher
  waits on a plate for a relight its battery does not last.
- The memory's hold, 1200 s at the first miss, is the world's longest dark time, so it is never early but often too
  late; the robot does not weigh the wait against its battery.

**Decision (11:34).** By the rule set before the runs, the dark hold is next: exp152 pilots a shorter hold (H) and
exploring rather than waiting for a relight the battery does not last (V).
