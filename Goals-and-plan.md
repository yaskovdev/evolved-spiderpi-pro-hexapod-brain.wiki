## The goal

An **artificial animal that lives in a room on its own**. If a magic wand were at hand, it would be an android you
cannot tell from a person. Without one, an insect is a fair, small version of the hardest part of that: living on
its own in the world, looking after itself and adapting. The hexapod cannot jump or eat, and has only a claw, but it
can do the rest.

It should:

1. **Look after itself.** It keeps its charge up and its servos cool. Food can be real: a tag can be a charging
   station that it docks with on its own.
2. **Make the room its territory.** It explores, remembers where things are, and forms habits and routes.
3. **Adapt.** Furniture moves, a feeder is taken away, a barrier goes up: it copes. The tests are on the
   [Experiments](Experiments) page.
4. **React to the living.** It is curious about a person or a cat, and wary.

How we know we are there:

- **Days on its own:** how long it lives with no one stepping in.
- **The tests of change:** [Experiments](Experiments) 1–4 and the held-out ones.
- **Does it look alive:** whether an observer reads its behaviour as an animal's. A Turing test for animals.

The forerunner: Grey Walter's tortoises, Elmer and Elsie (1949). They explored a room and went back to their hutch on
their own to recharge. This is their descendant, with legs, memory and evolved brains. The sonar makes it partly a
bat, too.

## How

The robot is a continuous experiment: it lives on a power supply, watched by an agent. The agent runs brains on it,
refits the model to what it did, and evolves on, in simulation or on the robot itself (see
[`AGENTS.md`](https://github.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/blob/master/AGENTS.md)). Any method
that works best is fair: evolution, classical algorithms or learning. Where in doubt, compare them, as with the
hand-written baseline in [Experiments](Experiments).

To live on its own, the robot needs motivation. Candidates from the research on intrinsic motivation:

- **Homeostasis:** "hunger" grows with time, "food" is coloured blocks it finds with the camera and picks up with the
  arm. "Fatigue" is the temperature of the servos: a natural need to rest that also looks after the hardware. On the
  power supply there is no charge to keep up, so a virtual battery stands in for it: it drains even at rest (so that
  standing still is not the best strategy), faster when walking, and fills when the robot "eats": stands close to an
  AprilTag ("food") for a few seconds, as its own camera sees. The brain sees only the charge, not the rule, which must
  be strict, or evolution will cheat it. The model gets the same battery and food: first in the flat world, [Foraging](Foraging).
- **Curiosity:** a reward for what it cannot predict yet (Schmidhuber; Oudeyer).
- **Empowerment:** a drive towards states where it can influence more, such as not falling over or getting stuck
  (Klyubin, Polani, Nehaniv; Salge).

Curiosity and empowerment serve survival too, but their worth cannot be computed, so they are drives of their own
whose weights evolution tunes, as in "Where do rewards come from?" (Singh, Lewis, Barto): the fitness is how long the
robot lives, the drives only help it. They conflict (to explore or to eat while the battery is low), so their weights
depend on the robot's state, a small evolved module like neuromodulation.

The drives give no commands themselves; they are terms of one cost, and the higher brain plans with the world model
(step 6 of the plan) every 1–2 s:

1. Sample a few dozen commands (turn, forward, sideways).
2. Imagine where each leads: the next state from the world model.
3. Score each: hunger (how much nearer the food), fatigue (how much it heats the servos), curiosity (how much the
   ensemble's predictions disagree), empowerment (how different the states reachable from there are), weighted by
   the state.
4. Send the best to the walking brain, as the commands now given by hand.

Later a network can learn to give a good command at once, without the search: a habit learned from planning.

## Plan

Optimistic: possible in principle, but with no guarantees on this hardware.

Next (under way, tracked in issue
[#5](https://github.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/issues/5)): a walking skeleton, every layer below in its simplest form, working together on the robot end to end, to find where the real
bottlenecks are. Then improve one layer at a time.

- Sense: the ultrasonic range finder (simpler than the camera).
- Drive: one, wandering without bumping into things (the distance covered, minus collisions).
- Higher brain: a tiny network from the range to the turn, forward and sideways commands, evolved in a flat world where
  the robot is a disc moving as omni3 does the commands (with its measured errors as noise): first version done, see
  [Flat world](Flat-world).
- Walking brain: omni3 as it is.
- On the robot: both brains on the Pi in one loop.
- The overhead camera only records the path, to compare it with the flat world.

1. **Smooth walking and turning, then any direction on command.**
   - Smoothness as in CAPS ([arXiv:2012.06644](https://arxiv.org/abs/2012.06644)): besides the jerk penalty, penalise
     jumps of the outputs under small sensor noise, and add the same low-pass filter on the outputs in the model and on
     the robot.
   - Style commands next to speed and turn (step frequency, step height), as in Walk These Ways
     ([arXiv:2212.03238](https://arxiv.org/abs/2212.03238)).
2. **Robustness and getting up after a fall.**
3. **Automatic sim-to-real:** an overhead camera with ArUco markers, refitting the model to what the robot did, perhaps
   learning on the robot itself.
   - A small network as the servo model ([arXiv:1901.08652](https://arxiv.org/abs/1901.08652)), refitted every night
     to the camera data.
   - On the robot, tune only a few parameters, for example by choosing from a repertoire of gaits as in "Robots that can
     adapt like animals" ([arXiv:1407.3501](https://arxiv.org/abs/1407.3501)) and learning without resets
     ([arXiv:2204.03655](https://arxiv.org/abs/2204.03655)); full learning on the robot is too hard on its servos.
4. **Senses:** wandering with the ultrasonic sensor, chasing a ball with the camera.
5. **A hierarchy of brains:** a higher brain gives commands to the walking brain (football with a ball, following a
   person, tag).
   - A repertoire of gaits from MAP-Elites ([QDax](https://github.com/adaptive-intelligent-robotics/QDax)) as the lower
     level, as in hierarchical quality-diversity ([arXiv:2204.05726](https://arxiv.org/abs/2204.05726)).
   - Signs that the higher brain lacks a command: it keeps a command at its limit, switches quickly between commands to
     make up a missing one, does better on an ideal body that does any command exactly than on the walking brain, or,
     given a spare output that costs it something, uses it. Then teach the walking brain the missing command.
   - Who chooses the commands: the basic ones (speed, turn, sideways) are ours, as they are clear and easy to check on
     the robot; further skills can be found without us, with descriptors learned by an autoencoder as in AURORA
     ([arXiv:1905.11874](https://arxiv.org/abs/1905.11874)) or skills that only have to differ, as in DIAYN
     ([arXiv:1802.06070](https://arxiv.org/abs/1802.06070)) and DADS
     ([arXiv:1907.01657](https://arxiv.org/abs/1907.01657)); we look at what they do and name them.
   - The higher brain does not need the legs, so it evolves in a flat world on the GPU, millions of steps a second: the
     robot a disc that moves as the walking brain does the commands (as measured, with its errors as noise), with the
     virtual battery, the servos' heat, food tags and the camera's field of view. Only the walking brain needs MuJoCo.
6. **Optional: imagining the future.** A predictor learned from the robot's own data ("after command X I will be
   there") built into the higher brain, which tries commands in it before acting; evolution shapes how the brain uses
   it, as World Models evolved a controller on top of a learned predictor
   ([arXiv:1803.10122](https://arxiv.org/abs/1803.10122)). Its errors drive curiosity: disagreement of several
   predictors shows where they are unsure before acting ([arXiv:1906.04161](https://arxiv.org/abs/1906.04161)).
   A first step, after PETS ([arXiv:1805.12114](https://arxiv.org/abs/1805.12114)):
   1. The robot walks for an hour or two on random commands of 1–2 s each, logging the command, the IMU and its shift
      seen by the camera.
   2. An ensemble of about five small networks learns to predict the IMU and the shift after a command.
   3. The higher brain samples a few commands in the ensemble and picks the best, on the Pi itself.
   4. Evolution tunes how it picks: the weights of the goals and of curiosity, how far ahead it looks.
   In the flat world first: [Planner](Planner).

Throughout: if the CPU side of evolution becomes the bottleneck, move CMA-ES to the GPU next to MJX with
[evosax](https://github.com/RobertTLange/evosax).
