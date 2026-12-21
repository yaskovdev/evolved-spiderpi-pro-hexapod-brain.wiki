The ladder of knowledge: hand-written robots (`spider/oracle.py`) that each know one thing less than the one above,
all else the same, and the evolved brain beside them. Where the score drops between two steps is what that knowledge
is worth; a brain below the step that knows what it knows loses by its use of it. Started in
[exp78](Experiments-51-to-100#78-the-ladder-of-knowledge-where-the-brains-lose-2026-12-13-done-the-1024-arena-scoring-stopped),
per flat in [exp87](Experiments-51-to-100#87-the-oracle-in-small-and-big-flats-2026-12-14-done-exploring-pays-in-no-flat),
under the net-energy score in
[exp88](Experiments-51-to-100#88-the-net-energy-score-does-it-rank-the-robots-as-it-should-2026-12-14-running). Updated as the
runs finish.

None of the oracles is optimal: they are a lower bound on what each piece of knowledge allows, not a ceiling. Only
`oracle` is near one, and not under weak chargers: there the resident `oracle-seen`, which knows less (not which
chargers are lit) but waits on a dark charger, scores 0.23–0.38 more in every flat (exp91). `oracle` walks to a
charger as soon as one relights: at home and in flat 2 it takes as much charge as the resident (2.83–2.86 batteries
against 2.89–2.90) but is awake 270–307 s to its 216–223 s and spends 1.64–1.74 to its 1.49–1.51.

## The table

The score is in the first column
([#45](https://github.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/issues/45)):

- **awake**: minutes awake of the 30, less 0.01 a second touching and 1 a blow at full speed. Evolution used it before
  exp89. Sleep, even on a charger, scores nothing.
- **energy**: the net energy, in batteries: what went to the offspring (the charge a full battery cannot hold) plus
  the battery's gain over the episode, less 0.001 a second touching and 0.1 a blow at full speed. 0 is breaking even;
  doing nothing loses the starting battery (still −0.81, lie −0.80).
- **energy, weak**: the same with chargers that refill in 20–40 min, not 10–20 (`--refill 1200 2400`; an emptied one
  relights half full after half that): no charger alone keeps the robot going, all of them together can.

All nominal, the exp73 world (`--life 600`, reserve 0.5). Awake: home 64 arenas (exp78, exp84; `oracle-sonar-map` 16,
exp87), flats 2, 4, 5 of `worlds/train` 16 arenas (exp87), the brain 256 (exp86), still 256. Energy: 16 arenas each
(exp88; the seen-only rows exp91).

| Score | Who | Walls known | Chargers known | Home (52 m²) | Flat 2 (44 m²) | Flat 4 (97 m²) | Flat 5 (144 m²) |
|---|---|---|---|---|---|---|---|
| awake | `oracle` | all | all | 24.40 | 24.84 | 24.57 | 24.58 |
| awake | `oracle-seen` | all | seen | 22.65 | 22.94 | 16.07 | 11.91 ± 0.94 |
| awake | `oracle-camera` | camera (blind near) and sonar hits | seen | 20.25 | 22.64 | 8.97 ± 0.88 | 11.51 ± 1.05 |
| awake | `oracle-camera-settled` | camera (blind near) and sonar hits | seen | 21.17 | 22.03 | 11.98 ± 1.72 | 10.74 ± 1.25 |
| awake | `oracle-camera-explorer` | camera (blind near) and sonar hits | seen | 19.44 | 17.95 | 10.35 ± 1.59 | 9.38 ± 0.78 |
| awake | `oracle-sonar` | sonar hits | seen | 18.07 | 18.04 ± 1.47 | 10.01 ± 1.15 | 9.16 ± 1.09 |
| awake | `oracle-sonar-map` | the brain's map | seen | 11.56 ± 1.15 | 12.68 ± 1.40 | 6.78 ± 0.96 | 7.54 ± 0.86 |
| awake | the brain (exp79) | its own map | its own map | 18.34 | 19.69 | 11.89 | 11.34 |
| awake | still | – | – | 7.92 | 7.92 | 7.92 | 7.92 |
| awake | lie | – | – | 0 | 0 | 0 | 0 |
| energy | `oracle` | all | all | +2.59 ± 0.11 | +2.56 ± 0.15 | +1.99 ± 0.10 | +1.72 ± 0.11 |
| energy | `oracle-seen` | all | seen | +0.28 ± 0.07 | +0.39 ± 0.05 | +0.11 ± 0.06 | +0.04 ± 0.11 |
| energy | `oracle-camera` | camera (blind near) and sonar hits | seen | +0.22 ± 0.06 | +0.36 ± 0.05 | −0.01 ± 0.09 | −0.02 ± 0.11 |
| energy | `oracle-camera-settled` | camera (blind near) and sonar hits | seen | +0.22 ± 0.06 | +0.36 ± 0.05 | −0.01 ± 0.09 | −0.02 ± 0.11 |
| energy | `oracle-camera-explorer` | camera (blind near) and sonar hits | seen | −0.10 ± 0.06 | −0.17 ± 0.05 | −0.32 ± 0.07 | −0.33 ± 0.07 |
| energy | `oracle-sonar` | sonar hits | seen | +0.18 ± 0.06 | +0.29 ± 0.10 | −0.19 ± 0.09 | −0.17 ± 0.12 |
| energy | `oracle-sonar-map` | the brain's map | seen | −0.11 ± 0.14 | +0.09 ± 0.13 | −0.42 ± 0.13 | −0.40 ± 0.13 |
| energy | the brain (exp79) | its own map | its own map | −0.67 ± 0.07 | −0.59 ± 0.06 | −0.85 ± 0.05 | −0.88 ± 0.07 |
| energy | the brain (exp89) | its own map | its own map | +0.24 ± 0.06† | +0.28 ± 0.12† | −0.29 ± 0.13† | −0.17 ± 0.16† |
| energy | camp | all | all | +0.37 ± 0.06 | +0.40 ± 0.05 | +0.19 ± 0.05 | +0.30 ± 0.06 |
| energy | still | – | – | −0.81 | −0.81 | −0.81 | −0.81 |
| energy | lie | – | – | −0.80 | −0.80 | −0.80 | −0.80 |
| energy, weak | `oracle` | all | all | +1.11 ± 0.06 | +1.12 ± 0.10 | +0.71 ± 0.09 | +0.61 ± 0.07 |
| energy, weak | `oracle-seen`, a resident (exp90) | all | all, not which are lit | +1.36 ± 0.06 | +1.35 ± 0.08 | +1.09 ± 0.08 | +0.98 ± 0.06 |
| energy, weak | `oracle-sonar`, a resident (exp90; exp95) | sonar hits | all, not which are lit | +1.28 ± 0.08‡ | +1.22 ± 0.10‡ | +0.86 ± 0.08‡ | +0.60 ± 0.11‡ |
| energy, weak | `oracle-sonar-map`, a resident (exp91) | the brain's map | all, not which are lit | −0.52 ± 0.15 | −0.47 ± 0.19 | −0.93 ± 0.06 | −0.93 ± 0.07 |
| energy, weak | the brain (exp79) | its own map | its own map | −0.83 ± 0.03 | −0.82 ± 0.05 | −0.87 ± 0.04 | −0.88 ± 0.05 |
| energy, weak | the brain (exp89b) | its own map | its own map | −0.28 ± 0.04† | −0.21 ± 0.04† | −0.73 ± 0.14† | −0.61 ± 0.14† |
| energy, weak | the brain (exp90), a resident | its own map | all, not which are lit | −0.02 ± 0.08†‡ | −0.08 ± 0.10†‡ | −0.20 ± 0.09†‡ | −0.37 ± 0.13†‡ |
| energy, weak | the brain (exp90 s7), a resident | its own map | all, not which are lit | −0.04 ± 0.08†‡ | −0.04 ± 0.09†‡ | −0.26 ± 0.08†‡ | −0.20 ± 0.08†‡ |
| energy, weak | the digest teacher (exp93), a resident | its own map | all, not which are lit | +0.47 ± 0.18‡ | +0.82 ± 0.17‡ | −0.59 ± 0.18‡ | −0.65 ± 0.18‡ |
| energy, weak | the brain (exp93's pupil), a resident | its own map | all, not which are lit | +0.72 ± 0.10‡ | +0.61 ± 0.19‡ | −0.44 ± 0.19‡ | −0.61 ± 0.14‡ |
| energy, weak | the brain (exp93's CMA-ES from the pupil), a resident | its own map | all, not which are lit | +0.97 ± 0.11†‡ | +1.30 ± 0.12†‡ | +0.40 ± 0.11†‡ | −0.13 ± 0.14†‡ |
| energy, weak | the brain (exp93's CMA-ES s2, from pupil s2), a resident | its own map | all, not which are lit | +1.20 ± 0.09†‡ | +1.12 ± 0.15†‡ | +0.04 ± 0.15†‡ | −0.39 ± 0.16†‡ |
| energy, weak | the digest teacher (exp93), a resident | its own map, the camera's ranges in it (exp108) | all, not which are lit | +1.18 ± 0.09‡ | +1.22 ± 0.10‡ | +0.70 ± 0.08‡ | +0.34 ± 0.16‡ |
| energy, weak | the brain (exp93's CMA-ES from the pupil), a resident | its own map, the camera's ranges in it (exp108) | all, not which are lit | +1.26 ± 0.07†‡ | +1.40 ± 0.10†‡ | +0.67 ± 0.20†‡ | +0.56 ± 0.13†‡ |
| energy, weak | the digest teacher (exp93), a resident | all, from the start (exp96) | all, not which are lit | +1.15 ± 0.09‡ | +1.20 ± 0.11‡ | +0.76 ± 0.11‡ | +0.71 ± 0.08‡ |
| energy, weak | the brain (exp93's CMA-ES from the pupil), a resident | all, from the start (exp96) | all, not which are lit | +1.31 ± 0.07†‡ | +1.15 ± 0.19†‡ | +1.02 ± 0.08†‡ | +0.71 ± 0.13†‡ |
| energy, weak | camp | all | all | −0.21 ± 0.04 | −0.16 ± 0.04 | −0.37 ± 0.03 | −0.24 ± 0.03 |
| energy, weak | still | – | – | −0.81 | −0.81 | −0.81 | −0.81 |
| energy, weak | lie | – | – | −0.80 | −0.80 | −0.80 | −0.80 |

The camera rows' camera is blind near the robot, as the real one (it was meant to be ideal; a bug, exp78's stop note),
except `oracle-camera` at home under the awake score: its 20.25 is with the ideal camera. Blind near the robot it scores
20.51 ± 0.55 there (64 arenas, exp80) and 19.97 ± 0.19 (640 arenas, exp78's stopped rescoring). still and lie depend
only on the arenas' starting batteries (± 0.03 under energy). Under the awake score camp would score under 0.3: it is
awake only on its walk to the charger (11–17 s in flat 2 and home). † The population's mean at generation 599 (exp89,
its last; at 284 +0.29, +0.31, −0.54, −0.23), 233 (exp89b), 999 (exp90 and exp90 s7, their last; at 233 and 319, before
the fix, −0.06, −0.19, −0.51, −0.26 and −0.12, −0.10, −0.40, −0.45) and 599 (exp93's CMA-ES, seeds 1 and 2, their
last; seed 1 at 113 +0.79, +1.11, +0.12, −0.06, and with the walls known +1.19, +1.38, +0.95, +0.83); exp89b was
stopped at 324. ‡ Scored in the fixed world (bfd9e9a, below). Before the fix the teacher scored +0.56, +0.75, −0.63
and −0.63, the pupil +0.71, +0.40, −0.47 and −0.65.
The digest teacher is hand-written rules on the brain's own inputs, its map among them, the pupil a brain taught by it
(DAgger, seed 1, round 4), and exp93's CMA-ES evolves from the pupil (in the world before the fix). The teacher and the
pupil live the whole episode in 81–100 % of the episodes at home and in flat 2, and die in 38–69 % of them in the big
flats 4 and 5, where they score below exp90's brains. The CMA-ES dies there in none and 25 % (at generation 113 in 19 %
and 38 %) and passes both, by 0.25 ± 0.12 against the pupil at home and by 0.48–0.84 in the other flats (exp93); in flat
5 it is level with exp90 s7. Seed 2, from seed 2's pupil (round 7), is above seed 1 at home (+1.20) and below it in
the big flats (+0.04 and −0.39), where it dies in 25 % and 56 % of the episodes.
With the walls known from the start (`--know-walls`,
[exp96](Experiments-51-to-100#96-what-the-map-costs-the-walls-known-from-the-start-2026-12-15)), as for a robot that has lived in
its flat for days, the teacher and the CMA-ES's brain live the whole episode in 94–100 % of the arenas. The brain comes
within 0.07 of the resident `oracle-seen` (scored before the fixes) at home and in flat 4 and within 0.28 in flats 2 and
5 (at generation 113 within 0.17 in every flat). Their own maps cost them most in the big flats, there mostly for the
walls not yet seen (exp100).
With the camera's ranges in its map too (`--camera-walls --camera-near`,
[exp108](Experiments-101-to-125#108-the-cameras-ranges-in-the-teachers-map-2026-12-15-done-they-save-it-85--of-knowing-the-walls)),
a sense assumed and not yet measured on the robot (7 rays across the camera's 73°, up to 2 m, 5 % noise), the teacher
comes within 0.06 of the walls known at home and in flats 2 and 4, and 0.37 below them in flat 5, where it dies in 3 of
the 16 arenas: over the four flats the ranges give it 90 % of what the walls known give. The CMA-ES's brain, evolved
without them, takes +0.34 from them untaught, to 0.08 below the walls known.

Every number in the table but those marked ‡ ran with some tags hidden in the flats' walls, unseen from their own
plate (a bug of the flats, fixed in bfd9e9a, [exp95](Experiments-51-to-100#95-tags-hidden-in-the-flats-walls-2026-12-15)):
of the 64 tags in each flat's 16 test arenas, 1 at home, 2 in flat 2, 3 in flat 4 and 2 in flat 5. The oracle rows
also ran with the oracle's bug of the spot it stands on (fixed in 1630495, exp94), so they may move a little.

The resident `oracle-sonar`, scored again with both fixes (exp95), moved by less than 0.03: before them it scored +1.27,
+1.21, +0.86 and +0.58 (home, flats 2, 4, 5). Rows joined from score parts without their per-arena tables (exp87–91)
understate their errors by about a tenth: `spider.score_parts` took only the spread within each part (fixed in e96ae76).

The seen-only energy rows were scored again with oracles that wait for a dark charger to relight (exp91,
[#46](https://github.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/issues/46)). Before, knowing no lit charger,
they explored and mostly died. Their scores then: `oracle-seen` +0.13, +0.16, −0.53 and −0.71 (home, flats 2, 4, 5);
`oracle-camera` −0.01 at home and +0.03 in flat 2; in flat 2 settled +0.07, explorer −0.56, `oracle-sonar` −0.40 and
`oracle-sonar-map` −0.81; the weak resident `oracle-seen` +0.03 at home and −0.04 in flat 2.

Under the energy score `oracle-camera-settled` scored exactly as `oracle-camera`, arena by arena, in all four flats
(exp91). Harvesting, every oracle lies down on a lit plate at once, so settled's own rule (below 60 %) is no
different, and its other habit, counting dark a known charger whose tag it should see but does not, changed no
decision: a charger goes dark only when the robot empties it, and the robot knows when. So the explorer's control
under this score is `oracle-camera` itself.

## What each step knows

- `oracle`: every wall, post and charger, and which chargers are dark.
- `oracle-seen`: every wall and post; only the chargers its camera has seen, and it finds out one has gone dark only
  by getting there. Like a resident who knows the flat.
- `oracle-camera`: only the posts the camera (as a range finder) or the sonar has hit, or it bumped into; it plans as
  if the unknown were free, but its ways cost 3 times as much through cells its sensors have not swept. Like a
  newcomer. Its camera is blind near the robot, as the real one: a wall nearer than 0.43–0.63 m reads only as "this
  near or nearer".
- `oracle-sonar`: as `oracle-camera` without the camera's ranges: the senses the brain has.
- `oracle-sonar-map`: as `oracle-sonar`, but its walls are the brain's own map, built by the brain's code from the
  same senses: so the difference between it and the brain is only the use of the map.
- `oracle-camera-settled` and `-explorer` (exp83): `oracle-camera` that lies down on a plate at once below 60 %
  charge and forgets a known charger whose tag it should see but does not; the explorer also explores whenever it
  has more than 60 %. That is their only difference.
- The brain: starts every episode afresh with the same senses as `oracle-sonar`.
- camp (`oracle-camp`): walks to the nearest charger and lies on it for good, charging whenever it is lit.
- A resident (`--know-chargers 1`, exp90): a seen-only oracle that starts knowing every charger's place, as a robot
  that has lived in the flat would, though not which are lit.
- still: stands awake till its battery is empty; lie: lies down at once anywhere. Both are computed, not run.

Under the energy score the oracles harvest: they sleep on a lit charger till it goes dark, then walk to the nearest
lit one they know. Knowing no lit one, `oracle` sleeps where it is. The others know only the chargers they have seen
(a resident: all of them), and they count one they found dark as lit again once it must have relit (half the slowest
refill). With every one they know dark, they sleep on the nearest till it relights (#46, exp91); knowing none, they
explore. The explorer also explores whenever its battery is above 0.6, and sleeps on the lit chargers it passes.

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
- In big flats the camera oracle is no better than the brain, and the sonar oracle, with the brain's senses, is below
  it (10.0 and 9.2 against 11.9 and 11.3 in flats 4 and 5).
- Under the awake score exploring when charged pays in no flat: settled is above explorer everywhere, in flats 4 and 5
  within the noise (exp84, exp85, exp87).
- Planning on the brain's own map, the sonar oracle drops below planning on its own: by 5–6 in the small flats (12.68
  against 18.04 in flat 2, 11.56 against 18.07 at home), 3.2 in flat 4 (6.78 against 10.01) and 1.6 in flat 5 (7.54
  against 9.16), and it is below the brain itself everywhere (19.69, 18.34; 11.89, 11.34).
  So the brain's map is much poorer than the oracle's, and the brain copes with it better than the oracle does. Part
  of that is that the oracle takes the map's false posts as solid, while the brain's ways may cross them.

Under the energy score (exp88, first numbers):

- In every flat `oracle` (+2.6, +2.6, +2.0, +1.7 in flat 2, home, flats 4, 5) > camp (+0.4, +0.4, +0.2, +0.3) > the
  brain (−0.6 to −0.9), as #45 predicted; still and lie lose their starting battery (−0.8).
- Before exp91, `oracle-seen` (+0.16 in flat 2, +0.13 at home) was below camp: knowing no lit charger, it explored
  and died (10 of 16 episodes in flat 2, 13 of 16 at home), while camp waits on its charger till it relights. So the
  step from `oracle` to `oracle-seen` measured `oracle-seen`'s policy more than its knowledge. In the big flats it
  died in every episode and fell to −0.53 and −0.71 (flats 4 and 5), below exp89's brain at generation 39
  (−0.32, −0.18). Waiting for a charger to relight instead, it lives every episode in flat 4 and scores +0.11 ± 0.06
  there (exp91), below camp (+0.19): it hardly leaves the first charger it finds (1.0 sleeps, awake 78 s).
- Waiting too, none of the seen-only oracles scored so far beats camp in any flat (exp91): −0.17 to +0.39 at home and in
  flat 2 (camp +0.37, +0.40), −0.42 to +0.11 in flats 4 and 5 (camp +0.19, +0.30). In the big flats they still die in
  some episodes: `oracle-seen` in 2 of 16 in flat 5, `oracle-sonar` in 4 of 16 in either, `oracle-sonar-map` in 9 of 16
  in flat 4. Camp starts knowing where the nearest charger is; they first have to find one.
- The brain was evolved for the awake score: it never fills its battery (nothing to the offspring), and in the big
  flats (4, 5) it does no better than standing still.
- With weak chargers camp loses in every flat (−0.16 to −0.37; #45 predicted −0.19) while `oracle` still gains (+1.1
  in flat 2 and home, +0.7 and +0.6 in flats 4 and 5): one charger alone no longer keeps a robot going, harvesting
  several still does. The brain does no better than standing still (−0.82 to −0.88).
- Knowing every charger from the start (a resident, exp90), `oracle-seen` under weak chargers still died in every
  episode before exp91, at about 10 of 30 min: it ate from each charger once (1.5 batteries, 0.9 of them to the
  offspring), then, all of them dark, explored till its battery was empty. At home and in flat 2 it scored +0.03 and
  −0.04: above weak camp, far below `oracle` (+1.1), which sleeps till one relights. Again its policy, not its
  knowledge, was what limited it (#46). Waiting instead, it lives every episode and scores +1.36, +1.35, +1.09 and
  +0.98 at home and in flats 2, 4 and 5 (exp91): above `oracle` in every flat (see the top).
- Evolved under this score from exp79's brain (exp89; exp89b with weak chargers), the brain learns within about 40
  generations to walk to a charger and sleep on it till the end: it camps, and so stops dying in flat 2 and at home.
  It stays below camp in every flat, most in flats 4 and 5, where it finds no charger in a fifth to a third of the
  episodes (camp knows where the nearest is). At generation 284 it still camps (at home and in flat 2 it eats from
  0.9–1.0 different chargers an episode), and in training it has not gained since generation 40. With weak chargers
  (exp89b) it camps too, from generation 40 till 324, where it was stopped (exp90's control).
- Knowing every charger from the start (exp90, as a resident), the brain begins to harvest: it gets up when its
  charger goes dark and walks to another, eating from 1.3–1.5 different chargers an episode at generations 118 and 161
  and from 1.8–2.0 at 233 and 319 (weak camp 1.0, the resident `oracle-seen` 4.0); exp89b, the same without the knob,
  eats from 1.0–1.2 at generations 120, 233 and 320. But exp90's walks cost about half of the extra charge, so at
  233 and 319 it is only a little above weak camp at home (−0.06 and −0.12 against −0.21) and level with it in flat 2,
  far below the resident (+1.36, +1.35): it takes a third of the resident's charge (1.0–1.1 batteries against 2.9).
  Knowing each charger by a chance of 0.75, it scores as knowing them all; by a chance of 0.5, as knowing none: it
  keeps its harvest but pays for searching for the others, mostly on walls (exp90's probe of forgetting).
