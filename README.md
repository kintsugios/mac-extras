# kintsugios-mac-extras

KintsugiOS looks like macOS Tahoe but ships none of Apple's artwork: the ISO removes the Apple logo from
the MacTahoe icon theme, and the icons that imitate Apple's app icons (Finder, App Store, Photos, Safari,
System Settings, Calculator). The icons of Linux Mint take their place.

`kintsugios-mac-extras` brings them back for users who explicitly want them.

**This repository contains none of Apple's artwork.** The tool downloads the files on the user's
computer, unchanged from the repositories of their author
([vinceliuice](https://github.com/vinceliuice)), pinned to a commit and checked by sha256. If a checksum
does not match, it changes nothing.

Apple and the Apple logo are trademarks of Apple Inc. KintsugiOS is not affiliated with Apple.

## Usage

```sh
kintsugios-mac-extras install              # Apple logo and Apple icons
kintsugios-mac-extras install --wallpaper  # the Tahoe wallpapers too
kintsugios-mac-extras install --wallpaper --keep-logo  # everything, but with the logo of KintsugiOS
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
| Apple icons | From [MacTahoe-icon-theme](https://github.com/vinceliuice/MacTahoe-icon-theme) (GPL-3.0), at the same commit as in the ISO, it takes exactly the icons the ISO removes, with all names that point to them (e.g. `nemo` → Finder, `mintinstall` → App Store). They go to `~/.local/share/icons` as a small icon theme of their own, `MacTahoe-original`, `-dark` and `-light`. It inherits everything else from the installed MacTahoe. The active icon theme is switched to the matching variant (Cinnamon and GTK 4). |
| Apple logo in the global menu | Setting `logo-icon` of `global-menu@kintsugios` → `start-here-symbolic`. Cinnamon is told over D-Bus (`org.Cinnamon.updateSetting`), and the logo changes at once. |
| The Cutefish desktop | The same icon theme is switched on through the service of the desktop, at once. The logo in its menu bar stays KintsugiOS's. |
| Launchpad, volume, Bluetooth, Control Center | The Cutefish desktop reads these from files of its own, in `/usr/share/cutefish-compositor/shell`. `install` puts the icons there with `sudo`, for all users; `dpkg-divert` keeps the originals beside them as `*.desktop`, also over updates. `remove`, or removing the package, brings them back. |
| Tahoe wallpapers (`--wallpaper`) | `MacTahoe-day.jpeg` and `MacTahoe-night.jpeg` from [MacTahoe-gtk-theme](https://github.com/vinceliuice/MacTahoe-gtk-theme) to `~/.local/share/backgrounds/kintsugios-mac-extras/`. The night variant becomes the wallpaper. |

The previous values are in `~/.local/state/kintsugios-mac-extras/state.json`. `remove` restores them, but
only where the user has not changed anything since, and deletes all downloaded files.

## Requirements

- KintsugiOS, or Cinnamon or Cutefish with the MacTahoe icon theme as the active one (otherwise `install` stops with
  a message)
- `python3` with PyGObject (part of Linux Mint), internet access

## Maintenance

If [`kintsugios-look`](https://github.com/kintsugios/look) changes its list of removed icons
(`APPLE_LOOKALIKES` in `tools/make-theme.sh`) or the commit of the icon theme, `kintsugios-mac-extras` has
to follow in both, otherwise the overlay does not fit.

To pin a new commit: download the archive from
`https://codeload.github.com/vinceliuice/MacTahoe-icon-theme/tar.gz/<commit>`, take its `sha256sum` and
enter both at the top of the script.

## License

BSD-3-Clause
