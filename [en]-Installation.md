[Auf deutsch lesen](https://github.com/EinApfelBaum/otr-verwaltung3p/wiki/Installation)

## Installation
#### Only OS-versions providing python >= 3.6 are supported.
The current version can cut old OTR files without vdub. Concerning the new HD format there are still problems with the positioning of the cut points. Cutting with vdub is an alternative (*Edit-> Settings->Cut->HD new 2020*: Set this to *intern-vdub*). Of course the package [otr-verwaltung3p-vdub](https://aur.archlinux.org/packages/otr-verwaltung3p-vdub/) must be installed for this. The upcoming version 1.0.0b8 should address this (partially?).

#### Patch for version 1.0.0b7: [otrv3p-1.0.0b7-patch-1.tar.gz](https://github.com/EinApfelBaum/otr-verwaltung3p/releases/download/1.0.0b7/otrv3p-1.0.0b7-patch-1.tar.gz)
* Fixes audio-out-of-sync when cutting AVI-Format
* Fixes Dekodieren und Schneiden: Crash when at least for one file no cutlist is found / Dekodieren: If decoded file already exists.

How to apply:
1. Reinstall otrv3p version 1.0.0b7 (Just in case. Only necessary if you changed a file [Forum](https://www.otrforum.com/showthread.php?74447-OTRVerwaltung3Plus-eine-Portierung-von-OTRVerwaltung-hinzu-Python3-und-Gtk3&p=419534&viewfull=1#post419534).).
2. Download and extract the tarball [otrv3p-1.0.0b7-patch-1.tar.gz](https://github.com/EinApfelBaum/otr-verwaltung3p/releases/download/1.0.0b7/otrv3p-1.0.0b7-patch-1.tar.gz) (e.g. tar -xf otrv3p-1.0.0b7-patch-1.tar.gz). Cd into the extracted folder and run the script with elevated rights (sudo ./apply-otrv3p-1.0.0b7-patch-1.sh).

#### Archlinux AUR:
##### Attention: Cutting does not work with the native Archlinux version of x264 as the ffms-demuxer is missing! I made a new package *x264-extended*: [x264-extended-3.0.159.r2999.296494a-1-x86_64.pkg.tar.xz](https://github.com/gCurse/support/releases/download/0.0.1/x264-extended-3.0.159.r2999.296494a-1-x86_64.pkg.tar.xz), [PKGBUILD](https://github.com/gCurse/pkgbuilds/blob/master/x264-extended/PKGBUILD) (based on *x264-git* aus dem AUR). The upcoming version 1.0.0b8 will address this by using ffmpeg for SmartRendering.

[otr-verwaltung3p-dev](https://aur.archlinux.org/packages/otr-verwaltung3p-dev) (semi-stable)

[otr-verwaltung3p-dev-git](https://aur.archlinux.org/packages/otr-verwaltung3p-dev-git) (unstable)

[otr-verwaltung3p-vdub](https://aur.archlinux.org/packages/otr-verwaltung3p-vdub/) (optional)

#### Debian and Ubuntu:
[otr-verwaltung3p-dev-1.0.0b7](https://github.com/EinApfelBaum/otr-verwaltung3p/releases/download/1.0.0b7/otr-verwaltung3p-dev-1.0.0b7.deb) (semi-stable)

[otr-verwaltung3p-vdub-1.0.0.deb](https://github.com/gCurse/otr-verwaltung3p-vdub/releases/download/v1.0.0/otr-verwaltung3p-vdub-1.0.0.deb) (optional)

#### OpenSuse Leap and maybe Tumbleweed:
You need to have the "Packman" repository enabled.

[otrv3p-install-opensuse_leap-dev.sh](https://github.com/gCurse/support/blob/master/otrv3p_installation_scripts/otrv3p-install-opensuse_leap-dev.sh)

##### Installing otr-verwaltung3p-vdub (optional):
1. Download [otr-verwaltung3p-vdub-1.0.0.tar.gz](https://github.com/gCurse/otr-verwaltung3p-vdub/archive/v1.0.0.tar.gz) and extract it (`tar -xf otr-verwaltung3p-vdub-1.0.0.tar.gz otr-verwaltung3p-vdub-1.0.0/intern-VirtualDub --strip-components 1`).
1. Copy or move the folder "intern-VirtualDub" to `~/otr-verwaltung3p/data/tools`.

Please report issues regarding OpenSuse script here: [otrv3p opensuse install issues](https://github.com/gCurse/support/issues)