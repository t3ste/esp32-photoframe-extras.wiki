# Step 5 - Show your calendar

*[4 First photo](Step-4-Your-First-Photo) → **5 Calendar** → [6 Information pages](Step-6-Information-Pages)*

The **Agenda** turns the frame into a wall calendar: the next days of up to **five calendars** on one screen, with the weather on every day.

<img src="images/agenda-grid-a-weather-right.png" width="560" alt="The Agenda as a 7-day grid: today across the top, the forecast on the right of each day">

*(Sample data. Your own events appear in the same way.)*

## Try the demo package first

Not ready to enter your own calendar? The project ships a **demo package** with invented calendars, a to-do list and sample photos - import it and the frame shows a full week at once.

1. **Settings → Maintenance → Config Backup → Export Config** - to keep your own settings (tick *Include credentials and URLs* for a backup you can fully restore from).
2. **Import Config** and choose one of the two demo files (`demo-config-url.json` or `demo-config-storage.json`) from the project's [demo package](https://github.com/t3ste/esp32-photoframe-extras/blob/main/docs/DEMO_PACKAGE.md). Importing never touches your WiFi or the frame's name.
3. The Agenda draws every 15 minutes. If the extra calendars C-E stay empty, press **Refresh now** next to each in *Settings → Agenda*.

## With your own calendar

### 1. Get the calendar's address

Your calendar app can give you a **link to the calendar** (often called *secret address in iCal format*, *subscribe*, or an `.ics` link). It looks like:

```
https://calendar.example.org/private/abc123/basic.ics
```

or `webcal://...` (paste it as it is; the frame fetches it over `https://`). A calendar on your **own server** (Nextcloud, Baikal, Radicale) can also be used with a **login** or through **CalDAV** - see the boxes below.

> 🔐 Treat the address like a password: whoever knows it can read your calendar. The frame stores it **write-only** (the web page never shows it again).

### 2. Enter it

1. **Settings → Agenda**. The tab is a list of sections that start closed - open **Calendar**.
2. Switch the **Calendar** on and paste the address into **Calendar A** (a second one into **Calendar B**; **Extra ICS Calendars** has C, D and E).
3. Give A and B a short name (shown in the top bar); C, D and E are shown as letters.

### 3. Choose how it looks

- **Layout:** *List* (one to three days) or one of the two **7-day grids** (template A or B).
- **Show forecast on day dividers:** the weather for each day (needs a place under *Settings → Overlays → Weather location*). With **Right-align forecast** it sits against the right edge of each day's header, as in the picture above; off (the default) it is centred.
- **Calendar priority:** which calendar matters most - what does not fit is shown as `+3 more`, and the *least* important entries drop out first.
- **Colours:** *Appearance and colors*, or the [colour profile editor](Colour-Profiles-and-Editor) for full control.

### 4. Tell it when to draw

Under **Schedule**, enter *when* the frame should redraw the calendar. A schedule is three fields - **minute, hour, weekday**:

| You write | The frame draws ... |
|---|---|
| `0 6 *` | at 06:00 every day |
| `0 6-22 *` | every hour from 06:00 to 22:00 |
| `30 7 1-5` | at 07:30 on weekdays (Monday to Friday) |
| `*/5 * *` | every 5 minutes (good for a first test) |

> ⚠️ **Keep the interval at 3 minutes or more** - a colour panel should not be refreshed more often than its maker allows.

### 5. Save

Press **Save Settings**. The next time in the schedule the frame wakes, fetches the calendars, draws the page and goes back to sleep.

<details>
<summary><b>Google Calendar and other big services</b></summary>

The frame reads **ICS links** (and CalDAV). It does **not** support the sign-in flows (OAuth) of Google or Microsoft 365 - use the calendar's **secret ICS address** instead.

</details>

<details>
<summary><b>A calendar on my own server with a password</b></summary>

Put the login in front of the host name, with the special characters written as codes (`@` → `%40`, `:` → `%3A`, `/` → `%2F`):

```
https://user:password@calendar.example.org/path/to/calendar.ics
```

The frame sends the login only over `https://`. For a server in your own network without a certificate, tick *Allow a login over plain http://* - the login then travels unencrypted, so do it only in a network you trust. For CalDAV, write `caldavs://user:password@host/path/to/calendar/` - the **calendar's own address**, not the server's start page. Benefit: the server sends only the coming days, and repeats are right. *Details: [Calendar in depth](Calendar-and-Agenda-in-Depth).*

</details>

<details>
<summary><b>"My event does not show" - the usual causes</b></summary>

- It is further ahead than the layout shows (a list shows 1-3 days, the grid 7).
- It repeats in a way the frame cannot judge safely (for example every hour): it is left out rather than shown on a wrong day. The extended edition handles monthly and yearly repeats ("every second Monday", a birthday).
- The calendar was entered but the **schedule** has not fired yet. Use `*/5 * *` for a test.
- The frame had no network at that wake: the next turn tries again.
- More: [Troubleshooting and FAQ](Troubleshooting-and-FAQ).

</details>

<details>
<summary><b>Rotation pattern (shift work)</b></summary>

*Settings → Agenda → Calendar* can mark the days of a **shift pattern** ("2-2-3", "week / week", "3-4", with a start date) - useful for families with shift work. The marked days get the highlight colour of the colour profile ([Colour profiles and the editor](Colour-Profiles-and-Editor)). See [Showcase](Showcase) for a picture.

</details>

---

**Next → [Step 6: Add information pages](Step-6-Information-Pages)** · [Back: First photo](Step-4-Your-First-Photo) · [Problems?](Troubleshooting-and-FAQ)
