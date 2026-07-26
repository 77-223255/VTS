<p align="center">
  <strong>English</strong> | <a href="README.zh-CN.md">简体中文</a>
</p>

<p align="center">
  <img src="icons/icon128.png" width="96" height="96">
</p>

<h1 align="center">VTS</h1>

<p align="center">Vertical Tab Switcher — Quick tab switching with thumbnail preview</p>

---

## Features

- **Popup tab switcher** — press `Alt+W` to browse and switch tabs instantly
- **Thumbnail preview** — each tab shows a live screenshot thumbnail
- **Single LED strip** — toggle thumbnails on/off with a cyan-teal indicator
- **Dark / Light mode** — automatically adapts to your system theme
- **Keyboard-first navigation** — navigate, switch, and close tabs without touching your mouse

## Installation

1. Download or clone this repository
2. Open `edge://extensions/` (or `chrome://extensions/`) in your browser
3. Enable **Developer mode** (top right)
4. Click **Load unpacked** → select the `VTS` folder

## Usage

Press `Alt+W` to open the popup.

| Key | Action |
| --- | ------ |
| `q` / `↑` | Navigate up |
| `e` / `↓` | Navigate down |
| `w` / `Enter` | Switch to selected tab |
| `Delete` / `Backspace` | Close selected tab |
| `1` | Toggle thumbnail previews |
| `Esc` | Close popup |
| Click item / `×` | Switch / close tab |

## Settings

Click the extension icon or press `Alt+W` to open the popup. A single cyan-teal strip LED toggles thumbnail previews in the tab list.

## FAQ

**Q: Why are some tabs missing thumbnails?**  
A: Browsers restrict screenshots on internal pages (chrome://, edge://, etc.).

**Q: Can I change the shortcuts?**  
A: Yes, go to `edge://extensions/shortcuts`.

**Q: Does it work in incognito mode?**  
A: Yes, enable "Allow in incognito" in extension details.

[Changelog](./CHANGELOG.md)

## License

MIT License — see [LICENSE](./LICENSE).
