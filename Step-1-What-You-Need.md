# Step 1 - What you need

*[Start here](Start-Here) → **1 What you need** → [2 Install](Step-2-Install-the-Firmware)*

## The checklist

- [ ] **A supported frame** (table below)
- [ ] **A USB cable that carries data**, not only power. Many cables that come with lamps or power banks are charge-only and the computer will not see the frame
- [ ] **A computer** with **Chrome, Edge or Opera** (the browsers that can talk to a USB device). Firefox and Safari cannot flash
- [ ] **A 2.4 GHz WiFi network** (the frame cannot use 5 GHz) and its password
- [ ] **A memory card** (microSD, formatted **FAT32**) for the boards that store photos on a card
- [ ] Optional: a **lithium battery** for the boards that take one

## Which frame?

| Board | Display | Photos are stored on |
|---|---|---|
| **Waveshare PhotoPainter** (`waveshare_photopainter_73`) | 7.3", 6 colours | memory card |
| Seeed Studio XIAO EE04 (`seeedstudio_xiao_ee04`) | 7.3", 6 colours | internal flash |
| Seeed Studio reTerminal E1002 (`seeedstudio_reterminal_e1002`) | 7.3", 6 colours | memory card + internal flash |
| Seeed Studio XIAO EE02 (`seeedstudio_xiao_ee02`) | 13.3", 6 colours | internal flash |
| Seeed Studio reTerminal E1004 (`seeedstudio_reterminal_e1004`) | 13.3", 6 colours | memory card + internal flash |
| Seeed Studio XIAO EE03 (`seeedstudio_xiao_ee03`) | 10.3", 16 grey levels | internal flash |
| Seeed Studio reTerminal E1003 (`seeedstudio_reterminal_e1003`) | 10.3", 16 grey levels | memory card + internal flash |
| M5Stack M5Paper v1.0/v1.1 (`m5stack_m5paper_v11`) | 4.7", 16 grey levels | memory card |

> **Easiest start:** the **Waveshare PhotoPainter 7.3"**. It is the board the extended edition has been flashed and used on, with every option.
> The others are built and tested on a computer, but not all of them have been flashed - see [Honest status and limits](Known-Limits-and-Status). If you try one, a short report helps everyone.

<details>
<summary><b>Grey-level or colour - which should I choose?</b></summary>

- **6-colour** panels show photos in colour (six inks: black, white, red, yellow, blue, green, mixed by tiny dots) and the calendar in colour.
- **16-grey-level** panels show black-and-white photos with soft greys; calendar colours become shades of grey.
- Bigger panels show more at once (more days, more events) but the picture takes a little longer to refresh and the frame costs more.

</details>

<details>
<summary><b>M5Paper is special</b></summary>

The M5Paper uses the original ESP32 chip, not the ESP32-S3 of the other boards, so it needs its own firmware file. The web flasher picks the right one when you choose the board. The touchscreen is not used.

</details>

<details>
<summary><b>Power: battery or USB?</b></summary>

- **Battery only** gives the longest time between charges (deep sleep, about 10 µA).
- **USB power** keeps the frame awake (on most boards when a computer is connected; some boards also notice a charger), so the web page is always reachable - good for a frame on a shelf that you update often.
- On the Waveshare PhotoPainter, do **not** connect USB *and* a battery at the same time for everyday use: it can cause unexplained restarts (a known issue of that board's power chip). Use one or the other.

More: [Power and sleep](Power-and-Sleep).

</details>

---

**Next → [Step 2: Install the firmware](Step-2-Install-the-Firmware)** · [Start here](Start-Here) · [Problems?](Troubleshooting-and-FAQ)
