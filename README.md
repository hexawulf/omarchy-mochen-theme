<div align="center">

# mochen: 墨塵獨行 (*Mòchén Dúxíng*)

"Solitary Walk Through Ink and Dust." A warm earthen light theme for [Omarchy](https://omarchy.org/), inspired by sumi-e ink wash on aged rice paper.

[![Listed on Omarchy Theme Marketplace](https://themes.omarchy.org/badge-logo.svg)](https://themes.omarchy.org/themes/mochen)

</div>

![mochen live desktop](previews/desktop.jpg)

## The story of *Mòchén Dúxíng*

At sunrise, pale amber mist gathers along a narrow valley river between dark espresso mountain peaks. Above the far ridge, a muted ochre moon hangs low while small birds cross the warm haze. As the peaks recede toward the center, deep umber brushwork softens into light watercolor washes and empty aged parchment.

Out on the wide earthen plain to the right, a solitary bronze robot walks away from the mountains. Its worn matte-clay shell blends with the ink wash, and a faint line of footprints fades into the paper behind it. Ahead stands a single ancient, twisted pine tree. In the bottom margin, a small cinnabar-red artist chop marks the corner of the scroll.

That quiet journey is **墨塵獨行 (*Mòchén Dúxíng*)**, a solitary walk through ink and dust.

**mochen** brings that warm paper stillness to your desktop. Aged parchment surfaces (`#F4ECD8` and `#EADCC2`) keep long sessions soft on the eyes with zero cool gray glare. Deep sumi-e espresso ink (`#2B2118`) holds crisp contrast, antique ochre (`#E5CFA7`) marks selections, and one traditional cinnabar seal accent (`#A63A2A`) carries focus.

---

## Previews

| Live desktop (Hyprland, Omarchy Shell, Ghostty) | Scroll title artwork (`墨塵獨行`) |
|---|---|
| ![mochen live desktop](previews/desktop.jpg) | ![mochen scroll artwork](previews/concept.jpg) |

| Ghostty ANSI & coding view | Tiled workflow, menu & notification |
|---|---|
| ![mochen Ghostty coding view](previews/ghostty-coding.png) | ![mochen tiled workflow](previews/workflow-tiled.png) |

![mochen palette card](previews/palette.png)

### Mist intro and animated loop

At login, when you switch to **mochen**, or when you cycle wallpapers, Omarchy plays the matching intro from `backgrounds/intros/` (5.2 seconds). Warm amber mist clears from the parchment and shows the mountains, the pine tree, and the solitary robot.

Then the matching video from `backgrounds/loops/` plays without end (8 seconds). Mist drifts through the valleys, the river glints, and the five small birds flap their wings and glide. The robot, the pine tree, the seal, and the empty paper behind your windows stay still. You can [turn the animated wallpaper off or on](#disable-or-enable-the-animated-wallpaper) with one command.

Google Veo 3.1 made the movement of the mist and the river. A script lays it over the original painting, so the brushwork and the paper stay the same. The birds move by calculation.

| Mist intro (plays once) | Animated loop (plays continuously) |
|---|---|
| [![mochen amber-mist intro preview](previews/intro-mochen.webp)](backgrounds/intros/1-mochen.mp4) | [![mochen animated loop preview](previews/loop-mochen.webp)](backgrounds/loops/1-mochen.mp4) |

#### Disable or enable the animated wallpaper

Copy one of these commands into a terminal. You do not need to download anything first.

**Off** (show the still wallpaper):

```bash
curl -fsSL https://raw.githubusercontent.com/hexawulf/omarchy-theme-extras/main/loop.sh | bash -s off
```

**On** (play the animated wallpaper again):

```bash
curl -fsSL https://raw.githubusercontent.com/hexawulf/omarchy-theme-extras/main/loop.sh | bash -s on
```

The switch works for every Omarchy theme with an animated wallpaper. It stays set after a restart, a theme change, or a theme update. The intro still plays once.

**Power use:** The animated wallpaper plays all the time, like the ones in the stock Omarchy themes. It stops behind a fullscreen window. On a GeForce RTX 2080 Ti desktop, the card drew about 90 W with a loop and about 50 W with the still wallpaper. Other graphics cards can differ. The [Omarchy manual](https://github.com/omacom/omarchy/blob/HEAD/manual/40-backgrounds.md) says that laptops on battery show the still wallpaper.

---

## Installation and activation

### 1. Install and activate the theme

```bash
omarchy theme install https://github.com/hexawulf/omarchy-mochen-theme.git
omarchy theme set mochen
```

You can also install from the Omarchy menu. Open **Install > Style > Theme**, paste the repository URL, and choose **Mochen** under **Style > Theme** (`Super + Ctrl + Shift + Space`).

### 2. Switch wallpapers

This theme ships two 2688x1512 wallpaper variants under `backgrounds/`:

- `backgrounds/1-mochen.jpg`: Traditional carved seal chop in the lower-right margin (default).
- `backgrounds/2-mochen-hexawulf.jpg`: Alternate variant with a carved `0xWulf` cinnabar seal.

Cycle between them at any time with `Super + Ctrl + Space` or:

```bash
omarchy theme bg next
```

### 3. Optional Hyprland window metrics

For security, `omarchy theme install` ignores `.lua` files from cloned repositories. Omarchy still applies active and inactive window border colors (`#B84A32` to `#C49245`, inactive `#CBB796`) directly from `colors.toml`. To add `10px` rounded corners, airy gaps, and soft warm shadows, put this block in `~/.config/hypr/looknfeel.lua`:

```lua
hl.config({
  general = {
    gaps_in = 6,
    gaps_out = 12,
  },
  decoration = {
    rounding = 10,
    shadow = {
      enabled = true,
      range = 20,
      render_power = 3,
      color = "rgba(2b211826)",
      color_inactive = "rgba(2b211814)",
    },
  },
})
```

Then reload Hyprland:

```bash
hyprctl reload && hyprctl configerrors
```

### 4. Ghostty warm parchment theme (`Mochen`)

[`extras/ghostty/Mochen`](extras/ghostty/Mochen) is a standalone warm earthen light theme for Ghostty. It lives under `extras/ghostty/` so `omarchy theme install` keeps it cleanly with no root terminal-config warnings.

Install it from your local Omarchy theme folder:

```bash
mkdir -p ~/.config/ghostty/themes
cp ~/.config/omarchy/themes/mochen/extras/ghostty/Mochen ~/.config/ghostty/themes/Mochen
```

Then select it in `~/.config/ghostty/config`:

```ini
theme = Mochen
```

If your `~/.config/ghostty/config` loads Omarchy dynamic terminal theming, comment out the `config-file = ?"~/.local/state/omarchy/current/theme/ghostty.conf"` line or map `mochen` inside an Omarchy `theme-set` hook. Reload open Ghostty windows with `omarchy-restart-terminal`.

### 5. Optional Fastfetch theme

[`extras/fastfetch/`](extras/fastfetch) holds a [Fastfetch](https://github.com/fastfetch-cli/fastfetch) layout with true-color pixel art. It shows the lone walker, the amber sun, the old pine, and the red seal. The text colors come from the Ghostty theme in this repository.

![Mochen Fastfetch theme in Ghostty](previews/fastfetch.png)

An install from the Omarchy Marketplace can leave out the `extras/` folder, so clone the repository first:

```bash
git clone https://github.com/hexawulf/omarchy-mochen-theme.git
mkdir -p ~/.config/fastfetch/themes/mochen
cp omarchy-mochen-theme/extras/fastfetch/{config.jsonc,logo.txt} ~/.config/fastfetch/themes/mochen/
```

Show it once without changing your setup:

```bash
fastfetch -c ~/.config/fastfetch/themes/mochen/config.jsonc
```

To make it the default, save a copy of your current config and link the new one:

```bash
[ -e ~/.config/fastfetch/config.jsonc ] && mv ~/.config/fastfetch/config.jsonc ~/.config/fastfetch/config.jsonc.bak
ln -s ~/.config/fastfetch/themes/mochen/config.jsonc ~/.config/fastfetch/config.jsonc
```

To switch the layout with the theme, use `fastfetch-theme.sh` from [omarchy-theme-extras](https://github.com/hexawulf/omarchy-theme-extras) instead of these steps.

#### Compact layout for small screens

The compact layout needs only 61 columns and 18 rows. It fits half of a 1366x768 laptop screen.

![Mochen compact Fastfetch layout](previews/fastfetch-compact.png)

```bash
git clone https://github.com/hexawulf/omarchy-theme-extras.git
cd omarchy-theme-extras
./fastfetch-theme.sh install mochen --compact
```

To go back to the full layout, run the same command without `--compact`.

---

## Warm earthen palette (OKLCH and hex)

The surfaces, the ink, and the accent come from the aged rice paper, sumi-e mountains, amber mist, and cinnabar chop of `backgrounds/1-mochen.jpg`. There are no cool grays or neon blues. Primary ink (`#2B2118`) reaches 13.38:1 WCAG contrast on `#F4ECD8`, muted sepia (`#725E4A`) reaches 5.22:1, and the cinnabar chop accent (`#A63A2A`) reaches 5.47:1. Every normal ANSI color clears 5.22:1. The code colors stay clearly apart, also in simulated red-green color blindness.

### Base, surfaces, borders, and accents

| Token | Role | Hex | OKLCH | Contrast on `#F4ECD8` |
|---|---|---|---|---|
| `background` | Aged rice-paper parchment | `#F4ECD8` | `oklch(0.944 0.0278 88.8)` | 1.00:1 |
| `lighter_background` | Sunlit handmade paper (tooltips, cards) | `#FAF5E8` | `oklch(0.970 0.0180 89.4)` | 1.08:1 |
| `dark_background` | Aged vellum (frosted bar at `0.85` alpha) | `#EADCC2` | `oklch(0.899 0.0379 83.0)` | 1.15:1 |
| `darker_background` | Tea-stained parchment track | `#DCC8A6` | `oklch(0.841 0.0507 80.9)` | 1.39:1 |
| `selection` | Antique ochre paper wash | `#E5CFA7` | `oklch(0.863 0.0583 82.4)` | 1.29:1 |
| `foreground` | Sumi-e espresso ink | `#2B2118` | `oklch(0.257 0.0223 63.6)` | 13.38:1 |
| `bright_foreground` | Concentrated pine-soot ink | `#1C140E` | `oklch(0.199 0.0175 58.4)` | 15.43:1 |
| `light_foreground` | Warm walnut sepia | `#463628` | `oklch(0.346 0.0325 62.6)` | 9.81:1 |
| `muted` | Diluted sepia ink wash | `#725E4A` | `oklch(0.496 0.0400 66.7)` | 5.22:1 |
| `accent` / `icon_mark` | Cinnabar artist chop seal | `#A63A2A` | `oklch(0.500 0.1456 31.1)` | 5.47:1 |
| `hyprland_active_border` | Cinnabar seal to antique gold | `#B84A32` to `#C49245` | `oklch(0.545 0.1490 34.4)` to `oklch(0.692 0.1095 79.1)` | border |
| `hyprland_inactive_border` | Dry-brush parchment border | `#CBB796` | `oklch(0.785 0.0505 81.2)` | border |

### Terminal ANSI 16 colors

| Slot | Name | Hex | OKLCH | Contrast on `#F4ECD8` |
|---|---|---|---|---|
| Black (`0`) | Sumi espresso | `#2B2118` | `oklch(0.257 0.0223 63.6)` | 13.38:1 |
| Bright Black (`8`) | Diluted ink wash | `#725E4A` | `oklch(0.496 0.0400 66.7)` | 5.22:1 |
| Red (`1`) | Cinnabar vermilion | `#A63A2A` | `oklch(0.500 0.1456 31.1)` | 5.47:1 |
| Bright Red (`9`) | Bright vermilion seal | `#C24C38` | `oklch(0.571 0.1556 31.8)` | 4.07:1 |
| Green (`2`) | Aged pine green | `#466A49` | `oklch(0.487 0.0666 146.5)` | 5.22:1 |
| Bright Green (`10`) | Pale pine green | `#5C845F` | `oklch(0.573 0.0718 146.4)` | 3.62:1 |
| Yellow (`3`) | Antique dark bronze | `#673E00` | `oklch(0.403 0.0883 68.5)` | 7.87:1 |
| Bright Yellow (`11`) | Antique bronze | `#835518` | `oklch(0.490 0.0954 68.8)` | 5.44:1 |
| Blue (`4`) | Mineral sumi-indigo | `#2F5B8A` | `oklch(0.463 0.0912 251.8)` | 5.98:1 |
| Bright Blue (`12`) | Pale indigo wash | `#4374A9` | `oklch(0.548 0.0989 251.7)` | 4.14:1 |
| Magenta (`5`) | Mineral plum ink | `#773F6B` | `oklch(0.453 0.0982 335.6)` | 6.59:1 |
| Bright Magenta (`13`) | Warm mulberry wash | `#915284` | `oklch(0.529 0.1072 335.1)` | 4.76:1 |
| Cyan (`6`) | Celadon verdigris | `#00564F` | `oklch(0.408 0.0717 185.4)` | 7.30:1 |
| Bright Cyan (`14`) | Pale celadon wash | `#1D6F67` | `oklch(0.492 0.0771 185.5)` | 5.06:1 |
| White (`7`) | Aged vellum | `#EADCC2` | `oklch(0.899 0.0379 83.0)` | 1.15:1 |
| Bright White (`15`) | Handmade rice paper | `#FAF5E8` | `oklch(0.970 0.0180 89.4)` | 1.08:1 |

---

## What this theme ships

This repository targets Omarchy 4.x and keeps executable files out of the root directory so `omarchy theme install` runs with no warnings.

- `colors.toml`: Warm earthen light palette (`mode = "light"`). Omarchy templates generate configs for Hyprland borders, foot, Ghostty, Alacritty, Kitty, Neovim, Helix, VS Code, Obsidian, Qt, GTK, Chromium, and Claude/Pi.
- `shell.toml`: Omarchy Shell surface overrides for the frosted `#EADCC2` top bar (`0.85` alpha), `#B84A32` cinnabar borders, `#C49245` notification countdowns, and `#E5CFA7` ochre selections.
- `btop.theme`: Warm aged-parchment system monitor palette for CPU, memory, network, and disk graphs.
- `chromium.theme`: Browser frame color that matches the top bar.
- `extras/ghostty/Mochen`: Standalone warm parchment Ghostty theme.
- `extras/fastfetch/`: Fastfetch layout (`config.jsonc`) and pixel art (`logo.txt`) that match the Ghostty theme, and a compact version of both (`config-compact.jsonc`, `logo-compact.txt`).
- `light.mode`: Light-mode marker file for older Omarchy versions.
- `backgrounds/1-mochen.jpg` and `backgrounds/2-mochen-hexawulf.jpg`: Two 2688x1512 sumi-e mountain wallpapers (traditional seal and `0xWulf` seal variants).
- `backgrounds/intros/`: 5.2-second warm amber-mist boot and wallpaper-switch intros (2688x1512, 24 fps, H.264, bt709, no audio, 5 MB each) for both wallpapers.
- `backgrounds/loops/`: 8-second animated loops with drifting mist, a glinting river, and flying birds (2688x1512, 24 fps, H.264, bt709, no audio, 4.1 MB each) for both wallpapers.
- `preview.png` and `previews/`: Live desktop (`1920x1080` preview), palette preview, brush-calligraphy scroll banner (`墨塵獨行`), and WebP previews of the intro and the loop.

---

## Author and license

Created by **Erling Wulf Weinreich (0xWulf)** (`dev@0xwulf.dev`). Google Veo 3.1 made the motion clip for the animated loop.  
Licensed under the [MIT License](LICENSE).
