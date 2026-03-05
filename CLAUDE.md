# WezTerm Fork

## Overview
Custom WezTerm fork with additional features. Source at `~/wezterm-fork`, installed to `/usr/bin/wezterm`.

## Custom Features (on top of upstream)

### Tab bar buttons (`046bba0`)
- `tab_bar_buttons` config option added to the Rust source
- Allows arbitrary buttons in the integrated title bar with text + action
- Drag-to-reorder tabs and double-click maximize also in this commit

### `tab-activated` event
- Emits a Lua event when the active tab changes
- Single insertion point: `wezterm-gui/src/termwindow/mod.rs` in `activate_tab()`
- Fires for all tab switch methods (keyboard, mouse click, Lua API)
- Handler receives `(window, pane)` like other window events
- Used by the per-tab color scheme system in `~/.wezterm.lua`

## Building

```bash
# Incremental release build (only rebuilds changed crates)
cargo build --release -p wezterm-gui

# Install (copy binary over system one)
sudo cp target/release/wezterm-gui /usr/bin/wezterm-gui
```

Full build (all binaries): `make BUILD_OPTS=--release`

## Config Files

- `~/.wezterm.lua` - Shared config (tracked in computer-setup)
- `~/.wezterm.local.lua` - Machine-specific overrides (not tracked)

## Lua Config Features

- **Session save/restore**: Save/restore tab layout via command palette
- **Tab title encoding**: Shell sets title as `FIDX|BIDX|FOLDER_NAME`, Lua parses and renders with colored symbols
- **Per-tab color schemes**: In-memory tracking, cycle button in tab bar, auto-switches via `tab-activated` event
- **Theme switcher**: Command palette picker + tab bar cycle button
- **Available themes**: Gruvbox Light (default), Catppuccin Latte, One Light, Tomorrow, Catppuccin Mocha

## Syncing with Upstream

Custom changes are kept as clean, atomic commits rebased on top of upstream's main branch. To see what's custom: `git log upstream/main..HEAD`

### Update procedure

```bash
git fetch upstream
git rebase upstream/main
# Fix any conflicts (unlikely — custom changes are small and isolated)
cargo build --release -p wezterm-gui
# Close WezTerm, then:
sudo cp target/release/wezterm-gui /usr/bin/wezterm-gui
# Reopen WezTerm
```

### Conflict-prone files

- `wezterm-gui/src/termwindow/mod.rs` — tab-activated event (1 line in `activate_tab()`), tab bar buttons
