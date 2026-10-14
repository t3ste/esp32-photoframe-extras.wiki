# Step 2 - Install the firmware

*[1 What you need](Step-1-What-You-Need) → **2 Install** → [3 WiFi](Step-3-Connect-to-WiFi)*

You put the new software on the frame **from your browser**. Nothing to install on your computer.

## The short way (web flasher)

1. Open the **web flasher**: **[t3ste.github.io/esp32-photoframe-extras](https://t3ste.github.io/esp32-photoframe-extras/)** and go to the *Flash* section. Use **Chrome, Edge or Opera**.
2. **Connect the frame to your computer** with the USB cable.
3. **Choose the version** (*Stable*, or *Pre-release* when one is offered) and **your board** (the names are in [Step 1](Step-1-What-You-Need)).
4. Click **⚡ Install firmware** and choose the frame's port in the window that opens (it appears as a *USB serial* or *USB JTAG* device).
5. **Wait** until the progress bar is full and the page says it is done (about a minute). Do not unplug the cable.
6. The frame **restarts** by itself and starts its own WiFi network, `PhotoFrame-XXXX`. Continue with [Step 3: Connect to WiFi](Step-3-Connect-to-WiFi).

> **Your settings are kept.** The flasher writes the firmware part by part, so WiFi and settings stay - unless you tick **Erase device**. Tick it only for a completely fresh start.

### The flasher does not see the frame?

- Try another **USB cable** (it must carry data) and another **USB port**.
- Put the frame in **download mode**: *hold the BOOT button and press PWR (or the reset button), then let go*. The exact buttons depend on the board; on the Waveshare PhotoPainter it is BOOT + PWR.
- On Windows a missing USB driver for the frame's chip can be the reason.
- Close other programs that use the serial port (a serial monitor, the Arduino IDE).

More: [Troubleshooting and FAQ](Troubleshooting-and-FAQ).

## Updating later

Once the firmware is on the frame you do **not** need the cable again: the web page of the frame has a **Firmware Update (OTA)** card with **Check** and **Install** buttons - see [Everyday use](Everyday-Use#updating).

<details>
<summary><b>The manual way (command line)</b> - only if you prefer it or the web flasher does not work</summary>

1. Download the file for your board from the **[Releases](https://github.com/t3ste/esp32-photoframe-extras/releases)** page: `photoframe-firmware-<board>-merged.bin`.
2. Install `esptool` (`pip install esptool`) and run:

```bash
# ESP32-S3 boards (everything except the M5Paper)
esptool.py --chip esp32s3 --port <your port> --baud 921600 write_flash 0x0 photoframe-firmware-<board>-merged.bin

# M5Stack M5Paper (ESP32)
esptool.py --chip esp32 --port <your port> --baud 921600 write_flash 0x0 photoframe-firmware-m5stack_m5paper_v11-merged.bin
```

> ⚠️ This one-line flash **erases WiFi and all settings** (it is one block from address 0). Use the web flasher to keep them.

The port is `COM3` (or similar) on Windows, `/dev/ttyUSB0` or `/dev/ttyACM0` on Linux, `/dev/cu.usbserial-*` on macOS.

</details>

<details>
<summary><b>Which release should I take - stable or pre-release?</b></summary>

- **Stable releases** are the ones to use.
- A **pre-release** (its name ends in `-rc1`, `-rc2` ...) is a version that is nearly finished but has not been run on every kind of frame yet - for example a new feature that was only tested in a short session. Take a pre-release if you want the newest features and are willing to report what you see.
- The frame can follow either channel: the **Firmware Update (OTA)** card on its web page has a *Release channel* switch (*Stable* or *Include pre-releases*; it needs the `ota-channel` option, which the full build has).

</details>

<details>
<summary><b>I built the firmware myself</b></summary>

A frame built from source asks the **base project** for updates by default, and installing such an update would replace the extended edition. Build with `--ota-repo t3ste/esp32-photoframe-extras` or switch the automatic update check off. See [Building from source](Building-from-Source).

</details>

---

**Next → [Step 3: Connect to WiFi](Step-3-Connect-to-WiFi)** · [Back: What you need](Step-1-What-You-Need) · [Problems?](Troubleshooting-and-FAQ)
