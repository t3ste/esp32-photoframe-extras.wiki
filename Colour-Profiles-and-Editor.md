# Colour profiles and the editor

The Calendar view takes its colours from a **colour profile**. This page explains what a profile contains and how to design one with the **colour profile editor**.

<img src="images/profile-editor.png" width="760" alt="The colour profile editor">

## What a colour profile is

A small file (JSON) with:

- **Sixteen colours:** text and background of the *top bar*, the *day header*, the *day area*, and of the five calendars (A-E): each calendar has a text colour and a background colour.
- **Two optional colours:** the background of the **weather icon box** on a normal day and on a *marked* day.
- **A target:** *Spectra 6 colour*, or *monochrome* (the frame then draws black and white only).
- **The highlight colour** of the shift pattern (or none).
- **Six switches** that change how the header and marked days look.

Up to **three** profiles can be stored on the frame (slots 1-3); one is in use. Select it under *Settings → Agenda → Calendar color profile*. Without a stored profile the frame uses the one built into the firmware.

Each colour is **one of the six inks** (`black`, `white`, `red`, `yellow`, `blue`, `green`) or a `#rrggbb` value. A colour that is *not* one of the six is **dithered** by the panel and can turn into visual noise - so use the six inks for text.

## Open the editor

- On the frame: **Settings → Agenda → Calendar Color Profiles → Open Color Profile Editor** (or `http://<frame>/profile-editor.html`).
- Without a frame: the page is one file and works from a download - then it can export and import files.

## The preview is the frame's picture

The preview is **not a look-alike**. It is drawn by a copy of the frame's own drawing code: the same bitmap font, the same weather icons, the same cells, dashes, truncation and "+3 more". It is tested against the real drawing code (40 pictures: five panel sizes, grid A and B, marked days, priorities, four profiles - identical to the pixel) and was compared with the picture of a real frame: edges, header bars, marked days, text rows and all seven day labels were identical.

**What it does not draw:** the *list* layout (grid A and B are drawn).

## Using the editor

| Area | What you do |
|---|---|
| **Under the picture** | Choose *Grid A / B*, the *panel size* (7.3", portrait, 960 × 540, 13.3" ...), the *zoom*, **Save picture** (PNG), and switch *marked days* on and off to see the highlight |
| **Colors** | A table: one row per element, *normal day* on the left and *marked day* on the right. Click a colour to pick one of the six inks (or any other). Marked-day colours are worked out for you; where a switch changes the colour you set, the table shows what is **shown** instead |
| **Header and highlight options** | The six switches, each explained; one that has no effect with the current settings is greyed out |
| **Sample content** | The date, language, week numbers, how times show, the order, the weather and the **events** you see in the preview - change, add or remove them. **Match my frame's settings** reads layout, weather, language, order, priority and calendar names from the frame. Not part of the profile |
| **Profile** | Start from *Normal*, *Inverted* or *Frame default*; **Save as...** (in this browser), **Revert**, **Export / Import** (JSON), **Load from frame** and **Send to frame** (with the slot names; the one in use is marked) |

> **Tip:** switch on a few *marked days* first. The most surprising colours of a profile are on marked days.

## The six switches

| Switch | What it does |
|---|---|
| Header follows the day area (monochrome) | The day header uses the day area's colours instead of inverted (monochrome panels) |
| Header follows the day area (Spectra 6) | The day header takes the day area's colours; on a marked day the highlight colour |
| Marked header: automatic high-contrast text | Black or white text on the highlight colour, whichever reads better |
| Only highlight the header of marked days | Marked days get a highlighted header; the day area keeps its colour |
| Dotted line between day and weather | A dotted line fills the space in the day header |
| Day header without gaps | The whole header bar is filled; off: dashes on the page background |

<details>
<summary><b>Monochrome panels</b></summary>

On a monochrome target (or a grey-level board) the frame draws black and white only. The profile's colours are **kept but ignored**, and the editor's table shows what is actually drawn. The weather icon box then gets the colour opposite to its header.

</details>

<details>
<summary><b>The three examples in the demo package</b></summary>

The project's demo package has three profiles you can import into the slots: a black-and-white one, a yellow-highlight one and a blue-highlight one. They are the same files the editor tests use.

</details>

<details>
<summary><b>For the curious: how the editor stays exact</b></summary>

The editor page is one standalone file. The copy of the drawing code inside it is written by a script (`scripts/sync_profile_editor.py`) from the tested module, a unit test fails when the page is out of date, and a second test draws with the copy inside the page. The reference pictures come from the frame's real drawing code running on a PC (the same program that produces the pictures in this wiki). The page grew by 14 KB compressed.

</details>

---

**Next:** [Build options and editions](Build-Options-and-Editions) · [Showcase](Showcase)
