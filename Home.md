# logout search

Your own search engine, on your own computer. It answers your searches on search.logout.cloud from this computer, and
your phone and other devices can pair with it and use it from anywhere, encrypted end to end.

- **Download:** <https://logout.cloud/download> (Windows setup.exe, and a one-line install for Linux; no macOS build for now)
- **Source code:** this repository, under the AGPL-3.0 licence
- **Search data:** <https://huggingface.co/datasets/logoutsearch/logout-search>, every file listed with its licence

## Pages

| Page | What is in it |
|---|---|
| [Install](Install) | Windows and Linux, what it downloads and where it puts it |
| [Linux](Linux) | Everything on Linux: update, uninstall, settings, logs |
| [Windows](Windows) | The tray icon and its menus |
| [Settings](Settings) | Data use, news, weather and scores, updates, add-ons, the admin PIN |
| [Updating](Updating) | How it keeps itself up to date, and how to update now |
| [Uninstalling](Uninstalling) | Removing it from a computer |
| [Pairing devices](Pairing-devices) | Using your engine from your phone and other computers |
| [Command reference](Command-reference) | Every `logout-search` command |
| [Troubleshooting](Troubleshooting) | When something does not work |

## What runs on your computer

- **The engine:** answers searches, only on `127.0.0.1:8090` (nothing on your network can reach it directly).
- **The pairing link:** keeps one outgoing connection to search.logout.cloud so your paired devices can find your
  engine; searches between them are encrypted end to end and never pass through our server's view.
- **News, scores and weather:** fetched on their own schedule, never because of a search. See [Settings](Settings).
- **The daily update check:** see [Updating](Updating).

Your searches are never sent to us.
