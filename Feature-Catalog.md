# Feature catalog

Every option of the firmware, what it adds, what it needs and where to read more. The **releases** contain all options your board's hardware can run, so this page is a map of what exists - not a list of things to install. An option the board cannot run does not appear in the web page.

Pictures are drawn by the firmware's own code on a PC at 800 × 480 pixels (the Waveshare PhotoPainter 7.3") with made-up data, or are screenshots of the web page with made-up data; they are not photos of a panel.

**Jump to:** [Photos and rotation](#photos-and-rotation) · [Agenda and calendars](#agenda-and-calendars) · [Information pages](#information-pages) · [Clock and sensors](#clock-and-sensors) · [Network and system](#network-and-system) · [All options at a glance](#all-options-at-a-glance)

## All options at a glance

| Option | What it adds | Needs | Requires | In this wiki | Documents |
| --- | --- | --- | --- | --- | --- |
| `telegram` | Telegram photos, commands, portrait pairing | None | — | - | [TELEGRAM.md](https://github.com/t3ste/esp32-photoframe-extras/blob/main/docs/TELEGRAM.md) |
| `overlays` | Weather, headlines, captions, low-battery badge | None | — | [Overlays on photos](Photo-Overlays) | [OVERLAYS.md](https://github.com/t3ste/esp32-photoframe-extras/blob/main/docs/OVERLAYS.md) |
| `facecrop` | Face-aware Cover/Fit variants | None | — | - | [FACE_CROP.md](https://github.com/t3ste/esp32-photoframe-extras/blob/main/docs/FACE_CROP.md), [SCALE_MODE.md](https://github.com/t3ste/esp32-photoframe-extras/blob/main/docs/SCALE_MODE.md) |
| `display-history` | No-repeat random rotation | None | — | - | [FEATURES.md](https://github.com/t3ste/esp32-photoframe-extras/blob/main/docs/FEATURES.md), [README](https://github.com/t3ste/esp32-photoframe-extras/blob/main/README.md#optional-features) |
| `upload-dedup` | Refuse or warn on duplicate uploads | Storage (SD card or internal flash) | — | [Step 4: duplicates](Step-4-Your-First-Photo) | [UPLOAD_DEDUP.md](https://github.com/t3ste/esp32-photoframe-extras/blob/main/docs/UPLOAD_DEDUP.md) |
| `multi-upload` | Upload several images at once | None | — | [Step 4: upload many photos at once](Step-4-Your-First-Photo) | [MULTI_UPLOAD.md](https://github.com/t3ste/esp32-photoframe-extras/blob/main/docs/MULTI_UPLOAD.md) |
| `artworks` | Museum artwork rotation with caption | None | overlays | [Step 6](Step-6-Information-Pages) | [ARTWORKS.md](https://github.com/t3ste/esp32-photoframe-extras/blob/main/docs/ARTWORKS.md), [ART_FETCH.md](https://github.com/t3ste/esp32-photoframe-extras/blob/main/docs/ART_FETCH.md) |
| `glyphs` | Real ä ö ü ß ° € glyphs | None | — | - | [GLYPHS.md](https://github.com/t3ste/esp32-photoframe-extras/blob/main/docs/GLYPHS.md) |
| `agenda` | ToDo and calendars A–E, grids, colour profiles | None | — | [The Calendar view](Calendar-and-Agenda-in-Depth), [Colour profiles and the editor](Colour-Profiles-and-Editor), [Step 5: show your calendar](Step-5-Show-Your-Calendar) | [CALENDAR_RRULE_SUPPORT.md](https://github.com/t3ste/esp32-photoframe-extras/blob/main/docs/CALENDAR_RRULE_SUPPORT.md), [SCREENSHOTS.md](https://github.com/t3ste/esp32-photoframe-extras/blob/main/docs/SCREENSHOTS.md), [AGENDA_COLORS.html](https://github.com/t3ste/esp32-photoframe-extras/blob/main/docs/AGENDA_COLORS.html) |
| `webcal` | `webcal://` calendar subscriptions | None | agenda | [Step 5](Step-5-Show-Your-Calendar) | [FEATURES.md](https://github.com/t3ste/esp32-photoframe-extras/blob/main/docs/FEATURES.md) |
| `source-auth` | Basic/Digest login in calendar and ToDo URLs | None | agenda | [Step 5](Step-5-Show-Your-Calendar) | [SOURCE_AUTH.md](https://github.com/t3ste/esp32-photoframe-extras/blob/main/docs/SOURCE_AUTH.md) |
| `caldav` | CalDAV calendars, server-side expansion | None | source-auth | [The Calendar view](Calendar-and-Agenda-in-Depth) | [CALDAV.md](https://github.com/t3ste/esp32-photoframe-extras/blob/main/docs/CALDAV.md) |
| `caldav-todo` | CalDAV task lists in the ToDo column | None | caldav | [The Calendar view](Calendar-and-Agenda-in-Depth) | [CALDAV_TODO.md](https://github.com/t3ste/esp32-photoframe-extras/blob/main/docs/CALDAV_TODO.md) |
| `agenda-rrule` | Full RFC 5545 recurrence via libical | None | agenda | [Which repeating events it understands](Calendar-and-Agenda-in-Depth) | [CALENDAR_RRULE_ENGINE.md](https://github.com/t3ste/esp32-photoframe-extras/blob/main/docs/CALENDAR_RRULE_ENGINE.md) |
| `info-screens` | Base for full-screen information pages | None | agenda, glyphs | [Step 6: information pages](Step-6-Information-Pages) | [INFO_SCREENS.md](https://github.com/t3ste/esp32-photoframe-extras/blob/main/docs/INFO_SCREENS.md), [SCREENSHOTS.md](https://github.com/t3ste/esp32-photoframe-extras/blob/main/docs/SCREENSHOTS.md) |
| `schedule-pages` | Different pages per Agenda schedule | None | info-screens | [Schedules in depth](Schedules-in-Depth) | [SCHEDULE_PAGES.md](https://github.com/t3ste/esp32-photoframe-extras/blob/main/docs/SCHEDULE_PAGES.md) |
| `chore-wheel` | Who does which chore this week | None | info-screens | [Step 6](Step-6-Information-Pages) | [CHORE_WHEEL.md](https://github.com/t3ste/esp32-photoframe-extras/blob/main/docs/CHORE_WHEEL.md) |
| `weather-screen` | Today plus the next four days | None | info-screens, overlays | [Step 6](Step-6-Information-Pages) | [WEATHER_SCREEN.md](https://github.com/t3ste/esp32-photoframe-extras/blob/main/docs/WEATHER_SCREEN.md), [WEATHER_ICON_COLORS.html](https://github.com/t3ste/esp32-photoframe-extras/blob/main/docs/WEATHER_ICON_COLORS.html) |
| `fact-of-the-day` | One built-in or custom fact per day | None | info-screens | [Step 6](Step-6-Information-Pages) | [FACT_OF_THE_DAY.md](https://github.com/t3ste/esp32-photoframe-extras/blob/main/docs/FACT_OF_THE_DAY.md) |
| `finance-snapshot` | ECB rates, change, 30-day line | None | info-screens | [Step 6](Step-6-Information-Pages) | [FINANCE_SNAPSHOT.md](https://github.com/t3ste/esp32-photoframe-extras/blob/main/docs/FINANCE_SNAPSHOT.md) |
| `fuel-prices` | Cheapest stations in Germany | Tankerkoenig API key | info-screens, overlays | [Step 6](Step-6-Information-Pages) | [FUEL_PRICES.md](https://github.com/t3ste/esp32-photoframe-extras/blob/main/docs/FUEL_PRICES.md) |
| `market-quotes` | Up to four symbols and a 30-day line | None (optional fallback API keys) | info-screens | [Step 6](Step-6-Information-Pages) | [MARKET_QUOTES.md](https://github.com/t3ste/esp32-photoframe-extras/blob/main/docs/MARKET_QUOTES.md) |
| `route-time` | There-and-back time on the fuel page | Free TomTom or HERE key | fuel-prices | [Step 6](Step-6-Information-Pages) | [ROUTE_TIME.md](https://github.com/t3ste/esp32-photoframe-extras/blob/main/docs/ROUTE_TIME.md) |
| `recipes` | One Chefkoch or TheMealDB recipe | None | info-screens | [Step 6](Step-6-Information-Pages) | [RECIPES.md](https://github.com/t3ste/esp32-photoframe-extras/blob/main/docs/RECIPES.md) |
| `chimes` | Beeps for firmware events | Speaker (`waveshare_photopainter_73`) | — | [Chimes](Chimes), [Board features](Board-Waveshare-and-Compatible) | [FEATURES.md](https://github.com/t3ste/esp32-photoframe-extras/blob/main/docs/FEATURES.md) |
| `alarmclock` | Scheduled bedside alarm, button UI | Speaker (`waveshare_photopainter_73`) | — | [Alarm clock](Alarm-Clock), [Board features](Board-Waveshare-and-Compatible) | [ALARMCLOCK_USER_GUIDE.md](https://github.com/t3ste/esp32-photoframe-extras/blob/main/docs/ALARMCLOCK_USER_GUIDE.md) |
| `voice-stop` | Stop a ringing alarm with a spoken word | Speaker and microphone (`waveshare_photopainter_73`) | alarmclock | [Alarm clock: stop by voice](Alarm-Clock), [Board features](Board-Waveshare-and-Compatible) | [ALARMCLOCK_USER_GUIDE.md](https://github.com/t3ste/esp32-photoframe-extras/blob/main/docs/ALARMCLOCK_USER_GUIDE.md) |
| `climate` | Temperature, humidity, history | Temperature/humidity sensor (PhotoPainter 7.3, XIAO EE03, reTerminal E1002/E1003/E1004, M5Paper) | — | [Climate and battery](Climate-and-Battery), [Board features](Board-Waveshare-and-Compatible) | [FEATURES.md](https://github.com/t3ste/esp32-photoframe-extras/blob/main/docs/FEATURES.md) |
| `battery-history` | Voltage chart and days remaining | None | — | [Climate and battery](Climate-and-Battery) | [FEATURES.md](https://github.com/t3ste/esp32-photoframe-extras/blob/main/docs/FEATURES.md) |
| `https` | Web UI on port 443 | None | — | [Security and privacy](Security-and-Privacy) | [FEATURES.md](https://github.com/t3ste/esp32-photoframe-extras/blob/main/docs/FEATURES.md) |
| `offline-hotspot` | Offline setup and BOOT hotspot | None | — | [Everyday use: the buttons](Everyday-Use) | [FEATURES.md](https://github.com/t3ste/esp32-photoframe-extras/blob/main/docs/FEATURES.md) |
| `error-banner` | On-display Wi-Fi and internet errors | None | — | - | [FEATURES.md](https://github.com/t3ste/esp32-photoframe-extras/blob/main/docs/FEATURES.md) |
| `ota-channel` | Stable or pre-release, plus variant | None | — | [Which release: stable or pre-release](Step-2-Install-the-Firmware) | [FEATURES.md](https://github.com/t3ste/esp32-photoframe-extras/blob/main/docs/FEATURES.md) |
| `wifi-resilience` | TX cap, performance mode, rejected-password detection | None | — | - | [FEATURES.md](https://github.com/t3ste/esp32-photoframe-extras/blob/main/docs/FEATURES.md) |
| `fixes` | Fork bug fixes not tied to one feature | None | — | - | [FIXES.md](https://github.com/t3ste/esp32-photoframe-extras/blob/main/docs/FIXES.md) |

**Bundle `extras`** = `webcal`, `multi-upload`, `source-auth`, `caldav`, `caldav-todo`, `agenda-rrule`, `upload-dedup`, `glyphs`, `info-screens`, `chore-wheel`, `weather-screen`, `fact-of-the-day`, `finance-snapshot`, `fuel-prices`, `market-quotes`, `route-time`, `artworks`, `schedule-pages`, `recipes`. It is a name for several options, not an option of its own; the releases contain all of them.

## Photos and rotation

*Pictures: how photos come in, how they are shown, what is drawn on them.*

<details>
<summary><b>Telegram bot</b> - <code>telegram</code>: Receive photos in a Telegram chat, run remote commands, and pair two portraits side by side.</summary>

Receive photos in a Telegram chat, run remote commands, and pair two portraits side by side. Photos are converted to the panel format on the device.

| | |
|---|---|
| **Hardware** | None |
| **Pulls in** | - |
| **Build** | `--with telegram` (the releases already contain it where the board supports it) |
| **Documents** | [TELEGRAM.md](https://github.com/t3ste/esp32-photoframe-extras/blob/main/docs/TELEGRAM.md) |

</details>

<details>
<summary><b>Weather and headline overlays</b> - <code>overlays</code>: Draw a weather forecast, news headlines, photo captions, and a low-battery badge on the picture.</summary>

Draw a weather forecast, news headlines, photo captions, and a low-battery badge on the picture. No companion server is required.

| | |
|---|---|
| **Hardware** | None |
| **Pulls in** | - |
| **Build** | `--with overlays` (the releases already contain it where the board supports it) |
| **Documents** | [OVERLAYS.md](https://github.com/t3ste/esp32-photoframe-extras/blob/main/docs/OVERLAYS.md) |
| **In this wiki** | [Overlays on photos](Photo-Overlays) |

<img src="images/overlay-overview.png" width="480" alt="The overlays of a photo: none, weather, headlines, both, caption, inverted"><br><sub>The overlays of a photo: none, weather, headlines, both, caption, inverted</sub>

</details>

<details>
<summary><b>Face-aware crop</b> - <code>facecrop</code>: Use face-crop sidecars from process-cli and pre-rendered Cover and Fit variants so faces stay in frame.</summary>

Use face-crop sidecars from process-cli and pre-rendered Cover and Fit variants so faces stay in frame.

| | |
|---|---|
| **Hardware** | None |
| **Pulls in** | - |
| **Build** | `--with facecrop` (the releases already contain it where the board supports it) |
| **Documents** | [FACE_CROP.md](https://github.com/t3ste/esp32-photoframe-extras/blob/main/docs/FACE_CROP.md), [SCALE_MODE.md](https://github.com/t3ste/esp32-photoframe-extras/blob/main/docs/SCALE_MODE.md) |

</details>

<details>
<summary><b>No-repeat random rotation</b> - <code>display-history</code>: Random rotation shows every image once before any image repeats.</summary>

Random rotation shows every image once before any image repeats.

| | |
|---|---|
| **Hardware** | None |
| **Pulls in** | - |
| **Build** | `--with display-history` (the releases already contain it where the board supports it) |
| **Documents** | [FEATURES.md](https://github.com/t3ste/esp32-photoframe-extras/blob/main/docs/FEATURES.md), [README](https://github.com/t3ste/esp32-photoframe-extras/blob/main/README.md#optional-features) |

<img src="images/display-history-rotation.png" width="480" alt="Random rotation with and without display-history (a simulation)"><br><sub>Random rotation with and without display-history (a simulation)</sub>

</details>

<details>
<summary><b>Duplicate detection</b> - <code>upload-dedup</code>: Keep a per-album MD5 index and refuse or warn on a duplicate, by file bytes or by decoded pixels.</summary>

Keep a per-album MD5 index and refuse or warn on a duplicate, by file bytes or by decoded pixels. Earlier images can be indexed in the background, and a report lists duplicates.

| | |
|---|---|
| **Hardware** | Storage (SD card or internal flash) |
| **Pulls in** | - |
| **Build** | `--with upload-dedup` (the releases already contain it where the board supports it) |
| **Documents** | [UPLOAD_DEDUP.md](https://github.com/t3ste/esp32-photoframe-extras/blob/main/docs/UPLOAD_DEDUP.md) |
| **In this wiki** | [Step 4: duplicates](Step-4-Your-First-Photo) |

<img src="images/duplicate-report.png" width="480" alt="The duplicate report"><br><sub>The duplicate report</sub>

</details>

<details>
<summary><b>Batch upload</b> - <code>multi-upload</code>: Upload a whole selection in the web UI.</summary>

Upload a whole selection in the web UI. Photos are converted one after another; pre-rendered EPDGZ and PNG files are stored as they are.

| | |
|---|---|
| **Hardware** | None |
| **Pulls in** | - |
| **Build** | `--with multi-upload` (the releases already contain it where the board supports it) |
| **Documents** | [MULTI_UPLOAD.md](https://github.com/t3ste/esp32-photoframe-extras/blob/main/docs/MULTI_UPLOAD.md) |
| **In this wiki** | [Step 4: upload many photos at once](Step-4-Your-First-Photo) |

<img src="images/multi-upload-queue.png" width="480" alt="The upload queue"><br><sub>The upload queue</sub>

<img src="images/multi-upload-progress.png" width="480" alt="A batch in progress"><br><sub>A batch in progress</sub>

</details>

<details>
<summary><b>Artworks rotation</b> - <code>artworks</code>: Show a public-domain or CC0 painting, drawing, or print from the Rijksmuseum, SMK, or the Smithsonian on each rotation.</summary>

Show a public-domain or CC0 painting, drawing, or print from the Rijksmuseum, SMK, or the Smithsonian on each rotation. Works are kept in an Art album for offline wakes, oldest first are deleted to free space, and a small caption can be drawn.

| | |
|---|---|
| **Hardware** | None |
| **Pulls in** | overlays |
| **Build** | `--with artworks` (the releases already contain it where the board supports it) |
| **Documents** | [ARTWORKS.md](https://github.com/t3ste/esp32-photoframe-extras/blob/main/docs/ARTWORKS.md), [ART_FETCH.md](https://github.com/t3ste/esp32-photoframe-extras/blob/main/docs/ART_FETCH.md) |
| **In this wiki** | [Step 6](Step-6-Information-Pages) |

<img src="images/artworks-caption.png" width="480" alt="An artwork with its caption"><br><sub>An artwork with its caption</sub>

</details>

<details>
<summary><b>Umlauts and extra glyphs</b> - <code>glyphs</code>: Draw ä ö ü Ä Ö Ü ß ° € as themselves in overlay captions, headlines, the Agenda, and Telegram captions, instead of ae/oe/ue/ss.</summary>

Draw ä ö ü Ä Ö Ü ß ° € as themselves in overlay captions, headlines, the Agenda, and Telegram captions, instead of ae/oe/ue/ss.

| | |
|---|---|
| **Hardware** | None |
| **Pulls in** | - |
| **Build** | `--with glyphs` (the releases already contain it where the board supports it) |
| **Documents** | [GLYPHS.md](https://github.com/t3ste/esp32-photoframe-extras/blob/main/docs/GLYPHS.md) |

<img src="images/info-fact-de.png" width="480" alt="A German page with umlauts and a sharp s"><br><sub>A German page with umlauts and a sharp s</sub>

</details>

## Agenda and calendars

*The calendar view and where its events come from.*

<details>
<summary><b>Agenda</b> - <code>agenda</code>: Full-screen ToDo list and up to five ICS calendars (A–E), on their own schedule.</summary>

Full-screen ToDo list and up to five ICS calendars (A–E), on their own schedule. Layouts include a one-to-three-day list and two 7-day grids. Colour profiles, priority colours, and due-date colours are included.

| | |
|---|---|
| **Hardware** | None |
| **Pulls in** | - |
| **Build** | `--with agenda` (the releases already contain it where the board supports it) |
| **Documents** | [CALENDAR_RRULE_SUPPORT.md](https://github.com/t3ste/esp32-photoframe-extras/blob/main/docs/CALENDAR_RRULE_SUPPORT.md), [SCREENSHOTS.md](https://github.com/t3ste/esp32-photoframe-extras/blob/main/docs/SCREENSHOTS.md), [AGENDA_COLORS.html](https://github.com/t3ste/esp32-photoframe-extras/blob/main/docs/AGENDA_COLORS.html) |
| **In this wiki** | [The Calendar view](Calendar-and-Agenda-in-Depth), [Colour profiles and the editor](Colour-Profiles-and-Editor), [Step 5: show your calendar](Step-5-Show-Your-Calendar) |

<img src="images/agenda-grid-a-weather-right.png" width="480" alt="The 7-day grid: today across the top, the forecast on the right of each day"><br><sub>The 7-day grid: today across the top, the forecast on the right of each day</sub>

<img src="images/agenda-grid-b.png" width="480" alt="Grid B: today in a double-height cell"><br><sub>Grid B: today in a double-height cell</sub>

<img src="images/profile-editor.png" width="480" alt="The colour profile editor"><br><sub>The colour profile editor</sub>

</details>

<details>
<summary><b>webcal links</b> - <code>webcal</code>: Accept webcal:// and webcals:// subscription links for Agenda calendars and fetch them over HTTPS.</summary>

Accept webcal:// and webcals:// subscription links for Agenda calendars and fetch them over HTTPS.

| | |
|---|---|
| **Hardware** | None |
| **Pulls in** | agenda |
| **Build** | `--with webcal` (the releases already contain it where the board supports it) |
| **Documents** | [FEATURES.md](https://github.com/t3ste/esp32-photoframe-extras/blob/main/docs/FEATURES.md) |
| **In this wiki** | [Step 5](Step-5-Show-Your-Calendar) |

</details>

<details>
<summary><b>Calendar and ToDo login</b> - <code>source-auth</code>: Allow https://user:password@host/.</summary>

Allow https://user:password@host/... in Agenda calendar and ToDo addresses. The frame answers HTTP 401 with Basic or Digest. URL fields stay write-only. A plain http:// login is sent only if a setting allows it.

| | |
|---|---|
| **Hardware** | None |
| **Pulls in** | agenda |
| **Build** | `--with source-auth` (the releases already contain it where the board supports it) |
| **Documents** | [SOURCE_AUTH.md](https://github.com/t3ste/esp32-photoframe-extras/blob/main/docs/SOURCE_AUTH.md) |
| **In this wiki** | [Step 5](Step-5-Show-Your-Calendar) |

</details>

<details>
<summary><b>CalDAV calendars</b> - <code>caldav</code>: Query caldavs:// or caldav:// addresses with a CalDAV REPORT.</summary>

Query caldavs:// or caldav:// addresses with a CalDAV REPORT. The server sends only the coming days and expands repeating events.

| | |
|---|---|
| **Hardware** | None |
| **Pulls in** | source-auth |
| **Build** | `--with caldav` (the releases already contain it where the board supports it) |
| **Documents** | [CALDAV.md](https://github.com/t3ste/esp32-photoframe-extras/blob/main/docs/CALDAV.md) |
| **In this wiki** | [The Calendar view](Calendar-and-Agenda-in-Depth) |

</details>

<details>
<summary><b>CalDAV task lists</b> - <code>caldav-todo</code>: Read a caldavs:// address in the ToDo field as a CalDAV task list.</summary>

Read a caldavs:// address in the ToDo field as a CalDAV task list. Open VTODO items appear with priority and due date.

| | |
|---|---|
| **Hardware** | None |
| **Pulls in** | caldav |
| **Build** | `--with caldav-todo` (the releases already contain it where the board supports it) |
| **Documents** | [CALDAV_TODO.md](https://github.com/t3ste/esp32-photoframe-extras/blob/main/docs/CALDAV_TODO.md) |
| **In this wiki** | [The Calendar view](Calendar-and-Agenda-in-Depth) |

</details>

<details>
<summary><b>Full recurrence rules</b> - <code>agenda-rrule</code>: Expand every RFC 5545 recurrence rule in Agenda calendars through libical: monthly and yearly repeats, BYDAY lists, “the second Monday”, “the last Friday”, and BYSETPOS.</summary>

Expand every RFC 5545 recurrence rule in Agenda calendars through libical: monthly and yearly repeats, BYDAY lists, “the second Monday”, “the last Friday”, and BYSETPOS. Adds about 96–100 KB of flash.

| | |
|---|---|
| **Hardware** | None |
| **Pulls in** | agenda |
| **Build** | `--with agenda-rrule` (the releases already contain it where the board supports it) |
| **Documents** | [CALENDAR_RRULE_ENGINE.md](https://github.com/t3ste/esp32-photoframe-extras/blob/main/docs/CALENDAR_RRULE_ENGINE.md) |
| **In this wiki** | [Which repeating events it understands](Calendar-and-Agenda-in-Depth) |

</details>

## Information pages

*Full-screen pages that take turns with the calendar, and the schedules that decide when.*

<details>
<summary><b>Information pages</b> - <code>info-screens</code>: Base for full-screen pages that take turns with the Agenda on its schedule.</summary>

Base for full-screen pages that take turns with the Agenda on its schedule. Drawing, rotation, and settings only; each page is its own option.

| | |
|---|---|
| **Hardware** | None |
| **Pulls in** | agenda, glyphs |
| **Build** | `--with info-screens` (the releases already contain it where the board supports it) |
| **Documents** | [INFO_SCREENS.md](https://github.com/t3ste/esp32-photoframe-extras/blob/main/docs/INFO_SCREENS.md), [SCREENSHOTS.md](https://github.com/t3ste/esp32-photoframe-extras/blob/main/docs/SCREENSHOTS.md) |
| **In this wiki** | [Step 6: information pages](Step-6-Information-Pages) |

</details>

<details>
<summary><b>Pages per schedule</b> - <code>schedule-pages</code>: Let each Agenda schedule draw its own pages.</summary>

Let each Agenda schedule draw its own pages. The lower schedule number wins on overlap. A minimum time, or a hold time per schedule, stops one display replacing another immediately. Photo rotation yields. Nothing changes until a schedule is assigned pages.

| | |
|---|---|
| **Hardware** | None |
| **Pulls in** | info-screens |
| **Build** | `--with schedule-pages` (the releases already contain it where the board supports it) |
| **Documents** | [SCHEDULE_PAGES.md](https://github.com/t3ste/esp32-photoframe-extras/blob/main/docs/SCHEDULE_PAGES.md) |
| **In this wiki** | [Schedules in depth](Schedules-in-Depth) |

<img src="images/schedule-timeline-day.png" width="480" alt="The timeline of the schedules"><br><sub>The timeline of the schedules</sub>

</details>

<details>
<summary><b>Chore wheel</b> - <code>chore-wheel</code>: Show who does which chore this week and next: a donut wheel and one card per chore.</summary>

Show who does which chore this week and next: a donut wheel and one card per chore. Chores rotate among members by ISO week.

| | |
|---|---|
| **Hardware** | None |
| **Pulls in** | info-screens |
| **Build** | `--with chore-wheel` (the releases already contain it where the board supports it) |
| **Documents** | [CHORE_WHEEL.md](https://github.com/t3ste/esp32-photoframe-extras/blob/main/docs/CHORE_WHEEL.md) |
| **In this wiki** | [Step 6](Step-6-Information-Pages) |

<img src="images/info-chore-wheel.png" width="480" alt="The chore wheel page"><br><sub>The chore wheel page</sub>

</details>

<details>
<summary><b>Weather page</b> - <code>weather-screen</code>: Show today as a large icon and temperature, and the next four days as rows.</summary>

Show today as a large icon and temperature, and the next four days as rows. Uses the place and provider from overlays.

| | |
|---|---|
| **Hardware** | None |
| **Pulls in** | info-screens, overlays |
| **Build** | `--with weather-screen` (the releases already contain it where the board supports it) |
| **Documents** | [WEATHER_SCREEN.md](https://github.com/t3ste/esp32-photoframe-extras/blob/main/docs/WEATHER_SCREEN.md), [WEATHER_ICON_COLORS.html](https://github.com/t3ste/esp32-photoframe-extras/blob/main/docs/WEATHER_ICON_COLORS.html) |
| **In this wiki** | [Step 6](Step-6-Information-Pages) |

<img src="images/info-weather.png" width="480" alt="The weather page"><br><sub>The weather page</sub>

</details>

<details>
<summary><b>Fact of the day</b> - <code>fact-of-the-day</code>: Show one fact a day: 24 built-in facts in English and German, or your own list edited in the web UI.</summary>

Show one fact a day: 24 built-in facts in English and German, or your own list edited in the web UI. An optional question can be included.

| | |
|---|---|
| **Hardware** | None |
| **Pulls in** | info-screens |
| **Build** | `--with fact-of-the-day` (the releases already contain it where the board supports it) |
| **Documents** | [FACT_OF_THE_DAY.md](https://github.com/t3ste/esp32-photoframe-extras/blob/main/docs/FACT_OF_THE_DAY.md) |
| **In this wiki** | [Step 6](Step-6-Information-Pages) |

<img src="images/info-fact.png" width="480" alt="The fact of the day"><br><sub>The fact of the day</sub>

</details>

<details>
<summary><b>Exchange rates</b> - <code>finance-snapshot</code>: Show ECB reference rates for up to four currencies against the euro, with the daily change and a 30-working-day line.</summary>

Show ECB reference rates for up to four currencies against the euro, with the daily change and a 30-working-day line. Free, no API key.

| | |
|---|---|
| **Hardware** | None |
| **Pulls in** | info-screens |
| **Build** | `--with finance-snapshot` (the releases already contain it where the board supports it) |
| **Documents** | [FINANCE_SNAPSHOT.md](https://github.com/t3ste/esp32-photoframe-extras/blob/main/docs/FINANCE_SNAPSHOT.md) |
| **In this wiki** | [Step 6](Step-6-Information-Pages) |

<img src="images/info-exchange-rates.png" width="480" alt="The exchange-rate page"><br><sub>The exchange-rate page</sub>

</details>

<details>
<summary><b>Fuel prices</b> - <code>fuel-prices</code>: Show the cheapest petrol stations around the weather place, with brand, street, distance, and pump price.</summary>

Show the cheapest petrol stations around the weather place, with brand, street, distance, and pump price. Germany only; needs a free Tankerkoenig API key.

| | |
|---|---|
| **Hardware** | Tankerkoenig API key |
| **Pulls in** | info-screens, overlays |
| **Build** | `--with fuel-prices` (the releases already contain it where the board supports it) |
| **Documents** | [FUEL_PRICES.md](https://github.com/t3ste/esp32-photoframe-extras/blob/main/docs/FUEL_PRICES.md) |
| **In this wiki** | [Step 6](Step-6-Information-Pages) |

<img src="images/info-fuel-prices.png" width="480" alt="The fuel-price page"><br><sub>The fuel-price page</sub>

</details>

<details>
<summary><b>Markets</b> - <code>market-quotes</code>: Show up to four stocks, ETFs, indices, futures, crypto coins, or currency pairs, with last price, daily change, and a 30-day line.</summary>

Show up to four stocks, ETFs, indices, futures, crypto coins, or currency pairs, with last price, daily change, and a 30-day line. Yahoo Finance needs no key; Twelve Data and Alpha Vantage are optional fallbacks. Last good answers are kept for offline wakes.

| | |
|---|---|
| **Hardware** | None (optional fallback API keys) |
| **Pulls in** | info-screens |
| **Build** | `--with market-quotes` (the releases already contain it where the board supports it) |
| **Documents** | [MARKET_QUOTES.md](https://github.com/t3ste/esp32-photoframe-extras/blob/main/docs/MARKET_QUOTES.md) |
| **In this wiki** | [Step 6](Step-6-Information-Pages) |

<img src="images/info-markets.png" width="480" alt="The markets page"><br><sub>The markets page</sub>

</details>

<details>
<summary><b>Travel time</b> - <code>route-time</code>: Show current travel time there and back between two addresses in the fuel-page header, using TomTom or HERE.</summary>

Show current travel time there and back between two addresses in the fuel-page header, using TomTom or HERE. A trip that takes longer than usual is a red block with an exclamation mark.

| | |
|---|---|
| **Hardware** | Free TomTom or HERE key |
| **Pulls in** | fuel-prices |
| **Build** | `--with route-time` (the releases already contain it where the board supports it) |
| **Documents** | [ROUTE_TIME.md](https://github.com/t3ste/esp32-photoframe-extras/blob/main/docs/ROUTE_TIME.md) |
| **In this wiki** | [Step 6](Step-6-Information-Pages) |

<img src="images/info-fuel-route.png" width="480" alt="Fuel prices with the travel time"><br><sub>Fuel prices with the travel time</sub>

</details>

<details>
<summary><b>Recipe page</b> - <code>recipes</code>: Show one recipe with its picture from Chefkoch (recipe of the day or a filtered search, German) or TheMealDB (by category, English).</summary>

Show one recipe with its picture from Chefkoch (recipe of the day or a filtered search, German) or TheMealDB (by category, English). Text is sized to fit, in landscape and portrait. A QR code of the recipe URL is optional. Filters are set in the web UI.

| | |
|---|---|
| **Hardware** | None |
| **Pulls in** | info-screens |
| **Build** | `--with recipes` (the releases already contain it where the board supports it) |
| **Documents** | [RECIPES.md](https://github.com/t3ste/esp32-photoframe-extras/blob/main/docs/RECIPES.md) |
| **In this wiki** | [Step 6](Step-6-Information-Pages) |

<img src="images/info-recipe.png" width="480" alt="The recipe page"><br><sub>The recipe page</sub>

<img src="images/info-recipe-portrait.png" width="480" alt="...in portrait"><br><sub>...in portrait</sub>

</details>

## Clock and sensors

*Features that need hardware: a speaker, a microphone, a sensor, a battery measurement.*

<details>
<summary><b>Chimes</b> - <code>chimes</code>: Short beeps for events such as rotation, low battery, or a new Telegram photo, with quiet hours.</summary>

Short beeps for events such as rotation, low battery, or a new Telegram photo, with quiet hours.

| | |
|---|---|
| **Hardware** | Speaker (`waveshare_photopainter_73`) |
| **Pulls in** | - |
| **Build** | `--with chimes` (the releases already contain it where the board supports it) |
| **Documents** | [FEATURES.md](https://github.com/t3ste/esp32-photoframe-extras/blob/main/docs/FEATURES.md) |
| **In this wiki** | [Chimes](Chimes), [Board features](Board-Waveshare-and-Compatible) |

<img src="images/web-settings-chimes.png" width="480" alt="The Chimes tab"><br><sub>The Chimes tab</sub>

</details>

<details>
<summary><b>Alarm clock</b> - <code>alarmclock</code>: Bedside alarm with a scheduled musical ring.</summary>

Bedside alarm with a scheduled musical ring. Time can be set with physical buttons, fully offline, without bringing up Wi-Fi.

| | |
|---|---|
| **Hardware** | Speaker (`waveshare_photopainter_73`) |
| **Pulls in** | - |
| **Build** | `--with alarmclock` (the releases already contain it where the board supports it) |
| **Documents** | [ALARMCLOCK_USER_GUIDE.md](https://github.com/t3ste/esp32-photoframe-extras/blob/main/docs/ALARMCLOCK_USER_GUIDE.md) |
| **In this wiki** | [Alarm clock](Alarm-Clock), [Board features](Board-Waveshare-and-Compatible) |

<img src="images/web-settings-alarm-clock.png" width="480" alt="The Alarm Clock tab"><br><sub>The Alarm Clock tab</sub>

</details>

<details>
<summary><b>Voice stop</b> - <code>voice-stop</code>: Stop a ringing alarm by saying a taught word.</summary>

Stop a ringing alarm by saying a taught word. Nothing is recorded. Also adds a microphone level meter and speaker self-test.

| | |
|---|---|
| **Hardware** | Speaker and microphone (`waveshare_photopainter_73`) |
| **Pulls in** | alarmclock |
| **Build** | `--with voice-stop` (the releases already contain it where the board supports it) |
| **Documents** | [ALARMCLOCK_USER_GUIDE.md](https://github.com/t3ste/esp32-photoframe-extras/blob/main/docs/ALARMCLOCK_USER_GUIDE.md) |
| **In this wiki** | [Alarm clock: stop by voice](Alarm-Clock), [Board features](Board-Waveshare-and-Compatible) |

</details>

<details>
<summary><b>Climate sensor</b> - <code>climate</code>: Read temperature and humidity from the onboard sensor, show comfort badges and an Agenda chip, and keep a history chart.</summary>

Read temperature and humidity from the onboard sensor, show comfort badges and an Agenda chip, and keep a history chart.

| | |
|---|---|
| **Hardware** | Temperature/humidity sensor (PhotoPainter 7.3, XIAO EE03, reTerminal E1002/E1003/E1004, M5Paper) |
| **Pulls in** | - |
| **Build** | `--with climate` (the releases already contain it where the board supports it) |
| **Documents** | [FEATURES.md](https://github.com/t3ste/esp32-photoframe-extras/blob/main/docs/FEATURES.md) |
| **In this wiki** | [Climate and battery](Climate-and-Battery), [Board features](Board-Waveshare-and-Compatible) |

<img src="images/overlay-climate-good.png" width="480" alt="Climate badges on a photo"><br><sub>Climate badges on a photo</sub>

<img src="images/agenda-grid-a-climate.png" width="480" alt="Climate chips in the calendar header"><br><sub>Climate chips in the calendar header</sub>

<img src="images/web-climate-history.png" width="480" alt="The Climate History tab"><br><sub>The Climate History tab</sub>

</details>

<details>
<summary><b>Battery history</b> - <code>battery-history</code>: Log battery voltage, show a chart, and estimate days remaining until low.</summary>

Log battery voltage, show a chart, and estimate days remaining until low.

| | |
|---|---|
| **Hardware** | None |
| **Pulls in** | - |
| **Build** | `--with battery-history` (the releases already contain it where the board supports it) |
| **Documents** | [FEATURES.md](https://github.com/t3ste/esp32-photoframe-extras/blob/main/docs/FEATURES.md) |
| **In this wiki** | [Climate and battery](Climate-and-Battery) |

<img src="images/battery-history.png" width="480" alt="The Battery History tab"><br><sub>The Battery History tab</sub>

</details>

## Network and system

*WiFi, updates, the web page, robustness.*

<details>
<summary><b>HTTPS web UI</b> - <code>https</code>: Serve the web UI over HTTPS on port 443 with an on-device self-signed certificate.</summary>

Serve the web UI over HTTPS on port 443 with an on-device self-signed certificate. Plain HTTP on port 80 still works.

| | |
|---|---|
| **Hardware** | None |
| **Pulls in** | - |
| **Build** | `--with https` (the releases already contain it where the board supports it) |
| **Documents** | [FEATURES.md](https://github.com/t3ste/esp32-photoframe-extras/blob/main/docs/FEATURES.md) |
| **In this wiki** | [Security and privacy](Security-and-Privacy) |

</details>

<details>
<summary><b>Offline mode and hotspot</b> - <code>offline-hotspot</code>: Set the frame up without a Wi-Fi network, and start an access point with the full web UI on demand by holding BOOT for 3 seconds.</summary>

Set the frame up without a Wi-Fi network, and start an access point with the full web UI on demand by holding BOOT for 3 seconds.

| | |
|---|---|
| **Hardware** | None |
| **Pulls in** | - |
| **Build** | `--with offline-hotspot` (the releases already contain it where the board supports it) |
| **Documents** | [FEATURES.md](https://github.com/t3ste/esp32-photoframe-extras/blob/main/docs/FEATURES.md) |
| **In this wiki** | [Everyday use: the buttons](Everyday-Use) |

<img src="images/offline-hotspot.png" width="480" alt="The offline hotspot button"><br><sub>The offline hotspot button</sub>

</details>

<details>
<summary><b>Error banner</b> - <code>error-banner</code>: Show repeated Wi-Fi and internet failures as a banner on the display, not only in the logs.</summary>

Show repeated Wi-Fi and internet failures as a banner on the display, not only in the logs.

| | |
|---|---|
| **Hardware** | None |
| **Pulls in** | - |
| **Build** | `--with error-banner` (the releases already contain it where the board supports it) |
| **Documents** | [FEATURES.md](https://github.com/t3ste/esp32-photoframe-extras/blob/main/docs/FEATURES.md) |

</details>

<details>
<summary><b>OTA channel and variant</b> - <code>ota-channel</code>: Choose the stable or pre-release update channel, and choose among firmware variants offered by a release.</summary>

Choose the stable or pre-release update channel, and choose among firmware variants offered by a release.

| | |
|---|---|
| **Hardware** | None |
| **Pulls in** | - |
| **Build** | `--with ota-channel` (the releases already contain it where the board supports it) |
| **Documents** | [FEATURES.md](https://github.com/t3ste/esp32-photoframe-extras/blob/main/docs/FEATURES.md) |
| **In this wiki** | [Which release: stable or pre-release](Step-2-Install-the-Firmware) |

</details>

<details>
<summary><b>Wi-Fi resilience</b> - <code>wifi-resilience</code>: Cap TX power while on battery, choose a Wi-Fi performance mode, use a lower reconnect budget for Telegram power save, and treat a MIC failure or failed 802.1X authentication as a rejected password.</summary>

Cap TX power while on battery, choose a Wi-Fi performance mode, use a lower reconnect budget for Telegram power save, and treat a MIC failure or failed 802.1X authentication as a rejected password. Since v219.0.0 the old extended-retry, reprovision-when-attempts-run-out, cold-boot-retry, and keep-credentials switches are gone: upstream already keeps credentials and retries without limit.

| | |
|---|---|
| **Hardware** | None |
| **Pulls in** | - |
| **Build** | `--with wifi-resilience` (the releases already contain it where the board supports it) |
| **Documents** | [FEATURES.md](https://github.com/t3ste/esp32-photoframe-extras/blob/main/docs/FEATURES.md) |

</details>

<details>
<summary><b>General fixes</b> - <code>fixes</code>: Bug fixes and robustness improvements that are not tied to one feature.</summary>

Bug fixes and robustness improvements that are not tied to one feature. With every feature off, the firmware matches upstream; this option is the remaining fork hardening.

| | |
|---|---|
| **Hardware** | None |
| **Pulls in** | - |
| **Build** | `--with fixes` (the releases already contain it where the board supports it) |
| **Documents** | [FIXES.md](https://github.com/t3ste/esp32-photoframe-extras/blob/main/docs/FIXES.md) |

</details>

<details>
<summary><b>Build selectors</b> (only when you build the firmware yourself)</summary>

| Selector | Effect |
| --- | --- |
| `--with name[,name...]` | Enable named options or the `extras` bundle |
| `--without name[,name...]` | Leave options out, mainly to trim `--all-features` or `extras` |
| `--all-features` | Enable every option the board can build; unsupported ones are skipped with a warning |
| `--list-features` | Print each option and whether the selected board can build it |
| `--ota-repo owner/name` | Point the frame's updates at another GitHub release feed. A frame built from source asks the *base* project by default, which would replace an extended build - set `t3ste/esp32-photoframe-extras` |

See [Build options and editions](Build-Options-and-Editions) and [Building from source](Building-from-Source).

</details>

---

[Home](Home) · [Build options and editions](Build-Options-and-Editions) · [Board features](Board-Waveshare-and-Compatible) · [Showcase](Showcase)
