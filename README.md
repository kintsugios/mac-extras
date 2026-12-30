# kintsugios-mac-extras

KintsugiOS sieht aus wie macOS Tahoe, liefert aber keine Apple-Grafiken aus: Das
ISO entfernt aus dem MacTahoe-Icon-Theme das Apple-Logo und die Icons, die
Apples App-Icons nachbilden (Finder, App Store, Fotos, Safari,
Systemeinstellungen, Rechner). An ihre Stelle treten die Icons von Linux Mint.

`kintsugios-mac-extras` holt sie für Nutzer, die das ausdrücklich wollen, zurück.

**Dieses Repo enthält keine Apple-Grafiken.** Das Werkzeug lädt die Dateien erst
beim Nutzer herunter, unverändert aus den Repos ihres Autors
([vinceliuice](https://github.com/vinceliuice)), fest auf einen Commit
und per sha256 geprüft. Stimmt eine Prüfsumme nicht, ändert es nichts.

Apple und das Apple-Logo sind Marken der Apple Inc. KintsugiOS ist nicht mit
Apple verbunden.

## Benutzung

```sh
kintsugios-mac-extras install              # Apple-Logo und Apple-Icons
kintsugios-mac-extras install --wallpaper  # dazu die Tahoe-Hintergrundbilder
kintsugios-mac-extras install --wallpaper --keep-logo  # alles, aber mit dem Logo von KintsugiOS
kintsugios-mac-extras status
kintsugios-mac-extras remove               # alles zurück wie vorher
```

Zwischen den Stufen lässt sich jederzeit wechseln: `install` einfach mit anderen
Optionen erneut ausführen.

Die ISO bringt das Werkzeug mit. Wer im Installer auf der Software-Seite eine der
beiden macOS-Stufen wählt (mit KintsugiOS-Logo oder mit Apple-Logo), bekommt es
bei der ersten Anmeldung automatisch ausgeführt.

Als normaler Benutzer ausführen, nicht als root: Alles gilt nur für diesen
Benutzer. `install` zeigt vorher einen Hinweis und fragt nach (`--yes`
überspringt das).

## Was passiert

| Was | Wie |
|---|---|
| Apple-Icons | Aus [MacTahoe-icon-theme](https://github.com/vinceliuice/MacTahoe-icon-theme) (GPL-3.0), demselben Commit wie im ISO, werden genau die Icons genommen, die das ISO entfernt, samt allen Namen, die darauf verweisen (z. B. `nemo` → Finder, `mintinstall` → App Store). Sie landen als eigenes, kleines Icon-Theme `MacTahoe-original`, `-dark` und `-light` in `~/.local/share/icons`. Es erbt alles andere vom installierten MacTahoe. Das aktive Icon-Theme wird auf die passende Variante umgestellt (Cinnamon und GTK 4). |
| Apple-Logo im globalen Menü | Einstellung `logo-icon` von `global-menu@kintsugios` → `start-here-symbolic`. Cinnamon wird über D-Bus (`org.Cinnamon.updateSetting`) benachrichtigt, das Logo wechselt sofort. |
| Tahoe-Hintergrundbilder (`--wallpaper`) | `MacTahoe-day.jpeg` und `MacTahoe-night.jpeg` aus [MacTahoe-gtk-theme](https://github.com/vinceliuice/MacTahoe-gtk-theme) nach `~/.local/share/backgrounds/kintsugios-mac-extras/`. Die Nacht-Variante wird zum Hintergrund. |

Die vorherigen Werte stehen in `~/.local/state/kintsugios-mac-extras/state.json`.
`remove` setzt sie zurück, aber nur dort, wo der Nutzer seitdem nichts selbst
geändert hat, und löscht alle heruntergeladenen Dateien.

## Voraussetzungen

- KintsugiOS bzw. Cinnamon mit dem MacTahoe-Icon-Theme als aktivem Icon-Theme
  (sonst bricht `install` mit einer Meldung ab)
- `python3` mit PyGObject (in Linux Mint vorhanden), Internetzugang

## Pflege

Ändert `kintsugios-look` die Liste der entfernten Icons (`APPLE_LOOKALIKES` in
`tools/make-theme.sh`) oder den Commit des Icon-Themes, muss beides hier in
`kintsugios-mac-extras` nachgezogen werden, sonst passt das Overlay nicht.

Neuen Commit festlegen: Archiv von
`https://codeload.github.com/vinceliuice/MacTahoe-icon-theme/tar.gz/<commit>`
laden, `sha256sum` bilden, beides oben im Skript eintragen.
