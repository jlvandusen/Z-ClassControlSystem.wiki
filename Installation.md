# Installation

## Which installer?

| | **Setup-BASIC** | **Setup-MAX** |
|---|---|---|
| For | driving the droid | modifying the firmware source |
| Flashing | prebuilt binaries, flashers bundled — `bb8 flash` / `bb8 upload` | compiles from source — `bb8 upload` |
| Updates | latest GitHub **release** over HTTPS — no git | git fast-forward + everything BASIC does |
| Extra setup | none | toolchain task (~1 GB, one time) + git link |

Not sure? **BASIC.** Installing MAX over it later upgrades in place.

## A. The installer (recommended)
1. Download **`ZClass-ControlSystem-Setup-BASIC-v*.exe`** (or `-MAX-`) from [Releases](https://github.com/jlvandusen/Z-ClassControlSystem/releases).
2. Run it. It's unsigned, so Windows SmartScreen may show *"Windows protected your PC"* → **More info → Run anyway**. No administrator rights are needed.
3. Wizard:
   - **Install folder** — default `%LOCALAPPDATA%\ZClass`. Any user-writable folder works, and the folder is relocatable.
   - **First-run setup** tasks (MAX only):
     - ☑ *Install arduino-cli + board cores + libraries now* — needs internet, ~10 min. Required before you can *compile*. (You can run it later from the Start menu: *Re-run toolchain setup*.)
     - ☑ *Link the install folder to GitHub* — needs `git` on the PC. Enables source-level `bb8 update`.
   - Optional desktop shortcut.
4. MAX: after the files copy, a **PowerShell window** opens and runs the setup you ticked — watch it finish (`=== Ready ===`). It downloads arduino-cli if you don't have it, installs the exact cores (`esp32-bluepad32` 4.1.0, `esp32` 3.3.7, Adafruit AVR 1.4.15 / SAMD 1.7.17) and the sketch libraries into a private config. BASIC: there is nothing to wait for.
5. **Open a new terminal** (PATH changes need one) and verify:
   ```
   bb8 list
   ```
   You should see the five targets and any boards on USB.

### First session
Bringing up a **new droid or fresh board set**? Follow [First-Time Setup](First-Time-Setup) end to end. The short form:
| Step | Command |
|---|---|
| pair your PS3 / Nav pads | `bb8 pair` (guided) |
| flash a board (compiles from source, verifies the banner) | `bb8 upload drive` — then `body`, `imu`, `dome` |
| or flash the bundled prebuilt binaries, no compile | `tools\release\Flash-Prebuilt.ps1 -Target drive -Port COM4` |
| watch a board | `bb8 monitor drive` |
| then read | [How-To Guide](How-To-Guide) |

## B. The zip (no installer)
Download `ZClass-ControlSystem-v*.zip`, extract anywhere, PowerShell in that folder:
`.\Install-ZClass.ps1` — same setup engine (`-SkipToolchain`, `-NoGit` switches available).

## C. From source (developers)
```
git clone https://github.com/jlvandusen/Z-ClassControlSystem
cd Z-ClassControlSystem
.\install.ps1            # builds bb8 (needs .NET SDK 10+)
.\tools\release\Install-ZClass.ps1 -SkipToolchain   # wires targets.json / PATH
```

## Uninstall
Start menu → *Z-Class Control System → Uninstall* (or Settings → Apps). Removes the install, its `build/`, `toolchain/`, `.git`, and the PATH / `BB8_HOME` entries.

## Troubleshooting the install
| Symptom | Fix |
|---|---|
| `bb8` not recognised | open a **new** terminal; or run `bb8.cmd` from the install folder |
| `arduino-cli: command not found` during upload | re-run *Re-run toolchain setup* from the Start menu |
| Core install fails / slow | corporate proxy or offline — retry on a normal connection; cores are ~1 GB |
| `[UPDATE] not a git checkout` | `git` wasn't installed when you ran setup — install git, re-run setup with the GitHub-link task |
| Board plugged in but not in `bb8 list` | driver: CP210x for the ESP32s; Adafruit boards need a data USB cable — see [Runbook](Runbook#3-build--flash--verify) |
