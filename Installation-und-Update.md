[Read in english](https://github.com/EinApfelBaum/otr-verwaltung3p/wiki/Installation-and-update_en)
## Installation
Das passende Installationsskript bitte mit Rechtsklick - Ziel speichern unter... / Save link as... herunterladen:

Debian, Ubuntu, Mint usw. : [otrv3p-install-deb.sh](https://raw.githubusercontent.com/gCurse/support/master/otrv3p_installation_scripts/otrv3p-install-deb.sh)

Artixlinux, Archlinux, Manjaro usw. : [otrv3p-install-arch.sh](https://raw.githubusercontent.com/gCurse/support/master/otrv3p_installation_scripts/otrv3p-install-arch.sh)

OpenSuse Leap 15 (erfordert die Aktivierung des "Packman" repository): [otrv3p-install-opensuse_leap.sh](https://raw.githubusercontent.com/gCurse/support/master/otrv3p_installation_scripts/otrv3p-install-opensuse_leap.sh)

Nach dem Download muss das Skript ausführbar gemacht werden: `chmod u+x <skriptname>` oder im Dateimanager (Rechtsklick - Eigenschaften o.ä.). Dann ein Terminal im Skriptverzeichnis öffnen und das Skript mit `./<skriptname>` starten. Das Skript darf nicht als root ausgeführt werden.

Das Installationsskript wird die benötigten Abhängigkeiten installieren (sudo erforderlich) und otr-verwaltung3p in das Verzeichnis ~/otr-verwaltung3p herunterladen (genauer gesagt: clonen). Ein Starter (.desktop Datei) wird im Verzeichnis ~/.local/share/applications erzeugt.

Das Programm kann dann über das Menü gestartet werden.
## Update des Programmes
Im Verzeichnis ~/otr-verwaltung3p folgenden Befehl ausführen: `git pull`
### Uups, ich habe aktualisiert und das Programm funktioniert nicht mehr
Im Verzeichnis ~/otr-verwaltung3p folgenden Befehl ausführen: `git reset --hard HEAD~1`

Zurück zur neusten Version kommt man wieder mit `git pull`