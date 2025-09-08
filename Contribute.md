# Contribute

[[Home]]

## How to add a new item
1. **Icon** (optional): place a file under `icons/` (or use a theme icon). Add an alias to `ICON_ALIASES` if you want a short name.
2. **ACTION_MAP**: create a new entry with `packages` and optionally `exec`, `flatpak`, `alt_packages`.
3. **Submenu**: add the card in one of `open_drivers` / `open_opt` / `open_tools` / `open_repos` / `open_extras`.
4. **Post-steps**: register in `self.POST_STEPS` via `_init_post_steps()` and implement the handler.
5. **Compatibility**: extend `_block_incompatible()` if needed.
6. **Translation**: add the PT key to `_TRANSL["en"]` for English.

## Guidelines
- Python 3.8+, use `typing` and `dataclasses`
- Avoid shell injection: use `shlex.quote` / helpers
- Keep UI strings short and translatable (base language: Portuguese)
