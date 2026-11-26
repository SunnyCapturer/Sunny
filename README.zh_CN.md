<div align="center">

<img src="src/resources/logo/logo.svg" width="96" alt="Sunny" />

# Sunny

**跨平台截图、标注、OCR 与图片翻译工具，支持 Windows、macOS 和 Linux。**

**简体中文** · [English](README.md)

<img src="https://img.shields.io/badge/Sunny-2.x-4C8C4A" alt="Sunny 2.x" />
<img src="https://img.shields.io/badge/status-historic%20archive-inactive" alt="历史归档" />
<img src="https://img.shields.io/badge/C%2B%2B-17-00599C" alt="C++17" />
<img src="https://img.shields.io/badge/Qt-5.15%20%7C%206-41CD52" alt="Qt 5.15 | 6" />
<img src="https://img.shields.io/badge/CMake-3.5%2B-064F8C" alt="CMake 3.5+" />

</div>

> **Sunny 2.x 已停止更新，此仓库作为历史归档保存。** Sunny 的官网、代码与完整提交历史现已迁至 [XMuli/Sunny](https://github.com/XMuli/Sunny)。本仓库保留 Sunny 2.x 的代码树（至 `v1.6.3`），以及 `v1.0.0`（2023 年 10 月）至 `v1.6.2`（2024 年 5 月）的发布标签。

<p align="center"><img src="assets/sunny-homepage.png" width="900" alt="Sunny 官网" /></p>

## 简介

Sunny 2.x 是一款使用 C++17 与 Qt 编写的桌面截图工具，也是 SunnyCapturer 系列的第二代作品。一个窗口完成全部工作：框选屏幕区域，就地标注或调整样式，然后复制、保存或贴到桌面。

## 功能

- **截图** — 区域、自动识别的窗口、全屏、延时截图、固定自定义尺寸、重截上次区域
- **标注** — 矩形、椭圆、箭头、自由画笔、记号笔、马赛克、文字、序号与橡皮擦，支持多级撤销与重做
- **识别** — 对截图内容做 OCR 与图片翻译，可切换在线服务
- **扩展** — 滚动（长）截图、贴图置顶、放大镜与取色器
- **桌面集成** — 全局快捷键、托盘菜单、按文件名模板的快速保存与自动保存、亚克力窗口效果、开机自启
- **多语言** — 英语、简体中文、繁体中文、巴西葡萄牙语、德语

## 现在去哪里找 Sunny

| | |
| --- | --- |
| 官网 | <https://sunny.xmuli.tech/zh-cn/> |
| 代码与提交历史 | <https://github.com/XMuli/Sunny> |
| 本仓库保留的发布标签 | <https://github.com/SunnyCapturer/Sunny/tags> |
| SnipArc（当前维护的工具） | <https://sniparc.mosuzo.com/zh-cn/download> |
| 截图工具档案 | <https://screenshot-archive.xmuli.tech/> |

## 构建

环境要求：CMake 3.5+、支持 C++17 的编译器，以及带 Widgets、Xml、Svg、Network、LinguistTools 模块的 Qt 5.15 或 Qt 6。QHotkey 与公共 tripartite 库以 git 子模块方式引入。

```bash
git submodule update --init --recursive
cmake -B build -S .
cmake --build build -j
```

Windows 下可直接运行 `build.bat`，在 `build/` 生成 Visual Studio 2022 x64 工程。Linux 安装包由 CPack（`.deb`）与 linuxdeployqt（AppImage）打包，macOS 由 `macdeployqt -dmg` 打包。

## 许可证

每个文件均带 SPDX 声明，Sunny 2.x 以 MIT 许可证发布。

---

<sub>Sunny 是 [XMuli](https://github.com/XMuli) 的 [SunnyCapturer](https://github.com/SunnyCapturer) 系列作品之一。</sub>
