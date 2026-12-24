Long evolution runs go on two Windows PCs besides the Mac. All three run them the same way: from a queue
([pueue](https://github.com/Nukesor/pueue), issue #24), whose daemon starts the next run as soon as a slot is free. On
the PCs the daemon lives in WSL's Ubuntu-22.04, started by a Windows scheduled task, so runs go on with nobody logged
on and resume after a reboot. The scripts are in the
repository's [`pc/`](https://github.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/tree/master/pc).

| | pc1 | pc2 |
|---|---|---|
| CPU | | Threadripper PRO 3995WX, 64 cores, 128 threads |
| RAM | | 256 GB (WSL sees 125 GB) |
| GPU | RTX 3080 Ti 12 GB | RTX 3090 24 GB |
| SSH alias on the Mac | `pc1` (user `yasko`) | `pc2` (user `yaskovdev`) |

Runs are niced to 10, so the PCs stay usable; a run takes as many threads as its `--threads`.

## Setting up a PC

1. **OpenSSH server** (PowerShell as administrator):
   ```
   Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0
   Set-Service sshd -StartupType Automatic; Start-Service sshd
   ```
   For an administrator account the key goes to `C:\ProgramData\ssh\administrators_authorized_keys` (with
   `Add-Content`, not by running the key line), readable only by Administrators and SYSTEM:
   ```
   icacls C:\ProgramData\ssh\administrators_authorized_keys /inheritance:r /grant "Administrators:F" /grant "SYSTEM:F"
   ```
   Check the host key's fingerprint on the PC (`ssh-keygen -lf C:\ProgramData\ssh\ssh_host_ed25519_key.pub`) against
   what the Mac sees the first time, then add a `Host` alias to the Mac's `~/.ssh/config`.
2. **WSL and Ubuntu-22.04**: `wsl --install --no-distribution`, reboot, then
   `wsl --install -d Ubuntu-22.04 --no-launch`. Create the user and `/etc/wsl.conf`:
   ```
   [boot]
   systemd=false
   [user]
   default=<user>
   ```
   With `systemd=true` the package upgrades fail ("Failed to connect to bus" in libc6's postinst). Other distributions
   are not needed: the scripts always name `-d Ubuntu-22.04` (on pc1 the default is Docker's).
3. **The code**: clone the repository both in Windows (for `install.ps1`) and in WSL's home, then in WSL
   `bash pc/setup.sh`: it installs uv, Python 3.12 (Ubuntu's 3.10 is too old for mujoco), the packages of
   `requirements-gpu.txt`, pueue and pueued (in `~/.local/bin`), and links `~/spider-status`.
4. **The task**: in Windows, `powershell -ExecutionPolicy Bypass -File pc\install.ps1`. It copies the scripts to
   `%USERPROFILE%\spider` and registers and starts the task `spider-pueue`, which runs `pc/daemon.sh` (the pueue
   daemon) in Ubuntu-22.04; it removes the old runner's tasks (`spider-evolve`, `spider-evolve-2`). Then set the slots:
   `wsl -d Ubuntu-22.04 --cd ~ -- .local/bin/pueue parallel N` (pc1 2, pc2 10). On the Mac: `brew install pueue`,
   `brew services start pueue`, `pueue parallel 4` (more at once ran it out of memory, see below).
   It also writes `%USERPROFILE%\.wslconfig` with WSL's idle shutdowns off (`instanceIdleTimeout=-1` under
   `[general]`, `vmIdleTimeout=-1` under `[wsl2]`); `wsl --shutdown` applies it. By default WSL stops the distribution
   15 s and its VM 60 s after the last `wsl.exe` session ends, killing runs started without one (`nohup` over ssh):
   on 12.12 pc2's exp66 delay-10 runs died at generations 577 and 567 when the task's other runs finished.

The GPU walker (`spider.evolve --gpu`, see [GPU](GPU)) needs an NVIDIA driver with CUDA 13; driver 561 (CUDA 12.6) is
too old for it.

## Running

- **Queue a run** from the Mac: `pc/submit.sh HOST [-g GROUP] [-l LABEL] [-o FILE] [-t THREADS] [-a ID] [-p PRIORITY]
  spider.planner2d evolve ... --run runs/<name>`, HOST `mac`, `pc1` or `pc2`. It goes into that machine's queue, in the
  group GROUP (default `default`), labelled LABEL or the run's name, and starts when a slot is free and its threads fit
  the machine (see Cores), and with `-a` once the task ID there has ended well (pueue's `--after`); runs already going
  are not touched. With `-p` it starts before the tasks of a lower priority (default 0) waiting for the group's slots,
  and `bash pc/priority.sh HOST PRIORITY ID...` sets the priority of tasks queued already: on 21.12 it put exp159's and
  exp161's 21 runs on pc2 ahead of exp156's 120 scores, queued before them. (`pueue edit`, which it uses, leaves
  the tasks before an id it does not find locked; `pueue stash ID`, then `pueue enqueue ID`, frees one.) To go on with
  a run that will reach its `--generations`, queue the same command with more after it (`-a`), so it resumes by itself.
  It prints the threads the run takes, then how busy the machine is (`pc/busy.sh
  GROUP`: the threads busy, the runs waiting for theirs and the runs queued in the group), so a machine whose runs
  would wait shows when they are queued: on 20.12 pc2's four evolutions took 60 of its 64 threads, so exp120's scores
  queued there ran one at a time with seven waiting, while pc1 stood idle. Queue scores this way too, their
  output into FILE (from the repo; else the log) and the parts of a score split into parts labelled `<job>-<number>`
  (see Watch), e.g. `pc/submit.sh pc2 -g oracle -l exp92-seen-2-0 -o runs/exp92/seen-2-0.txt
  SPIDER_FLAT=worlds/train/2.json spider.planner2d score oracle-seen ... --threads 1 --first 0`. The machine's clone
  must be at the commit the run needs: `bash pc/pull.sh [HOST...]` (default pc1 pc2) pulls there and fails unless each
  is then at the Mac's HEAD, pushed (on 21.12 a pull run on the Mac instead left pc2 behind, and exp161's distil
  failed on its new flag). Args with spaces or shell characters are not supported. A run queued again resumes from
  its `es.pkl`.
- **The teacher and its pupil** (since 22.12): `pc/teacher.sh` queues the hand-made teacher's runs, its arm named by
  letters that `pc/teacher_flags.sh` turns into flags (a table at its head), e.g. `MIFOD5KG35B50L05Z60U4P`, the teacher
  since exp170: `OUT=exp175 P=3 pc/teacher.sh deaths pc2 "" ARM:FLAT...` its deaths over six hours in the flats (`all`
  for home and 1 to 9; `ARM:FLAT:ARENA`, as `U4PWIu4:1:133`, runs that one arena in both worlds at 1 thread, a smoke
  run), `films` the film of an arena and `cells` its score at k0 and k0.5 with `--each` tables (exp149's cells). An
  arena is one of score's, as `133` or as its seed `2000133`, in both (since 23.12; before, `films` took only the seed
  and failed at the start on `133`, and `deaths` took only `133` and on the seed would have run another arena).
  `EXP=exp176 pc/pupil.sh pc2 "" ARM` queues the arm's pupil as exp169's: the distil, the graft of exp93-memory's
  forgetting, two `distil_fit`s and its deaths in flats 1, 3, 4 and 5 (`FLATS`), each after the one it needs (`-a`);
  `TEACHER_HOST` adds the teacher's deaths there, `CELLS=1` its 20 cells after the graft. It distils with distil's own
  `--robust 0.5` (`ROBUST`; otherwise the pupil's name ends in `R` and its digits, `R1`): from exp156's decision to
  exp179's it took 1, which with the untaught lying motion (U) lost to 0.5. `DRY=1` prints the
  commands. `EXP=exp165 BRAIN=runs/exp160-PWF8…-s1 pc/cells.sh pc2` queues a brain's 20 cells (to
  `runs/EXP/EXP-<name>-<flat>-k<k>-s21600`). Until 22.12 they were `q164.sh`, `q165.sh` and `qcells.sh` in
  `/tmp/x113`, which the plans of exp163 to exp176 cite: the same commands (their dry runs compared). `FUSED=1`
  (since 22.12, [issue 61](https://github.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/issues/61)) distils with
  `--fused-rnn --torch-threads 1`: one fused torch call a window instead of a Python loop over its steps, within
  1.5e-7 of the loop's loss after 12 Adam steps, its training about three times faster (a smoke on pc2: round 0
  41.5 s against 14.1 s, round 1 76.8 s against 24.1 s, round 0's fits the same). exp204 and exp207 seemed to show
  its pupils dying stuck three times as often, but over six seeds (exp208) they die as the loop's do, and on the same
  data it lands 30 times closer to the loop than another shuffle of the batches: use it (a distil on pc2 63 min
  against 109). The log and `rounds.csv` split each round's seconds into episodes, training and test.
- **Status**: `ssh pc2 'wsl -d Ubuntu-22.04 -- bash ~/spider-status'` (on the Mac `bash pc/status.sh`): the threads
  busy, the slots, each queued run's id, state (`Waiting`: started by the queue, waiting for threads) and last
  generation. A run's log: `pueue log <id>` (in WSL: `.local/bin/pueue`, with `--cd ~`).
- **Stop a run**: `pueue kill <id>`; `pueue remove <id>` drops it from the list. A run cut off by a reboot, a crash or
  `wsl --shutdown` shows as killed and is resumed in place when the task starts the daemon again (checked on pc2 on
  12.12: `wsl --shutdown`, then the task, and both runs went on): `pc/daemon.sh` reads from pueue's saved state which
  tasks were running before the daemon starts, restarts them, and starts again the groups that were going, which
  pueue pauses on starting if they have queued tasks. A task queued after one (`-a`) waits on it again; tasks killed
  by hand stay killed. Till 15.12 the daemon restarted every killed task unless a later task carried its label, and
  left the groups paused: pc2 had 64 tasks of the experiments stopped on 14.12 waiting to start at its next reboot,
  pc1 9 (checked on the Mac on 15.12 with a second daemon killed under its tasks). To restart a run on new code,
  `pueue kill <id> && pueue restart --in-place <id>` keeps one task.
- **Pause a machine** (to free its CPUs for a while): `pueue pause` stops the runs where they are (SIGSTOP: their memory
  stays taken) and starts no new ones; `pueue start` lets them go on. On the PCs:
  `ssh pc1 'wsl -d Ubuntu-22.04 --cd ~ -- .local/bin/pueue pause'`.
- **Lights** (for the night): `bash pc/lights.sh off|on [HOST...]` on the Mac (default pc1 pc2) switches the PCs' RGB
  lighting off and back on with OpenRGB in their Windows (a portable copy in `%USERPROFILE%\OpenRGB`, downloaded on
  first use); runs going on are not touched. `off` saves the lighting into OpenRGB's profile `before-off` first, which
  `on` loads, then sets the Razer mice to their rainbow (the profile holds them black). The RGB RAM needs the PawnIO
  driver (`winget install -e --id namazso.PawnIO`). On 24.12 it darkened pc1 (MSI board and its fans, Gigabyte RTX 3080
  Ti, HyperX RAM) and pc2 (ASRock board, its fans and the CPU cooler, MSI RTX 3090). A device whose only mode is Direct
  (pc2's Corsair K55 RGB PRO keyboard) lights up again as soon as OpenRGB exits, so `off` leaves an OpenRGB in the
  background holding it black (till `on`, the next `off` or a reboot).
- **Watch**: `pc/watch.sh [-b prefix]... [hosts]` on the Mac (hosts `mac pc1 pc2` by default) exits as soon as a queued
  run ends on any machine, done or failed, a machine has nothing running or queued (idle, from the start too), or a PC
  does not answer three polls; left running in the background, it tells at once that a run is to be fetched and scored
  and a machine is free. Leave out of the hosts a machine meant to stay idle. It sees only pueue tasks, so queue all
  work, scores too, rather than starting it in a shell (on 13.12 the Mac sat idle unnoticed after scores run that way).
  (Before the queue it counted processes against the count at its start, so it missed runs started after it.) Tasks
  labelled `<job>-<number>` are the parts of one job (a score split into parts) and end together: it reports
  `<highest id>:<job>-*` once all of them have ended, but a failed part at once. So a run's name must not end in a bare
  number. (Until 14.12 each part ended the watch: 128 times for exp91.) Likewise `-b exp102-` makes the tasks whose
  labels start with `exp102-` one batch (an experiment's scores), reported as `<highest id>:exp102-*` once all of them
  have ended on that machine, a failed one at once. (Until 15.12 each of a batch's runs ended the watch.)
- **Fetch results**: `pc/fetch.sh HOST PATH...` on the Mac copies results from a PC into the repo, e.g. `pc/fetch.sh
  pc2 runs/exp127 'runs/exp127-*/fitness.csv'` (globs quoted, so that the PC expands them; directories go whole).
  `pc/pack.py` on the PC tars them, leaving out the files of the runs not ended (each queued or running task's `-o`,
  `--each`, `--png` and `--run`), so a file half written is not taken for a finished one: on 20.12 a tar taken by hand
  brought a `distil_fit` output still being written.
- **Send files**: `pc/send.sh HOST PATH...` on the Mac is the other way (since 20.12): it tars the repo's PATHs
  (directories go whole), copies the tar to the PC's Windows home, and `pc/unpack.py` there unpacks it into WSL's clone
  and deletes it. For a start brain, or a run that ended on another machine (`pc/fetch.sh` it first) to be scored on
  this one, e.g. `pc/send.sh pc2 runs/exp134-PWF8DKCRSMI-s2`. Send only runs that have ended.
- **Cores**: a queued run starts only when its threads fit the machine's budget (`pc/gate.py`, since 14.12,
  [#47](https://github.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/issues/47)): its physical cores (pc2 64, pc1 8,
  the Mac 14) or the number in `~/.spider-threads` (a lower one where an evolution's speed matters most). A run takes
  `-t THREADS` if given, else its `--threads` (times its `--processes`), its `--workers` or its module's default
  (`planner2d evolve` 4, `planner2d score` every core: give scores `--threads 1`). Busy are the threads of the runs let
  in and of every other `python -m spider.*` process: those queued with a plain `pueue add` or started in a shell
  count too, but do not wait (but `spider.population_mean`, which takes none: with `--at` it may wait for hours). Runs
  are let in by their priority, then in the order they came, so small ones do not starve a big one, and one
  bigger than the budget runs alone. A run's priority is its pueue task's (`pc/submit.sh -p`, `pc/priority.sh`), read
  as it comes to the gate (since 21.12: before, the gate let runs in only in the order they came, and a P2 probe would
  have waited an hour on the Mac behind four P1 deaths runs whose slots had come free before it). The groups' slots
  (`pueue parallel N -g GROUP`) now bound only how many runs start: on pc2 `default` 16 (the
  evolutions), `oracle` 32 and `probe` 16 scores. Before the gate the slots alone bounded the threads, up to 144 on
  pc2's 64 cores, and beyond 64 an evolution slows several times, though it still gets all its CPU time:
  on 14.12 exp90's generations took 27 s with only the two evolutions (8 threads each) going, about the same beside
  32 one-thread scores of `oracle-seen`, 74 s beside 39 of exp88's heavier ones (camera and sonar oracles), 100 s
  beside 64 of `oracle-seen` and 270 s beside exp88's and exp90's 65 scores. The scores lose less: 64 at
  once finished 36 a minute (89 s each), 32 at once 27 (58 s each), one alone 1.7 (36 s).
- **Memory**: the Mac has 36 GB. On 12.12 nine 1024-arena scores at once (12 to 27 GB each before `score` ran the arenas
  in batches) ran it out of memory and a watchdog panic rebooted it. Keep results under `runs/`, not `/tmp` (cleared at
  reboot). Till 0579345 (21.12) a run's record (`spider.deaths`, scores) was held twice at its end: a deaths run of 64
  six-hour episodes in a flat took up to 9.7 GB on pc2; 16 one-hour episodes in flat 5 peak at 0.88 GB since, 1.97 GB
  before. Since 23a2329 (21.12) the gate bounds the memory too, as it does the threads: a run starts only when its
  memory fits the machine's budget, 3/4 of its memory (pc2 94 GB, pc1 23, the Mac 27) or the GB in `~/.spider-memory`.
  A run takes `-m GB` (its peak) if given, else its module's (`spider.deaths` 6 GB, `spider.distil` 8: pc2's 64
  threads let 16 deaths runs of 4 threads go at once, 3 to 5.5 GB each; at 8 GB each, on 22.12, 11 of them kept 20
  threads idle). Held is what each run let in and each other `python -m spider.*` process holds now (resident, with
  the processes under it), or its peak if more: one that grows past its peak keeps the next runs out, but runs let in
  together are bounded only by their peaks, so give a bigger one `-m`. `pc/status.sh` prints the memory held. On 21.12
  a distil took 2 GB in its round 1 and 3 GB in round 4 on pc2, 6.4 GB in round 4 on the Mac.
- **Speed**: profile a slow tool before speeding it up. `pc/submit.sh HOST -l prof-NAME spider.profile
  runs/prof/NAME.prof spider.MODULE ARGS...` (d332036) runs the module under cProfile, writes its stats and prints the
  functions with the most time (only the main thread is timed, and numba's compiled code counts to the Python function
  that calls it). On 22.12 a deaths run (64 six-hour arenas in flat 8, 4 threads) took 1360 s on pc2
  (`runs/prof/deaths-f8.txt`): 172 s compiling numba's functions anew, which every commit touching any `spider/*.py`
  forced, and most of the rest in the reflex's frontier. d831a6f keeps each robot's last frontier while nothing it
  reads has changed (deaths runs 1.6 to 2.1 times faster with the same deaths, byte for byte: exp170e's flat 7 on the
  Mac 31:40 to 15:28 min); eb89326 keys numba's cache on the modules its functions can read and the ones they import
  (`spider.numba_key`), so a change elsewhere keeps it; 8281928 compiles the deaths' true way lengths and the oracle's
  gaps (the gaps 6 times faster on one thread of pc2, 21 on all the Mac's; the same bits on both). After the first two
  the same run took 460 s on the Mac (`runs/prof/deaths-f8-kept.txt`): the reflex 146 s, its walls (`wall_ranges`)
  100 s, the moves 79 s.
- **The same bits on each machine**: a teacher's runs give the same bytes on the Mac and on the PCs (exp183 reran
  pc2's flats 5 and 7 on the Mac), so an experiment's runs may be split among the machines. A pupil's differ a little
  on the Mac: on 22.12 exp182's pupil (seed 1, flat 1, the deaths run of pc2's task 3137) rerun gave pc2's bytes on
  pc1 (`runs/bits182`), but on the Mac 1 of the 128 arena-worlds differed (robust 2000145: both live, energy 8.038
  against 8.026), presumably the network's arithmetic on the Mac's ARM. Compare a pupil's runs by arena on the PCs,
  or count the Mac's differences as noise.
- **Links in a worktree (the loss of 22.12)**: `pc/same_bits.sh` and the worktrees of edits link `.venv` and `runs` to
  the main clone's. Until 1b2da8e `.gitignore` held `.venv/` and `runs/`, which match directories, not links, so
  `git add -A` in a worktree added the two links, and 1de0173 (the pan, exp193) tracked them. Git takes ignored files
  as expendable: checking that commit out (the Mac's pull and `pc/pull.sh`, at 17:01) put each link where its
  directory stood and deleted the directory, every run and venv on the three machines. 1b2da8e untracks the links and
  ignores `.venv` and `runs` without the slash, links too (`tests/test_ignore.py`); add a commit's files by name, not
  by `git add -A`. Recovered: the teacher's brain exactly (`gaits/exp93-memory.npz`: a copy grown with plates-known
  was in the Mac's /tmp, its all-zero column taken out; a run cut by the loss printed its 25 death lines again byte
  for byte, exp192), the venvs (pinned to the versions in the PCs' uv caches), the logs of the runs going then, and
  the pupils' start brain to within 0.003 a weight (`gaits/pupil-start.npz`, from a distil smoke's round 0:
  [Reproducing results](Reproducing-results)). Lost: every other run, among them the baselines (exp181, exp187 and
  exp188, rerun from 17:30) and the pupils (exp182 to exp191).
- Start brains and results are not in git: send start brains with `pc/send.sh` (before 20.12: `scp` a tar of
  `runs/<name>` via `C:/Users/<user>/spider/` and unpack it in WSL's clone); results come back with `pc/fetch.sh` (see
  Running).
- `%USERPROFILE%\spider` holds only `install.ps1` and `setup.sh`; the old runner's files (args.txt, run.sh, launch
  scripts) were moved to its `old-runner` folder on 12.12.
- To update the scripts: `bash pc/pull.sh` from the Mac (or `git pull` in WSL's clone); runs already going keep the
  code they started with. After a change to `install.ps1` or `setup.sh`, copy them to `%USERPROFILE%\spider` and run
  them again.
