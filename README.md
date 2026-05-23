# WinTile for GNOME 50+ / Ubuntu 26.04

## Requirements

- GNOME Shell 50 or later
- Ubuntu 26.04 (or any GNOME 50-based distribution)
- Extensions app (`gnome-extensions` or https://extensions.gnome.org)

## Installation (Manual)

1. **Clone or copy this folder** to:
   ```
   ~/.local/share/gnome-shell/extensions/wintile@nowsci.com
   ```

2. **Compile the GSettings schema**:
   ```bash
   cd ~/.local/share/gnome-shell/extensions/wintile@nowsci.com
   glib-compile-schemas schemas
   ```

3. **Restart GNOME Shell** — log out and log back in, or press `Alt+F2`, type `r`, press Enter (Xorg only).

4. **Enable the extension**:
   ```bash
   gnome-extensions enable wintile@nowsci.com
   ```

5. **Open Settings** (optional):
   ```bash
   gnome-extensions prefs wintile@nowsci.com
   ```

## Keybindings

| Shortcut | Action |
|----------|--------|
| `Super` + `Left` | Tile window to the left |
| `Super` + `Right` | Tile window to the right |
| `Super` + `Up` | Maximize or tile to top half |
| `Super` + `Down` | Minimize or restore |
| `Super` + `Ctrl` + `Arrow` | Grow window in that direction |

## Quick Tiling Sequence (3-column grid example)

From a maximized window:

- `Super+Right` → right 2/3
- `Super+Right` → right 1/3
- `Super+Left` → left 2/3
- `Super+Left` → left 1/3

## Troubleshooting

- If keybindings do not work, restart GNOME Shell (log out/in).
- To see debug logs:
  ```bash
  journalctl -f --since today | grep Wintile
  ```
- If the extension fails to load, verify the schema was compiled:
  ```bash
  glib-compile-schemas schemas
  ```
- Ensure the folder name matches the UUID: `wintile@nowsci.com`