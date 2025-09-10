# Installation

[[Home]]

## Overview
**GNU/Shark** is a GTK UI that makes it easier to install drivers, optimizations, and gaming utilities on Linux. The app uses **polkit** for privileged actions (via `pkexec`) and integrates sources such as official repositories, **Flatpak**, and (optionally) AUR helpers.

## Runtime requirements
- **Linux** with GTK **3** and **PyGObject**
- **Python** 3.8+
- **polkit**, **flatpak**
- Core system utilities: `bash`, `coreutils`, `grep`, `sed`
- (Optional) AUR helpers: `paru`, `yay`
- (Optional) `expect` (to automate `pacman/pamac` prompts)

### Packages by distro (examples)
**Arch/Manjaro**  
```bash
sudo pacman -S --needed python python-gobject gtk3 polkit flatpak bash coreutils grep sed
```
**Debian/Ubuntu**  
```bash
sudo apt update
sudo apt install -y python3 python3-gi gir1.2-gtk-3.0 policykit-1 flatpak   bash coreutils grep sed
```
**Fedora**  
```bash
sudo dnf install -y python3 python3-gobject gtk3 polkit flatpak   bash coreutils grep sed
```

> Tip: Avoid installing `PyGObject` via `pip` on Linux — prefer your distro packages.

---

## Option A — Run from source
Download/extract the tarball and run the main script directly.

```bash
# inside the project directory
chmod +x gnushark.py
./gnushark.py
# shortcuts: Ctrl+Q (quit), F1 (About)
```

**Icons when running locally**: the app looks for icons in system themes and in the path given by `GNUSK_ICONS_DIR`. You can export it to point to the project's `icons/` folder:
```bash
export GNUSK_ICONS_DIR="$PWD/icons"
./gnushark.py
```

---

## Option B — System install (Makefile)
The project ships a `Makefile` that copies the executable, `.desktop`, metainfo, icons, and **polkit** files.

```bash
# install (defaults to /usr)
sudo make install

# remove
sudo make uninstall
```

This will install:
- **Executable**: `gnushark` under `$PREFIX/bin` (default: `/usr/bin`)
- **Icon** (hicolor) and the app icon folder under `/usr/share/gnushark/icons`
- **Desktop file**: `org.gnushark.GNUShark.desktop`
- **Metainfo**: `org.gnushark.GNUShark.metainfo.xml`
- **polkit**: policy `org.gnushark.runroot` and wrapper `/usr/libexec/gnushark-runroot`

After installing, the app will show up in the menu as **GNU/Shark**.

---

## Option C — Arch package (PKGBUILD)
A `PKGBUILD` is included.
```bash
# Requires base-devel and a configured pacman-key
makepkg -si
# or with a helper:
paru -S --needed ./PKGBUILD
# or
yay -S --needed ./PKGBUILD
```

---

## Packaging with PyInstaller (single binary)
The code already handles "frozen" execution (`sys._MEIPASS`). Example build:
```bash
pyinstaller -n gnushark -F --add-data "icons:icons" gnushark.py
# adjust --add-data according to your tree (icons and UI assets)
```
Then distribute the resulting binary; for desktop/icons/polkit integration, also use the `Makefile` or install the files from `packaging/` manually.

---

## System integration (desktop, icons, polkit)
- **App ID**: `org.gnushark.GNUShark`
- **Exec** in `.desktop`: `env GNUSK_ICONS_DIR=/usr/share/gnushark/icons gnushark`
- **Icon**: `org.gnushark.GNUShark` (installed in hicolor) or point `GNUSK_ICONS_DIR`
- **polkit**:
  - Policy: `org.gnushark.runroot`
  - Wrapper: `/usr/libexec/gnushark-runroot`
  - Default action: `auth_admin_keep` (will prompt for graphical authentication via `pkexec`)

---

## Troubleshooting
- **ImportError: gi** → Install your distro packages: `python3-gi`/`python-gobject` and `gtk3`.
- **No icons** when running locally → set `GNUSK_ICONS_DIR="$PWD/icons"`.
- **Privilege failure** → ensure `polkit` is installed/running and the wrapper was installed (via `make install`).

---

## Quick start
```bash
./gnushark.py
```

> Quick tips: Ctrl+Q (quit), F1 (About).