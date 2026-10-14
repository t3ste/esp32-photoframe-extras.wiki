# Everyday use

The frame runs by itself. This page is for the few things you do now and then.

## The buttons

The buttons do different things depending on whether the frame is **asleep** or **awake** (its web page is reachable).

**When the frame is asleep:**

| Button | Waveshare PhotoPainter | XIAO EE02 / EE03 / EE04 | reTerminal E1002 | reTerminal E1003 | reTerminal E1004 | M5Paper |
|---|---|---|---|---|---|---|
| **Wake** | BOOT | Button 3 | Green button | Refresh button | Refresh button | Centre button |
| **Rotate** | KEY | Button 1 | Left button | Left button | Right button | Left button |
| **Clear** | - | Button 2 | Right button | Right button | Left button | (awake only) |

- **Wake** - wakes the frame and **keeps it awake**, with the web page on.
- **Rotate** - wakes it, shows the **next picture**, and lets it sleep again.
- **Clear** - wakes it, **clears the screen to white**, and lets it sleep again.

**When the frame is awake:** *Rotate* shows the next picture, *Clear* clears the screen.

<details>
<summary><b>Offline hotspot (optional)</b></summary>

With the `offline-hotspot` option, **holding BOOT for 3 seconds** starts the frame's own WiFi network on demand - handy when you take the frame somewhere without your home WiFi.

</details>

## Sleep, battery and the web page

- The frame sleeps most of the time to save the battery. **While it sleeps, its web page is off.** Press the wake button and wait a few seconds.
- A frame on **USB power** stays awake on many boards - see [Power and sleep](Power-and-Sleep) for what each board detects.
- If you want the frame **always reachable** (Home Assistant, a shelf frame on a charger), turn **deep sleep off** in *Settings → General*. It then draws more power (tens of milliamps) - battery life drops to days or weeks.
- The battery level is shown at the top of the web page; a **low-battery badge** on the photo is an option (`overlays`).

## Updating

1. Open the web page of the frame (awake, in your network).
2. In the **Firmware Update (OTA)** card press **Check**. If a newer version is there, press **Install** and wait for the progress bar. The frame restarts by itself.
3. Your settings and photos stay.

- The card has a **Release channel** switch: *Stable* or *Include pre-releases*.
- The frame can also check **automatically** (Settings → Power → *Enable automatic update checks*). Switch it off if you do not want that.
- ⚠️ A frame you built yourself asks the *base* project for updates unless you built it with `--ota-repo t3ste/esp32-photoframe-extras`. Installing such an update would remove the extras. See [Building from source](Building-from-Source).

## Backup your settings

1. **Settings → Maintenance → Config Backup → Export Config.**
2. Tick **Include credentials and URLs** for a backup you can fully restore from - the file then contains your calendar addresses and keys, so **keep it private**.
3. **Import Config** puts it back (it never touches the WiFi data or the frame's name).

## Set the time zone

*Settings → General*: choose your **time zone** (summer time is handled). The schedules run in that zone.

## Protect the web page with a password

*Settings → General → Advanced network settings*. Off by default. When on, the browser asks for the password (any user name works) for the page and the whole API. Other tools that talk to the frame (Home Assistant, the app) need the same password. It is plain HTTP, so it keeps casual visitors out of a shared network - nothing more. See [Security and privacy](Security-and-Privacy).

## When something odd happens

- A **debug log** can be switched on and downloaded (*Settings → Maintenance → Debug Logging*). It names what servers answered and never contains your keys or logins.
- If the frame restarted by itself, *Settings → Maintenance → Last Crash* keeps a one-line record you can copy into a bug report.
- More help: [Troubleshooting and FAQ](Troubleshooting-and-FAQ).

---

[Home](Home) · [Start here](Start-Here) · [Troubleshooting and FAQ](Troubleshooting-and-FAQ)
