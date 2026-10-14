# Overlays on photos

An **overlay** is a small piece of information the frame draws **on top of a photo** just before it shows it: the weather, a few headlines, a caption, a low-battery warning, the room's temperature and humidity. The photo file itself is never changed - the overlay is drawn onto a temporary copy for that one display.

<img src="images/overlay-overview.png" width="760" alt="No overlay, a weather bar, a headlines bar, both, a caption and an inverted bar on the same photo">

*Drawn by the frame's own overlay code on a PC, with made-up texts. The photo is dithered to the panel's six inks, as the frame does.*

> **Needs:** the `overlays` option (and `climate` for the climate badges), which the releases contain. **Works with:** Auto Rotate in *Storage* and *Telegram* mode. **Does not work with:** *URL* mode - that mode streams the picture straight to the panel and never has a file to draw on.

## The variants

| Variant | What it shows | Where to switch it on |
|---|---|---|
| **Weather bar** | A one-line forecast across the top: `Wed sunny 16/24 \| Thu p.cloudy 17/25` (min/max in °C, up to three days) | *Settings → Overlays → Weather overlay*, with your place; free, no key |
| **Headlines bar** | One to three news headlines from an RSS feed of your choice, one line each | *Settings → Overlays → Headlines overlay* |
| **Both** | Weather line and headlines, stacked in one bar | switch both on |
| **Inverted** | A white bar with black text instead of black with white | *Invert overlay colors* |
| **Caption** | A bar at the bottom with a text, for example the **capture date** of the photo (from its EXIF data) | *Settings → Telegram → capture date as caption* (it also applies to album photos) |
| **Low-battery badge** | A small red `BATT 18%` badge in the top-left corner | *Settings → Overlays → Low battery badge*, with a threshold (default 16 %) |
| **Climate badges** | Two small badges with the room's temperature and humidity, top right | *Settings → Climate → Show on photos* (boards with a sensor) |

<table>
<tr>
<td><img src="images/overlay-weather-headlines.png" width="370"><br><b>Weather + headlines</b></td>
<td><img src="images/overlay-battery-badge.png" width="370"><br><b>Low-battery badge</b> (top left)</td>
</tr>
<tr>
<td><img src="images/overlay-climate-good.png" width="370"><br><b>Climate badges</b> - yellow: good, green: super</td>
<td><img src="images/overlay-climate-bad.png" width="370"><br><b>Climate badges</b> - red: bad (too warm / too humid)</td>
</tr>
<tr>
<td><img src="images/overlay-weather-climate-caption.png" width="370"><br><b>Combined</b>: weather bar, climate badges and a caption</td>
<td><img src="images/overlay-caption.png" width="370"><br><b>Caption</b> at the bottom</td>
</tr>
</table>

## How it works

1. A wake rotates to the next photo (Storage or Telegram mode), or you choose *Display* in the web page.
2. If an overlay is on, the frame **fetches fresh data** (weather, headlines) - a failed fetch only skips that overlay, never the photo.
3. It draws the overlay on a scratch copy and refreshes the panel **once**. The stored photo stays untouched.
4. **The refresh rate is the rotation's rate.** There is no separate timer: waking more often only to refresh a line of text would cost extra full refreshes and battery. A rotation once a day means yesterday's weather.

Overlays that collide are drawn so that nothing is lost: the bar is at the top, the caption at the bottom, the battery badge in front of the bar's left end, the climate badges at the right end (the bar's text keeps clear of them).

<details>
<summary><b>Which files get an overlay?</b></summary>

- **PNG** files processed by the frame: always.
- **EPDGZ** (ready-made files, the default format for Storage albums and Telegram photos): only with **Also overlay pre-rendered EPDGZ images** switched on (Overlays tab). Then each display decodes, draws and re-encodes the file - an extra step, so it is off by default. **If overlays "never appear", look at this switch first.**
- **BMP**: never (the firmware has no BMP decoder).
- The **low-battery badge** is a safety message, not decoration: it is drawn even with the EPDGZ switch off.

</details>

<details>
<summary><b>Weather details</b></summary>

- A three-day forecast (today and the next two days) from **Open-Meteo** (the default), wttr.in or yr.no - all free and keyless. Set a **location name** (looked up once and remembered) or latitude and longitude directly.
- *Overlay language* (*English* or *Deutsch*) chooses the weekday abbreviations and the condition words (`Wed sunny`, `Mi sonnig`).
- The line is cut with `...` when it does not fit the panel's width.

</details>

<details>
<summary><b>Low-battery badge details</b></summary>

The badge appears on every display once the battery is **below your threshold** (default 16 %) and goes away when it has recovered **4 percentage points** above it, so a battery hovering at the edge does not flicker. The state survives deep sleep. The badge is red on colour panels and black on grey-level panels; the text is white. With the `chimes` option on a board with a speaker, a **low-battery chime** can also play ([Chimes](Chimes)).

</details>

<details>
<summary><b>The capture-date caption</b></summary>

For a photo uploaded through Telegram the frame can use the **EXIF capture date** as a caption when the photo has no caption of its own. For album photos the date has to be noted when the photo is processed: the command-line tool `process-cli` writes a small `<name>.capture.json` next to the picture whenever the original carries a capture date. Photos converted in the browser's upload dialog do not carry one.

</details>

<details>
<summary><b>The same data in the calendar</b></summary>

The calendar view can show the **climate chips** and the **weather** too: [The Calendar view in depth](Calendar-and-Agenda-in-Depth), [Climate and battery](Climate-and-Battery).

</details>

<img src="images/web-settings-overlays.png" width="700" alt="The Overlays settings tab">

*The Overlays tab of the web page (made-up place name).*

---

**Next:** [Chimes](Chimes) · [Climate and battery](Climate-and-Battery) · [Showcase](Showcase)
