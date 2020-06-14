[Read in english](https://github.com/EinApfelBaum/otr-verwaltung3p/wiki/Installation-and-update_en)
## Installation
#### Es werden nur Systeme unterstützt, die eine Python-Version >= 3.6 bereitstellen.
Die aktuelle Version kann alte OTR-Dateien auch ohne vdub schneiden. Mit dem neuen HD-Format gibt es noch Probleme bei der Positionierung der Schnittpunkte. Schneiden mit vdub ist eine Alternative ("Bearbeiten-> Einstellungen->Schneiden->HD neu 2020" auf intern-vdub setzen). Dafür muss natürlich das Paket otr-verwaltung3p-vdub installiert sein. Die kommende Version 1.0.0b8 sollte Besserung bringen.
#### Für Archlinux im AUR:
##### Achtung: Das Schneiden funktioniert NICHT mit der nativen Archlinux Version des x264! Ich habe ein neues Paket erstellt: [x264-extended-3.0.159.r2999.296494a-1-x86_64.pkg.tar.xz](https://github.com/gCurse/support/releases/download/0.0.1/x264-extended-3.0.159.r2999.296494a-1-x86_64.pkg.tar.xz), [PKGBUILD](https://github.com/gCurse/pkgbuilds/blob/master/x264-extended/PKGBUILD) (basiert auf *x264-git* aus dem AUR)

[otr-verwaltung3p-dev](https://aur.archlinux.org/packages/otr-verwaltung3p-dev) (semi-stabil)

[otr-verwaltung3p-dev-git](https://aur.archlinux.org/packages/otr-verwaltung3p-dev-git) (instabil)

([otr-verwaltung3p-vdub](https://aur.archlinux.org/packages/otr-verwaltung3p-vdub/))

#### Für Debian und Ubuntu:
[otr-verwaltung3p-dev-1.0.0b7](https://github.com/EinApfelBaum/otr-verwaltung3p/releases/download/1.0.0b7/otr-verwaltung3p-dev-1.0.0b7.deb) (semi-stabil)

([otr-verwaltung3p-vdub-1.0.0.deb](https://github.com/gCurse/otr-verwaltung3p-vdub/releases/download/v1.0.0/otr-verwaltung3p-vdub-1.0.0.deb)) (instabil)

#### OpenSuse Leap und evtl. Tumbleweed:
Das "Packman" repository muss aktiviert sein.

[otrv3p-install-opensuse_leap-dev.sh](https://github.com/gCurse/support/blob/master/otrv3p_installation_scripts/otrv3p-install-opensuse_leap-dev.sh)

##### otr-verwaltung3p-vdub installieren (optional):
1. Download [otr-verwaltung3p-vdub-1.0.0.tar.gz](https://github.com/gCurse/otr-verwaltung3p-vdub/archive/v1.0.0.tar.gz) und entpacke es (`tar -zxvf otr-verwaltung3p-vdub-1.0.0.tar.gz otr-verwaltung3p-vdub-1.0.0/intern-VirtualDub --strip-components 1`).
1. Kopiere oder verschiebe den Ordner "intern-VirtualDub" to `~/otr-verwaltung3p/data/tools`.

Fehler bitte hier melden: [otrv3p-install-opensuse_leap-dev.sh issues](https://github.com/gCurse/support/issues)