# ⚔ ROK Mail Editor

```
  ██████╗ 
 ██╔════╝ 
 ╚█████╗  
  ╚═══██╗ 
 ██████╔╝ 
 ╚═════╝  
  by Sifrado
```

A powerful Rise of Kingdoms mail editor with live preview, gradient generator, and character map.

---

## Download

| Platform | Release |
|----------|---------|
| 🤖 Android | [v1.0.0 — APK](https://github.com/135531aa/RoK-Mail-Editor/releases/tag/v1.0.0) |
| 🪟 Windows | [v1.0.0-win — EXE](https://github.com/135531aa/RoK-Mail-Editor/releases/tag/v1.0.0-win) |
| 🐧 Linux | [v1.0.0-linux — Binary](https://github.com/135531aa/RoK-Mail-Editor/releases/tag/v1.0.0-linux) |

---

## Features

- **Live ROK Code Editor** — Write ROK-formatted text with real-time colored preview
- **Syntax Highlighting** — Color tags, size tags, bold, italic and underline highlighted in the editor
- **Multi-document Sidebar** — Work on multiple mails simultaneously with a sleek sidebar
- **Gradient Generator** — Interactive color wheel to generate multi-color gradients character by character
- **Character Map** — Browse and copy special characters (Stars, Bullets, Box Drawing, Weapons, Custom)
- **HUD Settings** — Fully customizable accent color, background color, and wallpaper
- **Glossary** — Built-in PT↔EN translation glossary, editable and importable
- **Recent Files** — Quick access to the last 3 opened files
- **Persistent Config** — Settings and preferences saved automatically

---

## Supported Tags

| Tag | Effect |
|-----|--------|
| `<color=#RRGGBB>text</color>` | Colored text |
| `<size=N>text</size>` | Text size |
| `<b>text</b>` | Bold |
| `<i>text</i>` | Italic |
| `<u>text</u>` | Underline |

---

## Installation

### Android
1. Download `ROKEditor.apk`
2. Enable **Install from unknown sources** in Settings
3. Open the APK and install

### Windows
1. Download `ROKEditor.exe`
2. Right-click → Properties → Check **Unblock** if prompted
3. Double-click to run — no installation required

### Linux
1. Download `ROKEditor_linux`
2. Make executable: `chmod +x ROKEditor_linux`
3. Run: `./ROKEditor_linux`
4. Or install globally: `sudo cp ROKEditor_linux /usr/local/bin/RE && sudo chmod +x /usr/local/bin/RE`

---

## File Storage

| Platform | Config & Data |
|----------|--------------|
| Windows | `%APPDATA%\ROKEditor\` |
| Linux | `~/.config/ROKEditor/` |
| Android | App internal storage |

`charmap.json` and `glossary.json` are stored next to the executable and can be edited manually.

---

## Building from Source

### Requirements
- Python 3.11+
- PyQt6
- Nuitka (Windows & Linux)
- Node.js + Capacitor (Android)

### Windows / Linux
```bash
pip install pyqt6 nuitka
python -m nuitka --onefile --enable-plugin=pyqt6 \
  --include-data-files=charmap.json=charmap.json \
  --include-data-files=glossary.json=glossary.json \
  --include-data-files=icon.png=icon.png \
  RE49_12.py
```

### Android
```bash
npm install
npx cap sync
cd android && ./gradlew assembleDebug
```

---

## License

GPL v3 — Free to use, share, and modify. See [LICENSE](LICENSE) for details.

---

## Credits

Built by **Sifrado** for the Rise of Kingdoms community. 🏰                    
