# ESP32 PhotoFrame

### The e-paper frame that shows more than photos: your week, the weather, the news you care about, a painting a day - and then goes back to sleep for months.

<table>
<tr>
<td><a href="Showcase"><img src="images/agenda-grid-a-weather-right.png" width="360" alt="A 7-day calendar on the frame, today across the top and the forecast on the right"></a></td>
<td><a href="Showcase"><img src="images/info-weather.png" width="360" alt="The weather page"></a></td>
</tr>
<tr>
<td><a href="Showcase"><img src="images/info-chore-wheel.png" width="360" alt="The chore wheel page"></a></td>
<td><a href="Showcase"><img src="images/info-markets.png" width="360" alt="The markets page"></a></td>
</tr>
</table>

*Drawn by the firmware's own code with made-up sample data. On the real e-paper panel the colours are calmer and made of tiny dots of six inks - like print on paper.*

---

## Why you will like it

| | |
|---|---|
| 🖼️ **Photos that look like photos** | The frame knows the *real* colours of its panel (measured, not theoretical), so skin, sky and shadows are not washed out. [See the difference](Image-Quality-and-Colours) |
| 🗓️ **A wall calendar that updates itself** | Up to five calendars (family, work, school ...) in one 7-day view, with the weather on each day. Works with any calendar that offers an ICS or webcal link (Google, Nextcloud and many more) and with your own CalDAV home server |
| 🔋 **Weeks to months on a battery** | The frame sleeps almost all the time (about 10 µA) and wakes only when something is due. No glowing screen, no clutter |
| 📰 **Pages for what matters to you** | Weather, chore wheel, fact of the day, exchange rates, markets, cheapest petrol, travel time, a recipe, a painting from a museum |
| 🔒 **Yours alone** | No account with anyone, no cloud service of ours, no app you must use. The frame talks to your calendar and to public data sources directly; keys are stored write-only on the frame |
| 🏠 **Plays well with a smart home** | A complete REST API and a Home Assistant integration; a web page on the frame itself runs it all |

**Free and open source** (MIT). Runs on eight e-paper boards from Waveshare, Seeed Studio and M5Stack.

---

## Where do you want to go?

<table>
<tr>
<th width="33%">🚀 I just want it to work</th>
<th width="33%">🔧 I want to understand it</th>
<th width="33%">🎯 Convince me / show me</th>
</tr>
<tr>
<td valign="top">

**[Start here](Start-Here)** - from the box to your first picture, step by step, with pictures.

1. [What you need](Step-1-What-You-Need)
2. [Install the firmware](Step-2-Install-the-Firmware)
3. [Connect to WiFi](Step-3-Connect-to-WiFi)
4. [Show your first photo](Step-4-Your-First-Photo)
5. [Show your calendar](Step-5-Show-Your-Calendar)
6. [Add information pages](Step-6-Information-Pages)

[Everyday use](Everyday-Use) · [Problems?](Troubleshooting-and-FAQ)

</td>
<td valign="top">

**[How it works](How-It-Works)** - the technical background, explained for people who use the frame (no source code needed).

- [Power and sleep](Power-and-Sleep)
- [Image quality and colours](Image-Quality-and-Colours)
- [Overlays on photos](Photo-Overlays)
- [The Calendar view in depth](Calendar-and-Agenda-in-Depth)
- [Schedules in depth](Schedules-in-Depth)
- [Colour profiles and the editor](Colour-Profiles-and-Editor)
- [Build options and editions](Build-Options-and-Editions) · [Feature catalog](Feature-Catalog)
- [Board features: alarm clock, climate, chimes](Board-Waveshare-and-Compatible)
- [The HTTP API](The-HTTP-API-at-a-Glance)
- [Security and privacy](Security-and-Privacy)

</td>
<td valign="top">

**[Why this frame?](Why-This-Frame)** - who it is for and what it can do for you.

**[Showcase](Showcase)** - every page it can draw, with pictures.

**[Feature catalog](Feature-Catalog)** - every option on one page: what it adds, what it needs.

**[Board features](Board-Waveshare-and-Compatible)** - alarm clock with a spoken stop word, chimes and climate on the Waveshare PhotoPainter.

**[Honest status and limits](Known-Limits-and-Status)** - what is tested, what is not.

**[Glossary](Glossary)** - the words, in plain language.

</td>
</tr>
</table>

---

<details>
<summary><b>What is this project, exactly?</b> (short version of the long story)</summary>

The project is a **firmware** - the software inside the frame. It replaces the stock software of an ESP32-based e-paper frame and adds a web page you open in your browser, a programming interface, and many optional features.

- **Upstream:** [aitjcize/esp32-photoframe](https://github.com/aitjcize/esp32-photoframe) - the project this started from.
- **Base fork:** [t3stier/esp32-photoframe-rebuild](https://github.com/t3stier/esp32-photoframe-rebuild) - upstream's firmware plus fixes and switchable options.
- **Extended edition (this wiki):** [t3ste/esp32-photoframe-extras](https://github.com/t3ste/esp32-photoframe-extras) - everything above plus calendars from home servers, the information pages, artworks and more. Releases and the web flasher live here.

More: [Build options and editions](Build-Options-and-Editions).

</details>

<details>
<summary><b>Is it ready for me? (an honest note)</b></summary>

It is a hobby-scale project. The extended edition has been **flashed and used on one board** (Waveshare PhotoPainter 7.3"); the other boards are compiled and tested on a PC, but not all flashed. The firmware says so in its release notes, and a release for an untested board is published as a pre-release. Details: [Honest status and limits](Known-Limits-and-Status).

</details>
