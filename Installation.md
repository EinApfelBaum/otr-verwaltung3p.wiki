[Read in english](https://github.com/EinApfelBaum/otr-verwaltung3p/wiki/%5Ben%5D%20Installation)
## Installation
#### Es werden nur Systeme unterstützt, die eine Python-Version >= 3.6 bereitstellen.

#### Für Archlinux im AUR:
##### Ab Version 1.0.0b8 kann das SmartRendering wieder mit ffmpeg erledigt werden (*Einstellungen->Schneiden-> Kodierer* muss evtl. auf *ffmpeg* umgestellt werden).

[otr-verwaltung3p-dev](https://aur.archlinux.org/packages/otr-verwaltung3p-dev)

[otr-verwaltung3p-dev-git](https://aur.archlinux.org/packages/otr-verwaltung3p-dev-git) (instabil)

[otr-verwaltung3p-vdub](https://aur.archlinux.org/packages/otr-verwaltung3p-vdub/) (notwendig zum Schneiden des neuen HD-Formates. Benötigt wine. Dies ist ein 32-bit Prefix)

#### Für Debian und Ubuntu:
[otr-verwaltung3p-dev](https://github.com/EinApfelBaum/otr-verwaltung3p/releases)

[otr-verwaltung3p-vdub-1.0.0-1.deb](https://github.com/gCurse/otr-verwaltung3p-vdub/releases/download/v1.0.0/otr-verwaltung3p-vdub-1.0.0-1.deb) (notwendig zum Schneiden des neuen HD-Formates. Benötigt wine. Dies ist ein 32-bit Prefix)

#### OpenSuse Leap und evtl. Tumbleweed:
Das "Packman" repository muss aktiviert sein.

[otrv3p-install-opensuse_leap-dev.sh](https://raw.githubusercontent.com/gCurse/support/master/otrv3p_installation_scripts/otrv3p-install-opensuse_leap-dev.sh)

##### otr-verwaltung3p-vdub installieren (notwendig zum Schneiden des neuen HD-Formates. Benötigt wine. Dies ist ein 32-bit Prefix):
1. Download [otr-verwaltung3p-vdub-1.0.0.tar.gz](https://github.com/gCurse/otr-verwaltung3p-vdub/archive/v1.0.0.tar.gz) und entpacke es (`tar -zxvf otr-verwaltung3p-vdub-1.0.0.tar.gz otr-verwaltung3p-vdub-1.0.0/intern-VirtualDub --strip-components 1`).
2. Kopiere oder verschiebe den Ordner "intern-VirtualDub" nach `~/otr-verwaltung3p/data/tools`.
