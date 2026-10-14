# Power and sleep

An e-paper panel needs power only **while the picture changes**. The firmware makes use of that: the frame sleeps almost all of the time.

## Two modes

| | **Deep sleep (default)** | **Always on** |
|---|---|---|
| Power when idle | about **10 µA** | about **40-80 mA** (with automatic light sleep) |
| Battery life | **weeks to months** | days to weeks, depending on use |
| Web page and API | only while the frame is **awake** | always reachable |
| Best for | A frame on a wall or a shelf | Home Assistant, a frame on a charger, a frame you often change |
| Setting | *Settings → General* (deep sleep on/off) | |

## Waking up

| Wake source | What happens |
|---|---|
| **A timer** | The frame sets it to the next thing that is due (a rotation, an Agenda schedule, the alarm) and wakes exactly then |
| **The wake button** | The frame wakes and **stays awake** with the web page on |
| **The rotate button** | Wakes, shows the next picture, sleeps again |
| **The clear button** | Wakes, clears the screen to white, sleeps again |

The buttons are listed per board in [Everyday use](Everyday-Use#the-buttons).

> A timer wake lands a few seconds off its minute. The firmware accepts a wake up to **5 seconds early** as that minute (and goes back to sleep for a wake earlier than that), so a scheduled page is not missed.

## USB power: does the frame stay awake?

Whether a frame can tell that it is on USB power depends on its hardware:

| Board | Detects ... |
|---|---|
| Waveshare PhotoPainter | any USB power (through its power chip) |
| reTerminal E1002 **V1.2 and later**, E1004 | any USB, charger or power bank (through the charger chip) |
| reTerminal E1002 **before V1.2**, XIAO EE02 / EE03 / EE04 | only a **PC** (USB data); a charger or power bank does **not** keep it awake |
| M5Paper | nothing - it keeps going to sleep on its timer even when plugged in |

**Workaround** where the frame cannot tell: switch deep sleep off in *Settings → General* if you want it always reachable on a charger.

## Good habits

- **One power source on the Waveshare PhotoPainter:** all boards on the market use a power chip that can cause unexplained restarts when USB *and* a battery are connected together. Use one or the other.
- **Do not schedule more often than every 3 minutes** on a colour panel.
- **Fewer, calmer wakes mean longer life.** Each wake costs a WiFi connection and a full refresh; a page with online data costs more than a photo from the card.
- A frame that keeps failing its fetches **backs off** (5 minutes, doubling up to 6 hours) so that a missing network does not drain it.

<details>
<summary><b>What a sleeping frame can and cannot do</b></summary>

While asleep it does nothing: no WiFi, no web page, no API. That is why Home Assistant needs an always-on frame (or *keep alive*: `POST /api/keep_alive` keeps a frame awake for a while - see [The HTTP API at a glance](The-HTTP-API-at-a-Glance)). The time is kept by an on-board clock chip on some boards (reTerminal, M5Paper) and by the processor's timer otherwise.

</details>

<details>
<summary><b>The battery history and the days-remaining estimate</b> - see also <a href="Climate-and-Battery#battery">Climate and battery</a></summary>

With the `battery-history` option the web page draws a chart of the battery level and estimates the days left until it is low. One reading is recorded after each picture change; the history (and the estimate) restarts once the battery reaches 95 % - a full charge - or after 180 days, so a frame that is often charged has a short history.

</details>

---

**Next:** [Image quality and colours](Image-Quality-and-Colours) · [How it works](How-It-Works)
