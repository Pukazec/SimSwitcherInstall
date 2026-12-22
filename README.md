# SimSwitcher downloads

Windows installer for SimSwitcher, the PC app that connects the SimSwitcher desk control box to Windows
(display layout, volume, output device and macro keys).

**[Download the latest version](https://github.com/Pukazec/SimSwitcherInstall/releases/latest)**

## Installing

Requires 64-bit Windows 10 or newer.

1. Download `SimSwitcher-Setup-<version>.exe` from the release page and run it.
   It isn't code-signed yet, so Windows SmartScreen may warn about an unknown publisher:
   choose **More info**, then **Run anyway**.
2. Connect the box over USB. The app finds it on its own.
3. The SimSwitcher icon next to the clock shows the connection status.

The app starts automatically when you log in. To update, run the newer installer over the old version.
To uninstall, use *Settings → Apps*.

## Publishing a release

Installers are attached to GitHub Releases and are ignored by git.

1. Copy `SimSwitcher-Setup-<version>.exe` from the main repo's `dist\` folder into this folder.
2. Open [New release](https://github.com/Pukazec/SimSwitcherInstall/releases/new) and create the tag `v<version>` on `main`.
3. Attach the installer, write the release notes, and publish it as the latest release.
