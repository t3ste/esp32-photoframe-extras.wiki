# Board features: Waveshare PhotoPainter and compatible boards

Some features need **hardware** that only some boards have: a speaker, a microphone, a temperature and humidity sensor. This section is about those - the **alarm clock** with a spoken stop word, **chimes**, the **climate** readout - and which boards can do what.

> **The short answer:** the **Waveshare PhotoPainter 7.3"** is the one board with *everything*: speaker, microphone and climate sensor. It is also the board the project has been flashed and used on. Other boards get the parts their hardware supports; a feature a board cannot run simply does not appear in the web page.

## What each board can do

| Feature | Waveshare PhotoPainter 7.3" | reTerminal E1002 / E1003 / E1004 | XIAO EE03 | M5Paper | XIAO EE02 / EE04 |
|---|:-:|:-:|:-:|:-:|:-:|
| Photos, calendar, information pages, overlays | ✅ | ✅ (E1003: grey) | ✅ (grey) | ✅ (grey) | ✅ |
| **Alarm clock** ([page](Alarm-Clock)) | ✅ | - | - | - | - |
| **Stop the alarm by voice** | ✅ | - | - | - | - |
| **Chimes** (beeps) ([page](Chimes)) | ✅ | - | - | - | - |
| **Climate** sensor, badges, history ([page](Climate-and-Battery)) | ✅ | ✅ | ✅ | ✅ | - |
| Battery history and the low-battery badge | ✅ | ✅ | ✅ | ✅ | ? |
| USB power detection (stays awake on a charger) | ✅ | ✅ (E1002 V1.2+, E1004) | PC only | - | PC only |
| Memory card | ✅ | ✅ | - (flash) | ✅ | - (flash) |

*Source: `docs/FEATURES.md` (hardware table) and the board list of the README. "Grey" = a 16-grey-level panel: the pages are drawn without colour. `?` = the battery measurement of these boards is not documented here.*

The sensors in detail: the reTerminal boards and the XIAO EE03 have an **SHT40** sensor, the M5Paper an **SHT30**, the Waveshare PhotoPainter an **SHTC3** on the board. The microphone and the speaker exist **only** on the Waveshare PhotoPainter.

## The exclusive features

<table>
<tr>
<td width="50%" valign="top">

### ⏰ [Alarm clock](Alarm-Clock)
A bedside alarm: at the set time the frame wakes from deep sleep - **no WiFi, no picture change, no calendar** - and rings a melody. Stop it with the KEY button, with a **spoken word you taught it** (nothing is recorded), or from the web page. Set it on the frame's buttons without any app.

<img src="images/web-settings-alarm-clock.png" width="360" alt="The Alarm Clock tab">

</td>
<td width="50%" valign="top">

### 🔔 [Chimes](Chimes)
Short beeps for events: a photo was rotated, a Telegram photo arrived, the battery is low, a ToDo is due, an update was installed, the connection is lost. With **quiet hours** and a volume of its own. The alarm is separate - it always rings.

<img src="images/web-settings-chimes.png" width="360" alt="The Chimes tab">

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🌡️ [Climate](Climate-and-Battery)
Temperature and humidity of the room, rated **Bad / Good / Super** for the kind of room: as small coloured badges on photos, as chips in the calendar's header bar, and as a history chart.

<img src="images/overlay-climate-good.png" width="360" alt="Climate badges on a photo">

</td>
<td width="50%" valign="top">

### 🔋 [Battery](Climate-and-Battery#battery)
A chart of the battery level with an estimate of the **days left** until it is low, and an optional low-battery badge on the picture.

<img src="images/battery-history.png" width="360" alt="The battery history chart">

</td>
</tr>
</table>

## Good to know for these boards

- **Deep sleep and the alarm.** The alarm needs the frame's clock to be right (set once through WiFi/NTP) and works from deep sleep. On USB power or with deep sleep off it rings the same way.
- **One power source on the Waveshare PhotoPainter.** USB *and* a battery together can make the board restart (a known issue of its power chip). Chimes can be set to *Mains/USB only* because the amplifier draws noticeable current.
- **A grey-level board** shows the calendar and the climate badges in black and white; colour needs a six-colour panel.
- **Tested on one board:** the extended edition has been flashed and used on the Waveshare board only; the other boards are compiled, not all flashed ([Honest status](Known-Limits-and-Status)).

<details>
<summary><b>Where do these options come from?</b></summary>

`alarmclock`, `voice-stop`, `chimes`, `climate` and `battery-history` are build options of the base firmware. They are compiled in only for boards that have the hardware, so the **release firmware** of the Waveshare PhotoPainter contains all of them, and the release for another board contains those its hardware supports. See [Build options and editions](Build-Options-and-Editions) and the [Feature catalog](Feature-Catalog).

</details>

---

**Next:** [Alarm clock](Alarm-Clock) · [Chimes](Chimes) · [Climate and battery](Climate-and-Battery) · [Feature catalog](Feature-Catalog)
