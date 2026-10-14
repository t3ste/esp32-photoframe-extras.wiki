# Security and privacy

A frame sits in your home and knows your calendar. This page says what it stores, who can see it, and how to lock it down - honestly, including what the protections do **not** do.

## The short version

- **No cloud of ours.** The frame fetches your calendar and the other data *directly* from their sources. No account, no relay.
- **Keys and logins are write-only.** The web page never shows them again; a normal settings export leaves them out; the frame never writes them to its log.
- **A device password is optional** and closes the web page and the whole API.
- **It is a home-network device.** It speaks plain HTTP by default. Do not put it on the open internet.

## What the frame stores

| What | Where | Visible later? |
|---|---|---|
| WiFi name and password | Flash (settings) | No - never returned by the API |
| Calendar addresses (may carry a login), ToDo address | Flash | **Write-only** in the web page: only a check mark; shown by `GET /api/config/urls` (see below) |
| API keys (fuel prices, markets, artworks, route time) | Flash | **Write-only**; a **Remove** button deletes one |
| Telegram bot token and chat ID | Flash | Treat like a password |
| Photos | Memory card or flash | Through the web page and API |
| A device password (if set) | Flash | Never returned; `http_auth_enabled: true` says that one is set |

The settings live in the frame's flash memory, **not encrypted**. Whoever can reach the frame's web page without a password can read what the web page can read. That is why the next section matters.

## Lock it down

1. **Set a device password** (*Settings → General → Advanced network settings*). Every route then asks for it (HTTP Basic, any user name). Wrong passwords are rate-limited: 5 are free, then a 30-second lockout that doubles up to 15 minutes. Other tools (Home Assistant, the app) need the same password.
2. **Know the limits of that password.** It travels base64-encoded over plain HTTP: anyone on the same network who can sniff traffic can read and replay it. It keeps **casual visitors** out of a shared network. For more, turn on **HTTPS** (`https` option, port 443) and keep the frame off the internet.
3. **A forgotten password cannot be reset over the network** (the factory reset sits behind it too). Connect the frame by USB and erase its settings partition - which also resets WiFi and every other setting but keeps the photos.
4. **Treat exported files as secrets.** A normal export leaves keys out; the option *Include credentials and URLs in export* writes them in - keep that file private.

<details>
<summary><b>What a visitor on your network can do without a password</b></summary>

If no device password is set, anyone on the network can:

- read the settings the web page can read, including - through `GET /api/config/urls` - the **calendar addresses (which can carry a login) and the API keys** in clear text (the web page needs them for the credential part of an export);
- switch the **microphone** on briefly for a level meter or the stop-word test (answers are numbers - **no audio is ever served** - but a level tells whether someone is talking in the room), and make the **speaker** sound;
- open the setup WiFi, change settings, delete photos, or factory-reset the frame.

**A device password closes all of this.** On a network where other people have devices, set one.

</details>

<details>
<summary><b>Web pages on other sites</b></summary>

The frame sends no CORS headers, so a web page on another site cannot *read* its answers. A page could still make your browser *send* a request, so a build with the `fixes` option refuses (`403`) any request that carries an `Origin` header naming another host. Requests without an `Origin` (curl, Home Assistant, scripts) and the frame's own web page are not affected. This does not stop a page that tricks your browser into believing the frame lives under the page's own name (DNS rebinding) - that is what the password is for.

</details>

<details>
<summary><b>What the frame fetches from the internet</b></summary>

Only what you switch on, only when a page is drawn:

| Source | For | Sees |
|---|---|---|
| Your calendar server | The Agenda | The address you gave it (and your login, over https) |
| A weather service (see *Overlays*) | Weather | The place you set |
| ECB, Yahoo Finance, Twelve Data, Alpha Vantage | Exchange rates, markets | The symbols you set (and your key) |
| Tankerkoenig | Fuel prices | Your place and key |
| TomTom or HERE | Travel time | Your two addresses and key |
| Chefkoch, TheMealDB | Recipes | The filters you set |
| Rijksmuseum, SMK, Smithsonian | Artworks | The request for a work |
| GitHub | Update check | The version it runs |

Data from the internet is treated as **untrusted**: sizes are bounded before anything is allocated, only `https://` is used for anything that fetches code or pictures, and file names from remote IDs go through a character whitelist.

</details>

<details>
<summary><b>The colour profile editor and the web page</b></summary>

The editor page is served by the frame, so a script in it would be trusted with everything the API returns. It therefore never inserts imported text as markup (names are set as plain text), validates every colour of an imported profile, and the project keeps a test with crafted profile files. The same rule holds for every page of the project.

</details>

<details>
<summary><b>Telegram</b></summary>

Only messages from the configured **chat ID** are processed; the bot token is **never logged**. Whoever has the token can send commands to the frame, including a restart - keep it private.

</details>

---

**Next:** [Known limits and status](Known-Limits-and-Status) · [How it works](How-It-Works)
