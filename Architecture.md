# Architecture

[[Home]]

## UI & Layout
- `Gtk.Stack` toggles **Main** ↔ **Submenus**
- Two-column grid with unified spacing (`GRID_SP`)
- Header + subtitle (12 pt) and a large main icon
- Reusable `Submenu(Gtk.Box)` component
- Embedded dark CSS theme

## Distro and package managers
- Reads `/etc/os-release` for `ID`, `ID_LIKE`, `PRETTY_NAME`
- `pick_pkg_manager()` returns the first available: `pamac` → `pacman` → `paru` → `yay`

## Hardware detection
- **CPU**: parse `/proc/cpuinfo` or `lscpu` (`intel` / `amd`)
- **GPU**: prefer `lspci`, then `sysfs` (`/sys/class/drm`), with fallback by loaded modules (`lsmod`)
- Incompatible actions are **blocked** per item (Intel/AMD/NVIDIA)

## Internationalization (i18n)
- Language detection order: `GLib.get_language_names()` → env vars (`LANGUAGE`, `LC_ALL`, `LC_MESSAGES`, `LANG`) → `locale.getlocale()`
- Keys are stored **in Portuguese**; the PT→EN dictionary lives in `_TRANSL["en"]`
- The helper `T(pt_text, **fmt)` applies translation and logs missing keys at DEBUG

## Persistence & configuration
- State at `~/.config/gnushark/config.json` (XDG)
- Legacy key cleanup via `clean_legacy_state()`

## Icons & theme
- Custom search path added to `Gtk.IconTheme` (the `icons/` folder)
- Aliases in `ICON_ALIASES`
- `find_local_icon_file()` with fallback to the system theme

## Window sizing & responsiveness
- Heuristic based on monitor **workarea** (`_suggested_window_size`)
- Minimum card sizing tuned by screen height (`adjust_card_sizes_for_screen`)
