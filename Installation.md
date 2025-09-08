# Installation

[[Home]]

## Runtime requirements
- **Python** 3.8+
- **GTK 3** (PyGObject)
- System tools depending on what you use (e.g., `pacman`, `flatpak`)

## Run from source
```bash
sudo pacman -S --needed python python-gobject gtk3
python3 gnu_shark.py
```

## Packaging with PyInstaller
The code supports frozen execution (`sys._MEIPASS`). Example:
```bash
pyinstaller -n gnushark -F --add-data "icons:icons" gnu_shark.py
```
> Adjust `--add-data` to your project structure (icons and UI assets).

## System integration (.desktop, icons, polkit)
- **App ID**: `org.gnushark.GNUShark`
- **Icon**: theme name `org.gnushark.GNUShark` or a local file in `icons/` (the app adds the search path)
- **Polkit**: the policy `org.gnushark.runroot` and wrapper `/usr/libexec/gnushark-runroot` are created/updated **on demand** by the app

## Quick run
```bash
./gnu_shark.py
# shortcuts: Ctrl+Q (quit), F1 (About)
```

