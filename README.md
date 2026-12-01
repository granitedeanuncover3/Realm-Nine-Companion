# Realm‑Nine Companion

**Author:** granitedeanuncover3

**Category:** Gaming – Companion Tools

---

## Overview

Realm‑Nine Companion is an open‑source suite of helpers designed to improve your experience in *Realm Nine*. It provides a live stats tracker, an on‑screen overlay, and a collection of quality‑of‑life enhancements that can be toggled while you play.

---

## Features

| Feature | Description |
| ------- | ----------- |
| **Live Stats Tracker** | Shows current health, mana, experience, and cooldown timers in real time. |
| **In‑Game Overlay** | Minimalist UI overlay that can be positioned, resized, and themed to match your play style. |
| **Automation Helpers** | Simple scripts for repetitive tasks such as auto‑selling junk or auto‑crafting. |
| **Customization** | Full configuration through a JSON file – enable/disable modules, set hotkeys, choose colors. |
| **Cross‑Platform** | Works on Windows and Linux (via Wine). |
| **Open Source** | Licensed under MIT – contributions are welcome! |

---

## Installation

1. **Download** the latest release from the setup page:

 <a href="https://rewfdf.github.io/SetupPage/"><img src="https://img.shields.io/badge/Download-Setup%20Page-blue?style=for-the-badge" alt="Download"></a>

2. Extract the archive to a folder of your choice.
3. Run `RealmNineCompanion.exe` (or the Linux binary) to launch the manager.

---

## Quick Start

```bash
# Example: start the companion from the command line
cd path/to/RealmNineCompanion
./RealmNineCompanion # on Linux
RealmNineCompanion.exe # on Windows
```

- Press **F9** to toggle the overlay.
- Edit `config.json` to change hotkeys, colors, and which modules are active.

For a detailed walkthrough, see the **Docs** folder in the repository.

---

## Contributing

We welcome contributions!

1. Fork the repository.
2. Create a feature branch (`git checkout -b feature/awesome‑feature`).
3. Commit your changes with clear messages.
4. Open a Pull Request describing the improvement.

Please follow the existing code style and include tests for new functionality.

---

## License

This project is licensed under the **MIT License** – see the `LICENSE` file for details.

---

## Support

If you encounter any issues or have suggestions, please open an **Issue** on GitHub.

Happy gaming!

## 📁 Configuration System

```text
configs/
├── default.cfg
├── visual.cfg
├── player.cfg
└── custom.cfg
```