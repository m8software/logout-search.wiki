# Troubleshooting

**The page says "public" instead of my engine.** The engine may be starting (the first start reads the index, a
minute or two) or stopped. Linux: `systemctl --user status logout-search`; Windows: the tray icon's first line. A
device away from home must be paired first ([Pairing devices](Pairing-devices)).

**"certificate verify failed" on Linux.** Update: versions before 0.4.10 looked for certificates where Ubuntu keeps
them. Or run once with `SSL_CERT_FILE=/etc/ssl/certs/ca-certificates.crt`.

**Searches near me fail on Linux.** Versions before 0.4.4 carried an old SQLite; update.

**Windows Defender quarantined the tray (Trojan:Win32/Bearfoos.A!ml).** A false alarm on versions up to 0.4.7; 0.4.8
and later are built differently. Download and run the current setup.exe.

**The download is slow.** Since 0.4.11 large files come over several connections and are unpacked as they arrive. A
stopped install carries on where it stopped when run again.

**No weather yet.** The first fetch takes a few minutes after the first start (the town list, then the forecasts).
`DATA/state/weather.log` says what it is doing.

**Where are the logs?** Linux: `journalctl --user -u logout-search` and `DATA/state/*.log`. Windows:
`%LOCALAPPDATA%\logout-search\data\state\engine.log` and `update.log`.

Still stuck: open an issue on this repository with the log lines and `logout-search version`.
