# Climate and battery

*Board features: [Waveshare PhotoPainter and compatible boards](Board-Waveshare-and-Compatible)*

Two readings a frame can keep an eye on: the **climate of the room** (temperature and humidity) and its own **battery**.

## Climate

> **What you need:** a board with a **temperature and humidity sensor**: the Waveshare PhotoPainter 7.3", the reTerminal E1002 / E1003 / E1004, the XIAO EE03 and the M5Paper. The release firmware contains the `climate` option; the **Climate** tab and the **Climate History** tab only appear on such a board.

### What you see

| Where | What |
|---|---|
| **On photos** - two small badges in the top-right corner | The temperature and the humidity, each coloured by its **category**: **red = Bad**, **yellow = Good**, **green = Super** (a single black badge on a grey-level panel) |
| **In the calendar** - chips at the right of the header bar | The same readout in the Agenda header |
| **In the web page** - the *Climate History* tab | Two charts, temperature and humidity, with a point for every reading, coloured by category |

<table>
<tr>
<td><img src="images/overlay-climate-good.png" width="380"><br><b>On a photo</b></td>
<td><img src="images/agenda-grid-a-climate.png" width="380"><br><b>In the calendar's header bar</b></td>
</tr>
</table>

<img src="images/web-climate-history.png" width="700" alt="The Climate History tab: three days of temperature and humidity">

*Three days of made-up readings; the colours follow the living-room categories below.*

### The categories

Temperature and humidity are rated **separately** as **Bad** (mould or dryness risk), **Good** or **Super** (the sweet spot), for the **kind of room** you choose:

| Room type | Choose it for |
|---|---|
| Living room / office (default) | Rooms you live in |
| Bedroom | Where you sleep |
| Bathroom | Humid rooms |
| Kitchen | Cooking |
| Basement | Cool, damp rooms |

For the default living room: temperature is *Bad* below 18 °C or above 24 °C and *Super* between 20 and 21 °C; humidity is *Bad* below 35 % or above 65 % and *Super* between 45 and 55 %. Everything else is *Good*. The Climate tab shows the limits for the room type you pick. (The limits are in °C and % whatever unit the frame displays.)

### Settings (*Settings → Climate*)

<img src="images/web-settings-climate.png" width="700" alt="The Climate settings tab">

| Setting | What it does |
|---|---|
| **Room type** and **Unit** | The category limits; Celsius (default) or Fahrenheit for display |
| **Temperature offset / Humidity offset** | Added to every reading - use it if the sensor consistently reads too high or low (default 0) |
| **Log readings for the history chart** | One reading on every wake, and every few minutes while the frame stays awake. On by default; switching it off only stops the history from growing |
| **Show on photos (top-right badge)** | The badges above, on every photo (Storage and Telegram rotation; [Photo overlays](Photo-Overlays)) |
| **Show in Agenda header** | The chips in the calendar's header |

The badges and chips always use a **fresh reading** taken when the picture is drawn, not the history.

<details>
<summary><b>Auto-backup and the history</b></summary>

The *Climate History* tab has a **Reset** button and an *Auto-backup to SD* switch that saves a copy of the discarded readings before the history is trimmed.

</details>

## Battery

> **What you need:** a board that measures its battery (shown in the page's header). The `battery-history` option is in the release firmware.

<img src="images/battery-history.png" width="700" alt="The Battery History chart">

*Made-up data.* The **Battery History** tab draws the battery level over time:

- **One reading** is recorded after each picture change.
- A line **estimates the days left** until the battery reaches **20 %** ("~38 days until 20 %").
- **Blue points** are on battery, **orange points** are charging or USB.
- The history (and the estimate) **resets automatically** once the battery reaches 95 % or after 180 days, whichever comes first. With **Auto-backup to SD** on, the 180-day reset first saves a copy of the discarded readings to the storage; it is off by default because a full-charge reset happens far more often.
- **Reset** clears it by hand.

### Warnings that go with it

| Warning | What it is |
|---|---|
| **Low-battery badge** on the picture | A small red `BATT 18%` badge in the top-left corner, below a threshold you set (default 16 %) - [Photo overlays](Photo-Overlays) |
| **Low-battery chime** | A beep on boards with a speaker - [Chimes](Chimes) |
| **Telegram** | The bot can tell you about a low battery, and `/status` shows the level |

<details>
<summary><b>What drains a battery frame?</b></summary>

The deep-sleep frame uses about 10 µA; the cost is in the **wakes**: each one is a WiFi connection and a full panel refresh, and a page with online data costs more than a photo from the card. Fewer, calmer wakes mean a longer life: [Power and sleep](Power-and-Sleep).

</details>

---

**Next:** [Photo overlays](Photo-Overlays) · [Chimes](Chimes) · [Power and sleep](Power-and-Sleep)
