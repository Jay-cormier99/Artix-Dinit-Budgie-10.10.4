Budgie 10.10.4 on Artix Linux with dinit — Post-Install Playback
Result

Successfully installed and verified:

    Desktop: Budgie 10.10.4
    Session: Wayland
    Compositor: labwc 0.20.3
    Session manager: budgie-session 1.0.1
    Control Center: budgie-control-center 2.1.3
    Desktop services: budgie-desktop-services 1.0.3
    Network applet: network-manager-applet 1.37.0
    Init: dinit with elogind-dinit preserved
    AUR: not used

Verified processes included labwc, budgie-panel, nm-applet, org.buddiesofbudgie.Services, and the labwc bridge.
Important corrections to the original playbook

    Budgie packages are not available in the enabled Artix repositories. Do not run:

    sudo pacman -S budgie-desktop budgie-session budgie-screensaver budgie-control-center

    Budgie 10.10+ is Wayland-only and uses labwc, not magpie.

    Do not install seatd-dinit alongside elogind-dinit. They conflict through init-logind. Keep elogind-dinit; the base seatd package was installed as a labwc dependency without enabling a replacement init-logind service.

    magpie --version is not a valid installation check. The standalone executable is optional; Budgie 10.10 does not use magpie as its compositor.

    pkg-config is provided by pkgconf.

    python-systemd was intentionally omitted. Budgie Desktop was configured with:

    -Dwith-runtime-dependencies=false

1. Base verification

ps -p 1 -o comm=
sudo pacman -S pkgconf
pkg-config --modversion libelogind

Expected PID 1: dinit.

elogind-dinit was already installed.
2. Initial build dependencies

sudo pacman -S --needed base-devel git meson ninja sassc vala \
  accountsservice gnome-settings-daemon gtk-layer-shell ibus intltool \
  libgee libpeas-2 libxfce4windowing zenity

Additional dependencies discovered during the magpie build:

sudo pacman -S --needed gobject-introspection glib2-devel sysprof

    gobject-introspection supplies g-ir-scanner.
    glib2-devel supplies glib-mkenums, glib-genmarshal, and gdbus-codegen.
    sysprof supplies org.gnome.Sysprof3.Profiler.xml.

3. Magpie shared schemas

Budgie 10.10 does not use magpie as its compositor. Magpie was rebuilt only to install the shared Mutter GSettings schemas required by Budgie.

cd "$HOME/magpie"
rm -rf build
arch-meson . build \
  -Degl_device=true \
  -Dsystemd=false \
  -Dwith_shared_components=true
ninja -C build
sudo ninja -C build install
sudo ldconfig

This installed:

    org.gnome.mutter.gschema.xml
    org.gnome.mutter.wayland.gschema.xml
    Other shared Mutter support files

mutter-common was not available under that package name, so the magpie shared components were used instead.
4. Wayland and Budgie dependencies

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

Notable installed packages included:

    labwc
    seatd — base package only, not seatd-dinit
    wlroots0.20
    gtklock
    gammastep, grim, slurp, swaybg, swayidle, wlopm
    xdg-desktop-portal-wlr
    Python D-Bus, GObject, and psutil modules

5. budgie-session 1.0.1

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

The Artix package providing xtrans.pc is xtrans, not xorg-xtrans.
6. budgie-desktop 10.10.4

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

This installed:

    /usr/share/wayland-sessions/budgie-desktop.desktop
    startbudgielabwc
    Budgie panel, daemon, applets, Raven, and labwc bridge

7. budgie-control-center 2.1.3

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

The build automatically used the included gvc and tecla subprojects.

Additional dependency mapping:
Missing dependency
	
Artix package
libhandy-1
	libhandy
gcr-base-3
	gcr
pwquality
	libpwquality
libnma
	libnma
gsound
	gsound
8. budgie-desktop-services

The GitHub mirror was not publicly accessible. The upstream source was cloned from forge.moderndesktop.dev.
Install CMake and Qt/KDE dependencies

sudo pacman -S --needed \
  cmake ninja qt6-base qt6-wayland kwayland extra-cmake-modules

Build toml11 from source

toml11 was not available in the Artix repositories.

cd "$HOME"
git clone --depth 1 https://github.com/ToruNiina/toml11.git
cd toml11

cmake -S . -B build -G Ninja \
  -DCMAKE_INSTALL_PREFIX=/usr \
  -DCMAKE_BUILD_TYPE=Release

cmake --build build
sudo cmake --install build

Build budgie-desktop-services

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

INSTALL_SERVICE_FILES=OFF prevents installation of a systemd user unit. INSTALL_LABWC=ON installs the labwc autostart integration.
9. network-manager-applet 1.37.0

The networkmanager-applet package was not available in the Artix repositories, so it was built from GNOME’s public mirror.

cd "$HOME"
GIT_TERMINAL_PROMPT=0 git clone --depth 1 \
  https://github.com/GNOME/network-manager-applet.git
cd network-manager-applet

sudo pacman -S --needed libappindicator-gtk3

arch-meson . build -Dselinux=false
ninja -C build
sudo ninja -C build install

SELinux support was disabled because SELinux is not used on this VM.
10. Enable SDDM and reboot

pacman -Q sddm || sudo pacman -S sddm
sudo dinitctl --offline enable sddm
sudo reboot

At SDDM, select Budgie in the session menu.
11. Verification

echo "$XDG_CURRENT_DESKTOP"
echo "$XDG_SESSION_TYPE"
fastfetch
command -v nm-applet
ps -ef | grep -E 'labwc|budgie-panel|nm-applet|org.buddiesofbudgie.Services' | grep -v grep

Expected:

Budgie
wayland
/usr/bin/nm-applet

fastfetch reported:

Desktop Environment: Budgie 10.10.4
Window Manager: labwc 0.20.3 (Wayland)

Recommended manual checks:

    Panel loads and applets appear
    Applications launch
    Budgie Control Center opens
    Network indicator appears
    Lock screen works with gtklock

Source components
Component
	
Version
	
Source
magpie
	0.9.4
	GitHub BuddiesOfBudgie/magpie
budgie-session
	1.0.1
	GitHub tag v1.0.1
budgie-desktop
	10.10.4
	GitHub tag v10.10.4
budgie-control-center
	2.1.3
	GitHub tag v2.1.3
budgie-desktop-services
	1.0.3
	forge.moderndesktop.dev
toml11
	main branch
	GitHub ToruNiina/toml11
network-manager-applet
	1.37.0
	GNOME GitHub mirror
Maintenance notes

    Plasma was not removed. Select Plasma at SDDM to roll back the desktop.
    Source-installed components are not tracked by pacman and will not be updated by pacman -Syu; rebuild them when updating.
    For reproducibility, pin toml11, magpie, budgie-desktop-services, and network-manager-applet to specific commits rather than building moving branches.
