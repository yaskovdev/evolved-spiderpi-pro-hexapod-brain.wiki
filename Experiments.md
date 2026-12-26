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
[Experiments 51 to 100](Experiments-51-to-100), 101–125 on [Experiments 101 to 125](Experiments-101-to-125),
126–150 on [Experiments 126 to 150](Experiments-126-to-150) and 151–200 on
[Experiments 151 to 200](Experiments-151-to-200): GitHub shows only the first 512,000 bytes of a wiki page.
`python -m spider.wiki_check WIKI --issues` finds a page near that, a link that no longer resolves and, among the
lines not pushed yet, one longer than 120 characters or a wrapped line that GitHub would show as a list item.
`python -m spider.paired --cells A-{}-s7200.tsv B-{}-s7200.tsv ...` pairs arms per arena in each cell (`{}`: the flat
and k, home-k0 to 9-k05), then averages over the cells, with the cells each arm won and lost by twice their error
(`--columns fitness,meals,...` for more than fitness and lived; seeds joined with `+` are one arm; 7ea26cd).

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

## 204. The pupil of the teacher with the last walk (2026-12-22, done: not kept, 65 deaths to 59, and it dies stuck)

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

**Actual** (the last run, pc2's 3721, ended at 01:05 on 23.12; `FETCH=1 PNG=1 bash /tmp/x113/an204.sh`, the figure by
`/tmp/x113/fig204.py`): 1 of 4. The pupil does not keep the last walk, and it dies stuck. Its seeds die 68, 64 and 62
times in the eight flats (robust 51, 43 and 50, nominal 17, 21 and 12), 64.7 on average, against c38's pupil's 58, 58
and 62 (59.3, exp195) and their teacher's 51 (42 and 9). Paired by arena with c38e20, each seed dies +17 ± 7.1, +13 ±
8.1 and +11 ± 7.3 times (c38's pupil +7 ± 6.7, +7 ± 7.0 and +11 ± 7.8) and gathers −0.301 ± 0.113, −0.168 ± 0.123 and
−0.190 ± 0.112 of energy over both worlds (−0.219 ± 0.091 as one; c38's pupil −0.095 ± 0.093). Not slow (robust at
forward gain 0.7 and above, and nominal) it dies 35, 37 and 30 times against its teacher's 18 and c38's pupil's 28, 28
and 31.

By kind, a seed dies asleep 22.3 times on average (c38's pupil 23.7; the teachers c38 28 and c38e20 15), stuck 12.7
(9, 20 and 9; c38's pupil 4.0; the teachers 2 and 1), astray 27.7 (29.7; 33 and 32) and out of reach 2.0 (2.0; 0 and
3). A death is stuck when the robot touched for at least a quarter of its last 300 s alive. The nine seeds trained by
the loop died stuck 1 to 6 times each (exp191's pupils of U4Pn 5, 6 and 1 with U and 5, 4 and 5 with Ut; exp195's 3, 3
and 6), these three, the first trained fused (issue 61), 9 to 20. Their 38 are in six of the eight flats, most in
flats 4 (12) and 3 (9), none in 6 and 9, and at every gain (robust 11 below 0.7, 6 from 0.7 to 1 and 12 at 1 and
above; nominal 9).

![exp204: deaths in the pupils' eight flats by kind, each pupil seed a bar, the stuck ones numbered: U4Pn's pupils
(exp191, U and Ut, trained by the loop), c38's (exp195, the loop) and c38e20's (exp204, fused), and the teachers c38
and c38e20](images/exp204-kinds.png)

- Averaged over its three seeds, the pupil dies fewer times than c38's pupil's 59: ✗ (64.7 against 59.3).
- Averaged, it dies at most 56 times: ✗ (64.7).
- No seed's energy is below c38e20's by more than twice the error: ✗ (seed 1's −0.301 ± 0.113; seeds 2 and 3 within).
- The seeds' deaths span at most 15: ✓ (62 to 68).

**Lessons.** The last walk did not pass to the pupil: it cut its teacher's deaths asleep in these flats from c38's 28
to 15, while c38e20's pupil dies asleep 22.3 times a seed, as c38's pupil does (23.7). And this pupil dies stuck three
times as often as the nine before it. Two things changed at once, the teacher (its last walk) and the training
(fused), so which of them makes the stuck deaths is not known. The recipe alone is not it: exp191's Ut pupils died
stuck as rarely as its U ones (though c38's pan with Ut is new here too). The fused training gave the loop's loss
within 1.5e-7 over 12 Adam steps, but over a whole distil its pupils part ways like seeds, and all three dying stuck
more often than all nine is not a seed's luck (were the twelve alike, 1 chance in 220).

**Decision.** The plan's rule sends films of the arenas where the pupil dies and c38e20 lives. A film of a pupil the
training spoilt would mislead, so first exp207 trains c38e20's pupil by the loop, exp204's commands less `FUSED=1`. If
its seeds die stuck at most 6 times a seed on average, the fused training is to blame (issue 61 reopened, pupils by
the loop until it is mended) and exp204's rule judges exp207's pupil instead; else the films (`pc/pupil_films.sh`) of
the stuck and asleep deaths where c38e20 lives, from both pupils.

**Addition** (03:21 on 23.12, exp207): the fused training, not the teacher, made the stuck deaths. Trained by the loop,
c38e20's pupil dies stuck 4.0 times a seed, asleep 18.3 and in all 54.0 (c38's pupil 59.3), so the Lessons' "the last
walk did not pass to the pupil" was the fused training's doing too.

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

## 206. How much knowing when each plate relights is worth to the teacher (2026-12-22, done: none, 75 deaths to 66)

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

**Actual** (the last run ended at 00:27 on 23.12; `spider.deaths_compare --flats` over the ten flats, and
`/tmp/x113/pairs206.py` and `/tmp/x113/ko206.py` for the arena-worlds where the arms part; written at 00:39): 1 of the
7 items as expected. Knowing when each plate relights, c38e20 dies more, not less: 75 times in the ten flats against
exp201's 66 (items 1 and 2 ✗), robust 60 against 51, nominal 15 against 15. Paired by arena its deaths are 9 ± 5.2
above (item 3 ✗): it dies in 18 arena-worlds where c38e20 lives (15 robust, 3 nominal) and lives in 9 where c38e20
dies (6 and 3). It dies asleep 30 times against 22 (item 4 ✗), robust 21 against 13 and nominal 9 against 9, and
astray 35 against 37. Its energy is 0.176 ± 0.063 an arena above (item 5 ✓; robust +0.140 ± 0.086, nominal +0.213 ±
0.091), but with the chargers' store kept only +0.027 ± 0.060. Not slow, it dies 24 times against 26 (−2 ± 3.2), its
energy +0.256 ± 0.059. Knowing every plate too (ko), it dies 41 times against exp205's 40 (item 6 ✗): robust 37
against 39, nominal 4 against 1 (all 4 asleep); paired +1 ± 3.9, energy +0.236 ± 0.055 (store kept +0.114 ± 0.054).
So the clock saves −1 deaths knowing every plate and −9 not (item 7 ✗). Without the letter the code changes nothing:
c38e20 again in home and 6 (`runs/check206`) gave exp201's deaths.tsv and plates.tsv byte for byte. ko in flats 8, 6
and home was moved from the Mac's tasks 1704 to 1706 to pc1's 370 to 372 at 00:03 on 23.12, before they started, with
the same commands byte for byte.

![c38e20 knowing when each plate relights (o) against c38e20 (exp201) in the ten flats: deaths robust and nominal by
class, and the energy paired by arena](images/exp206-k0.png)

![Both knowing every plate: c38e20 knowing when each plate relights (ko) against c38e20 (k1, exp205): deaths by class,
and the energy paired by arena](images/exp206-k1.png)

Of the 18 arena-worlds where o dies and c38e20 lives, 14 are slow robots (12 at forward gain 0.65 to 0.69, 2 at 0.50),
1 is robust at 0.81 and 3 are nominal; 9 died asleep (8 lain down by a dark plate), 3 out of reach and 6 astray, after
1609 to 11003 s (median 4068 s), 12 of them knowing every plate of their flat. Where both live (1196 of 1280
arena-worlds), o eats 9.8 meals more in the 6 hours, walks 52 m more and lies 403 s less; it takes 1.51 batteries more
from the plates, spends 1.06 more and leaves the plates 0.155 batteries emptier, which is why its energy nearly
vanishes with the store kept. Of ko's 41 deaths, 25 are in the three arenas at forward gain 0.50 (seeds 2000158,
2000161 and 2000163: 25 of their 30 arena-worlds), 9 more are robust at 0.65 to 0.69, 3 robust at 0.78 to 1.13, and 4
nominal, all asleep, lain down by a dark plate 189 to 382 s after waking with 0.28 to 0.34 of a battery; knowing every
plate but not the clocks (exp205), 3 of those 4 live.

**Lessons.** The plates' clocks are not what kills the teacher. Knowing them, it gets up more often for a plate it
sees lit again, eats more meals and walks more: at the real speed that is a little more energy, taken from the plates'
store, and as many deaths; slow robots, whose walks cost up to twice their price (exp184, exp199), die of it. A plate
relights at half its reserve (REAPPEAR), a quarter of a battery at `--reserve 0.5`, so a walk to a plate just relit may
bring back little more than it costs a slow robot: a guess from the totals, for the films to check. Nor does the clock
save the deaths asleep, 30 against 22 and at the real speed 9 and 9, though exp202 found that the plate lain on would
have relit in time in 12 of c38e10's 17; and knowing every plate and every clock, 4 nominal robots die asleep where 3
of them, knowing only the plates, live. What neither finding the plates nor their clocks can save is 41 deaths, 34 of
them slow robots and 25 of those at the robust world's clip, half the parquet speed.

**Decision** (by the plan's). No learned clock: 66 less 75 is −9, short of the 10 the plan asked. Films of ko's deaths
(queued at 00:36 on 23.12 by `/tmp/x113/q206f.sh`: pc1's tasks 388 to 405, pueue reusing the ids of film203's tasks
removed from pc1, to `runs/film206`): the 9 outside the three arenas at gain 0.50, the 4 nominal asleep and 5 robust
astray where k1 lives, each up to its death (+20 s), and c38e20 knowing every plate in the same 9 arena-worlds, as
long. They show what kills a robot that knows every plate and its clock at the real speed, and what the clock changes
for the 5 robust. The 25 at gain 0.50 are the slow robots' pace (exp186, exp187), not the clock: to the report, with
the question whether a robot at half the parquet speed is one to plan for.

**Addition: the films** (all 18 ended by 00:47 on 23.12; written at 00:52; `/tmp/x113/meals206.py`,
`/tmp/x113/rise206.py` and `/tmp/x113/ends206.py`, drawn by `/tmp/x113/fig206f.py`). In the 9 arena-worlds ko walked
to 184 meals of a mean 0.292 of a battery, k1 to 151 of 0.326; a plate relights at 0.25 and holds 0.5 at most, and
ko's meals pile up just above the relight. Within 5 s of a charge stopping ko got up for a plate held lit 52 times
against k1's 29, and for the frontier about as often (74 and 72): knowing the clock, it walks to a plate as soon as
it relights, for a quarter of a battery. In the longest film (8 robust, seed 2000108) ko ate 52 meals against 41,
walked 348 m against 223 m and died at 13489 s; in 8 of the 9 ko died with more in the plates than k1's plates held
at that moment. All 4 nominal deaths end with the last walk: ko got up with 0.28 to 0.34 of a battery, every plate
held dark, lay down at the plate it walked to with 0.06 to 0.17 and died 8 to 90 s before that plate relit. The last
walk's test asks only that the battery last the walk with less than 0.20 to spare (exp201); under the memory's clock,
the world's longest dark time, the plate walked to was lit on arrival in 23 of 25 (exp198), but under the true clock
the walk goes to a plate that relights too late. Every plate dark at once is what eating each as it relights leaves.
For scale, c38e20 not knowing the plates (film203's 19 films, other arena-worlds) got up for a plate held lit as a
charge stopped only 6 times, but its meals were small too: a mean 0.320, 20 of 181 at 0.45 or more. It comes back
from exploring as its battery runs down, to the nearest plate held lit, refilled to about two thirds of its store.

![exp206's films: the meals walked to by size, and what the robot got up for within 5 s of a charge stopping, for ko
and k1 in the same 9 arena-worlds and c38e20 at k0 for scale](images/exp206-films.png)

**Lessons.** The guess holds. Knowing the clock, the teacher eats each plate as soon as it relights, a quarter of a
battery for each walk of about 8 m, and keeps every plate near empty. The last walk, made for the memory's long clock,
takes it under the true clock to a plate that relights too late. A clock could pay only with a rule that lets a plate
fill before the walk to it (not tried). The teacher's own meals are small too, 0.32 of a plate's 0.5: walking to
fuller plates is a harvesting mend, not the exploring one this work is after.

**Decision.** No run now. Fuller meals goes to the report as an idea, with the question whether to spend runs on
harvesting while the exploring mend waits on the Tags session.

## 207. c38e20's pupil trained by the loop (2026-12-23, done: 54 deaths to 59; the stuck deaths were seeds', exp208)

**Question.** exp204's pupils of c38e20, the first trained fused (issue 61), die stuck 9, 20 and 9 times in the eight
flats, while each of the nine pupils trained by the loop before died stuck 1 to 6 times. Is the fused training to
blame, or the teacher (its last walk, or its pan with the recipe Ut)? The pupil of the same teacher by the same recipe,
trained by the loop, tells them apart.

**Expected** (written at 01:10 on 23.12, before any run):

- The loop's seeds die stuck at most 6 times a seed on average: 30 %.
- Averaged over the seeds, the loop's pupil dies fewer times than exp204's fused one (64.7): 65 %.
- Averaged, it dies fewer times than c38's pupil (59.3, exp195): 30 %.
- It dies asleep at most 19 times a seed on average (c38e20 15, c38's pupil 23.7, exp204's 22.3): 25 %.
- No seed's energy is below c38e20's by more than twice the error: 45 %.

**Decision** (set now). If the loop's seeds die stuck at most 6 times a seed on average, the fused training is to
blame: issue 61 is reopened, pupils are trained by the loop until it is mended, and exp204's rule judges this pupil
(averaged, fewer deaths than c38's pupil and no seed's energy below c38e20's by more than twice the error: the next
pupil mend is exp191's input, whether the robot was charging at the last decision; else films of where it dies and
c38e20 lives). Else the teacher makes the stuck deaths: films (`pc/pupil_films.sh`) of the stuck and asleep deaths
where c38e20 lives, from both pupils, before the next pupil.

**Queued** (01:11 on 23.12, commit 6e24479): `EXP=exp207 S=SEED P=4 FLATS="1 3 4 5 2 6 7 9" pc/pupil.sh pc2 ""
MIFOD5KG35B50L05Z60U4Pnc38e20` for seeds 1 to 3, exp204's commands less `FUSED=1` (their dry runs differ only by
`--fused-rnn --torch-threads 1`): pc2 tasks 3760 to 3795, twelve a seed (distil, graft, the two fits and the deaths in
the eight flats), to `runs/exp207-*`, `runs/fit207-*` and `runs/exp207d`. Analysis: `FETCH=1 PNG=1 bash
/tmp/x113/an207.sh` (each seed against c38e20, exp204's fused pupil and exp195's c38 pupil of its number, then the
seeds as one, and the kinds a seed; the figure by `/tmp/x113/fig204.py` with exp207's group).

**Actual** (the last run, pc2's 3795, ended at 03:16 on 23.12, all 36 tasks a success; `FETCH=1 PNG=1 bash
/tmp/x113/an207.sh`, the figure by `/tmp/x113/fig204.py` with exp207's group): 5 of 5. The fused training is to blame.
Trained by the loop, c38e20's pupil dies stuck 4, 2 and 6 times in the eight flats (4.0 a seed), as the nine loop
pupils before it did, where exp204's fused ones died stuck 9, 20 and 9 times. Its seeds die 52, 53 and 57 times
(robust 41, 39 and 41, nominal 11, 14 and 16), 54.0 on average, against the fused pupils' 64.7, c38's pupil's 59.3
(exp195) and their teacher's 51 (42 and 9). Paired by arena with c38e20, each seed dies +1 ± 6.6, +2 ± 7.1 and +6 ±
7.2 times (fused +17 ± 7.1, +13 ± 8.1 and +11 ± 7.3; c38's pupil +7 ± 6.7, +7 ± 7.0 and +11 ± 7.8) and gathers
−0.052 ± 0.105, +0.016 ± 0.113 and −0.085 ± 0.117 of energy over both worlds (−0.040 ± 0.092 as one; fused −0.219 ±
0.091, c38's pupil −0.095 ± 0.093). Not slow (robust at forward gain 0.7 and above, and nominal) it dies 24, 25 and 30
times (+6 ± 4.9, +7 ± 5.7 and +12 ± 5.8 paired; energy −0.093 ± 0.091 as one) against its teacher's 18, the fused
pupils' 35, 37 and 30 and c38's pupil's 28, 28 and 31; in the slow arenas (robust below 0.7) it dies less than its
teacher, 27.7 times a seed against 33. The distils by the loop took 1 h 42 min (01:11 to 02:53, three at once on pc2).
Between exp204's commit (66f6405) and this one (6e24479) only the teacher's `--know-relight` oracle (off here; the same
bits checked in exp206) and `pc/teacher.sh` changed, and the dry runs differ only by `--fused-rnn --torch-threads 1`.

By kind, a seed dies asleep 18.3 times on average (21, 18 and 16; the fused 22.3, c38's pupil 23.7, the teachers c38
28 and c38e20 15), stuck 4.0 (the fused 12.7, c38's pupil 4.0; the teachers 2 and 1), astray 29.0 (27.7 and 29.7; 33
and 32) and out of reach 2.7 (2.0 and 2.0; 0 and 3). Of the stuck deaths a run (`/tmp/x113/stuck207.py`), 0.3 came
within 0.15 m of the lit plate the robot made for as it died (the fused 3.7), none from 0.15 to 1 m (3.3), 2.0 at 1 m
and more (3.0) and 1.7 holding none lit (2.7): the fused pupils' excess died touching beside a lit plate it made for,
without lying down on it. Nothing before the deaths told the two trainings apart: the fits' share of the awake
decisions with every command within 0.1 of the teacher's (the loop's 0.746 to 0.820, the fused 0.750 to 0.806), the
distils' best tests (10.17, 10.21 and 9.82 against 10.06, 10.01 and 10.43) and the touching over whole lives
(`/tmp/x113/touch207.py`: 15.0 to 15.4 % of the awake time and 11.3 blows an hour, against 15.2 to 15.6 % and 10.9 to
11.5).

![exp207: deaths in the pupils' eight flats by kind, each pupil seed a bar, the stuck ones numbered: U4Pn's pupils
(exp191, U and Ut, trained by the loop), c38's (exp195, the loop), c38e20's (exp204, fused, and exp207, the loop) and
the teachers c38 and c38e20](images/exp207-kinds.png)

- The loop's seeds die stuck at most 6 times a seed on average: ✓ (4.0: 4, 2 and 6).
- Averaged over the seeds, the loop's pupil dies fewer times than exp204's fused one (64.7): ✓ (54.0).
- Averaged, it dies fewer times than c38's pupil (59.3, exp195): ✓ (54.0).
- It dies asleep at most 19 times a seed on average: ✓ (18.3: 21, 18 and 16).
- No seed's energy is below c38e20's by more than twice the error: ✓ (the lowest, seed 3's, −0.085 ± 0.117).

**Lessons.** The fused training, not the teacher, made exp204's stuck deaths: with the same teacher, recipe, seeds and
flats, the pupils trained by the loop die stuck as rarely as every loop pupil before them. Of the fifteen pupils so far
the twelve trained by the loop died stuck 1 to 6 times each and the three trained fused 9 to 20 (were they alike, 1
chance in 455; within this experiment's pairs of seeds, 1 in 20). Why is not known: the two compute the same function,
their losses agreed within 1.5e-7 over 12 Adam steps, and distil follows no clock. So a change to the training is
judged by its pupils' deaths, as any pupil is: the loss over a few steps, the fits, the tests and the touching over
whole lives all passed this one. Second, exp204's other lesson, that the last walk does not pass to the pupil, was the
fused training's too: by the loop the pupil dies asleep 18.3 times a seed, its three seeds below all three of c38's
pupil's (16 to 21 against 23 to 24), though above its teacher's 15. This pupil copies its teacher the closest yet (+3
deaths a seed paired, energy −0.040 ± 0.092); what it still loses is in the arenas that are not slow (26.3 deaths a
seed against 18), asleep and stuck most (11.7 and 3.0 a seed against 8 and 0).

**Decision.** By the plan: issue 61 is reopened, `FUSED=1` is not used until it is mended (Computing-on-PCs and
`pc/pupil.sh` say so), and pupils are trained by the loop. exp204's rule judges this pupil: it dies fewer times than
c38's pupil (54.0 against 59.3) and no seed's energy is below c38e20's by more than twice the error, so the pupil keeps
the last walk, and the next pupil mend is exp191's input, whether the robot was charging at the last decision, on
c38e20. It is not queued now: the block stops here to think (the user at 22:13 on 22.12), and the teacher's own 51
deaths in these flats weigh more than the 3 its pupil adds.

**Addition** (24.12, exp208): the fused training was not to blame after all. Three more seeds each (4 to 6) die stuck
5, 6 and 7 times fused and 7, 13 and 4 by the loop, and over six seeds the gap is p 0.085. On the same data the fused
kernel trains like the loop (issue 61). exp204's three were bad seeds, so its lesson that the last walk does not pass
to the pupil does not hold either, and this experiment's Decision about `FUSED=1` is withdrawn.

## 208. Is the fused training to blame, or the seeds? (2026-12-24, done: the seeds; FUSED comes back)

**Question.** exp207 blamed the fused training (issue 61) for exp204's stuck deaths: with the same teacher and seeds,
its three pupils died stuck 9, 20 and 9 times against the loop's 4, 2 and 6. But a test on the Mac (issue 61's comment
of 24.12) found the fused kernel trains like the loop. From the same start and on the same data (exp207 s1's rounds 0
and 1), its weights land within 0.006 of the loop's on average, against 0.18 for the loop with another shuffle of the
batches, and the fit is the same. One torch thread or six gives the same bits. The real distils part only because
the episodes, driven by nets a rounding apart, part ways from round 1 on, as another seed's would. Taken alone, three
seeds against three is 1 chance in 20. Do three more seeds of each tell whether the fused training makes pupils die
stuck, or whether exp204 drew bad seeds?

**Expected** (written at 02:30 on 24.12, before any run):

- The loop's seeds 4 to 6 each die stuck at most 6 times: 65 %.
- The fused seeds 4 to 6 die stuck more often on average than the loop's: 50 %.
- Over seeds 1 to 6 the fused pupils die stuck more than the loop's, one-sided Mann-Whitney p below 0.05: 25 %.
- Averaged over seeds 4 to 6, the fused pupils die at least 5 times more than the loop's: 35 %.

**Decision** (set now). If over seeds 1 to 6 the fused pupils die stuck more, one-sided Mann-Whitney p below 0.05, the
fused training is to blame after all and it stays off. The next step then compares the two trainings' commands at
the decisions by a plate over several rounds on the same data. Otherwise exp204 drew bad seeds: `FUSED=1` comes back
(about an hour off a distil), issue 61 is closed, and exp207's Lessons are amended. Either way, a pupil is judged by
three seeds or more.

**Queued** (02:30 on 24.12, commit 7751973): `EXP=exp208 S=SEED P=4 FLATS="1 3 4 5 2 6 7 9" pc/pupil.sh pc2 ""
MIFOD5KG35B50L05Z60U4Pnc38e20` (the loop) and the same with `EXP=exp208f FUSED=1`, for seeds 4 to 6, exp207's
commands but for the seed. The runs go to pc2 (both arms there at once), to `runs/exp208-*`, `runs/exp208f-*`,
`runs/fit208*` and `runs/exp208d`, `runs/exp208fd`. Analysis: the stuck deaths a seed, as `/tmp/x113/an207.sh`, with
exp204 and exp207 for seeds 1 to 3.

**Actual** (the last run, pc2's 3851, ended at 10:35 on 24.12, all 72 tasks a success; pc2 slept from about 05:00 to
10:30 with it running and went on; `FETCH=1 PNG=1 bash /tmp/x114/an208.sh`): 0 of 4. exp204 drew bad seeds. On seeds 4
to 6 the fused pupils die stuck 5, 6 and 7 times and the loop's 7, 13 and 4. The fused pupils die 57, 61 and 52 times
(56.7) and the loop's 49, 67 and 57 (57.7). Over seeds 1 to 6 the fused pupils die stuck 9.3 times a seed (9, 20, 9, 5,
6 and 7) and the loop's 6.0 (4, 2, 6, 7, 13 and 4), one-sided Mann-Whitney p 0.085. All their deaths come to 60.7
against 55.8, p 0.098. Paired by arena with c38e20 over both worlds, the six fused seeds as one gather −0.090 ± 0.084
of energy and the six loop seeds −0.053 ± 0.084; on seeds 4 to 6 alone, fused +0.039 ± 0.091 and loop −0.066 ± 0.088.
The distils' best tests are alike (fused 9.93, 9.78 and 10.08; loop 10.15, 9.93 and 10.09). The fused distils took 62
to 64 minutes, 22 to 24 of them training, against the loop's 108 to 110 and 68 to 69, six at once on pc2.

![exp208: stuck deaths and all deaths a seed in the pupils' eight flats, c38e20's pupil trained by the loop and fused;
seeds 1 to 3 from exp207 (loop) and exp204 (fused), seeds 4 to 6 from exp208](images/exp208-stuck.png)

- The loop's seeds 4 to 6 each die stuck at most 6 times: ✗ (7, 13 and 4).
- The fused seeds 4 to 6 die stuck more often on average than the loop's: ✗ (6.0 against 8.0).
- Over seeds 1 to 6 the fused pupils die stuck more than the loop's, one-sided Mann-Whitney p below 0.05: ✗ (0.085).
- Averaged over seeds 4 to 6, the fused pupils die at least 5 times more than the loop's: ✗ (1.0 fewer).

**Lessons.** Three seeds against three blamed the fused training wrongly. Two things led there. First, a pupil's seed
counts for much: one recipe, teacher and trainer gives 2 to 13 stuck deaths and 49 to 67 deaths in all. Second, the
"1 in 455" count pooled pupils of other teachers as if they were alike. The test on the same data (issue 61) asked
the right question, whether the kernel trains differently, and it does not: the fused path is another seed, and much
closer to the loop than another seed is. So a pupil is judged by its seeds' spread, not by three of them, and a cheap
test of the mechanism comes before a costly experiment.

**Decision.** By the plan: `FUSED=1` comes back (`pc/pupil.sh` and distil's help say so), issue 61 is closed, exp207
gets an Addition, and pupils are judged by three seeds or more. Next pupils are trained fused, which saves about 45
minutes of a distil on pc2.

## 209. The pupil that senses whether it was charging at the last decision (2026-12-24, done: no change; not joined)

**Question.** exp191 left the pupil's late get-ups: as a charge stops, the teacher gets up at once, but its pupil
lies on for about 1000 s 0.3 to 1.5 times an episode (c38e20's fused pupils, exp204 and exp208: 0.486 an episode
over their twelve fits). The teacher tells the stop by its own state, whether it was charging at the last decision
(`fast_reflex.teach`'s state[10]); the pupil senses only whether it charges now, and its memory does not learn the
step. c38e20's fused pupils die 60.7 times a seed in the eight flats, 22.2 of them asleep, against the teacher's 51
and 10. Does a pupil that also senses whether it was charging at the last decision (`--sense-charged 2`, a last
input after the charge since lying down, grown in with zero weights) get up at once, and die less?

**Seen before this plan** (10:50 on 24.12): exp204's and exp208's Actuals and fits (late get-ups a seed: fused 0.12 to
0.97 a fit, loop 0.09 to 1.53), and a smoke of the new tag (two rounds, a graft, four arenas): no run of this plan.

**Expected** (written at 10:50 on 24.12, before any run):

- Over its twelve fits, the new pupil's late get-ups as a charge stops fall below half of the fused Ut pupils'
  (0.243 an episode or fewer): 45 %.
- Averaged over its six seeds, it dies asleep fewer times than the fused Ut pupils (22.2): 65 %; 17 or fewer: 30 %.
- Averaged over its six seeds, it dies fewer times than the fused Ut pupils (60.7): 65 %.
- Its six seeds die fewer times than Ut's twelve (exp204, exp207, exp208, both trainers; 58.25 on average),
  one-sided Mann-Whitney p below 0.1: 30 %.
- Paired by arena with c38e20 over both worlds, its six seeds as one gather no less energy than c38e20 by more than
  twice the error: 80 %.

**Decision** (set now). If the new pupil's seeds die fewer times than Ut's twelve (one-sided Mann-Whitney p below
0.1) and its energy is not below c38e20's by more than twice the error, the input joins the pupil's recipe
(`pc/pupil.sh`'s default tag becomes Utc). If its late get-ups fell below half but its deaths did not, the late
get-ups were not what kills: films of its asleep deaths where c38e20 lives come next. If they did not fall, the pupil
does not learn the input: the fits' decisions at a stop are compared with the teacher's before any other pupil mend.

**Queued** (10:54 on 24.12, commit 616f54c): `EXP=exp209 S=SEED P=4 TAGS=Utc FUSED=1 FLATS="1 3 4 5 2 6 7 9" pc/pupil.sh
pc2 "" MIFOD5KG35B50L05Z60U4Pnc38e20` for seeds 1 to 6, exp204's and exp208f's commands but for the tag: pc2 tasks 3868
to 3939 (pc1 is asleep), to `runs/exp209-*`, `runs/fit209-*` and `runs/exp209d`. Analysis: as exp208's
(`/tmp/x114/an208.sh`), each seed against the fused Ut seed of its number and c38e20, and the fits' late get-ups.

**Actual** (pc2 idle at 13:00 on 24.12, all 72 tasks a success; `FETCH=1 PNG=1 bash /tmp/x115/an209.sh`): 3 of 5
items (one of them a tie), and by the rule the input does not join. The pupil does not use it: its late get-ups as a
charge stops are 0.554 an episode over its twelve fits (0.16 to 1.12), against the fused Ut pupils' 0.486 and the
loop's 0.528 (one-sided Mann-Whitney against the fused, p 0.78). Its six seeds die 50, 58, 59, 50, 57 and 75 times
(58.2), Ut's twelve 58.25 on average (p 0.43), the fused six 60.7 (p 0.17). Asleep it dies 22.0 times a seed against
22.2. Paired by arena with c38e20 over both worlds, the six seeds as one gather −0.034 ± 0.084 of energy (the fused
Ut six −0.090 ± 0.084); not slow, they die 166 times against Ut's 178, more asleep (86 against 78) and fewer stuck (30
against 41) and astray (47 against 56).

![exp209: deaths and asleep deaths a seed in the eight flats, c38e20's pupil Ut by the loop and fused and Utc (fused,
sensing whether it was charging at the last decision); right: the late get-ups as a charge stops in each
fit](images/exp209-seeds.png)

- Over its twelve fits, the new pupil's late get-ups fall below half of the fused Ut pupils': ✗ (0.554 against 0.486).
- Averaged over its six seeds, it dies asleep fewer times than the fused Ut pupils: ✓ (22.0 against 22.2, a tie); 17
  or fewer: ✗.
- Averaged over its six seeds, it dies fewer times than the fused Ut pupils: ✓ (58.2 against 60.7, p 0.17).
- Its six seeds die fewer times than Ut's twelve, one-sided Mann-Whitney p below 0.1: ✗ (p 0.43).
- Paired by arena with c38e20, its six seeds as one gather no less energy than c38e20 by more than twice the error: ✓
  (−0.034 ± 0.084).

**Lessons.** Sensing the step did not teach the pupil to get up at once. Its late get-ups are rare: in the fits it
gets up at once at 99 % of the stops (about 57 an episode), and the 0.5 an episode left lie on for 800 to 1200 s each.
An input that tells every stop cannot mend what goes wrong at 1 % of them unless those stops differ in something the
pupil learns from: what is it at those stops that the pupil reads otherwise?

**Decision.** By the plan: the input does not join (`pc/pupil.sh` keeps Ut, the Utc tag stays for the record). The
next pupil step is to compare the fits' decisions at a stop with the teacher's: the stops the pupil sleeps through
against those it gets up at, what it senses at each.

## 210. What the pupil reads at the stops it sleeps through (2026-12-24, done: the teacher's call is the odd one)

**Why.** exp209's input did not lower the late get-ups as a charge stops (0.554 an episode against 0.486): the pupil
gets up at once at 99 % of the teacher's calls there, and the 1 % it lies on through cost 800 to 1200 s each. The
teacher calls to get up only at the stop's own decision: at the next it is waiting (`fast_reflex.teach`: `stopped`
holds one decision, and with the battery above `--teach-wait` 0.3 and a charge since lying down it says lie on). So
one missed decision costs a whole wait. What sets those calls apart?

**How.** `spider.distil_fit --stops FILE` (repo 9c54290) saves each of the teacher's calls to get up as a charge
stops while the pupil drives: the inputs and both commands at the call and the decision before, how many decisions
the pupil lay on after it, and the inputs where it got up at last. On pc2, for exp209's six Utc pupils and the six
fused Ut pupils (exp204 s1 to s3, exp208f s4 to s6), each in both worlds, 128 episodes of 6 h (four times the fits'):
`runs/stops210/{Utc,Ut}-s<seed>-r<0|1>.npz`, logs `runs/stops210/*.txt`. Analysis: `/tmp/x115/an210.py` (a copy in
the session files): late against at-once calls, each input's AUC, the pupil's sleep output at the late calls, what
changed when it got up. A smoke run on the Mac (Utc s2, 8 robust episodes of 4000 s) gave 5 late calls of 110; in all
5 the memory held lit a plate within 1 m (the way 0.1 m: the plate it lay on, just off its centre, which the memory
had not yet marked dark), and it got up as the battery fell to about 0.28. The Expected below is written knowing that.

**Expected.**

- In both pupils, an input alone sets the late calls apart with AUC at least 0.8 or at most 0.2: 70 %.
- That input is the plate held lit within 1 m (near 1 m) or its distance: 60 %.
- Of the late calls, at least half have the plate held lit within 0.4 m (`NEAR_DOCK`): 60 %.
- Of the late calls, at least half end with the battery within 0.05 of 0.3 (the teacher's wait ends): 45 %.
- The pupil's sleep output at the late calls is near the boundary (within 0.5 of 0) in at least half: 25 %.
- Utc and Ut late a call within twice the error of each other: 80 %.

**Decision.** If the late calls are the plate held lit within reach (the robot lies just off it as it stops), the
teacher's own call is the oddity: it gets up to walk 0.1 m to a plate that has just stopped charging it. Then mend the
teacher (at a stop, a plate held lit within `NEAR_DOCK` is the one it lay on: treat it as dark) and check its deaths
first (exp149's rule against c38e20). If no input sets them apart and the output is near the boundary, weigh the stop
decisions more in distil's loss (like `--plate-weight`). Else films of three late calls.

**Actual** (pc2 3940-3963, all a success, 14:49; `runs/stops210`; `an210.py` and `probe210.py` in the session
files): 4 of 6. Of about 91,000 calls in each pupil, Utc lay on late through 795 (0.0087), Ut through 752 (0.0083),
a median 515 s each; none died lying. One input sets them apart: the plate shown within 1 m (AUC 0.999 Utc, 0.975 Ut).
At every late call of Utc (95 % of Ut's) the plate shown is 0.10 to 0.12 m away: the very plate it lies on, just past
`ON_PLATE` (0.1 m) but within the charging pad (0.15 m), where it has just charged. Of the 938 (Utc) and 848 (Ut)
calls with a plate that near, the pupil lies on through 85 %; of the others, through 1 (Utc) and 36 (Ut). It gets up
at last as the senses show another plate (3 m away a median), with the battery at 0.73, not at the wait's 0.3.

A probe of 16 robust episodes (`probe210.py`, Utc s2: 10 late of 260) shows the memory at the stop: it holds the plate
dark at once (`until` 1200 s on), as `--dark-when-emptied` should. But the plate is still shown: with no frontier left
(frontier sensed at 4 % of the late calls, 12 % of the others), `--dark-idle` shows the plates held dark at any
battery, the nearest first (experiment 149: fed with nothing left to find, go back to a plate and wait there). The
teacher reads a plate 0.1 to 0.12 m off as not under it, so it calls to get up and step those centimetres onto the dark
plate it lies on, there to lie down and wait for the relight by the same rule. The pupil just lies on and waits. So
these late get-ups are not the pupil's misses: the teacher's call is the odd one, and it costs nothing either way (a
step of a few seconds). The "late get-ups" line of the fits has counted them since exp131.

![exp210: the teacher's calls to get up as a charge stops while the pupil drives, the late ones against those it got
up at at once: the battery and the plate's distance shown at the call, and the pupil's sleep output at the late
ones](images/exp210-stops.png)

- An input alone sets the late calls apart with AUC at least 0.8 or at most 0.2, in both pupils: ✓ (the plate within
  1 m, 0.999 and 0.975).
- That input is the plate within 1 m or its distance: ✓.
- Of the late calls, at least half have the plate shown within 0.4 m: ✓ (100 % and 95 %).
- Of the late calls, at least half end with the battery within 0.05 of 0.3: ✗ (4.5 % and 6.4 %).
- The pupil's sleep output at the late calls is within 0.5 of 0 in at least half: ✗ (29 %).
- Utc and Ut late a call within twice the error of each other: ✓ (0.0087 and 0.0083, error about 0.0003 each).

**Lessons.** The plan took the plate for one held lit; it is held dark and shown by `--dark-idle`. A rare
disagreement with the teacher is worth reading at the memory before mending the pupil: exp209's input aimed at a
miss that was not one. The pupil copies the teacher's stops well; its extra deaths (58 against 51, asleep 22 against
10) come from elsewhere.

**Decision.** No teacher mend for this (it costs nothing). `distil_fit --events` gets the calls to get up as a charge
stops with the plate shown within the pad split from the rest (line "as a charge stops, its plate shown", commit
0c0df10; on 8 episodes of Utc s2 the plain line keeps no late call), so the fits' line counts the real misses. The next
pupil step: where the pupil dies asleep and c38e20 lives (the same arenas), what it does otherwise before it lies
down (where, with what battery and which plates known).

## Experiment 211: where the pupil dies asleep and c38e20 lives (done: it knows fewer plates)

*Planned at 15:47 on 24.12, before looking at the rows.* No new runs: the deaths already written. Twelve seeds of
c38e20's Ut pupil (runs/exp204d and exp207d seeds 1-3, exp208fd and exp208d seeds 4-6; eight flats 1 3 4 5 2 6 7 9,
k0) against c38e20 (runs/exp201, the same flats and arenas). The pupil dies asleep 22 times a seed, the teacher 10
(exp207, exp208). Take each of the pupil's asleep deaths in an arena and world where c38e20 lives and read from its
deaths.tsv and plates.tsv row: where it lay down for the last time (`slept_plate`, `slept_lit`), its battery at the
last wake, how many plates it knew as it died (`known_at` at most `lived`), whether its map still held a frontier
(`frontier` finite), and whether a plate lit at its last wake was within its reach by the true way.

**Expected.**

1. Of those deaths, at least 60 % lay down on a dark plate (within 0.15 m): 65 %.
2. At least half still had a frontier: 45 %.
3. At least half knew fewer than four plates: 50 %.
4. At least 30 % had a lit plate within reach at the last wake: 40 %.

**Decision.** If items 2 and 3 hold (it lies down hungry where the teacher would explore, its U4 rule), weight those
decisions in the distil loss, as `--plate-weight` and `--dock-weight` do for others. If item 4 holds, the same for
the calls to get up for a lit plate. Else films of four such arenas, both drivers (pc/pupil_films.sh).

**Films (planned at 15:48, after the rows; queued before any film was seen).** The rows (below, in the Actual) left
the decision to the films. The four arenas where the most seeds die so: flat 5 robust 2000147 (7 of 12 seeds) and
flat 6 robust 2000122 (6) by seed 1 (exp204), flat 6 nominal 2000127 (6) and flat 9 nominal 2000127 (5) by seed 2,
3200 s each, and c38e20 in the same four, pc2 to runs/film211 (`pc/pupil_films.sh`, `pc/teacher.sh films`). Expected:
in at least 3 of 4 the two lives part first where the pupil lies down and c38e20 stays up or walks on: 55 %.

**Actual** (15:54 on 24.12). The pupil dies asleep 251 times in the twelve seeds (20.9 a seed), 139 of them where
c38e20 lives (11.6 a seed; 86 arenas, 60 % robust). The films (pc2 3964-3971) die as the rows do (2908, 2069, 1154 and
692 s); c38e20 lives all 3200 s in the four.

![exp211](images/exp211-explore.png)

1. Lay down on a dark plate: 135 of 139 (97 %; 3 lit, 1 off any plate). ✓
2. A frontier left: 63 (45 %). ✗
3. Fewer than four plates known: 70 (50 %). ✓
4. A plate lit at the last wake within reach by the true way: 111 (80 %; the way 5.4 m median, reach 22.5 m). ✓ But
   its memory held no plate lit as it died in 134 of 139: the pupil did not know of one, so the teacher would not get
   up for it either.
5. Films: the lives part first where the pupil lies down: ✗. They part within 4-17 s, both awake exploring (small
   differences grow), long before any death.

The deaths are one story: woken on its dark plate at 0.30 (quartiles 0.26-0.33) by the wait, it walks about 6.5 m in
a minute to the plate its memory expects to relight soonest (the last walk) and lies down there; that one has not
relit in time, it dies lying 230 s later. Early in life: 1362 s median, 4 meals.

The figure's left shows why it runs out of plates to walk to: as it died the pupil knew fewer plates than c38e20 had
found in the same arena by then in 94 of the 139, as many in 45, more in none (median 3 vs 4). The films show where:
in three of the four the pupil's exploring spell that would find the next plate comes back empty (16.9 m walked,
touching in 56 of 170 decisions; 17.7 m, 18 of 115; 28.7 m, 47 of 226) where c38e20's finds it. In flat 5's arena
c38e20 goes on to know 10 plates, the pupil 4. In the fourth (flat 6, nominal 2000127) both know the four plates; the
pupil got up for the last walk 12 s sooner (0.299, c38e20 0.31), its memory then picked another plate, which relit
too late. That is chance, not a skill.

**Lessons.** The pupil's deaths asleep are deaths exploring: it lies down to die on a dark plate because it found too
few plates, not because it lies down where the teacher would not. The rows' items were the wrong cut: the known plates
should be paired with the teacher's in the same arena from the start.

**Decision.** By the plan, item 4 would weight the calls to get up for a lit plate, but those calls are not there (the
memory knew no lit plate). The films' finding leads: mend the pupil's exploring. First measure it where the fits can:
`distil_fit` counts each driver's spells exploring (got up aiming at the frontier), the plates found in them and the
touching, so a mend can be judged on the training world before the deaths.

## Experiment 212: does the pupil explore worse on the training world? (2026-12-24, done: no, it explores as well)

**Why.** exp211 found the pupil dies asleep because it knows fewer plates than c38e20 in the same arena: its spells
exploring come back empty where the teacher's find a plate. A mend (a loss weight on exploring decisions, say) needs a
measure on the training world that the fits can give before any deaths run.

**How.** `spider.distil_fit --events` (repo 475a5cd) now counts each driver's spells exploring (awake, no plate
shown, a frontier left): how many an episode, how long, the share that found a plate (the memory's true count grew by
the decision after it, not the input capped at 4) and the plates known as the episode ends. Touching is left out: the
films showed it, but a count over the spell can come later if the share found differs. On pc2, the six fused Ut
pupils (exp204 s1 to s3, exp208f s4 to s6), each in both worlds, 128 episodes of 6 h, as exp210:
`runs/explore212/Ut-s<seed>-r<0|1>.txt`. The teacher's rows are the same in all six (it drives; seed 7). A smoke run
on the Mac (exp204 s1, 8 robust episodes of 4000 s) gave the teacher 10.4 spells, 60 s, a plate in 0.265, 6.25 known
at the end; the pupil 10.6, 66 s, 0.235, 6.25. The Expected below is written knowing that.

**Expected.**

1. The share of spells that find a plate is lower with the pupil driving than with the teacher, in the mean of the 12
   fits: 60 %.
2. The pupil knows fewer plates at the end than the teacher in at least 8 of the 12: 50 %.
3. The pupil's spells are longer than the teacher's in the mean: 55 %.
4. The share found is lower by at least 0.03 in the mean: 35 %.

**Decision.** If items 1 and 2 hold, the gap shows on the training world: mend it (exploring decisions weighted in
distil's loss, judged by this measure and then by deaths). If not, the fits' world hides it: pair the known plates
with the teacher's in the deaths' rows of the same arenas from the start (exp211's lesson) and look for the mend there.

**Actual** (pc2 3972-3983, all a success, 16:20; `runs/explore212`; `an212.py` in the session files): 1 of 4.

![Spells exploring by driver](images/exp212-spells.png)

| Mean of the 12 fits | Teacher drives | Pupil drives | Pupil less teacher |
|---|---|---|---|
| Spells an episode | 10.16 | 9.90 | -0.26 +- 0.12 |
| Seconds a spell | 56.0 | 57.8 | +1.75 +- 0.43 |
| Share that found a plate | 0.253 | 0.256 | +0.004 +- 0.003 |
| Plates found an episode | 5.29 | 5.29 | +0.003 +- 0.015 |
| Plates known at the end | 5.54 | 5.56 | +0.018 +- 0.007 |

1. ✗ The share found is not lower: 0.256 against 0.253, lower in 3 of 12.
2. ✗ The pupil knows fewer plates at the end in 2 of 12, not 8.
3. ✓ Its spells are longer, by 1.75 s (0 of 12 shorter).
4. ✗ Not lower by 0.03.

**Lessons.** On the training world (the same nine flats, 6 h episodes) the pupil explores as its teacher does: as
many plates found, in as many spells, each a little longer. Its deaths there are no worse either (86 against the
teacher's 90 over the 12 fits' 1536 lives each). exp211's gap is rare: 139 lives of about 12 000 (12 seeds of about
1000 arenas), about 1 %, and a mean over every spell cannot see it. A measure for an exploring mend must look at those
lives, not at the mean.

**Decision.** By the plan: pair the known plates with the teacher's in the deaths' runs of the same arenas from the
start (plates.tsv's known_at, every arena, not only the deaths), to see when and in which flats the pupil falls behind.

## Experiment 213: when does the pupil fall behind in plates known? (2026-12-24, done: early, and behind kills both)

**Why.** exp211 found the pupil knew fewer plates than c38e20 in 94 of the 139 lives where it dies asleep and the
teacher lives; exp212 found no gap in the mean of the training world. Those 139 were chosen by the death itself, so
the gap may be a skill the pupil lacks in a few places or just chance in a chaotic world, seen only where it kills.

**How.** No new runs: the deaths' runs already hold each plate's `known_at` (plates.tsv). Pair the 12 Ut seeds
(exp204d s1-3, exp207d s1-3, exp208d s4-6, exp208fd s4-6; flats 1 3 4 5 2 6 7 9, k0) with c38e20 (exp201) arena by
arena: the plates known by 300, 900, 1800 and 3600 s (a dead robot keeps what it knew), the share of pairs where the
pupil knows fewer and more, by flat; and whether being behind at 1800 s goes with dying where the teacher lives.
Script `/tmp/x117/an213.py` (a copy in the session files).

**Expected.**

1. At 1800 s, the pupil knows fewer in more pairs than it knows more: 55 %.
2. The excess (fewer less more) is at least 2 % of the pairs at some time up to 3600 s: 40 %.
3. Of the pupil's deaths asleep where c38e20 lives, at least half were behind already at 1800 s: 45 %.
4. One flat holds at least 40 % of the excess at 1800 s: 35 %.
5. Behind at 1800 s, the pupil dies where the teacher lives at least twice as often as when not behind: 55 %.

**Decision.** If items 1 and 2 hold: the gap is a skill; take the flat and time where it opens (item 4) and film the
first spell where the pupil falls behind, to see the decision that differs. If not: exp211's gap is chosen by the
deaths (chaos); the deaths asleep need another mend than exploring.

**Actual** (16:30; `an213.py` and its output in the session files): 3 of 5. 12 288 pairs (12 seeds, 8 flats, 128
arenas). A robot dead before a time knows less by then, so the figure and the items 3 and 5 count only the pairs where
both robots are still alive then.

![Behind in plates known](images/exp213-behind.png)

| Seconds | Pupil fewer | More | Pupil dies, c38e20 lives: behind / even | c38e20 dies, pupil lives: behind / even |
|---|---|---|---|---|
| 300 | 0.276 | 0.243 | 0.040 / 0.025 | 0.028 / 0.018 |
| 900 | 0.141 | 0.117 | 0.065 / 0.014 | 0.048 / 0.007 |
| 1800 | 0.076 | 0.084 | 0.072 / 0.008 | 0.050 / 0.003 |
| 3600 | 0.053 | 0.055 | 0.057 / 0.004 | 0.041 / 0.002 |

1. ✗ At 1800 s the pupil knows fewer in fewer pairs than it knows more (0.076 against 0.084).
2. ✓ The excess is +0.034 +- 0.007 at 300 s and +0.024 +- 0.005 at 900 s, then gone.
3. ✓ Of the 62 deaths asleep where c38e20 lives and both were alive at 1800 s, 41 were behind then (66 %).
4. ✗ At 1800 s the excess is the other way (-0.007): flat 7 has the pupil ahead in 154 pairs, behind in 86.
5. ✓ Behind at 1800 s, the pupil dies where the teacher lives in 7.2 % of the pairs, against 0.8 % when they know as
   many (nine times).

**Lessons.** Plates known decide lives, for both robots: when c38e20 is the one behind, it dies where the pupil lives
in 5.0 % of the pairs against 0.3 %. Being behind is mostly chance (as often one way as the other from 1800 s on);
the pupil's own part is small: it finds plates a little slower in the first 15 minutes (behind in 1683 pairs at 900 s,
the teacher in 1395) and dies a little more often when behind (6.5 % against 4.8 %). Of its 340 deaths where c38e20
lives (c38e20 has 253 the other way), those two explain some tens. exp211's 94 of 139 were mostly picked by the
deaths themselves.

**Decision.** By the plan: not a skill gap worth a mend of the pupil. The lever is the plates known early, for both:
the teacher should find plates sooner (in every flat, the user's worry of 21.12 about worlds where exploring does not
pay), and the pupil copies it. Next is a teacher's exploring mend, the user's call.

## Experiment 214: can the robot lie on a charging mat by UWB ranges alone? (2026-12-24, done: yes, even the prototype)

**Why.** The owner wants chargers without tags: a mat on the floor anywhere (not only by a wall), that the robot finds
in the dark too, with a Qorvo DWM3000 under it as its smell (UWB two-way ranging: the range through walls, no direction;
Qorvo gives 10 cm accuracy). The mat of the prototype (`spiderpi-pro-belly-charging-dock-proof-of-concept`, commit
f84b218) is concentric: the heading does not matter, the belly's centre may miss the mat's by e = `pad_tolerance` = 40
mm; the disc's radius is e and the mat is 2(R + e) across, R the contacts' spacing (100 mm: Ø280). A larger R allows a
larger e (R = 200 mm: e about 96 mm, Ø590); a striped mat of three or more contacts with diodes (as the Droplets robots)
takes any miss within the mat. Before the flats lose their tags, a small model must say whether ranges alone put the
belly within e, and which mat it takes. One trap: the robot's UWB antenna rides some 15 cm above the dock's, so right
above the dock the range hardly changes with the miss (a 4 cm miss lengthens 0.15 m by 5 mm); the centring must come
from the ranges taken farther out and the steps counted since.

**How.** A new tool `spider.uwb_dock`, apart from the flats: open floor, the robot starts 1 to 3 m from the dock in a
random direction and heading. It knows its heading (the gyro; an offset error drawn per trial, 2° by default) and counts
its steps (forward 0.15 m/s, turning 30°/s; a scale error per trial, 5 % by default, and the gait's drift as `world2d`).
It ranges at 10 Hz: the true distance from its antenna to the dock's with the height between them (dh), plus a bias per
trial (2 cm by default) and noise (sigma). A hand-made walker, not evolved: it walks a short L to start, fits the dock's
place to all ranges and its counted path (least squares), walks to the fit, refitting each second, and lies down (2 s)
when the fit is under it. The belly lands where it stood plus 1 cm of noise; within e it charges. If not, it gets up (2
s), walks 0.4 m off sideways and back (other directions for the fit) and tries again; at most 600 s. Each arm 1000
trials: e 0.04 / 0.09 / 0.20 m (the prototype, R = 200, a striped Ø50 cm mat) by sigma 0.02 / 0.05 / 0.10 m at dh 0.15;
then dh 0.05, the scale error 0.10, the bias 5 cm, each on the e 0.09, sigma 0.05 arm. Printed per arm: charged on the
first lie, within three, seconds to charge (median, 90th percentile), the belly's miss (median, 90th). The numbers that
are guesses (sigma, bias, dh, the lying noise) stay flags, to be replaced by the robot's when the modules come.

**Expected.**

1. The prototype's mat (e 0.04) at sigma 0.05: charged on the first lie in under half the trials: 70 %.
2. e 0.09 at sigma 0.05: on the first lie in at least 70 %: 55 %.
3. e 0.20 at sigma 0.10: on the first lie in at least 95 %: 70 %.
4. e 0.09 at sigma 0.05: charged within three lies in at least 90 %: 65 %.
5. e 0.09 at sigma 0.05: median seconds to charge under 60 from 1 to 3 m away: 55 %.
6. dh 0.05 against 0.15 moves the first-lie share by under 10 points: 50 %.
7. The scale error 0.10 against 0.05 lowers the first-lie share by at least 10 points: 45 %.

**Decision.** The smallest mat charging within three lies in at least 90 % of the trials at sigma 0.05 goes to the owner
as the mat to print, and its walker's seconds and lies become the flats' docking (a macro: the dock's place known only
by ranges, the cost drawn from this model) in place of the tag. If no mat reaches it, the next senses to weigh are a
second antenna (phase difference, a bearing; the DWM3000 has one antenna) or the camera on the mat.

**Actual** (Mac 1706-1709, all a success, 18:57-19:01; `runs/exp214`; repo f8e4469): 6 of 7. One change after the plan,
before any of these runs: the smoke run's walker missed by 4 cm with no noise at all, because it trusted its counted
path while the gait creeps (2 mm/s) and the step and the gyro are off. The walker now fits those errors too (the step's
scale, the gyro's offset, the creep forward and sideways, each held by a prior of its drawn size) along with the dock:
with no noise it lies within 1.5 cm (the 2 cm it calls arrived). `tests/test_uwb_dock.py` holds it to 3 cm with the
steps 10 % off.

| mat e | sigma | first lie | within 3 | s to charge, median / 90th | first miss, median / 90th |
|---|---|---|---|---|---|
| 0.04 | 0.02 | 0.678 | 0.991 | 35 / 58 | 0.029 / 0.056 |
| 0.04 | 0.05 | 0.461 | 0.969 | 45 / 66 | 0.042 / 0.083 |
| 0.04 | 0.10 | 0.319 | 0.889 | 52 / 87 | 0.055 / 0.127 |
| 0.09 | 0.02 | 0.991 | 1.000 | 31 / 39 | 0.029 / 0.056 |
| 0.09 | 0.05 | 0.922 | 1.000 | 32 / 44 | 0.042 / 0.083 |
| 0.09 | 0.10 | 0.773 | 1.000 | 34 / 56 | 0.055 / 0.127 |
| 0.20 | 0.02 | 1.000 | 1.000 | 31 / 39 | 0.029 / 0.056 |
| 0.20 | 0.05 | 0.998 | 1.000 | 31 / 40 | 0.042 / 0.083 |
| 0.20 | 0.10 | 0.973 | 1.000 | 32 / 43 | 0.055 / 0.127 |

On e 0.09, sigma 0.05: dh 0.05 first lie 0.941 (median 32 s, miss 0.039); the scale error 0.10 0.913 (32 s, 0.043); the
bias 5 cm 0.821 (33 s, 0.053), within three 0.999. The misses are the same for every mat (the same seeds; the mat only
decides which charge).

![Charged within k lies and the first lie's miss](images/exp214-mat.png)

1. The prototype's mat at sigma 0.05 charged on the first lie in under half: 0.461. Yes.
2. e 0.09 at sigma 0.05 on the first lie in at least 70 %: 0.922. Yes.
3. e 0.20 at sigma 0.10 on the first lie in at least 95 %: 0.973. Yes.
4. e 0.09 at sigma 0.05 within three lies in at least 90 %: 1.000. Yes.
5. Its median seconds under 60: 32. Yes.
6. dh 0.05 against 0.15 moves the first-lie share by under 10 points: +1.9. Yes.
7. The scale error 0.10 lowers it by at least 10 points: -0.9. No: the walker learns the scale from the ranges.

**Lessons.** Ranges alone put the belly within about 4 cm (median) at 5 cm noise, if the walker counts its own path's
errors in the fit; the height between the antennas hardly matters, since the centring comes from the ranges taken
farther out. A bias the fit cannot tell from the distance (5 cm) costs the most of the knobs tried. The model is kind
where the world is not: open floor (no walls bending the ranges), no outliers, the belly landing within 1 cm of where it
stood; all guesses to replace by the modules' readings.

**Decision.** By the rule the prototype's mat (e 0.04, Ø280) already charges within three lies in 0.969 at sigma 0.05:
no bigger mat is needed for UWB; R = 200 (e about 0.09, Ø590) would charge on the first lie in 0.92 instead of 0.46. But
the owner has since set the aim (18:41-18:56): the complexity in the brain, the chargers as simple as can be, so first a
passive mat (foil and any supply, no beacon) the robot finds by its camera (in the dark by its own infrared light) and
remembers, and beacons only as knobs to ease the way if that fails. So the mat's size will be set by how far the camera
tells it on the floor: a robot session with the mat printed (no electronics yet). This model stays as the docking's
precision bound.

## Experiment 215: the teacher with mats on the floor instead of tags on the walls (2026-12-24)

**Why.** The owner's goal: a smart brain and dumb chargers, a passive mat (foil and any power supply) put anywhere on
the floor, no tag. The Mat session (Robot-sessions, 2026-12-24) measured what the camera sees of one: the mat in normal
light to 2-2.5 m from any side, nothing nearer than about 0.5 m (under the claws). Before the brain is taught anything
new, the world must say what mats instead of tags cost or win the teacher as it is: they are seen from any side (a tag
at most 60° off its face) but stand anywhere on the floor (a tag only on a wall), and the robot need not dock square.

**How.** Repo 818f1c0: `SPIDER_MATS=1` (pc/teacher.sh `TAGS=m`, the run's name ends in `-m`). The flats' chargers become
mats on free floor: any cell a start may be in (reachable from the living room, 0.53 m clear of every post, so
`--plate-clear` takes no post away), drawn as the tags were (at least 1.5 m apart, out of each other's 2 m where a draw
allows). The camera sees a mat within REACH (2 m) from any side, not when its centre is nearer than MAT_NEAR 0.5 m to
the camera, hidden by walls and posts as tags were; the plate is the mat itself (DOCK 0), and the brain is told as the
tag's normal the line of sight (mat to camera), so the teacher walks straight on instead of squaring up. Kept as in the
tags' world, on purpose (each a later knob): an emptied mat is not seen (a real mat looks the same full or empty), the
light is always on, the odometry exact. Same starts and posts as the tags' arenas; only the chargers' places differ.
Teacher c38e20 (`MIFOD5KG35B50L05Z60U4Pnc38e20`), ten flats, three new arms: mats k0, mats k1 (knows every mat from
the start), tags k1; tags k0 is exp201's (66 deaths). `OUT=exp215 pc/teacher.sh deaths`, runs/exp215. Analysis:
`spider.deaths_compare` paired by arena with tags k0 first.

**Expected.**

1. Mats k0 die less than tags k0 (66): 65 %.
2. Mats k0 at most 50 deaths: 40 %.
3. Mats k1 within 10 deaths of tags k1 (placing and docking cost nothing): 55 %.
4. Finding costs less with mats: (k0 - k1) smaller with mats than with tags: 60 %.
5. Mats k0's energy not below tags k0's by 2 err: 70 %.

**Decision.** Mats k0 not worse than tags k0 by 2 err: the mats' world becomes the base, and the next knobs go in
one by one on it (an emptied mat seen; the light only some hours; the odometry's errors with a fix from the robot's own
wall map), the pupil after. Worse by 2 err: the k1 arms tell finding from placing; films of the mats' deaths where tags
live, and a mend of the teacher's exploring for floor chargers.

**Actual** (00:10 on 2026-12-25; 5 of 5). Mats win by far: mats k0 31 deaths against the tags' 66 (paired by arena
-35 ± 7.4; robust 31 vs 51, nominal 0 vs 15), energy +1.345 ± 0.089. Mats k1 30 (tags k1 40), so finding costs mats
1 death and tags 26. On the not-slow line (robust at gain 0.7 and above, and nominal; 1180 arenas) mats die 3 times
against the tags' 26; of the mats' 31 deaths 28 are robust arenas below gain 0.7. Where both live (1204 of 1280),
mats walk 32 m a life less, touch 64 s less and lie asleep 243 s more: a mat is seen from any side and stands on the
open floor, so the walks to it are short and straight and need no squaring up to a wall. The world still spares the
mats what the real ones will cost (an emptied mat unseen, the light always on, the odometry exact), each a knob to
come.

![exp215](images/exp215-deaths.png)

**Decision** (the plan's rule). Mats k0 are not worse: the mats' world is the base. The next knobs go in on it one by
one; exp216 (odometry) ran in the tags' world, and its fix (exp217) is judged in the mats' world.

## Experiment 216: what dead reckoning's errors cost the teacher (2026-12-24)

**Why.** Every world so far tells the brain its true pose; the real robot has only its steps and its gyro. Before a
fix from the robot's own wall map is built (exp217), this measures what each error costs with none: the damage the fix
must undo, and which error it must undo first. The Camera session measured the gyro's drift after its bias is taken
standing still: 1.3-1.9° in 20 s, about 0.08°/s. A heading off by that much a second is off by 288° in an hour, and the
map the brain builds is then the flat smeared round, so a heading error should cost most; a scale error alone only
stretches the map from the start (bounded), and a creep (a step drifting aside) shifts it slowly.

**How.** Repo 864079c: `SPIDER_ODOMETRY="SCALE,GYRO,CREEP"` (pc/teacher.sh `TAGS` letters `o`, `g`, `c`). Each arena
draws its own errors once (`rng [seed, 79]`, normal): steps measured `1 + SCALE z` times their length, a gyro bias of
`GYRO z` °/s, a creep of `CREEP z` m/s along and across; the brain is told the pose they add up to from the true start
(the map's frame is the start's). Lying, asleep or getting up, the robot stands and its pose is held (no bias, no
creep: the brain can stop reading the gyro). Smoke films (Mac, runs/smoke216, 3600 s): flat 5 arena 2000117 lives with
g0.01 (18 dockings) and o0.05c0.002 (22), dies at 2164 s with g0.08 (5); home arena 2000100 lives in all three
(10-12). The tags' world (mats' exp215 runs at the same time), teacher c38e20, k0, ten flats, five arms: `o0.05`
(scale 5 %), `g0.01` (a gyro whose bias is well taken), `g0.08` (as measured), `c0.002` (2 mm/s, the flat world's
drift), and `o0.05g0.08c0.002` (all, as measured). Against exp201's c38e20 k0 (66 deaths). `OUT=exp216`, runs/exp216,
Mac and pc1. Analysis: `spider.deaths_compare` paired with exp201 first.

**Expected.**

1. g0.08 dies more than 66 + 30: 80 %.
2. g0.01 within 10 deaths of 66: 40 %.
3. o0.05 within 10 deaths of 66: 55 %.
4. c0.002 more than 66 + 10: 50 %.
5. The three together die at least as much as g0.08: 75 %.

**Decision.** g0.08 worse than 66 by 2 err: exp217 builds the heading fix first (all ten flats are rectilinear: the
walls the camera's rays meet give the heading to a quarter turn, so a fix that snaps it to the walls' axes), then a
position fix by matching the rays to the brain's own grid, judged on the combined arm. If g0.08 costs little: the fix
waits, and the knob joins the base world as measured.

**Run again** (00:12 on 2026-12-25). A modelling slip in 864079c: the tag's normal (a mat's line of sight) was told
in the world's frame while the pose was the dead-reckoned one; a real camera gives it in the robot's, so the brain
should have it turned by its own heading's error. With the gyro's error the docking point was off by the dock's
distance out times that error, and g0.08 died in 1236 of 1280 arenas, nearly all lying down 0.16 m (median) off the
plate with the battery near full (kept in runs/exp216-normalbug). Fixed in 3481054 (forage2d turns the normal; the
odometry test checks its turn off the told heading is the true one). The arms with a gyro (g0.08 and the three
together, all ten flats, and g0.01 home) run again on pc2 with the same commands; g0.01's other flats had not started
(pc1, they run with the fix); o0.05 and c0.002 do not turn the heading and stand.

**Actual** (01:18 on 2026-12-25). 3 of 5. Deaths in both worlds against the tags' 66 (robust 51, nominal 15):

| arm | deaths | paired with tags | stuck | energy paired |
|---|---|---|---|---|
| o0.05 | 77 | +11 ± 7.4 | 5 | -0.109 ± 0.087 |
| c0.002 | 77 | +11 ± 8.3 | 4 | -0.153 ± 0.095 |
| g0.01 | 263 | +197 ± 15.3 | 109 | -3.192 ± 0.209 |
| g0.08 | 989 | +923 ± 30.5 | 495 | -10.109 ± 0.230 |
| all three | 992 | +926 ± 30.6 | 427 | -10.188 ± 0.231 |

1. g0.08 dies more than 96: holds (989 of 1280 arenas).
2. g0.01 within 10 of 66: fails (263).
3. o0.05 within 10 of 66: fails, just (77; paired +11 ± 7.4, within 2 err).
4. c0.002 more than 76: holds, just (77; paired +11 ± 8.3, within 2 err).
5. The three together at least as many as g0.08: holds (992 vs 989).

![exp216 deaths](images/exp216-deaths.png)

**Lessons.** A step's scale off by 5 % and a creep of 2 mm/s cost nothing beyond the error. Any gyro bias kills: even
0.01°/s (an hour's 36°) triples the deaths, and the measured 0.08°/s kills three arenas in four, half of them stuck
(the smeared map walls the robot in, or out of the free floor). The heading's error is the one to undo, and to near
zero: a few degrees off already move a plate's mark by a tenth of the way walked.

**Decision.** As planned: exp217, a heading fix from the walls. The replay of raw rays (7200 s, the mats' world, the
walls' axes read from a 20 s cloud of ray ends) says how well it can do: with the measured camera errors the heading
is off by 8.5° median, 30° at p90 (flat 5); with the error field off, 1.5-2° median, 4.5-7.5° at p90 (home, flat 5).
So the fix depends on the error field's cell (`MEASURED_CELL`, 0.5 m, a guess: the films do not say how far a look's
error reaches), which bends the walls the camera sees. A robot session that films straight walls from several places
would tell how straight the camera keeps them.

## Experiment 217: the brain mends its heading and position by the walls it sees (2026-12-25, first run: the fix killed)

**Why.** exp216: any gyro bias kills (0.08°/s: 989 deaths of 1280 arenas against 66). The brain must undo the
heading's error from what it sees. All ten flats are rectilinear, so the walls' axes give the heading to a quarter
turn; and the walls it has seen give its position back, if it matches what it sees now to what it saw before.

**How.** Repo 1e008a1, `spider/pose_fix.py`, `SPIDER_POSE_FIX` (pc/teacher.sh `TAGS` letter `f`, `f2`). The brain
keeps the ends of the camera's wall rays of the last 20 decisions, in its own frame, as a cloud. Every 5 decisions it
turns the cloud by -45° to 45° (0.5° steps) and takes the turn whose ends crowd into the fewest 5 cm rows and columns
(the sharpest), when at least 15 ends and the turn within 20°; it moves its heading by a tenth of that turn and learns
the gyro's bias from it (0.0005 of the turn a decision), taking the bias off each decision it moved. With `f2` it also
counts the ends that leave the cloud on a map of its own (5 cm cells, with short segments between neighbouring ends
along an axis, so walls are lines, not dots), and every 5 decisions shifts the cloud within 0.3 m to where it best
lies on that map (the shift costs 2 a metre; taken when it wins by more than 5), moving its position by half the shift.
Written after the smoke films and the replay of the real camera's walls (both below). Smoke films (Mac,
runs/pose217, 3600 s, the mats' world, g0.08; heading error median/p90 in degrees, position error in metres, over the
arenas' robots):

| film | at 300 s heading / position | at 1800 s heading / position |
|---|---|---|
| home, no fix | 13.6/29.6°, 0.48/1.21 m | 43.5/91.6°, 1.49/2.97 m |
| home, f | 6.7/15.7°, 0.54/0.97 m | 9.2/49.1°, 0.95/2.20 m |
| home, f2 | 4.8/19.1°, 0.50/1.28 m | 8.1/50.4°, 1.02/2.51 m |
| flat 5, no fix | 14.3/30.4°, 0.77/2.36 m | 63.3/132.4°, 3.28/10.15 m |
| flat 5, f | 5.0/18.1°, 0.71/1.56 m | 7.4/79.2°, 1.66/4.91 m |
| flat 5, f2 | 5.6/15.1°, 0.79/1.70 m | 4.6/33.2°, 1.59/3.64 m |

So the heading is held to about 5-9° (median), the position not: the map the fix matches against was built off by
then, and the fix keeps to it. The real camera's walls (the Ranges session's films, a line fit to 41 floor-edge
columns a frame): 0-6° off on clean walls at 0.5-1 m, 15-16° at 1.5 m or lit; the simulated error is not kinder.
The mats' world (exp215's base, 31 deaths), teacher c38e20, k0, ten flats, four arms: `mg0.08` (no fix), `mg0.08f`,
`mg0.08f2`, `mo0.05g0.08c0.002f2` (all errors, as measured). `OUT=exp217`, runs/exp217, pc2, pc1 and the Mac.
Analysis: `spider.deaths_compare` paired with exp215's mats first.

**Expected.**

1. mg0.08 dies more than 500: 80 %.
2. mg0.08f dies fewer than mg0.08 by 2 err: 85 %.
3. mg0.08f dies fewer than 200: 40 %.
4. mg0.08f2 dies fewer than mg0.08f by 2 err: 30 %.
5. The best fix within 2 err of the mats' 31: 10 %.
6. All errors with f2 within 2 err of mg0.08f2: 70 %.

**Decision.** If the best fix dies within 2 err of 31, odometry as measured plus that fix join the base world. If it
saves deaths but not all: films of its deaths where the mats live, to tell whether the heading or the position kills,
then mend that (a heading from long walls only, the bias taken while lying on a plate, or a position fix that matches
the plates' marks as well). If no fix saves deaths: the replay's numbers lie, and the fix is debugged by films first.

**Actual** (03:15 on 2026-12-25). 1 of 6. The fix kills more than no fix. Deaths of 1280 arenas (both worlds), paired
with the mats' 31:

| arm | deaths | paired with mats | stuck | energy paired |
|---|---|---|---|---|
| mg0.08 | 852 | +821 ± 28.7 | 411 | -10.314 ± 0.254 |
| mg0.08f | 1168 | +1137 ± 33.7 | 582 | -13.062 ± 0.223 |
| mg0.08f2 | 1277 | +1246 ± 35.3 | 525 | -13.814 ± 0.203 |
| all errors, f2 | 1238 | +1207 ± 34.7 | 436 | -13.535 ± 0.207 |

1. mg0.08 dies more than 500: holds (852).
2. mg0.08f fewer than mg0.08 by 2 err: fails (1168, more).
3. mg0.08f fewer than 200: fails.
4. mg0.08f2 fewer than mg0.08f by 2 err: fails (1277, more).
5. The best fix within 2 err of 31: fails.
6. All errors with f2 within 2 err of mg0.08f2: fails (-39 ± 6.7, fewer).

![exp217 deaths](images/exp217-deaths.png)

Each arena draws its gyro's bias once (z in sd of 0.08°/s). With no fix, the arenas with a small bias live: of those
with |z| below 0.25, 18 % die. With the fix 95 % of them die (f2: all): the fix's own error kills, not the gyro's.
The films say why: the told heading of a robot standing still (lying on a plate, asleep) turned by about 100° in total
an hour (home, flat 5; it moves as much again walking), where the odometry holds it. Standing, it sees one view with
one error (the camera's error is by place) over and over: the fix turns the heading round that error by a tenth every
5 decisions, and learns a bias from it, which it then takes off as it walks. Mended in a631a46: only the ends of rays
seen on a decision it moved count (standing, the cloud empties and the fix rests). Films again (7200 s, g0.08): the
heading within 3-5° (median) at 1800-7200 s, 11-21° at p90 (was 41-92° at 3600 s); the position still 1-1.7 m off.
A third fix (f3) put the position on the plate's mark as it starts to charge; it changed nothing, as the films show
why: as charging starts the told position is within 5 cm (median) of the plate's mark, and both are 0.5 m off the
truth. The brain's frame has moved, but its map and marks moved with it: the position off the truth is not what kills.

**Lessons.** A fix that reads the same view again and again turns the brain round that view's error. A fix must count
only new evidence. The position off the truth says little: what matters is whether the map the brain made agrees with
where it thinks it is now.

**Run again** (03:16 on 2026-12-25). With a631a46 (only rays seen moving count), the mats' world, c38e20, k0, ten
flats; the first run's fix arms are kept in runs/exp217-standing. Arms: `mf` (the fix with no odometry error: what
the fix itself costs), `mg0.08f`, `mg0.08f2`, `mo0.05g0.08c0.002f`. Against the mats (31) and mg0.08 (852, which
stands: no fix, no change). `OUT=exp217`, pc2 and pc1.

**Expected.**

1. mf within 2 err of 31: 45 %.
2. mg0.08f fewer than 852 by 2 err: 80 %.
3. mg0.08f fewer than 300: 40 %.
4. mg0.08f2 fewer than mg0.08f by 2 err: 20 %.
5. All errors with f within 2 err of mg0.08f: 65 %.

**Decision.** If mf costs more than 2 err, the fix's noise is what is left to cut (a longer window, a smaller gain,
long walls only), judged on mf first. If mf is free but mg0.08f is not near it, the bias is what is left (learn it
while lying, where the real gyro can take it, or a faster bias estimate). If mg0.08f is within 2 err of mf, the fix
joins the base world with odometry as measured.

**Actual of the run again** (04:18 on 2026-12-25). 2 of 5. The fix now holds the gyro's bias, but costs as much on
its own. Deaths of 1280, paired with the mats (31):

| arm | deaths | paired with the mats |
|---|---|---|
| mf (the fix, no odometry error) | 684 | +653 ± 25.6 |
| mg0.08 (no fix) | 852 | +821 ± 28.7 |
| mg0.08f | 711 | +680 ± 26.2 |
| mg0.08f2 | 1045 | +1014 ± 31.8 |
| all errors, f | 721 | +690 ± 26.3 |

1. mf within 2 err of 31: no (+653 ± 25.6).
2. mg0.08f fewer than 852 by 2 err: yes (-141 ± 21.7 paired).
3. mg0.08f fewer than 300: no (711).
4. mg0.08f2 fewer than mg0.08f by 2 err: no (1045).
5. All errors with f within 2 err of mg0.08f: yes (+10 ± 18.9).

![exp217 run again: deaths by arm and by the arena's gyro bias](images/exp217-rerun.png)

With the fix about half the arenas die whatever their gyro bias (right); mf and mg0.08f are within 2 err (-27 ±
19.7). Most die stuck (mf 341 of 684). The bias is no longer the problem; the fix's own noise is: replayed on flat
5's recorded walls with the true heading told, it leaves the heading 3.1° off (median, 8.3° in one of ten), and that
kills. f2's shift makes it worse. Decision: the fix's noise is what is left: exp218.

**Lessons.** A few degrees of heading error, never put right, kill as surely as a drifting gyro: the brain's map is
only as good as the heading it is drawn with.

## Experiment 218: a quieter heading fix, and a control (2026-12-25, done: the Kalman fix halves the deaths)

**Plan** (04:10 on 2026-12-25). exp217's rerun (pc2 in, pc1 two runs left) has the fix with no odometry error (`mf`)
dying 684 times of 1280 against the mats' 31 (+653 ± 25.6 paired), most stuck. Replayed on flat 5's recorded walls
(64 robots, 7200 s, the true heading told), a cloud's turn is off by 8.3° (sd; mean -0.5°), the next cloud's error
correlated 0.5 and none beyond; the plain fix (GAIN 0.1) leaves the heading 3.1° off (median, 8.3° in one of ten).
Averaging the last clouds with a dead band does not help (2-3°: it walks by steps). A Kalman filter over the
heading's error and the gyro's bias (SPIDER_POSE_FIX=4, R 12°, the error wandering 0.05° a moved decision, the bias
0.1°/s before any reading) leaves 1.9° (5.3° in one of ten); with a gyro bias of 0.08°/s it does worse than the plain
fix (median 19.6° vs 11.1°): its shares shrink. Is 2-3° what kills, or is it the wrapper? A control
(SPIDER_POSE_FIX=5) reads the walls as the fix does and mends nothing. Arms, the mats' world, c38e20, k0, ten flats,
`OUT=exp218`, commit 3ac1506, pc2: `mf5`, `mf4`, `mg0.08f4`. Against the mats (31), exp217's `mf` and `mg0.08f`.

**Expected.**

1. mf5 within 2 err of the mats (31): 85 %.
2. mf4 fewer than mf by 2 err: 55 %.
3. mf4 within 2 err of the mats: 10 %.
4. mg0.08f4 fewer than mg0.08f by 2 err: 25 %.

**Decision.** If mf5 is not near the mats, the wrapper kills: find that first. If mf5 is near and mf4 near mf, the
brain cannot bear 2-3° of heading noise and a camera fix of this kind will not do: next is the gyro's bias taken
while lying still (as a real IMU is calibrated), the fix left out. If mf4 is clearly better than mf, the Kalman fix
stays and the bias while lying is next, with it.

**Actual** (05:10 on 2026-12-25). 3 of 4. The wrapper is clean and the Kalman fix halves the fix's deaths, but
still costs about ten times the mats'. Deaths of 1280 (pc2, all ten flats):

| arm | deaths | paired with the mats (31) | paired with the plain fix |
|---|---|---|---|
| mf5 (control: walls read, nothing mended) | 31 | +0 ± 0 | |
| mf4 (Kalman, no odometry error) | 329 | +298 ± 17.3 | -355 ± 23.3 vs mf |
| mg0.08f4 (Kalman, gyro bias 0.08°/s) | 334 | +303 ± 17.6 | -377 ± 23.9 vs mg0.08f |

1. mf5 within 2 err of the mats: yes (the same arenas die).
2. mf4 fewer than mf by 2 err: yes (-355 ± 23.3).
3. mf4 within 2 err of the mats: no (+298 ± 17.3).
4. mg0.08f4 fewer than mg0.08f by 2 err: yes (-377 ± 23.9).

![exp218: deaths by arm and by the arena's gyro bias](images/exp218-deaths.png)

The Kalman fix carries a gyro bias of 0.08°/s as well as none (right: flat across the bias), though the open-loop
replay had it worse: walking, the brain turns and sees more walls than the recording did. On the not-slow line mf4
264, mg0.08f4 273. Replayed, what tells the fixes apart is not how far the heading is off but how fast its error
changes: over 300 s it moves 1.8° (median; 8.4° in one of ten) with the plain fix, 0.7° (3.5°) with the Kalman fix,
0.3° (1.7°) with no fix and a gyro bias of 0.01°/s. A constant error turns the whole told world, the map with it,
and harms little; an error that wanders smears the map. A tighter filter (the error wandering 0.01° a moved decision,
the bias 0.00001°) moves 0.2° (1.4°). Decision: the Kalman fix stays; next, a steadier filter, and a smaller bias
(as a gyro calibrated while lying would leave): exp219.

**Lessons.** Judge a heading fix by how steady it leaves the error, not by how small: the brain lives with a turned
world, not with a shaking one.

## Experiment 219: a steadier Kalman fix (2026-12-25, done: saves a hundred, the axes still lost early)

**Plan** (05:10 on 2026-12-25). exp218's Kalman fix (`f4`) left 329 deaths with no odometry error, 334 with a gyro
bias of 0.08°/s, against the mats' 31. Replayed on flat 5's walls, a tighter filter (SPIDER_POSE_Q=0.01,0.00001: the
heading's error wandering 0.01° a moved decision, the bias 0.00001°, instead of 0.05° and 0.0005°) changes the error
over 300 s by 0.2° (median; 1.4° in one of ten) instead of 0.7° (3.5°), as small in size (1.9° vs 1.9°); with a
gyro bias of 0.08°/s it is steady over 300 s but loses the axes in one of ten over 1200 s (24°), with 0.02°/s it
holds (0.3°, 2.2° over 300 s). A real gyro calibrated while lying leaves about 0.01-0.02°/s. Arms (letters h and w
give SPIDER_POSE_Q), the mats' world, c38e20, k0, ten flats, `OUT=exp219`, commit 0e34d42: pc2 `mf4h0.01w0.00001`,
`mg0.08f4h0.01w0.00001`, `mg0.02f4h0.01w0.00001`; pc1 `mg0.02f4` (the default filter at that bias). Against exp218's
`mf4` (329) and `mg0.08f4` (334), and the mats (31).

**Expected.**

1. mf4h0.01w0.00001 fewer than mf4 by 2 err: 50 %.
2. mf4h0.01w0.00001 fewer than 100: 15 %.
3. mg0.08f4h0.01w0.00001 fewer than mg0.08f4 by 2 err: 25 %.
4. mg0.02f4h0.01w0.00001 within 2 err of mf4h0.01w0.00001: 60 %.
5. mg0.02f4 within 2 err of mf4: 70 %.

**Decision.** If the tight filter wins without a gyro error, steadiness is the lever: tighter still, or longer
windows, judged by the replay's change over 300 s first. If it wins only with a small bias, the world gets the bias
taken while lying (a knob), and the tight filter with it. If it does not win, the heading error that is left is not
what kills: films of mf4's stuck deaths.

**Actual** (06:11 on 2026-12-25). 4 of 5. The steadier filter saves about a hundred in every arm, the gyro's bias
or none; most of the rest is left. Deaths of 1280 (pc2; mg0.02f4 pc1):

| arm | deaths | paired with the mats (31) | paired with the default filter |
|---|---|---|---|
| mf4h0.01w0.00001 | 232 | +201 ± 14.5 | -97 ± 17.7 vs mf4 (329) |
| mg0.02f4 | 313 | +282 ± 16.9 | -16 ± 18.4 vs mf4 |
| mg0.02f4h0.01w0.00001 | 226 | +195 ± 14.2 | -6 ± 16.1 vs mf4h |
| mg0.08f4h0.01w0.00001 | 237 | +206 ± 14.5 | -97 ± 18.2 vs mg0.08f4 (334) |

1. mf4h0.01w0.00001 fewer than mf4 by 2 err: yes (-97 ± 17.7).
2. Fewer than 100: no (232).
3. mg0.08f4h0.01w0.00001 fewer than mg0.08f4 by 2 err: yes (-97 ± 18.2).
4. mg0.02f4h0.01w0.00001 within 2 err of mf4h0.01w0.00001: yes (-6 ± 16.1).
5. mg0.02f4 within 2 err of mf4: yes (-16 ± 18.4).

![exp219: deaths by arm and by the arena's gyro bias](images/exp219-deaths.png)

The deaths saved are mostly stuck (nominal stuck 57 -> 16). The gyro's bias barely matters now; the fix's own error
does. Replaying flat 5 further: tighter still (0.003° or 0.001°, a bias wander 0.000001°) or trusting a reading less
(R 24° or 48°) leaves the error's change over 300 s at 0.2° (1.3-1.5° in one of ten): the filter is at its floor.
What is left, filmed (spider.pose_error, flat 5, 64 robots, 7200 s, no odometry error, runs/pose219): the heading
starts true, yet 3 of 64 (mf4) and 6 of 64 (mf4h0.01w0.00001) lose the axes in their first 2.5-9 minutes and never
come back (one at 99.6° held for an hour: the walls give the heading only to a quarter turn, so a robot a quarter
turn off reads itself true; one past the gate, 20°, never reads again). The rest are 2-4° off, their position 0.7-0.8
m off (median) after half an hour. Early, the bias's prior (0.1°/s) probably lets a few noisy clouds make a bias
the gyro does not have. Decision: the bias's prior is next (a gyro calibrated while lying leaves about 0.02°/s): exp220.

**Lessons.** Most of the fix's cost is a few robots losing the axes early, not the many a few degrees off: a filter
that starts too willing to learn a bias learns one from noise.

## Experiment 220: the bias's prior of a gyro calibrated while lying (2026-12-25)

**Plan** (06:14 on 2026-12-25). In exp219 most of the fix's cost looked like a few robots losing the axes early. The
Kalman filter starts sure of the heading but unsure of the bias (BIAS_PRIOR 0.1°/s), so its first noisy clouds make
a bias. A gyro calibrated while lying (as the real robot can, on a charger) leaves about 0.02°/s, and the filter can
start knowing that. Replayed on flat 5 (no gyro error), a prior of 0.02°/s loses the axes 0 % of the time against
1.6 %. Smoke check closed loop (spider.pose_error, flat 5, 64 robots, 7200 s, runs/pose219, commit 1d17a81), letter b
(SPIDER_POSE_Q's third value):

| arm | lost at 300 / 1800 / 3600 s | position off at 300 s / 1800 s (median/p90, m) |
|---|---|---|
| mf4 | 3 / 4 / 3 | 0.51/1.39, 0.77/2.11 |
| mf4h0.01w0.00001 | 5 / 6 / 6 | 0.43/1.27, 0.71/1.81 |
| mf4h0.01w0.00001b0.02 | 0 / 1 / 0 | 0.15/0.31, 0.40/0.99 |
| mg0.02f4h0.01w0.00001b0.02 | 0 / 0 / 0 | 0.20/0.56, 0.52/0.95 |

Arms, the mats' world, c38e20, k0, ten flats, `OUT=exp220`: pc2 `mf4h0.01w0.00001b0.02`,
`mg0.02f4h0.01w0.00001b0.02`; pc1 `mg0.08f4h0.01w0.00001b0.02` (the prior too sure: a calibration gone wrong).
Against exp219's arms without b, and the mats (31).

**Expected.**

1. mf4h0.01w0.00001b0.02 fewer than mf4h0.01w0.00001 (232) by 2 err: 70 %.
2. mg0.02f4h0.01w0.00001b0.02 fewer than mg0.02f4h0.01w0.00001 (226) by 2 err: 70 %.
3. mg0.02f4h0.01w0.00001b0.02 fewer than 100: 25 %.
4. mg0.08f4h0.01w0.00001b0.02 more than mg0.08f4h0.01w0.00001 (237) by 2 err: 50 %.

**Decision.** If the prior wins, the robot calibrates its gyro while lying, and the world draws the gyro's bias as a
calibration leaves it; what is then left is the position the fix does not mend (about half a metre in half an hour):
a position fix on the now steady heading next. If it does not win, films of the deaths where the mats live.

**Actual** (07:10 on 2026-12-25; pc2 and pc1, commit 1d17a81). Deaths of 1280 arenas (both worlds), paired by arena:

| arm | deaths | paired |
|---|---|---|
| mf4h0.01w0.00001 (exp219) | 232 | |
| mf4h0.01w0.00001b0.02 | 104 | −128 ± 14.6 vs mf4h0.01w0.00001; +73 ± 9.1 vs m |
| mg0.02f4h0.01w0.00001 (exp219) | 226 | |
| mg0.02f4h0.01w0.00001b0.02 | 107 | −119 ± 14.5 vs mg0.02f4h0.01w0.00001; +76 ± 9.3 vs m |
| mg0.08f4h0.01w0.00001 (exp219) | 237 | |
| mg0.08f4h0.01w0.00001b0.02 | 283 | +46 ± 17.6 vs mg0.08f4h0.01w0.00001 |
| m (exp215) | 31 | |

![Deaths by arm and by the arena's gyro bias](images/exp220-deaths.png)

1. Holds: 104 vs 232 (−128 ± 14.6).
2. Holds: 107 vs 226 (−119 ± 14.5).
3. Does not hold: 107, just above 100.
4. Holds: 283 vs 237 (+46 ± 17.6). A prior surer than the gyro is good kills: the filter cannot learn the bias.
   The right panel shows where (the bias in sd of each arm's own gyro): below 1 sd the sure prior dies less than
   without it, above 1.5 sd 70 % of the arenas die, mostly stuck (86 against 41): the walls are drawn askew.

On the not-slow line mf4h0.01w0.00001b0.02 dies in 55 arenas and mg0.02f4h0.01w0.00001b0.02 in 66, against the mats'
3; energy −1.06 and −1.12 against m. Most deaths left are asleep. Of the 55 asleep deaths where the mats live, nearly
all lay down 0.15 to 0.5 m from a plate that was lit as it died.

Films of two such deaths (runs/film221, Mac, nominal, arm mg0.02f4h0.01w0.00001b0.02; flat 9 arena 2000127, home
arena 2000122) show how. The robot eats at its plates and marks each dark as it empties it. Later it walks to a dark
plate to wait for it, and lies down 0.2 to 0.3 m off it: flat 9 lay at (2.21, −1.41), the plate's charge was at
(2.04, −1.46); home lay at (1.02, −0.66) against (1.24, −0.40). The plate relights, but the robot is not on it, and
dies asleep. The mark is where the plate was seen last, in the told frame of that time; the told position has drifted
since. And a dark mat is not seen at all (the world shows the camera only lit ones), so nothing mends the mark.

**Lessons.**

- The bias's prior must be the bias the robot really has after calibrating: 0.02°/s where it is, the deaths halve;
  where the gyro is off by 0.08°/s, the same prior kills more.
- With the heading steady, what kills is the position: a robot waiting for a plate lies a quarter of a metre off it.
- A dark mat is foil on the floor, and a camera sees it lit or not; the world hiding it was too hard.

**Decision.** The robot calibrates its gyro while lying, and the world draws the bias as a calibration leaves it
(b0.02 with g0.02). Next (exp221): the camera sees dark mats too, so a robot walking to a dark plate marks it again
where it sees it.

## Experiment 221: the camera sees dark mats too (2026-12-25)

**Plan** (07:06 on 2026-12-25). With the heading steady (exp220), most deaths left are asleep: a robot walks to a dark
plate to wait for it and lies down 0.2 to 0.3 m off it, so the plate relights under no one (films in exp220's
Actual). Its mark is where the plate was last seen lit, in the told frame of that time. The world showed the camera
only lit mats, but a mat is foil on the floor, seen powered or not; only whether it is lit is unknown to a camera.
With `SPIDER_MATS_DARK` (letter d, commit f12758c) the brain is told the nearest dark mat in sight apart from the lit
ones, and marks a plate it knows again where it sees it (its state kept; a dark mat it does not know is not marked).
Smoke films (runs/film221d, Mac, the two arenas of exp220's films, 1500 s): both live to the end with 6 dockings,
where without d they died asleep at 1459 and 1293 s with 4.

Arms, the mats' world, c38e20, k0, ten flats, `OUT=exp221`, pc2: `mdg0.02f4h0.01w0.00001b0.02`,
`mdf4h0.01w0.00001b0.02`, `md` (control: with the true pose the marks are right already). Against exp220's arms
without d (107 with 63 asleep, 104) and the mats (31).

**Expected.**

1. mdg0.02f4h0.01w0.00001b0.02 fewer than mg0.02f4h0.01w0.00001b0.02 (107) by 2 err: 70 %.
2. Its asleep deaths half of 63 or fewer: 45 %.
3. It dies fewer than 60: 35 %.
4. mdf4h0.01w0.00001b0.02 fewer than mf4h0.01w0.00001b0.02 (104) by 2 err: 70 %.
5. md within 2 err of m (31), paired: 80 %.

Added at 07:10, before its runs: pc1 (idle) `mdg0.02f6h0.01w0.00001b0.02`, d with f6 (the Kalman heading and
the position set to the plate's mark as a charge starts, commit a7d08bb): the mark and the told position then agree
where it eats, and d keeps the mark where the plate is seen.

6. mdg0.02f6h0.01w0.00001b0.02 fewer than mdg0.02f4h0.01w0.00001b0.02 by 2 err: 35 %.

**Decision.** If item 1 holds, d stays in the mats' world (it is how a camera sees foil), and what is left is the
position the fix does not mend: films of the deaths left where the mats live, then a position fix. If it does not
hold, films of its asleep deaths where the mats live.

**Actual** (07:45 on 2026-12-25; pc2, commit f12758c; the f6 arm, pc1, at 08:04). Deaths of 1280 arenas, paired
by arena:

| arm | deaths (asleep) | paired | not slow | energy vs m |
|---|---|---|---|---|
| m (exp215) | 31 (10) | | 3 | |
| md | 32 (10) | +1 ± 2.6 vs m | 3 | −0.005 ± 0.035 |
| mf4h0.01w0.00001b0.02 (exp220) | 104 (52) | | 55 | −1.06 |
| mdf4h0.01w0.00001b0.02 | 48 (9) | −56 ± 8.9 vs mf4hb; +17 ± 5.0 vs m | 11 | −0.676 ± 0.084 |
| mg0.02f4h0.01w0.00001b0.02 (exp220) | 107 (63) | | 66 | −1.12 |
| mdg0.02f4h0.01w0.00001b0.02 | 37 (11) | −70 ± 9.1 vs mg0.02f4hb; +6 ± 4.5 vs m | 6 | −0.696 ± 0.086 |

![Deaths by arm and kind](images/exp221-deaths.png)

1. Holds: 37 vs 107 (−70 ± 9.1).
2. Holds: 11 asleep vs 63.
3. Holds: 37.
4. Holds: 48 vs 104 (−56 ± 8.9).
5. Holds: 32 vs 31 (+1 ± 2.6), energy the same.
6. Does not hold: mdg0.02f6h0.01w0.00001b0.02 (pc1) dies 53, +16 ± 5.7 against the same without the anchor,
   energy −0.575 ± 0.095. Snapping the told position to the plate's mark as a charge starts costs, now that the mark
   is where the plate is seen.

Seeing the dark mats takes away nearly all the asleep deaths the dead-reckoned pose added: the robot walking to a
dark plate sees it from 0.5 to 2 m and lies down where it is. With a gyro off by 0.02°/s and the brain mending its
heading by the walls, the robot now dies within 2 err of one told its true pose (37 vs 31). Why the arm with the gyro
error dies less than the one without (37 vs 48, stuck 4 vs 10) is not known; the difference is about 2 err.

What is left is the energy: −0.70 in both arms. For mdg0.02f4hb −0.60 of it is in the 1236 arenas where both live,
and there it eats as often as m (meals −0.12 ± 0.14) but walks 12.8 ± 1.8 m more a life, spends 0.30 ± 0.04 more,
touches 45 ± 5.5 s more and takes 2.0 ± 0.27 blows more: it bumps and wanders where m walks straight.

**Lessons.**

- What the camera would really see is worth giving the brain: the world hid dark mats, and that one hidden thing cost
  70 of 107 deaths.
- With the heading steady and the plates marked where they are seen, the dead-reckoned pose costs the mats' world
  little in deaths: 6 ± 4.5 of 1280 arenas.

**Decision.** d stays in the mats' world (letter d with m from now on). The realistic arm is
mdg0.02f4h0.01w0.00001b0.02: gyro calibrated while lying, the walls mending the heading, dark mats seen. f6 stays off.
Next: why it walks and bumps more (films of arenas where both live, m against mdg0.02f4hb).

**Addition** (08:04 on 2026-12-25): films of where the energy goes (runs/film222, pc2, nominal, 7200 s; the two arenas
where both live in which mdg0.02f4h0.01w0.00001b0.02 walked the most more than m: flat 4 arena 2000163, flat 5 arena
2000119). In 7200 s m walks 255 and 89 m, mdg0.02f4hb 481 and 353 m; most of the difference is exploring: m aims at
the frontier for 1259 and 480 s, almost all in the first 30 minutes, then lies on dark plates waiting; mdg0.02f4hb
aims at the frontier for 3659 and 1904 s, on and off all life, though it knows every plate of flat 4 by 3600 s. Its
map (runs/film222m, the same flat 4 arena, saved at 1800, 3600, 5400 and 7100 s) shows why: the told position
drifts, so floor seen free is written over walls drawn before; walls between rooms fade and doorways widen, which
opens new frontier and lets paths cut through walls (the extra blows).

![The robot's map in time, m above, mdg0.02f4hb below](images/exp221-maps.png)

So the next mend is the position: f2 (exp217) matched the rays' ends to its own map but with the heading wandering
its map smeared too; with the heading now steady, f2's position on f4's heading (f7) may hold.

## Experiment 222: walls the rays do not wear away (2026-12-25)

**Plan** (08:24 on 2026-12-25). With the told position drifting, the camera's and sonar's rays write free floor over
walls the robot drew before from another told place, and the walls between rooms fade (exp221's Addition): the
frontier opens again, the robot explores all life and cuts through walls. Two mends were smoked on the Mac (flat 5,
arena 2000117, 64 robots, 7200 s, spider.pose_error, the realistic arm). f7, f4's heading with f2's position
(commit dbc2bcd), is worse: 103 blows vs 58, score 2.67 vs 4.50, position off up to 3.8 m at 3600 s (the matching
jumps wrong); not run further. With `SPIDER_STICKY_WALLS` (letter y, commit 09e5749) a ray's free floor never takes a
cell held as an obstacle below OBSTACLE; only the body standing on it clears it. Smoke film (runs/film222y, flat 4
arena 2000163, the arena where mdg0.02f4h0.01w0.00001b0.02 walked the most more than m): the room walls hold to
7100 s as m's do; score 3.94 vs 4.98 for m and −5.06 without y, 27 blows vs 39 and 190.

![The map in time: m, mdg0.02f4hb, mdyg0.02f4hb](images/exp222-maps.png)

Arms, the mats' world, c38e20, k0, ten flats, `OUT=exp222`: pc2 `mdyg0.02f4h0.01w0.00001b0.02` and `mdy` (the
mend with the true pose: what holding walls costs where the map is right, e.g. a camera's false wall kept); pc1
`mdyf4h0.01w0.00001b0.02`. Against exp221's arms without y (mdg0.02f4hb 37 deaths, energy −0.696 vs m; md 32;
mdf4hb 48).

**Expected.**

1. mdyg0.02f4h0.01w0.00001b0.02's energy above mdg0.02f4h0.01w0.00001b0.02's by 2 err: 60 %.
2. Its deaths not above 37 by 2 err, paired: 75 %.
3. It dies fewer than 37: 45 %.
4. Where both live, it walks less in a life than mdg0.02f4h0.01w0.00001b0.02 by 2 err: 75 %.
5. mdy within 2 err of md (32) in deaths and energy: 60 %.
6. mdyf4h0.01w0.00001b0.02 dies fewer than mdf4h0.01w0.00001b0.02 (48) by 2 err: 35 %.

**Decision.** If items 1 and 2 hold, y stays in the brain (the realistic arm becomes mdyg0.02f4h0.01w0.00001b0.02)
and the gap left to m is next. If item 2 fails, films of the deaths y adds (walls doubled, a doorway sealed?). If
item 1 fails with item 4 holding, films of where the energy goes still.

**Actual** (09:11 on 2026-12-25; pc2, commit 09e5749; pc1's arm added at 14:41). A pose smoke that ended after the
plan was written already warned: with y, flat 5 arena 2000117 scored −1.77 vs 4.50 without it (25 dockings vs 37),
though its position was nearer (median 0.46 m vs 0.63 at 3600 s). Deaths of 1280 arenas, paired by arena:

| arm | deaths | stuck | paired | not slow | energy |
|---|---|---|---|---|---|
| md (exp221) | 32 | 2 | | 3 | |
| mdy | 53 | 6 | +21 ± 5.7 vs md | 15 | −0.138 ± 0.085 vs md |
| mdg0.02f4h0.01w0.00001b0.02 (exp221) | 37 | 4 | | 6 | |
| mdyg0.02f4h0.01w0.00001b0.02 | 179 | 77 | +142 ± 12.5 vs mdg0.02f4hb | 127 | −2.503 ± 0.169 vs mdg0.02f4hb |
| mdf4h0.01w0.00001b0.02 (exp221) | 48 | 10 | | 11 | |
| mdyf4h0.01w0.00001b0.02 | 168 | 80 | +120 ± 11.9 vs mdf4hb | 121 | −2.411 ± 0.170 vs mdf4hb |

![Deaths by arm and kind](images/exp222-deaths.png)

1. Does not hold: energy −2.503 ± 0.169.
2. Does not hold: +142 ± 12.5.
3. Does not hold: 179.
4. Does not hold: where both live (1094 arenas) it walks more, +24 ± 1.9 m a life, with +0.94 ± 0.34 blows; it
lies 263 s less.
5. Does not hold: +21 ± 5.7 deaths (energy −0.138 ± 0.085, within 2 err).
6. Does not hold: mdyf4hb (pc1 476-485) dies 168 vs mdf4hb's 48 (+120 ± 11.9; stuck 80 vs 10, cut off 34 vs
7); energy −2.411 ± 0.170.

**Lessons.** A wall kept where a drifting pose drew it is worse than one worn away: the map fills with walls the
robot cannot pass (stuck 77 vs 4; 37 of its deaths cut off vs 7), and even with the true pose the camera's false
walls, kept, kill 21 more. One arena's film (the one picked for the most extra walking) was the wrong test: it
showed what y mends, not what it costs elsewhere.

**Decision.** y stays off. The map cannot be mended by how it is written while the position it is written from
drifts; the position must be mended (a fix that does not jump as f2 and f7 do, e.g. small steps toward the match,
or the plates seen as landmarks), or old evidence must fade with time. No films of y's deaths: the kind (stuck,
cut off) says what kills.

## Experiment 223: the gyro's bias by kind of walking (2026-12-25)

**Plan** (14:52 on 2026-12-25). The Gyro session (wiki Robot-sessions) found the robot's heading drifts mostly by
what the legs do: five laps turning left in place read 7° short at full turn and 16° at half (the same angle in twice
the time), right 19° over: the bias turning is off the bias standing by −0.15 °/s left and +0.3 right. The worlds drew
one bias for the whole life (g0.02, a gyro calibrated lying). Commit c523eb1 adds a fourth `SPIDER_ODOMETRY` field
(letter v): each arena draws a further bias (normal, sd V °/s) for each kind of walking (turning left, turning right,
walking forward, back or sideways, by the command's largest part), its own generator. Walking's own bias was not
measured: the session's mixed 10-min walk ended 6.5° off the bias standing after it, so v draws for walking may be
too large (a harder world). Pose smoke on the Mac (spider.pose_error, flat 5 arena 2000117, 64 robots, 7200 s,
runs/pose219), heading off (median / 90th percentile, degrees) at 1800 s and score:

| arm | 300 s | 1800 s | 7100 s | position at 7100 s (m) | score |
|---|---|---|---|---|---|
| mdg0.02f4hb (exp221's) | 3 / 7 | 3 / 6 | 2 / 5 | 0.62 / 1.0 | 4.50 |
| mdg0.02v0.2, no fix | 25 / 62 | 86 / 162 | 90 / 162 | 4.36 / 10.1 | −1.42 |
| mdg0.02v0.2f4hb | 19 / 55 | 12 / 156 | 26 / 158 | 2.37 / 9.7 | −1.80 |
| mdg0.02v0.2f4h0.01w0.0005b0.2 | 8 / 39 | 4 / 95 | 5 / 107 | 1.58 / 6.9 | −1.49 |

With v the f4 filter's bias (wandering 0.00001° a decision) cannot follow the bias switching as the robot turns; let
to wander 50 times faster (w0.0005, the filter's default) with a prior of 0.2 it holds most robots but loses about
one in seven.

Arms, the mats' world (with dark mats), c38e20, k0, ten flats, `OUT=exp223`: pc2 `mdg0.02v0.2f4h0.01w0.00001b0.02`
(exp221's fix in the new world) and `mdg0.02v0.2f4h0.01w0.0005b0.2` (the looser filter); pc1
`mdg0.02v0.1f4h0.01w0.0005b0.2` (half the measured bias). Against exp221's mdg0.02f4h0.01w0.00001b0.02 (37 deaths)
and md (32, the true pose). No arm without a fix: the smoke shows it lost.

**Expected.**

1. mdg0.02v0.2f4h0.01w0.00001b0.02 dies more than mdg0.02f4h0.01w0.00001b0.02 (37) by 2 err, paired: 90 %.
2. mdg0.02v0.2f4h0.01w0.0005b0.2 dies fewer than mdg0.02v0.2f4h0.01w0.00001b0.02 by 2 err: 70 %.
3. mdg0.02v0.2f4h0.01w0.0005b0.2 dies 100 or fewer: 35 %.
4. mdg0.02v0.1f4h0.01w0.0005b0.2 dies fewer than mdg0.02v0.2f4h0.01w0.0005b0.2 by 2 err: 80 %.
5. mdg0.02v0.2f4h0.01w0.0005b0.2's energy within 2 err of mdg0.02f4h0.01w0.00001b0.02's: 10 %.

**Decision.** If item 3 holds, the looser filter becomes the realistic arm's (v0.2 stays in the world). Else the
filter learns a bias for each kind of walking (the brain knows its own commands), the next experiment; and the next
robot session measures walking's bias (forward, sideways, treading) and whether each gait's repeats, so v draws what
is there.

**Actual** (16:00 on 2026-12-25; pc2 and pc1, commit c523eb1, the pc1 arm partly 4a740f8: f4 without q is the same
code). Deaths of 1280 arenas (both worlds), paired by arena:

| arm | deaths | asleep / out of reach / stuck / astray | energy (both) |
|---|---|---|---|
| mdg0.02f4h0.01w0.00001b0.02 (exp221) | 37 | 11 / 1 / 4 / 21 | 11.262 |
| mdg0.02v0.2f4h0.01w0.00001b0.02 | 621 | 89 / 27 / 305 / 200 | 4.589 |
| mdg0.02v0.2f4h0.01w0.0005b0.2 | 436 | 49 / 18 / 233 / 136 | 5.668 |
| mdg0.02v0.1f4h0.01w0.0005b0.2 | 372 | 47 / 9 / 192 / 124 | 6.355 |

![exp223 deaths](images/exp223-deaths.png)

Left: deaths by kind. Right: the share of arenas dead by the arena's largest gait bias (|z| of its three draws).

1. Holds: +584 ± 24.3.
2. Holds: −185 ± 22.6.
3. Does not hold: 436.
4. Holds: −64 ± 19.1 (energy +0.687 ± 0.198).
5. Does not hold: −5.593 ± 0.224.

A bias for each kind of walking kills, and most deaths are stuck (305 of 621); likely (not yet seen in films) the
heading off for long smears the map, walls drawn where there is floor. The looser filter dies in 28 % of
arenas even where every gait's bias is small (|z| below 0.75), 25 % at half the bias: not the bias's size but the
filter that follows it so fast, or the position that drifts as the heading wanders, costs. Halving the bias takes
off only 64 deaths.

**Lessons.**

- A gyro whose bias changes with what the legs do is far worse for a heading fix than one steady bias, even ten times
  the size: the fix must know the kinds, or read the walls more often.
- The arm costs in the arenas with small biases too: the next mends must be judged there as well.

**Decision.** v0.2 stays in the world until the next robot session measures walking's bias. The mends were queued
before this Actual (exp224: the widened gate q3, the bias for each kind f8).

**Addition** (16:10 on 2026-12-25): films of three stuck deaths of mdg0.02v0.2f4h0.01w0.0005b0.2 where every gait's
bias is small (|z| below 0.75; runs/film223, pc1, nominal; flat 3 arena 2000102, flat 5 arena 2000120, flat 7 arena
2000120; each dies when it did in the run). The map (in the frame the robot is told) at three times, and the true
path over the 300 s before each:

![exp223 films](images/exp223-films.png)

The map keeps its right angles (the heading holds), but the true path runs over the map's walls and over cells it
never saw: the position it is told is 1 to 3 m off within 300 to 600 s, and it bumps into walls it thinks are
elsewhere. The heading mend is not enough; the position must be mended too.

## Experiment 224: a filter that knows it may be lost (2026-12-25)

**Plan** (15:25 on 2026-12-25). exp223's first arms (pc2, eight flats of ten in) show the bias by kind of walking
kills: mdg0.02v0.2f4hb dies 469 times where exp221's mdg0.02f4hb dies 24, the looser filter 311. Pose smokes (Mac,
flat 5 arena 2000117, 64 robots, 7200 s, runs/pose219) of two mends, commit 4a740f8. f8 is f4 with a bias for each
kind of walking, by the brain's own last command (it knows what its legs did). `SPIDER_POSE_GATE=K` (letter q) widens
the Kalman filter's gate (20°) to K times the spread it expects of a reading (its heading's variance and R_OFF's 12°),
up to 44°: robots got lost early, the heading beyond 20° before the bias was learnt, and never read the walls again.
Heading off (median / 90th percentile, degrees), share more than 45° off, position (median, m):

| arm (all mdg0.02v0.2 but the first two) | 300 s | 1800 s | 7100 s | lost at 7100 s | position at 7100 s |
|---|---|---|---|---|---|
| mdg0.02f4hb (no v) | 3 / 7 | 3 / 6 | 2 / 5 | 0 % | 0.62 |
| mdg0.02f8hbq3 (no v) | 2 / 7 | 3 / 5 | 2 / 5 | 0 % | 0.68 |
| f4h0.01w0.0005b0.2 | 8 / 39 | 4 / 95 | 5 / 107 | 19 % | 1.58 |
| f4h0.01w0.0005b0.2q3 | 4 / 16 | 4 / 8 | 3 / 10 | 3 % | 1.82 |
| f8h0.01w0.00001b0.2 | 5 / 40 | 4 / 82 | 3 / 97 | 17 % | 1.48 |
| f8h0.01w0.00001b0.2q3 | 5 / 17 | 4 / 12 | 2 / 12 | 5 % | 1.81 |
| f8h0.01w0.0005b0.2 | 5 / 42 | 3 / 74 | 2 / 65 | 14 % | 1.69 |
| f8h0.01w0.0005b0.2q3 | 5 / 18 | 3 / 10 | 3 / 13 | 8 % | 1.82 |

The gate does most; a bias for each kind adds little in the heading. The position still drifts three times
exp221's (1.6-1.8 m vs 0.6): a few degrees off over long walks.

Arms, the mats' world (with dark mats), c38e20, k0, ten flats, `OUT=exp224`, pc2: `mdg0.02v0.2f4h0.01w0.0005b0.2q3`,
`mdg0.02v0.2f8h0.01w0.0005b0.2q3`, and `mdg0.02f4h0.01w0.00001b0.02q3` (the gate in exp221's world: what it costs
where the bias is one). Against exp223's mdg0.02v0.2f4h0.01w0.0005b0.2 and exp221's mdg0.02f4h0.01w0.00001b0.02 (37).

**Expected.**

1. mdg0.02v0.2f4h0.01w0.0005b0.2q3 dies fewer than mdg0.02v0.2f4h0.01w0.0005b0.2 by 2 err, paired: 85 %.
2. It dies 100 or fewer: 30 %.
3. mdg0.02v0.2f8h0.01w0.0005b0.2q3 dies fewer than mdg0.02v0.2f4h0.01w0.0005b0.2q3 by 2 err: 30 %.
4. mdg0.02f4h0.01w0.00001b0.02q3 within 2 err of 37, paired with exp221's arm: 75 %.

**Decision.** If item 1 holds and item 4 holds, q3 joins the fix. If the best arm still dies more than 100, the
position is the next mend (the plates as landmarks the fix walks toward in small steps, or old map evidence fading),
and the next robot session measures walking's own bias, so v draws what is there; f8 joins only if item 3 holds.

**Actual** (16:15 on 2026-12-25; pc2, commit 4a740f8). Deaths of 1280 arenas (both worlds), paired by arena:

| arm | deaths | asleep / out of reach / stuck / astray | paired | energy (both) |
|---|---|---|---|---|
| mdg0.02f4h0.01w0.00001b0.02 (exp221) | 37 | 11 / 1 / 4 / 21 | | 11.262 |
| mdg0.02f4h0.01w0.00001b0.02q3 | 70 | 15 / 2 / 19 / 34 | +33 ± 7.3 vs exp221's | 10.475 (−0.787 ± 0.114) |
| mdg0.02v0.2f4h0.01w0.0005b0.2 (exp223) | 436 | 49 / 18 / 233 / 136 | | 5.668 |
| mdg0.02v0.2f4h0.01w0.0005b0.2q3 | 441 | 45 / 16 / 251 / 129 | +5 ± 19.4 vs exp223's | 4.630 (−1.038 ± 0.190) |
| mdg0.02v0.2f8h0.01w0.0005b0.2q3 | 412 | 49 / 24 / 212 / 127 | −24 ± 19.0 vs exp223's | 4.803 (−0.866 ± 0.194) |

![exp224 deaths](images/exp224-deaths.png)

Left: deaths by kind. Right: the share of arenas dead by the arena's largest gait bias (the arms without v binned by
the same draws, which they do not use).

1. Does not hold: +5 ± 19.4.
2. Does not hold: 441.
3. Does not hold: −29 ± 18.0.
4. Does not hold: +33 ± 7.3.

The gate keeps more headings (the smokes: lost 3 % vs 19 %) but saves no lives, and where the bias is one it costs 33
deaths: a widened gate lets the cloud's wrong turns in too. The deaths are where the films of exp223 put them: the
position.

**Lessons.**

- Keeping the heading is not keeping the pose: with the heading within a few degrees, the position still drifts 1.5
  to 2 m and the robot dies stuck on walls its map holds elsewhere.

**Decision.** q3 and f8 stay off. The next mend is the position: f7's shift (the cloud matched to the fix's own map
of walls), whose smoke with q3 keeps every heading and the position 1.1 m off at 1800 s against 1.4; its reach and
shares are tried in pose smokes first (exp225).

## Experiment 225: the position matched to the fix's own map of walls (2026-12-25)

**Plan** (16:27 on 2026-12-25). Films of exp223 (Addition there) show the stuck robots die with the heading kept and
the position 1 to 3 m off. f7 is f4 (the Kalman heading) with f2's shift: every 5 decisions the cloud of wall ends is
matched to the fix's own map of walls within 0.3 m (SHIFT), and the position moves half way (SHIFT_GAIN) when the best
shift beats none by 5 ends (SHIFT_LEAST), each metre costing 2 (SHIFT_COST). In the exp217 era f7 jumped up to 3.8 m;
since then the heading holds. Pose smoke (as exp224's, mdg0.02v0.2 h0.01w0.0005b0.2 with q3): position 1.09 m off
at 1800 s and 1.50 at 3600 s, against f4's 1.37 and 1.81, no heading lost. Commit 4732f77 adds
`SPIDER_POSE_SHIFT=REACH,GAIN[,LEAST[,COST]]` (letter `xR_G[_L[_C]]`); smokes of other shifts run on the Mac.

Arms, the mats' world (with dark mats), c38e20, k0, ten flats, `OUT=exp225`, the default shift:
`mdg0.02v0.2f7h0.01w0.0005b0.2` (pc2), against exp223's mdg0.02v0.2f4h0.01w0.0005b0.2 (436), and
`mdg0.02f7h0.01w0.00001b0.02` (pc1), against exp221's mdg0.02f4h0.01w0.00001b0.02 (37): what the shift costs where the
bias is one.

**Expected.**

1. mdg0.02v0.2f7h0.01w0.0005b0.2 dies fewer than 436 by 2 err, paired: 55 %.
2. It dies 250 or fewer: 15 %.
3. mdg0.02f7h0.01w0.00001b0.02 dies no more than 37 plus 2 err, paired: 45 %.

**Decision.** If item 1 holds, f7 joins the fix and the smokes' best shift gets arms of its own; if item 3 fails, the
shift cannot be kept only where the gait bias is large (the brain does not know it), so its reach or least gain is
tightened first. If item 1 fails, the position is mended at the plates instead (the plate's mark taken
in small steps, not f6's snap).

**Actual** (17:59 on 2026-12-25; 0 of 3). Both arms ran as planned (pc2 the v arm, pc1 the other; runs/exp225).

![exp225: deaths by arm and kind, and by the arena's gait bias](images/exp225-deaths.png)

1. Does not hold: 942 against 436, +506 ± 24.7 paired.
2. Does not hold: 942.
3. Does not hold: 625 against 37, +588 ± 24.3 paired.

The shift kills in both worlds, and mostly asleep (250 against 11 where the bias is one): the robot lies down
0.28 m from the plate (median; 10 % of them 0.63 m or more) against f4's 0.08. The shift moves the position, but the
plates' marks stay where they were taken, so the robot lies down where its map puts the plate, off the plate itself.
The smokes did not show it, as they measure the position against the truth, not against the marks; and the shift did
not even mend that (no bias: 0.53 m at 3600 s against f4's 0.63, the p90 1.82 against 1.19, worse early: 0.32 at
300 s against 0.19), while the blows nearly doubled (103 against 58).

**Lessons.**

- A position mend must keep the position and the plates' marks together: moving one against the other costs more
  than any drift it mends. The pose smokes judge the position against the truth and miss it; a mend's smoke must count
  the robots lying off their plates too.

**Decision.** f7 stays off. The plan's rule: the position is mended at the plates, which by its nature keeps the
marks and the position together (the plate as the anchor, in small steps, not f6's snap).

## Experiment 226: the position anchored at the plates where the gait bias is large (2026-12-25)

**Plan** (18:04 on 2026-12-25). exp225's rule: the position is mended at the plates. f6 (f4 with the anchor: as it
starts to charge, the position goes to the nearest known plate's mark within 1.5 m) cost 16 deaths where the bias is
one (exp221: 53 against 37), but it was never tried where each gait has its own bias (v), where the position drifts
1.5 to 2 m and f4 dies 436 times (exp223). The anchor keeps the position and the marks together by its nature (the
lesson of exp225). Commit fc0c4b4 adds `SPIDER_POSE_ANCHOR=REACH,GAIN` (letter `aR_G`): a share of the way only, so
the walls in the map jump less.

Arms, the mats' world (with dark mats), c38e20, k0, ten flats, `OUT=exp226`: `mdg0.02v0.2f6h0.01w0.0005b0.2` (pc2;
the full way) and `mdg0.02v0.2f6h0.01w0.0005b0.2a1.5_0.3` (pc1; 0.3 of the way), each against exp223's
mdg0.02v0.2f4h0.01w0.0005b0.2 (436).

**Expected.**

1. The full anchor dies fewer than 436 by 2 err, paired: 55 %.
2. The 0.3 anchor dies fewer than 436 by 2 err, paired: 50 %.
3. The 0.3 anchor dies fewer than the full one: 50 %.
4. Of the better arm's asleep deaths, the median lies within 0.15 m of its plate: 70 %.

**Decision.** If either arm holds item 1 or 2, the better one is run where the bias is one too (against exp221's 37):
within 2 err there, it joins the fix. If neither holds, the position is not the anchor's to mend: next a world with
the measured gait biases (walking about 0, turns about 0.2 °/s, Overhead session) to learn how many deaths the real
robot's bias costs before any more mends.

**Actual** (1 of 4, 19:10). Neither anchor holds: the full one dies 433 (−3 ± 16.7 paired with 436), the 0.3 one 406
(−30 ± 16.8, 1.8 err; −27 ± 16.5 against the full one, so item 3 holds only by count). The asleep deaths lie a median
0.82 m from their plate (full), 0.86 (0.3), 0.80 (f4): the anchor acts only as charging starts, when the robot is on a
plate already, and cannot help one that lies down off it. Both do a little better where the bias is small (the right
panel).

![exp226: deaths by arm and kind; share dead by the arena's largest gait bias](images/exp226-deaths.png)

**Decision.** The anchor stays off. The v0.2 world is set aside: the Overhead session measured no such bias, but a turn
scale, which exp227 found costs f4 123 deaths where the walls are its only help; that is mended first (exp228).

## Experiment 227: the gyro's measured turn scale (2026-12-25)

**Plan** (18:11 on 2026-12-25). The Overhead session read the gait biases with a camera: walking adds about 0, while
turning left adds −0.21 °/s and right +0.20 at about 27 °/s, as the Gyro session saw. Opposite signs of one size are a
scale: the gyro reads turns about 0.8 % short. exp223's v0.2 (an independent bias for each kind of walking, sd 0.2
°/s, walking too) overstates it. Commit 319851a adds `SPIDER_GYRO_SCALE=MEAN,SD` (letter `eM_S`): each arena's gyro
reads every turn times 1 + a normal fraction. How many deaths does the real robot's gyro cost f4?

Arms, the mats' world (dark mats), c38e20, k0, ten flats, `OUT=exp227`, pc2: `mdg0.02e-0.008_0.004f4h0.01w0.00001b0.02`
(the measured scale, sd a guess) and `mdg0.02e0_0.02f4h0.01w0.00001b0.02` (a stress: a scale of sd 2 %, no mean),
each against exp221's mdg0.02f4h0.01w0.00001b0.02 (37) and md (31, the true pose).

**Expected.**

1. The measured scale dies within 2 err of exp221's 37, paired: 75 %.
2. The measured scale dies within 2 err of the true pose (31): 60 %.
3. The 2 % stress dies more than 37 by 2 err: 50 %.

**Decision.** If item 1 holds, the real robot's gyro is f4's to carry, and the pose work goes on to the moved mats
(owners move them weekly or monthly): a knob that moves a mat now and then, with the anchor checked by the walls. If
it fails, the scale is mended first (f4 learns it from the walls, as it does the bias).

**Actual** (0 of 3, 19:02). The measured scale costs f4 dearly: 160 deaths against exp221's 37 (+123 ± 11.8 paired,
robust 101, nominal 59 against 1), 4.5 times the true pose's 32; the 2 % stress dies 425 (+388 ± 19.8). Mostly stuck
(96 of 160): the walls drawn in a turned frame close the ways. By the arena's draw the deaths follow the scale's size:
with the measured mean, the arenas whose gyro reads 1.2 % short or more die 26 % of the time, those near 0.4 % short 3
%; with the stress both signs kill alike, 64 % beyond 2 %. f4's bias cannot follow it: a scale's drift turns back as
the robot turns back.

![exp227: deaths by arm and kind; share dead by the arena's turn scale draw](images/exp227-deaths.png)

**Decision.** The real robot's gyro is not f4's to carry: the scale is mended first. Commit b91eb19 adds f9: f4's
Kalman filter with a third state, the turn scale (prior sd 1 %), each decision's told turn adding that share of itself
to the heading's error (tested: turning 300° each way in turn with a 2 % scale, it learns −0.018 of −0.020 and holds
the heading within 0.23° against f4's 1.6°). The moved mats wait for it.

## Experiment 228: the gyro's turn scale mended (2026-12-25)

**Plan** (19:02 on 2026-12-25). exp227 found the measured turn scale costs f4 123 deaths. f9 (commit b91eb19) keeps
the scale in the Kalman filter. Arms, the mats' world (dark mats), c38e20, k0, ten flats, `OUT=exp228`, pc2:
`mdg0.02e-0.008_0.004f9h0.01w0.00001b0.02` (the measured scale; against exp227's f4, 160, and exp221's f4 without a
scale, 37), `mdg0.02e0_0.02f9h0.01w0.00001b0.02` (the 2 % stress; against exp227's 425) and
`mdg0.02f9h0.01w0.00001b0.02` (no scale; against exp221's 37: what the third state costs where there is none).

**Expected.**

1. f9 dies fewer than f4's 160 by 2 err where the scale is measured: 85 %.
2. There it dies within 2 err of 37: 45 %.
3. f9 dies fewer than 425 by 2 err in the stress: 85 %.
4. With no scale, f9 dies within 2 err of 37: 80 %.

**Decision.** If items 1 and 4 hold, f9 replaces f4 as the fix. If item 2 fails, what is left is looked for in the
dead arenas' heading error (spider.pose_error) before the moved mats.

Added at 19:10, pc1 (idle): `mdg0.02e-0.008_0.004f9q3h0.01w0.00001b0.02`, f9 with the gate widened to 3 times its
spread (exp224's q3), so a heading lost far is still read: 5. it dies fewer than f9 alone where the scale is
measured: 40 %.

**Actual** (2 of 5, 20:06). f9 halves what the scale costs but keeps a cost of its own. Where the scale is measured it
dies 104 (−56 ± 12.5 paired with f4's 160; item 1), still +67 ± 9.2 over 37 (item 2 fails). In the 2 % stress 165
(−260 ± 19.4 with 425; item 3). With no scale 86, +49 ± 8.2 over f4's 37 (item 4 fails): its own estimate of the
scale wanders (spread 0.6 % across robots in the smoke) and costs about what a scale of that size does. q3 does worse,
168 (+64 ± 13.4 with f9; item 5 fails). By the arena's draw (right) f9 is flat at 5–10 %: it no longer cares what the
scale is, but never reaches f4's floor.

![exp228: deaths by arm and kind; share dead by the arena's turn scale draw](images/exp228-deaths.png)

**Decision.** f9 is not the fix: the walls tell the heading too roughly (12°) to learn a scale under 1 %. The scale is
the gyro's, so it is calibrated once on the robot instead (exp229 asks how well).

## Experiment 229: how well the gyro's turn scale must be calibrated (2026-12-25)

**Plan** (19:52 on 2026-12-25). exp228 (pc2's arms; Actual to come with pc1's) shows f9 learns the scale only in
part, and its estimate is itself noisy: a smoke (flat 5, arena 2000133, 64 robots, 1800 s) has the learned scale
spread 0.6 % (sd) across robots from 300 s on, with no scale in the world or with the measured one, its median
reaching −0.6 % of −0.8 % at 1500 s. The walls read the heading to 12° (R_OFF), and a scale shows only over a large
net turn one way. The real robot's scale is its gyro's and was measured (−0.8 %, the Overhead session; the Gyro session's
−0.148 and +0.3 °/s turning left and right point the same way): it can be calibrated once and taken off in the robot's
code, leaving f4 a residual. exp227's right panel has arenas whose scale is within about 0.4 % die no more than with none. How small
must the residual be?

Arms, the mats' world (dark mats), c38e20, k0, ten flats, `OUT=exp229`, pc2, f4 as in exp221:
`mdg0.02e0_0.002f4h0.01w0.00001b0.02` (a residual of sd 0.2 %) and `mdg0.02e0_0.004f4h0.01w0.00001b0.02` (0.4 %), each
against exp221's f4 with no scale (37).

**Expected.**

1. sd 0.2 % dies within 2 err of 37: 75 %.
2. sd 0.4 % dies within 2 err of 37: 40 %.

**Decision.** The largest residual within 2 err of 37 is what a calibration on the real robot must reach (the Overhead
rig measures it, or the robot spins in place and reads the walls); f4 stays the fix, with the gyro's scale taken off
before it. If even 0.2 % costs more, the scale must be learned better than f9 does (its readings are correlated and
it trusts them too much).

Added at 20:06, pc1 (idle): `mdg0.02e0_0.001f4h0.01w0.00001b0.02` (sd 0.1 %): 3. it dies within 2 err of 37: 85 %.

Added at 21:05, pc1: all three arms cost the nominal worlds about the same (9-11 deaths against exp221's 1), whatever
the residual's size, and 0.1 % costs more than 0.2 %: the cost may come from the code since exp221 (commits fc0c4b4
to 242041c), not the scale. A control, `mdg0.02f4h0.01w0.00001b0.02` (exp221's f4) again at 242041c. 4. It dies within
2 err of exp221's 37 (the code changed nothing for it): 70 %. If it does, the arms are judged against exp221 as planned;
if not, against it.

Changed at 21:21: the control is not one. Its first three flats came out death for death as exp221's (and exp230's
arms pair with exp221 to ±1-2 until their mats move): the sim is deterministic, so a rerun only repeats exp221. Any
change to the turns, however small, sends the robots down other paths over 6 hours, and f4's 37 is one draw that its
settings (hH wW bB) were picked on, so it may be lucky. The control is now a scale with no physical meaning, sd 0.001 %
(`mdg0.02e0_0.00001f4h0.01w0.00001b0.02`, pc1) and again with sd 0.002 % (`...e0_0.00002...`, pc2): how much any
reshuffling alone costs. 4. Both die within 2 err of each other: 75 %. 5. They die more than 37 by 2 err or more (the
three arms' cost is the reshuffling's): 55 %. The arms are judged against the two controls' mean.

**Actual** (2 of 5, 22:20). Reshuffling alone costs a little: the controls die 42 (sd 0.001 %) and 44 (0.002 %),
+5 ± 5.6 and +7 ± 5.4 paired with f4's 37 (item 5 fails), +2 ± 6.0 with each other (item 4). sd 0.2 % dies 49, +12 ±
6.0 with f4, at the edge of 2 err (item 1), and +7 ± 6.4 / +5 ± 6.6 with the controls. sd 0.1 % dies 56, +19 ± 6.6
(item 3 fails), +14 ± 6.6 / +12 ± 7.1 with the controls; sd 0.4 % 59, +22 ± 6.6 (item 2 fails), +17 ± 7.1 / +15 ± 6.9.
0.1 % costing more than 0.2 % says that one arm's paired difference wanders by about ±7: with the controls' 43 as the
base the three arms cost +13, +6 and +16, which cannot be ordered below 0.4 %. By the arena's draw (right) only 0.4 %
dies more at both ends (z beyond ±1, a scale beyond 0.4 %): 4-5 % of such arenas against 0-2 % for f4 and the
controls. 0.1 % dies 4.5 % at z below −1 but 0.5 % above 1 (both ends a scale beyond 0.1 %): the lottery.

![exp229: deaths by arm and kind; share dead by the arena's turn scale draw](images/exp229-deaths.png)

**Lessons.** A rerun of the same settings is no control: the sim is deterministic. A knob of no physical meaning
(a scale of 0.001 %) reshuffles the paths and shows the noise floor: about ±6 deaths in 1280 arenas paired. A change
smaller than that cannot be judged on ten flats alone.

**Decision.** A residual scale up to about 0.2 % costs no more than the reshuffling; 0.4 % does, and in the arenas
where it is large. The Scale session measured the robot's scale to ±0.09 % (−0.91 %, `walk_brain.GYRO_SCALE`, commit
f127e47), well inside that: the scale is taken off on the robot, and f4 stays the fix with no scale in the world.

**Addition** (22:40, asked by the user: why did the 0.1 % arm cost more than the 0.2 % one?). Each arena draws its own
scale (sd × z, z the same in every arm), so the five arms together give each arena's true scale error. Pooled, the
share that dies where exp221 lives, by that error:

![exp229 dose](images/exp229-dose.png)

Up to 0.4 % the shares (1.2-2.6 %) scatter round the controls' 1.5 % by a little over their errors and do not grow with
the error; above 0.4 % it is 4.4 % ± 1.0, half of it stuck. The 0.1 % arm's extra deaths lie mostly in arenas whose own
error is under 0.05 % (a fifth of a degree for a full turn), as many as in its largest: they are chance, the arm one
draw of the same reshuffling a control gets (about 2 err). The code is not to blame: the arms ran at 319851a/b91eb19,
the controls at 242041c, and what changed between leaves f4's numbers as they were (the scale term is 0 without f9).
Every arm, the controls too, ends six hours away from exp221's (5 of 1280 equal), so a control is a full reshuffle.
What costs is a scale over 0.4 %, and mostly by getting stuck; why stuck is a guess not checked on films: a robot
turning to get free turns a lot, and its heading slips by the scale times each turn.

## Experiment 230: a mat moved by its owner (2026-12-25)

**Plan** (20:37 on 2026-12-25). Chargers should be placed anywhere and movable; owners move a mat weekly to monthly
(the user's guess). Until now no mat ever moved in the sim. Commit 242041c adds `SPIDER_MATS_MOVE=NEAR,FAR[,EARLY,LATE]`
(letter `jN_F`): in each arena one mat, once, at a time drawn between 1 and 5 hours, goes NEAR to FAR m from where it
lay, onto floor a mat may lie on, 1.5 m from the others (spider.flat.mat_moves). One move in six hours is far more than
an owner makes: a stress. A smoke (flat 5, arena 2000133, the true pose, a move at 171 s of 0.6 m) charged on the moved
mat at 723 s. A near move (0.3 to 1.5 m) leaves the mark close to the mat, which the camera sees anew; a far one leaves
a mark with nothing at it.

Arms, the mats' world (dark mats), c38e20, k0, ten flats, `OUT=exp230`, pc2: `mdj0.3_1.5` (the true pose, a near move;
against exp221's md, 32), `mdj1.5_6` (a far move; against 32), `mdg0.02f4h0.01w0.00001b0.02j0.3_1.5` (f4, the gyro's
bias, a near move; against exp221's 37).

**Expected.**

1. A near move, the true pose: within 2 err of 32: 65 %.
2. A far move, the true pose: within 2 err of 32: 50 %.
3. A near move with f4: within 2 err of 37: 55 %.

**Decision.** If all hold, a moved mat costs nothing the brain cannot carry, and the pose's next step is the real
robot's (the gyro's scale calibrated, exp229). A cost goes to where it comes from, the deaths' classes and where the
dead lay (the old mark or the new mat), before any mend.

**Actual** (2 of 3, 21:23). A near move costs nothing; a far one a little, once in six hours.

![exp230's deaths by arm and kind](images/exp230-deaths.png)

1. A near move, the true pose: 33, +1 ± 1.0 paired with exp221's md: yes.
2. A far move: 40 (38 robust, 2 nominal), +8 ± 2.8: no. Of the 8 new deaths 7 are asleep,
   3 of them within 0.1 m of a lit mat (none in md): a robust world's charge works only by chance at each lying down,
   and a robot that lies down on a mat its memory does not hold seems not to get up and try again (a guess from the
   death lines, not yet checked step by step). One is stuck, the rest asleep away from any lit mat.
3. A near move with f4: 39, +2 ± 2.0 paired with exp221's 37: yes.

The runs pair with exp221 arena by arena (±1-2) until the mat moves: the sim is deterministic, and the moves come late
(1-5 hours in), which is why the paired errors are this small.

**Decision.** Moved mats are not what the pose work must solve first: an owner's weekly move (about 4 % of six-hour
episodes) would cost a far move's 8 deaths × 0.04, under one. The teacher not getting up from a mat it does not know
goes on the list for the teacher's plate memory (charging where no plate is held should add one there, and a lying
down that does not charge should be tried again); not mended now.

## Experiment 231: the pupil in the mats' world (2026-12-25)

**Plan** (22:30 on 2026-12-25). The README's film shows exp207's pupil, but in the old world: tags on the walls, the
pose known. The robot is to live with mats and its own gyro, the world exp221's teacher lives in
(`mdg0.02f4h0.01w0.00001b0.02`: dark mats seen, a gyro bias of sd 0.02 °/s, the walls' Kalman fix). This distils
c38e20 in that world, as exp207 did in the old one: `pc/pupil.sh` (cc5d7be) takes `WORLD_TAGS`, which sets the
world for the distil, the fits and the deaths alike (the pose fix runs inside the brain, so the pupil gets the same
mended pose the teacher does). A smoke (one round of 8 episodes of 900 s) distils in it.
Arms: `EXP=exp231 FUSED=1 WORLD_TAGS=mdg0.02f4h0.01w0.00001b0.02 FLATS="1 3 4 5 2 6 7 9"`, c38e20
(`MIFOD5KG35B50L05Z60U4Pnc38e20`), tag Ut, seeds 1 and 2 on pc2, 3 on pc1. On these eight flats the teacher in this
world dies 30 (exp221; in the old world 51), exp207's pupil s1 in the old world 52 (seeds 52, 53, 57).

**Expected.**

1. The three seeds' mean dies within 2 err (paired) of the teacher's 30, under 43: 50 %.
2. Each seed dies fewer than its old world's mean 54: 70 %.
3. The pupils die asleep more than the teacher (7 of 30), as exp207's did: 75 %.
4. The seed with the fewest deaths lives the six hours in the home flat's arena 2000143 on six legs in MuJoCo: 70 %.

**Decision.** The seed with the fewest deaths is filmed on six legs (`spider.body3d teacher`) in the home flat and
replaces the README's film, its numbers beside it. If item 1 fails, films of the pupils' deaths where the teacher
lives (as exp211's) tell what it has not learnt.

**Actual** (1 of 4; item 4 not run; 00:32 on 2026-12-26). The pupils die 63, 194 and 73 times against the
teacher's 30 (mean 110; paired +33 ± 7.0, +164 ± 13.3, +43 ± 7.8), energy 0.42-1.74 below it. Seed 3's deaths in
flats 3 4 5 2 6 7 9 ran on pc2 (4431-4437), moved from pc1 before they started (564 killed waiting at the gate, 565-570
removed), the same commands; flat 1 ran on pc1.

![exp231 deaths](images/exp231-deaths.png)

1. Mean within 2 err of 30: no (110).
2. Each seed under 54: no (63, 194, 73).
3. More asleep than the teacher (7): yes (20, 166, 22).
4. Not filmed: the pupils are not the showcase.

Where they differ from exp207's: s2 dies asleep (166), and s1 and s3 get stuck in the nominal world (8 and 11, the
teacher 0). The champions are early rounds: s2's is round 0 (one round of training), s1's and s3's round 2. Distil
keeps the round with the best test (16 episodes), and in this world the test does not rise with the rounds: from round
0 on it wanders 8.4-10.6 (s1 9.92 8.90 10.62 10.01 9.29 9.41 10.29 9.74), while in exp207's world round 0 scored
3.5-5 and the champions were rounds 7, 6 and 7. So the test picks by chance among rounds, and picked the least trained.

**Decision.** Before films, exp232 checks the selection: each seed's last round (round7.npz) in the same deaths.

## Experiment 232: the pupils' last round in the mats' world (2026-12-26)

**Plan** (00:32 on 2026-12-26). Each exp231 seed's round 7 (rules' share 0.008, the most trained), grafted with
exp93-memory's forgetting as pupil.sh does, its deaths in the same eight flats and world on pc2 (s3's round 7 sent from
pc1), to `runs/exp232d/PWF8DKCRSMIFOD5KG35B50L05Z60U4Pnc38e20UtT-sN-r7-{f}-k0-mdg0.02f4h0.01w0.00001b0.02`.

**Expected.**

1. Each seed's round 7 dies fewer than its exp231 champion: 70 %.
2. The mean under 43 (within 2 err of the teacher's 30): 30 %.
3. The best seed dies 45 or fewer: 45 %.
4. No seed stuck more than 3 times in the nominal world: 40 %.

**Decision.** If item 1 holds for two seeds or more, distil's choice by its test misleads in this world: the
pupils are judged by their last round (or a bigger test) from now on, and the best round 7 is filmed for the README
if it passes item 3. Else the pupil cannot yet copy the teacher in this world, and films of its stuck and asleep
deaths where the teacher lives come next.

**Actual** (1 of 4, 01:10 on 2026-12-26). Round 7 dies 57, 60 and 47 times (exp231's champions 63, 194, 73; the
teacher 30), paired with the teacher +27 ± 7.1, +30 ± 6.5, +17 ± 6.2. Seed 3's round 7 is the first pupil whose
energy is within error of the teacher's (-0.09 ± 0.12). Seed 3's deaths first failed at once (its round7.npz was sent
to pc2 without args.json) and were queued again, unchanged, once it was sent.

![exp232 deaths: c the exp231 champions, r their round 7](images/exp232-deaths.png)

1. Each round 7 dies fewer than its champion: yes, though s1's 57 against 63 is within noise; s2's and s3's are not.
2. The mean under 43: no (55).
3. The best 45 or fewer: no, just (47).
4. Stuck at most 3 in the nominal world: no (5, 6, 5; the teacher 0).

What is left against the teacher: stuck where it lives (nominal 5-6 each, robust 6-14), and seed 2's astray in slow
arenas (25). Seed 2's asleep deaths fall from 166 to 16 (the teacher 7).

**Decision.** By the plan's rule, pupils are judged by their last round from now on: distil's champion by a
16-episode test is a lottery in this world. No film yet (item 3 missed by two); films of round 7's stuck deaths
where the teacher lives come next, to tell what it has not learnt.

## Experiment 233: where round 7 dies stuck and the teacher lives (2026-12-26)

**Plan** (01:16 on 2026-12-26, before looking at the rows). No new runs at first: exp232's round 7 of seeds 1-3 die
stuck 20, 13 and 17 times, the teacher (f4, exp221) 4. Take each of their stuck deaths in an arena and world where f4
lives and read its deaths.tsv row (from its last wake: `walked`, `touching`, `blows`, `crossed`: its own way to the
goal crossing cells its map holds as obstacles) and the death's picture the run saved.

**Expected.**

1. At least half got stuck within 1 m of where they last woke (`walked` under 1 m): 35 %.
2. At least half had their way to the goal cut off in their map (`crossed` above 0): 30 %.
3. At least a third of these deaths lie in arenas where two or more seeds die stuck: 40 %.

**Decision.** If item 1 holds, the pupil gets stuck getting up and off its plate, the decisions distil leaves
untaught with Ut (`--skip-rising-sleep`, `--skip-lying-motion`), so they come back taught. If item 2, the map,
shared with the teacher, is not the pupil's fault, and the teacher's stuck rows are read the same way. Else films of
four such arenas, pupil and teacher (`pc/pupil_films.sh`, `pc/teacher.sh films`), as exp211's.

**Films (planned at 01:17, after the rows, before any film).** All three items fail (in the Actual), so the films:
four nominal arenas where round 7 dies stuck and the teacher lives, the two touching most: flat 5 2000134 (seed 1),
flat 2 2000125 (seed 3), flat 2 2000158 and flat 5 2000116 (seed 2), 7500 s each, and the teacher in the same four,
pc2 to runs/film233 (`pc/pupil_films.sh` with WORLD_TAGS, new, and `pc/teacher.sh films`). Expected:

1. The films die as the rows (within 5 s): 85 %.
2. In at least 3 of 4, the pupil's last 300 s stay within 1 m of one spot (it pushes on where it is): 55 %.

**Actual** (2 of 5, 01:30 on 2026-12-26). Round 7 dies stuck 45 times where f4 lives (19, 12 and 14 by seed). They
last woke on a plate (44 of 45 within 0.1 m), 34 with the battery at 0.9 or more, walked 6-49 m from there (median 33)
and died 106-452 s later (median 331), touching 26-100 % of their last 300 s.
The films (pc2 4465-4472) die at the rows' seconds; the teacher lives all 7500 s in the four.

![exp233: round 7 (red), the teacher (green); flat 5 2000134, 2000116; flat 2 2000125, 2000158](images/exp233-films.png)

1. Stuck within 1 m of their last wake: no, none (the least 6.2 m).
2. Their way to the goal cut off in their map: no (9 of 45).
3. A third in arenas where two or more seeds die stuck: no (8 of 45).
4. Films die as the rows: yes (2677, 2573, 7146, 2199 s).
5. The last 300 s within 1 m of one spot in 3 of 4: yes (within 0.05-0.10 m in three).

The three that stay put touch in every decision of their last 300 s and push on: forward 0.19-0.33 on average
(backing off at most -0.13 to -0.42 now and then), sideways -0.12 to +0.68, hardly turning. Two make for a lit plate
(seed 2 in flat 2 with it 0.45 m off; seed 2 in flat 5 in bathroom 2), seed 3 in flat 2 for a dark one.
The fourth, seed 1 in flat 5, leaves the flat by the living room's corner and dies 0.6 m outside, 326 decisions past
the outline; the teacher never passes it in the same arena.

**Lessons.** The pupil does not die stuck where it got up, nor where its map cuts the way off: it walks far, and then
cannot leave a wall or a corner it is pressed against, where the teacher backs off an echo within 0.3 m. Such
decisions are few in what it is taught: awake is 13 % of them, and its awake motion agrees with the teacher's within
0.1 in 86 % (exp231 seed 3's fit, `--robust 0`), against 99.6-100 % asleep.

**Decision.** exp234: the awake decisions at a wall weigh more in the fit (`--wall-weight`, new).

## Experiment 234: the decisions at a wall weigh more (2026-12-26)

**Plan** (01:37 on 2026-12-26). distil's new `--wall-weight W`: an awake decision with an echo within 0.6 m (twice
where the teacher backs off) or the map's danger at a side at least 0.5 (an obstacle about 0.1 m off the body) weighs W
times as much in the fit; distil prints the share of such decisions. pupil.sh's new WALL=W passes it (the name gets
w and W). Two arms, seeds 1-3 each, otherwise as exp231 with `--champion last`: W = 4 on pc1 and W = 16 on pc2, deaths
in the same eight flats, to
`runs/exp234d/PWF8DKCRSMIFOD5KG35B50L05Z60U4Pnc38e20UtwWT-sN-{f}-k0-mdg0.02f4h0.01w0.00001b0.02`.
Against exp232's round 7 (57, 60, 47; mean 55; stuck where f4 lives 45) and the teacher (30).

**Expected.**

1. W = 4 dies fewer on average than exp232's round 7 (mean under 55): 50 %.
2. W = 16 dies fewer on average than exp232's round 7: 45 %.
3. An arm's stuck deaths where f4 lives under 30 (from 45): 40 %.
4. The best seed of either arm dies 45 or fewer: 35 %.
5. Decisions at a wall are under 5 % of those taught: 60 %.

**Decision.** If an arm meets items 1 and 3, the wall's weight stays (the better W) and its best seed is filmed for
the README if it meets item 4. If neither helps, the pupil's stuck decisions are fewer than it can learn from: the
next step is to teach it where it gets stuck (the teacher labelling more of the pupil's own wall decisions, or
starting episodes at a wall).

**Actual** (05:20 on 2026-12-26). Deaths in the eight flats' 1024 lives (robust + nominal), and paired with f4
(29 + 1 = 30):

| Pupil | W = 4 | paired | W = 16 | paired |
|---|---|---|---|---|
| seed 1 | 43 (34 + 9) | +13 ± 6.2 | 36 (33 + 3) | +6 ± 4.9 |
| seed 2 | 49 (38 + 11) | +19 ± 5.9 | 46 (36 + 10) | +16 ± 6.0 |
| seed 3 | 50 (37 + 13) | +20 ± 6.0 | 62 (50 + 12) | +32 ± 6.9 |
| mean | 47.3 | | 48 | |

Stuck deaths where f4 lives: W = 4 7, 8, 10 (25); W = 16 2, 5, 13 (20); exp232's round 7 45.

![exp234: deaths by cause, robust and nominal, and the energy paired with f4](images/exp234-deaths.png)

1. W = 4 mean under 55: yes (47.3).
2. W = 16 mean under 55: yes (48).
3. Stuck where f4 lives under 30: yes, both (25 and 20).
4. The best seed 45 or fewer: yes (W = 16 seed 1, 36; W = 4 seed 1, 43).
5. Decisions at a wall under 5 % of those taught: yes (about 3 %).

5 of 5. W = 16 seed 1 is the first pupil within the noise of the teacher (+6 ± 4.9 paired); its energy is even
+0.09 ± 0.10 above f4's. In the 3D film (home flat, arena 2000143, six hours) it docks 70 times and sleeps 92 % of
the time.

**Lessons.** The pupils got stuck because wall decisions are rare (3 %) in what they learn from, not because they
cannot learn them: weighting them fixes most of the stuck deaths. What is left is mostly astray, as in the teacher.
The seeds still spread far (36-62 for W = 16), so one seed tells little.

**Decision.** The wall's weight stays; W = 16 seed 1 replaces the README's tags-world film. exp235 (planned before
this Actual) checks more seeds and W = 64.

## Experiment 235: more seeds of the wall's weight, and a heavier one (2026-12-26)

**Plan** (04:51 on 2026-12-26, before exp234's Actual; its W = 4 seed 3 is still training). exp234 so far, deaths
over the eight flats' 1024 lives: W = 16 seeds 1-3 36, 46, 62; W = 4 seeds 1-2 43, 49 (exp232's round 7: 57, 60, 47;
f4 30). The seeds spread far, so three more of W = 16 (seeds 4-6) on pc1, and W = 64 (seeds 1-3) on pc2, as exp234
otherwise, to `runs/exp235d`.

**Expected.**

1. W = 16 seeds 4-6 average under 55 (exp232's round 7): 65 %.
2. W = 16 over its six seeds averages under 50: 50 %.
3. W = 64 averages fewer deaths than W = 16's six seeds: 30 %.
4. A seed of either dies 36 or fewer (W = 16 seed 1's): 35 %.

**Decision.** The weight with the fewest deaths over its seeds stays in pc/pupil.sh's defaults; its best seed is the
README's film if it beats W = 16 seed 1.

**Actual** (08:46 on 2026-12-26). Deaths in the eight flats' 1024 lives (robust + nominal), paired with f4 (30):

| Seed | W = 16 | paired | W = 64 | paired |
|---|---|---|---|---|
| 1 | 36 (33 + 3) | +6 ± 4.9 | 49 (45 + 4) | +19 ± 5.7 |
| 2 | 46 (36 + 10) | +16 ± 6.0 | 43 (40 + 3) | +13 ± 5.7 |
| 3 | 62 (50 + 12) | +32 ± 6.9 | 48 (40 + 8) | +18 ± 5.8 |
| 4 | 56 (40 + 16) | +26 ± 6.8 | | |
| 5 | 39 (33 + 6) | +9 ± 5.0 | | |
| 6 | 72 (57 + 15) | +42 ± 7.5 | | |
| mean | 51.8 | | 46.7 | |

![exp235: deaths by cause of W = 16's six seeds and W = 64's three, robust and nominal, and the energy paired with f4](images/exp235-deaths.png)

1. W = 16 seeds 4-6 average under 55: no (55.7).
2. W = 16 over six seeds under 50: no (51.8).
3. W = 64 averages fewer than W = 16's six: yes (46.7).
4. A new seed dies 36 or fewer: no (the fewest: W = 16 seed 5, 39).

1 of 4. W = 64's seeds lie close together (43-49), W = 16's far apart (36-72); W = 64's nominal deaths are few
(3-8), and most of what is left is astray in the robust world.

**Lessons.** W = 16 seed 1 was the luckiest of six, not the rule: W = 16 averages about as exp232's round 7 (55)
did. The heavier wall weight gives steadier pupils, so far none as good as the best W = 16 ones.

**Decision.** The next pupils take W = 64 (`WALL=64`; not pupil.sh's default, which would rename the older arms).
W = 16 seed 1 stays in the README until a pupil beats it; exp236 tells whether its 36 holds on other arenas.

## Experiment 236: is the best seed's lead real? (2026-12-26)

**Plan** (08:00 on 2026-12-26, while exp235's W = 16 seed 6 trains). The pupils' seeds spread far more than the
paired noise (about ±6): W = 16's five so far die 36, 46, 62, 56 and 39 in the eight flats' 1024 lives. Neither
distil's test score (seed 1, the best, has the worst of them: 8.68 against 9.93-10.59) nor distil_fit's deaths or
its share of awake decisions within 0.1 of the teacher's ranks them. So the only way to pick a pupil is by its deaths;
but picking the best of many is biased by luck. Here W = 16 seed 1 (the README's, 36), W = 16 seed 3 (the worst, 62)
and the teacher f4 die again on 1024 other lives: the same eight flats, score's arenas from 300 on (2000300-2000363)
instead of from 100, on pc1, to `runs/exp236d`.

**Expected.**

1. Seed 1 dies fewer than seed 3 again: 85 %.
2. Seed 1 is within 10 deaths of f4 there (paired): 55 %.
3. Seed 1 dies 40 or more there (its 36 partly luck): 45 %.

**Decision.** If items 1 and 2 hold, the seeds truly differ and picking by deaths works: the next pupils are chosen
from more seeds by their deaths, and the chosen one is checked on other arenas like this. If seed 1 falls back to
the others' level, the spread is mostly luck of the arenas, and the pupils need more lives in the judging.

**Actual** (08:53). Seed 1's lead is real: on the new arenas it dies 36 (29 robust, 7 nominal) and f4 37 (30 + 7),
the same as on the old ones (36 and 30); seed 3 dies 62 again (58 + 4). Paired with f4, seed 1 is -1 ± 7.3 and seed
3 +25 ± 7.8. Seed 1 still dies more stuck than f4 (8 robust against 2) but less astray (14 against 20).

![Deaths of the pupils' seeds 1 and 3 and of f4 on arenas 2000300-2000363](images/exp236-deaths.png)

1. Seed 1 dies fewer than seed 3 again (36 against 62): yes.
2. Seed 1 is within 10 deaths of f4 (-1 ± 7.3): yes.
3. Seed 1 dies 40 or more: no (36).

2 of 3 items, as expected for the first two, against for the third.

**Lessons.** The seeds' spread is in the pupils, not in the arenas: the same distillation with another seed gives a
pupil as good as its teacher or one that dies 1.7 times as often, and nothing in the training tells which.

**Decision.** Picking by deaths works, so a seed is a pupil's real choice: the README's pupil (W = 16 seed 1) stays.
Whether an ensemble of seeds spares the picking is exp237.

## Experiment 237: the seeds together (2026-12-26)

**Plan** (08:52 on 2026-12-26, before exp236's Actual). The seeds' pupils differ more than the noise and nothing
cheap tells which is good (exp236's plan). A common cure for such spread is an ensemble: let several of them decide
together. The new `spider.ensemble` (bf23ba8) puts several pupils into one reflex: each one's hidden units see the
senses and only their own hidden units, and the outputs before their tanh are the mean of the pupils'. So it is still
one recurrent network (16 hidden units a pupil), and it runs as fast as one pupil in the simulator; an ensemble of a
pupil with itself dies exactly as the pupil does (same rows). Two arms, deaths in the same eight flats' 1024 lives
(arenas from 100) as exp234-235, to `runs/exp237d`: E6, W = 16's six seeds together (96 hidden units; alone they die
36, 46, 62, 56, 39, 72: mean 51.8), on pc1; E3, W = 64's three (48; alone 49, 43, 48: mean 46.7), on pc2.

**Expected.**

1. E6 dies fewer than its seeds' mean (51.8): 75 %.
2. E3 dies fewer than its seeds' mean (46.7): 70 %.
3. E6 dies fewer than its best seed (36): 30 %.
4. Either is within the noise of f4 (paired with f4 under +10): 35 %.

**Decision.** If an ensemble beats its best seed, it becomes the README's pupil and the next pupils are ensembles of
seeds (no seed to pick). If it beats only the mean, it is a steadier pupil without picking, kept as the way to
judge a recipe by one brain. If neither, the seeds' errors are shared, and they are better fixed in the teaching.

**Actual** (09:22). Both ensembles die about as the better seeds do: E6 41 (34 robust, 7 nominal), E3 38
(32 + 6), against seed 1's 36 and f4's 30 on these arenas. Paired with f4, E6 is +11 ± 5.6 and E3 +8 ± 5.1 (seed 1
+6 ± 4.9). Their extra deaths are mostly in the nominal world (7 and 6 against f4's 1), stuck or astray.

![Deaths of the ensembles E6 and E3 beside seed 1 and f4](images/exp237-deaths.png)

1. E6 dies fewer than its seeds' mean (41 against 51.8): yes.
2. E3 dies fewer than its seeds' mean (38 against 46.7): yes.
3. E6 dies fewer than its best seed (41 against 36): no.
4. Either is within the noise of f4 (E3 +8 ± 5.1): yes.

3 of 4 items.

**Lessons.** Averaging the seeds removes most of the bad seeds' extra deaths (E6 is near its best seed though half
its seeds die 56-72) but adds none of the best seed's strength. Three steady seeds (W = 64) do as well as six spread
ones.

**Decision.** The ensemble is how a recipe is judged from now on: one brain without picking, near the best seed. The
README's pupil stays W = 16 seed 1 (36), not worse than the ensembles here and checked on other arenas (exp236).

## Experiment 238: more of the steady seeds (2026-12-26)

**Plan** (09:23 on 2026-12-26). In exp237 the three W = 64 seeds together (E3, 38) did as well as the six W = 16 ones
(E6, 41). Do more W = 64 seeds help the ensemble further? W = 64's seeds 4-6, as exp235's 1-3 (pc/pupil.sh `WALL=64`,
the eight flats, arenas from 100), on pc2, to `runs/exp238` and `runs/exp238d`; then F6, the six W = 64 seeds
together (`spider.ensemble`), in the same lives.

**Expected.**

1. Seeds 4-6's mean deaths are within 8 of seeds 1-3's (46.7): 70 %.
2. F6 dies fewer than E3 (38): 40 %.
3. F6 is within the noise of f4 (paired under +10): 50 %.

**Decision.** If F6 beats E3, pupils are judged and shipped as ensembles of six seeds; if not, three are enough.

## Experiment 239: does the pupil carry over to six legs? (2026-12-26)

**Plan** (15:03 on 2026-12-26). The pupils are trained and judged in the flat world, where the robot is a
disc that moves as the gait's measured speeds say. The README film already drives omni5's legs in MuJoCo, but only in
one life. Here W = 16 seed 1 (the README's pupil) lives the same 1024 lives as in exp234 (the eight flats, arenas
from 100, both worlds, `--know-chargers 0` as spider.deaths) both ways: on six legs in MuJoCo and flat, side by side
(`spider.body3d --arenas`, which now counts the deaths, 598d987), on pc2, to `runs/exp239`. Six legs differ from the
disc in how the body meets walls and corners, and in its walk's wobble; the senses still read the pose by the flat
world's rules.

**Expected.**

1. The flat side repeats spider.deaths' 36 for this pupil (33 robust, 3 nominal) within 3: 70 %.
2. On six legs it dies within 10 of flat: 60 %.
3. On six legs, nominal, it dies 10 or fewer of 512: 60 %.

**Decision.** If six legs die about as flat, the flat world is good enough for the body, and MuJoCo stays a check run
now and then. If they die much more, the deaths' kinds show what the disc gets wrong (stuck: walls and corners;
astray: the walk's drift), and that goes into the flat world.

## Experiment 240: a week-long life (2026-12-26)

**Plan** (15:44 on 2026-12-26). Every life so far has lasted 6 hours. The robot is to live for weeks, and a week
may hold troubles that 6 hours do not: the pose drifting on and on, the memory forgetting, the plates emptied in an
unlucky order, a rare trap met once a day. Here W = 16 seed 1 (the README's pupil) and its teacher f4 each live
16 lives of 7 days (`--seconds 604800`, arenas from 100) in each of the eight flats, in both worlds: 256 week-lives
each, on pc2, to `runs/exp240`. A timing test (Mac, flat 1, 2 lives a world) took 1389 s on 2 threads and all 4
lived: about 12 CPU minutes a week-life.

In 6 hours this pupil dies in 36 of 1024 lives (3.5 %), f4 in 37. If the danger stayed the same all life, a week
(28 times as long) would kill 1 - 0.965^28 = 63 % of them; if it lies in the first hours (finding the plates), far
fewer.

**Expected.**

1. The pupil dies in fewer than 30 % of its 256 week-lives: 55 %.
2. More than half of the pupil's deaths come in the first 6 hours: 50 %.
3. The pupil within 10 points of f4 (the share of week-lives that die): 60 %.

**Decision.** If few die and mostly early, the week is not a new problem and 6-hour lives keep judging the brains.
If the deaths go on through the week, their times and kinds (asleep, astray, stuck) say which slow trouble kills,
and the next mend aims at it; the brains are then judged by longer lives too.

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
