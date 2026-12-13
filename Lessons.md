Lessons of the whole project so far (the Robocode robot first, then the hexapod), each learnt the hard way at least
once; the evidence is linked. The lessons of a single experiment stay with it in [Experiments](Experiments); a lesson
goes here once it has held beyond one experiment or would have saved time had it been known. Read this before planning.

## What evolution does

1. **Evolution optimises what is scored, not what is meant.** With time alive as the score, waiting was optimal: the
   brains learnt to stand still (13), and a search that fails earned nothing, so no search ever started (7, 11). Before
   blaming the brain, ask what the score pays for, and compare with a trivial baseline: standing still scores 8.1, and
   `planner2d score` prints it.
2. **An input is used only where the fitness pays for it.** The frontier and the way were given and ignored until the
   world needed them (5, 7); gait4 used none of its senses ([The real robot](The-real-robot)); roaming food taught
   curiosity, and the barrier skill was forgotten in the same run (27). Whatever the world does not ask for is lost.
3. **Skills are kept by the world that asks for them.** A mix of worlds keeps both (28); start from the harder skill, as
   the start decides what stays (29).
4. **A price is a cliff; a budget or a gradual knob is a slope.** The price of touching raised from 0 to 1 at once
   destroyed the search (21); between 0.01 and 0.1 the population jumps from "search and push" to "stay home" (23). A
   budget lets the price find itself (24, 26); everything that changes for the brain changes by knobs, smoothly (#20).
5. **Check capacity directly.** Copying the hand rules by gradient descent showed that 8 hidden units cannot express them
   (30); with 16 both skills improved, on both seeds (32). More generations would not have shown it.
6. **Where there is a right answer, use gradient descent.** Ten minutes of copying the hand rules gave what 800
   generations did not (25). Evolution from a blank slate plateaued in Robocode and on the hexapod's foraging.
7. **One seed is an anecdote.** Repeat before concluding (28, 32 seed 2); the flat world and MuJoCo disagree seed by
   seed, so 8 seeds give means and little more (31).
8. **Most of a run's gain comes early.** In 20, almost everything came in the first 400 of 1200 generations. Many
   short runs answer more than one long one.

## The model and the real robot

9. **Validate a simulator by diffing traces against the real thing.** The Robocode port matched real Robocode bit for
   bit only after the diff found four bugs nobody would have guessed (a missing factor, degrees through a string, the
   round's end, the random order of collisions).
10. **Measure the real robot before evolving more.** The real servos lag (a time constant of 0.12–0.17 s) and sag; with
    the old ideal servos the model walked the SDK gait 55.9 cm where the robot walked 31.5. Gaits evolved on ideal servos lost most of their
    fitness with the fitted ones; evolved on the fitted ones, mod2 walked 87 cm on the robot against 88 in the model
    ([The real robot](The-real-robot)).
11. **The model's senses must be as noisy as the robot's.** A clean accelerometer in the model let the brains grow
    strong weights on it; on the robot its shaking drove them into a loop and they twitched (mod4). Vibration and the
    same smoothing in both fixed it (mod5), and the gaits now hardly use the accelerometer at all.
12. **Check a promising brain in the richer world, on several seeds.** Behaviour in the flat world can sit on a
    knife's edge: 25's pupil left the food in one world and stayed in the other, and 26 did
    much worse in MuJoCo (25, 31).
13. **Do not trust a recording's metadata.** The claw camera's frame rate follows the light (6.4 to 22.6 frames a
    second), and a side-by-side film that assumed a steady rate was 2 s out of sync. Stamp every frame, and check the alignment by matching motion
    ([Robot sessions](Robot-sessions), camera session).
14. **A session with the robot is rare: measure everything you can while it is on.** The camera's lag, its field of
    view, the gyro's drift and the sonar on the move all came from one 20-minute session; the light alone changed the
    camera from 6.4 to 22.6 frames a second.

## Method

15. **Write the expectation down before the run, with numbers.** Experiment 4 expected the brain to wander and find
    the food by chance a third of the time; it found it never, and the wrong prediction showed that the brain does not
    wander at all, which explained 1 and 3 and led to the frontier. Without the prediction, "it starved" would have
    looked like bad luck.
16. **Look at the behaviour, not only the score.** Films found the barrier rising under the robot (7) and showed that
    nearly all the "touching" was by the food, an artefact of the 6 cm margin (22: 146 of 152 s by the tag).
17. **Suspect the measurement before the result.** The margin counted eating as touching (22); in Robocode a "noisier"
    run was the best chosen by one fitness and reported by another. Several surprises so far were in the ruler.
18. **Cheap checks first.** An ablation or a test with a knob answers in seconds what a run answers in hours: the
    camera's lag (38), which senses a gait uses (`spider.senses_used`).
19. **Fix a slow or broken tool at once.** The pace of the experiments came from making the simulation fast (numba)
    and checking robot scripts in the model (`robot/sim_robot.py`); a broken tool silently stops a whole kind of
    experiment.
20. **Measure the noise before reading a difference.** The 16-episode test had an error of 10–40 (per-episode spread
    60–130) and reversed 36's verdict: at once looked 33 worse than the ramp and is 20 better on 1024 arenas (44).
    Score on 1024 arenas with the standard error, and count a difference only beyond twice the joint error. The same
    run on another device (mps) diverges too, since the episodes are chaotic: compare on the CPU.
    The seeds differ more still (33: one setting from −20 to −10 between seeds, each ±2): compare the mean over
    several seeds, with the error over the seeds. A champion's stored test is the best of about 60 noisy 16-seed tests
    and reads about 2 too high (exp73 s1: 17.18 stored, 15.4 ± 1.0 typical, exp82): never compare by it.
21. **A gradual world is not better by default.** A ramp spends half the run in worlds that then go away. In 33 (the
    mixed world) and 36 (the dock, seed 1) the change at once did as well or better, and in 33 the ramp searched worse,
    though the start lost 35 points at the change. A knob is for a jump the population cannot follow; turning it
    should follow the population (issue #20), not a fixed schedule. 45 checks the dock on four seeds.
22. **Train and judge by one metric.** From experiment 19 on, the price of touching was lowered, budgeted or ramped
    only for training (most runs settled near 0.01 a second), while the verdict and the champion stayed at the fixed
    price of 1 (a minute of life a second), a constant carried over from the first world without reason. So a brain
    was taught one goal and judged by another, and whole directions were dropped on the second (at 0.1 the pupils of
    52, 59 and 60 beat standing still, +8.4 to +10.7, against −8 to −11 at 1). A curriculum or a hint changes the
    road, never the goal: if the goal itself looks wrong, change it for training and judging together, and re-judge
    what it decided.
23. **Model reality as it is; ease the task by other means.** The flat world had special cases nobody measured: no
    drift, no heat and the standing drain below 0.1 of every command, as if the robot stopped its gait, which it
    never does (experiment 64). The end is the real robot, so the world copies what is measured (MuJoCo, the robot's
    sessions) and marks what is still a guess, even when that makes evolution's task harder. Evolution is helped
    instead by simplifications that are knobs to turn back later (charging asleep anywhere, then the place narrowed),
    and a hard world is checked against a scripted baseline, so a task with no solution but standing or sleeping is
    seen early.
24. **Find the bottleneck before searching.** Check that a dimension is worth something before exploring it. A ladder
    of oracles, each knowing one thing more than the one below, showed that the senses, not the brain, were the gap
    (exp78): the brains matched the sonar oracle, the camera was worth about 2. A gain elsewhere is lost behind the
    bottleneck.
25. **Oracles diagnose, teachers train.** An oracle knows more than the brain (the map, the position, every plate
    seen); a pupil cannot copy decisions made on what it does not see (the imitation gap; DAgger, 52–60, 65). Train only
    from a teacher that decides on the pupil's own inputs (Goals and plan, "Oracles and teachers").
26. **Mostly one change at a time, now and then a jump.** One change says what helped; a different method or approach
    now and then (PPO against CMA-ES, 82; a fair teacher, issue #42) keeps the search from sticking in a local optimum
    of our own choices.
27. **The real robot is the final fitness.** Check on it early: the camera's blind zone (0.43–0.63 m) was found only on
    the robot (Robot sessions), and changed what the simulated camera must be (80).
28. **Measure the way to the goal, not only the score.** Intermediate measures show whether we come nearer: minutes
    lived, the share of the floor looked at (81), later the rat's recorded statistics. A score can rise while the
    behaviour moves away from the goal.
