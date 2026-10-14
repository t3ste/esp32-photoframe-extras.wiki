# Showcase

Every page the frame can draw. The pictures come from the firmware's own drawing code, run on a PC at 800 × 480 pixels (the Waveshare PhotoPainter 7.3"), with **made-up data** and a fixed day (Wednesday, 30 September 2026). They are not photos of a panel: on the real e-paper the colours are calmer and made of dots of the panel's inks. Other boards have other sizes (480 × 800 portrait, 960 × 540, 1200 × 1600, 1872 × 1404) and every page is laid out again for each of them.

## The calendar

The Agenda draws your calendars (and, optionally, a ToDo list) on the schedule you set.

| 7-day grid, template A | 7-day grid, template B |
|---|---|
| <img src="images/agenda-grid-a-weather-right.png" width="420"> | <img src="images/agenda-grid-b.png" width="420"> |
| Today across the top, six more days in two columns, the forecast right-aligned in every day header (*Right-align forecast*). A row that does not fit ends in `+3 more`. | Today in a double-height cell, so it shows more events. |

| Forecast centred (the default) | Temperature and humidity in the header bar |
|---|---|
| <img src="images/agenda-grid-a.png" width="420"> | <img src="images/agenda-grid-a-climate.png" width="420"> |
| The same grid with the forecast centred on the divider line. | With a climate sensor the room's temperature and humidity sit at the right of the top bar ([Climate](Climate-and-Battery)). |

| List of days, priority order | The same week, other priority |
|---|---|
| <img src="images/agenda-list-3days.png" width="420"> | <img src="images/agenda-list-3days-priority.png" width="420"> |
| Calendar A (household) first, then B (work) ... what does not fit is counted in `+8 more` - the *least important* entries go first. | With priority `D,E,B,A,C` (school and chores first) the household entries are the ones left to `+8 more`. |

| Shift pattern marked | ToDo and calendar |
|---|---|
| <img src="images/agenda-list-3days-marked.png" width="420"> | <img src="images/agenda-todo-calendar.png" width="420"> |
| "2-2-3" highlights every other stretch of days (here in yellow). | The ToDo list above the calendar - or side by side on a wide panel. |

More: [The Calendar view in depth](Calendar-and-Agenda-in-Depth) · colours: [Colour profiles and the editor](Colour-Profiles-and-Editor)

## Information pages

These take turns with the Agenda on its schedule ([Information pages](Step-6-Information-Pages)).

| | |
|---|---|
| <img src="images/info-weather.png" width="420"><br>**Weather** - today big, four days ahead | <img src="images/info-chore-wheel.png" width="420"><br>**Chore wheel** - whose turn it is this week |
| <img src="images/info-fact.png" width="420"><br>**Fact of the day** - built in (English, German) or your own list | <img src="images/info-fact-de.png" width="420"><br>...also with real umlauts and ß |
| <img src="images/info-exchange-rates.png" width="420"><br>**Exchange rates** - ECB reference rates with a 30-day line | <img src="images/info-markets.png" width="420"><br>**Markets** - stocks, ETFs, indices, crypto, currency pairs |
| <img src="images/info-fuel-prices.png" width="420"><br>**Fuel prices** - the cheapest stations around you (Germany) | <img src="images/info-fuel-route.png" width="420"><br>...with the travel time there and back |
| <img src="images/info-recipe.png" width="420"><br>**Recipe** - with its picture, in the biggest text that fits | <img src="images/info-recipe-portrait.png" width="260"><br>...also in portrait |

## Overlays on photos

The frame can draw the weather, headlines, a caption, a low-battery warning and the room climate **on a photo** just before it shows it ([Overlays on photos](Photo-Overlays)).

<img src="images/overlay-overview.png" width="760" alt="The same photo with no overlay, a weather bar, a headlines bar, both, a caption and an inverted bar">

| Weather + headlines | Low-battery badge | Climate badges | Combined |
|---|---|---|---|
| <img src="images/overlay-weather-headlines.png" width="190"> | <img src="images/overlay-battery-badge.png" width="190"> | <img src="images/overlay-climate-good.png" width="190"> | <img src="images/overlay-weather-climate-caption.png" width="190"> |

*Drawn by the frame's own overlay code with made-up texts; the photo is dithered to the six inks.*

## Photos and art

| | | |
|---|---|---|
| <img src="images/palette-0-original.jpg" width="260"><br>The original | <img src="images/palette-3-measured-device.png" width="260"><br>On the panel, with the measured palette | <img src="images/artworks-caption.png" width="260"><br>Artworks mode: picture and a small caption |

More: [Image quality and colours](Image-Quality-and-Colours)

## Hardware features (Waveshare PhotoPainter)

| Alarm clock | Chimes |
|---|---|
| <img src="images/web-settings-alarm-clock.png" width="420"> | <img src="images/web-settings-chimes.png" width="420"> |
| Wake from deep sleep, ring, stop with a key or a spoken word ([Alarm clock](Alarm-Clock)). | Short beeps for events, with quiet hours ([Chimes](Chimes)). |

| Climate history | Battery history |
|---|---|
| <img src="images/web-climate-history.png" width="420"> | <img src="images/battery-history.png" width="420"> |
| Temperature and humidity over time, coloured by category. | The battery level and the days left ([Climate and battery](Climate-and-Battery)). |

More: [Board features](Board-Waveshare-and-Compatible).

## The web page on the frame

<img src="images/web-ui-upload.png" width="760" alt="Upload with crop, preview and tone curve, and the settings tabs">

Drag-and-drop upload with a live preview of how the panel will show the photo, a tone curve, processing presets, the gallery and every setting - served by the frame itself.

## Tools for the setup

| Colour profile editor | Schedule timeline |
|---|---|
| <img src="images/profile-editor.png" width="420"> | <img src="images/schedule-timeline-day.png" width="420"> |
| Design the colours of the calendar and see the real picture before the frame draws it. | A floating window shows what the frame will do with the schedules you are editing - live, before you save. |

---

**Next:** [Why this frame?](Why-This-Frame) · [Feature catalog](Feature-Catalog) · [Start here](Start-Here) · [Home](Home)
