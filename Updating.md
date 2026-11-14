# Updating

logout search keeps itself up to date. Once a day, in the time window you choose (3 to 5 a.m. unless you change it),
or at the next start when the computer was off then, it checks:

1. **The program:** GitHub's latest release. A newer one is downloaded, checked against the release's published
   SHA-256 sums, and swapped in; the engine then restarts on it. On Windows the new setup program does this quietly
   and starts the tray again.
2. **The search data:** a signed monthly update, checked against our signing key file by file, switched in at once;
   the engine restarts on it. The previous data is kept for a rollback.
3. **The add-ons:** any that fit the data and are missing or older are installed.

These are ordinary downloads; nothing about your searches is sent.

## Update now

- Windows: tray menu > **Updates** > **Check for updates now**
- Linux and macOS: `logout-search autoupdate now`
- Or download and run the installer again: it replaces the program and keeps the data.

## Turn it off

- Windows: tray menu > **Updates** > untick **Update automatically**
- Linux and macOS: `logout-search autoupdate off`

## Which version do I have?

`logout-search version` (`"launcher"` is the program's version, `"release"` the search data's).
Versions 0.4.0 to 0.4.2 did not update themselves yet: download the current one once.
