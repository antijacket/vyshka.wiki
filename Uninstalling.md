# Uninstalling

*Windows Settings → Apps → Vyshka → Uninstall*. Vyshka asks two questions:

1. **Remove Vyshka from this computer?**
2. **Also remove settings, crosshairs and the server list?** Answer *No* to keep `%APPDATA%\Vyshka` for a later reinstall, or *Yes* to delete it.

## The helpers

If you turned on **Show over Fullscreen** or installed the **Performance** helper, Vyshka says so and Windows asks for administrator rights once. Then it:

- starts again any services that were paused for the game;
- removes the Task Scheduler task and the `Vyshka Performance` folder;
- removes `VyshkaTop.exe` and Vyshka's certificate.

If you decline the prompt, the helpers stay. To remove them later, download `Vyshka.exe` again, start it and uninstall once more. You can also remove them from inside Vyshka at any time: **Settings → Fullscreen mode → Remove the helper** and **Performance → Remove the helper**.

*Vyshka 1.0.2 and older didn't remove the helpers when uninstalling. Update first, or remove them from inside Vyshka before uninstalling.*

## What else is removed

The program, the shortcuts, autostart, the map data in `%LOCALAPPDATA%\Vyshka` and the mod links Vyshka created in your DayZ folder (`!Vyshka`). Your Workshop mods themselves are untouched.

## If you deleted Vyshka without uninstalling

Download `Vyshka.exe` again, start it, then uninstall it as above.
