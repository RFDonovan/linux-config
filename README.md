# Linux Config

Dotfiles for my desktop setup on MX Linux 25, managed with [GNU Stow](https://www.gnu.org/software/stow/).

## What's included

| Package | Description |
|---------|-------------|
| `niri` | Scrollable tiling Wayland compositor (PikaOS-inspired config) |
| `waybar` | Status bar with pikabar-inspired dark theme |
| `fuzzel` | Application launcher themed to match |
| `wlogout` | Logout/power menu |
| `awesome` | AwesomeWM config (X11 fallback) |
| `xdg-portal` | Portal config for screen capture on Wayland |

## Usage

```bash
git clone --recurse-submodules git@github.com:RFDonovan/linux-config.git ~/dotfiles
cd ~/dotfiles
stow --no-folding niri waybar wlogout fuzzel awesome xdg-portal
```

## Required packages

See [NIRI-SETUP.md](NIRI-SETUP.md) for the full list of dependencies and known issues.
