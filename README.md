# Budgie 10.10.4 on Artix Linux with dinit

## Status

Successfully installed and verified:

- Desktop: Budgie 10.10.4
- Session: Wayland
- Compositor: labwc 0.20.3
- Session manager: budgie-session 1.0.1
- Control Center: budgie-control-center 2.1.3
- Desktop services: budgie-desktop-services 1.0.3
- Network applet: network-manager-applet 1.37.0
- Init: dinit with `elogind-dinit` preserved
- AUR: not used

Verified running processes included `labwc`, `budgie-panel`, `nm-applet`, `org.buddiesofbudgie.Services`, and the labwc bridge.

## Important notes

- Budgie packages are not available in the enabled Artix repositories. Build them from source.
- Budgie 10.10+ is Wayland-only and uses labwc, not magpie.
- Do not install `seatd-dinit` alongside `elogind-dinit`; they conflict through `init-logind`.
- `magpie` is only used here to install shared Mutter GSettings schemas. It is not Budgie 10.10's compositor.
- `pkg-config` is provided by the `pkgconf` package.
- `python-systemd` is intentionally omitted. Budgie Desktop is built with `-Dwith-runtime-dependencies=false`.
- Source-installed components are not tracked by pacman and will not be updated by `pacman -Syu`.

## 1. Verify the base system

```bash
ps -p 1 -o comm=
sudo pacman -S pkgconf
pkg-config --modversion libelogind
```

Expected PID 1: `dinit`.

## 2. Install initial build dependencies

```bash
sudo pacman -S --needed base-devel git meson ninja sassc vala \
  accountsservice gnome-settings-daemon gtk-layer-shell ibus intltool \
  libgee libpeas-2 libxfce4windowing zenity
```

Additional dependencies required by the magpie build:

```bash
sudo pacman -S --needed gobject-introspection glib2-devel sysprof
```

Dependency mapping:

| Missing item | Package |
|---|---|
| `pkg-config` | `pkgconf` |
| `g-ir-scanner` | `gobject-introspection` |
| `glib-mkenums` | `glib2-devel` |
| `org.gnome.Sysprof3.Profiler.xml` | `sysprof` |

## 3. Build magpie for shared Mutter schemas

```bash
cd "$HOME"
[ -d magpie ] || git clone --depth 1 \
  https://github.com/BuddiesOfBudgie/magpie.git
cd magpie

rm -rf build
arch-meson . build \
  -Degl_device=true \
  -Dsystemd=false \
  -Dwith_shared_components=true

ninja -C build
sudo ninja -C build install
sudo ldconfig
```

This installs `org.gnome.mutter.gschema.xml` and `org.gnome.mutter.wayland.gschema.xml`.

## 4. Install Wayland and Budgie dependencies

```bash
sudo pacman -S --needed \
  labwc xorg-xwayland \
  xdg-desktop-portal-gtk xdg-desktop-portal-wlr \
  accountsservice alsa-lib cairo gammastep git glib2-devel \
  gnome-desktop gnome-settings-daemon gobject-introspection grim \
  gsettings-desktop-schemas gstreamer gtk-layer-shell gtk3 gtklock \
  libcanberra libgee libgtop libnotify libpeas-2 libpulse \
  libxfce4windowing mesa-utils meson ninja polkit \
  python-dbus python-gobject python-psutil sassc slurp \
  swaybg swayidle upower util-linux-libs vala wlopm
```

Do not add `seatd-dinit`; keep `elogind-dinit`.

## 5. Build budgie-session 1.0.1

```bash
cd "$HOME"
git clone --depth 1 --branch v1.0.1 \
  https://github.com/BuddiesOfBudgie/budgie-session.git
cd budgie-session

sudo pacman -S --needed xtrans

arch-meson . build \
  --sysconfdir=/etc \
  -Dsystemd=false \
  -Dsystemd_session=disable \
  -Dsystemd_journal=false \
  -Dman=false

ninja -C build
sudo ninja -C build install
```

The Artix package providing `xtrans.pc` is `xtrans`, not `xorg-xtrans`.

## 6. Build budgie-desktop 10.10.4

```bash
cd "$HOME"
git clone --depth 1 --branch v10.10.4 \
  https://github.com/BuddiesOfBudgie/budgie-desktop.git
cd budgie-desktop
git submodule update --init

arch-meson . build \
  --sysconfdir=/etc \
  -Dwith-gtk-doc=false \
  -Dwith-runtime-dependencies=false

ninja -C build
sudo ninja -C build install
```

This installs `/usr/share/wayland-sessions/budgie-desktop.desktop`, `startbudgielabwc`, the Budgie panel, daemon, applets, Raven, and labwc bridge.

## 7. Build budgie-control-center 2.1.3

```bash
cd "$HOME"
git clone --depth 1 --branch v2.1.3 \
  https://github.com/BuddiesOfBudgie/budgie-control-center.git
cd budgie-control-center
git submodule update --init

sudo pacman -S --needed libhandy gcr libpwquality libnma gsound

arch-meson . build \
  --sysconfdir=/etc \
  -Dwayland=true \
  -Ddocumentation=false

ninja -C build
sudo ninja -C build install
```

The build uses the included `gvc` and `tecla` subprojects.

Additional dependency mapping:

| Missing dependency | Artix package |
|---|---|
| `libhandy-1` | `libhandy` |
| `gcr-base-3` | `gcr` |
| `pwquality` | `libpwquality` |
| `libnma` | `libnma` |
| `gsound` | `gsound` |

## 8. Build budgie-desktop-services

The GitHub mirror was not publicly accessible. Use the upstream forge.

### Install CMake and Qt/KDE dependencies

```bash
sudo pacman -S --needed \
  cmake ninja qt6-base qt6-wayland kwayland extra-cmake-modules
```

### Build toml11 from source

`toml11` is not available in the Artix repositories.

```bash
cd "$HOME"
git clone --depth 1 https://github.com/ToruNiina/toml11.git
cd toml11

cmake -S . -B build -G Ninja \
  -DCMAKE_INSTALL_PREFIX=/usr \
  -DCMAKE_BUILD_TYPE=Release

cmake --build build
sudo cmake --install build
```

### Build budgie-desktop-services

```bash
cd "$HOME"
GIT_TERMINAL_PROMPT=0 git clone \
  https://forge.moderndesktop.dev/BuddiesOfBudgie/budgie-desktop-services.git
cd budgie-desktop-services

cmake -S . -B build -G Ninja \
  -DCMAKE_INSTALL_PREFIX=/usr \
  -DCMAKE_BUILD_TYPE=Release \
  -DINSTALL_DESKTOP_FILE=ON \
  -DINSTALL_SERVICE_FILES=OFF \
  -DINSTALL_LABWC=ON

cmake --build build
sudo cmake --install build
```

`INSTALL_SERVICE_FILES=OFF` prevents installation of a systemd user unit. `INSTALL_LABWC=ON` installs the labwc autostart integration.

## 9. Build network-manager-applet 1.37.0

```bash
cd "$HOME"
GIT_TERMINAL_PROMPT=0 git clone --depth 1 \
  https://github.com/GNOME/network-manager-applet.git
cd network-manager-applet

sudo pacman -S --needed libappindicator-gtk3

arch-meson . build -Dselinux=false
ninja -C build
sudo ninja -C build install
```

SELinux support is disabled because SELinux is not used on this VM.

## Add Power button and restart mapping to functions.
```bash
cd "$HOME/budgie-session"
cp -n gnome-session/gsm-system.c gnome-session/gsm-system.c.before-prepare-fix

python3 - <<'PY'
from pathlib import Path

p = Path("gnome-session/gsm-system.c")
s = p.read_text()

if "null_prepare_shutdown" not in s:
    s = s.replace(
        "#include <glib/gi18n.h>",
        "#include <glib/gi18n.h>\n#include <stdlib.h>"
    )
    s = s.replace(
        "static void do_nothing (void) { }",
        """static void do_nothing (void) { }

static void null_prepare_shutdown (GsmSystem *self, gboolean restart)
{
        int status = system (restart ? "/usr/bin/loginctl reboot" : "/usr/bin/loginctl poweroff");
        if (status != 0)
                g_signal_emit_by_name (self, "shutdown-prepared", FALSE);
}"""
    )
    s = s.replace(
        "iface->prepare_shutdown  = (void *) do_nothing;",
        "iface->prepare_shutdown  = (void *) null_prepare_shutdown;"
    )
    p.write_text(s)
PY

grep -n -A8 'null_prepare_shutdown' gnome-session/gsm-system.c

ninja -C build
sudo ninja -C build install
```
Reboot

## Verify power support

```bash
gdbus call --system --dest org.freedesktop.login1 \
  --object-path /org/freedesktop/login1 \
  --method org.freedesktop.login1.Manager.CanPowerOff

gdbus call --system --dest org.freedesktop.login1 \
  --object-path /org/freedesktop/login1 \
  --method org.freedesktop.login1.Manager.CanReboot
```

## 10. Enable SDDM and reboot

```bash
pacman -Q sddm || sudo pacman -S sddm
sudo dinitctl --offline enable sddm
sudo reboot
```

At SDDM, select **Budgie** in the session menu.

## 11. Verify the installation

```bash
echo "$XDG_CURRENT_DESKTOP"
echo "$XDG_SESSION_TYPE"
fastfetch
command -v nm-applet
ps -ef | grep -E 'labwc|budgie-panel|nm-applet|org.buddiesofbudgie.Services' | grep -v grep
```

Expected:

```text
Budgie
wayland
/usr/bin/nm-applet
```

`fastfetch` should report similar to:

```text
Desktop Environment: Budgie 10.10.4
Window Manager: labwc 0.20.3 (Wayland)
```

Manual checks:

- Panel loads and applets appear
- Applications launch
- Budgie Control Center opens
- Network indicator appears
- Lock screen works with `gtklock`

## Source components

| Component | Version | Source |
|---|---:|---|
| magpie | 0.9.4 | `BuddiesOfBudgie/magpie` |
| budgie-session | 1.0.1 | GitHub tag `v1.0.1` |
| budgie-desktop | 10.10.4 | GitHub tag `v10.10.4` |
| budgie-control-center | 2.1.3 | GitHub tag `v2.1.3` |
| budgie-desktop-services | 1.0.3 | `forge.moderndesktop.dev` |
| toml11 | main branch | `ToruNiina/toml11` |
| network-manager-applet | 1.37.0 | GNOME GitHub mirror |

## Maintenance and rollback

- Plasma was not removed. Select **Plasma** at SDDM to roll back the desktop.
- Source-installed components are not tracked by pacman and will not be updated by `pacman -Syu`; rebuild them when updating.
- For reproducibility, pin `toml11`, `magpie`, `budgie-desktop-services`, and `network-manager-applet` to specific commits rather than building moving branches.
