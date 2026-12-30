# CatCursor · Windows Rust port

[简体中文](README.md) · English

> **This repository is a landing page. The independently maintained Rust source, releases, issues and documentation are in [CatCursor-Windows-rust](https://github.com/snowmanwa/CatCursor-Windows-rust).**

![15 actual native pet renders](https://raw.githubusercontent.com/snowmanwa/CatCursor-Windows-rust/main/docs/v08-15-native-pets.png)

## Official v0.8.1

- [Standalone Windows x64 EXE](https://github.com/snowmanwa/CatCursor-Windows-rust/releases/download/v0.8.1/CatCursor-Rust-v0.8.1-Windows-x64.exe)
- [Portable Windows x64 ZIP](https://github.com/snowmanwa/CatCursor-Windows-rust/releases/download/v0.8.1/CatCursor-Rust-v0.8.1-Windows-x64.zip)
- [Release notes and SHA-256 checksums](https://github.com/snowmanwa/CatCursor-Windows-rust/releases/tag/v0.8.1)
- [Main Rust repository](https://github.com/snowmanwa/CatCursor-Windows-rust) · [Report an issue](https://github.com/snowmanwa/CatCursor-Windows-rust/issues)

15 real-time native Rust + Win32 + Direct2D pets, multi-threaded local baking, low-memory caches, native light/dark settings and acrylic styling. Animal, size, pointer and opacity changes apply immediately. Uncached size targets start baking after a 200 ms trailing delay.

The maintainer has tested switching on a physical Windows device and reported no obvious bugs. Comprehensive long-duration, DPI and hardware performance testing remains incomplete. This official release is manual-download only; automatic update notification remains on v0.8.0. Roll back to [v0.8.0](https://github.com/snowmanwa/CatCursor-Windows-rust/releases/tag/v0.8.0) if necessary, keeping preferences and caches.

![Native light settings screenshot](https://raw.githubusercontent.com/snowmanwa/CatCursor-Windows-rust/main/docs/v08-settings-light.png)

## Original project and credits

The original [macOS fork and history](https://github.com/snowmanwa/CatCursor/tree/archive/macos-fork-20261230) are preserved. For macOS, use upstream [SpaceX-Vision/CatCursor](https://github.com/SpaceX-Vision/CatCursor). Thanks to SpaceX-Vision, original artwork author [@bitan_builds](https://x.com/bitan_builds), [libook/CatCursor-Windows](https://github.com/libook/CatCursor-Windows), [ICLiuLi/CatCursor4Win](https://github.com/ICLiuLi/CatCursor4Win), and contributors. This independent Rust port retains MIT licensing and attribution; it is not an official upstream build.
