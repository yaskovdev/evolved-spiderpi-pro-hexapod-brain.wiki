`spider/model.py` builds an approximate [MuJoCo](https://mujoco.org) model: 18 position-controlled servos (LX-224HV,
0.8 N*m under load), IMU, ultrasonic range finder, foot contacts. Known: the total mass (3.1 kg), the default stand of the
Hiwonder SDK, the hip mounts, the leg segment lengths (44.5, 75.2, 137.7 mm) and the body size, checked against the CAD
assembly (STEP) from Hiwonder, and the servo lag and stiffness, fitted to the real robot (see [The real robot](The-real-robot)). Guessed: the part masses.
The arm is only a mass on the body so far.

## The servos (since commit a357298)

Measured with `robot/servo_step.py` ([Robot sessions](Robot-sessions), session 0b): a command takes effect after a
dead time of 35 ms, then the servo turns at about 180 °/s and settles with a lag of τ 0.03 s; under load it is as
strong as 0.8 N·m, not the 1.96 of the data sheet. Before, the model had 20 ms, 333 °/s, τ 0.14 and 1.96 N·m: τ had
been fitted on the SDK's gait, whose long move times hid how fast the servos are. Every episode randomises the dead
time ×0.7–1.3, the speed ×0.7–1.2, τ ×0.7–1.3, the strength ×0.8–1.25.

With it MuJoCo walks omni3 as far as the robot (forward 0.91 m in 4 s against 0.90, turning 268° in 8 s against 254°),
but sideways still 0.44–0.48 m against 0.33–0.36 ([#11](https://github.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/issues/11)).
The gaits evolved before score much lower in it (omni3 0.72 → −0.08, omni4 0.77 → 0.13 on the omni test): with fast
servos their feet slide twice as far and fewer than three stand more often. Retrained, omni4 became omni5
(0.78; [Walking on command](Walking-on-command)).

The CAD check made the tibia 11 mm longer (126.5 mm came from the inverse kinematics of the SDK) and raised the hips
25 mm, to the middle of the body. The gaits of [Evolving gaits](Evolving-gaits) were evolved on the old model; on the refined one they lose little
(test on flat ground, and on 6 cm bumps for the gaits evolved on rough ground):

| Gait | Old model | Refined |
|---|---|---|
| mod1 | 1.62 | 1.60 |
| cpg1 | 1.49 | 1.47 |
| rough-cpg1 | 1.29, bumps 1.14 | 1.25, bumps 1.14 |
| rough-cpg1-ft | 1.22, bumps 0.72 | 1.18, bumps 0.81 |
| rough-mod1 | 1.53, bumps 1.30 | 1.47, bumps 1.30 |
