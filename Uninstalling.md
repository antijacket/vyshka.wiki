# Uninstalling

## 1. Remove the helpers first (if you installed them)

The two optional helpers live in Program Files and need administrator rights to remove, so take them out from inside Vyshka before uninstalling:

- **Settings → Fullscreen mode → Remove the helper** removes `VyshkaTop.exe` and Vyshka's certificate.
- **Performance → Remove the helper** restores any paused services, deletes the Task Scheduler task and the `Vyshka Performance` folder.

If you never pressed *Show over Fullscreen* or installed the Performance helper, skip this step.

## 2. Uninstall Vyshka

*Windows Settings → Apps → Vyshka → Uninstall*. Vyshka asks two questions:

1. **Remove Vyshka from this computer?**
2. **Also remove settings, crosshairs and the server list?** Answer *No* to keep `%APPDATA%\Vyshka` for a later reinstall, or *Yes* to delete it.

Uninstalling removes the program, the shortcuts, autostart, the map data in `%LOCALAPPDATA%\Vyshka` and the mod links Vyshka created in your DayZ folder (`!Vyshka`). Your Workshop mods themselves are untouched.

## If you deleted Vyshka without uninstalling

Download `Vyshka.exe` again, start it, remove the helpers as in step 1, then uninstall as in step 2.
