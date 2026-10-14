# Schedules in depth

A **schedule** says *when* the frame wakes to draw something. This page explains the times, the priorities and what happens when two schedules meet. (The short version for beginners: [Step 5](Step-5-Show-Your-Calendar#4-tell-it-when-to-draw) and [Step 6](Step-6-Information-Pages).)

## The three kinds of times

| Kind | Where | What it draws |
|---|---|---|
| **Photo rotation** (Auto Rotate) | *Settings → Auto Rotate* | The next photo (or an artwork) |
| **Agenda schedules** | *Settings → Agenda → Schedule* | The Agenda or an information page |
| **The alarm clock** | *Settings → Alarm Clock* (boards with a speaker) | Nothing - it rings; it is not part of the timeline |

## How a time is written

A schedule has three fields: **minute, hour, weekday**.

| Field | Values | Examples |
|---|---|---|
| minute | 0-59, `*`, lists, ranges, steps | `0`, `30`, `*/15` |
| hour | 0-23, `*`, lists, ranges, steps | `6`, `6-22`, `8-20/4` |
| weekday | 0-6 (0 = Sunday), `*`, lists, ranges | `*`, `1-5` (Mon-Fri), `0,6` (weekend) |

`30 7 1-5` = 07:30 on weekdays. `0 */12 *` = 00:00 and 12:00 every day. `*/5 * *` = every 5 minutes.

## Priorities, in one picture

When several things are due, the frame draws **one** - the most important. Smaller number = more important.

```mermaid
flowchart TD
  T["A time arrives"] --> Q{"Same minute as ..."}
  Q -->|"the alarm"| A["Alarm first"]
  Q -->|"Agenda schedules"| S["Schedule 1 beats 2 beats 3 ..."]
  Q -->|"photo rotation"| R["Photo rotation is the lowest"]
  S --> H{"Did a more important<br/>schedule draw recently<br/>(its hold time)?"}
  H -->|yes| X["Skip this one<br/>(no wake, nothing fetched)"]
  H -->|no| D["Draw it"]
```

## The rules, in words

1. **Schedule 1 has the highest priority**, then 2, 3 ... The **photo rotation** is the lowest. (Move schedules with the arrows; *the order is the priority*.)
2. A time of schedule *k* is **drawn** unless a more important schedule draws **within its hold time before it** (a display just drawn is left alone for its hold time), or **within the hold time of *k* after it** (it would be replaced before its own hold has passed).
3. The **hold time** is the schedule's own *Keep this display at least (minutes)*, or the **common minimum time** (15 minutes by default, 0-240).
4. Only fires that are **drawn** count: a skipped one does not hold off a lower one. With schedules at 06:00, 06:10 and 06:20 and a 15-minute minimum, the second is held off by the first and the third (20 minutes after the first) is drawn.
5. A schedule **never holds off itself**: one that fires every 10 minutes draws every 10 minutes.
6. **At most one schedule draws per minute.**
7. A **skipped time does not wake the frame** at all: no WiFi, no fetch, no battery cost. The next wake is the next time that is drawn.
8. The **photo rotation gives way** to Agenda displays within the minimum time.

## Pages per schedule

With `schedule-pages`, each schedule card can have **pages ticked**: the Agenda, weather, chore wheel, fact, exchange rates, markets, fuel prices ...

- A schedule with **no page ticked** draws the **next page of the shared rotation** (as in Step 6).
- **Several pages ticked:** they take turns on that schedule.
- A page can only be drawn if it is **available**: ToDo & Calendar need the ToDo or the Calendar switched on, every other page needs its tick under *Information screens*. A chip of an unavailable page stays ticked but greyed out.
- **Nothing changes until a schedule is given pages** - the frame behaves as without the option.
- A page that is on but given to **no** schedule is never drawn once every schedule has pages of its own; the web page warns about this.

### Example: the commute page

| Schedule | Fires | Pages | Hold |
|---|---|---|---|
| 1 | 06:30 on weekdays | fuel prices | 60 |
| 2 | every hour from 06:00 to 18:00 | Agenda, weather | 0 (the common 15) |

The 06:00 Agenda is drawn (schedule 1 comes 30 minutes later, more than the 15 minutes this display needs). The 06:30 fuel page is drawn and stays until 07:30: the **07:00 Agenda is held off**. The Agenda comes back at 08:00.

## The timeline

While you edit, a small window floats at the bottom right of *Settings → Auto Rotate* and *Settings → Agenda*. It draws what the frame **will do with the schedules as they are in the editor, saved or not**.

<img src="images/schedule-timeline-day.png" width="560" alt="The timeline window, day view">

- **Display** strip: what is on the screen, hour by hour. Each schedule has a colour (`S1`, `S2` ...; grey is the photo rotation). The **strong part** of a bar is the hold time, the **light part** runs until the next draw.
- **One row per schedule** (day view): a **filled circle** is drawn, a **hollow circle** fires but is held off (in the picture the 07:00 Agenda). Hover for details.
- **Day / Week** view; the window can be dragged, minimised, and remembers its place.

<img src="images/schedule-timeline-week.png" width="560" alt="The week view">

The timeline uses **the firmware's own decision code**, ported to the web page and tested against the C code on 48 schedule sets over a week - so what you see is what the frame does. It shows plain-week wall-clock times (no daylight-saving changes) and not the alarm clock.

<details>
<summary><b>Deep-sleep wakes and the "5 seconds early" rule</b></summary>

A timer wake lands a few seconds before or after its minute. The frame accepts a wake up to **5 seconds early** as that minute; a wake earlier than that goes back to sleep for the rest. Without this tolerance a scheduled page could be taken for a photo rotation. The same tolerance applies to the alarm.

</details>

<details>
<summary><b>The same thing through the API</b></summary>

`GET/PATCH /api/config`: `agenda_cron` (the rules, in priority order), `agenda_cron_pages` (a list of page-name lists, one per rule), `agenda_cron_hold` (minutes per rule), `agenda_gap_min` (the common minimum time). Page names: `agenda`, `chore-wheel`, `weather`, `fact`, `finance`, `fuel`, `markets`. A client that reorders or removes rules sends the three lists together with `agenda_cron` - the lists belong to the rules by position.

</details>

<details>
<summary><b>How it was checked</b></summary>

The decision code is pure C, host-tested including against a reference that follows the definition literally, over random schedule sets and across the days the clock changes. It was also checked on a **USB-powered** frame with schedules a few minutes apart. The deep-sleep wake of a battery frame uses the same functions; reports are welcome.

</details>

---

**Next:** [Colour profiles and the editor](Colour-Profiles-and-Editor) · [How it works](How-It-Works)
