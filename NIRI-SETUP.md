# Niri Desktop Setup on MX Linux 25

## Required Packages

### Core
- `niri` - scrollable tiling Wayland compositor
- `waybar` - status bar
- `fuzzel` - application launcher (Wayland-native)
- `swaybg` - wallpaper manager (Wayland-native)
- `swaylock` - screen locker
- `wlogout` - logout/power menu
- `mate-polkit` - authentication agent

### Screen Capture (OBS / PipeWire)
- `xdg-desktop-portal` - base portal service
- `xdg-desktop-portal-wlr` - wlroots screen capture backend
- `slurp` - screen/region selection tool (required for choosing which monitor to capture)

### Audio
- `pamixer` - CLI volume control (used by keybinds)
- `playerctl` - media player control (play/pause/next/prev keys)

### Bluetooth
- `blueman` - bluetooth manager GUI (opens on bar click)

### Brightness
- `brightnessctl` - backlight control

### Other
- `stow` - symlink farm manager for dotfiles
- `terminator` - terminal emulator
- `thunar` - file manager (Mod+Shift+F)
- `dmenu` - available but X11-only, does not work on Wayland

## Known Issues

### AZERTY Keyboard
Number keys (1-9) are not directly accessible with Mod on AZERTY layout. Workspace binds use the unshifted top row keys instead: `& e " ' ( - e _ c`. This causes a conflict with `Mod+Minus` (column width resize), which is remapped to `Mod+Alt+Minus`.

### Fuzzel instead of dmenu/rofi
- `dmenu` is X11-only, does not work on Wayland
- `rofi` (Debian package) is X11-only. The Wayland version is `rofi-wayland`, a separate package
- `fuzzel` is the recommended Wayland-native alternative

### OBS Flatpak Screen Capture
OBS in Flatpak needs PipeWire portal support to capture the screen on Wayland:
1. Install `xdg-desktop-portal-wlr` and `slurp`
2. Create `~/.config/xdg-desktop-portal/niri-portals.conf`:
   ```ini
   [preferred]
   default=gtk;
   org.freedesktop.impl.portal.ScreenCast=wlr;
   org.freedesktop.impl.portal.Screenshot=wlr;
   ```
3. Restart portals: `systemctl --user restart xdg-desktop-portal-wlr xdg-desktop-portal`
4. Without `slurp`, you cannot select which monitor to capture

### xdg-desktop-portal-gnome
Avoid installing `xdg-desktop-portal-gnome` - it pulls in nautilus and heavy GNOME dependencies. Use `xdg-desktop-portal-wlr` instead.

### xdg-desktop-portal-kde
The KDE portal (`plasma-xdg-desktop-portal-kde`) does not work as a screen capture backend under niri, even though it works in KDE Plasma.

### Wallpaper
- `feh` is X11-only, does not work on Wayland
- `swaybg` is used instead, launched at startup with a random image from `/usr/share/backgrounds/`

### wlogout Sizing
wlogout buttons stretch to fill the screen. The only way to control button size is via launch flags:
```
wlogout -b 3 -T 350 -B 350 -L 550 -R 550 -c 10 -r 10
```

### Niri Config Validation
Always validate before reloading: `niri validate`. Niri auto-reloads on file save, but silently rejects invalid configs and keeps the old one.

## Stow Packages

```
~/dotfiles/
├── niri/.config/niri/config.kdl
├── waybar/.config/waybar/{config.jsonc, style.css}
├── wlogout/.config/wlogout/{layout, style.css}
├── fuzzel/.config/fuzzel/fuzzel.ini
├── awesome/.config/awesome/{rc.lua, battery-widget/}
└── xdg-portal/.config/xdg-desktop-portal/niri-portals.conf
```

To deploy on a fresh system:
```bash
cd ~/dotfiles
stow niri waybar wlogout fuzzel awesome xdg-portal
```

## Key Bindings Summary

| Bind | Action |
|------|--------|
| Mod+Return | Terminal (terminator) |
| Mod+D / Mod+Space | App launcher (fuzzel) |
| Mod+Q | Close window |
| Mod+Shift+Q | Logout menu (wlogout) |
| Mod+Shift+F | File manager (thunar) |
| Mod+F | Fullscreen |
| Mod+O | Toggle overview |
| Mod+V | Toggle floating |
| Mod+C | Center column |
| Mod+R | Cycle column width presets |
| Mod+Alt+Minus/Equal | Resize column width |
| Mod+& to Mod+c | Focus workspace 1-9 (AZERTY) |
| Mod+Ctrl+& to Mod+Ctrl+c | Move to workspace 1-9 |
| Mod+Shift+Up/Down | Focus monitor above/below |
| Mod+Shift+Ctrl+Up/Down | Move column to monitor above/below |
| Super+Alt+L | Lock screen |
| Print | Screenshot |
