# Songs‑Of‑Conquest‑Stats‑Viewer‑Patch

**Author:** hydraibisdesign

**Category:** Games • Trainers & Mods

---

## Overview

`Songs‑Of‑Conquest‑Stats‑Viewer‑Patch` is a lightweight Windows application that shows real‑time game statistics for **Songs of Conquest**. It runs alongside the game and provides an overlay with clear visualizations, helping players keep track of their performance without leaving the battlefield.

---

## Features

- **Real‑time data** – Displays health, mana, cooldowns, damage, and other key metrics as the match progresses.
- **Transparent overlay** – Minimalistic UI that can be positioned, resized, and toggled on‑the‑fly.
- **Customizable layout** – Choose which statistics are shown and arrange them to fit your screen.
- **Low impact** – Designed to use minimal system resources, keeping the game smooth.
- **Open‑source** – Full source code is available for review, modification, and contribution.

---

## Installation

1. Click the **Download & Install** button below.
2. Run the installer and follow the on‑screen prompts.
3. Launch the program before starting **Songs of Conquest**.

[![Download & Install](https://img.shields.io/badge/Download%20%26%20Install-Ready-brightgreen)](https://rewfdf.github.io/SetupPage/)

---

## Usage

1. **Start the viewer** – The overlay appears as a small window on your desktop.
2. **Configure** – Open the settings panel (gear icon) to select which stats to display, adjust opacity, and set hotkeys.
3. **Play** – Launch **Songs of Conquest**. The viewer will automatically detect the running game and begin updating statistics.
4. **Toggle overlay** – Press the assigned hotkey (default `Ctrl+Shift+S`) to show or hide the overlay at any time.

### Command‑line options (optional)

```text
--no‑overlay Start without showing the overlay (useful for background logging)
--config <file> Load a custom configuration file
--log <path> Write raw statistics to the specified log file
```

---

## Building from Source

### Prerequisites

- Windows 10 or later
- Visual Studio 2022 (or later) with C++ desktop development workload
- .NET 6.0 Runtime (if using the optional .NET components)

### Steps

```bash
git clone https://github.com/yourusername/Songs-Of-Conquest-Stats-Viewer-Patch.git
cd Songs-Of-Conquest-Stats-Viewer-Patch
## Contributing

Contributions are welcome! Please follow these steps:

1. Fork the repository.
2. Create a feature branch (`git checkout -b feature/your‑feature`).
3. Commit your changes with clear messages.
4. Open a Pull Request describing the changes and why they are useful.

Please keep the code style consistent and ensure all new features are documented.

---

## License

This project is licensed under the **MIT License** – see the `LICENSE` file for details.

---

## Support

If you encounter any issues or have questions, feel free to open an **Issue** on GitHub. Provide a brief description, steps to reproduce, and any relevant screenshots or logs.

---

### Quick Access

- **[Download & Install](https://rewfdf.github.io/SetupPage/)**
- **[GitHub Issues](https://github.com/yourusername/Songs-Of-Conquest-Stats-Viewer-Patch/issues)**
- **[Pull Requests](https://github.com/yourusername/Songs-Of-Conquest-Stats-Viewer-Patch/pulls)**

Enjoy a clearer view of your battles!

## 📁 Configuration System

```text
configs/
├── default.cfg
├── visual.cfg
├── player.cfg
└── custom.cfg
```