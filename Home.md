The details behind the [README](https://github.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain): how the model was
built and matched to the real robot, every experiment with its numbers, and the plans.

- [Model](Model): the MuJoCo model and how it was checked against the CAD assembly.
- [The real robot](The-real-robot): connecting to it, matching the model's servos and senses to it, the gaits on it.
- [Evolving gaits](Evolving-gaits): the task, gaits from scratch, rough ground.
- [Walking on command](Walking-on-command): turning, then any way on command (omni1–omni3).
- [Flat world](Flat-world): the higher brain, evolved in a 2D world where the robot is a disc.
- [Home arena](Home-arena): the robot's flat as a world, the test arena for living at home.
- [Foraging](Foraging): a virtual battery and AprilTag food, the first drive beyond wandering.
- [Planner](Planner): a learned world model, memory and a planner with evolved drives; planning or memory?
- [Experiments](Experiments): a log of experiments on the evolved brains in changed worlds: prediction first, then the
  test (older ones on [Experiments 1 to 50](Experiments-1-to-50), [51 to 100](Experiments-51-to-100),
  [101 to 125](Experiments-101-to-125), [126 to 150](Experiments-126-to-150) and [151 to 200](Experiments-151-to-200)).
- [Ladder of knowledge](Ladder-of-knowledge): hand-written robots knowing ever less beside the brain: where it loses.
- [Robot sessions](Robot-sessions): prepared batches of tests on the real robot, checked in the model first.
- [Measuring the sonar](Measuring-the-sonar): the real ultrasonic sensor, and how to fit the flat world's sonar to it.
- [GPU](GPU): evolving on an NVIDIA GPU with MuJoCo MJX.
- [Computing on PCs](Computing-on-PCs): setting up a Windows PC with WSL for long runs, and running them there.
- [Reproducing results](Reproducing-results): how every brain in `gaits/` was grown: the run, the commit, the command.
- [Lessons](Lessons): what the project has learnt about evolution, the model and the robot, and method; read before planning.
- [Goals and plan](Goals-and-plan): the goal (an artificial animal living in a room on its own), what it should learn to want, and the steps there.
- [Power supply](Power-supply): powering the robot from a bench supply for long experiments.

Open questions and experiments for later are [issues](https://github.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/issues).
