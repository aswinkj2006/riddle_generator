<p align="center">
  <img src="assets/readme/hero.svg" alt="Hunt the Code — Riddle Access-Code Generator" width="100%" />
</p>

<p align="center">
  <strong>Single-file riddle gate that validates answers with anti-cheat cooldowns and generates checksummed <code>HTC-XXXXXX-YY</code> access codes for Hunt the Code.</strong>
</p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-blue.svg" alt="License: MIT" /></a>
  <img src="https://img.shields.io/badge/HTML5-Static%20App-E34F26?logo=html5&logoColor=white" alt="HTML5" />
  <img src="https://img.shields.io/github/last-commit/aswinkj2006/riddle_generator" alt="Last Commit" />
</p>

---

## Overview

**Riddle Generator** is the entry-gate companion to [htc_ide](https://github.com/aswinkj2006/htc_ide). Participants solve a riddle prompt to mint a checksum-verified `HTC-XXXXXX-YY` access code used to unlock the online debugging IDE.

## Features

- **Regex-Validated Riddle Bank**: Built-in `riddlesData` with flexible keyword matching.
- **Checksum Access Code Minting**: Generates `HTC-XXXXXX-YY` codes with deterministic letter/digit signature characters.
- **Anti-Cheat Cooldown Timer**: Applies timed submission penalties on wrong answers or tab switching.

## Getting Started

```bash
git clone https://github.com/aswinkj2006/riddle_generator.git
cd riddle_generator
python3 -m http.server 8000
```

Open `http://localhost:8000` in your browser (or open `index.html` directly).

## Project Structure

```text
├── assets/readme/       # README hero SVG
└── index.html           # Complete riddle UI, cooldown timer & code generator
```

## License

This project is licensed under the [MIT License](LICENSE).

## Author

**Aswin K J** — [@aswinkj2006](https://github.com/aswinkj2006)
