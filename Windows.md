# Windows

logout search runs as an icon in the corner of the taskbar (it may be under the **^** arrow). It starts at every
sign-in and restarts the engine if it ever stops. Double-click the icon to open search.logout.cloud.

## The tray menu (right-click the icon)

| Item | |
|---|---|
| Ready / Starting… / Stopped | the engine's state |
| Open search | opens search.logout.cloud |
| Restart the engine | |
| **Data use** | Automatic, Full, Balanced, Light, Search only; what is in force now (see [Settings](Settings)) |
| **Customize** | news, weather and scores one by one, and how often |
| **Updates** | the last check, *Check for updates now*, *Update automatically*, the add-ons, the time of day to check |
| **Admin PIN** | shows the PIN; set a new one or remove it (see [Settings](Settings#the-admin-pin)) |
| Uninstall… | asks, then removes everything |
| Quit (until the next sign-in) | |

The Start menu has **logout search** (starts it) and **Uninstall logout search**; it is also in Settings > Apps.

## Where things are

| | |
|---|---|
| Program | `%LOCALAPPDATA%\logout-search\app` |
| Search data, settings, news | `%LOCALAPPDATA%\logout-search\data` |
| The engine's log | `%LOCALAPPDATA%\logout-search\data\state\engine.log` |
| The update log | `%LOCALAPPDATA%\logout-search\data\state\update.log` |

The same commands as on Linux work in a terminal, as `%LOCALAPPDATA%\logout-search\app\logout-search.exe`
(for example `logout-search.exe pin` shows the admin PIN).
