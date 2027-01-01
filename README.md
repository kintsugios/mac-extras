# kintsugios-mac-extras

KintsugiOS ships the icons of its desktop, Cutefish, and nothing that copies Apple's artwork.
`kintsugios-mac-extras` brings the look of macOS Tahoe for users who explicitly want it: the MacTahoe
icons (Finder, Trash, App Store, System Settings and so on), the matching theme for GTK programs, and the
Tahoe wallpapers.

**This repository contains none of Apple's artwork.** The tool downloads the files on the user's
computer, unchanged from the repositories of their author
([vinceliuice](https://github.com/vinceliuice)), pinned to a commit and checked by sha256. If a checksum
does not match, it changes nothing.

Apple and the Apple logo are trademarks of Apple Inc. KintsugiOS is not affiliated with Apple.

## Usage

```sh
kintsugios-mac-extras install              # icons and themes
kintsugios-mac-extras install --wallpaper  # the Tahoe wallpapers too
kintsugios-mac-extras install --wallpaper --keep-logo  # everything, but without the Apple logo
kintsugios-mac-extras status
kintsugios-mac-extras remove               # everything back as before
```

You can switch between the levels at any time: just run `install` again with other options.

The ISO brings the tool along. If you choose one of the two macOS levels on the software page of the
installer (with the KintsugiOS logo or with the Apple logo), it runs by itself at the first login.

Run it as a normal user, not as root: everything applies to this user only. `install` shows a notice
first and asks (`--yes` skips that).

## What happens

| What | How |
|---|---|
| Icons | [MacTahoe-icon-theme](https://github.com/vinceliuice/MacTahoe-icon-theme) (GPL-3.0) goes to `~/.local/share/icons` as `MacTahoe`, `-light` and `-dark`, and becomes the icon theme. Apps that take the place of an Apple app get that app's icon by a link (`STAND_INS`). Icons that only Cutefish has are links to Cutefish's, as the desktop puts a white plate behind an app icon that the chosen theme lacks. With `--keep-logo`, the icons that show the Apple logo are left out. |
| GTK programs | The prebuilt themes of [MacTahoe-gtk-theme](https://github.com/vinceliuice/MacTahoe-gtk-theme) (MIT) go to `~/.local/share/themes`. `~/.local/share/cutefish/gtk-theme.conf` names them for the Cutefish desktop. |
| Apple logo in the global menu | Setting `logo-icon` of `global-menu@kintsugios` → `start-here-symbolic`. Cinnamon is told over D-Bus (`org.Cinnamon.updateSetting`), and the logo changes at once. |
| The Cutefish desktop | The same icon theme is switched on through the service of the desktop, at once. The logo in its menu bar stays KintsugiOS's. |
| Launchpad, volume, Bluetooth, Control Center | The Cutefish desktop reads these from files of its own, in `/usr/share/cutefish-compositor/shell`. `install` puts the icons there with `sudo`, for all users; `dpkg-divert` keeps the originals beside them as `*.desktop`, also over updates. `remove`, or removing the package, brings them back. |
| Tahoe wallpapers (`--wallpaper`) | `MacTahoe-day.jpeg` and `MacTahoe-night.jpeg` from [MacTahoe-gtk-theme](https://github.com/vinceliuice/MacTahoe-gtk-theme) to `~/.local/share/backgrounds/kintsugios-mac-extras/`. The night variant becomes the wallpaper. |

The previous values are in `~/.local/state/kintsugios-mac-extras/state.json`. `remove` restores them, but
only where the user has not changed anything since, and deletes all downloaded files.

## Requirements

- KintsugiOS, or Cutefish or Cinnamon
- `python3` with PyGObject (part of Linux Mint), `sudo` for the icons of the menu bar, internet access

## Maintenance

To pin a new commit: download the archive from
`https://codeload.github.com/vinceliuice/<repository>/tar.gz/<commit>`, take its `sha256sum` and
enter both at the top of the script.

## License

BSD-3-Clause
