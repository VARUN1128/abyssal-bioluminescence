# Abyssal Bioluminescence

A deep-sea bioluminescent **dark theme** (`mode: "dark"`) featuring abyssal navy surfaces, glowing aqua primary controls, coral-pink inline code and keywords, and soft violet syntax accents.

## Palette Highlights

| Role | Color |
| --- | --- |
| Background | `#060d1a` |
| Foreground | `#e4f4fa` |
| Primary | `#26e6d8` |
| Code / Keywords | `#ff7eb6` |
| Constants / Classes | `#c49bff` |
| Strings / Success | `#34f5c5` |

## Included Wallpapers

All wallpapers are pure, self-contained SVGs with no external resources or scripts, and animated wallpapers respect `prefers-reduced-motion: reduce`.

- **`assets/home-wallpaper.svg` (animated):** Swaying surface caustic rays, glowing swimming jellyfish, and three depth layers of drifting marine snow.
- **`assets/chat-wallpaper.svg` (animated):** Quiet dark abyssal reading center with subtle outer-margin caustic rays, jellyfish, and drifting marine snow.
- **`assets/chat-column.svg` (static):** Borderless soft gradient veil behind conversation text for comfortable readability.

## Installation

### Option 1: Install from GitHub via CLI

```bash
git clone https://github.com/VARUN1128/abyssal-bioluminescence.git
agy plugin install ./abyssal-bioluminescence
```

### Option 2: Copy directly into the plugins folder

- **macOS / Linux:**
  ```bash
  git clone https://github.com/VARUN1128/abyssal-bioluminescence.git ~/.gemini/config/plugins/abyssal-bioluminescence
  ```
- **Windows (PowerShell):**
  ```powershell
  git clone https://github.com/VARUN1128/abyssal-bioluminescence.git "$env:USERPROFILE\.gemini\config\plugins\abyssal-bioluminescence"
  ```

### Applying the Theme

1. Open **Plugins > Installed > Themes**, find **Abyssal Bioluminescence**, and click **Apply**.
2. Open a **New chat** (Home) or a conversation to preview the animated wallpapers.
3. You can switch themes or revert to `Default` anytime under **Settings > Appearance > Preset**.

## Structure

```text
abyssal-bioluminescence/
├── plugin.json
├── README.md
├── themes/
│   └── abyssal-bioluminescence.json
└── assets/
    ├── logo.svg
    ├── home-wallpaper.svg
    ├── chat-wallpaper.svg
    └── chat-column.svg
```
