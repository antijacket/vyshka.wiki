# Performance

The **Performance** page can take some load off Windows while you play DayZ and puts everything back when you quit. Every option is off until you turn it on.

## The Windows helper

Pausing services and cleaning the memory cache need administrator rights. Instead of asking every time, Vyshka installs a small helper once:

- a copy of Vyshka in `C:\Program Files\Vyshka Performance`;
- a Task Scheduler task `\Vyshka\Performance` that runs only when Vyshka starts it.

Windows asks for the rights once, when you install it. After that Vyshka starts the helper silently when DayZ starts. It is not a Windows service and does nothing while you're not playing.

**Remove the helper** (on the same page) restores anything that's paused, deletes the task and deletes the folder.

## Background services

**Pause them while playing** stops up to four Windows services while DayZ runs. You can leave any of them out:

| Service | What it does |
|---|---|
| Windows Search | file indexing |
| Windows Update | downloading updates |
| Delivery Optimization | sharing updates |
| SysMain | preloading programs |

When DayZ closes, the helper starts every service it paused again. If the PC or Vyshka crashed mid-game, Vyshka restores them the next time it starts. Windows Update is never paused while Windows is installing an update.

## Memory cleanup

**Clear the memory cache while playing** empties Windows' standby file cache, so the game gets that memory back. Choose **When**:

- **Low memory**: when free memory drops below a limit (1024 MB or 10% by default), at most every 30 seconds;
- **On a timer**: every N minutes (15 by default);
- **Large cache**: when the cache grows past N MB (4096 by default), at most every 5 minutes.

**Clear now** cleans once, at any time.

## Priority and power

These need no helper:
- **High priority for DayZ** asks Windows to favour the game. If BattlEye doesn't allow it, Vyshka says so and nothing changes.
- **"High performance" power plan** switches the plan while DayZ runs and restores your own plan afterwards, even if Vyshka was closed unexpectedly.

## Launch options

Extra DayZ command-line options that Vyshka adds when you join a server through **Play**.
