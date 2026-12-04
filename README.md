# 🪞 Pocket Mirror: GoldenerTraum — Gothic Victorian Theme Suite for Google Antigravity

<div align="center">

<h3>
  <b>🌐 English</b>
  &nbsp;|&nbsp;
  <a href="README.zh-CN.md">🇨🇳 简体中文</a>
</h3>

[![Version](https://img.shields.io/badge/version-5.5.5--pocket--mirror-800020.svg?style=for-the-badge)](https://github.com/IllyaOnstein/antigravity-pocket-mirror-theme)
[![Antigravity](https://img.shields.io/badge/Antigravity-2.34.0%20~%202.38.0%2B-D4AF37.svg?style=for-the-badge)](https://github.com/IllyaOnstein/antigravity-pocket-mirror-theme)
[![Node](https://img.shields.io/badge/node-%3E%3D22.0.0-339933.svg?style=for-the-badge)](https://nodejs.org/)
[![Platform](https://img.shields.io/badge/platform-Windows%20%7C%20macOS%20%7C%20Linux-4A0E17.svg?style=for-the-badge)](https://github.com/IllyaOnstein/antigravity-pocket-mirror-theme)
[![Style](https://img.shields.io/badge/style-Gothic%20Victorian%20%26%20JRPG-gold.svg?style=for-the-badge)](https://github.com/IllyaOnstein/antigravity-pocket-mirror-theme)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg?style=for-the-badge)](LICENSE)

<br/>

**“Transform your cold modern AI programming workbench into a majestic gothic theatre woven of crimson velvet, dark golden roses, and baroque mysteries.”**

<br/>

<div align="center">
  <img src="assets/showcase/anim-welcome-hero.gif" width="800" alt="Pocket Mirror Theme Welcome Hero - Gilded Rose Crest Ambient Shimmer Animation" />
</div>

</div>

---

## 🌹 Overview

**Antigravity Pocket Mirror Theme** is a comprehensive, full-stack immersive gothic baroque customization suite engineered for **Google Antigravity (supporting 2.34.0 – 2.38.0+)**.

Drawing artistic inspiration from the legendary psychological gothic mystery indie masterpiece **《Pocket Mirror: GoldenerTraum》**, this project thoroughly reimagines Antigravity's visual presentation, animation ergonomics, and system interaction:
- 🎭 **The Velvet Opera Stage & Curtains**: Heart-diamond damask wallpaper and baroque filigree prompt container;
- ❄️ **Theatrical Winter Snowfall & 2D Arch Physics**: Full-stage snow drifting down from behind the top crimson curtains, colliding in real-time 2D with exposed golden roses, arch ribs, and outer scroll wings via sandpile physics (zero mid-air cobwebs) alongside alpha-masked holiday frost;
- 🛋️ **Victorian Parlour Viewport Linkage**: Breakthrough CSS viewport anchorage that resolves sidebar stretching and background fractures;
- 🎮 **Dual-Layer JRPG State Machine Panel (v2.2)**: Fully interactive RPG Maker style system hub (`Scene_Menu` / `Scene_Settings` / `Scene_Item`) featuring custom portrait studio, SQLite Token Analytics, bilingual EN/ZH switcher, tactile SFX, and instant `Alt+Shift+M` native fallback;
- 🖼️ **Mirrored Frame Conversation Slots**: Vertically centered symmetric picture frames, subtle ambient glow, and animated rose cursors;
- ⚙️ **Non-Invasive Hot Injection Engine**: Native Chrome DevTools Protocol (CDP) runtime injection without tampering with client `.asar` or signatures, enabling `2.5s` hot reloading.

> 🤖 **AI Agent Deployment Contract**: For an automated installation and modification protocol tailored for AI Agents, consult the root contract **[`SKILL.md`](SKILL.md)**.

---

## 🖼️ Visual Showcase Gallery

### 🎭 Act I: The Velvet Opera Stage & Dialogue
> Velvet tassel curtains frame the canvas on both sides, while the dialogue space is dressed in midnight wine-red heart-diamond damask. Every conversation bubble is set within an antique baroque gilded picture frame, bordered by intertwining dark golden rose filigree.

<div align="center">
  <img src="assets/showcase/anim-theatre-curtains.gif" width="800" alt="Velvet Curtains Opening and Closing Animation" />
  <p><em>▲ Theatrical Immersion: Velvet curtains gracefully cascading open to unveil the grand dialogue stage</em></p>
</div>

![Velvet Opera Stage Dialogue Interface](assets/showcase/theatre-dialogue.png)

#### 🌸 Animated Working Rose Indicator
While the Agent conducts extended thinking, tool execution, or deep code auditing, the status container blossoms with an animated spinning rose alongside real-time metrics:

<div align="center">
  <img src="assets/showcase/anim-working-rose.gif" width="340" alt="Working Rose Animation" />
  <p><em>▲ Active Execution: Animated revolving rose with real-time telemetry (Hold · Context Window · tok/s)</em></p>
</div>

#### ❄️ Theatrical Winter Snowfall & 2D Arch Accumulation
Soft winter snowflakes emerge from behind the top crimson velvet curtains and drift down across the stage—passing through leaf gaps to settle naturally on exposed golden roses, the inner gothic arch rib, and outer scrollwork via 2D sandpile physics (zero drift at startup, accumulating into cozy snow caps within ~15s):

<div align="center">
  <img src="assets/showcase/anim-winter-snow.gif" width="800" alt="Full-Stage Winter Snowfall and 2D Sandpile Arch Accumulation Animation" />
  <p><em>▲ Full-Stage Winter Atmosphere: Snowflakes emerging under top curtains & settling physically on the rose filigree arch</em></p>
</div>

---

### 🛋️ Act II: Victorian Parlour & Viewport-Linked Panorama
> Vintage tufted leather crimson velvet sofa, antique gilded dressing mirror, birdcage chandelier, and rich hardwood parquet. Centered overhead hangs the gothic filigree command hub, offering swift access to Code Review, Open Files, Terminal, Built-in Browser, Secondary Questions, and Extensions.

![Victorian Parlour Panorama with Centered Gothic Menu](assets/showcase/victorian-room-panorama.png)

#### 💡 Architectural Innovation: Seamless Viewport Panorama
Expanding and collapsing sidebars traditionally fractures or stretches background artwork. This theme introduces an absolute viewport anchorage paradigm:
```css
/* user/custom.css Viewport Anchorage Engine */
.bg-sidebar,
[data-side-panel-body],
.ag-stage-background {
  background-image: url('../assets/sidebar_room_panorama.webp');
  background-attachment: fixed !important;
  background-position: left top !important;
  background-size: cover !important;
  background-repeat: no-repeat !important;
}
```
Regardless of whether the left drawer or right auxiliary sidecars are collapsed, resized, or dragged, the background panorama **locks together with pixel perfection**, unveiling a unified Victorian parlour painting across your entire screen!

---

### 🎮 Act III: Dual-Layer JRPG State Machine System (`v2.2`)
> Rebuilt around a zero-jank hierarchical RPG Maker state machine with full-tree DOM preservation, live Base-UI portal stacking (`z-index`), tactile WebAudio SFX, and instant native rollback.

<div align="center">
  <img src="assets/showcase/anim-jrpg-settings.gif" width="800" alt="JRPG State Machine Interactive Animation" />
  <p><em>▲ Real-time Interaction: Fluid navigation across Scene_Menu, Scene_Settings, and Scene_Item</em></p>
</div>

- **Royal Status Chamber (`Scene_Menu`)**: Full-body character portrait with interactive drag/zoom/custom image uploader, royal crest avatar, live session timer, clickable **Context / Token Analytics** stat, EN/ZH quick pill, SFX mute toggle, and full grid keyboard navigation (`↑↓←→ / WASD / Z / Enter / X / Esc`);
- **System Configuration (`Scene_Settings`)**: Dynamic top tab ribbon with horizontal mouse-wheel & `Q/E` navigation covering every native Antigravity settings tab (`General`, `Application`, `Appearance`, `Shortcuts`, `Notifications`, `Models`, `Browser`, `Provide Feedback`, `Account`, plus local SQLite **Token Analytics**), with proper popup/color-picker/dialog portal layering and `Esc` sub-dialog isolation;
- **Memory Slot Loader (`Scene_Item`)**: Accessible via `Conversations`, displaying live sidebar sessions with relative timestamps (`All` / `Active` / `Recent` filters), instant session switching, and one-click toggle to `Native Config`.

> [!TIP]
> **Instant Toggle & Safe Native Fallback (`Alt+Shift+M` / `user/config.json`)**:
> - Press **`Alt+Shift+M`** or click the draggable **`Mirror · ON / OFF`** floating dock at any time to switch cleanly between the Pocket Mirror gothic UI and vanilla Antigravity without restarting.
> - To keep the gothic stage while using Antigravity's vanilla settings modal instead of the JRPG menu, simply set `"jrpgSettings": false` under `modules` in `user/config.json` (changes hot-reload within `2.5s`).

---

### 📜 Act IV: The Memory Gallery & Mirrored Frame Slots
> Sidebar conversation lists discard dull flat rectangles. Each dialogue session is nestled inside a gilded antique picture frame (`SL_Box_Mirrored`). Hovering triggers ambient radiance while the golden rose crest (`GEN_RoseCursor`) dynamically tracks your focus:

<div align="center">
  <img src="assets/showcase/anim-conversation-slots.gif" width="600" alt="Conversation Slot Animation" />
  <p><em>▲ Interaction Ergonomics: Ambient glow on hover and dynamic rose tracking cursor</em></p>
</div>

![Conversation Frame Slots Detail](assets/showcase/conversation-slots.png)

---

### 👑 Act V: Custom Baroque Crest & Desktop Icon
> A bespoke baroque gold rose desktop icon specifically tailored for the suite. Midnight obsidian base encircled by climbing thorny rose boughs surrounding the Antigravity emblem, available in both `.png` and multi-resolution Windows `.ico` format.

<div align="center">
  <img src="assets/showcase/desktop-app-icon.png" width="220" alt="Pocket Mirror Desktop Icon" />
  <p><em>▲ Collector's Antigravity Application Icon (Located at <code>assets/showcase/desktop-app-icon.ico</code>)</em></p>
</div>

---

## 🏛️ Architecture & Technical Innovations

| Key Innovation | Implementation Mechanism | User & Developer Benefits |
| :--- | :--- | :--- |
| **Seamless Viewport Panorama** | `background-attachment: fixed` + Absolute viewport anchoring | Eliminates background fragmentation when resizing sidebars and drawers |
| **JRPG State Machine Controller** | `user/custom.js` global keyboard listeners (`Z/X/C/Enter/Esc`) | Immersive retro gaming ergonomics and fluid navigation without mouse clicks |
| **Non-Invasive CDP Hot Reload** | Chrome DevTools Protocol runtime discovery & style mounting | Zero tampering with `.asar` files or binary code signatures |
| **Physical Layer Decoupling** | Pure separation between `core/` (read-only) and `user/` (custom) | Pull upstream updates without overwriting customized assets or CSS |
| **Four-Tier Classic Typography** | `Anthropic Serif` × Sarasa Mono Slab SC × DirectWrite optimizations | Eliminates font rendering blurriness on Windows and brings literary warmth |
| **1,942 Seamless Translations** | `WeakMap` incremental DOM observers with strict code isolation | Native-quality bilingual fluency with instant runtime switching |

---

## 🚀 Quick Start Guide

> 🌐 **Language Support (Pure English by Default)**:
> This theme suite installs in **pure vanilla English by default**, preserving your native IDE display language while delivering the complete gothic visual overhaul. If you wish to enable the optional built-in Chinese localization, simply run `node install.mjs install --lang zh` or set `"i18n": true` in `user/config.json`.

### 1. Prerequisites
- **Node.js**: `>= 22.0.0` (Recommended **`>= 22.13.0`** with native `node:sqlite` telemetry);
- **Google Antigravity**: Latest official release (`2.34.0 – 2.38.0+`).

### 2. Autonomous AI Agent Installation
Simply copy and prompt your AI Agent (Antigravity, Claude Code, or Cursor):

```markdown
Please clone and deploy the Pocket Mirror Theme Suite for my Antigravity environment:
1. Clone repository: git clone https://github.com/IllyaOnstein/antigravity-pocket-mirror-theme.git
2. Review SKILL.md and README.md: keep `core/` read-only, customize only in `user/` (`user/config.json` controls `"i18n"` and `"jrpgSettings"`).
3. Run `node install.mjs install` to mount injection hooks and daemon configurations (add `--lang zh` if you want full Simplified Chinese UI localization).
4. Run `node install.mjs verify` (or `node install.mjs relaunch` if Antigravity isn't started with CDP yet) to confirm styles and CDP injection status.
```

### 3. Manual Installation

```bash
# 1. Clone this repository into your environment
git clone https://github.com/IllyaOnstein/antigravity-pocket-mirror-theme.git
cd antigravity-pocket-mirror-theme

# 2. Audit runtime environment and fonts
node install.mjs doctor

# 3. Perform one-click installation
node install.mjs install

# 4. Relaunch Antigravity client with debugging port mounted
node install.mjs relaunch

# 5. Verify deployment health
node install.mjs verify
```

---

## 🎨 Applying Custom Windows Desktop Icon

1. Locate **`desktop-app-icon.ico`** within `assets/showcase/`;
2. Copy it to a persistent configuration path (e.g., `C:\Users\<YourUser>\.gemini\antigravity\theme-patch\assets\desktop-app-icon.ico`);
3. Right-click the **Antigravity** shortcut on your Desktop and select **Properties**;
4. Click **Change Icon...**, browse to and select the `.ico` file;
5. Apply and save to adorn your desktop with the Baroque Gold Rose crest.

---

## 📁 Directory Structure

```text
antigravity-pocket-mirror-theme/
├── assets/                       # Core static assets
│   ├── showcase/                 # 🖼️ High-resolution showcase & animated WebP
│   │   ├── hero-pocket-mirror.png
│   │   ├── theatre-dialogue.png
│   │   ├── victorian-room-panorama.png
│   │   ├── conversation-slots.png
│   │   ├── desktop-app-icon.png
│   │   ├── desktop-app-icon.ico
│   │   ├── social-preview.png
│   │   ├── anim-welcome-hero.gif
│   │   ├── anim-theatre-curtains.gif
│   │   ├── anim-working-rose.gif
│   │   ├── anim-conversation-slots.gif
│   │   ├── anim-jrpg-settings.gif
│   │   └── anim-winter-snow.gif
│   ├── sidebar_room_panorama.webp # Full parlour seamless panorama
│   ├── SL_Box_Mirrored.webp      # Gilded slot card frame
│   ├── GEN_RoseCursor.png        # Active rose focus cursor
│   ├── WorkingRose.webp          # Active state revolving rose
│   └── ...
├── core/                         # Daemon kernel & CDP injection pipeline (read-only)
│   ├── daemon.mjs                # Background self-healing daemon
│   ├── injector.mjs              # Render-process probe & DOM mounter
│   └── ...
├── user/                         # User customization layer (2.5s instant hot reload)
│   ├── custom.css                # Gothic Victorian stylesheet bundle
│   ├── custom.js                 # JRPG state machine controller & key bindings
│   └── i18n.override.json        # Translation dictionary overrides
├── install.mjs                   # Cross-platform lifecycle CLI
├── SKILL.md                      # AI Agent deployment contract
├── README.md                     # English documentation (Default)
├── README.zh-CN.md               # Simplified Chinese documentation
└── LICENSE                       # MIT Open Source License
```

---

## 🌹 Inspirations & Acknowledgments

- **《Pocket Mirror: GoldenerTraum》**: Immense gratitude to **Astral Shift**. This masterwork of gothic horror and fairytale storytelling provided endless inspiration for this project;
- **Chuanban Patch (@Anarcadia)**: Heartfelt thanks to the upstream base project [chuanban-antigravity-theme-patch](https://github.com/Anarcadia/chuanban-antigravity-theme-patch) for its CDP injection architecture, font weight bridges, and comprehensive dictionary;
- **Open Source Explorers**: Thank you to all community developers contributing to the Google Antigravity ecosystem.

---

## ⚖️ Disclaimer

- **Non-Invasive Runtime Injection**: This project is an independent community visual customization suite and is neither affiliated with nor endorsed by Google. It operates strictly within local runtime rendering layers via standard CSS/JS injection and does not alter client binaries, package signatures, or authentication tokens.
- **JRPG Settings & Instant Recovery**: The rebuilt `v2.2` JRPG settings controller preserves native React controls, popovers, and feedback forms, and can be toggled off at any time via `Alt+Shift+M` (floating dock), `"jrpgSettings": false` in `user/config.json`, or completely removed with `node install.mjs uninstall`. Press `Cmd/Ctrl + Shift + R` or restart the client if you ever want to refresh local UI state.

---

<details>
<summary><b>🇨🇳 点击展开查看简体中文版概要 (Click to expand Chinese Quick View)</b></summary>

> 📖 **完整中文说明请访问独立文档**：👉 **[README.zh-CN.md](README.zh-CN.md)**

### 核心亮点速览：
1. **大剧院主舞台与帷幕对话**：红丝绒垂幔、心形菱格暗纹壁布、巴洛克金雕对话框与旋转玫瑰指示器。
2. **维多利亚客室全景一体联动**：独创 CSS 视口锚定联动，侧边栏自由伸缩背景浑然一体。
3. **双层 JRPG 状态机系统面板**：键盘全键位控制器驱动，包含主角立绘、Regalia 金币点数系统与勋章轮盘。
4. **记忆画廊古典相框卡槽**：垂直居中对称相框、微光选中态与灵动法器光标。
5. **极简部署**：一键安装、零侵入 CDP 热重载、双层隔离升级不丢失个性化设置。

详细内容与中文教程请点击顶部链接或直接查看 [README.zh-CN.md](README.zh-CN.md)。

</details>

---

<div align="center">
  <sub>Crafted with exquisite gothic passion by <b>Illya Ornstein</b> & the Antigravity Community.</sub>
</div>
