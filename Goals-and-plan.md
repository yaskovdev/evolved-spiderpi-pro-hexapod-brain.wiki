## The goal

An **artificial animal that lives in a room on its own**. If a magic wand were at hand, it would be an android you
cannot tell from a person. Without one, the target is **a rat**: an animal that lives on its own, maps its
territory, finds detours, learns, and gets used to people and plays with them. That is the hardest part of the android
on a small scale. An **insect** is the step on the way: looking after itself and coping, without the rat's map, its
learning and its social side. The hexapod cannot jump or eat, and has only a claw, but it can do the rest.

It should:

1. **Look after itself.** It keeps its charge up and its servos cool. Food can be real: a tag can be a charging
   station that it docks with on its own.
2. **Make the room its territory.** It explores, remembers where things are, and forms habits and routes.
3. **Adapt.** Furniture moves, a feeder is taken away, a barrier goes up: it copes. The tests are on the
   [Experiments](Experiments) page.
4. **React to the living.** It is curious about a person or a cat, and wary.

How we know we are there:

- **Days on its own:** how long it lives with no one stepping in.
- **The tests of change:** [Experiments](Experiments-1-to-50) 1–4 and the held-out ones.
- **Does it look alive:** whether an observer reads its behaviour as an animal's. A Turing test for animals. The bar:
  told "a real rat's brain was put into this robot", a friend still believes it after hours of watching; on the way,
  the same with an insect's brain. Rat and mouse tracks are also the best-studied (open-field tests, Tolman's mazes),
  so the blind test has plenty to compare with. A robot
  vacuum passes for a minute, so every check below runs for hours. People see intent even in moving triangles
  (Heider and Simmel, 1944); what gives a vacuum away over time is behaviour with no state, no history and no
  structure. The checks:
  - **Measured, in simulation and on the robot:**
    1. *State shapes behaviour:* the share of time spent searching, resting and exploring changes with charge and
       heat.
    2. *History shapes behaviour:* the next action is predicted better from the past than from the current senses
       alone.
    3. *Structure over time:* unpredictable over seconds, but with regularities over hours: routes, a careful search
       near found food, a rhythm of activity and rest. Neither clockwork nor noise.
    4. *Individuality:* two robots with different histories behave consistently differently.
    5. *Response to others:* what it does depends on what a person does.
  - **Judged blind:**
    - *Turing test on tracks:* observers see hour-long tracks drawn as a dot, of the robot and of real animals from
      open tracking data (flies, ants, mice), and guess which is which. Chance means it passes. As in Herbert-Read et al.,
      [A Turing test for collective motion](https://pmc.ncbi.nlm.nih.gov/articles/PMC4707694/) (2015): there people told
      real fish from a model's, but many consistently picked the model as the real one, so passing means accuracy at chance,
      not merely below 100 %. The whole bar is close to the *embodied Turing test* of Zador et al.,
      [Catalyzing next-generation AI through NeuroAI](https://www.nature.com/articles/s41467-023-37180-x) (2023): AI
      animals that match their living counterparts, simple animals first.
    - *Guess the state:* from video, observers say what it wants now (food, rest, exploring). The guesses are checked
      against its real internal state. Better than chance means it has an inner life that can be read.

The forerunner: Grey Walter's tortoises, Elmer and Elsie (1949). They explored a room and went back to their hutch on
their own to recharge. This is their descendant, with legs, memory and evolved brains. The sonar makes it partly a
bat, too.

## How

The robot is a continuous experiment: it lives on a power supply, watched by an agent. The agent runs brains on it,
refits the model to what it did, and evolves on, in simulation or on the robot itself (see
[`AGENTS.md`](https://github.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/blob/master/AGENTS.md)). Any method
that works best is fair: evolution, classical algorithms or learning. Where in doubt, compare them, as with the
hand-written baseline in [Experiments](Experiments).

A guiding principle, from the tortoises and from behaviour-based robotics (Brooks' subsumption architecture, 1986:
"the world is its own best model"): rich behaviour comes from the senses, the world and simple connections, not from
a central program. Our results agree. A reflex with memory beat a planner that imagines ([Planner](Planner)). The
limit shows too: reacting alone cannot find a way round a barrier or food out of sight
([Experiments](Experiments-1-to-50) 2, 4). So the aim is a reactive core plus as little of a picture of the world as
works: a map, a path.

Why simulation (or data) at all: evolving on the robot is far too slow. Our first gaits took about 1,200 hours of
simulated walking (gait4) or about 48 hours just to start walking from zero (mod1); on the robot, with resets and servo
rest, that is weeks to months. The foragers took about 10 million simulated hours. Floreano and Mondada evolved plain
obstacle avoidance on a real Khepera in about 65 hours (1994). A rat learns a room in days only because its genome
carries hundreds of millions of years of evolution in the real world. Our working hypothesis: an animal that lives in a
room on its own, in real time rather than millennia, needs one or more of
- a simulation, refined by the real robot (what we do: MuJoCo plus measured or learned parts such as the servo model,
  [#12](https://github.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/issues/12));
- ready data, as self-driving cars learn from recorded drives;
- learning that uses every step rather than one number per life: gradient descent and a learned world model. DayDreamer
  ([arXiv:2206.14176](https://arxiv.org/abs/2206.14176)) taught a real A1 quadruped to roll over, stand up and walk
  from scratch in an hour, without resets, by training its policy inside a world model learned from the robot's own
  experience.

The likely mix: evolve the innate part in simulation, then refine it in the real room with a method that learns from
every step.

## What it wants

To live on its own, the robot needs motivation. The fitness is how long it lives; the drives only help it, as in
"Where do rewards come from?" (Singh, Lewis, Barto).

- **Homeostasis.** A virtual battery drains even at rest (so standing still is not the best strategy), faster when
  walking, and fills when the robot "eats": it stands close to an AprilTag for a few seconds, as its own camera sees.
  The brain feels only the charge, not the rule. On the bench supply the battery has to be virtual; a charging station
  it docks with would make the food real. Fatigue is the servos' heat: a natural need to rest that also looks after
  the hardware ([Foraging](Foraging)).
- **Curiosity.** It is drawn to what it has not seen or cannot predict yet (Schmidhuber; Oudeyer). So far there are two
  versions: the frontier of the map (where the camera has not looked, [Experiments](Experiments-1-to-50) 5b) and the
  disagreement of the world model's ensemble ([Planner](Planner)).
- **Empowerment** (later). A drive towards states where it can do more, such as not getting stuck or falling over
  (Klyubin, Polani, Nehaniv; Salge).

The drives conflict (to explore or to eat while the battery is low), so how much each counts depends on the robot's
state. Evolution tunes that.

## The brain so far

Three layers:

- **The walking brain** turns commands (forward, sideways, turn) into the legs' moves. Evolved in MuJoCo; the latest
  is omni5 ([Walking on command](Walking-on-command), [Model](Model)).
- **The memory**, written by hand: a map of the room from the sonar, the food seen and when it was eaten, and the
  body's own gains.
- **The higher brain**, a small evolved recurrent network. It reads the memory and the senses and gives the commands.

A planner that imagines with a learned world model lost to this simpler brain: what it gained was the memory, not the
imagination ([Planner](Planner), "The fair test"). The higher brain evolves in a [flat world](Flat-world), where the
robot is a disc that moves as the walking brain does the commands. That is millions of steps a second, and only the
walking brain needs MuJoCo.

## Where we are

By the four points of the goal, as of 2026-12-22. The tests that drive the work are on the [Experiments](Experiments)
page.

**The main aim now: a brain that lives in a flat on the plates it finds.** The robot lives in the flat world: ten flats
(home and nine more), a charging plate per 12 m² of rooms (exp129) whose charge runs out and comes back, the camera with
the errors measured on the robot (exp128), and a robust world where each episode has its own sonar, speeds and lag. The
score, the same for training and judging, is the energy it stores: what it takes from the plates minus what it spends,
the battery at the end and the offspring the overflow makes, less a price for blows
([#45](https://github.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/issues/45), exp88). Evolution from a blank slate
seems to have reached its limits (exp72: far below the teacher; exp89: it camps on one plate). The way now: a teacher
written as flags on the planner, each flag kept only if, paired over the ten flats, it scores higher over 6 hours and
loses neither over 6 nor over 2 hours (exp149's rule); then the teacher is distilled into the brain on the brain's own
inputs (exp93, [#42](https://github.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/issues/42)). CMA-ES after the
distilling lifts the pupil a little, then stalls (exp93, exp114).

**1. Looking after itself**

- Done: the battery, plates that run dry and relight, sleeping on a plate to charge (exp64; [Foraging](Foraging)). The
  servos' heat was measured on the robot and modelled (Foraging, "Fatigue").
- Now: the teacher X0U3WF8DKCRMIFOD5KG35B50L05Z60U4Pnc38e20 (exp201) explores fed while its battery spares the walk to a
  frontier (exp167) and, hungry, until it knows four plates; once no frontier is left it waits by a dark plate (exp170);
  its look stops at the camera's near limit (exp181); awake and away from the plates it knows, it turns its camera
  ahead, right, ahead and left, 38° to a side, instead of its body (exp193); lying on a plate whose relight comes after
  its battery ends, it gets up for a last walk to the plate expected to relight soonest once the battery only just lasts
  the walk and 0.20 more (exp199 to exp201). It dies 66 times in the ten flats, against 73 with 0.10 to spare (exp200),
  89 without the last walk (exp193), U4Pn's 108 and U4P's 129, with more energy, and never asleep on a dark plate while
  it holds a lit one. Knowing every plate from the start it dies 40 times (exp205): finding the plates is worth 26 of
  the teacher's deaths, against 62 of U4Pn's (exp187), and 21 of the 26 at gain 0.7 or more and nominal. In 25 of the
  41 arena-worlds it would save, a plate's tag was passed by unread, and in 15 of those the whole floor had been seen
  with two or three of the four plates known: the walls, not the floor, were left to read (exp205's films). Of the
  66, 40 are slow robots, robust below forward gain 0.7: at the robust world's clip, half the parquet speed, U4Pn dies
  in 23 of 30 arena-worlds even knowing every plate; whether such a robot is one to plan for is a question for the
  user. Getting up with more to spare kills more (exp201: with 0.40 and 0.99, 94 and 89 deaths; where c38e10 lives,
  they die asleep on the dark plate walked to). Of the deaths asleep, a known plate could have saved 16 of 17, the
  plate lain on 12, and a plate not known only 1 (exp202). But a truer relight for the last walk, or exploring only
  while the wait lasts, kills more (exp203: none of five arms joins), and knowing each plate's true relight, an oracle,
  kills 9 more (75 deaths, exp206), slow robots mostly, for energy taken from the plates' store: the plates' clocks are
  not what kills the teacher. Knowing every plate and every clock it dies 41 times, 34 of them slow robots and 25 of
  those at the clip: what neither finding the plates nor their clocks can save.
  The planner's mends since exp171 trade one death for another: what one saves astray dies asleep by a dark plate, or
  the other way round, and none dies less at gain 0.7 or more; turning the body to the walls not yet faced kills more
  (exp190). What the camera reads decides more than any mend: read within 3 m and 75° off their face, the tags save 32
  of U4Pn's 108 deaths (exp188); read within 1.5 m, they kill 162 more (exp192), and a look stopped there too wins back
  only 36 of them (exp194). The films of those deaths show the tags passed within 1.5 m beside the camera's field,
  where the sweep reaches, and the teacher with the sweep wins most of them back: at 1.5 m it dies 144 times, with its
  look stopped there too 120, 31 ± 10.3 more than at 2 m (exp196). So no bigger tags are needed if the real camera
  reads to 1.5 m: the next robot session measures how far it reads the tags, walking and standing, and the look follows.
- Next: the brain's waits as good as the teacher's (exp123, exp126: a pupil copies the waiting only once it senses the
  charge since it lay down).

**2. Making the room its territory**

- Done ([Planner](Planner)): the map from the sonar and the camera, the plate memory (lit, dark, when it may relight),
  the way over the map with a price on walls and on the unseen (exp97 to exp104), the frontier along the way (exp125),
  the frontier over the floor seen free and a look that stops at walls (exp137, exp138), a margin on the camera's range
  (exp142).
- Now: exploring on its own initiative. The teacher explores while hungry until it knows 4 plates (exp117, exp170),
  while fed above half a battery when it knows no lit plate (exp146), and while its battery reaches a frontier with 0.60
  to spare (exp167); once nothing is left to find it goes back to a plate (exp149, exp170). The newest teacher's pupil
  copies its teacher within the error on 3 seeds and over the 20 cells (exp160, exp165), now that `--skip-lying-motion`
  ends its standing past its plate (exp159); leaving the motion untaught while the robot lies too made the pupil lie
  down short of its plate and die there (exp162, not kept). exp167's teacher's pupil copies it too (exp169: 64 deaths
  against 68), and U4P's too (exp177: 88 deaths against 101 in eight flats, energy within the error). U4Pn's pupil
  copies its teacher's energy and cells but dies 95, 98 and 118 times on three seeds against 82 in eight flats
  (exp182, exp185): 0.5 to 1 times an episode it lies on for about 1000 s where its teacher gets up as a charge stops.
  Not teaching the sleep at the decisions while it gets up ties and joins the recipe (Ut), but the late get-ups stay
  (exp191); the pupil of the teacher with the sweep copies it (exp195: 59 deaths a seed against 63 in eight flats), and
  so does that of c38e20, the teacher with the last walk, trained by the loop (exp207: 54 against 51, energy within the
  error); trained fused, it died stuck three times as often (exp204;
  [#61](https://github.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/issues/61)).
- Next: the pupil getting up where a plate runs dry under it (exp177's held-out flats; exp191's input, whether it was
  charging at the last decision, after exp207); the frontier cut at doorways
  ([#58](https://github.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/issues/58); `--frontier-border` takes a
  closed block's unlooked cells beside an open block for frontier: more deaths in exp168); walls the camera has not
  faced, where plates can be
  ([#53](https://github.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/issues/53); exp151 lost: nothing said when to
  stop; exp178 and exp180: the viewpoints find plates but spend the battery a wait by a dark plate needs); the map's
  false walls that close doorways
  ([#48](https://github.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/issues/48),
  [#57](https://github.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/issues/57)); the map on the robot: odometry from
  the walking brain's model, corrected by the sonar and the tags.

**3. Adapting**

- Done: held-out flats (the explorer's pupil beats both teachers in six flats it never met, exp115) and the robust world
  in every test.
- Now: lives of 2 and 6 hours both counted (since exp140; exp142: a teacher can win one and lose the other).
- Next: furniture moved and plates taken away; harder worlds if the teacher stops gaining (open-ended, as in POET,
  [arXiv:1901.01753](https://arxiv.org/abs/1901.01753)); for the body, rough ground (done in part), getting up after a
  fall and adapting its gait ([arXiv:1407.3501](https://arxiv.org/abs/1407.3501)).

**4. Reacting to the living**

- Not started.
- Next:
  - another actor in the flat world, such as a "person" or "cat" that moves on its own and is sometimes in the way,
    sometimes interesting;
  - seeing a person with the camera;
  - behaviours: following, keeping its distance, play (tag, a ball).

**The body and the robot (under all four)**

- Walking on command: done in the model (omni1–omni5).
- On the robot:
  - Done: overhead and side cameras, servo steps, the heat sessions, the claw camera as a range finder and its rays
    against the truth, the learned floor ([Robot sessions](Robot-sessions)).
  - Open: the robot's driver gives the brain neither the camera's wall ranges nor plates that run dry
    ([#56](https://github.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/issues/56)); a dock, the tag as a real
    charger; lying down to cool.
  - The gap between model and robot: [#11](https://github.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/issues/11), a
    learned servo model [#12](https://github.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/issues/12)
    ([arXiv:1901.08652](https://arxiv.org/abs/1901.08652)).
- To live for days: the bench supply ([Power supply](Power-supply),
  [#2](https://github.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/issues/2)). The arm and the claw camera
  ([#13](https://github.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/issues/13)).

## Milestones

Days on its own is the measure. The way there:

1. In the flat world, 15 minutes with the battery and heat: done.
2. In the flat world, coping with the changes of experiments 1–4 and held-out ones: now.
3. On the robot, the whole skeleton for 10 minutes: walking brain, higher brain, sonar, camera and tag food
   ([#5](https://github.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/issues/5)).
4. On the robot, an hour on the bench supply, unattended, with the overhead camera recording.
5. On the robot, a day; then days, with furniture moved and food taken away.

## Methods to try

Any method that works best is fair: evolution, classical algorithms or learning.

**Oracles and teachers (2026-12-13).** Both are classical algorithms; they differ in what they may know.

- An **oracle** knows more than the brain will (the full map, the exact position, every plate it has seen). It is for
  diagnosis only: a ladder of oracles, each knowing one thing more than the one below, shows what each piece of
  knowledge is worth (exp78). An oracle is not a teacher. A pupil cannot copy decisions made on what it does not see.
  This is the imitation gap ([Weihs et al. 2021](https://arxiv.org/abs/2007.12173)), and our DAgger pupils
  (exp52–60, exp65) met it.
- A **teacher** decides on the same inputs as the pupil (the senses and the map's digests), plus a small state of its
  own. Only a teacher is used to train brains.
- Unfair information may still help in training through a critic. In an asymmetric actor-critic
  ([Pinto et al. 2017](https://arxiv.org/abs/1710.06542)), the critic sees everything, only the policy is limited, and
  only the policy is exported. In the literature an oracle used as a teacher is a privileged teacher
  ([Learning by Cheating](https://arxiv.org/abs/1912.12294),
  [Lee et al. 2020](https://arxiv.org/abs/2010.11251)): there the pupil can recover the privileged information from its
  own history; our small brain mostly cannot.

**Priorities after the survey of 2026-12-11** (2023–2026 work, checked against the papers; what fits our findings):

1. **A collision budget instead of a fixed weight** (constrained optimisation, Lagrangian multiplier; benchmark
   [GUARD](https://arxiv.org/abs/2305.13681)). Keep eating and touching apart; raise the price between generations only
   while the mean touching is over a budget. Our 21 (price 0 → 1: search unlearnt) and 22/23 (gentle fixed prices) are
   hand-made versions of this. Cheap: a few lines in `planner2d evolve`. Watch for standing still: log time stopped.
   *Tried in 24: the budget is gentler than a fixed price, but each seed still ends on one side of the cliff
   (searching with touching, or careful without searching); kept as the default in later runs.*
2. **Distil the hand rules into the reflex** (behavioural cloning, then DAgger:
   [Ross et al. 2011](https://proceedings.mlr.press/v15/ross11a.html)). The hand rules get through the barrier gap
   (experiment 20, "Why"); evolution does not. A right answer exists, so gradient descent on the teacher's actions,
   then CMA-ES from the student. Compare rules, cloning, DAgger and evolution from scratch on held-out gaps.
   *Tried in 25: partly; DAgger beats cloning alone, but with 8 units the pupil touches three times more than its
   teacher.*
3. **A curriculum of changes, kept feasible** (inspired by [ATLAS](https://arxiv.org/abs/2511.12706)): known feeder →
   feeder gone → route blocked → a barrier with another opening, changes during the episode, easy cases kept.
   Extends experiment 5.
   Knobs turn smoothly, and everything around the robot or part of it changes by them: the world, the body (senses and
   actuators, e.g. the camera's arm turning from 0° to its full sweep: freeing degrees of freedom, Bernstein 1967) and
   the brain (#21); a part's use is measured by turning it off. *In progress as the world's knobs (#20): 33 (roaming food by a ramp), 35 (food out in the room), 36 (a charging
   dock).*
4. **Homeostatic drive as the score** ([Yoshida et al. 2025](https://arxiv.org/abs/2507.04998)): reward the fall in
   need (battery below safe, heat above safe), not meals. We have both needs already; test whether it removes the hand
   tuning of meal bonuses. *Not yet tried.*
5. **Measured servo model, then a closer hexapod reference**: low-cost hexapod sim-to-real
   ([Qu et al. 2024](https://arxiv.org/abs/2412.10628)); physics plus a learned residual
   ([SSRL](https://arxiv.org/abs/2410.09163), a Go1 walking in minutes). This is #12. *Not yet tried.*

Later: a reflex trained in imagination ([DreamerV3](https://arxiv.org/abs/2301.04104)) in a fair contest with CMA-ES at
equal budgets; evolution plus gradients ([CoERL](https://arxiv.org/abs/2404.14763)); insect vector memory for homing
([Goulard et al. 2023](https://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1011480)); animal track
data for the blind test ([MABe22](https://proceedings.mlr.press/v202/sun23g.html)). Not now: learning to walk from
scratch on the robot (heat and wear), replacing the map with a large end-to-end network.

**The brain's structure, survey of 2026-12-11** (newest first; how it fits a small brain evolved by CMA-ES that grows
gradually, #21):

1. **A revisable place graph** next to the tag memory: a bounded set of places, the moves between them, when food was
   last seen; it routes around a barrier where a straight vector to the food cannot. Ideas from cognitive maps:
   dynamic map ([2024](https://arxiv.org/abs/2411.08447)), clone-structured graphs
   ([CSCG, 2021](https://doi.org/10.1038/s41467-021-22559-5)), the Tolman–Eichenbaum machine
   ([2020](https://doi.org/10.1016/j.cell.2020.10.024)). Test on a moved dock and barrier detours. Risk: the
   simulation's exact coordinates hide real odometry noise.
2. **Plasticity: learning within a life.** One small block whose connections change by an evolved Hebbian rule, bounded
   or normalised: plastic legged robots ([2025](https://arxiv.org/abs/2503.12406)), rules per neuron instead of per
   connection, far fewer parameters ([2024](https://arxiv.org/abs/2403.12076)), Najarro and Risi
   ([2020](https://arxiv.org/abs/2007.02686)). Test: the dock moves mid-episode; recovery with and without plasticity.
3. **Another recurrent cell** with the same number of parameters: minGRU ([2024](https://arxiv.org/abs/2410.01201)),
   liquid CfC ([2021](https://arxiv.org/abs/2106.13898); [LiquidMPPI 2026](https://arxiv.org/abs/2611.40124)). Mamba
   and xLSTM only if memory runs out; GRU/LSTM hold up on moderate memory ([RLBenchNet 2025](https://arxiv.org/abs/2505.15040)).
4. **Safe growth** (#21): the old brain frozen, a new branch joined through a gate at zero (progressive networks,
   [2016](https://arxiv.org/abs/1606.04671); Net2Net, [2015](https://arxiv.org/abs/1511.05641)). Check first that the
   paths are identical at the start; then measure the new skill and the old one kept. A recurrent net's growth must
   keep its state transition, and CMA-ES needs a new covariance for the new parameters.
5. **Evolving the topology** (NEAT, [TensorNEAT 2024](https://arxiv.org/abs/2404.01817)): later, if growth by hand
   works.

Context, not to copy: the virtual rodent ([2024](https://doi.org/10.1038/s41586-024-07633-4)) is about the body and
motion, not a small foraging brain; recurrent agents without a map can plan-like forage under partial view
(ForageWorld, 2025), so measure behaviour before assuming a map is needed; large ecologies of evolved agents
([2025](https://arxiv.org/abs/2510.18221)).

**Survey of 2026-12-10** (after experiments 1–4 of [Experiments](Experiments-1-to-50)). The failures of experiments 1–4 are a known pattern: an evolved controller is fitted to the worlds it
evolved in.

- **Vary the worlds in evolution.** Jakobi's *envelope of noise* (Adaptive Behavior 1997), domain randomization
  ([Tobin et al. 2017](https://arxiv.org/abs/1703.06907)), and many distinct training levels
  ([Cobbe et al. 2020](https://arxiv.org/abs/1912.01588)). Modularly varying goals breed brains that re-adapt
  (Kashtan & Alon, PNAS 2005). This is 5a.
- **Explore toward the frontier.** Frontier-based exploration (Yamauchi 1997) and its learned relatives, curiosity
  ([Pathak et al. 2017](https://arxiv.org/abs/1705.05363), [RND](https://arxiv.org/abs/1810.12894)). This is 5b.
- **Forget, and leave an empty patch.** The marginal value theorem (Charnov 1976): leave when the intake falls below
  the average. Forgetting is adaptive (Richards & Frankland, Neuron 2017). Hummingbirds remember which flowers they
  emptied, and when, and come back after the refill (Henderson et al., Curr. Biol. 2006). Our regrow guess is this,
  but with one time for all tags and no giving up.
- **Detours need a path.** A robot drawn straight to its goal gets stuck at a barrier: the local minimum of potential
  fields (Koren & Borenstein, ICRA 1991). Animals solve detours with a map: Tolman's cognitive maps (1948). *Portia*
  jumping spiders choose detours that first lead away from the prey (Tarsitano & Jackson 1997). The fix is a path over
  the map, e.g. a wavefront, as an input.
- **Learning within a life.** Evolved Hebbian and neuromodulated plasticity re-adapts when the reward moves, in the
  T-maze (Soltoggio et al. 2008; Floreano & Urzelai 2000). Evolving only the Hebbian rules with an evolution strategy:
  [Najarro & Risi 2020](https://arxiv.org/abs/2007.02686). Recurrent nets that learn to learn:
  [RL²](https://arxiv.org/abs/1611.02779).
- **Curriculum and repertoires.** Worlds generated alongside the agents ([POET](https://arxiv.org/abs/1901.01753),
  [PAIRED](https://arxiv.org/abs/2012.02096)). A repertoire of behaviours chosen from online
  ([Cully et al., Nature 2015](https://arxiv.org/abs/1407.3501)).
- **Testing.** Test on changes held out of evolution (Cobbe et al.), or we only measure the fit to the new training
  worlds.
- **Nothing like our experiments 1–4 found.** No study tested an evolved foraging robot on food taken away and
  barriers put up after evolving in a still world.

- **Walking**
  - Smoother: CAPS ([arXiv:2012.06644](https://arxiv.org/abs/2012.06644)).
  - Style commands such as step frequency and height: Walk These Ways
    ([arXiv:2212.03238](https://arxiv.org/abs/2212.03238)).
- **Sim-to-real**
  - An overhead camera with ArUco markers, refitting the model each night to what the robot did.
  - On the robot, tune only a few parameters, choosing from a repertoire of gaits, and learn without resets
    ([arXiv:2204.03655](https://arxiv.org/abs/2204.03655)). Full learning on the robot is too hard on its servos.
- **Skills**
  - A repertoire from MAP-Elites ([QDax](https://github.com/adaptive-intelligent-robotics/QDax)) as the lower level
    ([arXiv:2204.05726](https://arxiv.org/abs/2204.05726)).
  - Skills found without us: AURORA ([arXiv:1905.11874](https://arxiv.org/abs/1905.11874)), DIAYN
    ([arXiv:1802.06070](https://arxiv.org/abs/1802.06070)), DADS
    ([arXiv:1907.01657](https://arxiv.org/abs/1907.01657)).
  - Signs that the higher brain lacks a command: it keeps a command at its limit, it switches quickly between
    commands, or it does better on an ideal body.
- **Imagining:** a world model, World Models ([arXiv:1803.10122](https://arxiv.org/abs/1803.10122)) and PETS
  ([arXiv:1805.12114](https://arxiv.org/abs/1805.12114)), with curiosity from the ensemble's disagreement
  ([arXiv:1906.04161](https://arxiv.org/abs/1906.04161)). Tried in [Planner](Planner): worth it later, for things
  memory cannot do.
  - What [Planner](Planner) rejected is imagining *when acting* (128 imagined futures every second to pick a move). A
    world model can instead be used for *training*: Dreamer and DayDreamer
    ([arXiv:2206.14176](https://arxiv.org/abs/2206.14176)) train a reflex (a policy net) in imagined rollouts, and the
    robot then acts with that reflex alone. This agrees with "a reflex with memory beat a planner" and is a way to learn
    on the real robot in hours: the world model takes MuJoCo's place, learned from the robot's own experience and
    trusted only a short way ahead (about 15 steps) and near what the robot has done.
- **Learning within a life:** evolved Hebbian plasticity, Najarro & Risi
  ([arXiv:2007.02686](https://arxiv.org/abs/2007.02686)). See [Experiments](Experiments), "What the literature says".
- **Speed:** if the CPU side of evolution becomes the bottleneck, move CMA-ES to the GPU next to MJX with
  [evosax](https://github.com/RobertTLange/evosax).
