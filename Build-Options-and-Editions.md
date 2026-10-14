# Build options and editions

The firmware is built from **one code base** with **switchable options**. This page explains what that means for you as a user: which edition to install, and what each option does.

## The principle

- **With no option at all, the build is the upstream firmware** - the same behaviour, the same web page, the same settings. Everything this project adds is switched on one option at a time when the firmware is built.
- The **releases** and the **web flasher** ship the **full build**: every option your board's hardware can run. You do not choose options when you flash a release.
- Options that need hardware (a speaker, a microphone, a sensor) are only built for boards that have it.
- The build **checks combinations** (an option that needs another one pulls it in), so a hand-edited setting cannot produce an invalid mix.

The project keeps this honest with automatic **equality proofs**: with every option off, the sources are compared with the upstream sources and must be identical.

## Which edition?

```mermaid
flowchart TD
  U["aitjcize/esp32-photoframe<br/><b>upstream</b>"] -->|"merged into"| B["t3stier/esp32-photoframe-rebuild, branch main<br/><b>base fork</b>"]
  B -->|"merged into"| X["t3ste/esp32-photoframe-extras<br/><b>extended edition</b><br/>(releases, web flasher, updates)"]
```

| Edition | What it is | Choose it if ... |
|---|---|---|
| **Upstream** | The original firmware | you want exactly the original |
| **Base fork** | Upstream plus switchable options: Telegram, Agenda, overlays, alarm clock, HTTPS, climate, chimes, face-aware crop, fixes ... | you want the Calendar, overlays or Telegram without the newest extras |
| **Extended edition** (this wiki) | The base fork plus the **extras**: webcal, CalDAV, logins, monthly/yearly repeats, many-photo upload, duplicate detection, umlauts, **information pages**, **artworks**, **pages per schedule**, recipes | you want everything |

A frame **updates itself from the repository its firmware was built for**: an extended-edition frame keeps asking the extended edition. To switch, flash the other edition's release with the web flasher (it keeps your settings).

## The options, in plain words

### Photos

| Option | What it does |
|---|---|
| `fixes` | General bug fixes and robustness over upstream |
| `multi-upload` | Upload a whole selection of photos (or ready-made files) at once |
| `upload-dedup` | The same image uploaded twice is refused or flagged (by file or by pixels), with a duplicate report |
| `display-history` | No-repeat random rotation: every image shows once before any repeat |
| `facecrop` | Face-aware crops and ready-made Cover/Fit variants |
| `artworks` | A painting, drawing or print from a museum at each rotation, kept in an album, with a caption |
| `overlays` | A weather and headline bar on photos, a low-battery badge, capture-date captions |
| `telegram` | Send photos to the frame from a Telegram chat; remote commands |

### The Calendar

| Option | What it does |
|---|---|
| `agenda` | ToDo and calendars A-E, the 7-day grid, colour profiles (and the [editor](Colour-Profiles-and-Editor)), calendar priority, the week number |
| `webcal` | `webcal://` links |
| `source-auth` | A login in calendar and ToDo addresses |
| `caldav` | CalDAV calendars: only the coming days, repeats expanded by the server |
| `caldav-todo` | A CalDAV task list as the ToDo column |
| `agenda-rrule` | Monthly and yearly repeats, "the second Monday", weekday lists ([details](Calendar-and-Agenda-in-Depth)) |
| `glyphs` | Real ä ö ü ß ° € on the display instead of ae/oe/ue/ss |

### Information pages

| Option | What it does |
|---|---|
| `info-screens` | The base: full-screen pages that take turns with the Agenda |
| `weather-screen`, `chore-wheel`, `fact-of-the-day`, `finance-snapshot`, `market-quotes`, `fuel-prices`, `route-time`, `recipes` | The pages themselves |
| `schedule-pages` | Pages per schedule, priorities, hold times, the live timeline ([details](Schedules-in-Depth)) |

### The frame itself

| Option | What it does |
|---|---|
| `alarmclock`, `voice-stop` | A bedside alarm with a musical ring; stop it by a spoken word (nothing is recorded) - boards with speaker (and microphone) |
| `chimes` | Short beeps for events, with quiet hours - boards with a speaker |
| `climate` | Temperature and humidity readout, badges and history - boards with a sensor |
| `battery-history` | A chart and a days-remaining estimate |
| `https` | The web page also over HTTPS on port 443 |
| `offline-hotspot` | An on-demand WiFi hotspot (hold BOOT for 3 s) |
| `error-banner` | An on-display banner after repeated WiFi/internet failures |
| `ota-channel` | Stable or pre-release update channel |
| `wifi-resilience` | WiFi options: a TX power cap for the battery, a performance mode ... |

Every option on one page, with pictures, what it needs and where to read more: the **[Feature catalog](Feature-Catalog)**. Which board has the hardware for which option: [Board features](Board-Waveshare-and-Compatible). The repository's own list: `docs/FEATURES.md`.

## Hardware that decides what you get

| Hardware | Boards |
|---|---|
| Speaker and microphone | Waveshare PhotoPainter |
| Temperature/humidity sensor | Waveshare PhotoPainter, XIAO EE03, reTerminal E1002 / E1003 / E1004, M5Paper |

<details>
<summary><b>Size: does everything fit?</b></summary>

Every option is compiled into one image per board. The boards with only internal flash have a smaller update slot (3.5 MiB); the project measures the headroom for each release and the build fails if an image does not fit. The full extended build uses about 2.75 MiB on the reTerminal E1004 (769 KiB free of the 3.5 MiB slot, measured on the CI images before the latest additions); the Waveshare and M5Paper boards have 7.5 MiB slots.

</details>

<details>
<summary><b>Building it yourself with chosen options</b></summary>

```bash
python build.py --board waveshare_photopainter_73 --with agenda,telegram   # chosen options
python build.py --board waveshare_photopainter_73 --with extras            # all extras (and what they need)
python build.py --board waveshare_photopainter_73 --all-features           # everything the board supports
python build.py --board seeedstudio_xiao_ee02 --all-features --without https
python build.py --board seeedstudio_xiao_ee02 --list-features
```

See [Building from source](Building-from-Source). **Important:** a frame you build yourself asks the *base* project for updates unless you pass `--ota-repo t3ste/esp32-photoframe-extras`.

</details>

---

**Next:** [The HTTP API at a glance](The-HTTP-API-at-a-Glance) · [How it works](How-It-Works)
