## Turning on command

The first behaviour beyond walking: the brain gets a command, turn left (1), go straight (0) or turn right (-1), and
`--task turn` scores it on doing what it is told, 0.5 rad/s, in three parts of an episode with the commands in a random
order (`walker.turning_fitness`). `--brain steer` is the modular brain with the command as one more input of every leg
(mirrored for the right legs); `--start` with a modular brain begins from its gait, the command's weights at zero.

turn1 (`gaits/turn1.npz`) is mod2 trained on from there on the GPU (population 96 × 8 episodes, 500 generations, test
1.33): in the model it turns 96° and -98° where the command asks for 95°, goes straight within 1° and slides sideways
1 cm. From zero weights the same brain reached 1.24 in as many generations. On the real robot
(`robot/walk_brain.py gaits/turn1.npz 4 turn=L`, `turn=R`) it turned about 90° left and 95° right in 4 s (115° asked),
but jerkily: its targets change 1.6 times as much from one period to the next as mod2's walking straight
(`robot/captures/walk_turn1_*.json`).

The model's servos follow anything, so jerks cost a brain nothing there. `--smooth` weighs a penalty for them: the
squared second differences of the brain's targets, summed over the joints and the steps, per second. Over 10 s mod2
scores 1.89 on it and turn1 2.97.

turn2 (`gaits/turn2.npz`) is turn1 trained on with `--smooth 0.3` (sigma 0.08, 1000 generations): its jerk fell to
0.98, a third of turn1's, while it turns as well (96° and -96° where 95° is asked; 1.37 without the penalty against
turn1's 1.33). With `--smooth 0.1` the jerk fell to 1.50 at 1.42. A steer brain trained from mod3 the same way did worse
(test 0.81 with the penalty against turn2's 1.08). On the real robot it twitched (see [Matching the model to it](The-real-robot#matching-the-model-to-it));
turn3 (`gaits/turn3.npz`) is turn2 trained on with the robot's senses.

```
.venv/bin/python -m spider.evolve --gpu --run runs/turn --brain steer --task turn --hidden 8 --start gaits/mod2.npz --sigma 0.1 --ramp 0 --population 96 --episodes 8
```

## Going any way on command

`--task omni` asks for any move: in each segment a turn rate, a speed forward (or back) and a speed sideways, each from
-1 to 1 (1 is 0.5 rad/s left, 0.2 m/s forward, 0.1 m/s left), the speed of the move at most 1. The fitness is how far
the body went the way asked: the distance asked minus how far from where it was asked to it ended up (standing still
scores 0), minus how far the turn missed (`walker.omni_fitness`). `--brain omni` is the modular brain hearing all three
commands, mirrored for the right legs (the turn and sideways change sign); `--start` with a steer or modular brain
begins from its gait, the new commands' weights at zero. On the robot: `robot/walk_brain.py gaits/X.npz 6 turn=0
ahead=1,-1,0 aside=0,0,1`.

```
.venv/bin/python -m spider.evolve --gpu --run runs/omni --brain omni --task omni --hidden 8 --start gaits/turn2.npz --sigma 0.05 --ramp 0 --population 96 --episodes 8 --smooth 0.3
```

omni1 (`gaits/omni1.npz`) is the run above, 1500 generations: test 0.50 (from about -1.5 at the start), 0.63 without
the penalty, jerk 0.45, half of turn2's. In the model, asked each command for 10 s (asked in brackets):

| command | forward, cm/s | sideways, cm/s | turn, °/s |
|---|---|---|---|
| forward | 18.9 (20) | 0.0 (0) | 0.0 (0) |
| back | -15.5 (-20) | 0.2 (0) | 0.0 (0) |
| left | -0.6 (0) | 7.7 (10) | -0.3 (0) |
| right | -0.5 (0) | -7.7 (-10) | 0.4 (0) |
| forward-left | 13.3 (14) | 7.1 (7) | 0.0 (0) |
| turn left | 0.9 (0) | -1.2 (0) | 28.0 (28.6) |
| turn right | 1.0 (0) | 1.1 (0) | -27.7 (-28.6) |
| forward, turning left | 17.3 (20) | 0.0 (0) | 26.2 (28.6) |
| stand | 0.0 (0) | 0.0 (0) | 0.1 (0) |

With `--smooth 0.1` and sigma 0.1 it followed the commands a little more closely (back -16.1, sideways 8.6) with more
jerk (0.56). On the real robot omni1 twitched (see [Matching the model to it](The-real-robot#matching-the-model-to-it)). omni2 (`gaits/omni2.npz`) is omni1
trained on with the robot's senses: it follows the commands as well or a little better (back -16.6, sideways 8.3, turns
28.8 and -28.6, turning at most 0.4 °/s while asked to go straight) with half the jerk.
Trained on for another 1000 generations (2500 in all), it became omni3 (`gaits/omni3.npz`): sideways 8.8, back -16.8,
turns ±29.0; on the test seeds 0.72 on flat ground against omni2's 0.67, and 0.68, 0.59 and 0.23 against 0.62, 0.52 and
0.11 on 2, 3 and 5 cm bumps it never met, with the same commands' jerk (12).
Two more fine-tunings with the robot's senses (`runs/sense-omni1` to 4000 generations, then `runs/sense-omni2` with
sigma 0.03) made omni4 (`gaits/omni4.npz`): 0.77 on flat ground, 0.74, 0.62 and 0.28 on 2, 3 and 5 cm bumps, jerk 11.7;
see The-real-robot for how it does with the real servo.

With the servo as measured in the model ([Model](Model), commit a357298) the gaits before slide and score far lower
(omni4 0.13). Retrained from omni4 on 3 cm bumps for 1330 generations (`runs/real-servo-rough-omni-from-omni4`, Mac) it
became omni5 (`gaits/omni5.npz`): 0.78 on flat ground, 0.78, 0.75 and 0.58 on 2, 3 and 5 cm bumps (omni4 there:
0.13, 0.18, 0.17, 0.15), its feet sliding half as much (0.48 against 1.0). Retrained on flat ground instead (PC, at
generation 900) it does as well on flat ground (0.79) but worse on bumps (0.31 on 5 cm). Finished (2000 generations,
`runs/real-servo-omni-from-omni4` and `-from-omni3`, PC): 0.80 and 0.77 on flat ground, 0.77/0.74, 0.68/0.65 and
0.29/0.30 on 2, 3 and 5 cm bumps, sliding 0.46 and 0.50. Flat ground alone does not teach bumps, so omni5 stays. Not
yet tried on the robot.

Of the IMU, only the gyro's yaw rate matters, and only to the brains asked to turn: with it held at zero omni2 scores
0.38 instead of 0.67 (0.30 instead of 0.52 on 3 cm bumps) and turn3 1.18 instead of 1.38, so they steer by how fast they
turn; with gravity or the other gyro axes held at standing, or for mod5 with the whole IMU held, the scores on flat
ground stay within 0.03 (`walk_brain.py` subtracts the gyro's bias). On bumps, which it never met, turn3 does better
without gravity (0.31 against 0.19).
