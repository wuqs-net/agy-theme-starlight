# Gemini Starlight · 哈基米星辉

A paired **Dark & Light** custom UI theme plugin for **Google Antigravity App (v2.42.0+)** and **Antigravity CLI (v1.6.1+)**, inspired by the beloved Chinese AI community's moe anthropomorphized persona **Gemini娘（哈基米 / 星辉猫耳）**.

## Visual DNA & Lore

Drawn from the iconic community design (originated by Bilibili / Pixiv creator **ZipZipPipe**, documented on Moegirlpedia `Gemini娘`):

- **Midnight Celestial Dress & White Ruffles**: Deep starry indigo surfaces (`#0F1123`, `#161833`) for Dark Mode and airy lavender porcelain (`#F5F4FB`, `#FCFBFF`) for Light Mode.
- **Blue → Violet → Pink Hair Gradient**: Periwinkle-indigo primary accents (`#9D9BFF` / `#5848C2`), amethyst keywords (`#C892FF` / `#7330BA`), and orchid-rose details.
- **Heterochromia Accents (异色瞳)**: Left eye **rose-magenta pink** (`#F87BB4` / `#B4276B`) for links, operators, and tags; right eye **starlight gold** (`#F7CA52` / `#945B00`) for warnings, constants, class names, and constellation filigree.
- **Holographic Four-Pointed Stars (四芒星)**: Ice-cyan crystal code highlights (`#76E6F9` / `#0B6682`) and floating prismatic four-pointed stars.
- **WCAG AA+ Verified**: `15.6–16.5:1` body text contrast, `6.7–7.8:1` primary button contrast, `>= 5.5:1` comment contrast, full **Strong Contrast (`*Strong`)** seed support, and all **18 Prism syntax tokens**.

## Package Contents

```text
gemini-starlight/
├── plugin.json                         # Antigravity App plugin manifest
├── themes/
│   ├── gemini-starlight-dark.json      # App Dark Mode preset
│   └── gemini-starlight-light.json     # App Light Mode preset
├── assets/
│   ├── logo.svg                        # 1:1 cat-ear starlight crest logo
│   ├── home-dark.webp                  # Dark Home wallpaper (2560×1440, 2K QHD)
│   ├── home-light.webp                 # Light Home wallpaper (2560×1440, 2K QHD)
│   ├── chat-dark.svg                   # 60 FPS CSS-animated Dark Chat SVG
│   └── chat-light.svg                  # 60 FPS CSS-animated Light Chat SVG
├── cli-themes/
│   ├── gemini-starlight-dark.json      # Antigravity CLI Dark color scheme
│   └── gemini-starlight-light.json     # Antigravity CLI Light color scheme
└── extras/
    └── wallpapers/                     # Bonus 5120×1440 (32:9) ultrawide desktop PNGs
        ├── gemini-starlight-ultrawide-dark-5120x1440.png
        ├── gemini-starlight-ultrawide-light-5120x1440.png
        ├── gemini-starlight-ultrawide-dark-clean-5120x1440.png
        └── gemini-starlight-ultrawide-light-clean-5120x1440.png
```

## Installation

### Antigravity App (v2.42.0+)

#### Option A: One-line `agy` CLI install
```bash
agy plugin install https://github.com/wuqs-net/agy-theme-starlight
```

#### Option B: Clone directly into global plugins folder

**Windows (PowerShell):**
```powershell
git clone https://github.com/wuqs-net/agy-theme-starlight.git "$HOME\.gemini\config\plugins\gemini-starlight"
```

**macOS / Linux:**
```bash
git clone https://github.com/wuqs-net/agy-theme-starlight.git ~/.gemini/config/plugins/gemini-starlight
```

#### Applying the Theme
1. Open **Plugins > Installed > Gemini Starlight** in Antigravity App (refresh or restart the app if freshly cloned).
2. Click **Apply** on the **Gemini Starlight** theme card under **Themes**.
3. Switch between **Dark**, **Light**, or **Strong Contrast** anytime under **Settings > Appearance** — both variants pair automatically.

### Antigravity CLI (`agy` v1.6.1+)

Import directly from GitHub inside `agy`:

```text
/theme import https://github.com/wuqs-net/agy-theme-starlight/blob/main/cli-themes/gemini-starlight-dark.json
/theme import https://github.com/wuqs-net/agy-theme-starlight/blob/main/cli-themes/gemini-starlight-light.json
```

Or copy `cli-themes/gemini-starlight-*.json` into `~/.gemini/antigravity-cli/themes/` and run `/theme`.

## Extras · 5120×1440 Super-Ultrawide Wallpapers (32:9)

Standalone lossless PNG desktop wallpapers crafted in the same **Gemini Starlight** palette for Dual-QHD (`5120×1440`) ultrawide monitors (left-wing Gemini constellation + right-wing focal composition stay visible even beside a centered `2560×1440` window, with bottom taskbar clearance):

| Variant | Resolution | File |
| --- | --- | --- |
| Dark (with Hachimi) | `5120×1440` | [gemini-starlight-ultrawide-dark-5120x1440.png](extras/wallpapers/gemini-starlight-ultrawide-dark-5120x1440.png) |
| Light (with Hachimi) | `5120×1440` | [gemini-starlight-ultrawide-light-5120x1440.png](extras/wallpapers/gemini-starlight-ultrawide-light-5120x1440.png) |
| Dark (Clean / Character-Free) | `5120×1440` | [gemini-starlight-ultrawide-dark-clean-5120x1440.png](extras/wallpapers/gemini-starlight-ultrawide-dark-clean-5120x1440.png) |
| Light (Clean / Character-Free) | `5120×1440` | [gemini-starlight-ultrawide-light-clean-5120x1440.png](extras/wallpapers/gemini-starlight-ultrawide-light-clean-5120x1440.png) |

## Attribution & Disclaimer

- Fan-inspired community theme; **not** an official Google product or endorsement.
- Character concept reference: community persona **Gemini娘（哈基米）** popularized by **ZipZipPipe** and documented on Moegirlpedia. All bundled wallpapers, vector graphics, and palettes in this repository are freshly generated / handcrafted for non-commercial personal theme customization.
- Code and configuration files are released under the [MIT License](LICENSE).
