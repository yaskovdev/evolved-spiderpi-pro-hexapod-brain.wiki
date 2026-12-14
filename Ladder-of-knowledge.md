The ladder of knowledge: hand-written robots (`spider/oracle.py`) that each know one thing less than the one above,
all else the same, and the evolved brain beside them. Where the score drops between two steps is what that knowledge
is worth; a brain below the step that knows what it knows loses by its use of it. Started in
[exp78](Experiments#78-the-ladder-of-knowledge-where-the-brains-lose), per flat in
[exp87](Experiments#87-the-oracle-in-small-and-big-flats-2026-12-14-running). Updated as the runs finish.

None of the oracles is optimal: they are a lower bound on what each piece of knowledge allows, not a ceiling. Only
`oracle` is near one.

## The table

Score (nominal; the exp73 world, `--life 600`, reserve 0.5). Home: 64 arenas (exp78); flats 2, 4, 5 of
`worlds/train`: 16 arenas (exp87); * only 8 so far.

| Who | Knows the walls | Knows the chargers | Home (52 m²) | Flat 2 (44 m²) | Flat 4 (97 m²) | Flat 5 (144 m²) |
|---|---|---|---|---|---|---|
| `oracle` | all | all | 24.40 | 24.84 | 24.57 | 24.58 |
| `oracle-seen` | all | those seen | 22.65 | 22.94 | 16.07 | 11.91 ± 0.94 |
| `oracle-camera` | those the camera or sonar hit (true posts) | those seen | 20.25 | 22.64 | 8.97 ± 0.88 | 14.17 ± 1.77* |
| `oracle-sonar` | those the sonar hit (true posts) | those seen | 18.07 | 18.04 ± 1.47 | running | running |
| `oracle-sonar-map` | the brain's map | those seen | queued (16 arenas) | running | running | queued |
| The brain (exp79, scored in exp86) | those the sonar hit (its built-in map) | those seen (the same map) | 18.34 | 19.69 | 11.89 | 11.34 |

## What each step knows

- `oracle`: every wall, post and charger, and which chargers are dark.
- `oracle-seen`: every wall and post; only the chargers its camera has seen, and it finds out one has gone dark only
  by getting there. Like a resident who knows the flat.
- `oracle-camera`: only the posts the camera (as a range finder) or the sonar has hit, or it bumped into; it plans as
  if the unknown were free, but its ways cost 3 times as much through cells its sensors have not swept. Like a
  newcomer.
- `oracle-sonar`: as `oracle-camera` without the camera's ranges: the senses the brain has.
- `oracle-sonar-map`: as `oracle-sonar`, but its walls are the brain's own map, built by the brain's code from the
  same senses: so the difference between it and the brain is only the use of the map.
- The brain: starts every episode afresh with the same senses as `oracle-sonar`.

The brain and `oracle-sonar` sense the same but store it differently. An echo ending at a post gives the oracle that
real post exactly (where and how big), on a 5 cm grid. The brain's built-in map only marks the 10 cm cell where the
echo ended, grows it by 2 cells, lets ways cross it at 20 times the cost (the map is often wrong) and takes the
unknown as free. `oracle-sonar-map` splits the gap between them into the map's part and the brain's part.

How `oracle-sonar-map` gets the brain's map: a copy of the brain's compiled step (`spider/fast_reflex.py`) runs
beside it as a pupil that obeys the oracle's commands, so it updates its map from the same senses and expects the
move the body's model gives for the command actually sent (its "blocked" marks come from the same surprise). Each
cell above the brain's obstacle level becomes a 10 cm post for the oracle, one decision late. One difference stays:
the oracle takes these posts as solid (with its usual pad), while the brain's ways may cross them at 20 times the
cost.

## What it shows so far

- With full knowledge a flat's size costs nothing (`oracle` lives all 30 min everywhere). That does not show the world
  is mild: no robot knows the chargers on its first day.
- Not knowing where the chargers are costs 8.5 in flat 4 (`oracle-seen`, which lives only 20 of 30 min there).
- In flat 5 it costs 12.7 (`oracle-seen` lives 14 of 30 min): knowing every wall, it is barely above the brain
  (11.91 ± 0.94 against 11.34), so there the chargers, not the walls, are what is unknown.
- In big flats the camera oracle is no better than the brain.
