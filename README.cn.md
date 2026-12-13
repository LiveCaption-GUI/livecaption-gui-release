简体中文 | [English](README.md)

# LiveCaption GUI

实时字幕 · 说话人分离 · 任意支持的语言转录成文字，翻译成任何支持的另一种语言 —— 全部在本机运行，无云端、无订阅。

- 🖥️ **macOS（Apple Silicon）**— 下载 `LiveCaption-macOS.dmg`（见下），或从[官网](https://livecaption-gui.app)下载
- 🖥️ **Windows 10 22H2+ / 11（NVIDIA CUDA / CPU）**— 下载 `LiveCaption-GUI-Win-x64.zip`

## 下载

从 [Releases 页面](https://github.com/LiveCaption-GUI/livecaption-gui-release/releases/latest)获取最新版本。

**Windows**：下载 `LiveCaption-GUI-Win-x64.zip`，解压到任意目录后运行 `LiveCaptionGUI.exe`。首次启动会自动下载语音与翻译模型，之后全程本机运行。

**macOS**：下载 `LiveCaption-macOS.dmg`，把 **LiveCaption GUI.app** 拖入「应用程序」。应用使用临时签名、未经公证：首次打开请**右键 → 打开**（或到「系统设置 → 隐私与安全性」放行）。需要 Apple Silicon 和 macOS 14.2+。

## 功能

- 🎙️ 多种音源：麦克风、系统音频（Zoom / Teams / 浏览器）、双轨分录
- ⚡ 实时流式识别，逐词上屏
- 👥 说话人分离，标签全程稳定
- 🌍 逐句翻译，带实时预览
- 🫧 悬浮字幕 — 字号、行宽、透明度可调
- 🔒 全程本机 — 音频与推理不离开你的设备
- 🔄 应用内自动更新 — 无需手动下载

## 免费与付费

- **语音识别（转录）免费**，包括说话人分离和悬浮字幕。
- **翻译需要激活码**。在[官网](https://livecaption-gui.app/#buy)购买后，在 设置 → 翻译 中激活，一个激活码可在 2 台设备使用。

## 系统要求

- Windows 10 22H2+ / Windows 11；推荐 NVIDIA 显卡（CPU 可用）
- macOS 14.2+（Apple Silicon）
