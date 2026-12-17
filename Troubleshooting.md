# Troubleshooting

## Installing and starting

**The browser or Windows warns about the file.** Vyshka has no paid Microsoft certificate yet, so new downloads get a warning. The [README](https://github.com/antijacket/vyshka#first-run) shows where to click *Keep* and *Run anyway*, and how to check the file's SHA-256.

**My antivirus removed it.** A few antivirus engines flag new, unsigned apps that draw over games. Compare the file's SHA-256 with the one on the [release page](https://github.com/antijacket/vyshka/releases/latest); if it matches, add the file to your antivirus exceptions and download it again.

**An update failed with "not signed by the author".** Vyshka refuses any update whose signature doesn't check out, and deletes the file. Download the latest version from the [releases page](https://github.com/antijacket/vyshka/releases/latest) by hand.

## Crosshair and overlay

**I can't see the crosshair in DayZ.**
1. Check it is on: `Ctrl + Shift + X`, or the *Crosshair* switch at the bottom left of the Vyshka window.
2. If DayZ runs in *Fullscreen*, see [[Fullscreen games]].
3. If Vyshka warns "The crosshair won't be visible in fullscreen", press *Fix* in *Settings → Fullscreen mode* and restart the game.

**The crosshair is on the wrong monitor.** *Settings → Crosshair → Monitor*.

**A hotkey does nothing / its field is red.** Another program owns that shortcut. Pick another in *Settings → Hotkeys*.

**The overlay shows the clock but no ping or server time.** Server lines appear only when Vyshka knows your server: join through **Play** in Vyshka, or start DayZ with `-connect`. "server not responding" means the server stopped answering queries; it often comes back after a restart.

**The FPS counter shows nothing.** Windows lets programs count frames only for administrators and the *Performance Log Users* group. Press **Allow the FPS counter**, confirm, then sign out of Windows and back in.

**Night brightness does nothing.** Some drivers and HDR mode don't allow changing the monitor gamma. Turn HDR off, or use your GPU's own brightness settings.

## Servers and joining

**"DayZ not found in Steam libraries".** Vyshka looks for DayZ in your Steam libraries. Make sure DayZ is installed through Steam and Steam has started at least once.

**Play asks for mods.** Vyshka doesn't download mods itself: it opens their Steam Workshop pages. Press *Subscribe* on each, wait for Steam to finish downloading, then press **Play** again.

**My launcher favourites are missing.** Vyshka reads the favourites of the official DayZ Launcher. Add a server there or on the *Search* tab in Vyshka.

**Ping spikes: is it me or the server?** The *Connection* page compares the server's ping with a ping to 1.1.1.1. If both are bad, it's your internet or Wi-Fi; if only the server is, it's the server or the route to it.

**I got kicked.** *Connection → Why was I kicked* reads the reason from the game's own log and explains it in plain words.

## Discord

See [[Discord status]].

## Still stuck?

In Vyshka press **Settings → Install and updates → Report a bug**: it opens a GitHub form with your Vyshka and Windows versions filled in. Or ask in [Discussions → Q&A](https://github.com/antijacket/vyshka/discussions/categories/q-a).
