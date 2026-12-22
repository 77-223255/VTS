> **不再维护（已归档） / Archived — no longer maintained.**

<p align="center">
  <strong>English</strong> | <a href="README.zh-CN.md">简体中文</a>
</p>

<p align="center">
  <img src="icons/icon128.png" width="96" height="96">
</p>

<h1 align="center">VTS</h1>

<p align="center">Vertical Tab Switcher — Quick tab switching with thumbnail preview</p>

---

<p align="center">
  <img src="README_IMAGE/VTS_long.PNG" alt="VTS Screenshot">
</p>

## Features

- **Popup tab switcher** — press `Alt+W` to browse and switch tabs instantly
- **Thumbnail preview** — each tab shows a live screenshot thumbnail
- **Single LED strip** — toggle thumbnails with a cyan-teal indicator
- **Dark / Light mode** — auto-adapts to system theme
- **Keyboard-first** — navigate, switch, close tabs without a mouse

## Installation

1. Download or clone this repo
2. Open `edge://extensions/` (or `chrome://extensions/`)
3. Enable **Developer mode** (top right)
4. Click **Load unpacked** → select the `VTS` folder

## Usage

Press `Alt+W` to open the popup.

| Key | Action |
| --- | ------ |
| `q` / `↑` | Navigate up |
| `e` / `↓` | Navigate down |
| `w` / `Enter` | Switch to tab |
| `Delete` / `Backspace` | Close tab |
| `1` | Toggle thumbnails |
| `Esc` | Close popup |
| Click / `×` | Switch / close tab |

## Settings

Open the popup (`Alt+W`). The cyan-teal strip LED toggles thumbnails.

## FAQ

**Q: Why are some tabs missing thumbnails?**  
A: Browsers restrict screenshots on internal pages.

**Q: Can I change the shortcuts?**  
A: Yes, at `edge://extensions/shortcuts`.

**Q: Does it work in incognito mode?**  
A: Yes, enable "Allow in incognito".

[Changelog](./CHANGELOG.md)

## License

MIT License — see [LICENSE](./LICENSE).
