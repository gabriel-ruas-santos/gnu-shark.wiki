# Flows

[[Home]]

## Install source selection (Repos → Flatpak → AUR)
1. Compute missing packages with `pacman -T`.
2. If found in **official repositories**, install via `pacman` / `pamac`.
3. If not, try **Flatpak** (ensure **Flathub** remote).
4. Otherwise, install from **AUR** using `paru` / `yay` / `pamac build` with prompts guarded by `expect_yes_pac`.

> `_resolve_virtual_pkgs()` prevents provider prompts (e.g., `vkd3d-proton` vs `-bin`).

## Privilege escalation & safe PATH
- Modes: `root-euid0` → `root-pkexec` → `root-sudo`
- Polkit wrapper uses a minimal PATH and unsets `BASH_ENV`/`ENV`
- With `sudo`, the app uses `-k` and supports `SUDO_ASKPASS`

## Terminals & headless
- Broad support: `kgx`, `ghostty`, `wezterm`, `foot`, `kitty`, `gnome-terminal`, `alacritty`, etc. (Wayland-friendly preferred on Wayland)
- If no terminal is found: **headless** mode; execution log saved as `/tmp/gnusk_headless_*.log`; a sentinel file coordinates completion

## Assisted multilib
- For items that often require `lib32-*` (Steam, Wine, MangoHUD), the app offers to enable `[multilib]` and run `pacman -Syy`

## NVIDIA flow (headers, dkms, initramfs)
- Kernel variant selection:
  - `-lts` → `nvidia-lts`
  - `-zen` / `-cachyos` / `-hardened` → `nvidia-dkms`
  - default → `nvidia`
- Base packages: `nvidia-utils`, `lib32-nvidia-utils`, `vulkan-icd-loader`, `lib32-vulkan-icd-loader`
- Optional **open** driver preference with `GNUSK_PREFER_NVIDIA_OPEN=1` (`nvidia-open` / `nvidia-open-dkms` when available)
- If `nvidia-dkms` is chosen, the app checks for **kernel headers** and offers to install candidates
- If the `nvidia` module is loaded, the app can **regenerate initramfs** (mkinitcpio/dracut) and optionally prompt to **reboot**

## Post-install tasks
- **GameMode**: enable service and run `gamemoded -t`
- **cpupower**: set governor (`performance`/`schedutil`) and enable service
- **Tuned**: enable service; apply `latency-performance` profile
- **Preload**: enable service

## ZRAM (heuristics)
- Size by RAM:
  - ≤ 4 GiB → 100%
  - ≤ 8 GiB → 75%
  - ≤ 16 GiB → 50%
  - ≤ 64 GiB → 8 GiB
  - > 64 GiB → 16 GiB
- Rounded to 256 MiB multiples; format with `M`/`G`
- Algorithm by CPU core count: `lzo-rle` (≤ 2 cores), `lz4` (≤ 8), `zstd` (> 8)
- `vm.swappiness`: 100 (≤ 8 GiB), 80 (≤ 16 GiB), 60 (> 16 GiB)
- Writes `/etc/systemd/zram-generator.conf` and `/etc/sysctl.d/99-zram-tuning.conf`, reloads, and activates swap

## Flatpak / Flathub
- A dedicated **Flathub** card configures the remote quickly
- Installs with: `flatpak install -y --or-update flathub <APP_ID>`

## AUR helper automation
- Attempts to install **paru** (preferred) or **yay** from official repos or via `pamac build`
- If not possible (and without `pamac`), AUR installation is **aborted** and the UI informs the user
