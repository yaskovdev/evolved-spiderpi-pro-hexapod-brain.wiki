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
