# Building from source

You only need this if you want your own build: other options, a change of your own, or a board that has no release yet. **Most people should use the [web flasher](Step-2-Install-the-Firmware)** and skip this page.

## What you need

- **ESP-IDF** (Espressif's framework) set up and activated in your shell
- **Python 3** and **Node.js** (the build also builds the web page)
- The repository: `https://github.com/t3ste/esp32-photoframe-extras` (the extended edition) - or the base fork `t3stier/esp32-photoframe-rebuild`, branch `main`

## Build

```bash
# the plain upstream firmware (no options)
python build.py --board waveshare_photopainter_73

# chosen options
python build.py --board waveshare_photopainter_73 --with agenda,telegram

# all extras (and what they need)
python build.py --board waveshare_photopainter_73 --with extras

# everything the board supports - what the releases contain
python build.py --board waveshare_photopainter_73 --all-features --ota-repo t3ste/esp32-photoframe-extras

# see the options of a board
python build.py --board seeedstudio_xiao_ee02 --list-features
```

Boards: `waveshare_photopainter_73`, `seeedstudio_xiao_ee02`, `seeedstudio_xiao_ee03`, `seeedstudio_xiao_ee04`, `seeedstudio_reterminal_e1002`, `seeedstudio_reterminal_e1003`, `seeedstudio_reterminal_e1004`, `m5stack_m5paper_v11`.

`build.py` builds the **web page** and the splash images first, then the firmware. Changing the board or the options makes it do a **full clean** automatically.

> ⚠️ **Set `--ota-repo`.** A build asks the *base* project for updates by default, and installing such an update would replace your extended build with the base firmware. Pass `--ota-repo t3ste/esp32-photoframe-extras` or switch the automatic update check off (*Settings → Power*).

## Flash

```bash
idf.py -p <your port> flash monitor
```

Flash **part by part** (bootloader, partition table, OTA data, application) to keep WiFi and settings. Writing one merged image at address 0 erases them. Before flashing a board, check that the build was made for **that** board - a wrong-board image can be flashed without any warning.

If the frame is not detected: hold **BOOT** and press **PWR** (download mode).

## Test before you trust

| Check | How |
|---|---|
| Host tests (about a thousand unit tests that run on a PC) | `make test` |
| The web page's tests | `cd webapp && npm test` |
| Formatting | `make format-check` |
| Equality with upstream (all options off) | `python scripts/migrate/alloff_source.py` and `alloff_web.py` |
| Option combinations compile | the CI builds every board plain and full |

Test a **CI-built image on a real frame** before you release it: the CI uses a newer toolchain than a local build, and the difference has caught a crash that only the CI image had.

<details>
<summary><b>Layout of the repository</b></summary>

| Path | What |
|---|---|
| `main/` | The firmware application, one module per option |
| `components/` | Drivers: e-paper, board support, sensors, clock chips, power chips, SD card |
| `boards/` | Board tables and per-board defaults |
| `webapp/` | The web page (Vue); `webapp/public/profile-editor.html` is the colour profile editor |
| `process-cli/` | The command-line image tool |
| `host_tests/` | Tests that run on a PC |
| `scripts/` | Build, check and generator scripts |
| `docs/` | Documentation |

The handover guide for maintainers (rules, releases, pitfalls) is `docs/MAINTAINING.md`.

</details>

<details>
<summary><b>Developer guide and crash reports</b></summary>

`docs/DEV.md` covers the toolchain, the build, the serial monitor and how to decode a crash report (*Settings → Maintenance → Last Crash* gives a one-line record with addresses that can be turned into source lines).

</details>

---

**Next:** [Contributing and support](Contributing-and-Support) · [Build options and editions](Build-Options-and-Editions)
