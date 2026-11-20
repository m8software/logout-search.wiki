# Install

## Windows

Download **logout-search-setup.exe** from <https://logout.cloud/download> and run it. Nothing needs typing. It:

(To set the admin PIN at the same time, run it from a terminal as `logout-search-setup.exe --pin 1234`.)

1. puts the program in `%LOCALAPPDATA%\logout-search\app`,
2. downloads the search data (about 11 GB, 18 GB on disk) into `%LOCALAPPDATA%\logout-search\data`, checking every
   file against our signed list; a stopped download carries on where it stopped when you run it again. The first
   daily update then adds the add-ons (about 6.5 GB) and the stored answers (about 3 GB), so an install settles at
   about 28 GB,
3. starts the engine as an icon in the corner of the taskbar, and at every sign-in after that,
4. adds **logout search** to the Start menu and to Settings > Apps (to uninstall).

No administrator rights are needed: everything is for your account only.

## macOS

There is no macOS build for now. The [Docker](Docker) image is x86-64 only, so it does not cover Apple silicon either.

## Linux

```sh
curl -fsSL https://logout.cloud/install.sh | sh
```

| What | Where |
|---|---|
| The program | `~/.local/share/logout-search/app` |
| The command | `~/.local/bin/logout-search` (a link to the program) |
| The search data | `~/.local/share/logout-search/data` |
| Your settings, pairings, news | `~/.local/share/logout-search/data/state` |
| Start at login | a systemd user service, `~/.config/systemd/user/logout-search.service` |

Nothing goes outside your home folder and no root is needed. It needs an x86-64 machine with glibc 2.35 or newer
(Ubuntu 22.04, Debian 12, Fedora 36 or later).

To set the admin PIN in the same go (see [Settings](Settings#the-admin-pin)):

```sh
curl -fsSL https://logout.cloud/install.sh | sh -s -- --pin 1234
```

Other options (environment variables):

| Variable | Meaning |
|---|---|
| `LOGOUT_SEARCH_PIN=1234` | the admin PIN, as `--pin` |
| `LOGOUT_SEARCH_HOME=/path` | install somewhere else |
| `LOGOUT_SEARCH_NO_DATA=1` | install the program only, no search data |

## What you need

Minimums:

- **Memory:** 4 GB
- **Processor:** 2 cores, 2015 or newer (Intel Core 6th generation or AMD Ryzen)
- **Storage:** 50 GB free, on an SSD

