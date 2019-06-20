[Auf deutsch lesen](https://github.com/EinApfelBaum/otr-verwaltung3p/wiki/Installation-und-Update)
## Installation
Download the installation script: Rightclick - Save link as...

Debian, Ubuntu, Mint etc. : [otrv3p-install-deb.sh](https://raw.githubusercontent.com/gCurse/support/master/otrv3p_installation_scripts/otrv3p-install-deb.sh)

Artixlinux, Archlinux, Manjaro etc. : [otrv3p-install-arch.sh](https://raw.githubusercontent.com/gCurse/support/master/otrv3p_installation_scripts/otrv3p-install-arch.sh)

OpenSuse Leap 15 (The "Packman" repository needs to be activated): [otrv3p-install-opensuse_leap.sh](https://raw.githubusercontent.com/gCurse/support/master/otrv3p_installation_scripts/otrv3p-install-opensuse_leap.sh)

After downloading make the script executable: `chmod u+x <scriptname>` or in the filemanager `Rightclick -> Properties`. Open a terminal in the script's folder an execute it: `./<scriptname>`. The script must not be executed as root.

The script will install all dependencies and then clone the otr-verwaltung3p repository into ~/otr-verwaltung3p.
A desktop file will be created in ~/.local/share/applications.

## Updating the program
Open a terminal in the folder ~/otr-verwaltung3p and issue the command: `git pull`
### Oops, I updated and the program doesn't work as expected
Open a terminal in the folder ~/otr-verwaltung3p and issue the command: `git reset --hard HEAD~1` to go back to the previous version.

After a reset you can always update to the latest version with `git pull`.