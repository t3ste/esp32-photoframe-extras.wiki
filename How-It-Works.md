# How it works

This section is for people who **use** the frame and want to understand what it does and why - without reading source code. Each page goes one level deeper; the boxes that say *More* point to the project's own documents when you want every detail.

| If you want to know ... | Read |
|---|---|
| when the frame sleeps and why a battery lasts months | [Power and sleep](Power-and-Sleep) |
| why photos look better than with the stock software | [Image quality and colours](Image-Quality-and-Colours) |
| how the calendar view is built and what it can read | [The Calendar view in depth](Calendar-and-Agenda-in-Depth) |
| how times, priorities and pages decide what is drawn | [Schedules in depth](Schedules-in-Depth) |
| how to design the colours of the calendar | [Colour profiles and the editor](Colour-Profiles-and-Editor) |
| what the build options and the two editions are | [Build options and editions](Build-Options-and-Editions) |
| how to control the frame from scripts and Home Assistant | [The HTTP API at a glance](The-HTTP-API-at-a-Glance) |
| what is stored where, and who can see what | [Security and privacy](Security-and-Privacy) |

## The parts

```mermaid
flowchart LR
  subgraph home["Your home network"]
    B["Browser or phone"]
    HA["Home Assistant<br/>or your scripts"]
    TG["Telegram bot<br/>(optional)"]
  end
  subgraph F["The frame"]
    W["Web server<br/>web page + REST API"]
    S[("Settings<br/>in flash")]
    P[("Photos<br/>card or flash")]
    R["Renderer<br/>photos and pages"]
    D["E-paper panel"]
    W --> S
    W --> P
    P --> R
    S --> R
    R --> D
  end
  B -->|"web page"| W
  HA -->|"API"| W
  TG -.->|"photos"| W
  F -->|"fetch when a page is due"| C["Your calendars<br/>ICS / webcal / CalDAV"]
  F -->|"fetch when a page is due"| O["Public sources<br/>weather, rates, fuel, art"]
```

| Part | What it is |
|---|---|
| **The firmware** | The software inside the frame, built on Espressif's ESP-IDF for the ESP32-S3 chip (the original ESP32 for the M5Paper) |
| **The web page** | A modern web app that the frame **serves itself**, in your home network. No cloud portal |
| **The REST API** | The same operations as the web page, for scripts, Home Assistant and apps |
| **Settings** | Kept in the frame's flash memory. A normal export leaves keys and logins out |
| **Photos** | In albums on the memory card or in the frame's flash (depending on the board) |
| **The renderer** | Draws a photo or a page into a picture made for the panel's six inks |
| **The panel** | The e-paper screen. It keeps a picture with no power and takes seconds to change it |

## A day in the life of the frame

```mermaid
flowchart TD
  A["Deep sleep<br/>(about 10 µA)"] -->|"timer or button"| B["Wake up"]
  B --> C{"What is due?"}
  C -->|"alarm minute"| D["Ring the alarm"]
  C -->|"an Agenda schedule"| E["Fetch the data,<br/>draw the page"]
  C -->|"photo rotation"| F["Choose the next photo,<br/>draw it"]
  C -->|"wake button"| G["Stay awake:<br/>web page is on"]
  D --> H["Back to sleep"]
  E --> H
  F --> H
  H --> A
```

1. The frame sleeps. A **timer** (set to the next thing that is due) or a **button** wakes it.
2. It decides **why** it woke. If several things are due in the same minute the order is: **alarm**, then **Agenda schedules**, then **photo rotation** ([Schedules in depth](Schedules-in-Depth)).
3. For a page it needs data from the internet, it connects to WiFi, **fetches**, draws, refreshes the panel once and goes back to sleep. If the network is away, the page says so, and the next turn tries again.
4. A *wake button* keeps the frame awake so you can use the web page. A frame on a PC's USB stays awake by itself on most boards.

<details>
<summary><b>What "draws a page" means</b></summary>

Pages (the calendar, weather, markets ...) are not pictures downloaded from somewhere: the **frame draws them itself**, pixel by pixel, into a buffer made for the panel. Text uses a built-in **bitmap font** (letters 17 pixels wide and 24 high) and the weather icons are built-in 24 × 24 pixel bitmaps - that is why the text looks a bit like a typewriter, and why the same drawing can be reproduced exactly on a computer (the [colour profile editor](Colour-Profiles-and-Editor) does it and is tested against the frame's own drawing code).

Each page is laid out again for every panel size (800 × 480, 480 × 800, 960 × 540, 1200 × 1600, 1872 × 1404 ...), and the layout code is tested on a PC for all of them.

</details>

<details>
<summary><b>What "draws a photo" means</b></summary>

A photo goes through: **crop** (Cover / Fit / Custom) → **tone mapping** (S-curve to fit the panel's real brightness range) → **dithering** with the panel's *measured* colours → a picture made only of the six inks. This conversion normally happens **in your browser** when you upload, so the frame only stores a ready file; for photos that arrive otherwise (Telegram, a URL) the frame does it itself. See [Image quality and colours](Image-Quality-and-Colours).

</details>

<details>
<summary><b>Why not just update the clock every minute, or change only the part that changed?</b></summary>

A six-colour e-paper panel redraws the **whole screen** in one go (several seconds), and a colour panel should not be refreshed more often than every 3 minutes. There is no partial refresh on the colour panels of the supported boards: each ink needs several driven passes over the entire panel. So pages show a *snapshot* when their time comes - and that is also why a frame can last months on a battery.

</details>

<details>
<summary><b>How is it kept working when something fails?</b></summary>

- **Network fails:** a page says so instead of drawing nothing; the next turn tries again. Data pages keep the **last good answer** (shown in blue on the markets page).
- **Repeated failures on a sleeping frame:** it skips scheduled wakes - 5 minutes, doubling up to 6 hours - instead of spending battery on every try; any success or button wake clears this.
- **A calendar rule it cannot judge safely:** that event is left out rather than shown on a wrong day (*fail-closed*).
- **A crash:** the next boot keeps a one-line record (*Settings → Maintenance → Last Crash*).
- **A bad update:** the frame has two firmware slots, so an update does not overwrite the running firmware.

</details>

---

**Next:** [Power and sleep](Power-and-Sleep) · [Home](Home)
