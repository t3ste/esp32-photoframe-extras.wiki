# Contributing and support

## Get help

1. Read [Troubleshooting and FAQ](Troubleshooting-and-FAQ).
2. Switch on the **debug log** (*Settings → Maintenance → Debug Logging*), reproduce the problem, download the log.
3. Open an issue in **[t3ste/esp32-photoframe-extras](https://github.com/t3ste/esp32-photoframe-extras/issues)** and say:
   - **what you see** and what you expected,
   - **which board** and **which firmware version** (the *Firmware Update (OTA)* card shows the current version; so does `GET /api/system-info`),
   - the **relevant part of the log**.

> 🔒 **Before you share a log or a screenshot, look at it.** The log never contains your keys or logins, but it can contain addresses, names or calendar titles. Remove what is private.

## Tell us that it works

A report that a board works is as useful as a bug report. Use the **Hardware test report** issue template and say which board, which version and what you ran.

## Contribute

- **Code:** the repository has a handover guide (`docs/MAINTAINING.md`): the rules, how the options are fenced, how to run the checks, how releases are made. The main rule: **with every option off the build must equal upstream**, and a proof script checks it.
- **Documentation and translations:** pull requests welcome.
- **Bugs that are not specific to this project** belong upstream: [aitjcize/esp32-photoframe](https://github.com/aitjcize/esp32-photoframe).

## Where things live

| | |
|---|---|
| Extended edition (releases, web flasher) | [t3ste/esp32-photoframe-extras](https://github.com/t3ste/esp32-photoframe-extras) |
| Base fork | [t3stier/esp32-photoframe-rebuild](https://github.com/t3stier/esp32-photoframe-rebuild) |
| Upstream | [aitjcize/esp32-photoframe](https://github.com/aitjcize/esp32-photoframe) |
| Companion app, image server, Home Assistant integration | [esp32-photoframe-app](https://github.com/aitjcize/esp32-photoframe-app), [esp32-photoframe-server](https://github.com/aitjcize/esp32-photoframe-server), [ha-esp32-photoframe](https://github.com/aitjcize/ha-esp32-photoframe) |

## Credits

The people, services and projects this firmware uses - upstream, Waveshare, Seeed Studio, M5Stack, the museums (Rijksmuseum, SMK, Smithsonian American Art Museum), the data services, the libraries, Claude Code and more - are listed on **[Credits and sources](Credits-and-Sources)**.

---

[Home](Home) · [Credits and sources](Credits-and-Sources) · [Build options and editions](Build-Options-and-Editions)
