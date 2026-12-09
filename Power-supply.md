Research of 9 December 2026; tracked in issue [#2](https://github.com/yaskovdev/evolved-spiderpi-pro-hexapod-brain/issues/2).

Prices are approximate, taken from search snippets or from memory (live Amazon prices could not be obtained); check them
before buying. Unverified points are listed separately below.

## Summary

The battery can be replaced, but not simply "plug in and go". Supply: **OWON SPE3103** (30 V, 10 A, 300 W), about €172.
It is better to connect to the board's screw terminal through XT60, not through the battery connector. On the robot,
fit a capacitor and a TVS diode, hang the cable from above, and plug the supply's mains plug into a smart plug for
emergency restarts.

## Decision

Ordered: **OWON SPE6205** (60 V, 20 A, 500 W, USB/SCPI) from [eleshop.eu](https://eleshop.eu/catalog/product/view/id/7988/s/owon-spe6205-power-supply/category/315/),
€171.89 excluding VAT. It covers the risk of peaks above 10 A and leaves headroom for future projects; `owon-psu` accepts
any `*IDN?` starting with "OWON,SPE". Small parts (wire, pigtails, capacitor, TVS diode, fuse) go in a separate order:
Eleshop does not stock them.

## Minimum

Improve the bench as needed; do nothing in advance. To start, this is enough:

| Item | Price, € |
|---|---|
| OWON SPE3103 (or Kiprim DC310S) | ~172 (117–150) |
| JST SM 2-pin pigtails of both genders (to be sure to get the right one) | ~5 |
| 14 AWG silicone wire, red + black, ~3 m | ~8–10 |
| Optional: 4700 µF 25 V low-ESR capacitor, SMCJ13A TVS diode, 15–20 A fuse with holder | ~10 |

Connection:

- Pigtail of the same gender as the connector on the battery. Shorten its thin wires (usually ~22 AWG) to a few
  centimetres, then 14 AWG.
- Check polarity with a multimeter before the first power-on: red is plus.
- Remove the battery; do not connect it in parallel with the supply.
- Supply: 12.3 V, 10 A limit. Connect the cable with the output off, then turn the output on.
- Keep the first runs short; touch the connector after each one.

When to move on to the rest:

| Sign | What to do |
|---|---|
| The JST SM connector gets warm | XT60 to the board's screw terminal |
| Voltage sags, the Pi reboots on turns | A 15–20 A supply (Mean Well LRS-200-12 + INA260) |
| Voltage above ~13 V when braking | Capacitor and TVS diode, then a brake resistor |
| The cable tangles or twists | Overhead suspension, balancer, slip ring |
| The supply hangs or the protection needs a button press | Shelly smart plug |
| The robot walks off the table or falls | Arena walls |

## Robot

- Board: Hiwonder "Raspberry Pi expansion board B", silkscreen RasAdapter v5.2. It has a blue 2-pin screw terminal, a
  5.5×2.5 DC jack (for charging) and a slide switch. It talks to the Pi through an STM32 and `ros_robot_controller_sdk`.
  - [Board description](https://github.com/Hiwonder-docs/Raspberry-Pi-5-Expansion-Board/blob/main/source/docs/1_Raspberry_Pi_Expansion_Board_Introduction.md)
  - [Board photo](https://wiki.hiwonder.com/projects/SpiderPi_Pro/en/latest/assets/step5.C45gPUKA.webp)
- Operating voltage 9–12.6 V; charge below 10 V ([SpiderPi Pro wiki](https://wiki.hiwonder.com/projects/SpiderPi_Pro/en/latest/index.html)).
- Battery: 3S, 11.1 V, 3500 mAh, 5C (up to ~17.5 A); 40 min of operation ≈ 5.25 A on average.
- Servos: 18 × LX-224HV, 9–12.6 V, 100 mA with no load, 1.7–2 A each when stalled
  ([RobotShop](https://www.robotshop.com/products/hiwonder-hiwonder-lx-224hv-three-connector-bus-high-voltage-servo)).
  The theoretical worst case of 30–36 A does not occur, but peaks while walking may exceed 10 A. They need to be measured.

## Pitfalls

1. **Reverse current from the servos.** A battery absorbs braking energy, a switching supply does not: the voltage may
   jump. On our robot the effect is small, because the Pi and the servos holding the stance consume it themselves.
   - A capacitor at the robot smooths spikes, but will not absorb large events (a hard landing, a leg moved by hand).
   - Set 12.2–12.4 V, over-voltage protection (OVP) at about 13.5 V.
   - At the board: 4700 µF 25 V low-ESR and a TVS SMCJ13A.
   - If the logs show the voltage rising above ~13 V, add a brake resistor board.
   - Do not fit a series Schottky diode: it loses 0.4–0.5 V and blocks the only path for the reverse energy.
2. **Sags.** When a current peak exceeds the supply limit (CC mode), the voltage drops. This risks servo resets and a Pi
   reboot. Keep VIN under load above ~9.5 V. If there are many peaks above 10 A, move to a 15–20 A supply (option
   below).
3. **The battery connector** looks like JST SM, which is usually rated at about 3 A per contact: too little for 5–10 A.
   Remove the battery harness from the blue terminal and connect 14 AWG wire with ferrules. The terminal rating has not
   been checked.
   Do not power through the 5.5×2.5 charging jack.
4. **Never connect the battery in parallel with the supply.** A supply above the battery voltage will charge the LiPo
   uncontrollably, and one below it is useless. Remove the battery (this is also fire safety) and put a ~250 g weight in
   its place (the mass of a typical pack; needs weighing).
5. **Connection order.** Connect the cable with the output off, then turn the output on and raise the voltage smoothly
   (~1 s) with commands. Do not use over-current protection (OCP), or set it above the peaks: CC-mode current limiting
   limits the current rather than switching the output off.
6. **`get_battery()`** will show the voltage at the board. Comparing it with the supply's reading gives the drop on the
   cable. `bus_servo_read_vin` shows the sag at each servo. How the STM32 firmware behaves at low voltage (buzzer,
   shutdown) is unknown.

### Voltage drop on the cable (there and back, 2.5 m one way)

| Wire | 5 A | 10 A | 15 A |
|---|---|---|---|
| 14 AWG | 0.21 V | 0.41 V | 0.62 V |
| 12 AWG | 0.13 V | 0.26 V | 0.39 V |

The flexible suspended part is 14 AWG silicone, the fixed part to the supply is 12 AWG. The supply has no remote voltage
sensing (remote sense), so set 12.4 V.

## Wiring diagram

```
Mains ── smart plug (Shelly) ── supply (12.4 V, 10 A limit, OVP 13.5 V)
Supply + ── 20 A fuse ──┬── 12 AWG, 0.5 m ── XT60 (on the boom) ── 14 AWG silicone, 2–2.5 m ──┐
Supply − ───────────────┘                                                                      ▼
Robot: XT60 ── cable tie on the body ── 4700 µF + SMCJ13A in parallel, right at the board
          └── ferrules ──> blue board terminal (battery harness removed, battery taken out)
The slide switch is always on; the output is switched on and off with SCPI commands.
```

## Power supply

| Model | Specifications | Control | Price, € | Verdict |
|---|---|---|---|---|
| **OWON SPE3103** | 30 V / 10 A / 300 W, switching | USB (CH340), SCPI, `owon-psu` | ~172 ([hinnavaatlus.ee](https://www.hinnavaatlus.ee/5577242/owon-power-supply-programmable-laboratory-ch/)) | **Main choice** |
| Kiprim DC310S | Per a community teardown, the same hardware as the SPE3103 | Same commands | ~117–150 | Cheaper substitute |
| OWON SPE3102 | 30 V / 10 A / 200 W | Like SPE3103 | ~139–150 | 10 A only up to 20 V |
| OWON SPM3103 | SPE3103 + 4½-digit multimeter | Like SPE3103 | ~155 | A separate multimeter is better |
| OWON SPX3103/6103/6205 | 30–60 V / 10–20 A, 3 presets | **Not in the manual** | ~150+ | Do not buy |
| Mean Well LRS-200-12 + INA260 | 12 V / 17 A, probably fanless (check) | Current via I2C sensor | ~35 + 12 | If peaks > 10 A |
| Riden RD6018 + 24 V PSU | 60 V / 18 A | Modbus USB/Wi-Fi | ~150–200 | Not studied in detail |
| Korad KA3010P | 30 V / 10 A | USB, known protocol bugs | expensive on .de | No |
| Siglent SPD1305X, Rigol DP811A | Linear | LAN/USB | 249 / 700+ | 5 A too little / too expensive |

### Differences between similar models

- **SPE3102 vs SPE3103.** The only difference is 200 vs 300 W. We need ~126 W, but 300 W gives the full 10 A up to 30 V
  (headroom for future 24 V or 6S projects) and probably less load on the fan. The €20–30 difference is justified.
- **SPE3103 vs SPM3103.** The SPM adds a multimeter that sits on the same USB: if the instrument hangs, both are lost.
- **SPE vs SPX.** The SPX manual has neither USB nor SCPI; after a protection trip a restart from the front panel is
  needed ([manual](https://owonna.com/probook/SPX_Series_DC_Power_Supply_User_Manual.pdf)).

### Remote control of the SPE3103

- USB-serial CH340 (VID 1A86, PID 7523), 115200 8N1, commands end with LF; drivers are built into macOS and Linux.
  There is an "L" variant with LAN.
- Commands ([programming manual](https://www.owonna.com/software/Application/SP_and_SPE_SPS_programming_manual.pdf)):
  `*IDN?`, `OUTP ON|OFF`, `VOLT`, `CURR`, `VOLT:LIM` (OVP), `CURR:LIM` (OCP), `MEAS:VOLT?`, `MEAS:CURR?`, `MEAS:POW?`,
  `MEAS:ALL:INFO?`. The last one returns V, I, P, the OVP/OCP/OTP flags and the mode (0 standby, 1 CV, 2 CC, 3 fault).
- There is no separate command to reset the protection. A trip is probably cleared with `OUTP OFF` → `OUTP ON`. Check.
- Libraries: [owon-psu](https://pypi.org/project/owon-psu/) (supports SPE, SPM, P4 and Kiprim DC) and
  [kiprim-psu](https://github.com/pasrom/kiprim-psu). In owon-psu the setters silently return `ERR`; check the response.
- The CH340 has no serial number, and the device path may change. Find the port by VID/PID.
- Auto-enabling the output on mains power-up: hold On/Off for 3 s ([SPE manual](https://owonna.com/probook/SPE_Series_Single_Output_Power_Supply_USER_MANUAL.pdf), section 4.6).
  Whether the set voltage and current are retained is not stated, so after boot the host reads `VOLT?` and `CURR?`.
- Current measurement accuracy: 0.1 % ± 10 mA, resolution 1 mA. Measure the polling rate.
- Downsides according to reviews on [EEVblog](https://www.eevblog.com/forum/testgear/owon-spe3103-power-supply/): fan
  noise and ripple spikes.

## Unattended operation

- **Mains power lost.** A supply with auto-enable turns the output on, and the Pi boots by itself. The host checks the
  set points.
- **Robot restart.** First `sudo shutdown` on the Pi and a pause of ~20 s, then `OUTP OFF` and `OUTP ON` with a smooth
  ramp-up.
- **The supply itself hangs.** Restart it with a Shelly Plug S Gen3 smart plug (local API `Switch.Set`,
  [documentation](https://shelly-api-docs.shelly.cloud/gen2/ComponentsAndServices/Switch/)). Plug state after power-up:
  "on". The supply's rear switch is always on.
- **Protection.** OCP off or above the peaks, current limited by CC mode, OVP 13.5 V. A script polls `MEAS:ALL:INFO?`
  and after a fault turns the output on again, with an increasing pause.
- **Getting stuck and falling.** The current is compared with the motion commands 5–10 times per second; plus the IMU,
  and the temperature and voltage of each servo. For example, a current above 12 A for several seconds, or a high
  current with no motion, means the robot is stuck: it stands up, and if that does not help, the power is switched off.
- **Cable.** Suspension above the centre of the arena, a balancer takes up the slack. A slip ring, or untwisting in
  software based on the accumulated heading.
- **Arena.** Walls 10–15 cm high, a mat on the floor.
- **SD card.** Consider a read-only root file system (overlay) or NVMe, since the power will be switched off often.

## Shopping list

| Item | Required? | Price, € |
|---|---|---|
| OWON SPE3103 (or Kiprim DC310S) | yes | ~172 (117–150) |
| Shelly Plug S Gen3 (or Tapo P110) | yes | 20–38 |
| 14 AWG silicone wire, 2.5 m (red + black) | yes | 8–10 |
| 12 AWG wire, 1–2 m | yes | 5 |
| XT60, several pairs | yes | 5–8 |
| Automotive fuse holder + 20 A fuses | yes | 5 |
| 4700 µF 25 V low-ESR capacitor | yes | 3–5 |
| SMCJ13A TVS diode (several) | yes | 1–3 |
| Cable ferrules and crimper, cable tie for securing the cable | yes | 5–15 |
| Boom for suspending the cable or a 0.5–1.5 kg spring balancer | yes | 30–60 |
| Arena walls (profile or plywood), mat | yes | 30–60 |
| Slip ring, 2 wires, 15–30 A | recommended | 40–70 |
| UPS 600–900 VA | recommended | 80–120 |
| ~250 g weight in place of the battery | recommended | 5 |
| Brake resistor board | only if needed | 10–20 |
| Mean Well LRS-200-12 + INA260 | only if peaks > 10 A | ~50 |

Required items: roughly €290–370.

## Check when the supply arrives

1. Whether the voltage and current are retained after mains is disconnected; whether auto-enable works.
2. Whether a tripped over-current protection is cleared with the commands `OUTP OFF` → `OUTP ON`.
3. Peak currents while walking and turning.
4. Whether the voltage rises when the servos brake and when a leg is moved by hand (`get_battery`).
5. The minimum voltage at which the Pi still works; how the board behaves at 9.5–10 V.
6. Whether the board and the Pi boot by themselves on power-up if the switch is on.
7. The SCPI polling rate.

## Check on the robot

1. Photograph the battery connector and measure the pin pitch.
2. The battery label; weigh the battery.
3. The rating of the blue terminal; whether 14 AWG with a ferrule fits.
4. How the 5.5×2.5 jack is wired (do not use it for power until then).
5. Whether the board has a fuse or reverse-polarity protection (for now assume it does not, and check polarity with a
   multimeter).
