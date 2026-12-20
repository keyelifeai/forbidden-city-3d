# Forbidden City: Night of the Undead (1.2.0)

**A single-file (`8.70 MB`), zero-server, offline-playable 3D action-adventure game built with GPT-6.3 Astra, Blender 5.2.1 (`bpy`), and Three.js.**

> **[Play Online →](https://keyelifeai.github.io/forbidden-city-3d/)**

![Title Screen and Hall of Supreme Harmony](screenshots/01-title.png)

## Why I Built This

Most model launch benchmarks test toy prompts. Right after OpenAI released GPT-6.3 Astra on December 12, 2026, I wanted to see whether it could finish a multi-stage 3D engineering pipeline end-to-end: procedural architectural assets, rigged characters, Three.js gameplay loop, automated QA, and iterative player-feel polish (`1.0 → 1.1 → 1.2`).

This repo hosts the self-contained playable build (`index.html`, `8,697,427` bytes). Open it in Chrome with WebGL 2 enabled — it runs locally even with Wi-Fi turned off.

## Screenshots

| Inner Golden Water Bridge (Over-the-Shoulder) | Ward-Ring Night Defense (v1.2) |
| --- | --- |
| ![Inner Golden Water Bridge](screenshots/06-bridge.png) | ![Ward Ring Combat](screenshots/04-ward-ring.png) |

## Engineering Facts (Measured)

- **Bundle**: Single self-contained HTML file (`8.70 MB`), zero external CDN or runtime requests, first paint in `219 ms` (tested on Mac mini M4 16 GB, Chrome 1080p)
- **Performance**: Steady **60 FPS** at 1080p High quality
- **Assets**: Procedural **Blender 5.2.1 `bpy`** pipeline producing `6` GLB assets, `78` meshes, and `26` skeletal animations (zero third-party models/textures/audio)
- **Game Scope**: Compressed north–south Imperial Axis (Meridian Gate → Inner Golden Water Bridges → Three Outer Halls → Inner Court → Imperial Garden), `8` chapters, `26` main objectives, `6` timed night-watch defenses, `2` endings
- **Iterations (`1.1` + `1.2`)**: Persistent `localStorage` checkpoints + exportable `FC1:` save codes, 3 difficulty modes, `1.55×` headshot crits, `Space` dash-knockback, endgame boss wave, golden ward-ring boundary, clickable axis map pins
- **QA**: `34` automated unit/logic tests + headless offline browser playthrough

## Controls

| Key | Action |
| --- | --- |
| `W / A / S / D` | Move (hold `Shift` to sprint) |
| Mouse / Arrows | Look (or `Alt + Drag` if pointer lock is blocked) |
| Right-Click / `C` / Left-Click | Aim / fire light-seal shot |
| `1 / 2 / Q` / Scroll | Switch Firefly / Dawnbreak (piercing knockback) |
| `Space` | Dash-knockback (stamina cost, brief i-frames) |
| `R` / `E` / `F` | Reload / interact / medkit |
| `M` or `Tab` | Pause & open axis map (click dots to track) |
| `Esc` | Pause & settings (quality, difficulty, saves) |

## 中文简介

**《紫禁城：尸变之夜 1.2.0》** —— 单个 **`8.70 MB`** 离线 HTML 文件、断网双击即玩的 3D 动作冒险游戏。

- **技术栈**：GPT-6.3 Astra 多阶段编排 + Blender 5.2.1（`bpy` 程序化生成 6 个 GLB / 78 个网格 / 26 段骨骼动画）+ Three.js
- **体量与性能**：午门到御花园 8 章节 / 26 主线目标 / 6 场限时守夜 / 2 种结局；M4 16GB Chrome 1080p 稳跑 **60 FPS**，首帧 `219 ms`
- **v1.1 & v1.2 迭代**：本地持久化存档（支持 `FC1:` 跨设备存档码）、三档难度、头部 `1.55×` 暴击、`Space` 闪步震退、终局首领、守夜灯界光幕、地图点击追踪，34 项自动测试全过

Built by **Keye (`@keyelifeai`)** as part of a 60-day Build-in-Public AI experiment. Licensed under [MIT](LICENSE).
