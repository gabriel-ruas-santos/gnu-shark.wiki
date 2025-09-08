# FAQ

[[Home]]

**No terminal found** → the app switches to **headless** mode and stores the log at `/tmp/gnusk_headless_*.log`.

**AUR helper missing** → the app tries to install `paru`/`yay`; if that fails (and there is no `pamac`), AUR installation is aborted.

**Multilib disabled** → the app offers to enable `[multilib]` automatically (some `lib32-*` packages require it).

**NVIDIA + dkms** → you need **kernel headers**; the app suggests installing suitable candidates.

**Flatpak/Flathub** → the *Flathub* card quickly adds the remote.

**Locale/Language** → PT/EN i18n with safe fallback. Missing keys print in DEBUG logs.
