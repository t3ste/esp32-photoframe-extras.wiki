# Why this frame?

An e-paper frame is quiet. It does not glow, it does not beep, it does not ask for attention - and it uses power only when the picture *changes*. This firmware turns that calm screen into something that is useful every day, without giving up a single photo.

> **One sentence:** a battery-friendly wall display for your photos, your calendar and the few facts you actually check - set up in an afternoon, running for months.

---

## Pick the picture that sounds like you

<table>
<tr>
<td width="50%" valign="top">

### 👨‍👩‍👧 The family hub
*"Who is picking up whom? Whose turn is it to take out the bins?"*

- A **7-day calendar** with up to **five calendars** (everyone's own colour), the weather on every day, and the week number
- A **chore wheel** that moves on by itself every week - nobody has to remember whose turn it is
- A **fact of the day** or a **recipe** for the kitchen wall
- **Shift patterns** (2-2-3, week/week, 3-4) highlight the days a parent works

<img src="images/agenda-grid-a.png" width="320" alt="Family calendar"> <img src="images/info-chore-wheel.png" width="320" alt="Chore wheel">

[Show your calendar →](Step-5-Show-Your-Calendar)

</td>
<td width="50%" valign="top">

### 🚗 The commuter and home office
*"Do I need an umbrella? Is it cheaper to fill up today? Will I be late?"*

- **Weather** big and clear, four days ahead
- The **cheapest petrol stations** around you (Germany) and the **travel time there and back** - red when a jam makes it longer
- **Exchange rates** and a **markets** page (stocks, ETFs, crypto) for a glance, not for trading
- **Schedules** decide what shows when: the fuel prices at 06:30, the Agenda every hour

<img src="images/info-fuel-route.png" width="320" alt="Fuel prices and travel time"> <img src="images/info-weather.png" width="320" alt="Weather">

[Information pages →](Step-6-Information-Pages) · [Schedules →](Schedules-in-Depth)

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🎨 The art and photo lover
*"I want it to look like a print, not like a screen."*

- The frame uses the **measured colours of the real panel** and a careful dithering - photos keep their depth
- **Cover / Fit / Custom** crops, tone curve and presets in a preview that matches the panel
- **Artworks mode:** a painting, drawing or print from the Rijksmuseum, SMK or the Smithsonian (public domain) at each rotation, with a small caption
- Upload **many photos at once**; the frame **refuses duplicates**

<img src="images/palette-3-measured-device.png" width="240" alt="A photo on the panel"> <img src="images/artworks-caption.png" width="320" alt="An artwork with caption">

[Image quality →](Image-Quality-and-Colours)

</td>
<td width="50%" valign="top">

### 🛠️ The tinkerer and smart-home fan
*"If it has no API, it is not finished."*

- A complete **REST API** - rotate, display, upload, read the battery, change any setting
- **Home Assistant** integration, an **image server** and a **mobile app** exist
- A **web page on the frame itself** - no cloud portal
- **Telegram bot:** send a photo to the frame from your phone
- **Open source**, tested on a PC with over a thousand unit tests, built with one command

<img src="images/web-ui-upload.png" width="360" alt="The web page on the frame">

[The API →](The-HTTP-API-at-a-Glance) · [Build it →](Building-from-Source)

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🔒 The privacy-minded
*"I do not want my calendar in somebody's cloud."*

- No account with anyone and no cloud service of ours: the frame fetches your calendar **directly** from where it lives
- Keys and logins are **write-only**: the web page never shows them again and a normal settings export leaves them out
- An optional **device password** closes the web page and the whole API
- The frame **never writes keys or logins to its log**

[Security and privacy →](Security-and-Privacy)

</td>
<td width="50%" valign="top">

### 🔋 The "set it and forget it" person
*"I do not want to charge another device every week."*

- **Deep sleep** uses about 10 µA - weeks to months on one charge
- The screen costs nothing between two pictures; the content stays on the panel without power
- Updates arrive **over the air**, from the web page, in one click
- If its fetches keep failing (weak WiFi, a server that is down), the frame backs off by itself - 5 minutes, doubling up to 6 hours - instead of spending battery on every try

[Power and sleep →](Power-and-Sleep)

</td>
</tr>
</table>

### 🛏️ On the Waveshare PhotoPainter: more for the room

The Waveshare PhotoPainter 7.3" has a **speaker, a microphone and a climate sensor**, and the firmware uses them:

- an **[alarm clock](Alarm-Clock)** that wakes from deep sleep, rings a melody and stops with a key or **a word you taught it** (nothing is recorded),
- **[chimes](Chimes)** for events, with quiet hours,
- the **[room climate](Climate-and-Battery)** - temperature and humidity rated for the kind of room - as badges on photos, chips in the calendar and a history chart.

[All board features →](Board-Waveshare-and-Compatible) · [Every option on one page →](Feature-Catalog)

---

## What the firmware adds to the frame

| You get | What it means |
|---|---|
| **Better photo colours** | A *measured* palette with automatic calibration, instead of the theoretical colours of the stock algorithm, which look washed out on the real panel ([compare](Image-Quality-and-Colours)) |
| **A web page and an API** | Control the frame from any browser, script, Home Assistant or Telegram - no vendor cloud |
| **A calendar view** | 7-day grid or list, five calendars, weather, shift patterns, colour profiles |
| **Information pages** | Weather, chores, facts, rates, markets, petrol, recipes, art |
| **Schedules with priorities** | Cron-style times, a priority per schedule, a hold time and a live timeline |
| **Over-the-air updates** | Stable or pre-release channel, from the web page |
| **Eight boards** | From 4.7" grayscale to 13.3" six-colour |

<details>
<summary><b>The honest print</b></summary>

- Many pages need the internet at the moment they are drawn (weather, rates, petrol). When the network is away, the page says so and the next turn tries again.
- The calendar view is a **glance**, not a live clock: it redraws when its schedule fires.
- Petrol prices are **Germany only**; the markets page is for a glance at the wall, **not for trading**.
- E-paper is slow and does not do video. A full refresh takes seconds, and a colour panel should not refresh more often than every 3 minutes.
- Tested on **one board**; see [Honest status and limits](Known-Limits-and-Status).

</details>

---

## Ready?

1. **[What you need](Step-1-What-You-Need)** - a supported frame and a USB cable
2. **[Flash from your browser](Step-2-Install-the-Firmware)** - no tools to install
3. **[Show your first picture](Step-4-Your-First-Photo)** - five minutes after the flash

Or look around first: **[Showcase](Showcase)** · **[Home](Home)**
