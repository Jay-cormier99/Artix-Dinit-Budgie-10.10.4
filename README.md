# Budgie 10.10.4 on Artix Linux with dinit

Budgie on Wayland with labwc, built as pacman packages, without systemd.

## Status

Replayed on a clean VM on 2026-12-31: all six packages built and installed, the Budgie session started, and no package with `systemd` in its name was installed. logind answered `yes` to `CanPowerOff` and `CanReboot`. **Restart and Power Off from the Budgie menu have not yet been confirmed on this replay.**

Tested on Artix with dinit, with KDE Plasma and SDDM already installed. A bare base install has not been tested.

## Versions

| Package | Version | Pinned commit |
|---|---|---|
| toml11 | 4.4.0 | `be08ba2be2a964edcdb3d3e3ea8d100abc26f286` |
| magpie | 0.9.4 | `08258450d05ff23ed9d572a13e9a12727a8230e8` |
| budgie-session | 1.0.1 | `020e5d0f55ee5ac186bcfac8aeb1dd765d275498` |
| budgie-desktop | 10.10.4 | `850d1a20481c77400b4bc580691a1226d3c638c5` |
| budgie-control-center | 2.1.3 | `971ebb7a3e12aeb58b1a036ebd0cc7f2a0e7eb4e` |
| budgie-desktop-services | 1.0.3 | `fcb4aeec470bccd32510dfec3d055f536ff76156` |

`network-manager-applet` and SDDM come from the repositories.

## 1. Check the base system

```bash
ps -p 1 -o comm=          # expect: dinit
sudo pacman -Syu
sudo pacman -S --needed base-devel git
```

## 2. Build and install

Run as your normal user, not root. The order matters. `makepkg` installs each package's dependencies (including `cmake`, `ninja` and `clang`).

```bash
git clone https://github.com/Jay-cormier99/Artix-Dinit-Budgie-10.10.4
cd Artix-Dinit-Budgie-10.10.4
for p in toml11 magpie budgie-session budgie-desktop budgie-control-center budgie-desktop-services; do
  (cd "$p" && makepkg -siC) || { echo "FAILED: $p"; break; }
done
```

## 3. Network applet and SDDM

```bash
sudo pacman -S --needed network-manager-applet sddm sddm-dinit
ls /etc/dinit.d/boot.d/ | grep -E 'sddm|elogind|NetworkManager'
```

If `sddm` is not listed, run `sudo dinitctl --offline enable sddm`. Reboot and select **Budgie** at SDDM.

## 4. Verify

```bash
echo "$XDG_CURRENT_DESKTOP $XDG_SESSION_TYPE"     # Budgie wayland
pgrep -af 'labwc|budgie-panel|nm-applet|buddiesofbudgie'
pacman -Qq | grep -i systemd                      # expect nothing
for m in CanPowerOff CanReboot; do
  gdbus call --system --dest org.freedesktop.login1 \
    --object-path /org/freedesktop/login1 \
    --method org.freedesktop.login1.Manager.$m
done
```

Then check the panel, app launching, Control Center, the network icon, the lock screen, Restart and Power Off.

## The power patch

Without systemd, budgie-session falls back to a system backend whose shutdown step does nothing. `budgie-session/loginctl-power.patch` makes it call `loginctl reboot` or `loginctl poweroff` through elogind. The PKGBUILD applies it for you.

## Notes

- magpie is installed for the Mutter GSettings schemas. The compositor is labwc.
- Keep `elogind-dinit`. Do not add `seatd-dinit`; they conflict.
- `python-systemd` is left out (`-Dwith-runtime-dependencies=false`).
- budgie-desktop-services is built with `INSTALL_SERVICE_FILES=OFF`, so no systemd user unit is installed.
- No AUR packages are needed.

## Updating and removing

`pacman -Syu` does not update these six. Change the commit and `pkgver` in a PKGBUILD, then run `makepkg -siC`. After a major library update they may need a rebuild.

To remove them:

```bash
sudo pacman -Rns budgie-control-center budgie-desktop-services budgie-desktop budgie-session magpie toml11
```

Plasma is left in place and can be selected at SDDM.
