Long evolution runs go on two Windows PCs besides the Mac. Both run them the same way: in WSL's Ubuntu-22.04, started
by a Windows scheduled task, so they go on with nobody logged on and resume after a reboot. The scripts are in the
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
   `requirements-gpu.txt`, and links `~/spider-status`.
4. **The task**: in Windows, `powershell -ExecutionPolicy Bypass -File pc\install.ps1`. It copies the scripts to
   `%USERPROFILE%\spider` and registers the task `spider-evolve`, which runs `run.sh` in Ubuntu-22.04.
   It also writes `%USERPROFILE%\.wslconfig` with WSL's idle shutdowns off (`instanceIdleTimeout=-1` under
   `[general]`, `vmIdleTimeout=-1` under `[wsl2]`); `wsl --shutdown` applies it. By default WSL stops the distribution
   15 s and its VM 60 s after the last `wsl.exe` session ends, killing runs started without one (`nohup` over ssh):
   on 12.12 pc2's exp66 delay-10 runs died at generations 577 and 567 when the task's other runs finished.

The GPU walker (`spider.evolve --gpu`, see [GPU](GPU)) needs an NVIDIA driver with CUDA 13; driver 561 (CUDA 12.6) is
too old for it.

## Running

- `%USERPROFILE%\spider\args.txt`: one run per line; `#` comments a line out. A line starting `spider.` is a module and
  its arguments (`spider.planner2d evolve ... --run runs/<name>`); anything else is passed to `spider.evolve --gpu`.
  Windows line endings are fine. Logs go to `spider\logs\<run name>.log`.
- `spider\start.cmd` starts the task, `spider\stop.cmd` stops every run. Runs resume from their `es.pkl`, so stopping,
  editing `args.txt` (for example the threads) and starting again loses at most a generation.
- To write `args.txt` from the Mac, go through WSL: `ssh pc2 'wsl -d Ubuntu-22.04 -- bash -c "cat >
  /mnt/c/Users/<user>/spider/args.txt"' < args.txt` (user `yaskovdev` on pc2, `yasko` on pc1); `scp` failed or did not
  take effect. `stop.cmd` sometimes needs a second call: wait until `pgrep -fc "python -u -m spider"` in WSL gives 0
  before `start.cmd`.
- From the Mac: `ssh pc2 'wsl -d Ubuntu-22.04 -- bash ~/spider-status'` prints the last generation of each run.
- `pc/watch.sh [hosts]` on the Mac exits as soon as a machine (the Mac or a PC) runs fewer evolutions than when it
  started; left running in the background, it tells at once that a machine needs new work.
- Start brains and results are not in git: copy them with `scp` (a tar of `runs/<name>`) and unpack in WSL's clone.
- To update the scripts: stop, `git pull`, run `install.ps1` again, start (a running `run.sh` cannot be replaced).
