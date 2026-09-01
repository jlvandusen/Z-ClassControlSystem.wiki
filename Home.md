# Z-Class Control System

Firmware, tooling and documentation for the **Z-Class BB-8** drive system — a ball-bot
with an ESP32 drive brain (balance PIDs, Bluetooth gamepads), a Feather 32u4 body node
(dome tilt servos, dome spin, audio), a Trinket M0 IMU node and an ESP32 dome (lights +
the wireless console bridge). The `bb8` CLI builds, flashes, monitors, tunes and keeps
itself updated from this repo.

**Get it:** [Releases](https://github.com/jlvandusen/Z-ClassControlSystem/releases) → run `ZClass-ControlSystem-Setup-BASIC-v*.exe` (or `-MAX-`) → see [Installation](Installation).

**The hardware** — mechanics/STLs, PCB fabrication files, BOM, wiring docs — lives in
[Z-ClassDriveSystem](https://github.com/jlvandusen/Z-ClassDriveSystem); this repo and wiki are
primary for everything control and software.

## Start here
| Page | What it's for |
|---|---|
| [Installation](Installation) | Setup.exe walkthrough, first run, verifying the install |
| [First-Time Setup](First-Time-Setup) | new build / fresh boards: flash order, radio-MAC + pad pairing, first calibration, sign checks before first enable |
| [How-To Guide](How-To-Guide) | operate the droid: power-on, controls, sounds, tuning quick path, golden rules |
| [Runbook](Runbook) | the deep operations reference: flashing, console commands for every board, controller mapping, calibration, tuning, audio, safety, troubleshooting, dome lights, wireless bridge |
| [Rig Tuning](Rig-Tuning) | the measured, repeatable tuning procedure (rollers and sealed shell) |
| [Assembly (Drive)](Assembly-Drive) | mechanical build from the Fusion 360 model |
| [Changelog](Changelog) | what changed in each release |
| [RC4 Review and Fixes](RC4-Review-and-Fixes) | why RC4 exists — the 112-finding review of RC3 |
| [v10 Board Design](v10-Board-Design) · [v9 PCB Analysis](v9-PCB-Analysis) | the next-generation mainboard and the analysis of the current one |

## The fleet at a glance
| Target | Board | Sketch |
|---|---|---|
| `drive` | ESP32 HUZZAH32 (Bluepad32 core) | `firmware/ESP32_DRIVE_RC4` |
| `body` | Feather 32u4 | `firmware/32U4_DRIVE_RC4` |
| `imu` | Trinket M0 + MPU6050 | `firmware/TrinketM0_MPU_RC4` |
| `dome` | ESP32 HUZZAH32 (stock esp32 core) | `firmware/ESP32_DOME_RC4` |
| `ball` | *(the dome's USB port)* | drive console over ESP-NOW — `bb8 monitor ball` |

## bb8 in one screen
```
bb8 list                 boards on USB           bb8 update [--flash]     pull from GitHub (+ reflash stale boards)
bb8 upload <board>       compile + flash + verify bb8 monitor <board|ball> console (--log x.csv, --web = live charts)
bb8 upload drive --ota   flash the sealed ball over the dome bridge       bb8 doctor               bench health check
bb8 flash <board>        prebuilt binary, no toolchain (BASIC)            bb8 backup / restore     config snapshot file
bb8 tune s2s|drive|dome  live closed-loop tuner  bb8 analyze x.csv        offline tuning analysis
```
