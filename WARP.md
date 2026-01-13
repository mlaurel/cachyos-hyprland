# WARP.md

This file provides guidance to WARP (warp.dev) when working with code in this repository.

## Repository Overview

This repository contains configuration files for CachyOS Hyprland on Framework 16. It's a system configuration repository designed to be deployed to `/etc/skel/.config` for new user environments. Hyprland is a dynamic tiling Wayland compositor with emphasis on visual effects and customization.

## Repository Structure

The repository follows a Linux system configuration layout:

- `etc/skel/.config/` - User configuration skeleton files that get deployed to new user home directories
- `etc/profile.d/` - System-wide profile scripts (e.g., Nvidia environment variables)
- `etc/skel/.config/hypr/` - Main Hyprland configuration directory
- `etc/skel/.config/hypr/config/` - Modular Hyprland configuration files (keybinds, decorations, animations, etc.)
- `etc/skel/.config/waybar/` - Waybar (status bar) configuration
- `etc/skel/.config/wofi/` - Wofi (application launcher) configuration
- `etc/skel/.config/mako/` - Mako (notification daemon) configuration
- `etc/skel/.config/swaylock/` - Swaylock (screen locker) configuration
- `etc/skel/.config/wlogout/` - Wlogout (logout menu) configuration

## Hyprland Configuration Architecture

The main configuration file is `etc/skel/.config/hypr/hyprland.conf`, which sources modular configuration files:

- **animations.conf** - Animation settings (bezier curves, window/workspace transitions)
- **autostart.conf** - Programs launched at Hyprland startup (waybar, mako, nm-applet, etc.)
- **decorations.conf** - Visual decorations (blur, shadows, rounding)
- **environment.conf** - Environment variables (cursor sizes)
- **input.conf** - Input device settings (mouse follow behavior)
- **keybinds.conf** - All keyboard shortcuts and mouse bindings
- **monitor.conf** - Display configuration
- **variables.conf** - General Hyprland variables (gaps, borders, layouts, colors, gestures)
- **windowrules.conf** - Window-specific rules (floating, opacity, size, position)
- **colors.conf** - CachyOS color scheme variables
- **defaults.conf** - Default applications (terminal: warp, launcher: wofi, browser: zen)

### Important Configuration Patterns

1. **Modular Configuration**: Each aspect of Hyprland is separated into its own `.conf` file for maintainability
2. **Color Variables**: CachyOS brand colors defined in `colors.conf` and referenced throughout
3. **User Overrides**: Users can create `~/.config/hypr/config/user-config.conf` for custom overrides without modifying base configs
4. **Keybind Documentation**: Uses `bindd` directive which includes inline descriptions of what each keybind does

### Key Variables

- `$mainMod` = SUPER key
- `$terminal` = warp
- `$applauncher` = wofi
- `$filemanager` = (thunar/nemo expected, but left configurable)
- Screenshot commands use grimblast (copy area/active window/screen)

## Important Keybinds (SUPER = Windows Key)

- SUPER+RETURN - Terminal
- SUPER+SPACE - App launcher
- SUPER+E - File manager
- SUPER+Q - Close window
- SUPER+F - Fullscreen
- SUPER+R - Resize mode
- SUPER+[0-9] - Switch workspace
- SUPER+CTRL+[0-9] - Move window to workspace
- SUPER+G - Remove gaps
- SUPER+SHIFT+G - Restore default gaps
- Print - Screenshot region
- CTRL+Print - Screenshot window
- ALT+Print - Screenshot screen

## Making Configuration Changes

When modifying Hyprland configurations:

1. Respect the modular structure - edit the specific config file, not `hyprland.conf`
2. Maintain the decorative header comments (box drawing characters) for consistency
3. Use the existing color variables from `colors.conf` rather than hardcoding colors
4. For keybinds, use `bindd` to include descriptions: `bindd = MOD, KEY, Description, action, params`
5. Test changes with: `hyprctl reload` (for most config changes)
6. For keybinds specifically, reload with: `killall -SIGUSR2 waybar` or restart Hyprland

## Testing Configuration Changes

After making changes to Hyprland configs:

```bash
# Reload Hyprland configuration
hyprctl reload

# Check for config errors
hyprctl getoption general

# Test specific keybinds interactively
hyprctl keyword bind SUPER,T,exec,warp

# View current keybinds
hyprctl binds

# Restart waybar after changes
killall -SIGUSR2 waybar
```

## Waybar Configuration

Waybar uses:
- `config` - Main configuration (JSON-like format)
- `style.css` - Styling
- `modules/` - Custom scripts for weather, storage, spotify, mail
- `waybar.sh` - Waybar launch script

## Git Workflow Notes

This repository is forked/customized from the upstream CachyOS Hyprland settings. Recent changes show:
- Default terminal changed to warp
- Default browser changed to zen
- Grimblast screenshot implementation
- Gesture configuration updates

When contributing, follow patterns from recent commits and maintain compatibility with CachyOS base.

## Environment-Specific Notes

- **Wayland**: This is a Wayland-only configuration
- **Framework 16**: Optimized for Framework 16 laptop
- **Nvidia**: The `etc/profile.d/Hyprland.sh` script sets Nvidia-specific environment variables when Nvidia GPU is detected
- **Default Apps**: Warp terminal, Wofi launcher, Zen browser
- **Screenshot Tool**: grimblast (wrapper around grim + slurp)

## File Naming Conventions

- Configuration files use `.conf` extension
- Shell scripts use `.sh` extension
- Python scripts for waybar modules use `.py` extension
- CSS styling uses `.css` extension

## Common Tasks

### Adding a New Keybind

Edit `etc/skel/.config/hypr/config/keybinds.conf`:
```
bindd = $mainMod, KEY, Description of action, command, parameters
```

### Changing Colors

Edit `etc/skel/.config/hypr/config/colors.conf` to modify the CachyOS color scheme, which propagates throughout all configs.

### Modifying Autostart Programs

Edit `etc/skel/.config/hypr/config/autostart.conf` and add/remove `exec-once` lines.

### Adjusting Window Decorations

Edit `etc/skel/.config/hypr/config/decorations.conf` for blur, shadows, rounding, or `variables.conf` for borders and gaps.
