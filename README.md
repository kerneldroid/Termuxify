# Termuxify

One script to turn a fresh Termux install into a themed, shell-configured environment.

## Install

```bash
pkg install git -y
git clone https://github.com/kerneldroid/termuxify
cd termuxify
bash setup.sh
```

Re-running `setup.sh` on an existing install offers **Update** (refresh binaries/dependencies) or **Reinstall** (fresh backup, re-pick shell, reset configs).

## What it sets up

- Shell: Nushell (default), Bash, Zsh, or Fish — with Starship prompt, Atuin history, and NerdFetch on login
- 55 terminal color themes across 12 families, plus dynamic Material You extraction from your system palette
- 6 Nerd Fonts
- A config backup at `~/.termuxify_backup_<timestamp>`, fully reversible with `dmg`

## Commands

| Command | Purpose |
|---|---|
| `ty` | Theme & font picker, and default shell switcher |
| `mc` | Apply Material You color schemes to Android's system UI (root or Shizuku) |
| `ah` | Add/remove/list shell aliases (Bash + Nushell) |
| `tc` | Install a dev stack: Python (+JIT/Numba), Node.js, Go, Rust, Lua/LuaJIT |
| `tt` | Diagnose root and Shizuku/Nightzuku access |
| `dmg` | Uninstall and restore your original configs from backup |
| `nerdfetch` | System info fetch shown on shell startup |

## Material Color Manager (`mc`)

Applies a color seed to Android's system theme, matching your terminal. 54 ready-made `.mc` templates are bundled (`mc` → List Templates); custom ones use this format:

```ini
name=Everforest Dark
seed=#A7C080
style=TONAL_SPOT
source=home_wallpaper
```

| Key | Description | Values |
|---|---|---|
| `name` | Display name | any text |
| `seed` | Seed color | `#RRGGBB` |
| `style` | Material You style | `TONAL_SPOT`, `VIBRANT`, `EXPRESSIVE`, `SPRITZ`, `RAINBOW`, `FRUIT_SALAD` |
| `source` | Color source | `home_wallpaper`, `lock_wallpaper`, `preset` |

Requires root or Shizuku (Nightzuku connector).

## Uninstall

```bash
dmg
```

Restores your pre-install configs from the backup and removes all Termuxify binaries.

## Credits

- [ColorBlendr](https://github.com/Mahmud0808/ColorBlendr) — `.mc` format and `mc` architecture inspiration; palette math based on AOSP's Monet engine
- [Thundra](https://github.com/kerneldroid/Thundra), [Tokyo Night](https://github.com/folke/tokyonight.nvim), [Everforest](https://github.com/sainnhe/everforest), [OkColors](https://github.com/e-q/okcolors.nvim), [Nord](https://github.com/nordtheme/nord), [Catppuccin](https://github.com/catppuccin/catppuccin), [Kanagawa](https://github.com/rebelot/kanagawa.nvim), [Gruvbox](https://github.com/morhetz/gruvbox), [Gruvbox Material](https://github.com/sainnhe/gruvbox-material), [Oxocarbon](https://github.com/nyoom-engineering/oxocarbon.nvim) — theme families

## License

Standard Distribution License.
