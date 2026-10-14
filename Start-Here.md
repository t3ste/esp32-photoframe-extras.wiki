# Start here

**New to this? You are in the right place.** This page tells you what you are about to do, in plain words. Each step has its own page with pictures.

## What is this, in plain words?

Your e-paper frame is a screen that looks like paper. It keeps its picture **without any power** and only needs energy when the picture changes. Out of the box it shows photos from a memory card.

This project replaces the frame's software (its **firmware**) with a better one. After that you can:

- show your photos with much better colours,
- put your **calendar**, the **weather** and other **information pages** on the wall,
- control everything from a **web page** that the frame serves itself - on your phone or computer, at home.

You do **not** need to program anything. You do need to be able to plug in a USB cable and click buttons in a browser.

## The way from the box to your first picture

```mermaid
flowchart LR
  A["1. Get the frame<br/>and a USB cable"] --> B["2. Install the firmware<br/>(from your browser)"]
  B --> C["3. Connect it<br/>to your WiFi"]
  C --> D["4. Show<br/>your first photo"]
  D --> E["5. Show your<br/>calendar"]
  E --> F["6. Add information<br/>pages"]
  style D fill:#d6f5d6,stroke:#2a7a2a
```

| Step | What you do | Page |
|---|---|---|
| **1** | Check that your frame is supported and gather what you need | [What you need](Step-1-What-You-Need) |
| **2** | Put the new software on the frame | [Install the firmware](Step-2-Install-the-Firmware) |
| **3** | Tell the frame your WiFi name and password | [Connect to WiFi](Step-3-Connect-to-WiFi) |
| **4** | Open the frame's web page and show a photo - **this is the first win** | [Your first photo](Step-4-Your-First-Photo) |
| **5** | Add a calendar address - the frame draws your week | [Show your calendar](Step-5-Show-Your-Calendar) |
| **6** | Switch on weather, chores, facts, ... and let them take turns | [Information pages](Step-6-Information-Pages) |

Steps 1-4 are all you need for a photo frame. Steps 5 and 6 are the "more than photos" part - do them whenever you like.

## Want to see it before you set anything up?

The project ships a **demo package**: a ready-made settings file with invented calendars, a to-do list and sample photos. Import it and the frame shows a full calendar week right away - then change things one by one. See [Step 5](Step-5-Show-Your-Calendar#try-the-demo-package-first).

## Good to know before you start

<details>
<summary><b>The frame sleeps - and that is on purpose</b></summary>

To save the battery, the frame sleeps most of the time. While it sleeps its **web page is not reachable**. Press the **wake button** (which one depends on the board - see [Everyday use](Everyday-Use#the-buttons)) and wait a few seconds; the page works while the frame is awake. A frame on USB power (a PC, or on some boards any charger) stays awake by itself. More: [Power and sleep](Power-and-Sleep).

</details>

<details>
<summary><b>Will I lose my photos or settings?</b></summary>

Installing through the **web flasher** keeps your WiFi and settings unless you tick *Erase device*. Photos on the memory card are never touched by a flash. Still: export your settings first (Settings > Maintenance > Config Backup) if you already use the frame - see [Everyday use](Everyday-Use#backup-your-settings).

</details>

<details>
<summary><b>Which edition am I installing?</b></summary>

This wiki describes the **extended edition**, which has everything (calendars from home servers, the information pages, artworks, ...). Its releases and web flasher are at [t3ste/esp32-photoframe-extras](https://github.com/t3ste/esp32-photoframe-extras). It is a hobby-scale project that has been flashed and used on one board; read [Honest status and limits](Known-Limits-and-Status) and [Build options and editions](Build-Options-and-Editions) if you want to know more.

</details>

<details>
<summary><b>I am the technical type and want the background first</b></summary>

Go to [How it works](How-It-Works). Everything there is written for people who use the frame, not for people who read source code.

</details>

---

**Ready? → [Step 1: What you need](Step-1-What-You-Need)** · [Home](Home) · [Problems?](Troubleshooting-and-FAQ)
