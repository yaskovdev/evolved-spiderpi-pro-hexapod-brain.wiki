`spider/model.py` builds an approximate [MuJoCo](https://mujoco.org) model: 18 position-controlled servos (LX-224HV,
1.96 N*m), IMU, ultrasonic range finder, foot contacts. Known: the total mass (3.1 kg), the default stand of the
Hiwonder SDK, the hip mounts, the leg segment lengths (44.5, 75.2, 137.7 mm) and the body size, checked against the CAD
assembly (STEP) from Hiwonder, and the servo lag and stiffness, fitted to the real robot (see [The real robot](The-real-robot)). Guessed: the part masses.
The arm is only a mass on the body so far.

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
