# Fullscreen games

In DayZ's **Fullscreen** display mode the game takes over the screen, and ordinary windows (the crosshair, the overlay, notifications) can't be drawn on top of it. Vyshka offers two ways around that. Pick one.

## Option 1: Show over Fullscreen (recommended)

1. Open **Settings → Fullscreen mode** and press **Show over Fullscreen**.
2. Windows asks for administrator rights once. Confirm.
3. That's it: **Show over fullscreen games** is on, and the crosshair, overlay and notifications appear over DayZ.

What this installs: a small helper, `VyshkaTop.exe`, in `C:\Program Files\Vyshka Fullscreen`, plus Vyshka's own certificate. Windows only lets a program draw above fullscreen games when it is installed in Program Files and signed, which is why the rights are needed. The helper is a window layer; nothing is injected into the game.

Good to know:
- The DayZ map and cheat sheet are ordinary windows. In Fullscreen the game minimizes while they are open, and returns when you close them.
- To undo it, press **Remove the helper** in the same card: the helper and the certificate are both removed.
- If you uninstall Vyshka, remove the helper first (see [[Uninstalling]]).

## Option 2: Or a borderless window

Press **Or a borderless window** (in *Settings → Fullscreen mode* or *In game → In-game overlay*, shown while DayZ is set to Fullscreen). Vyshka switches DayZ to a borderless window the size of your monitor. It looks the same as Fullscreen, and every window can be drawn over it. No administrator rights needed.

- Vyshka edits `DayZ.cfg` and saves a backup of the old settings first.
- If DayZ is running, Vyshka waits until you quit: the game overwrites its settings on exit.
- If you see "DayZ.cfg was not found", start the game once so it creates its settings.

## "The crosshair won't be visible in fullscreen"

This warning means Windows' *fullscreen optimizations* are turned off for the game. Press **Fix: turn optimizations on** in *Settings → Fullscreen mode*, then restart the game. If the option was disabled for all users, untick *Disable fullscreen optimizations* yourself: right-click `DayZ_x64.exe` → **Properties** → **Compatibility** → **Change settings for all users**.
