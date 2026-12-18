<div align="center">

# Yazi Configuration

Personal [Yazi](https://github.com/sxyazi/yazi) terminal file manager configuration featuring Gruvbox Dark theming, a custom size-and-mtime linemode, Git status integration, and preinstalled plugins.

![Theme](https://img.shields.io/badge/Flavor-Gruvbox_Dark-b8bb26?style=flat-square&labelColor=282828)
![Plugins](https://img.shields.io/badge/Plugins-7-83a598?style=flat-square&labelColor=282828)
![Config](https://img.shields.io/badge/Config-TOML_%2B_Lua-fe8019?style=flat-square&labelColor=282828)

[Demo](#demo) | [Overview](#overview) | [Plugins and Flavors](#plugins-and-flavors) | [Keybindings](#custom-keybindings) | [Installation](#installation) | [Customization](#customization)

---

## Demo

<img width="1920" height="1043" alt="Yazi configuration demo" src="https://github.com/user-attachments/assets/7e1d1bb2-1574-4ab2-baa2-2b7d4266cab5" />

---

## Overview

| Area | Setting |
| :---: | :---: |
| **Active Flavor** | `gruvbox-dark` (`dracula` is also included and commented out in `theme.toml`) |
| **Linemode** | Custom Lua `size_and_mtime` displaying human-readable size and modified timestamp |
| **Borders and Git** | `full-border` and `git` plugins initialized in `init.lua`, with prepend fetchers for `*` and `*/` |
| **Manager** | `show_hidden = false`, mouse events enabled (`click`, `scroll`, `touch`, `move`) |
| **Preview** | `image_filter = "lanczos3"`, `max_cache = "100M"` |
| **Tasks** | `10` micro workers, `10` macro workers, `bizarre_retry = 3`, `suppress_preload = false` |
| **Image Limits** | `image_alloc = 536870912` (512 MB), `image_bound = [10000, 10000]` |

---

## Repository Structure

| Path | Description |
| :---: | :---: |
| `yazi.toml` | Core settings, openers, PDF rule, preview tuning, task workers, and Git fetchers |
| `keymap.toml` | Prepended keybindings for installed plugins |
| `theme.toml` | Active dark flavor selection |
| `init.lua` | Plugin setup (`full-border`, `git`) and custom `size_and_mtime` linemode |
| `package.toml` | Pinned plugin and flavor dependencies with revisions and hashes |
| `plugins/` | Vendored Yazi plugins |
| `flavors/` | Vendored Yazi color flavors |

---

## Plugins and Flavors

### Plugins

| Plugin | Source | Revision | Purpose |
| :---: | :---: | :---: | :---: |
| `mount` | `yazi-rs/plugins:mount` | `8f1d971` | Interactive disk mount manager |
| `full-border` | `yazi-rs/plugins:full-border` | `8f1d971` | Adds full borders around panes |
| `chmod` | `yazi-rs/plugins:chmod` | `8f1d971` | Change permissions on selected files |
| `zoom` | `yazi-rs/plugins:zoom` | `8f1d971` | Zoom image previews in and out |
| `diff` | `yazi-rs/plugins:diff` | `8f1d971` | Diff selected file against hovered file |
| `jump-to-char` | `yazi-rs/plugins:jump-to-char` | `8f1d971` | Vim-style single-character navigation |
| `git` | `yazi-rs/plugins:git` | `eaf6920` | Displays Git status signs in file listings |

### Flavors

| Flavor | Source | Revision | Status |
| :---: | :---: | :---: | :---: |
| `gruvbox-dark` | `bennyyip/gruvbox-dark` | `e5e1aef` | Active |
| `dracula` | `yazi-rs/flavors:dracula` | `f6b425a` | Available (commented out) |

---

## Custom Keybindings

Prepended under `[[mgr.prepend_keymap]]` in `keymap.toml`.

| Key | Action | Description |
| :---: | :---: | :---: |
| `M` | `plugin mount` | Open mount manager |
| `C` then `E` | `plugin chmod` | Chmod on selected files |
| `+` | `plugin zoom 1` | Zoom in hovered file |
| `-` | `plugin zoom -1` | Zoom out hovered file |
| `Ctrl + d` | `plugin diff` | Diff selected file with hovered file |
| `F` | `plugin jump-to-char` | Jump to character |

---

## Openers and File Rules

Configured in `yazi.toml` (`[opener]` and `[open]`).

| Opener | Command (Unix) | Command (Windows) | Notes |
| :---: | :---: | :---: | :---: |
| `play` | `mpv "$@"` | `mpv.exe %*` | Detached (`orphan = true`) |
| `edit` | `nvim "$@"` | `%EDITOR% %*` | Blocking terminal editor |
| `open` | `xdg-open "$@"` | - | System default handler (no `for` filter) |
| `zen` | `zen "$@"` | - | Detached; assigned to `*.pdf` files (no `for` filter) |

---

## Installation

Back up any existing Yazi configuration and clone this repository into `~/.config/yazi`.

</div>

```bash
mv ~/.config/yazi ~/.config/yazi.old
git clone https://github.com/Bimbok/yazi.git ~/.config/yazi
```

<div align="center">

All plugins and flavors are already vendored in `plugins/` and `flavors/`. If you want to verify or re-sync packages against `package.toml`, run the following command.

</div>

```bash
ya pkg install
```

<div align="center">

---

## Customization

### Switching Flavors

To switch from `gruvbox-dark` to the included `dracula` flavor, update `theme.toml`.

</div>

```toml
[flavor]
dark = "dracula"
# dark = "gruvbox-dark"
```

<div align="center">

### Dependencies

| Tool | Used For |
| :---: | :---: |
| `yazi` | Core file manager |
| `nvim` | Default Unix editor opener |
| `mpv` | Default media player opener |
| `zen` | Default `*.pdf` opener |
| `xdg-open` | Generic fallback opener |
| `git` | Status signs via the `git` plugin |

---

[Yazi Documentation](https://yazi-rs.github.io/docs/installation) | [Configuration Reference](https://yazi-rs.github.io/docs/configuration/yazi)

</div>
