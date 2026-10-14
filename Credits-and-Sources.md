# Credits and sources

This project stands on the work of many people and services. Nothing on this page is endorsed by the people named; they are named because the frame **uses** their work or data. Rights stay with their owners - check each service's own terms before you rely on it, in particular for anything beyond private use.

## The project's lineage

| Who | What |
|---|---|
| **[aitjcize/esp32-photoframe](https://github.com/aitjcize/esp32-photoframe)** and its authors | The upstream firmware, web page, measured-palette image processing and companion tools this fork is built on. MIT license |
| **Waveshare** | The ESP32-S3-PhotoPainter sample code and the e-paper drivers the PhotoPainter support grew from |
| **Seeed Studio**, **M5Stack** | The XIAO ePaper, reTerminal and M5Paper boards the firmware supports |
| **Espressif** | ESP-IDF and the components the firmware uses: `esp_jpeg`, `mdns`, `cJSON`, `libpng`, `qrcode` |
| **joltwallet/littlefs** | The LittleFS component for the internal-flash storage |
| **libical** (Eric Busboom and contributors) | The iCalendar library behind the monthly and yearly repeating events (`agenda-rrule`), used unmodified under the MPL-2.0 |
| **The companion projects** | [esp32-photoframe-app](https://github.com/aitjcize/esp32-photoframe-app), [esp32-photoframe-server](https://github.com/aitjcize/esp32-photoframe-server), [ha-esp32-photoframe](https://github.com/aitjcize/ha-esp32-photoframe), [epaper-image-convert](https://github.com/aitjcize/epaper-image-convert) |

## Made with Claude Code

Large parts of this fork - code, tests, the web page and the documentation, including this wiki - were written with **[Claude Code](https://claude.com/claude-code)**, Anthropic's AI coding assistant, working under the maintainer's direction. The maintainer decides, reviews and tests on real devices; commits written with the assistant carry a `Co-Authored-By: Claude` line. The pictures of pages and overlays in this wiki are drawn by the firmware's own code on a PC, with made-up data.

## Pictures and art

| Source | Used for |
|---|---|
| **[Rijksmuseum](https://www.rijksmuseum.nl/)** (Amsterdam) | Artworks mode: paintings, drawings and prints with a public domain mark or CC0. The example in the documentation: *Misty Sea* (1899) by Jan Toorop |
| **[SMK - Statens Museum for Kunst](https://www.smk.dk/)** (Copenhagen) | Artworks mode: works flagged public domain; titles are mostly Danish |
| **[Smithsonian American Art Museum](https://americanart.si.edu/)** (Smithsonian Open Access) | Artworks mode: works with a CC0 picture; paintings and drawings |
| **[LoremFlickr](https://loremflickr.com/)** | The default sample address of *Auto Rotate in URL mode* (random photos from Flickr). The photos belong to their photographers. When last tested (October 2026) the service answered requests that were not from a browser with a bot check, so use your own source |
| **[CATAAS - Cat as a Service](https://cataas.com/)** | The random cat photo of the demo configuration |
| **The upstream project's sample photos** | The photos in this wiki's comparison pictures and overlay examples come from the upstream project's demo images |
| **BBC News RSS** | The headlines feed of the demo configuration (the texts in this wiki's pictures are made up) |

## Data services

The information pages fetch their data directly from these services when a page is drawn. The frame never sends your calendar anywhere, and keys are stored on the frame only.

| Service | Used for |
|---|---|
| **[Open-Meteo](https://open-meteo.com/)** | Weather (the default) and the geocoding of a place name - free, no key |
| **[wttr.in](https://wttr.in/)**, **[MET Norway / yr.no](https://api.met.no/)** | Alternative weather providers |
| **[European Central Bank](https://www.ecb.europa.eu/)** | Euro reference rates (exchange-rate page) |
| **[Yahoo Finance](https://finance.yahoo.com/)** (unofficial interface), **[Twelve Data](https://twelvedata.com/)**, **[Alpha Vantage](https://www.alphavantage.co/)** | Quotes of the markets page (the last two with your own free keys) |
| **[Tankerkoenig](https://creativecommons.tankerkoenig.de/)** | Fuel prices in Germany - `tankerkoenig.de, CC BY 4.0`, shown on the page as the licence asks |
| **[TomTom](https://developer.tomtom.com/)**, **[HERE](https://developer.here.com/)** | The travel time on the fuel page (with your own free key) |
| **[Chefkoch](https://www.chefkoch.de/)**, **[TheMealDB](https://www.themealdb.com/)** | Recipes and their pictures - the page says "Source: TheMealDB" for those; recipes and pictures belong to their authors |

## Icons, fonts and libraries

| What | By |
|---|---|
| **Weather icons** | [MET Norway weathericons](https://github.com/metno/weathericons) (MIT) and a set taken over from the [InkyPi](https://github.com/fatihak/InkyPi) project's weather plugin (originally individual Flaticon creators' free-tier icons; see InkyPi's own attribution document) |
| **The 17 × 24 pixel text font** | `Font24`, the bitmap font of the Waveshare e-paper sample code |
| **Noto Sans** | The recipe page's text - SIL Open Font License 1.1 |
| **Web page** | [Vue](https://vuejs.org/), [Vuetify](https://vuetifyjs.com/), [Pinia](https://pinia.vuejs.org/), [Material Design Icons](https://pictogrammers.com/library/mdi/) (a subset), [Roboto](https://fontsource.org/fonts/roboto) |
| **Image conversion** | [epaper-image-convert](https://github.com/aitjcize/epaper-image-convert), [UPNG.js](https://github.com/photopea/UPNG.js) |
| **Testing and tooling** | GoogleTest, [Vitest](https://vitest.dev/), [Playwright](https://playwright.dev/), [ESP-IDF](https://docs.espressif.com/projects/esp-idf/) tools |

## Your rights and the licence

The firmware and web page of this project are under the **[MIT license](https://github.com/t3ste/esp32-photoframe-extras/blob/main/LICENSE)**, like upstream. Libraries and fonts keep their own licences (the repository's `docs/third_party/` folder holds the notices of libical and Noto Sans). Pictures, texts and data from the services above belong to their owners: use them for your own frame, and respect each service's terms.

---

[Home](Home) · [Contributing and support](Contributing-and-Support) · [Glossary](Glossary)
