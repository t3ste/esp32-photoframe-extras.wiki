# The Calendar view in depth

The **Agenda** draws the events of up to **five calendars (A-E)** - and optionally a **ToDo list** - as one picture, on the schedule you set. This page explains what it does with them. (How to set it up: [Step 5](Step-5-Show-Your-Calendar).)

## Where the events come from

| Source | Address looks like | Needs | Notes |
|---|---|---|---|
| **ICS link** | `https://host/path/calendar.ics` | nothing | The classic "subscribe" or "secret address" of a calendar app |
| **webcal** | `webcal://host/path.ics` | `webcal` | Pasted as it is; fetched over https |
| **With a login** | `https://user:password@host/...` | `source-auth` | For Radicale, Baikal, Nextcloud; the login is sent only over https (unless you allow plain http for your own network) |
| **CalDAV** | `caldavs://user:password@host/.../calendar/` | `caldav` | The server sends only the coming days and expands repeating events |
| **A CalDAV task list** | the same form in the ToDo field | `caldav-todo` | The open to-dos with a priority chip and the due date |
| **A todo.txt file** | a plain text list | `agenda` | The classic ToDo format |

Calendars **A and B** have names shown in the top bar; **C, D and E** (extra ICS calendars) show as letters. Google and Microsoft sign-in (OAuth) is not supported: use the calendar's secret ICS address.

## The layouts

| Layout | What it shows |
|---|---|
| **List** | One to three days, plus a few rows of the next |
| **7-day grid, template A** | Today across the top, the other six days in two columns |
| **7-day grid, template B** | Today in a double-height cell on the left, the others share the rest |

<img src="images/agenda-grid-a-weather-right.png" width="400"> <img src="images/agenda-grid-b.png" width="400">

*Left: template A with the forecast right-aligned (*Right-align forecast*); right: template B. The forecast is the low/high and a weather icon.*

Every day has a header with its name and the **forecast** (low/high and an icon) when *Show forecast on day dividers* is on. **Today's header and every Monday's** carry the **calendar week** (`CW40`, German `KW40`) where it fits.

With the ToDo list on as well, *Appearance* stacks it above the calendar or puts it beside it (portrait boards always stack). ToDo rows are coloured by priority, and a due date is red when overdue, yellow today and blue later.

## What happens when there is no room

Each day has a fixed number of rows. When the events do not fit, the **least important ones go first** and what is dropped is counted as `+3 more`:

```mermaid
flowchart LR
  A["Events of a day<br/>from all calendars"] --> B["Order them<br/>(priority first, or time first)"]
  B --> C{"Rows enough?"}
  C -->|yes| D["Show all"]
  C -->|no| E["Keep the most important<br/>that fit, minus one row"]
  E --> F["Last row: +N more"]
```

- **Calendar priority** (`ABCDE` by default): which calendar matters most. `D,E,B,A,C` puts school and chores first.
- **Order within a day:** *priority* (calendar A first, then B ..., each by time) or *time* (strictly by time; the priority decides only between entries that start together).
- The order is a **total order**: two entries are never left to chance, so the picture does not change from one refresh to the next.
- Long text is cut with a `~` at the end of the line (`Piano less~`).
- How times show: *start time only*, *start and duration* (`[1h30m]`) or *start and end time*.
- **Multi-day events** appear once with a day counter (`1/2:`), on every day with the counter, or on every day plainly.

<img src="images/agenda-list-3days.png" width="400"> <img src="images/agenda-list-3days-priority.png" width="400">

## Which repeating events does it understand?

Repeating events are the hard part of calendars. The rule is **fail-closed**: an event whose rule the frame cannot judge safely is **left out**, never shown on a wrong day.

| Repeat | Basic `agenda` | With `agenda-rrule` |
|---|---|---|
| Daily, weekly (every N days/weeks, until, count) | ✅ | ✅ |
| Monthly, yearly (a birthday, "the 15th") | left out | ✅ |
| "The second Monday", "the last Friday" | left out | ✅ |
| Several weekdays (Mon, Wed, Fri) | left out | ✅ |
| Exceptions (a skipped date, a moved instance, a cancelled one) | ✅ | ✅ |
| Every hour or minute | left out | left out |

With `agenda-rrule` the rules go to the **libical** library, which implements the standard's recurrence rules (about 100 KB of flash). Daylight saving time is handled: "every Monday at 09:00" stays at 09:00 on the wall clock across the change. Full matrix: the project's `docs/CALENDAR_RRULE_SUPPORT.md`.

<details>
<summary><b>How is it tested?</b></summary>

The recurrence engine was compared with the Python reference implementation (`python-dateutil`) on thousands of random rules and on the 97 public calendars of a well-known test collection; the ordering and priority code has unit tests including a property test that the order is total; and the drawing is checked by running the frame's real drawing code on a PC with made-up calendars (the pictures in this wiki come from it).

</details>

<details>
<summary><b>Time zones and clocks</b></summary>

Times are shown in the **frame's time zone** (*Settings → General*; daylight saving is handled). Calendar entries with a foreign time zone name are read as the frame's own zone. The frame needs the network once to set its clock; a frame whose clock was never set draws no *Updated* time on the pages.

</details>

<details>
<summary><b>Shift patterns</b></summary>

The patterns **2-2-3**, **week / week** and **3-4** (with a start date) mark the days of a rotation in the list and in the grid. The marked day gets the **highlight colour** of the colour profile: either its header only, or the block of that day's entries ([Colour profiles and the editor](Colour-Profiles-and-Editor)).

<img src="images/agenda-list-3days-marked.png" width="400">

</details>

---

**Next:** [Schedules in depth](Schedules-in-Depth) · [Colour profiles and the editor](Colour-Profiles-and-Editor)
