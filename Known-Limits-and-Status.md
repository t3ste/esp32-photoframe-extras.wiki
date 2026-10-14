# Honest status and limits

A project is easier to trust when it says what it has **not** done. This page lists what has been tested, what has not, and what the frame cannot do.

## What has been tested

| | Status |
|---|---|
| **Waveshare PhotoPainter 7.3"** | **Flashed and used** with the full firmware. Every extra of the first extended release was run on a frame: calendars with logins, CalDAV, batch upload, duplicate detection, all information pages with real data, the web page in Chrome |
| **The other seven boards** (M5Paper, XIAO EE02/EE03/EE04, reTerminal E1002/E1003/E1004) | **Compiled** (several locally, all in CI) but **not all flashed**. Drawing sizes were checked on a PC for 800 × 480, 960 × 540, 480 × 800, 1200 × 1600 and 1872 × 1404 |
| **Artworks mode** | Ran in **one short session** (each of the three museums once: picture, album, caption). Not seen yet: the clean-up on a nearly full card, a lost network, a day of rotation |
| **Schedules with pages** | Host-tested (also against a literal reference over random schedules and across clock changes), checked on **USB-powered** frames with schedules a few minutes apart, and the deep-sleep path exercised by forcing sleep on such frames. A frame running **on a battery** for days has not been watched |
| **Calendar repeats** (`agenda-rrule`) | Compared with a Python reference on thousands of random rules and on 97 public calendars; run on a frame side by side with the older reader |
| **The colour profile editor** | Its picture is identical to the frame's own drawing code (40 pictures, five panel sizes) and matched a real frame in structure and labels |

A release for a board or a feature that has not been run on a frame is published as a **pre-release**. **Please tell us what you find** - also when everything works: open an issue with the *Hardware test report* template.

## Known issues of the hardware

- **Waveshare PhotoPainter and restarts:** with USB *and* a lithium battery connected together, the board's power chip can cause unexplained restarts (confirmed by the manufacturer). Use one source.
- **M5Paper:** no USB detection (it sleeps on its timer even when plugged in; turn deep sleep off), and the right *Clear* button works only while awake.
- **XIAO EE02/EE03/EE04 and reTerminal E1002 before V1.2:** only a PC's USB keeps the frame awake - a charger does not. Turn deep sleep off for an always-reachable frame.

## What the frame cannot do

- **No live clock or video.** E-paper refreshes the whole screen in seconds, and a colour panel should not be refreshed more often than every 3 minutes.
- **No partial refresh** on the colour panels: every redraw is a full one.
- **Calendars:** no Google or Microsoft sign-in (OAuth), no writing back, one task list per ToDo address. Rules the frame cannot judge safely are left out (never shown wrongly).
- **Fuel prices:** Germany only. **Markets:** up to four symbols, daily data, for a glance - not for trading.
- **Pages with online data** need the network when drawn; they say so when it is away.
- **The list layout of the calendar** is not drawn by the colour profile editor's preview (grid A and B are).
- **Not built:** "of the day" packs of trees, birds or dinosaurs, and a newsstand of newspaper front pages (the content or a decoder is missing).

## Honest notes about size

Every option is compiled into one image. On boards with only internal flash the update slot is limited; the project measures the headroom per release, and the build fails if an image does not fit.

---

**Next:** [Contributing and support](Contributing-and-Support) · [Home](Home)
