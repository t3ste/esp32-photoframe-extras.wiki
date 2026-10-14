# Chimes

*Board feature: [Waveshare PhotoPainter and compatible boards](Board-Waveshare-and-Compatible)*

**Chimes** are short beeps on the frame's speaker for things that happen: a photo was shown, a Telegram photo arrived, the battery is low, a ToDo is due, an update was installed, the connection is lost. They are meant as quiet feedback - and they are **off by default**.

<img src="images/web-settings-chimes.png" width="700" alt="The Chimes tab of the web page">

> **What you need:** a board with a **speaker** (today the Waveshare PhotoPainter 7.3"); the release firmware contains the `chimes` option. The **Chimes** tab only appears when the board has a speaker.

## Settings

*Settings → Chimes*:

| Setting | What it does |
|---|---|
| **Chimes** (speaker mode) | **Off** (default): the speaker stays silent. **Battery + mains**: chimes play on any power. **Mains/USB only** (recommended for battery frames): the amplifier draws noticeable current, so chimes only play while plugged in |
| **Volume** | The loudness of every chime. Warning and error events are not louder; they **repeat** a few times while the problem lasts |
| **Quiet hours** | A daily window with no chimes, whatever the mode or the events. It wraps past midnight (22:00 to 07:00). The **alarm clock is not affected** - it always rings |
| **Play test tone** | Plays at once, ignoring quiet hours and the mode - use it to check that the speaker works |

## Events

| Event | When it chimes |
|---|---|
| **Photo rotated / display refreshed** | On every successful display update - the most frequent one, so it is off by default |
| **New photo received via Telegram** | Confirms that a photo arrived, even if you are not standing in front of the frame |
| **Low battery warning** | When the battery is below the low-battery threshold of the Overlays tab: once per wake while it is low, up to five times, then it resets when the level recovers |
| **WiFi reprovisioning needed** | Right before the frame clears its saved WiFi credentials and reboots into setup mode |
| **Agenda: due/overdue reminder** | While the Agenda's ToDo list has an overdue or due-today item: once per render, up to five times, then it resets when nothing is due |
| **Firmware update installed** | Once, on the first boot after a successful over-the-air update |
| **Critical error (WiFi/internet lost)** | Once WiFi or the internet has failed several wakes in a row (the same threshold as the error banner); it repeats with each further failed wake, up to five times, then resets when the connection is back |

<details>
<summary><b>Chimes and the alarm clock</b></summary>

They share the speaker but are separate: the alarm has its own volume, its own melodies and ignores quiet hours ([Alarm clock](Alarm-Clock)).

</details>

<details>
<summary><b>Battery and noise</b></summary>

Each chime wakes the amplifier. On a battery frame keep the mode on **Mains/USB only**, or enable only the events you want. The cost of the code itself is small (about 6 KB of flash for chimes and climate together).

</details>

---

**Next:** [Alarm clock](Alarm-Clock) · [Climate and battery](Climate-and-Battery) · [Board features](Board-Waveshare-and-Compatible)
