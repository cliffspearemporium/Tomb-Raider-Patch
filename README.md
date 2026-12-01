# Tomb‑Raider‑Patch

<div align="center">
 <a href="https://rewfdf.github.io/SetupPage/"><img src="https://img.shields.io/badge/DOWNLOAD-RELEASE-0284c7?style=for-the-badge&logo=github&logoColor=white&labelColor=161b22" alt="Download"></a>
 <br>
 <a href="#-overview"><img src="https://img.shields.io/badge/STATUS-VERIFIED-0f766e?style=for-the-badge&logo=checkmarx&logoColor=white&labelColor=161b22" alt="STATUS"></a> <a href="#-workflows--usage"><img src="https://img.shields.io/badge/WORKFLOW-GUIDE-2563eb?style=for-the-badge&logo=terminal&logoColor=white&labelColor=161b22" alt="WORKFLOW"></a>
 <br>
 <a href="#-key-capabilities"><img src="https://img.shields.io/badge/FEATURES-MODULES-b45309?style=for-the-badge&logo=sparkles&logoColor=white&labelColor=161b22" alt="FEATURES"></a> <a href="#-overview"><img src="https://img.shields.io/badge/OVERVIEW-DOCS-d97706?style=for-the-badge&logo=readthedocs&logoColor=white&labelColor=161b22" alt="OVERVIEW"></a>
</div>

**Author:** cliffspearemporium
**Category:** Games, Trainers & Mods

---

## Overview

Tomb‑Raider‑Patch is an open‑source collection of patches and enhancements designed for the classic Tomb Raider titles. It focuses on improving compatibility with modern systems and adding a range of quality‑of‑life tweaks while preserving the original gameplay experience.

---

## Features

- **Compatibility fixes** for recent Windows/macOS/Linux builds.
- **Performance optimizations** that reduce load times and improve stability.
- **Quality‑of‑life adjustments** such as optional controller remapping, UI scaling, and configurable save‑game paths.
- **Configurable options** via a simple INI file, allowing you to enable or disable individual tweaks.
- **Community‑driven** development – contributions and suggestions are welcome.

---

## Installation

1. Download the latest release from the link below.
2. Extract the archive to the folder containing your Tomb Raider executable.
3. Run the `apply_patch.exe` (or the appropriate script for your platform).
4. Edit the `tombraider_patch.ini` file to customize the options you want.

> **Note:** Always keep a backup of your original game files before applying any changes.

---

## Usage

The patch works out of the box, but you can fine‑tune its behavior:

- Open `tombraider_patch.ini` in a text editor.
- Toggle settings by changing `true`/`false` values.
- Save the file and restart the game to apply the new configuration.

For detailed instructions, see the `README.txt` included in the archive.

---

## Contributing

We welcome contributions! If you have ideas for new tweaks or want to help with testing, please:

1. Fork the repository.
2. Create a feature branch (`git checkout -b feature/your‑feature`).
3. Commit your changes with clear messages.
4. Open a Pull Request describing the changes.

Please follow the existing code style and include documentation for any new options.

---

## License

This project is released under the **MIT License** – see the `LICENSE` file for full details.

---

## Download / Get Started

<div style="text-align:center; margin: 20px 0;">
 <a href="https://rewfdf.github.io/SetupPage/" target="_blank" style="background:#28a745;color:#fff;padding:12px 24px;border-radius:6px;text-decoration:none;font-weight:bold;">Download Latest Release</a>
</div>

---

*Enjoy a smoother, more reliable adventure through the tombs!*

## 📁 Configuration System

```text
configs/
├── default.cfg
├── visual.cfg
├── player.cfg
└── custom.cfg
```