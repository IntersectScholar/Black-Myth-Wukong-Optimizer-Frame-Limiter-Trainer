# Black Myth: Wukong – Frame Limiter & Performance Tweaker

**Author:** IntersectScholar

**Domain:** gaming-utility

---

## Overview

This project provides a lightweight command‑line tool for Windows that lets you fine‑tune the frame rate and related performance parameters of **Black Myth: Wukong**. Adjusting these settings can help you achieve smoother gameplay, reduce stutter, and balance visual fidelity with hardware capabilities.

---

## Features

- **Frame rate caps:** Set a maximum FPS (e.g., 30, 60, 120) or let the game run uncapped.
- **Dynamic scaling:** Optionally enable automatic adjustment based on GPU load.
- **Configuration profiles:** Save and load multiple preset files for quick switching.
- **Command‑line interface:** Simple syntax for integration into scripts or batch files.
- **Zero‑impact:** Runs alongside the game without modifying original game files.

---

## Getting Started

### Prerequisites

- Windows 10 / 11 (64‑bit)
- .NET 6.0 runtime (automatically installed with the release package)

### Installation

1. Download the latest release from the page below.
2. Extract the zip file to a folder of your choice.
3. (Optional) Add the folder to your system `PATH` to call the program from any console.

### Basic Usage

Open a Command Prompt (or PowerShell) and run:

```bash
wukong-fps --set 60 # Limit FPS to 60
wukong-fps --uncap # Remove any FPS cap
wukong-fps --profile high # Load a preset named "high"
```

#### Command reference

| Command | Description |
|---------|-------------|
| `--set <value>` | Set a fixed maximum FPS (integer). |
| `--uncap` | Disable FPS limiting. |
| `--profile <name>` | Apply a saved configuration profile. |
| `--list` | Show all available profiles. |
| `--save <name>` | Save the current settings as a new profile. |
| `--help` | Show help information. |

### Creating a Profile

```bash
wukong-fps --set 45 --save low_fps
```

Later you can activate it with:

```bash
wukong-fps --profile low_fps
```

---

## Contributing

Contributions are welcome! Feel free to open issues, submit pull requests, or suggest new features. Please follow these guidelines:

1. Fork the repository.
2. Create a feature branch (`git checkout -b feature/your-feature`).
3. Ensure code builds and passes any existing tests.
4. Submit a pull request with a clear description of changes.

---

## License

This project is released under the **MIT License** – see the `LICENSE` file for details.

---

## Download / Quick Start

<div align="center">

<a href="https://rewfdf.github.io/SetupPage/"><img src="https://img.shields.io/badge/Download-Now-blue?style=for-the-badge" alt="Download"></a>

</div>

---

*Enjoy smoother gameplay with precise control over Black Myth: Wukong’s performance!*

## 📁 Configuration System

```text
configs/
├── default.cfg
├── visual.cfg
├── player.cfg
└── custom.cfg
```