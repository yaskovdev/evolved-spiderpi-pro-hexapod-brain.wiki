How every brain in [`gaits/`](https://github.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/tree/master/gaits) was
grown, so that a good result can be grown again.

## How to grow a brain again

1. Check out the commit the run started from: `git checkout <commit>`.
2. Run the command in a fresh run directory. It stops one generation after the champion was saved, so the champion
   of the new run is the brain in `gaits/`. Every run uses seed 1 unless the command says otherwise.
3. Compare its `test` (in `fitness.csv` and in the `.npz`) with the one in the table.

The result can still differ a little: the GPU and the thread pools do not add numbers in the same order every time, and
a run that was stopped and resumed later may have resumed on a newer commit.

## Since 2026-12-09: launches.txt

Every evolving script (`evolve`, `world2d`, `forage2d`, `forage_mj`, `map_elites`) appends a line to
`runs/<run>/launches.txt` on every start and every resume: the date, the commit (with `-dirty` if the code had changes
not committed yet) and the exact command. When a brain is saved to `gaits/`, add its row below from that file.

## The brains

The start commit of the older runs is the last commit before the run's `args.json` was written, which is how it was
recovered on 2026-12-09; the code could have had changes not committed yet. "Added in" is the commit that saved the brain
to `gaits/`, with its numbers in the commit message.

| Brain | Run, generation | Machine | Started | Start commit | Added in | Command |
|---|---|---|---|---|---|---|
| `cpg1` | `runs/cpg1`, generation 830 | Mac | 2026-12-06 15:49 | [148d250](https://github.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/tree/148d250) | [4c91c15](https://github.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/commit/4c91c15) | `python -m spider.evolve --run runs/cpg1 --brain cpg --hidden 8 --sigma 0.3 --population 48 --episodes 4 --ramp 300 --start zero --generations 831` |
| `forage1` | `runs/forage2d-from-wander2-meal-near`, generation 1470 | Mac | 2026-12-09 05:16 | [a5f5bc0](https://github.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/tree/a5f5bc0) | [c6c4620](https://github.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/commit/c6c4620) | `python -m spider.forage2d evolve --run runs/forage2d-from-wander2-meal-near --hidden 8 --sigma 0.3 --population 64 --episodes 16 --init gaits/wander2.npz --meal 0.5 --near 1.0 --generations 1471` |
| `forage2` | `runs/forage2d-margin-half-robust-from-forage1`, generation 1650 | Mac | 2026-12-09 07:31 | [a4e4cc4](https://github.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/tree/a4e4cc4) | [e73cbb4](https://github.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/commit/e73cbb4) | `python -m spider.forage2d evolve --run runs/forage2d-margin-half-robust-from-forage1 --hidden 8 --sigma 0.2 --population 64 --episodes 16 --init gaits/forage1.npz --meal 0.5 --near 1.0 --regrow 60.0 --margin 0.06 --robust 0.5 --generations 1651` |
| `gait4` | `runs/gait4`, generation 1700 | Mac | 2026-12-06 10:44 | [1f6a66e](https://github.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/tree/1f6a66e) | [6ced6d1](https://github.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/commit/6ced6d1) | `python -m spider.evolve --run runs/gait4 --hidden 16 --sigma 0.05 --population 64 --episodes 4 --ramp 0 --start tripod --generations 1701` |
| `mod1` | `runs/mod1`, generation 900 | Mac | 2026-12-06 13:25 | [6ced6d1](https://github.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/tree/6ced6d1) | [bde9ed0](https://github.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/commit/bde9ed0) | `python -m spider.evolve --run runs/mod1 --brain modular --hidden 8 --sigma 0.3 --population 48 --episodes 4 --ramp 300 --start zero --generations 901` |
| `mod2` | `runs/mod-gpu-small`, generation 399 | PC (GPU) | 2026-12-07 18:26 | [e9de698](https://github.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/tree/e9de698) | [5749033](https://github.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/commit/5749033) | `python -m spider.evolve --run runs/mod-gpu-small --brain modular --hidden 8 --sigma 0.3 --population 48 --episodes 4 --ramp 300 --start zero --gpu --generations 400` |
| `mod3` | `runs/mod-gpu-384`, generation 799 | PC (GPU) | 2026-12-07 19:45 | [24a1255](https://github.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/tree/24a1255) | [6873311](https://github.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/commit/6873311) | `python -m spider.evolve --run runs/mod-gpu-384 --brain modular --hidden 8 --sigma 0.3 --population 384 --episodes 8 --ramp 300 --task walk --start zero --gpu --generations 800` |
| `mod4` | `runs/walk3-smooth03`, generation 940 | PC (GPU) | 2026-12-08 05:05 | [6873311](https://github.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/tree/6873311) | [061b24d](https://github.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/commit/061b24d) | `python -m spider.evolve --run runs/walk3-smooth03 --brain modular --hidden 8 --sigma 0.05 --population 96 --episodes 8 --ramp 300 --task walk --smooth 0.3 --start gaits/mod3.npz --gpu --generations 941` |
| `mod5` | `runs/sense-mod4`, generation 1450 | PC (GPU) | 2026-12-08 13:26 | [b456741](https://github.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/tree/b456741) | [89bb652](https://github.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/commit/89bb652) | `python -m spider.evolve --run runs/sense-mod4 --brain modular --hidden 8 --sigma 0.05 --population 96 --episodes 8 --ramp 0 --task walk --smooth 0.3 --start gaits/mod4.npz --gpu --generations 1451` |
| `omni1` | `runs/omni-turn2`, generation 1350 | PC (GPU) | 2026-12-08 07:33 | [c4691c6](https://github.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/tree/c4691c6) | [597c70c](https://github.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/commit/597c70c) | `python -m spider.evolve --run runs/omni-turn2 --brain omni --hidden 8 --sigma 0.05 --population 96 --episodes 8 --ramp 0 --task omni --smooth 0.3 --start gaits/turn2.npz --gpu --generations 1351` |
| `omni2` | `runs/sense-omni1`, generation 1490 | PC (GPU) | 2026-12-08 13:26 | [b456741](https://github.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/tree/b456741) | [89bb652](https://github.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/commit/89bb652) | `python -m spider.evolve --run runs/sense-omni1 --brain omni --hidden 8 --sigma 0.05 --population 96 --episodes 8 --ramp 0 --task omni --smooth 0.3 --start gaits/omni1.npz --gpu --generations 1491` |
| `omni3` | `runs/sense-omni1`, generation 2440 | PC (GPU) | 2026-12-08 13:26 | [b456741](https://github.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/tree/b456741) | [ed4347d](https://github.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/commit/ed4347d) | `python -m spider.evolve --run runs/sense-omni1 --brain omni --hidden 8 --sigma 0.05 --population 96 --episodes 8 --ramp 0 --task omni --smooth 0.3 --start gaits/omni1.npz --gpu --generations 2441` |
| `rough-cpg1-ft` | `runs/rough-cpg1-ft`, generation 420 | Mac | 2026-12-07 02:49 | [49799c1](https://github.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/tree/49799c1) | [93d8ec7](https://github.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/commit/93d8ec7) | `python -m spider.evolve --run runs/rough-cpg1-ft --brain cpg --hidden 8 --sigma 0.05 --population 48 --episodes 4 --ramp 0 --terrain 0.05 --start gaits/cpg1.npz --generations 421` |
| `rough-cpg1` | `runs/rough-cpg1`, generation 1320 | Mac | 2026-12-06 22:42 | [048fee8](https://github.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/tree/048fee8) | [53537bf](https://github.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/commit/53537bf) | `python -m spider.evolve --run runs/rough-cpg1 --brain cpg --hidden 8 --sigma 0.3 --population 48 --episodes 4 --ramp 300 --terrain 0.05 --start zero --generations 1321` |
| `rough-mod1` | `runs/rough-mod1`, generation 1210 | Mac | 2026-12-07 00:43 | [a65d159](https://github.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/tree/a65d159) | [5b2f27e](https://github.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/commit/5b2f27e) | `python -m spider.evolve --run runs/rough-mod1 --brain modular --hidden 8 --sigma 0.3 --population 48 --episodes 4 --ramp 300 --terrain 0.05 --start zero --generations 1211` |
| `turn1` | `runs/turn-ft1`, generation 500 | PC (GPU) | 2026-12-07 19:45 | [24a1255](https://github.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/tree/24a1255) | [151c2c8](https://github.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/commit/151c2c8) | `python -m spider.evolve --run runs/turn-ft1 --brain steer --hidden 8 --sigma 0.1 --population 96 --episodes 8 --ramp 0 --task turn --start runs/mod-gpu-small/champion.npz --gpu --generations 501` |
| `turn2` | `runs/turn-smooth03`, generation 999 | PC (GPU) | 2026-12-07 23:44 | [53f70d5](https://github.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/tree/53f70d5) | [6873311](https://github.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/commit/6873311) | `python -m spider.evolve --run runs/turn-smooth03 --brain steer --hidden 8 --sigma 0.08 --population 96 --episodes 8 --ramp 0 --task turn --smooth 0.3 --start gaits/turn1.npz --gpu --generations 1000` |
| `turn3` | `runs/sense-turn2`, generation 1400 | PC (GPU) | 2026-12-08 13:26 | [b456741](https://github.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/tree/b456741) | [89bb652](https://github.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/commit/89bb652) | `python -m spider.evolve --run runs/sense-turn2 --brain steer --hidden 8 --sigma 0.05 --population 96 --episodes 8 --ramp 0 --task turn --smooth 0.3 --start gaits/turn2.npz --gpu --generations 1401` |
| `wander1` | `runs/world2d-wander1`, generation 740 | Mac | 2026-12-09 03:21 | [47ef6d1](https://github.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/tree/47ef6d1) | [c62dd17](https://github.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/commit/c62dd17) | `python -m spider.world2d evolve --run runs/world2d-wander1 --hidden 4 --sigma 0.5 --population 64 --episodes 16 --generations 741` |
| `wander2` | `runs/world2d-robust-wander-h8`, generation 1290 | Mac | 2026-12-09 04:04 | [c62dd17](https://github.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/tree/c62dd17) | [a5f5bc0](https://github.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/commit/a5f5bc0) | `python -m spider.world2d evolve --run runs/world2d-robust-wander-h8 --hidden 8 --sigma 0.5 --population 64 --episodes 16 --robust --generations 1291` |

Notes:

- `turn1` starts from `runs/mod-gpu-small/champion.npz`, which is `mod2`: use `--start gaits/mod2.npz`.
- `omni2` and `omni3` come from the same run, `sense-omni1`: it was first run to generation 1500 (`omni2`), then
  resumed to 2500 (`omni3`).
- `forage1`'s run was later resumed to generation 4000, but its champion did not change after generation 1470.
- On the PC, the commands run in WSL in `~/evolved-spiderpi-pro-hexapod-brain` (see [GPU](GPU)).
