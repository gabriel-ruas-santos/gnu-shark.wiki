# Action Map

[[Home]]

> Summary of pre-configured actions and their main packages.

| ID | Label | Packages | Exec | Flatpak |
|---|---|---|---|---|
| `intel-mesa` | Intel Mesa | `mesa`, `vulkan-intel`, `lib32-vulkan-intel`, `vulkan-icd-loader`, `lib32-vulkan-icd-loader` | – | – |
| `nvidia-driver` | NVIDIA Proprietary | see [[Flows]] | – | – |
| `amd-mesa` | AMD Mesa/RADV | `mesa`, `vulkan-radeon`, `lib32-vulkan-radeon`, `vulkan-icd-loader`, `lib32-vulkan-icd-loader` | – | – |
| `gamemode` | GameMode | `gamemode`, `lib32-gamemode` | – | – |
| `tuned-performance` | Tuned | `tuned` | – | – |
| `cpupower-performance` | cpupower | `cpupower` | – | – |
| `zram` | ZRAM | `zram-generator` | – | – |
| `preload` | Preload | `preload` | – | – |
| `steam` | Steam | `steam` | `steam` | `com.valvesoftware.Steam` |
| `lutris` | Lutris | `lutris` | `lutris` | `net.lutris.Lutris` |
| `heroic` | Heroic | `heroic-games-launcher` | `heroic` | `com.heroicgameslauncher.hgl` |
| `protonplus` | ProtonPlus | `protonplus` | `protonplus` | `com.vysp3r.ProtonPlus` |
| `wine` | Wine | `wine`, `winetricks`, `dxvk-bin`, `vkd3d`, `vkd3d-proton`, `samba` | `winecfg` | – |
| `bottles` | Bottles | `bottles` | `bottles` | `com.usebottles.bottles` |
| `mangohud` | MangoHUD | `mangohud`, `lib32-mangohud` | – | – |
| `steam-acolyte` | Steam Acolyte | `steam-acolyte` | `steam-acolyte` | – |
| `goverlay` | GOverlay | `goverlay` | `goverlay` | – |
| `python-steam` | Python Steam | `python-steam` | – | – |
| `corectrl` | CoreCtrl (AMD) | `corectrl` | `corectrl` | – |
| `gwe` | GWE (NVIDIA) | `gwe`, `greenwithenvy` | `gwe` | `com.leinardi.gwe` |
| `adwsteamgtk` | AdwSteamGtk | `adwsteamgtk` | `adwsteamgtk` | `io.github.Foldex.AdwSteamGtk` |

> **Wine + GStreamer (optional):** after installing `wine`, if multimedia support is missing, the app offers to install `gst-plugins-*` (32/64‑bit).
