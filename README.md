# Tactile (妙触) 🪄

<p align="center">
  <img src="images/AppIcon.png" alt="Tactile Icon" width="128" height="128">
</p>

<p align="center">
  <strong>The Ultimate Mac Trackpad & Magic Mouse Gesture Powerhouse for macOS</strong><br>
  <strong>专为 Mac 触控板与妙控鼠标打造的 120Hz 极轻量手势增强神器</strong><br>
  <em>120Hz ProMotion Zero-Allocation Engine · Stroke & Character Drawing · Ultra-Low Memory (&lt;50MB) · BetterTouchTool & Jitouch Lightweight Alternative</em><br>
  <em>BetterTouchTool (BTT) 与 Jitouch 极速轻量现代替代品 · 字符手势绘制 · 单指驻留 · 妙控鼠标中键 · 0% 闲置耗电</em>
</p>

<p align="center">
  <a href="https://github.com/jorchford/tactile/releases"><img src="https://img.shields.io/github/v/release/jorchford/tactile?color=blue&label=Release" alt="Release"></a>
  <a href="https://gitee.com/jorchford/tactile"><img src="https://img.shields.io/badge/Gitee-Mirror-C71D23?logo=gitee&logoColor=white" alt="Gitee"></a>
  <a href="https://developer.apple.com/macos/"><img src="https://img.shields.io/badge/macOS-12.0%2B%20(Monterey%20--%20Sequoia)-success" alt="macOS Version"></a>
  <a href="https://developer.apple.com/swift/"><img src="https://img.shields.io/badge/Swift-6.0-orange" alt="Swift 6"></a>
  <a href="https://github.com/jorchford/tactile/blob/master/LICENSE"><img src="https://img.shields.io/badge/License-Proprietary-lightgrey" alt="License"></a>
  <a href="https://app.needai.top/app/tactile"><img src="https://img.shields.io/badge/Website-Tactile-blueviolet" alt="Website"></a>
</p>

<p align="center">
  <strong>English</strong> |
  <a href="README_zh.md">简体中文</a> |
  <a href="README_zh-Hant.md">繁體中文</a> |
  <a href="README_ja.md">日本語</a> |
  <a href="README_ko.md">한국어</a> |
  <a href="README_de.md">Deutsch</a> |
  <a href="README_fr.md">Français</a> |
  <a href="README_es.md">Español</a>
</p>

> ⚡ **Transform your MacBook Trackpad, Magic Trackpad, and Magic Mouse into a productivity powerhouse.**  
> Tactile is an ultra-low-memory (&lt;50MB), zero-idle-CPU multitouch gesture engine for macOS Sonoma, Sequoia, and Tahoe. Built in clean Swift 6 and driver-level C, it is the modern, blazing-fast alternative to **BetterTouchTool (BTT)** and **Jitouch**, featuring 120Hz ProMotion responsiveness, character stroke drawing, Jitouch-style one-fix sliding, Magic Mouse physical middle click, and native window snapping.

---

## 🎬 Live Demo & Experience

<p align="center">
  <img src="images/tactile_demo.gif" alt="Tactile Live Demo" width="90%">
</p>

> 🎥 **HD Video**: A full high-definition demonstration video is included in [`videos/tactile_demo.mp4`](videos/tactile_demo.mp4).

---

## 📖 Table of Contents

1. [🥊 Feature Comparison (Tactile vs BTT vs Jitouch)](#-feature-comparison-tactile-vs-bettertouchtool-vs-jitouch-vs-swish)
2. [Key Highlights & Performance](#-key-highlights--performance)
3. [Complete Feature Matrix](#-complete-feature-matrix)
4. [Trackpad Gestures In-Depth](#-trackpad-gestures-in-depth)
5. [Character & Stroke Drawing](#-character--stroke-drawing)
6. [Magic Mouse Pro Gestures](#-magic-mouse-pro-gestures)
7. [Power Saving & CPU Optimization](#-power-saving--cpu-optimization)
8. [Scene Presets (Pro)](#-scene-presets-pro)
9. [Per-App Profiles (Pro)](#-per-app-profiles-pro)
10. [Permissions & System Setup](#-permissions--system-setup)
11. [Download & Installation](#-download--installation)
12. [Acknowledgments & Tribute](#-acknowledgments--tribute)
13. [License & Distribution Notice](#-license--distribution-notice)
14. [FAQ & Support](#-faq--support)

---

## 🥊 Feature Comparison: Tactile vs. BetterTouchTool vs. Jitouch vs. Swish

| Feature / Metric | Tactile (妙触) 🪄 | BetterTouchTool (BTT) | Jitouch (Legacy) | Swish |
| :--- | :---: | :---: | :---: | :---: |
| **Trackpad Gestures** | ✅ 120Hz ProMotion Multitouch | ✅ Complex Configuration | ⚠️ Broken on modern macOS | ⚠️ Pinch/Swipe only |
| **Character & Letter Drawing** | ✅ Real-time ($V, W, C, T, etc.$) | ❌ Complex / Scripting only | ⚠️ Broken on Apple Silicon | ❌ Not Supported |
| **Jitouch One-Fix Sliding** | ✅ Native Swift 6 + C | ⚠️ Difficult to emulate | ✅ Original pioneer | ❌ Not Supported |
| **Magic Mouse Physical Middle Click** | ✅ Built-in Two-Finger Tap | ⚠️ Clunky / Heavy daemon | ❌ Not Supported | ❌ Not Supported |
| **Active Memory Footprint** | ⚡ **&lt; 60 MB** | ❌ 150 MB – 450 MB | ⚠️ System Pref Pane (Dead) | ⚡ ~30 MB |
| **Idle CPU Utilization** | ⚡ **0.0%** (Hardware debounced) | ❌ 1.5% – 5.0% frequent wakeups | ⚠️ Deprecated daemon | ⚡ &lt; 0.5% |
| **Apple Silicon (M1/M2/M3/M4)** | ✅ 100% Native Universal 2 | ✅ Supported | ❌ Intel 32/64-bit legacy only | ✅ Supported |
| **macOS Sonoma, Sequoia, Tahoe** | ✅ macOS 14.0+ modern API | ✅ Supported | ❌ Incompatible | ✅ Supported |
| **Native Window Snapping** | ✅ Zero-lag AppKit HUD | ⚠️ Heavy window engine | ❌ Not Supported | ✅ Swipe-based |
| **Pricing / License** | 🎁 **Free Core / $9.9 Lifetime Pro** | ❌ Subscription / ~$24+ | ⚠️ Abandoned | ❌ ~$16 Single-feature |

---

## 🌟 Key Highlights & Performance

- **⚡️ Zero-Alloc Touch Path**: Stack-allocated touch frame buffering inside 120Hz ProMotion callbacks guarantees **zero heap allocations**, keeping memory footprint under 20MB.
- **⏱ Microsecond Latency**: Dispatches directly through macOS driver-level `kCGHIDEventTap`, eliminating the 30–50ms lag common in script-based utilities.
- **🎯 Debounced HID Event Dispatcher**: Single-pipeline HID delivery with hardware debounce (100ms) eliminates duplicate keystroke injection and prevents skipping tabs.
- **✍️ Real-Time Character Drawing & Straightness Filter**: Draw letters (`T`, `W`, `B`, `F`, `Q`, `O`, `S`, `C`, `V`, `Z`, etc.) or directional strokes on your trackpad or via mouse right-drag. An intelligent straightness veto (`straightness >= 0.82`) distinguishes linear diagonal swipes from angular letters like `V` and `W`.
- **🔋 Intelligent Low-Power Mode**: Suspends hardware touch polling when the display sleeps (`screensDidSleepNotification`), instantly resuming on display wake with **0.0% idle CPU**.
- **💨 Settings Window CPU Optimization**: Replaced polling timers with event-driven local monitors and Metal GPU `.drawingGroup()` hardware rendering. Purges all views and timers upon window close.
- **👁 Menubar Stealth Mode**: Option to completely hide the status bar icon for an invisible background footprint; simply click the app in Finder or Launchpad to bring up Settings anytime.
- **🖱 Magic Mouse Pro Suite**: Dedicated surface gesture engine for Magic Mouse 1 & 2 (tab switching, slide close, 3-finger Mission Control, middle-click simulation), fully independent from trackpad settings.
- **🌐 Full 8-Language Localization**: Native UI, menu bar, HUD hints, and system permissions across **English**, **简体中文**, **繁體中文**, **日本語**, **한국어**, **Deutsch**, **Français**, and **Español**, loaded on demand with minimal memory overhead.
- **🪟 Native Window Tiling**: Window maximize, restore, half-screen snapping, and centering via macOS Accessibility API without requiring heavy third-party daemons.

---

## 📊 Complete Feature Matrix

| Feature | Description | Free Edition | Pro Edition |
| :--- | :--- | :---: | :---: |
| **Trackpad Core Gestures** | One finger rests while another taps left/right (Prev/Next Tab) | ✅ Lifetime Free | ✅ Full Support |
| | One finger rests while another slides up/down (Refresh/Close Tab) | ✅ Lifetime Free | ✅ Full Support |
| | One finger press + two finger slide down (Close Window) | ✅ Lifetime Free | ✅ Full Support |
| | Two fingers rest + index finger double-tap (Middle Click / New Tab) | ✅ Lifetime Free | ✅ Full Support |
| | Three finger tap (Configurable action or system pass-through) | ✅ Lifetime Free | ✅ Full Support |
| | Four finger tap (Lock screen / minimize / custom action) | ✅ Lifetime Free | ✅ Full Support |
| | 3-finger & 4-finger swipe left/right (Space switching / custom action) | ✅ Lifetime Free | ✅ Full Support |
| | Pinky-to-Index wave tap (Maximize window) | ✅ Lifetime Free | ✅ Full Support |
| | Index-to-Pinky wave tap (Minimize window) | ✅ Lifetime Free | ✅ Full Support |
| | Two fingers fixed + one finger slide (Window snapping & tiling) | ✅ Lifetime Free | ✅ Full Support |
| | Tap speed & displacement sensitivity sliders | ✅ Lifetime Free | ✅ Full Support |
| **Character Drawing** | Trackpad single/two-finger drawing & Mouse right-drag drawing | ✅ Lifetime Free | ✅ Full Support |
| | 12 Alphabet gestures (`B, F, T, W, Q, O, S, C, V, Z, L, N`) | ✅ Lifetime Free | ✅ Full Support |
| | 8 Directional strokes (`↑, ↓, ←, →, ↗, ↙, ↖, ↘`) | ✅ Lifetime Free | ✅ Full Support |
| | Live HUD candidate prediction with integer percentage confidence | ✅ Lifetime Free | ✅ Full Support |
| | Dynamic best matching action display beneath HUD | ✅ Lifetime Free | ✅ Full Support |
| | Straightness veto algorithm against diagonal misrecognition | ✅ Lifetime Free | ✅ Full Support |
| | Fluid stroke canvas following cursor with dashed boundary | ✅ Lifetime Free | ✅ Full Support |
| **Magic Mouse Pro** | Independent Magic Mouse switch & Pro license gating | 🔒 Pro Feature | ✅ Full Support |
| | Middle finger fixed + index finger near/far tap (Tab cycling) | 🔒 Pro Feature | ✅ Full Support |
| | Middle finger fixed + index finger slide in/out (Close/Refresh) | 🔒 Pro Feature | ✅ Full Support |
| | Surface 3-finger swipe up/down (Mission Control / Desktop) | 🔒 Pro Feature | ✅ Full Support |
| | Surface center tap middle click simulation | 🔒 Pro Feature | ✅ Full Support |
| **Scene Presets** | 4 Built-in Scene Presets (Daily, Office, Development, Media) | 🔒 View Only | ✅ 1-Click Activation |
| | Save current configuration as custom scene snapshot | 🔒 Pro Feature | ✅ Unlimited Scenes |
| | Instant scene switching via menu bar | 🔒 Pro Feature | ✅ 1-Click Activation |
| | Factory reset to default scene profiles | 🔒 Pro Feature | ✅ Full Support |
| **Per-App Profiles** | Custom gesture overrides for Safari, Chrome, Xcode, VS Code, etc. | 🔒 Pro Feature | ✅ Unlimited Apps |
| | Pick any application from `/Applications` or custom script | 🔒 Pro Feature | ✅ Full Support |
| | Millisecond frontmost app activation hot-reload | 🔒 Pro Feature | ✅ Full Support |
| **Visual & Action Feedback** | Independent toggles for general trackpad HUD vs. drawing HUD | ✅ Lifetime Free | ✅ Full Support |
| | Fluid gesture halo glow animation | ✅ Lifetime Free | ✅ Full Support |
| | HUD toast position customizer (4 screen anchors) | ✅ Lifetime Free | ✅ Full Support |
| **Power & Resource Saving** | Automatic touch suspension on display sleep (Low-Power Mode) | ✅ Lifetime Free | ✅ Full Support |
| | Auto exit settings to silent background mode on launch | ✅ Lifetime Free | ✅ Full Support |
| | Hide menu bar icon for complete stealth background operation | ✅ Lifetime Free | ✅ Full Support |

---

## 🖐 Trackpad Gestures In-Depth

<p align="center">
  <img src="images/01_preferences_overview.png" alt="Preferences Overview" width="90%">
</p>

### 1. One-Fix Tap
- **One Fix Left Tap**: Place index finger stationary, tap middle finger on the left: **Previous Tab (`Cmd+Shift+[` )**.
- **One Fix Right Tap**: Place index finger stationary, tap middle finger on the right: **Next Tab (`Cmd+Shift+]` )**.

### 2. One-Fix Slide
- **One Fix Two Slide Up**: One finger rests, another slides up: **Refresh Page (`Cmd+R` )**.
- **One Fix Two Slide Down**: One finger rests, another slides down: **Close Tab (`Cmd+W` )**.
- **One Fix Slide Left/Right**: History Back / Forward.

### 3. Multi-Finger Swipes & Taps
- **Three Finger Tap**: Default set to none to preserve macOS dictionary lookup; fully rebindable to Close Tab, Middle Click, or any keystroke.
- **Four Finger Tap**: Simultaneous 4-finger tap for instant Screen Lock or Minimize.
- **Three / Four Finger Swipe Left & Right**: Fluid swipes for application or workspace switching.

---

## ✍️ Character & Stroke Drawing

<p align="center">
  <img src="images/02_character-2.png" alt="Character & Stroke Drawing" width="90%">
</p>

- **Two-Finger / Single-Finger Trackpad Drawing**: Draw letters directly on your trackpad.
- **Mouse Right-Button Gesture**: Option to hold a keyboard modifier (Option, Command, Shift) or **no modifier key at all**. Right-drag and release to trigger.
- **Live Integer HUD**: Displays clean integer percentages (`92%`, `78%`) alongside predicted action titles.
- **Straightness Veto**: Linearity ratio threshold (`straightness >= 0.82`) reliably intercepts angular letter mismatches when performing linear diagonal swipes.

---

## 🖱 Magic Mouse Pro Gestures

<p align="center">
  <img src="images/02Mouse.png" alt="Magic Mouse Pro Gestures" width="90%">
</p>

- **Middle Finger Fixed + Index Tap**: Near tap switches to previous tab; far tap switches to next tab.
- **Middle Finger Fixed + Index Slide**: Slide out refreshes page; slide in closes tab.
- **3-Finger Surface Swipe**: Swipe up for Mission Control; swipe down for Show Desktop.
- **Surface Center Tap**: Simulates native middle-click to open links in background tabs.

---

## 🔋 Power Saving & CPU Optimization

<p align="center">
  <img src="images/06-extends.png" alt="System Extensions & Power Optimization" width="90%">
</p>

- **Screen Sleep Suspension**: Hooks into `NSWorkspace.screensDidSleepNotification` to put driver polling loops to sleep when displays power off, awakening instantaneously upon wake.
- **Zero Idle CPU in Settings**: Replaced 0.15s polling timers with native event monitors (`NSEvent.addLocalMonitorForEvents`).
- **Metal Hardware Acceleration**: Complex gesture demonstrations render via Metal `.drawingGroup()` at 120 FPS without consuming main-thread CPU.
- **Clean Window Destruction**: Closing the settings window completely unloads `NSHostingView` and underlying view models.
- **Menubar Stealth**: Hide status bar icon from macOS menu bar; re-launching from Applications / Launchpad reveals preferences on demand.

---

## 🔬 120Hz Live Touch Diagnostics & Calibration

<p align="center">
  <img src="images/07-live-test.png" alt="Trackpad Live Diagnostics & Calibration" width="90%">
</p>

- **120Hz Hardware Touch Capture**: Panoramic visualizer tracking real-time finger contacts, motion paths, and microsecond latencies.
- **Custom Sensitivity Profiles**: Dial in sliding distance thresholds, tap detection latencies, and straightness tolerances.
- **Action Interception Protection**: Foreground diagnostic mode safely intercepts OS actions (window close, workspace change) so you can calibrate freely.

---

## 🎛 Scene Presets (Pro)

1. **Daily General**: Tailored for Safari, browser navigation, tab cycling, and daily window arrangements.
2. **Office Productivity**: Optimised for Pages, Word, Numbers, and mail workflow with rapid half-screen snapping and text shortcuts.
3. **Software Development**: Deeply tuned for Xcode, VS Code, and Terminal with compile shortcuts, undo/redo, and Mission Control.
4. **Media & Entertainment**: Instant full-screen toggling, volume adjustments, and video playback manipulation.

---

## 📦 Download & Installation

### 🍺 Option 1: Homebrew (Recommended)

Install Tactile seamlessly via Homebrew Cask with a single command:

```bash
brew install --cask jorchford/tactile/tactile
```

Or tap the repository first:

```bash
brew tap jorchford/tactile
brew install --cask tactile
```

> **Update & Uninstall**:
> - Upgrade: `brew upgrade --cask tactile`
> - Uninstall: `brew uninstall --cask tactile`

---

### 📥 Option 2: Precompiled Binaries (Manual)

Precompiled and verified binaries are available across multiple channels including [Gitee Releases (CN High-Speed)](https://gitee.com/jorchford/tactile/releases), [GitHub Releases](https://github.com/jorchford/tactile/releases), and [Tactile Official Site](https://app.needai.top/app/tactile):

| Architecture / File | Format | Compatibility | Gitee Fast Mirror | GitHub / Official Direct |
| :--- | :--- | :--- | :--- | :--- |
| **Tactile-Universal.zip** | Latest Universal 2 Binary | All Apple Silicon (M1-M4) & Intel Macs | [⚡ Gitee Download](https://gitee.com/jorchford/tactile/raw/master/downloads/Tactile-Universal.zip) | [Direct](downloads/Tactile-Universal.zip) |
| **Tactile-AppleSilicon.zip** | Latest Native arm64 Build | MacBook Air/Pro, Mac mini, Mac Studio (M-Series) | [⚡ Gitee Download](https://gitee.com/jorchford/tactile/raw/master/downloads/Tactile-AppleSilicon.zip) | [Direct](downloads/Tactile-AppleSilicon.zip) |
| **Tactile-Intel.zip** | Latest Native x86_64 Build | 2015–2020 Intel-based Macs | [⚡ Gitee Download](https://gitee.com/jorchford/tactile/raw/master/downloads/Tactile-Intel.zip) | [Direct](downloads/Tactile-Intel.zip) |

> 💡 **For users in Mainland China**: We strongly recommend using the **[Gitee Downloads Portal](https://gitee.com/jorchford/tactile/tree/master/downloads)** or direct Gitee download links above for fast downloads without proxy.

### Setup Guide
1. Download the appropriate zip file for your Mac.
2. Unzip and drag `Tactile.app` to your `/Applications` folder.
3. Launch Tactile and grant **Accessibility** permission when prompted.

---

## 📋 Release Notes

<!-- RELEASE_NOTES_START -->
### v1.1.0 (Build 26 · 2027-01-01)

- All-in-One Screenshot, Annotation & Recording Studio: freeze-frame Retina capture with window hover snap, pixel loupe color picker, and 8-handle resizable selection; added Focused Window, Current Display, Select-Then-Countdown Delayed Capture, and Auto-Stitching Scrolling Long Screenshot
- 10 Annotation Tools & Standalone Image Editor: Rectangle, Ellipse, Line, Arrow, Pen, Highlighter, Step Numbers ①②③, Mosaic, true Gaussian Blur, Text, Undo/Redo, plus editing local files, clipboard images, or pinned stickers directly
- Enhanced Pins, Offline Vision OCR/QR & Image Workbench: pin clipboard images or styled text notes, adjust pin opacity (⌥+Scroll), restore recently closed pins; instant offline Apple Vision OCR (0.4s, Markdown tables & QR links) with optional web/AI translation; multi-image Stitcher, Grid Splitter & Fullscreen Screen-Drawing Canvas
- Native Screen Recording & Animated Export: ScreenCaptureKit H.264 MP4 recording with optional System Audio & Microphone, plus low-memory disk-buffered GIF & APNG animation export with floating control pill
- 4-Edge & Independent Corner Palm Rejection + Debug Interception Fix: independent millimeter sliders for Left/Right, Top, Bottom, Bottom-Left & Bottom-Right exclusion zones with true-proportion multi-device live preview; fixed Debug Mode 'Intercept Real System Actions' toggle to apply immediately
- App Groups, Scene Auto-Fork & Directional Edge Volume: bind gestures to custom App Groups (Browsers/Dev/Comm auto-detection), auto-fork built-in scenes on edit, and support split Left/Right Edge Scroll Up/Down with continuous volume control
- Architecture, Memory & Reliability Hardening: pure AppKit --plugin-host cuts idle footprint to ~15 MB, fixed Menu Bar Hider toggle, single-instance flock lock, Dock left-click reopen when menu bar icon is hidden, Dock right-click Quit, sidebar Run in Background button, and version display in the menu bar header

### v1.0.3 (Build 25 · 2027-01-01)

- Added free quick action 'Toggle Maximize / Restore Window': automatically maximizes normal windows while saving their frame, and restores maximized or native full-screen windows back to their original size (available in Action Picker & Floating Menu slots)
- Changed gesture animation preview popovers in Character & Custom Symbol lists to open only on click instead of on hover, keeping hover highlight clean and unobstructed

### v1.0.2 (Build 24 · 2026-12-30)

- Redesigned the Radial Quick Menu inspired by Kando: floating color-coded satellite orbs, polar-angle whole-sector targeting & click execution, rotating hub pointer with glowing beam, angular wave magnification, and zero-clipping shadow canvas
- Isolated all 5 System Extension plugins into a dedicated bundled child process (--plugin-host) for memory/crash isolation, on-demand sleep, and zero duplicate permission prompts; fixed intermittent Menu Bar Hider collapse failures
- Beautified the Clipboard History panel with a Liquid Glass Spotlight layout (full-width search & filter bar, inline image thumbnails, and keycap legend); updated the menu bar icon to single-click for menu and double-click for Settings

### v1.0.1 (Build 23 · 2026-12-27)

- Added smooth 60fps scrolling announcement ticker to both the Settings window titlebar and Menu Bar dropdown, with hover-to-pause, click-for-details, and background sync
- Added a dedicated Messages & Notices list with active badge in the More Apps tab, supporting manual refresh and per-item or bulk restore of muted notices
- Streamlined the sidebar quit label to 'Quit Completely' across all 8 supported languages

### v1.0 (Build 22 · 2026-12-27)

- Major upgrade for all 5 System Extension plugins: trigger/preview freely with Pro gating on inner actions, plus direct in-card gesture pickers and recommended presets (basic tiling & window cycling stay free)
- Plugin polish: Clipboard adds arrow/Enter navigation, pinning, and char/dimension badges; Screenshot adds ⌘Z undo & localized menus; fixed Floating Menu screenshot slot and edge text-selection false snap
- Added in-settings announcement banner (detail modal + permanent 'Don't Remind'), Visual Settings sound prompt toggle, and Afdian (¥35) default recommendation in Chinese UI

### v0.99.1 (Build 21 · 2026-12-24)

- Synced in-app Creem USD pricing display to $29.99 (regular $59.99, 50% off) to match live checkout pricing
- Kept Afdian CN pricing at ¥35 (regular ¥68) and updated pricing labels across all 8 languages and the sidebar
### v0.99 (Build 20 · 2026-12-23)

- Added Creem Global Checkout as the primary purchase option ($4.99 one-time, Card / Apple Pay / Alipay) while keeping Afdian (¥35) available
- Automatically binds your Mac Machine ID and Order ID during checkout, with background payment polling and instant auto-activation
- Improved desktop activation requests with unified app identifier and client metadata

### v0.98 (Build 19 · 2026-12-19)

- Fixed pointer jumping to the screen bottom when closing tabs with anchor finger + two-finger swipe down
- Closing Settings now fully frees UI memory (0 leaks), with optional silent lightweight relaunch (~21 MB resident; toggle in General)
- Fixed Settings window wrongly opening on background launch

### v0.97 (Build 18 · 2026-12-17)

- Major Sensitivity Boost for One-Fix Tap & Two-Fix Middle Double-Tap: widened curved-finger pad-roll tolerance to 7.8 mm, eliminated false pinch-zoom latching and silent 1.48 mm slide-stealing, added chord vector projection & retroactive 3->2 Tap #1 recovery for angled hands and rapid cursor-stop-to-tap sequences
- Unified Plain ms / mm Parameters: synchronized sliders across Trackpad, Character Drawing, and Debug & Calibration tabs, fixed startup profile overwrite bug, removed redundant sliders, and added a clear 3-zone visual guide (< 38 mm Scroll | 38–66 mm Two-Finger Draw | > 66 mm Anti-Mistouch)
- Two-Finger Scroll Isolation & Reliability: strengthened parallel-scroll cosine separation, sleep/wake self-healing, and zero-flood 120Hz hot-path guarantees
- 8-Language Parity & Apple Notarization: updated all 8 language packs; 123 120Hz gesture simulation tests and full Xcode unit tests pass; Universal 2, Apple Silicon, and Intel packages are Developer ID signed, notarized, and stapled

### v0.96 (Build 17 · 2026-12-16)

- New 6-Step Interactive Onboarding Wizard: opens with live System Permissions verification followed by 2. Device Selection → 3. Trackpad Gesture Animations → 4. Trackpad & Mouse Character Drawing → 5. 5-Finger Calibration → 6. Preset Scene Selection, defaulting to the zero-false-trigger 6-gesture Minimalist preset
- Dedicated Visual Settings with Pinned Live Preview: real-time Dark/Light desktop preview; HUD Action Toast defaults to clean fully transparent styling with independent font & keycap sizing, border toggles, and decoupled background modes, custom colors, and opacity sliders for HUD vs Trackpad Canvas & Candidate Bubbles
- Preferences & Pro Gating Polish: full-row hover highlight and enlarged animated popover for Character Gestures; 4 hardware telemetry cards elevated under Multitouch Engine in Debug & Calibration; permission banner shown only when unauthorized; full 120Hz + UI Pro gating for Magic Mouse; default-off diagnostics logging and reliable Mouse Enhancement persistence; refined sidebar naming (Mouse Boost, Debug & Calibration, NeedAI Apps)
- 8-Language Parity & Apple Notarization: all 8 language packs synchronized; 120 Xcode unit tests and 109 120Hz gesture simulation tests pass with zero failures; Universal 2, Apple Silicon, and Intel builds are Developer ID signed, notarized, and stapled

### v0.95 (Build 16 · 2026-12-15)

- Reorganized Scene Modes: added All/Built-in/Custom filters, live search, binding stats chips, scene duplication, custom name/icon editing, and snapshot overwrite; localized the Minimalist preset across all 8 languages and differentiated Daily, Office (Finder), Developer (Xcode), and Media presets
- Shortcut Recorder & Conflict Detection Overhaul: added visual keycap token badges, 1-click quick preset menu (Browser, Window, Editing, System, F1–F12), F13–F20 and Forward Delete support, interactive conflict popover with Clear action, and cross-gesture conflict detection
- Interactive Beginner Onboarding Animations: refactored frame-by-frame Animatable gesture demos and launched a 2-stage onboarding wizard (6 animated core gesture lessons + live 120Hz trackpad feedback + 5-finger calibration with palm isolation guidance), accessible directly from General Settings
- 8-Language Parity & Apple Notarization: 119 Xcode unit tests and 109 physics simulation tests pass with zero warnings; Universal 2, Apple Silicon, and Intel packages are Developer ID signed, Apple-notarized, and stapled

### v0.94 (Build 15 · 2026-12-13)

- Drag App Icon to Overwrite Authorization: drag the Tactile icon directly from the Permission Center into macOS System Settings (Accessibility, Input Monitoring, or Screen Recording) to bind the exact running bundle signature, with one-click Reveal in Finder and Relaunch to Apply
- Three-Finger Title Bar Drag & Anti-Conflict Coordination: new Trackpad toggle synced with macOS Accessibility → Pointer Control → Three-Finger Drag that automatically yields conflicting 3-finger tap, click, and swipe gestures
- Dedicated More Apps Sidebar Tab & 13-App Ecosystem in 8 Languages: added NovaCast, AeroLog, StageScore, SkyFrame, and Nova Music with full 8-language localization parity
- Full Verification & Apple Notarization: all 116 Xcode unit tests pass with zero warnings; Apple Silicon, Intel, and Universal 2 packages are Developer ID signed, Apple-notarized, and stapled
### v0.93 (Build 14 · 2026-12-12)

- Full 8-Language Localization Expansion: added complete native translations for Japanese (日本語), Korean (한국어), Traditional Chinese (繁體中文), German (Deutsch), French (Français), and Spanish (Español) alongside Simplified Chinese and English across all 1,265 UI, gesture, menu bar, and HUD strings
- On-Demand Low-Memory Locale Architecture: packaged additional locales as external JSON resources loaded strictly on demand and evicted during background idle sweeps so memory stays minimal even with 8 supported languages
- System Permission Strings & End-to-End Localization: added localized macOS Input Monitoring and Screen Recording usage descriptions (InfoPlist.strings) for every supported locale and eliminated hardcoded binary language checks across Menu Bar submenus, HUD toasts, character hints, and built-in scene presets
- Smart System Locale Matching & Apple Notarization: improved Follow System resolution across macOS preferred languages; all Apple Silicon, Intel, and Universal 2 builds are Developer ID signed, Apple-notarized, and stapled

### v0.92 (Build 13 · 2026-12-12)

- One-Click Stale TCC Permission Self-Healing: added Reset Auth actions across Accessibility, Input Monitoring, and Screen Recording cards to cleanly purge stale macOS TCC code-signature entries after updates and auto-undock the Settings window once granted
- Zero-Prompt HID Hotplug & External Mouse Isolation: refactored IOHIDManager device enumeration and hotplug monitoring without opening built-in keyboard/trackpad HID streams, eliminating spurious TCC deny logs when Input Monitoring is optional
- Seamless macOS 'Quit & Reopen' & System Shutdown Cooperation: inspects incoming AppleEvent sender PIDs and system shutdown reasons so System Settings relaunches, OS restarts, and updaters terminate cleanly while in-app Cmd+Q and Dock Quit stay resident in background
- Conflict-Free Permission Docking & Official Developer ID Notarization: deferred permission dock/undock animations to the next RunLoop turn to eliminate nested CA commit warnings without stealing focus from Touch ID prompts; all Apple Silicon, Intel, and Universal 2 packages are Developer ID signed, Apple-notarized, and stapled

### v0.91 (Build 12 · 2026-12-10)

- New Open Application Action: bind any trackpad, character, or mouse gesture to launch or bring forward a specific macOS app via an instant-search installed app picker or Finder browse, with dual path & Bundle ID resolution
- Redesigned Two-Pane Categorized & Searchable Action Picker: instant fuzzy search across English/Chinese names and shortcut badges (e.g. cmd+t / ⌘T), Popular quick picks, 8 category tabs, and Enter-to-select
- Enhanced Per-App Profile Banner: unified target app selector banner with explicit per-app override badges and one-click reset-to-global across Trackpad, Character, and Magic Mouse tabs
- macOS 14–27 Popover & SF Symbol Hardening: replaced animated NSPopover presentation with a conflict-free anchored floating NSPanel to eliminate macOS 26/27 CA commit / CGS entanglement warnings, fixed missing and post-macOS-14 SF Symbols, and verified all 112 Xcode unit tests pass with zero warnings
### v0.90 (Build 11 · 2026-12-09)

- New Built-in Characters X & P: expands free built-in character gestures with single-stroke X (multi-style self-intersection topology verification, mapped to Cut ⌘X by default) and P (Play/Pause by default) with live animated stroke guides
- Custom Drawn Symbol Recognition (Pro Exclusive): record 1–3 stroke samples for any custom unistroke symbol (e.g. ★ Star, △ Triangle, ⚡ Lightning, ♡ Heart) with live confidence testing and automatic recognition across trackpads and mouse gestures
- Direct macOS Shortcuts Integration in Custom Sequences (Pro Exclusive): Custom Key Sequences can now discover, select, and trigger macOS Shortcuts directly without binding any keyboard hotkey, standalone or chained with keystrokes
- Full Test Verification: all 109 120Hz physics gesture simulation tests and 109 Xcode unit tests pass with zero warnings under Swift 6 strict concurrency

### v0.80 (Build 10 · 2026-12-06)

- Per-Device Physical Trackpad Size Adaptation: dynamically queries real sensor dimensions (mm) via MultitouchSupport / IOKit so all gesture geometry (swipes, pinch, two-finger character drawing, palm rejection, and hand calibration) adapts seamlessly across every MacBook size, Magic Trackpad 1/2/3, and concurrent multi-trackpad setups
- Millimeter-Accurate Diagnostics UI: live debug canvas displays active trackpad type and physical dimensions (e.g., Built-in 157.8 × 97.8 mm), with finger spacing and slide sensitivity reported in millimeters
- Full Test Coverage: all 101 120Hz physics gesture simulation tests and 100 Xcode unit tests pass with zero warnings under Swift 6 strict concurrency
- Signed Distribution: Universal 2, Apple Silicon (arm64), and Intel (x86_64) standalone packages signed with Developer ID
### v0.60 (Build 7 · 2026-11-26)

- **Core Engine Concurrency & Stability Hardening**: Migrated locks to `OSAllocatedUnfairLock` for Swift 6 strict safety, fixing 13 core issues including stop deadlock, sleep/wake timestamp rollback, multi-trackpad palm isolation, and cross-thread data races.
- **Menu Bar & Clipboard History Submenu**: Added quick enhancement toggles, 12-item Clipboard History with thumbnail previews and direct paste, plus shortcut-synced Floating Menu and Screenshot launchers.
- **Character Drawing & One-Fix Tap Ergonomics**: Prevented premature stroke cancellation from pinch-zoom false positives and improved curved-finger & bottom-edge thumb tap sensitivity.
<!-- RELEASE_NOTES_END -->

---

## 🙏 Acknowledgments & Special Thanks to Jitouch

> 💖 **Special Thanks to [Jitouch](https://www.jitouch.com/)!**  
> Tactile exists today thanks to the inspiration and pioneering design of **Jitouch**, the legendary macOS multitouch utility that taught generations of Mac power users how effortless and natural trackpad gestures can feel.

We would like to express our deepest gratitude and tribute to the Jitouch app and its original creators for pioneering iconic interactions such as **One-Fix Tap**, **One-Fix Slide**, and intuitive **Character Stroke Drawing**:
- 🌐 **Official Website**: [https://www.jitouch.com/](https://www.jitouch.com/)

If you loved Jitouch on earlier Intel Macs, Tactile is built with gratitude to carry that spirit forward onto Apple Silicon and modern macOS.

### Modern Rewrite & Technical Statement
As macOS transitioned from Intel to Apple Silicon (M-series chips) and modernized its system security and permission architectures, the original Jitouch preference pane became deprecated and incompatible with modern macOS releases. To preserve and elevate these beloved interaction concepts for modern Mac hardware:

- **100% Written from Scratch in Swift**: Tactile completely **rewrote all features and gesture recognition algorithms from the ground up in modern Swift 6.0**, eliminating legacy Objective-C code and outdated System Preference pane dependencies.
- **Next-Gen Driver-Level Performance**: Directly interfaces with macOS driver-level `kCGHIDEventTap` for microsecond dispatch latency and zero-heap-allocation touch processing on 120Hz ProMotion displays.
- **Apple Silicon Native & Modern macOS Support**: Fully built for Apple Silicon (M1/M2/M3/M4) and Intel architectures as a Universal 2 application, supporting macOS 12 Monterey through macOS 15 Sequoia with fluid HUD feedback, character drawing, and scene-based customization.

---

## ⚖️ License & Distribution Notice

- **Free to Use**: Core trackpad gestures, character stroke recognition, directional strokes, and live HUD predictions are permanently free for all Mac users.
- **Repository Role & Mirrors**: This repository is dual-hosted on GitHub ([`jorchford/tactile`](https://github.com/jorchford/tactile)) and Gitee ([`jorchford/tactile`](https://gitee.com/jorchford/tactile)) as the official public release hub, documentation center, and issue tracker for Tactile.
- **Proprietary Engine**: Tactile is proprietary software. The underlying 120Hz ProMotion touch engine and algorithms are developed under clean-room engineering standards. To protect commercial intellectual property, the Swift source code is not publicly hosted in this repository.
- **Official Releases**: Pre-compiled and signed binaries are hosted via [Gitee Releases](https://gitee.com/jorchford/tactile/releases), [GitHub Releases](https://github.com/jorchford/tactile/releases), and [Tactile Official Site](https://app.needai.top/app/tactile).

---

## 💡 FAQ & Support

- **Q: Why choose Tactile over BetterTouchTool (BTT)?**  
  A: While BetterTouchTool is feature-rich, it consumes **150MB–450MB RAM** and often causes background battery drain and heat on laptops. Tactile is engineered specifically for multitouch gestures in modern Swift 6 + driver-level C. It runs with **< 50MB RAM**, **0.0% idle CPU**, and delivers instant 120Hz ProMotion responsiveness with zero heap allocations in the touch path.

- **Q: Which Mac Trackpads and Mice are supported?**  
  A: Tactile natively supports all **MacBook Pro / MacBook Air built-in Force Touch Trackpads**, **Apple Magic Trackpad 2 & 3**, **Apple Magic Mouse 1 & 2**, and standard USB/Bluetooth optical and gaming mice.

- **Q: How does Magic Mouse physical middle-click work?**  
  A: Magic Mouse lacks a physical middle button or scroll wheel click. Tactile introduces an intelligent **Two-Finger Tap** on the mouse surface that emulates standard middle-click—allowing you to open links in background browser tabs or pan canvas in Figma, Blender, and CAD software with ease.

- **Q: Where is the menubar icon if I hid it?**  
  A: If "Hide Menu Bar Icon" is enabled, Tactile runs in stealth mode. Double-click the Tactile app icon in Finder or Launchpad to bring up Settings anytime.

- **Q: Is offline activation supported?**  
  A: Yes! All core gestures are permanently free. Pro licenses use HMAC-SHA256 offline machine UUID validation—no internet connection is ever required to validate or use your license.

---

<p align="center">
  Crafted with ❤️ for Mac Power Users. Elevate your gestures with Tactile.
</p>
