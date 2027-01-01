# Tactile (妙触) 🪄

<p align="center">
  <img src="images/AppIcon.png" alt="Tactile Icon" width="128" height="128">
</p>

<p align="center">
  <strong>Mac 触控板与妙控鼠标手势增强神器 · 120Hz ProMotion 极轻量手势工具</strong><br>
  <em>BetterTouchTool (BTT) 与 Jitouch 极速轻量现代替代品 · 字符手势绘制 · 单指驻留 · 妙控鼠标中键 · 内存常驻 &lt;50MB · 0% 闲置耗电</em>
</p>

<p align="center">
  <a href="https://github.com/jorchford/tactile/releases"><img src="https://img.shields.io/github/v/release/jorchford/tactile?color=blue&label=Release" alt="Release"></a>
  <a href="https://gitee.com/jorchford/tactile"><img src="https://img.shields.io/badge/Gitee-国内镜像-C71D23?logo=gitee&logoColor=white" alt="Gitee"></a>
  <a href="https://developer.apple.com/macos/"><img src="https://img.shields.io/badge/macOS-12.0%2B%20(Monterey%20--%20Sequoia)-success" alt="macOS Version"></a>
  <a href="https://developer.apple.com/swift/"><img src="https://img.shields.io/badge/Swift-6.0-orange" alt="Swift 6"></a>
  <a href="https://github.com/jorchford/tactile/blob/master/LICENSE"><img src="https://img.shields.io/badge/License-Proprietary-lightgrey" alt="License"></a>
  <a href="https://app.needai.top/app/tactile"><img src="https://img.shields.io/badge/Website-Tactile-blueviolet" alt="Website"></a>
</p>

<p align="center">
  <a href="README.md">English</a> |
  <strong>简体中文</strong> |
  <a href="README_zh-Hant.md">繁體中文</a> |
  <a href="README_ja.md">日本語</a> |
  <a href="README_ko.md">한국어</a> |
  <a href="README_de.md">Deutsch</a> |
  <a href="README_fr.md">Français</a> |
  <a href="README_es.md">Español</a>
</p>

> 🪄 **彻底释放 MacBook 触控板 (Trackpad)、Magic Trackpad 与 Magic Mouse 妙控鼠标潜能。**  
> 告别 BetterTouchTool 繁重的资源占用与发热卡顿，Tactile 采用现代纯 Swift 6 与底层驱动级 C 编写，常驻内存仅 **&lt; 60MB**，闲置 CPU **严格 0.0%**。拥有独创的 120Hz ProMotion 零堆分配触控引擎、双指字符轨迹识别（画 C 复制/画 V 粘贴/画 W 关标签页）、Jitouch 经典单指驻留滑动、Magic Mouse 物理中键点击与原生 AppKit 智能窗口吸附。兼容 macOS 14 Sonoma、macOS 15 Sequoia 及更高版本。

---

## 🎬 动态效果演示

<p align="center">
  <img src="images/tactile_demo.gif" alt="Tactile Demo" width="90%">
</p>

> 🎥 视频演示：可直接播放工程内高清演示视频 [`videos/tactile_demo.mp4`](videos/tactile_demo.mp4)。

---

## 📖 目录 (Table of Contents)

1. [🥊 核心对比 (Tactile vs BTT vs Jitouch)](#-核心对比tactile-vs-bettertouchtool-vs-jitouch-vs-swish)
2. [核心亮点与性能特性](#-核心亮点与性能特性)
3. [全部功能矩阵 (Feature Matrix)](#-全部功能矩阵)
4. [触控板手势详解 (Trackpad Gestures)](#-触控板手势详解)
5. [字符与方向笔画绘制 (Character Drawing)](#-字符与方向笔画绘制)
6. [妙控鼠标手势 (Magic Mouse Pro)](#-妙控鼠标手势-magic-mouse-pro)
7. [省电模式与 CPU 极限优化](#-省电模式与-cpu-极限优化)
8. [场景模式 (Scene Mode - Pro 专属)](#-场景模式-scene-mode---pro-专属)
9. [分应用独立配置 (Per-App Profiles - Pro 专属)](#-分应用独立配置-per-app-profiles---pro-专属)
10. [系统权限与运行状态 (Permissions & Health)](#-系统权限与运行状态)
11. [下载与安装指引 (Download & Installation)](#-下载与安装指引-download--installation)
12. [致敬与致谢 (Acknowledgments & Tribute)](#-致敬与致谢-acknowledgments--tribute)
13. [开源与软件授权说明 (License & Notice)](#-开源与软件授权说明-license--notice)
14. [常见问题与支持 (FAQ & Support)](#-常见问题与支持-faq--support)

---

## 🥊 核心对比：Tactile vs. BetterTouchTool vs. Jitouch vs. Swish

| 核心指标 / 功能特性 | Tactile (妙触) 🪄 | BetterTouchTool (BTT) | Jitouch (原版) | Swish |
| :--- | :---: | :---: | :---: | :---: |
| **触控板多指手势** | ✅ 120Hz ProMotion 极速响应 | ✅ 功能庞杂但配置极繁琐 | ⚠️ 在现代 macOS 上已失效 | ⚠️ 仅双指捏合与滑动 |
| **字符轨迹与字母绘制** | ✅ 实时流光识别 ($V, W, C, T$ 等) | ❌ 仅支持极其复杂的脚本映射 | ⚠️ Apple Silicon 上无法运行 | ❌ 不支持 |
| **Jitouch 经典单指驻留** | ✅ 原生 Swift 6 驱动级重构 | ⚠️ 模拟繁琐且时延偏高 | ✅ 早期经典交互 | ❌ 不支持 |
| **妙控鼠标中键轻点** | ✅ 独创双指轻点物理中键 | ⚠️ 后台守护进程常驻沉重 | ❌ 不支持 | ❌ 不支持 |
| **日常内存常驻** | ⚡ **&lt; 60 MB** (零堆分配热路径) | ❌ 150 MB – 450 MB (占用高) | ⚠️ 偏好设置面板架构 (已死) | ⚡ 约 30 MB |
| **闲置后台 CPU** | ⚡ **严格 0.0%** (屏幕休眠即停) | ❌ 1.5% – 5.0% 频繁唤醒发热 | ⚠️ 废弃旧架构 | ⚡ &lt; 0.5% |
| **Apple Silicon 原生** | ✅ 纯原生 Universal 2 (M1-M4) | ✅ 原生支持 | ❌ 仅 Intel 遗留代码 | ✅ 原生支持 |
| **macOS 14+ 现代系统适配** | ✅ Sonoma / Sequoia / Tahoe 深度适配 | ✅ 支持 | ❌ 系统安全机制拦截 | ✅ 支持 |
| **原生窗口智能吸附** | ✅ AppKit 毫秒级原生吸附 HUD | ⚠️ 窗口引擎庞大繁杂 | ❌ 不支持 | ✅ 仅触控滑动吸附 |
| **价格与授权模式** | 🎁 **核心手势永久免费 / 买断制 Pro** | ❌ 较贵 / 周期订阅续费制 | ⚠️ 已停止维护 | ❌ 约 16 欧元单功能买断 |

---

## 🌟 核心亮点与性能特性

- **⚡️ 零堆分配触控热路径 (Zero-Alloc Hot Path)**：栈上内存分配触控帧缓冲，在 120Hz ProMotion 触控硬件回调中实现真正的**零堆内存分配**，内存占用常驻 < 20MB。
- **⏱ 微秒级极速响应 (Microsecond Latency)**：直通 macOS 驱动层 `kCGHIDEventTap` 注入按键与鼠标事件，杜绝传统自动化工具的几十毫秒粘滞感。
- **🎯 彻底消除跳页与连击 (Debounced Dispatcher)**：统一 HID 事件分发管道，彻底解决双管道并发导致的“下一标签页跳过变成第三个”的历史顽疾，内置 100ms 快速连击防抖。
- **✍️ 字符绘制与直线度防误判 (Character Drawing)**：在触控板或使用鼠标划出字母（`T` 新建标签、`W` 关闭、`B` 浏览器、`F` 访达、`Q` 退出等）或方向箭头秒级触发对应操作。HUD 实时呈现 Top 1 匹配动作与整数置信度，直线度拦截机制（`straightness >= 0.82`）彻底根除斜划误识别。
- **🔋 极速省电模式与屏幕休眠自动挂起**：监听系统屏幕休眠事件智能挂起硬件触控监听，亮屏即刻自动唤醒恢复，闲置 0.0% CPU 占用。
- **💨 设置窗口 0% CPU 消耗优化**：采用事件按需监听，Metal GPU 硬件加速渲染，设置窗口关闭时主动置空并销毁所有视图与计时器。
- **👁 状态栏图标完全隐藏**：支持从菜单栏完全隐藏应用图标进入静默后台常驻，随时从访达或启动台再次点击图标唤出设置中心。
- **🖱 妙控鼠标 Pro 全表面手势**：专为 Magic Mouse 打造的独立多点触控增强（标签切换、滑动关闭、三指调度、中键模拟），与触控板手势独立开关。
- **🎛 场景模式 (Scene Mode)**：一键保存、备份与恢复整套手势绑定配置，内置日常、办公、开发、影音 4 大常用预设，菜单栏 1 秒即开即用。
- **🌐 完整 8 国语言本地化支持**：原生界面、菜单栏、HUD 浮窗提示与系统权限文案全面支持 **简体中文、繁體中文、English、日本語、한국어、Deutsch、Français、Español**，按需加载极低内存开销。
- **🪟 原生窗口快速平铺 (Window Tiling)**：直接利用系统 Accessibility API 实现最大化、左半屏、右半屏、居中还原，不依赖任何第三方窗口管理插件。

---

## 📊 全部功能矩阵

| 功能模块 | 功能特性 | 免费版 (Free) | Pro 专业版 (Pro) |
| :--- | :--- | :---: | :---: |
| **触控板基础手势** | 单指定位 + 另指左右轻点 (上一/下一标签页) | ✅ 永久免费 | ✅ 完全支持 |
| | 单指定位 + 另指上下滑动 (刷新 / 关闭标签页) | ✅ 永久免费 | ✅ 完全支持 |
| | 单指按压 + 双指滑动 (关闭窗口/最小化) | ✅ 永久免费 | ✅ 完全支持 |
| | 双指固定 + 另指双击/轻点 (中键点击/新建标签) | ✅ 永久免费 | ✅ 完全支持 |
| | 三指轻点 (系统避让 / 自定义动作) | ✅ 永久免费 | ✅ 完全支持 |
| | 四指轻点 (锁屏 / 调度 / 自定义动作) | ✅ 永久免费 | ✅ 完全支持 |
| | 三指 / 四指向左 / 向右轻扫 (平滑切应用 / 切换空间) | ✅ 永久免费 | ✅ 完全支持 |
| | 无名指到食指波浪轻点 (最大化窗口) | ✅ 永久免费 | ✅ 完全支持 |
| | 食指到无名指波浪轻点 (最小化窗口) | ✅ 永久免费 | ✅ 完全支持 |
| | 两指固定 + 一指滑动 (分屏贴靠 / 桌面调度) | ✅ 永久免费 | ✅ 完全支持 |
| | 触控板轻点速度与灵敏度 Slider 自定义 | ✅ 永久免费 | ✅ 完全支持 |
| **字符绘制** | 触控板单指/双指绘字与鼠标右键画手势 | ✅ 永久免费 | ✅ 完全支持 |
| | 12 个常用字母手势 (`B, F, T, W, Q, O, S, C, V, Z, L, N`) | ✅ 永久免费 | ✅ 完全支持 |
| | 8 个方向笔画 (`↑, ↓, ←, →, ↗, ↙, ↖, ↘`) | ✅ 永久免费 | ✅ 完全支持 |
| | 实时候选 HUD：匹配度整数百分比 + 最优动作实时呈现 | ✅ 永久免费 | ✅ 完全支持 |
| | 直线度防误触过滤 (解决斜下划线被 W/V 误拦截) | ✅ 永久免费 | ✅ 完全支持 |
| | 全屏流光笔迹跟随光标与虚线触控板辅助框 | ✅ 永久免费 | ✅ 完全支持 |
| **妙控鼠标手势 (Pro 专属)** | 独立妙控鼠标总开关控制与 Pro 门禁保护 | 🔒 Pro 专属 | ✅ 完全支持 |
| | 中指固定 + 食指轻点 (近点/远点切换标签页) | 🔒 Pro 专属 | ✅ 完全支持 |
| | 中指固定 + 食指滑动 (内滑/外滑关闭与刷新) | 🔒 Pro 专属 | ✅ 完全支持 |
| | 表面三指上下轻扫 (调度中心 / 显示桌面) | 🔒 Pro 专属 | ✅ 完全支持 |
| | 鼠标表面点按模拟原生鼠标中键点击 | 🔒 Pro 专属 | ✅ 完全支持 |
| **场景模式 (Scene Mode)** | 4 套预设场景 (日常通用、高效办公、开发编程、影音视听) | 🔒 查看展示 | ✅ 一键无缝激活 |
| | 保存当前配置为新场景快照 (自定义图标、名称与描述) | 🔒 Pro 专属 | ✅ 无限保存与切换 |
| | 菜单栏下拉快捷切换场景 | 🔒 Pro 专属 | ✅ 一键秒级生效 |
| | 恢复场景初始默认配置 | 🔒 Pro 专属 | ✅ 完全支持 |
| **分应用独立配置** | 为特定 App (Safari, Chrome, Xcode, VS Code 等) 绑定独立手势 | 🔒 Pro 专属 | ✅ 无限应用支持 |
| | 从磁盘选取任意第三方 App 或自定义 Shell 脚本 | 🔒 Pro 专属 | ✅ 完全支持 |
| | 前台应用切换时自动秒级热重载手势映射 | 🔒 Pro 专属 | ✅ 完全支持 |
| **视觉与动作提示** | 触控板普通操作提示与字符绘制提示独立开关 | ✅ 永久免费 | ✅ 完全支持 |
| | 动态光晕反馈 (Halo Effect) | ✅ 永久免费 | ✅ 完全支持 |
| | HUD 浮动提示位置调节 (4 种方位) | ✅ 永久免费 | ✅ 完全支持 |
| **省电与系统常驻** | 屏幕休眠自动挂起硬件监听 (Low Power Mode) | ✅ 永久免费 | ✅ 完全支持 |
| | 启动后自动退出设置进入静默省电模式 | ✅ 永久免费 | ✅ 完全支持 |
| | 不在状态栏显示图标 (完全隐藏后台常驻) | ✅ 永久免费 | ✅ 完全支持 |

---

## 🖐 触控板手势详解

<p align="center">
  <img src="images/01_preferences_overview.png" alt="Preferences Overview" width="90%">
</p>

### 1. 单指定位 + 另指轻点 (One-Fix Tap)
- **左侧轻点 (One Fix Left Tap)**：食指静止搭在触控板上，中指在左侧轻点一下，默认触发 **上一个标签页 (`Cmd+Shift+[` )**。
- **右侧轻点 (One Fix Right Tap)**：食指静止搭在触控板上，中指在右侧轻点一下，默认触发 **下一个标签页 (`Cmd+Shift+]` )**。

### 2. 单指定位 + 另指滑动 (One-Fix Slide)
- **向上滑动 (One Fix Two Slide Up)**：一指搭放，另一指向上轻划，默认触发 **刷新当前网页 (`Cmd+R` )**。
- **向下滑动 (One Fix Two Slide Down)**：一指搭放，另一指向下轻划，默认触发 **关闭当前标签页 (`Cmd+W` )**。
- **向左/向右滑动**：默认映射历史记录后退 / 前进。

### 3. 多指轻点与左右轻扫 (Multi-Finger Swipes & Taps)
- **三指轻点 (Three Finger Tap)**：默认设为无，避免与 macOS 原生查找词典手势冲突；可自由绑定至关闭标签页、中键点击等动作。
- **四指轻点 (Four Finger Tap)**：四指同时轻落触控板，支持绑定快速锁屏或一键最小化。
- **三指/四指左扫与右扫**：轻快向左或向右掠过触控板，支持平滑切屏或翻页。

---

## ✍️ 字符与方向笔画绘制

<p align="center">
  <img src="images/02_character-2.png" alt="字符与方向笔画绘制" width="90%">
</p>

### 1. 触发方式与按键自定义
- **触控板双指绘字**：食指与无名指分开轻放在触控板上划出轨迹。
- **触控板单指绘字**：单指直接在触控板划字。
- **鼠标右键手势**：可自由设置**按住键盘修饰键（如 Option, Command, Shift）或不按任何键**，按住鼠标键划动后松开即时触发。

### 2. 内置字母手势清单
| 手势代码 | 对应字母 | 默认绑定功能 | 常见替代功能 |
| :---: | :---: | :--- | :--- |
| `char_b` | **B** | 打开系统默认浏览器 (Launch Browser) | 书签栏切换 (Bookmarks) |
| `char_f` | **F** | 打开访达 (Launch Finder) | 页面内查找 (`Cmd+F`) |
| `char_t` | **T** | 新建标签页 (`Cmd+T`) | 终端打开 (`Terminal`) |
| `char_w` | **W** | 关闭当前标签页 (`Cmd+W`) | 关闭整个窗口 (`Cmd+Shift+W`) |
| `char_q` | **Q** | 退出当前应用程序 (`Cmd+Q`) | 快速锁定屏幕 |
| `char_o` | **O** | 打开文件 (`Cmd+O`) | 聚焦搜索栏 |
| `char_s` | **S** | 保存当前文件 (`Cmd+S`) | 另存为 (`Cmd+Shift+S`) |
| `char_c` | **C** | 复制到剪贴板 (`Cmd+C`) | 清屏 (`Clear`) |
| `char_v` | **V** | 从剪贴板粘贴 (`Cmd+V`) | 粘贴并匹配格式 |
| `char_z` | **Z** | 撤销上一步操作 (`Cmd+Z`) | 重做 (`Cmd+Shift+Z`) |
| `char_l` | **L** | 锁屏 / 选中地址栏 (`Cmd+L`) | 整理代码 |
| `char_n` | **N** | 新建窗口 (`Cmd+N`) | 新建备忘录 |

---

## 🖱 妙控鼠标手势 (Magic Mouse Pro)

<p align="center">
  <img src="images/02Mouse.png" alt="妙控鼠标手势增强" width="90%">
</p>

- **中指固定 + 食指轻点 (Near/Far Tap)**：近点切换上一标签，远点切换下一标签。
- **中指固定 + 食指滑动 (Slide In/Out)**：向外滑刷新，向内滑关闭当前标签。
- **三指轻扫**：向上调度中心，向下显示桌面。
- **表面中键模拟**：单触或双指轻击鼠标背部中央，触发原生鼠标中键。

---

## 🔋 省电模式与 CPU 极限优化

<p align="center">
  <img src="images/06-extends.png" alt="系统扩展工具箱与极速优化" width="90%">
</p>

- **屏幕休眠深度感知**：系统屏幕熄灭时即刻挂起触控监听线程，亮屏毫秒级恢复，闲置 0.0% CPU 占用。
- **事件按需驱动**：彻底移除轮询计时器，改用原生事件监听，设置界面闲置 0.0% CPU 消耗。
- **Metal GPU 硬件加速**：手势预览动效采用 Metal 硬件光栅化，保持满帧 120 FPS 流畅度。
- **完全隐藏状态栏图标**：勾选后进入静默后台常驻，随时从访达或启动台点击应用唤出控制中心。

---

## 🔬 触控板实时调试与校准 (Live Diagnostics & Calibration)

<p align="center">
  <img src="images/07-live-test.png" alt="120Hz 实时交互调试与校准" width="90%">
</p>

- **120Hz 硬件物理触摸捕捉**：全景仿真视窗实时可视化手指物理接触点、滑动流动轨迹与毫秒级时序。
- **专属指法档案与灵敏度调校**：针对个人操作习惯微调滑动距离阈值、轻点判定时间与字符识别直线度。
- **系统动作安全拦截保护**：调试窗口激活期间自动拦截真实系统操作（如关闭窗口、切换桌面等），调校过程安全无忧。

---

## 🎛 场景模式 (Scene Mode - Pro 专属)

1. **日常通用 (Daily General)**：针对 Safari、网页查阅、标签切换与日常桌面交互深度优化。
2. **高效办公 (Office Productivity)**：针对 Word、Pages、Excel、Numbers 与邮件通讯优化。
3. **开发编程 (Software Development)**：针对 Xcode、VS Code、终端（Terminal）深度定制。
4. **影音视听 (Media & Entertainment)**：针对视频剪辑与流媒体播放优化。

---

## 🛡 系统权限与运行状态

1. **辅助功能权限 (Accessibility)**：**必需权限**。用于合成键盘快捷键与窗口平铺。
2. **输入监控权限 (Input Monitoring)**：**推荐权限**。用于拦截底层滚动，防止手势操作与网页滚动产生冲突。

---

## 📦 下载与安装指引 (Download & Installation)

### 🍺 方式一：Homebrew 一键安装 (推荐)

终端执行以下单条命令即可完成全自动安装：

```bash
brew install --cask jorchford/tactile/tactile
```

或者先添加 Tap 再安装：

```bash
brew tap jorchford/tactile
brew install --cask tactile
```

> **更新与卸载**：
> - 更新：`brew upgrade --cask tactile`
> - 卸载：`brew uninstall --cask tactile`

---

### 📥 方式二：极速下载通道 (手动安装)

Tactile 提供国内高速镜像与全球多渠道下载，推荐前往 **[Gitee 发行版 (国内高速推荐)](https://gitee.com/jorchford/tactile/releases)**、**[GitHub Releases](https://github.com/jorchford/tactile/releases)** 或 **[官网下载](https://app.needai.top/app/tactile)** 获取预编译发行包：

| 架构 / 文件名 | 说明 | 适用机型 | Gitee 高速直链 | GitHub / 官网直链 |
| :--- | :--- | :--- | :--- | :--- |
| **Tactile-Universal.zip** | 最新稳定通用二进制 (推荐) | M1/M2/M3/M4 及 Intel Mac 全系列 | [⚡ Gitee 高速下载](https://gitee.com/jorchford/tactile/raw/master/downloads/Tactile-Universal.zip) | [直链下载](downloads/Tactile-Universal.zip) |
| **Tactile-AppleSilicon.zip** | 最新 Apple Silicon 原生优化包 | MacBook Air/Pro, Mac mini, Mac Studio (M系列) | [⚡ Gitee 高速下载](https://gitee.com/jorchford/tactile/raw/master/downloads/Tactile-AppleSilicon.zip) | [直链下载](downloads/Tactile-AppleSilicon.zip) |
| **Tactile-Intel.zip** | 最新 Intel x86_64 原生优化包 | 2015-2020 款 Intel 架构 Mac | [⚡ Gitee 高速下载](https://gitee.com/jorchford/tactile/raw/master/downloads/Tactile-Intel.zip) | [直链下载](downloads/Tactile-Intel.zip) |

> 💡 **国内用户推荐**：国内网络环境下推荐使用 **[Gitee 下载目录](https://gitee.com/jorchford/tactile/tree/master/downloads)** 或直接点击上方 Gitee 高速直链下载，无需代理，极速完成。

### 安装步骤
1. 下载适合您 Mac 架构的压缩包并解压。
2. 将 `Tactile.app` 拖入 `/Applications`（应用程序）文件夹。
3. 首次启动时，根据系统提示授予 **辅助功能 (Accessibility)** 权限，即可即刻畅享 120Hz 极速多点触控体验！

---

## 📋 更新日志 (Release Notes)

<!-- RELEASE_NOTES_START -->
### v1.1.0 (Build 26 · 2027-01-01)

- 全能截图、标注与录屏工作室升级：冻结帧精准捕获 + 窗口悬停吸附 + 放大镜取色 + 8 手柄选区调整；新增焦点窗口、当前显示器、先框选后倒计时延时截图与滚动长截图自动拼接
- 10 种专业标注工具与图片编辑器：支持矩形、椭圆、直线、箭头、画笔、荧光高亮、步骤序号 ①②③、像素马赛克、真高斯模糊、文字及撤销/重做，并可直接打开本地/剪贴板/贴图图片二次标注
- 贴图增强、离线 Vision OCR/扫码与图像工作台：支持剪贴板图片/文字贴图、⌥+滚轮不透明度调节与最近贴图恢复；原生离线 OCR（0.4s 极速识别，含 Markdown 表格与 QR 扫码）及可选在线翻译/AI；新增多图拼接、宫格切图与全屏讲解画板
- 原生屏幕录制与动图导出：支持选区录制 H.264 MP4（可选系统音频与麦克风）及低内存 GIF / APNG 动图，配套悬浮计时胶囊与虚线红框
- 手掌防误触与触控板仿真升级：新增左右侧边、上边缘、下边缘及左下角/右下角 5 维独立毫米滑块，按真实触控板比例实时彩色标注排除区并支持多设备切换；彻底修复「调试保护 · 拦截真实系统动作」开关实时生效
- 应用组与场景增强：新增「应用组」（如浏览器组/开发工具组，一键探测 Chrome/Safari/ego lite/Donut）与修改内置场景自动分叉保存；新增左右边缘上下滑动独立动作与连续音量调节
- 架构、内存与交互全面加固：独立插件进程 --plugin-host 切换纯 AppKit 极简启动（物理内存骤降至 ~15 MB，零常驻增长），修复菜单栏折叠开关、隐藏菜单栏图标后点击 Dock 唤起、Dock 右键完全退出、单实例互斥锁与顶部菜单栏版本号显示，侧边栏新增「进入后台」按钮

### v1.0.3 (Build 25 · 2027-01-01)

- 新增快捷动作「最大化 / 还原窗口（自动切换）」（免费可用）：普通窗口自动记录位置尺寸并最大化，已最大化或全屏窗口自动还原为原窗口大小，同步接入动作选择器与浮动菜单槽位
- 字符绘制与自定义符号列表的手势动画提示改为「仅点击显示」，鼠标悬停仅高亮行项，不再自动弹窗遮挡下方配置

### v1.0.2 (Build 24 · 2026-12-30)

- 环形极速菜单全面重塑（参考 Kando 径向设计）：独立悬浮多彩卫星节点、全扇区极坐标指向与单击触发、中心旋转指针与发光连线、Dock 波浪放大及零阴影裁切画布
- 5 项系统扩展插件全部脱离主程序运行至内置独立子进程（--plugin-host），实现内存与崩溃隔离、按需启停与零重复权限弹窗；彻底修复菜单栏图标折叠偶发失效问题
- 剪贴板历史窗口升级为 Liquid Glass Spotlight 视觉（全宽搜索筛选顶栏、分类彩色徽标、行内图片缩略图与键帽指引）；顶部菜单栏图标改为「单击弹菜单 · 双击开设置」

### v1.0.1 (Build 23 · 2026-12-27)

- 设置窗口标题栏与菜单栏下拉菜单新增 60fps 平滑滚动消息通知条，支持悬停暂停、点击查看详情与后台静默拉取
- 左侧「更多应用」页顶部新增完整消息通知列表与未读徽章，支持手动刷新、单条或一键恢复「不再提醒」消息
- 左下角退出按钮文案统一精简为「完全退出」（全 8 种语言同步更新）

### v1.0 (Build 22 · 2026-12-27)

- 5 项系统扩展插件全面升级：支持非 Pro 触发预览、使用内部功能需 Pro；新增卡片直连手势配置与推荐手势预设（基础分屏与多窗口穿梭永久免费）
- 插件深度打磨：剪贴板支持方向键/回车快捷粘贴、置顶收藏与字数/尺寸展示；截图支持 ⌘Z 标注撤销；修复浮动菜单截屏槽位与屏幕边缘划词误吸附
- 新增设置页应用内信息通知横幅（支持查看详情与「不再提醒」）；视觉设置新增声音提示开关；中文界面默认推荐爱发电支付（¥35）

### v0.99.1 (Build 21 · 2026-12-24)

- 同步更新应用内 Creem 美元定价显示为 $29.99（原价 $59.99，限时 5 折），与官方收银台实际价格保持一致
- 保留爱发电国内渠道价格 ¥35（原价 ¥68），同步更新全 8 语种支付弹窗与侧边栏标价
### v0.99 (Build 20 · 2026-12-23)

- 新增 Creem 全球安全收银台作为默认购买渠道（$4.99 一次性买断，支持银行卡、Apple Pay 与支付宝），同时保留爱发电（¥35）切换
- 支付时自动绑定本机机器码与商户订单号，付款完成后客户端后台自动轮询检测到账并免人工验证码激活 Pro
- 优化桌面端激活请求，统一上报应用标识与端类型，提升在线验证稳定性

### v0.98 (Build 19 · 2026-12-19)

- 修复「固定指 + 双指下滑」关闭标签页时鼠标指针被甩到屏幕底部的问题
- 关闭设置窗口后彻底释放界面内存(0 泄漏),并可静默轻量重启,常驻内存约 21 MB(通用设置可关闭)
- 修复后台启动时误弹出设置窗口的问题

### v0.97 (Build 18 · 2026-12-17)

- 固定单指单击 & 固定双指中指双击灵敏度大幅提升：放宽自然拱指轻点指腹滚动容差至 7.8 mm，消除斜向手姿下双指缩放误锁与 1.48 mm 滑动阈值静默吞击问题，新增锚点连线向量投影与 3->2 首击回溯补偿，斜放 35°~45° 手型及移光标即停连击均灵敏触发
- 参数口径全面统一为直观毫秒 (ms) 与物理毫米 (mm)：打通「触控板」「字符绘制」「调试与校准」三处滑块双向实时同步并修复启动时默认档案覆盖问题；移除冗余无效滑块，新增「< 38 mm 滚动 | 38~66 mm 绘字 | > 66 mm 防误触」三段直观视觉提示
- 双指滚动防劫持与稳定性加固：强化双指平行滚动余弦隔离、触控板与系统休眠唤醒自愈以及 120Hz 热路径零主线程阻塞保障
- 全 8 语种参数文案对齐与验证：123 项 120Hz 物理手势仿真与全量 Xcode 单元测试全部通过；Universal 2、Apple Silicon 与 Intel 独立包均通过 Developer ID 签名与 Apple 云端公证

### v0.96 (Build 17 · 2026-12-16)

- 全新 6 步互动新手引导：首屏新增「系统权限配置」实时检测向导，依次完成 1.权限设置 → 2.设备选择 → 3.触控板手势动画教程 → 4.触控板/鼠标字符绘字 → 5.五指手型校准 → 6.预设场景选择；默认启用极简 6 核心手势预设，开箱零误触
- 独立「视觉设置」与顶部即时效果预览：支持深/浅桌面壁纸切换即时预览；HUD 动作提示默认采用纯净全透明风格，新增 HUD/识别候选/动作预览/快捷键键帽字体大小独立缩放、三类边框开关，并将触控板画布与 HUD 背景色值及透明度彻底解耦
- 设置中心与交互全面打磨：字符手势支持整行悬停高亮与加大动画演示浮窗；硬件 4 项遥测卡片上移至触控板硬件监听引擎下方；顶部权限横幅仅在未授权时显示；妙控鼠标补全底层 120Hz 与全入口 Pro 权限校验；诊断日志与鼠标增强默认关闭且重启持久生效；侧边栏更名为「鼠标增强」「调试与校准」「NeedAI Apps」
- 全 8 语种对齐与权威公证：8 国语言全量同步更新，120 项 Xcode 单元测试与 109 项 120Hz 物理手势仿真用例全部通过；Universal 2、Apple Silicon 与 Intel 独立包均通过 Developer ID 签名与 Apple 云端公证

### v0.95 (Build 16 · 2026-12-15)

- 场景模式全面升级：新增全部/内置/自定义分类筛选与实时搜索、统计徽标、副本复制、自定义重命名/图标编辑与当前配置覆盖快照；完善「极简配置」全 8 语种本地化，全面区分内置日常/办公（Finder 专属）/开发（Xcode 专属）/影音场景预设
- 快捷键录制与冲突检测重构：升级为独立键帽徽标可视化渲染、新增 5 类常用与系统级快捷键一键预设菜单、扩展支持 F13–F20 与前向删除键；新增交互式冲突详情浮窗并支持检出应用内各手势之间的自定义快捷键冲突
- 互动新手操作引导动画：重构 Animatable 逐帧手势演示舞台，推出双阶段新手向导（6 组核心手势动画分步教程 + 120Hz 实时触控试滑 + 5 指自然手型校准与掌心隔离引导），通用设置内提供直达入口卡片
- 全 8 语种一致性与权威验证：补齐 8 语种新增界面与冲突文案并通过全量对齐测试，119 项 Xcode 单元测试与 109 项 120Hz 物理仿真用例零警告全部通过；Universal 2、Apple Silicon 与 Intel 独立包均通过 Developer ID 签名与 Apple 公证

### v0.94 (Build 15 · 2026-12-13)

- 新增「快捷拖拽图标覆盖授权」：在通用权限中心可直接按住 Tactile 图标拖入系统设置（辅助功能 / 输入监控 / 屏幕录制）列表覆盖当前版本签名，配套「在访达中定位」与「重启刷新权限」按钮
- 新增「三指拖移标题栏」开关与防冲突隔离：默认联动 macOS「辅助功能 → 指针控制 → 三指拖移」，开启后自动让位三指轻触、三指点击与三指轻扫，彻底消除三指拖移与三指点击冲突
- 新增「更多应用」独立侧边栏菜单与 13 款生态应用全量 8 语言收录：新增 NovaCast、云翼飞行 AeroLog、聚光谱台 StageScore、SkyFrame 与星韵 Nova 音乐，全 8 语种语言包全量键对齐
- 全量验证与权威签名：116 项 Xcode 单元测试（含全 8 语种与三指拖移防冲突仿真）零警告全部通过，Apple Silicon、Intel 与 Universal 2 安装包均通过 Developer ID 签名与 Apple 公证
### v0.93 (Build 14 · 2026-12-12)

- 新增八国语言完整本地化体验：在简体中文与英文基础上，全面新增日本語（日语）、한국어（韩语）、繁體中文（macOS 原生术语适配）、Deutsch（德语）、Français（法语）与 Español（西班牙语），全应用 1,265 项设置界面、手势提示与菜单文本完整覆盖
- 按需单表轻量加载架构：非当前使用语种词库以独立 JSON 资源打包并仅在切换时按需读取，后台闲置时自动释放词表内存，在扩展至 8 种语言的同时维持超低常驻内存占用
- 补全系统级权限与全链路多语言一致：为全系新增语种补充 macOS 输入监控与屏幕录制权限说明（InfoPlist.strings），并全面改造菜单栏快捷子菜单、HUD 实时浮窗提示、字符候选词与内建场景预设的多语言动态适配
- 智能系统语言匹配与 Developer ID 官方公证：优化 Follow System 首选语言序列识别，精准自动匹配日/韩/繁中/德/法/西系统界面；全系 Apple Silicon、Intel 与 Universal 2 安装包均已通过 Apple 云端公证钉合

### v0.92 (Build 13 · 2026-12-12)

- 新增一键「重置授权」权限自愈能力：针对版本升级或开发版/正式版切换引发的 macOS TCC 旧签名缓存冲突（系统设置已勾选仍提示未授权），在辅助功能、输入监控与屏幕录制卡片提供一键清理重置与重新授权引导，完成后设置窗口自动丝滑归位
- 无感 HID 外设热插拔与外置鼠标定向隔离：重构 IOHIDManager 枚举与插拔监听机制，无需全局打开内置键盘/触控板 HID 端点即可完成设备识别，彻底消除未开启输入监控时的 TCC deny 日志报错；混合鼠标归因仅定向打开外置标准鼠标
- 完美协同系统设置「退出并重新打开」与系统关机重启：精准识别 AppleEvent 外部系统授权重开、自动更新器与系统注销/重启指令并平滑退出，同时完整保留应用内 ⌘Q 与程序坞退出的后台常驻守护
- 权限引导侧边停靠零焦点抢占与 Developer ID 官方公证：将权限停靠/恢复动画移入下一主线程 RunLoop 周期，消除嵌套 CA 事务告警且绝不遮挡系统 Touch ID 鉴权弹窗；全系 Apple Silicon、Intel 与 Universal 2 安装包均采用 Developer ID 权威签名并通过 Apple 云端公证钉合

### v0.91 (Build 12 · 2026-12-10)

- 新增「打开指定应用」动作：支持为任意触控板、字符或鼠标手势绑定指定 macOS 应用，提供已安装应用即时搜索选择与访达浏览，按路径与 Bundle ID 双重解析并自动唤起前置窗口
- 全新双栏分类与即时搜索动作选择器：弹出面板支持常用推荐、8 大动作分类侧边栏、中英文与快捷键组合（如 cmd+t / ⌘T）模糊搜索及回车直选，大幅提升手势配置效率
- 分应用手势配置横幅增强：触控板、字符与鼠标设置页统一展示当前目标应用横幅、应用专属覆盖标记与一键恢复全局继承按钮
- macOS 14–27 弹窗渲染与系统图标全面净化：以无 CGS 缠结的锚点悬浮面板替代系统动画 Popover，彻底消除 macOS 26/27 CA commit 事务告警；修复全工程缺失及高版本独占 SF Symbol，112 项 Xcode 单元测试零警告全部通过
### v0.90 (Build 11 · 2026-12-09)

- 新增内置字符 X 与 P：内置免费字符手势扩展支持一笔连划字母 X（多笔法自交拓扑防冲突，默认剪切 ⌘X）与字母 P（默认播放/暂停），并配备动态流光笔迹引导
- 自定义手绘符号识别 (Pro 专属)：支持在设置画布自由录入 1～3 组一笔连划专属符号（如 ★ 五角星、△ 三角形、⚡ 闪电、♡ 爱心），实时试画验证并在触控板与鼠标手势中自动匹配触发
- 自定义组合键联动系统「快捷指令」(Pro 专属)：自定义组合键现可直接自动读取并选择 macOS 系统「快捷指令」，无需在系统内绑定任何键盘快捷键即可一键调用或与多步按键混排执行
- 全量测试与签名：109 项 120Hz 物理手势仿真测试与 109 项 Xcode 单元测试在 Swift 6 严格并发下零警告全部通过

### v0.80 (Build 10 · 2026-12-06)

- 触控板物理尺寸自适应：通过 MultitouchSupport / IOKit 动态读取每块触控板的真实传感器宽高（毫米），所有手势几何（轻扫、捏合、双指绘字、边缘防误触、手型校准）按实际物理尺寸换算，完美兼容 MacBook 各尺寸、Magic Trackpad 1/2/3 及多触控板并发
- 调试界面物理毫米同步：实时调试画布顶部展示当前触控板类型与物理尺寸（如 内置 157.8 × 97.8 mm），多指间距与滑动灵敏度均按真实物理毫米展示
- 全量测试验证：101 项 120Hz 物理仿真测试与 100 项 Xcode 单元测试在 Swift 6 严格并发下全部通过
- 权威签名分发：包含 Apple Silicon (arm64)、Intel (x86_64) 原生独立版及 Universal 2 通用二进制，均通过 Developer ID 签名
### v0.60 (Build 7 · 2026-11-26)

- **核心引擎并发与稳定性深度加固**：全面迁移至 macOS 14+ `OSAllocatedUnfairLock`，修复多点触控停启死锁、休眠唤醒时间戳回退、多触控板掌压串扰及跨线程数据竞争等 13 项核心缺陷。
- **菜单栏增强与剪贴板历史子菜单**：新增菜单栏快捷功能开关、最近 12 条剪贴板历史（含图片缩略图与一键直接粘贴）以及同步快捷键的悬浮菜单 / 截屏入口。
- **字符绘制与单指驻留轻点人体工学调优**：防止双指捏合误判与微漂移中断字符笔触，大幅提升弯指与触控板下沿拇指轻点的识别率。
<!-- RELEASE_NOTES_END -->

---

## 🙏 致敬与特别感谢 Jitouch 应用

> 💖 **特别感谢经典应用 [Jitouch](https://www.jitouch.com/)！**  
> Tactile (妙触) 的诞生、设计理念与交互灵感，源自并深受 macOS 平台上开拓性的传奇多点触控应用 **Jitouch** 的启发与滋养。正是 Jitouch 为无数 Mac 效率用户启蒙了极具直觉与优雅美感的触控板交互方式。

在此谨向 **Jitouch 应用** 及其原作者致以最诚挚的感谢与崇高敬意，感谢其开创了单指驻留轻点（One-Fix Tap）、单指驻留滑动（One-Fix Slide）及字符轨迹手势等经典交互体验：
- 🌐 **官方网站**：[https://www.jitouch.com/](https://www.jitouch.com/)

如果 Jitouch 也曾是你早年 Intel Mac 上不可或缺的装机必备工具，Tactile 怀着敬意与感谢，愿将这份经典的触控体验在 Apple Silicon 与现代 macOS 上延续下去。

### 现代化重构与技术声明
伴随 macOS 系统架构从 Intel 到 Apple Silicon (M系列芯片) 的跃升，以及苹果在系统底层权限与安全架构方面的重大升级，经典 Jitouch 的系统偏好设置面板架构已无法直接在现代 macOS 上运行。为了让这套被全球 Mac 用户珍视的高效手势体系在现代硬件上重获新生：

- **100% Swift 纯原生重写**：Tactile 采用现代 **Swift 6.0** 与原生 AppKit / SwiftUI 架构，**从零完全重写了全部功能与手势检测算法**，彻底移除了对过时 System Preferences 面板及老旧 Objective-C 代码的依赖。
- **驱动级现代事件流水线**：直通现代驱动层 `kCGHIDEventTap` 实现微秒级响应与 120Hz ProMotion 触控硬件零堆分配处理，杜绝传统手势插件的粘滞与跳页。
- **全面原生适配**：原生支持 Apple Silicon (M1/M2/M3/M4) 与 Intel 双架构，全面兼容 macOS Monterey (12.0) 至 macOS Sequoia (15.0+)，并新增了智能直线度过滤、字符流光笔触 HUD 与场景化预设等现代创新特性。

---

## ⚖️ 开源与软件授权说明 (License & Notice)

- **免费使用 (Free Edition)**：
  - Tactile 的所有基础手势体验（包括触控板单指驻留轻点、双指滑动、全部 12 种字符轨迹绘制、方向笔画手势、HUD 实时候选动作预测等）**永久免费提供给所有 Mac 用户直接使用**。
- **多平台官方仓库与分发中心 (Distribution Hub)**：
  - 本项目同时在 Gitee（[`jorchford/tactile`](https://gitee.com/jorchford/tactile)）与 GitHub（[`jorchford/tactile`](https://github.com/jorchford/tactile)）双平台同步维护，作为官方公开版本发布、更新下载（Gitee / GitHub Releases）、多语言使用文档、问题排查与用户交流中心。
- **专有独立产权 (Proprietary Engine)**：
  - Tactile 核心 120Hz ProMotion 零分配驱动级触控引擎、直线度防误判算法及 Pro 专业版高级特性为独立研发的专有产权商业软件（遵循 Clean-Room 洁净室工程标准，不包含任何 GPL 开源传染代码）。
  - 为保护核心算法与商业知识产权，底层 Swift/C 源码不对外公开，本公开仓库专注于提供官方安装包下载与用户支持。
- **安全验证与签名**：
  - 发布的全部通用二进制安装包均已集成 Apple Developer ID 官方签名，确保可在 macOS 12 Monterey 至 macOS 15 Sequoia 上安全稳定运行。

---

## 💡 常见问题与支持 (FAQ & Support)

- **Q: 相比 BetterTouchTool (BTT)，Tactile 有何核心优势？**  
  A: BetterTouchTool 功能繁重但常驻内存高达 200MB~500MB，容易导致发热与电量消耗。Tactile 专为触控板与妙控鼠标手势打造，内存常驻严格 **&lt; 50MB**，闲置 CPU **0.0%**，并提供独创的 120Hz ProMotion 零延迟算法、字符笔画识别与原生 AppKit 窗口吸附，是现代 Mac 上最轻快的 BTT 替代品。
- **Q: 支持哪些 Mac 触控板 (Trackpad) 与鼠标？**  
  A: 原生支持全系 **MacBook Air / MacBook Pro 内置触控板**、**Apple Magic Trackpad 2 & 3 (妙控板)**、**Magic Mouse 1 & 2 (妙控鼠标)** 全表面手势，以及传统电竞/办公鼠标。
- **Q: Magic Mouse 妙控鼠标如何触发中键点击 (Middle Click)？**  
  A: 妙控鼠标轻巧优雅但原生缺乏中键滚轮。Tactile 独创双指轻点（Two-Finger Tap）模拟标准中键，在浏览器后台打开链接或在 3D/CAD 软件中平移画布极度顺手。
- **Q: 为什么状态栏没有看到图标？**  
  A: 如果在设置中开启了「不在状态栏显示图标」，应用会以静默模式在后台常驻。随时在「启动台」或「应用程序」中再次双击打开 Tactile，即可呼出设置窗口。
- **Q: 是否需要联网激活？**  
  A: 基础手势永久免费。Pro 专业版采用离线 HMAC-SHA256 机器识别码激活，纯本地离线验证，不上传任何个人隐私。

---

<p align="center">
  Crafted with ❤️ for Mac Power Users. Elevate your gestures with Tactile.
</p>
