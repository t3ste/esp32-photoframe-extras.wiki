# Troubleshooting and FAQ

Find your symptom, try the fix. If it is not here, switch on the debug log (*Settings → Maintenance → Debug Logging*) and open an issue - say **what you see**, **which board** and **which version**, and leave out private data (the log never contains keys or logins, but check addresses and names before you share it).

## Installing and connecting

| You see | Probably | What to do |
|---|---|---|
| The flasher does not list the frame | A charge-only cable, a missing driver, or the frame is not in download mode | Another USB **data** cable and port; hold **BOOT** and press **PWR/reset**, then try again; close programs that use the port |
| "Web Serial not available" | Firefox or Safari | Use **Chrome, Edge or Opera** |
| The frame does not join my WiFi | 5 GHz network, wrong password, a guest network | The frame needs **2.4 GHz**; re-enter the password; use the main network. A rejected password sends the frame back to the setup network `PhotoFrame - XXXXXX` |
| I cannot find the frame in my network | Name resolution or a different network | Use the IP address from your router's device list; phone and frame must be on the **same** network |
| I flashed and lost my settings | You ticked *Erase device*, or flashed the merged file by hand | Use the web flasher without *Erase device*; restore a config backup |
| After flashing the old version is still there | A frame that was updated over the air remembers which of its two firmware slots to boot | Erase the small OTA-data area and flash again: `esptool.py --chip esp32s3 erase_region 0xf000 0x2000` (settings and photos stay) |

## The web page

| You see | Probably | What to do |
|---|---|---|
| The page does not open | The frame is **asleep** (battery) | Press the **wake** button, wait a few seconds |
| It opened, then stopped | The frame went back to sleep | Wake it again; turn deep sleep off if it should stay reachable |
| A password prompt I did not set | Someone set a device password | Enter it (any user name). If forgotten, it can only be cleared over USB by erasing the settings |
| Upload fails | The file is not a valid image, or the card is full / unreadable | Another file; check the card (FAT32); look at the log |
| "Duplicate" on upload | Duplicate detection (extended edition) | *Upload anyway*, or change it under *Settings → Maintenance → Duplicate Images* |

## Pictures and the display

| You see | Probably | What to do |
|---|---|---|
| Colours look dull / grainy | Normal for e-paper: six inks mixed by dots | Try a processing preset; calibrate in the **Palette** tab; see [Image quality and colours](Image-Quality-and-Colours) |
| The screen flashes for several seconds | A normal full refresh | Nothing - the picture then stays without power |
| Shadows of an old picture | An e-paper property | Use **Clear** once, or change the picture again |
| Nothing changes at the set time | The frame is not asleep/awake as you think, or the schedule is wrong | Check the schedule format; check the time zone; look at the timeline ([Schedules in depth](Schedules-in-Depth)) |
| The frame restarts on its own (Waveshare) | USB and battery connected at the same time (known board issue) | Use USB **or** battery, not both |

## The calendar

| You see | Probably | What to do |
|---|---|---|
| The calendar is empty | No address saved, or the schedule has not fired | Check **Settings → Agenda**; test with `*/5 * *` |
| An event is missing | Further ahead than the view; or a repeat the frame cannot judge | Check the layout; see [Calendar in depth](Calendar-and-Agenda-in-Depth) |
| A calendar with a password stays empty | Wrong login, or an unencoded `@` `:` `/` | Write special characters as codes (`@` → `%40`); the log says `refused the login (HTTP 401)` |
| `REPORT returned HTTP 404/405` in the log | Not the address of a calendar (CalDAV) | Use the calendar's own address, not the server's start page |
| A day is an hour off in summer or winter | The time zone is wrong | *Settings → General* → time zone |
| The weather is missing on the day headers | No weather place | *Settings → Overlays → Weather location* |

## Information pages

| You see | Probably | What to do |
|---|---|---|
| "No network" / "service did not answer" | No WiFi at that wake, or the service is down | Wait for the next turn |
| Markets row says `n/a` | No source knows the symbol | Check the spelling (the way Yahoo writes it); indices and futures need Yahoo |
| Prices in **blue** | The newest fetch failed; these are the last known | Check the network and keys |
| Fuel page: "no key" / "no place" | Key or weather place missing | Enter them (Fuel section, Overlays tab) |
| A page never comes up | Not ticked, or the schedule has not fired | Tick it under *Information screens*; check the schedule |
| No *Updated ...* note | The frame's clock was never set | Connect it to your network once |

## FAQ

<details>
<summary><b>How long does the battery last?</b></summary>

With deep sleep (the default) the frame draws about 10 µA while sleeping - weeks to months, depending on how often it wakes and draws. Always-on (deep sleep off) draws tens of milliamps: days to weeks. See [Power and sleep](Power-and-Sleep).

</details>

<details>
<summary><b>Can it show a live clock?</b></summary>

No. E-paper refreshes slowly and a colour panel should not be refreshed more than every 3 minutes. Pages redraw when their schedule fires.

</details>

<details>
<summary><b>Does my calendar go to a cloud?</b></summary>

No. The frame fetches the calendar directly from the address you give it, in your home network or from the calendar's own server. Nothing goes through a service of this project. See [Security and privacy](Security-and-Privacy).

</details>

<details>
<summary><b>Can I use it with Home Assistant?</b></summary>

Yes: there is a Home Assistant integration, and the frame has a complete REST API. For Home Assistant, turn deep sleep off or use *keep alive* ([The HTTP API](The-HTTP-API-at-a-Glance)).

</details>

<details>
<summary><b>Can I send photos from my phone?</b></summary>

Yes: with the Telegram option you send a photo to the frame's bot; the ESP Frame app and the web page work too.

</details>

<details>
<summary><b>I only have a 16-grey-level panel. Do I get the colour pages?</b></summary>

The pages are drawn, but without colour: black, white and greys.

</details>

<details>
<summary><b>Where do I report a problem or say that my board works?</b></summary>

[Issues of the extended edition](https://github.com/t3ste/esp32-photoframe-extras/issues) - there is a *Hardware test report* template, also useful when everything works.

</details>

---

[Home](Home) · [Start here](Start-Here) · [Glossary](Glossary)
