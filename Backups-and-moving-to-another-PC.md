# Backups and moving to another PC

## Where Vyshka keeps your things

Everything is in `%APPDATA%\Vyshka` (paste that into the Explorer address bar):

| File or folder | What's in it |
|---|---|
| `config.json` | all settings, crosshairs, hotkeys and favourite servers |
| `backups\` | automatic copies of `config.json` |
| `stats.json` | your play sessions (for Statistics) |
| `history.json` | player counts of your favourites over the last 21 days |
| `notifications.json` | the latest notifications |
| `dayz-settings\` | copies of your `Documents\DayZ` settings, made each time DayZ starts |

The map windows keep their own browser data (your iZurvive markers, for example) in `%LOCALAPPDATA%\Vyshka`.

## Automatic backups

Once a day Vyshka saves a copy of its settings and keeps the last 7. If something breaks, open **Settings → Settings backup → Automatic backups**, pick a **Backup** and press **Roll back**. Your current settings are kept aside first, just in case.

## Moving to another PC

1. On the old PC: **Settings → Settings backup → Save settings to a file…** It saves `Vyshka-settings-<date>.json` to Documents.
2. Copy that file to the new PC, then install Vyshka there.
3. On the new PC: **Settings → Settings backup → Load settings from a file…** Vyshka restarts with your crosshairs, hotkeys, favourite servers and all settings.

The file holds settings only. To carry over your play statistics too, copy `stats.json` from `%APPDATA%\Vyshka` on the old PC into the same folder on the new one while Vyshka is closed.

The Fullscreen and Performance helpers are not part of the settings: install them again on the new PC from their pages (see [[Fullscreen games]] and [[Performance]]).

## DayZ's own settings

**Files & mods** keeps copies of your `Documents\DayZ` folder (graphics, controls, profile) and lets you restore one. Make a copy before a big game patch or before trying new graphics settings.
