# Cachy OS + Hyprland config

My hyprland configuration with noctalia.

> [!NOTE]
> You'll have to install the wallpaper yourself and put it in the `~/Pictures/Wallpapers/` directory.
> You can download the wallpaper [here](https://wallhaven.cc/w/rd6pom).

## Overview

![screenshot](./screenshots/screenshot.png)
![screenshot](./screenshots/screenshot2.png)

## Prerequisites
 
These dotfiles are built for [CachyOS](https://cachyos.org/) with Hyprland. On other distros, you may need to adjust some paths and commands.
 
### Core
- [Git](https://git-scm.com/) and [GNU Stow](https://www.gnu.org/software/stow/), to clone and apply the dotfiles
- [Hyprland](https://hypr.land/) (0.55 or newer)
- [Noctalia](https://github.com/noctalia-dev/noctalia-shell)
- [uwsm](https://github.com/Vladimir-csp/uwsm), to stop the session with `SUPER + M`
 
### Applications and utilities
 
- [Ghostty](https://ghostty.org/) (terminal)
- [Thunar](https://docs.xfce.org/xfce/thunar/start) (file manager)
- [Tumbler](https://docs.xfce.org/xfce/thunar/4.16/tumbler) (thunar uses it to generate thumbnails)
- [Zen Browser](https://zen-browser.app/), installed through Flatpak as `app.zen_browser.zen`
- [hyprpicker](https://github.com/hyprwm/hyprpicker) (color picker)
- WirePlumber (`wpctl`), `brightnessctl` and `playerctl` (media and brightness keys)
- `poweralertd` (battery notifications)
 
### Shell
 
- [fish](https://fishshell.com/) with `cachyos-fish-config`
- [zoxide](https://github.com/ajeetdsouza/zoxide)
- [Go](https://go.dev/) (`config.fish` runs `go env GOPATH`)
- [eza](https://github.com/eza-community/eza), which `ls` is aliased to.
 
### Optional
 
- [fastfetch](https://github.com/fastfetch-cli/fastfetch) and a [Nerd Font](https://www.nerdfonts.com/) for its icons
- [superfile](https://github.com/yorukot/superfile) (terminal file manager)
- [Neovim](https://neovim.io/) (full config setup guide [here](https://github.com/radeqq007/nvim-config))
 


## Installation

Clone the repo:

```sh
git clone https://github.com/radeqq007/dotfiles.git
```

Or with the submodules if you want the Neovim config included:

```sh
git clone --recurse-submodules https://github.com/radeqq007/dotfiles.git
```

Then cd into the directory and apply the dotfiles using [stow](https://github.com/aspiers/stow):

```sh
cd dotfiles
stow .
```

## Config includes

### Hyprland

Main config is located in `.config/hypr/hyprland.lua` which imports the respective files:

- `.config/hypr/modules/autostart.lua` - contains applications that start on startup (waybar, hyprpaper, poweralertd etc.)
- `.config/hypr/modules/appearance.lua` - contains animations, appearance and visual settings
- `.config/hypr/modules/input.lua` - contains the keyboard layout and touchpad scroll behavior / gestures config
- `.config/hypr/modules/keybinds.lua` - contains the keybindings listed below
  - `SUPER` as the main mod key
  - `mainMod + L` - hyprlock
  - `mainMod + Q` - terminal (ghostty)
  - `mainMod + B` - browser (Zen)
  - `mainMod + F` - file manager (thunar)
  - `mainMod + Space` - noctalia launcher
  - `mainMod + V` - toggle windows floating
  - `mainMod + M` - stop the current uwsm session
  - `mainMod + .` - noctalia emoji selector
  - `mainMod + P` - enable pseudotiling
  - `mainMod + /` - toggle split
  - `mainMod + left / h` - move focus to left
  - `mainMod + right / l` - move focus to right
  - `mainMod + up / k` - move focus up
  - `mainMod + down / j` - move focus down
  - `mainMod + <1-10>` - switch workspaces
  - `mainMod + <numpad keys respective to the numbers>` - switch workspaces
- `.config/hypr/modules/monitors.lua` - monitors config
- `.config/hypr/modules/windows.lua` - windows behavior

### fish

- zoxide

### Fastfetch

![fastfetch screenshot](./screenshots/fastfetch.png)

### Neovim

Linked as a submodule. The full NeoVim config and its details are located in [this repo](https://github.com/radeqq007/nvim-config).

