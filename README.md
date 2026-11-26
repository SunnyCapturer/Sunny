<div align="center">

<img src="src/resources/logo/logo.svg" width="96" alt="Sunny" />

# Sunny

**Screenshot, annotation, OCR and image translation for Windows, macOS and Linux.**

[简体中文](README.zh_CN.md) · **English**

<img src="https://img.shields.io/badge/Sunny-2.x-4C8C4A" alt="Sunny 2.x" />
<img src="https://img.shields.io/badge/status-historic%20archive-inactive" alt="Historic archive" />
<img src="https://img.shields.io/badge/C%2B%2B-17-00599C" alt="C++17" />
<img src="https://img.shields.io/badge/Qt-5.15%20%7C%206-41CD52" alt="Qt 5.15 | 6" />
<img src="https://img.shields.io/badge/CMake-3.5%2B-064F8C" alt="CMake 3.5+" />

</div>

> **Sunny 2.x is frozen and kept here as a historic archive.** The Sunny website, the code and its full commit history now live in [XMuli/Sunny](https://github.com/XMuli/Sunny). This repository preserves the Sunny 2.x tree (up to `v1.6.3`) and the release tags from `v1.0.0` (October 2023) to `v1.6.2` (May 2024).

<p align="center"><img src="assets/sunny-homepage.png" width="900" alt="Sunny website" /></p>

## Overview

Sunny 2.x is a desktop screenshot tool written in C++17 with Qt, the second generation of the SunnyCapturer series. One window does the whole job: capture an area of the screen, restyle or annotate it in place, then copy, save or pin the result.

## Features

- **Capture** — region, detected window, full screen, delayed capture, fixed custom size, re-capture of the last region
- **Annotate** — rectangle, ellipse, arrow, freehand pencil, marker, mosaic, text, serial numbers and eraser, with multi-level undo and redo
- **Recognise** — OCR and image translation on the captured image, with switchable online services
- **Extras** — scrolling (long) capture, pin to desktop, magnifier and colour picker
- **Desktop integration** — global hotkeys, tray menu, quick save and auto save with file-name templates, acrylic window effect, autostart
- **Languages** — English, Simplified Chinese, Traditional Chinese, Brazilian Portuguese and German

## Where to find Sunny now

| | |
| --- | --- |
| Website | <https://sunny.xmuli.tech/> |
| Code and commit history | <https://github.com/XMuli/Sunny> |
| Release tags kept in this repository | <https://github.com/SunnyCapturer/Sunny/tags> |
| SnipArc (the tool we maintain today) | <https://sniparc.mosuzo.com/download> |
| Screenshot tool archive | <https://screenshot-archive.xmuli.tech/> |

## Building

Requirements: CMake 3.5+, a C++17 compiler and Qt 5.15 or Qt 6 with the Widgets, Xml, Svg, Network and LinguistTools modules. QHotkey and the shared tripartite library are git submodules.

```bash
git submodule update --init --recursive
cmake -B build -S .
cmake --build build -j
```

On Windows, `build.bat` generates a Visual Studio 2022 x64 solution in `build/`. Linux packages were produced with CPack (`.deb`) and linuxdeployqt (AppImage); the macOS bundle with `macdeployqt -dmg`.

## License

Every file carries an SPDX header; Sunny 2.x is released under the MIT license.

---

<sub>Sunny is part of the [SunnyCapturer](https://github.com/SunnyCapturer) series by [XMuli](https://github.com/XMuli).</sub>
