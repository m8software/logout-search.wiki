# Command reference

`logout-search` is the one program (`logout-search.exe` on Windows). Commands find the usual install by themselves;
`--dest DATA` is needed only for an install somewhere else. **DATA** is the data folder:

| System | DATA |
|---|---|
| Linux | `~/.local/share/logout-search/data` |
| macOS | `~/Library/Application Support/logout-search/data` |
| Windows | `%LOCALAPPDATA%\logout-search\data` |

and **BASE** is the folder above it (`…/logout-search`).

## Everyday

| Command | What it does |
|---|---|
| `logout-search version` | the program's version (`launcher`) and the search data release in use (`release`) |
| `logout-search status` | the search data release in use and the one before it |
| `logout-search collectors status` | news, scores and weather: on or off, how often, the Data use in force, metered or not |
| `logout-search autoupdate status` | automatic updates: on or off, the time window, the last check and what it found |
| `logout-search net-check` | one HTTPS request to where the data comes from (is this system's certificate list found?) |

## Settings (see [Settings](Settings))

| Command | |
|---|---|
| `logout-search collectors set profile auto\|full\|balanced\|light\|search\|custom` | Data use |
| `logout-search collectors on\|off [news\|sports\|weather]` | one collector, or all three |
| `logout-search collectors set news_every 1\|2\|4` | news at its own pace, half or a quarter as often |
| `logout-search collectors set weather_every_h 1\|3\|6` | the hourly forecast every N hours |
| `logout-search autoupdate on\|off` | automatic updates |
| `logout-search autoupdate at HOUR` | the daily check's two-hour window starts at HOUR (0–23) |
| `logout-search autoupdate addons on\|off` | keep the add-ons installed and current |
| `logout-search channel [stable\|beta]` | show or set the update channel: beta gets each new version a day before stable |
| `logout-search doctor [--port 8090]` | one plain-text report (versions, data release, answers file, engine, last update and self-test, disk, timed test searches) to paste into a support email; nothing personal, none of your searches |
| `logout-search mcp [--port 8090] [--print-config]` | web search for an AI app on this computer: a Model Context Protocol server on stdin/stdout that asks the engine on 127.0.0.1 (see [AI apps](AI-apps)); `--print-config` prints the block to paste into the app's settings |
| `logout-search mcp --http [HOST:]PORT [--allow-origin HOST]` | the same server at `http://HOST:PORT/mcp`, for an app that takes an address; HOST defaults to 127.0.0.1; `--allow-origin` lets a web page served from HOST call it |
| `logout-search autoupdate now` | check now (the running engine does it within a minute) |
| `logout-search pin` | show the admin PIN |
| `logout-search pin PIN` | set it (4 to 8 digits) |
| `logout-search pin --clear` | remove it |

## Running it

| Command | |
|---|---|
| `logout-search setup [--dest BASE] [--pin PIN]` | the whole install (what a double-click and the Linux install line run); `--pin` also sets the admin PIN |
| `logout-search start [--port 8090] [--no-peer]` | run the engine, the pairing link and the collectors in this terminal |
| `logout-search autostart on\|off` | start at login (systemd user service, launchd agent) |
| `logout-search uninstall [--dest BASE] [--yes]` | remove it all (see [Uninstalling](Uninstalling)) |

## Add-ons

| Command | |
|---|---|
| `logout-search addon list` | installed add-ons |
| `logout-search addon remove wikilinks\|se-howto` | remove one (turn off `autoupdate addons` first, or it comes back) |

## Environment variables

| Variable | |
|---|---|
| `LOGOUT_AUTOUPDATE=0` | no update checks from this run |
| `LOGOUT_COLLECTORS=0` | no news, scores or weather from this run |
| `LOGOUT_ENGINE_NAME="Name"` | the name your devices see (otherwise the computer's own) |
| `LOGOUT_METERED=1` / `0` | treat the connection as metered or not, whatever the system says |
| `SSL_CERT_FILE=/path` | the certificate list HTTPS checks against (found by itself on most systems) |
