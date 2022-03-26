[Auf deutsch lesen](https://github.com/EinApfelBaum/otr-verwaltung3p/wiki/Installation)

## Installation
#### Only OS-versions providing python >= 3.6 are supported.

#### Archlinux AUR:
##### Starting with version 1.0.0b8 the SmartRendering can be done with ffmpeg again (*Preferences->Schneiden->Kodierer* may have to be changed to *ffmpeg*)

[otr-verwaltung3p-dev](https://aur.archlinux.org/packages/otr-verwaltung3p-dev)

[otr-verwaltung3p-dev-git](https://aur.archlinux.org/packages/otr-verwaltung3p-dev-git) (unstable)

[otr-verwaltung3p-vdub](https://aur.archlinux.org/packages/otr-verwaltung3p-vdub/) (necessary for cutting the new HD-format. Needs wine. This is a 32-bit prefix)

#### Debian and Ubuntu:
[otr-verwaltung3p-dev](https://github.com/EinApfelBaum/otr-verwaltung3p/releases)

[otr-verwaltung3p-vdub-1.0.0.deb](https://github.com/gCurse/otr-verwaltung3p-vdub/releases/download/v1.0.0/otr-verwaltung3p-vdub-1.0.0.deb) (necessary for cutting the new HD-format. Needs wine. This is a 32-bit prefix)

#### OpenSuse Leap and maybe Tumbleweed:
You need to have the "Packman" repository enabled.

[otrv3p-install-opensuse_leap-dev.sh](https://raw.githubusercontent.com/gCurse/support/master/otrv3p_installation_scripts/otrv3p-install-opensuse_leap-dev.sh)

##### Installing otr-verwaltung3p-vdub (necessary for cutting the new HD-format. Needs wine. This is a 32-bit prefix):
1. Download [otr-verwaltung3p-vdub-1.0.0.tar.gz](https://github.com/gCurse/otr-verwaltung3p-vdub/archive/v1.0.0.tar.gz) and extract it (`tar -xf otr-verwaltung3p-vdub-1.0.0.tar.gz otr-verwaltung3p-vdub-1.0.0/intern-VirtualDub --strip-components 1`).
2. Copy or move the folder "intern-VirtualDub" to `~/otr-verwaltung3p/data/tools`.
