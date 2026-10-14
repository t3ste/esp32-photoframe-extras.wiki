# The HTTP API at a glance

Everything the web page can do, a script can do: the frame has a complete **REST API**. This page is a map; the full reference is `docs/API.md` in the repository (every route, every field).

> `<frame>` below is the frame's address - `photoframe.local` or its IP in your network. The frame must be **awake** (or use *keep alive*).

## First contact

```bash
# who are you? (name, board, version, panel size, storage)
curl http://<frame>/api/system-info

# the battery
curl http://<frame>/api/battery

# show the next picture
curl -X POST http://<frame>/api/rotate
```

With a **device password** set, add `-u ":yourpassword"` (HTTP Basic, the user name is ignored).

## What is there

| Area | Routes (examples) | Typical use |
|---|---|---|
| **System** | `GET /api/system-info`, `/api/battery`, `/api/sensor`, `/api/time`, `POST /api/time/sync`, `POST /api/keep_alive` | Monitoring, Home Assistant sensors, keeping the frame awake |
| **Configuration** | `GET/POST/PATCH /api/config` | Read and change **any** setting; partial updates are fine |
| **Showing pictures** | `POST /api/display`, `/api/display-image`, `/api/rotate`, `GET /api/current_image` | Push a photo, trigger a rotation, see what is shown |
| **Photos and albums** | `GET /api/images`, `/api/image`, `POST /api/upload`, `/api/delete`, `GET/POST/DELETE /api/albums` | Manage the library |
| **Processing and palette** | `/api/settings/processing`, `/api/settings/palette` | The conversion settings and the measured colours |
| **Power** | `POST /api/sleep` | Send the frame to deep sleep now |
| **Updates** | `GET /api/ota/status`, `POST /api/ota/check`, `/api/ota/update` | Update over the air |
| **Storage** | `POST /api/format-storage`, `/api/factory-reset` | Maintenance (behind the password, if set) |
| **Calendar colours** | `GET/POST/DELETE /api/agenda/color-profile?slot=1..3` | Store and read colour profiles (the [editor](Colour-Profiles-and-Editor) uses it) |
| **URL rotation** | the frame *fetches* from your server | Build your own image server: request, headers and caching are documented |

## Recipes

```bash
# display a photo right now (JPEG, PNG, BMP or a ready-made EPDGZ)
curl -X POST -H "Content-Type: image/jpeg" --data-binary @photo.jpg http://<frame>/api/display-image

# display one that is already in an album
curl -X POST -H "Content-Type: application/json" -d '{"filepath":"Vacation/photo.bmp"}' http://<frame>/api/display

# change a setting (partial update)
curl -X PATCH -H "Content-Type: application/json" -d '{"timezone":"CET-1CEST,M3.5.0,M10.5.0/3"}' http://<frame>/api/config

# the schedules of the Agenda: rules, pages and holds travel together
curl http://<frame>/api/config   # look at agenda_cron, agenda_cron_pages, agenda_cron_hold, agenda_gap_min
```

<details>
<summary><b>Authentication and lockout</b></summary>

Off by default. When a **device password** is set, every route is gated - the API, `/` and the web page's files alike. The scheme is **HTTP Basic** and the user name is ignored. A request without a valid credential gets `401`. Wrong passwords are **rate-limited per client**: 5 are free, the next locks the client out for 30 seconds, and each further wrong one doubles the lockout up to 15 minutes (`429` with a `Retry-After` header). Basic credentials are only base64, not encrypted: on plain HTTP anyone on the network can read them - the password keeps casual visitors out, nothing more. See [Security and privacy](Security-and-Privacy).

</details>

<details>
<summary><b>Home Assistant and companions</b></summary>

| Project | What it is |
|---|---|
| **ha-esp32-photoframe** | A Home Assistant integration for control, monitoring and automation |
| **esp32-photoframe-server** | An image server that aggregates photo sources (Google Photos, Immich, Synology Photos, Unsplash, Pexels, a Telegram bot, URL proxy, AI generation) and adds date/time and weather overlays; can run as a Home Assistant add-on |
| **esp32-photoframe-app** | A mobile app for WiFi setup and device control (iOS, Android) |
| **epaper-image-convert** | A command-line tool and library for e-paper image conversion |

For Home Assistant a frame needs to be reachable: turn deep sleep off, or call `/api/keep_alive` regularly.

</details>

<details>
<summary><b>Build your own image server (URL rotation)</b></summary>

In *Auto Rotate → URL mode* the frame fetches a picture from a web address at each rotation. The protocol - the request method, custom `X-*` headers, `Authorization` handling and the `ETag` / `304 Not Modified` caching flow - is documented in the API reference (*URL Rotation Fetch*). A failed fetch leaves the current picture and reports the reason as `last_fetch_error`.

</details>

<details>
<summary><b>The command-line tool</b></summary>

`process-cli` (Node.js) converts photos in batches, uploads them to a frame, or **serves** them to it over HTTP, with automatic thumbnails:

```bash
node cli.js ~/Photos/Albums --upload --device-parameters --host photoframe.local
node cli.js --serve ~/Photos --serve-port 9000 --device-parameters --host photoframe.local
```

</details>

---

**Next:** [Security and privacy](Security-and-Privacy) · [How it works](How-It-Works)
