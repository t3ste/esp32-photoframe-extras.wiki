# Step 6 - Add information pages

*[5 Calendar](Step-5-Show-Your-Calendar) → **6 Information pages***

Besides the calendar, the frame can draw other full-screen **pages**. They take turns on the same schedule: each time it fires, the next page is drawn.

## Switch pages on

1. **Settings → Agenda → Information screens**: tick the pages you want (the Agenda is ticked already).
2. Set the **schedule** (Settings → Agenda → Schedule), as in [Step 5](Step-5-Show-Your-Calendar#4-tell-it-when-to-draw). Each run draws **one** page and the pages take turns in the order of the list.
   - `0 */12 *` - two pages a day (the Agenda at 00:00, the next page at 12:00),
   - `0 6 *` - one page at 06:00 every morning,
   - with six pages and `*/3 * *`, each page is on the panel for 3 of every 18 minutes.
3. **Keep the interval at 3 minutes or more.**
4. **Save Settings.**

The pages speak the **overlay language** (Settings → Overlays → English or German).

## What is available

| Page | What it shows | What you need |
|---|---|---|
| **Weather** | Today big, four days ahead | A weather place (Overlays tab) |
| **Chore wheel** | Who does which chore this week | Two lists of names (up to 5 members, 6 chores) |
| **Fact of the day** | One fact, new at midnight - 24 built in (English, German) or your own list | Nothing |
| **Exchange rates** | ECB rates of up to four currencies against the euro, with a 30-day line | Nothing |
| **Markets** | Up to four stocks, ETFs, indices, crypto or currency pairs | Nothing (two free keys are optional) |
| **Fuel prices** | The cheapest petrol stations around you (Germany) | A free Tankerkoenig key and a place |
| **Travel time** | There and back between two addresses, red when a jam makes it longer | A free TomTom or HERE key |
| **Recipe** | A recipe with its picture - Chefkoch (German) or TheMealDB (English) | Nothing |
| **Artworks** | A painting, drawing or print from a museum at each *photo* rotation | Switch the mode under Auto Rotate |

Pictures of all of them: [Showcase](Showcase).

## A page for a time of day (schedules with pages)

The 06:30 schedule always shows the fuel prices while the hourly one shows the Agenda? Under each schedule card you can **tick the pages it should draw**. When two schedules overlap, the one with the *smaller number* wins, and no display replaces another within a minimum time (15 minutes by default). A live **timeline** window shows what will happen - before you save.

<img src="images/schedule-timeline-day.png" width="560" alt="The timeline window">

Details and the rules: [Schedules in depth](Schedules-in-Depth).

<details>
<summary><b>Fact of the day with your own facts</b></summary>

Type them into the box under the tick box, one per line, and press **Save facts**:

```
Honey almost never spoils.
Animals|An octopus has three hearts.
Space|A day on Venus is longer than its year.|Which way does Venus spin compared with Earth?
```

A line is `Fact`, `Topic|Fact` or `Topic|Fact|Question`. Up to 64 facts. They go round in your order, one per day. An empty box brings back the built-in facts.

</details>

<details>
<summary><b>Keys: where do I get them, and are they safe?</b></summary>

| Key | Where | Free? |
|---|---|---|
| Tankerkoenig (fuel prices) | creativecommons.tankerkoenig.de | yes |
| TomTom or HERE (travel time) | developer.tomtom.com, developer.here.com | free tiers |
| Twelve Data, Alpha Vantage (markets, optional) | twelvedata.com, alphavantage.co | free tiers |

You paste the key into the page once. It is stored on the frame and **never shown again**; a **Remove** button deletes it. A normal settings export leaves keys out. See [Security and privacy](Security-and-Privacy).

</details>

<details>
<summary><b>A page does not come up</b></summary>

- Is it ticked under *Information screens*? Has the schedule fired yet?
- Pages with online data need the network at that moment. If it is away, the page says so; the next turn tries again.
- The frame's clock was never set? Then the *Updated ...* note is missing - connect it once to your network so it gets the time.
- More in [Troubleshooting and FAQ](Troubleshooting-and-FAQ).

</details>

<details>
<summary><b>Things that are not included</b></summary>

Pages redraw only when the schedule fires (no live clock). Fuel prices are Germany only. Markets are daily data for a glance, not live quotes. No Google/Microsoft sign-in for calendars, no writing back to a calendar.

</details>

---

**You made it.** Next: [Everyday use](Everyday-Use) · [Colour profiles and the editor](Colour-Profiles-and-Editor) · [Home](Home)
