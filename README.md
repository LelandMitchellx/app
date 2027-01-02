<p align="center">
  <img src="./launcher.png" width="96" height="96" alt="Tintok Logo" />
</p>

<h1 align="center">Tintok</h1>

<p align="center">
  跨平台多媒体聚合与消费客户端 · 支持 Android / Windows / iOS / macOS
</p>

<p align="center">
  <a href="https://sksk.app/">官网文档</a> ·
  <a href="https://github.com/lelandmitchellx/sksk/releases">下载安装</a> ·
  <a href="https://github.com/lelandmitchellx/market">官方扩展</a> ·
  <a href="https://github.com/lelandmitchellx/community">社区扩展</a> ·
  <a href="https://t.me/AsukaChats">交流群</a>
</p>

---

## 应用简介

**Tintok** 是一款基于 Flutter 构建的跨平台多媒体聚合与消费客户端，通过可插拔的 JS 规则源将分散的视频、音频、直播、漫画与小说内容统一到同一套流畅、克制的界面体验中。

### 核心特性

- **四端覆盖**：原生支持 Android、Windows、iOS 与 macOS，自适应桌面与移动端布局及深浅色主题。
- **可插拔 JS 规则源**：客户端内可直接浏览、安装与更新官方市场及社区扩展，按需组合内容来源。
- **全形态媒体消费**：内置视频播放、后台音频播放、漫画阅读、小说阅读与直播流支持。
- **嗅探与边下边播**：集成共享浏览器媒体嗅探与嵌入式 BitTorrent 引擎，支持磁力链接边下边播。
- **内置规则源调试与投稿**：支持在应用内编写/验证扩展，并一键免登录向社区仓库提交扩展 PR。

## 下载与安装

请前往 **[GitHub Releases](https://github.com/lelandmitchellx/sksk/releases)**（或直接查看 **[最新正式版](https://github.com/lelandmitchellx/sksk/releases/latest)**）按系统选择对应安装包：

| 平台 | 架构 | 安装包格式 | 说明 |
| :--- | :--- | :--- | :--- |
| **Android** | `arm64-v8a` | `.apk` | 下载后直接安装 |
| **Windows** | `x64` | `-setup.exe` / `-portable.zip` | 提供标准安装版与免安装便携版 |
| **macOS** | Apple Silicon (`arm64`) | `.dmg` | 打开后拖入「应用程序」文件夹 |
| **iOS** | `arm64` | `-unsigned.ipa` | 无签安装包，可通过 TrollStore / AltStore / SideStore 等方式侧载 |

> 更多使用说明与常见问题请查看官网文档：[https://sksk.app/](https://sksk.app/)

## 扩展生态

- **官方扩展市场**：[lelandmitchellx/market](https://github.com/lelandmitchellx/market) — 官方维护的规则源脚本（清单：`https://lelandmitchellx.github.io/market/index.json`）
- **社区扩展仓库**：[lelandmitchellx/community](https://github.com/lelandmitchellx/community) — 社区开发者投稿与共享的规则源（清单：`https://lelandmitchellx.github.io/community/index.json`）
- **规则源编写文档**：[`skills/tintok-provider/`](https://github.com/lelandmitchellx/sksk/tree/master/skills/tintok-provider) — 包含接口契约与 AI 辅助编写技能（`SKILL.md`、`CONTRACT.md`）

## 交流与反馈

- 官网与使用文档：[https://sksk.app/](https://sksk.app/)
- Telegram 交流群：[https://t.me/AsukaChats](https://t.me/AsukaChats)

<details>
<summary>客户端远程配置与托管文件说明（由主仓库 CI 自动同步）</summary>

- 远程配置：`https://lelandmitchellx.github.io/sksk/configs.json`
- 更新清单：`https://lelandmitchellx.github.io/sksk/update.json`
- 本仓库文件由主仓库工作流自动同步生成，请勿直接提交修改 PR。

</details>
