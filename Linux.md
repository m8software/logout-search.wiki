# Linux

Everything the Windows tray menu does is a `logout-search` command on Linux. The commands find the usual install by
themselves; for one installed elsewhere (`LOGOUT_SEARCH_HOME`), add `--dest <that folder>/data`, or set
`LOGOUT_SEARCH_HOME` for the command too.

## Is it running?

```sh
systemctl --user status logout-search          # the service
curl -s http://127.0.0.1:8090/readyz           # the engine answers: ready
logout-search version                          # the program's version
logout-search status              # the search data release in use
logout-search collectors status   # news, scores and weather, and the Data use in force
logout-search autoupdate status   # the last update check and what it found
```

## Start, stop, restart

```sh
systemctl --user stop logout-search
systemctl --user start logout-search
systemctl --user restart logout-search
logout-search autostart off       # do not start at login any more (and stop it now)
logout-search autostart on        # start at login again (and now)
```

It starts when you log in. On a computer nobody logs in to (a home server), let it run without a login:

```sh
loginctl enable-linger $USER
```

## Update

It updates itself once a day, between 3 and 5 a.m. (or at the next start, if the computer was off then): the
program, the search data and the add-ons. To update now:

```sh
logout-search autoupdate now      # the running engine checks within a minute
logout-search autoupdate status   # what it found
```

Or run the install line again; it replaces the program and keeps the data:

```sh
curl -fsSL https://logout.cloud/install.sh | sh
```

More in [Updating](Updating).

## Uninstall

```sh
logout-search uninstall
```

It asks first, then stops the engine, stops it starting at login, and removes `~/.local/share/logout-search` (the
program, the search data, news, settings and pairings) and the `~/.local/bin/logout-search` link. `--yes` skips the
question.

## Settings

```sh
# Data use: what it fetches beside the engine, one choice (see Settings)
logout-search collectors set profile auto       # auto | full | balanced | light | search | custom

# or each one by itself (this makes Data use "custom")
logout-search collectors off weather             # news | sports | weather; none named = all three
logout-search collectors on news
logout-search collectors set news_every 2        # 1, 2 or 4: news at its own pace, half, a quarter as often
logout-search collectors set weather_every_h 6   # 1, 3 or 6: the hourly forecast every N hours

# updates
logout-search autoupdate off                     # on | off
logout-search autoupdate at 19                   # check between 19:00 and 21:00 (0-23)
logout-search autoupdate addons off              # on | off: the Wikipedia links and how-to add-ons

# the admin PIN (lets a paired device change these settings from search.logout.cloud)
logout-search pin                                             # show it
logout-search pin 1234                                        # set it (4 to 8 digits)
logout-search pin --clear                                     # remove it
```

A change takes effect within a minute; nothing needs restarting. What each setting means is on [Settings](Settings).

## The name your devices see

Your engine is shown on your other devices by this computer's name. Set a friendly one with:

```sh
sudo hostnamectl set-hostname --pretty "Living room PC"
```

(An address-like or default hostname is shown as "*you*'s computer" until you do.)

## Logs

```sh
journalctl --user -u logout-search -n 50       # the service: starts, stops, the engine's own lines
ls ~/.local/share/logout-search/data/state/*.log   # news.log, sports.log, weather.log
```

## Your own news feeds

Add them on search.logout.cloud: the menu (•••) > **Your sources**, on a device paired with this engine. They are
fetched by this computer and kept for good.
