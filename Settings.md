# Settings

On Windows: the tray icon's menu. On Linux and macOS: the `logout-search collectors`, `autoupdate` and `admin`
commands (see [Linux](Linux)). From a paired phone or another computer: search.logout.cloud's menu (•••) >
**Engine settings**, once unlocked with the admin PIN.

## Data use

One choice for what the engine fetches beside it. The figures are what one install downloads a day, measured.

| Choice | News | Forecast | Current conditions / alerts | Scores | A day |
|---|---|---|---|---|---|
| **Automatic** (default) | Full on an ordinary connection, Light on a metered one | | | | |
| Full | every feed at its own pace | every 3 h | 10 / 5 min | yes | about 780 MB |
| Balanced | half as often | every 4 h | 20 / 10 min | yes | about 475 MB |
| Light | a quarter as often | every 6 h | 30 / 15 min | yes | about 320 MB |
| Search only | none | none | none | none | nothing |
| Custom | your choices under Customize | | | | |

**Automatic** reads whether the connection is metered from Windows (Settings > Network > *Metered connection*) or from
NetworkManager on Linux, at most every 5 minutes. macOS is always treated as not metered.

Every choice keeps the hourly forecast at least every 6 hours: an older one shows as out of date.

## News, weather and scores

- **News:** headlines from the public site's list of feeds, and from the feeds you add (search.logout.cloud's menu >
  Your sources). Your own feeds are kept for good; the others for a week.
- **Weather:** NOAA's forecasts, current conditions and alerts for every US town.
- **Scores:** standings and games from openly licensed sports data.

None of these is fetched because of a search; they run on their own schedule.

## Updates

| Setting | Default | |
|---|---|---|
| Update automatically | on | the program, the search data and the add-ons, once a day |
| Check between | 3 to 5 a.m. | 1–3, 3–5, 5–7 a.m., noon–2, 7–9 p.m., 11 p.m.–1 a.m. |
| Add-ons | on | Wikipedia links and how-to answers, about 6 GB |

## The admin PIN

With an admin PIN set, a paired device can change all of the above from search.logout.cloud. Without one, they can
only be changed on the computer the engine runs on.

- It is set, shown and removed only on that computer, with no PIN asked there:
  - Windows: the tray's **Admin PIN** menu
  - Linux and macOS: `logout-search pin` (show), `logout-search pin 1234` (set), `logout-search pin --clear` (remove)
  - or when installing: `curl -fsSL https://logout.cloud/install.sh | sh -s -- --pin 1234`
- A paired device enters it in the menu's **Engine settings**; the unlock lasts 10 minutes, on that page only.
- Five wrong PINs lock it for 15 minutes; each lock after that is twice as long, up to a day.
- It is never sent back to any device.
