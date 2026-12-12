The robot's home, a flat of two rooms (46.8 m² and a 3.1 m² balcony), as a world: the held-out test arena of issue
[#38](https://github.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/issues/38). Brains are evolved in generated
layouts of several rooms and only scored here, so that evolution cannot learn this plan by heart.

![the flat](images/home-arena.png)

- **File:** `worlds/flat.json` (metres, x right, y up): the floor's outline, the walls, the doors (each a box, a wall
  when closed), the built-in fixtures, the rooms. `python -m spider.flat --png flat.png [--closed bedroom balcony]`
  draws it.
- **Source:** the architect's floor plan at 1:100 (a vector PDF, not in the repo): the outline and the walls read
  from its lines, to about 3 cm; the scale checked against its dimensions (7.7 m between gridlines). The rooms' areas
  agree with the plan's: bedroom 11.6 (11.5), living room and hall, one open space, 29.9 (24.1 + 5.8), bathroom 5.4
  (5.4), balcony 3.0 (3.1) m².
- **Doors:** bedroom (closed at night), bathroom (a threshold), balcony (open only in summer). The front door is a
  wall.
- **Not yet:** furniture that moves (bed, sofa, table: some can be walked under) has to be measured; whether the
  robot passes under furniture and over the bathroom threshold has to be measured on the robot. Until then they are
  left out or count as walls.

## In the simulation

`SPIDER_FLAT=worlds/flat.json` makes forage2d's world the flat (`spider/flat.py`, commit 7f9a424):

- **Walls** for the flat world are rows of overlapping posts (the outline's 0.08 m behind its edges, walls and
  fixtures filled with posts at most 0.1 m in radius), which the sonar, the camera and the touching already know.
  They cost about 0.1 s of an 1800 s episode; real wall segments would not be cheaper. In MuJoCo (body3d) they are boxes.
- **Doors** closed are walls: `SPIDER_FLAT_CLOSED` (comma-separated names; the balcony's if unset).
- **Each episode:** the start at random where the robot can stand in a room reachable from the living room; four
  chargers on walls at random, each with a wall behind it, room in front and its plate reachable, at least 1.5 m
  apart (and with `--apart`, out of each other's sight where they can be).
- **The map** (planner2d's `EXTENT`) reaches 15.2 m from the start with a flat, enough for the biggest training
  flats from anywhere (the film below was made with 10 m; the flat world's scores are the same). With the square
  arenas' 2.8 m the brain below loses a third of its score here (18.7 against 25.7 in arena 2000000).
  `SPIDER_EXTENT` sets it for any world. It must be a whole number of the frontier's blocks (0.4 m): at 10 or 15.2 m
  exp68's brain scores in the square arenas within 0.5 of 2.8 m's (4 arenas), at 15 m (blocks half a block off) it lost
  3.5 in one. Runs record it (args.json `extent`, `flat`) and refuse to resume with other settings.

### First film: exp68's brain, never trained here

[films/home-exp68-reserve-0.5-seed1-arena-2000000-3d.mp4](https://github.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/blob/master/films/home-exp68-reserve-0.5-seed1-arena-2000000-3d.mp4)
(`SPIDER_FLAT=worlds/flat.json python -m spider.body3d runs/exp68-reserve-0.5-seed1/champion.npz gaits/omni5.npz 2000000 OUT.mp4 --distance 10 --elevation -80`,
commit 5077d1f).

It starts in the living room, finds the two chargers there and lives on them; when both go dark it searches the
living room but never goes through the door into the bedroom, where the other two are, and its battery runs out at
1424 s (score 20.9; flat world 25.7, full time). In the flat world it lives the whole 1800 s in arenas 2000000 and
2000001 but dies at 810 s and 888 s in 2000002 and 2000003. This is issue 35's gap seen in the home: the brain does
not explore beyond what it has seen.
