# Halo Keyboard

Halo Keyboard provides the userspace input integration required by Lenovo Yoga
Book YB1-X9 devices. It converts the Goodix touch surface in the keyboard half
into a virtual keyboard and touchpad, drives the two haptic actuators, and
installs platform-specific input quirks.

The project and Debian package are both named `halo-keyboard`.

## Supported integration

- Lenovo Yoga Book YB1-X90F/L and YB1-X91F/L Halo keyboard surfaces;
- PC-104 and PC-105 keyboard layouts;
- virtual internal touchpad and keyboard devices;
- left and right DRV2604 haptic feedback;
- YB1-X91L Wacom `056A:0169` system-integrated tablet mapping;
- an independent oneshot policy that restores a 20% minimum for the Halo
  keyboard backlight at boot;
- automatic systemd activation through udev.

The Wacom metadata identifies the I2C digitizer as integrated into the system
so Mutter maps it to the built-in display and follows landscape and portrait
rotation. The libinput matrix remains neutral; the former fixed 90-degree
calibration would otherwise rotate the pen a second time in portrait mode.
The definition does not alter the HiDeep display touchscreen or the Goodix
Halo surface.

## Build

Install the build dependencies on Debian or Ubuntu:

```bash
sudo apt install build-essential cmake debhelper devscripts pkgconf systemd-dev
```

Build and test the program:

```bash
make test
```

The codebase follows a conventional split: public headers are under
`include/halo_keyboard/`, implementation files under `src/`, runtime data under
`config/`, and integration files under `udev/`, `libwacom/`, and `systemd/`.
Third-party sources remain isolated in `third_party/` with their original
attribution.

Build the Debian package:

```bash
make deb
```

Build the Debian source package from the committed tree:

```bash
make source
```

## Install

```bash
sudo apt install ../halo-keyboard_1.0.0-7_amd64.deb
sudo reboot
```

The reboot lets udev, libinput, libwacom, and the desktop session reopen every
input device with the packaged databases. Test keyboard keys, touchpad,
haptics, pen directions in landscape and portrait, display touch, and
pen/keyboard mode switching.

## Install on Fedora (unofficial, from the release `.deb`)

The package is built for Debian and Ubuntu. On Fedora the released `.deb` can
be unpacked and installed by hand. Tested on a YB1-X91F with Fedora 45 and the
`1.0.0-9` release. The Debian maintainer scripts are not used, because they
rely on `deb-systemd-helper`, which Fedora does not provide.

```bash
mkdir -p /tmp/halo-deb/root && cd /tmp/halo-deb
B=https://github.com/Yoga-Book/Halo-Keyboard/releases/download/v1.0.0-9
curl -fLO $B/halo-keyboard_1.0.0-9_amd64.deb && curl -fLO $B/SHA256SUMS
sha256sum -c SHA256SUMS
ar x halo-keyboard_1.0.0-9_amd64.deb
tar -xf data.tar.zst -C root
cd root
sudo install -D -m 0755 usr/sbin/halo-keyboard-handler /usr/sbin/halo-keyboard-handler
sudo install -D -m 0755 usr/libexec/halo-keyboard/ensure-backlight-minimum /usr/libexec/halo-keyboard/ensure-backlight-minimum
sudo install -D -m 0644 usr/lib/systemd/system/halo-keyboard.service /usr/lib/systemd/system/halo-keyboard.service
sudo install -D -m 0644 usr/lib/systemd/system/halo-keyboard-backlight.service /usr/lib/systemd/system/halo-keyboard-backlight.service
sudo install -D -m 0644 usr/lib/udev/rules.d/60-halo-keyboard.rules /usr/lib/udev/rules.d/60-halo-keyboard.rules
sudo install -D -m 0644 usr/lib/udev/hwdb.d/61-halo-keyboard.hwdb /usr/lib/udev/hwdb.d/61-halo-keyboard.hwdb
sudo install -D -m 0644 usr/share/libwacom/wacom-yoga-book.tablet /usr/share/libwacom/wacom-yoga-book.tablet
sudo mkdir -p /etc/halo-keyboard/layouts
sudo install -m 0644 etc/halo-keyboard/*.csv /etc/halo-keyboard/
sudo install -m 0644 etc/halo-keyboard/layouts/* /etc/halo-keyboard/layouts/
sudo ln -sfn layouts/YB1-X9x-pc105.csv /etc/halo-keyboard/layout.csv
sudo restorecon -R /usr/sbin/halo-keyboard-handler /usr/libexec/halo-keyboard \
  /usr/lib/systemd/system/halo-keyboard*.service /usr/lib/udev /usr/share/libwacom \
  /etc/halo-keyboard
sudo systemd-hwdb update
sudo udevadm control --reload-rules
sudo systemctl daemon-reload
sudo systemctl enable --now halo-keyboard-backlight.service
sudo udevadm trigger --subsystem-match=input --action=change
```

`halo-keyboard.service` is started by the udev rule when the keyboard half is
active, so only the backlight service is enabled by hand. Use
`YB1-X9x-pc104.csv` instead for an ANSI keyboard (see "Configuration"). The
`ExecStartPre` `udevadm settle` of `halo-keyboard.service` may log
"Permission denied" because of the service sandbox; it is optional and
harmless. Haptics need a kernel with the DRV2604 driver and are not available
on the stock Fedora kernel. Reboot, or switch between pen and keyboard mode, to
check typing and the pen.

To remove the installation, delete the files listed above and run
`sudo systemd-hwdb update && sudo udevadm control --reload-rules`.

## Configuration

Configuration is stored in `/etc/halo-keyboard/`:

- `hardware.csv`: physical Goodix geometry and rotation;
- `touchpad.csv`: virtual touchpad rectangle;
- `layouts/`: supplied keyboard layouts;
- `layout.csv`: active layout, created by the package installer.

The packaged service passes this directory explicitly. For diagnostics or
development, `halo-keyboard-handler --config-directory DIR` can read an
alternate complete configuration without changing the process working
directory.

To select the PC-104 layout:

```bash
sudo ln -sfn layouts/YB1-X9x-pc104.csv /etc/halo-keyboard/layout.csv
sudo systemctl restart halo-keyboard.service
```

## Migration from `touch-keyboard`

The Debian package declares `Provides`, `Conflicts`, and `Replaces` for
`touch-keyboard`. Package installation removes the old binary package before
activating Halo Keyboard. If `/etc/touch_keyboard/layout.csv` still exists, the
maintainer script copies its resolved content into the new configuration.

The package never removes unrelated files from `/etc/touch_keyboard`. After
successful validation, obsolete configuration can be archived manually.

## Scope

Halo Keyboard owns keyboard-half input translation, haptics, and associated
udev, hwdb, and libwacom integration, including the backlight of that physical
keyboard. Mutter remains responsible for display policy and for applying the
current display transform to the mapped pen. Kernel drivers, audio/UCM,
sensors, and other Yoga Book platform services remain in their respective
projects.

The handler validates configuration before starting two supervised workers,
one for the virtual keyboard and one for the virtual touchpad. If either worker
fails, the service exits so systemd can restart the complete input stack.

See [ATTRIBUTION.md](ATTRIBUTION.md) and [LICENSE](LICENSE) for provenance and
licensing.
