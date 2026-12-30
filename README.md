# CatCursor · 猫猫光标 Windows Rust 版

简体中文 · [English](README.en.md)

> **本仓库为项目入口。Windows Rust 版源码、更新、问题反馈与正式发布均在 [CatCursor-Windows-rust](https://github.com/snowmanwa/CatCursor-Windows-rust) 统一维护。**

[![CatCursor Rust v0.8.1](https://img.shields.io/badge/Windows%20Rust-v0.8.1-2176ae)](https://github.com/snowmanwa/CatCursor-Windows-rust/releases/tag/v0.8.1)
[![MIT](https://img.shields.io/badge/License-MIT-green)](https://github.com/snowmanwa/CatCursor-Windows-rust/blob/main/LICENSE)

<p align="center"><a href="https://github.com/snowmanwa/CatCursor-Windows-rust"><img src="https://raw.githubusercontent.com/snowmanwa/CatCursor-Windows-rust/main/docs/v08-15-native-pets.png" alt="15 款真实原生渲染动物"></a></p>

## v0.8.1 正式版

- [Windows x64 独立 EXE](https://github.com/snowmanwa/CatCursor-Windows-rust/releases/download/v0.8.1/CatCursor-Rust-v0.8.1-Windows-x64.exe)
- [Windows x64 便携 ZIP](https://github.com/snowmanwa/CatCursor-Windows-rust/releases/download/v0.8.1/CatCursor-Rust-v0.8.1-Windows-x64.zip)
- [更新说明与 SHA-256 校验](https://github.com/snowmanwa/CatCursor-Windows-rust/releases/tag/v0.8.1)
- [进入 Rust 项目主页 / 源码](https://github.com/snowmanwa/CatCursor-Windows-rust) · [反馈问题](https://github.com/snowmanwa/CatCursor-Windows-rust/issues)

纯 Rust + Win32 + Direct2D 实时渲染，15 款动物；多线程烘焙、低内存缓存、Win11 风格设置、明暗主题与毛玻璃。v0.8.1 动物、大小、透明度和指针模式即时切换，无需点应用；未缓存尺寸稳定 200ms 后才开启后台烘焙。

维护者已实机试用，切换正常，未发现明显 Bug。完整长期、DPI 和性能实机验收尚未覆盖；程序仅手动下载，不推送自动更新。如出现异常可回退 [v0.8.0](https://github.com/snowmanwa/CatCursor-Windows-rust/releases/tag/v0.8.0)，保留原设置与缓存。

![实际亮色设置截图](https://raw.githubusercontent.com/snowmanwa/CatCursor-Windows-rust/main/docs/v08-settings-light.png)

## 原项目与致谢

此处原先是 [SpaceX-Vision/CatCursor](https://github.com/SpaceX-Vision/CatCursor) 的 macOS fork。[原 macOS 源码与 README 归档](https://github.com/snowmanwa/CatCursor/tree/archive/macos-fork-20261230) 保留完整历史，未删除源文件；macOS 用户请前往原项目，Windows 用户请前往上述独立 Rust 项目。

感谢原作者 [SpaceX-Vision](https://github.com/SpaceX-Vision/CatCursor)、素材作者 [@bitan_builds](https://x.com/bitan_builds)、Windows 上游 [libook/CatCursor-Windows](https://github.com/libook/CatCursor-Windows)、[ICLiuLi/CatCursor4Win](https://github.com/ICLiuLi/CatCursor4Win) 及社区贡献者。Rust 项目是独立移植，并非上游官方版本；保留 MIT 许可和原作者署名。
