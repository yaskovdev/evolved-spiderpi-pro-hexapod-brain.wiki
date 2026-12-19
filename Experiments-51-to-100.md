Experiments 51–100 of the log on [Experiments](Experiments), where the newer ones are, with the log's conventions
and its first world. Moved here on 2026-12-15: GitHub shows only the first 512,000 bytes of a wiki page.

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
([exp92](Experiments-51-to-100#92-forgetting-the-chargers-the-resident-at-075-and-05-2026-12-15-done-no-gain-over-the-controls)'s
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
flat 4 never ended: killed after 14 h of CPU (pc2, task 392,
[#51](https://github.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/issues/51)). `runs/exp91/*` on pc2.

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
[exp95](Experiments-51-to-100#95-tags-hidden-in-the-flats-walls-2026-12-15)), so they are scored again. Every run is paired arena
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

**Actual (resident `oracle-sonar`, fixed world, 16 arenas, mean ± SE):**

| Flat | Nominal | Old world | Robust | Old world |
|---|---|---|---|---|
| Home | +1.276 ± 0.076 | +1.277 | +1.090 ± 0.162 | +1.083 |
| Flat 2 | +1.219 ± 0.104 | +1.225 | +1.164 ± 0.089 | +1.168 |
| Flat 4 | +0.863 ± 0.081 | +0.857 | +0.735 ± 0.089 | +0.732 |
| Flat 5 | +0.603 ± 0.111 | +0.578 | +0.394 ± 0.139 | +0.400 |

- Within 0.1 of the old world's in every flat: yes, the largest change is +0.025 (flat 5, nominal).
- Up by more than 0.05 in flat 4 or 5: no (+0.005 and +0.025).
- Deaths (nominal/robust) as before: 0/1, 0/0, 0/0, 1/2.

Why: the resident knows every plate from the start (`--know-chargers 1`), so a hidden tag hid no plate from it. The fix
matters only to brains that must find the plates by their tags.

Beyond the plan: `spider.score_parts` understated the errors of split scores, combining only the spread within each part
(here 0.072–0.148 against the true 0.076–0.162, about 5–15 % low, as √(3/4) predicts for parts of 4 arenas). It now
takes the error from the parts' `--each` tables over all arenas (e96ae76, with a test). The Ladder row is updated.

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
