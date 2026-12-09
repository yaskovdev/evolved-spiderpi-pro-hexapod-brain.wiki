How to measure the real ultrasonic range finder, to fit the sonar of the [flat world](Flat-world) to it (issue
[#5](https://github.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/issues/5)).

## What the flat world assumes now

`spider/world2d.py`, all guesses to be replaced by measurements:

| | Now | Measured by |
|---|---|---|
| Where | 0.115 m ahead of the body's centre | (the CAD) |
| Beam | the nearest of three rays at −8°, 0°, 8° | the pole, the angled wall |
| Range | 0.02–4 m | the wall at 0.03–4 m, the open room |
| Noise | Gaussian, 0.01 m | every `still` |
| Dropouts | 2 % of readings read the maximum | every `still` |
| Rate | a reading whenever the brain asks (once a second) | `rate` |

## The sensor

The Hiwonder I2C ultrasonic module with two RGB lights: address 0x77 on I2C bus 1, write register 0, read two bytes,
the distance in millimetres (little-endian). The Hiwonder SDK's `Sonar.py` (e.g. in
[TonyPi](https://github.com/Hiwonder/TonyPi/blob/main/HiwonderSDK/hiwonder/Sonar.py)) does just that and clips the value
to 5000; `robot/sonar_probe.py` keeps it raw and records failed reads.

## The protocol

`robot/session.py` runs these steps one by one ([Robot sessions](Robot-sessions)); by hand: copy
`robot/sonar_probe.py` to the robot and run it there over ssh. It does not touch the servos, so the robot can lie
on its belly, released, to save the battery (repeat a few of the measurements standing: the sensor is higher then and
the floor may echo differently). Distances are from the front of the sensor. Each `still` reads for 10 s, 20 times a
second, and appends everything to `sonar_probe.json`; copy that back into `robot/captures/`.

1. **Rate.** `python3 sonar_probe.py rate`: how long a read takes (it must fit the 25 Hz loop with the servos) and how
   often the module really measures.
2. **Range, a wall squarely.** `python3 sonar_probe.py still D 0 wall` for D = 0.03, 0.05, 0.1, 0.2, 0.3, 0.5, 1, 1.5,
   2, 3, 4 and as far as the room allows. Then nothing ahead at all (the longest open direction of the room, or a
   doorway): `still 9 0 open`.
3. **Angle, a wall at 1 m.** `still 1 A wall` for A = 10, 20, 30, 40, 50, 60, 70: where the echo goes away (it may
   then read the maximum, or something far).
4. **Beam, a thin pole.** A chair leg or a broom handle (a few cm thick) at 0.5, 1 and 2 m, moved sideways so that its
   bearing from the sensor's axis is 0, 5, 10, 15, 20, 30°: `still 1 15 pole`. Where it stops being seen gives the
   beam's half-width at each distance.
5. **Round obstacles, like the world's.** A bucket or a ball (0.1–0.35 m across) at 0.5 and 1 m: `still 0.5 0 bucket`.
6. **Soft things.** A sofa, a curtain, a person at 1 m: `still 1 0 sofa`.

## Fitting

From these: the range limits, the noise against distance, the dropout rate (failed reads, the maximum, wild values),
and the beam: the rays' angles in the world should be where the pole and the angled wall stop being seen. Then evolve
the higher brain again in the fitted world.

Later, with the loop on the Pi: the same readings while walking, for the noise of the moving body.
