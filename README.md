<p align="center">
  <img src="docs/icon.png" width="96" alt="Just Better TaskBar icon">
</p>

<h1 align="center">Just Better TaskBar</h1>

<p align="center">A lightweight macOS-style dock and menu bar for Windows.<br>
Single native executable, no runtime, around 12 MB of memory.</p>

<p align="center">
  <img src="docs/dock.png" alt="Just Better TaskBar dock">
</p>

<p align="center">💬 <a href="https://discord.gg/6EbyyRP4E6">Join the community on Discord</a></p>

---

## Features

**Dock**
- Magnification on hover, launch bounce and attention bounce
- Pinned and running apps in one row, or split with a divider
- Drag to reorder, drag in an `.exe`, `.lnk` or folder to pin it, drag out to remove
- Running indicators: dot, highlight or blue line
- Live previews of minimized windows
- Folder stacks (Downloads by default) and the Recycle Bin
- Any screen edge, centered or tucked into a corner, picked on a small map of the screen in Settings
- Auto-hide with adjustable delay and speed
- Frosted glass background with adjustable vibrancy, light and dark themes
- Liquid and Clear glass (beta): refraction and a specular rim at the edges; Clear has no blur and tints itself from what's behind it. While either is on, the dock and the menu bar don't appear in screenshots
- Optional: liquid and clear glass take their color from the window next to the dock
- Hide any app from the dock and the menu bar
- Checks GitHub for updates (optional) and updates itself without the dock going away

**Menu bar**
- Active app name with its classic menus (File, Edit, View…)
- System tray icons of background apps (Steam, Discord…)
- Network, volume (scroll to change), battery, quick settings and clock

**Windows integration**
- Hides the Windows taskbar and restores it on exit
- Reserves screen space so maximized windows stay clear of the dock
- Hides itself in full-screen games and videos

## Download

Get `JustBetterTaskBar-Setup-<version>.exe` from the [latest release](https://github.com/Moryel/JustBetterTaskBar/releases/latest) and run it. It installs for your user only, no admin rights needed, and can start the dock when you sign in. Uninstalling brings the Windows taskbar back.

The installer isn't code-signed, so Windows SmartScreen may warn the first time. Choose **More info** → **Run anyway**.

## Settings

Right-click the dock and choose **Settings…**, or run `JustBetterTaskBar.exe --settings`.

<p align="center">
  <img src="docs/settings.png" width="640" alt="Settings window">
</p>

All settings are also stored in `dock.ini` next to the executable.

## Building

Requirements:
- Windows 11
- Visual Studio 2022 or newer with the C++ workload
- Windows SDK 10.0.22621 or newer

```bat
cd src
build.bat
```

This produces `src\JustBetterTaskBar.exe`. To build the installer, compile `installer\JustBetterTaskBar.iss` with [Inno Setup](https://jrsoftware.org/isinfo.php) 6; it is written to `dist\`.

## Usage

| Command | Action |
|---|---|
| `JustBetterTaskBar.exe` | Start the dock |
| `JustBetterTaskBar.exe --settings` | Open the settings window |
| `JustBetterTaskBar.exe --quit` | Quit and bring back the Windows taskbar |

If the app is ever closed from Task Manager, start it again and quit it normally to restore the Windows taskbar.

## License

[MIT](LICENSE)
