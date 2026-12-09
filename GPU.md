`spider.evolve --gpu` walks all episodes of a generation at once on an NVIDIA GPU with MuJoCo MJX on Warp
(`spider/mjx_walker.py`; Linux or WSL, a driver with CUDA 13, `pip install -r requirements-gpu.txt`). The episodes are
the same as on the CPU, to the random numbers. On an RTX 3080 Ti against the CPU of a MacBook: 5.4 million steps a
second (40 times as many), a generation of 2048 brains × 8 episodes on flat ground in 29 s (20 times as fast), of
1024 × 8 on 5 cm bumps in 86 s (7.5 times as fast; 2048 × 8 does not fit in 12 GB).

Warp collides with height fields a little differently: on 4 cm bumps the GPU scores gaits 0.02–0.05 lower than the CPU
(on flat ground they agree to 0.003), so a champion from rough ground is checked again with `spider.walker`.

```
.venv/bin/python -m spider.evolve --gpu --run runs/mod-gpu --brain modular --hidden 8 --population 2048 --episodes 8
```
