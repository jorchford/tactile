# Tactile (妙觸) 🪄

<p align="center">
  <img src="images/AppIcon.png" alt="Tactile Icon" width="128" height="128">
</p>

<p align="center">
  <strong>專為 Mac 觸控板與巧控滑鼠打造的 120Hz 極輕量手勢增強神器</strong><br>
  <em>BetterTouchTool (BTT) 與 Jitouch 的現代極速輕量替代方案 · 字元手勢繪製 · 單指駐留 · 巧控滑鼠中鍵 · 常駐記憶體 &lt;50MB · 0% 閒置耗電</em>
</p>

<p align="center">
  <a href="https://github.com/jorchford/tactile/releases"><img src="https://img.shields.io/github/v/release/jorchford/tactile?color=blue&label=Release" alt="Release"></a>
  <a href="https://gitee.com/jorchford/tactile"><img src="https://img.shields.io/badge/Gitee-鏡像-C71D23?logo=gitee&logoColor=white" alt="Gitee"></a>
  <a href="https://developer.apple.com/macos/"><img src="https://img.shields.io/badge/macOS-14.0%2B%20(Sonoma%20--%20Tahoe)-success" alt="macOS Version"></a>
  <a href="https://developer.apple.com/swift/"><img src="https://img.shields.io/badge/Swift-6.0-orange" alt="Swift 6"></a>
  <a href="https://github.com/jorchford/tactile/blob/master/LICENSE"><img src="https://img.shields.io/badge/License-Proprietary-lightgrey" alt="License"></a>
  <a href="https://app.needai.top/app/tactile"><img src="https://img.shields.io/badge/Website-Tactile-blueviolet" alt="Website"></a>
</p>

<p align="center">
  <a href="README.md">English</a> |
  <a href="README_zh.md">简体中文</a> |
  <strong>繁體中文</strong> |
  <a href="README_ja.md">日本語</a> |
  <a href="README_ko.md">한국어</a> |
  <a href="README_de.md">Deutsch</a> |
  <a href="README_fr.md">Français</a> |
  <a href="README_es.md">Español</a>
</p>

> 🪄 **徹底釋放 MacBook 觸控板 (Trackpad)、Magic Trackpad 與 Magic Mouse 巧控滑鼠的生產力潛能。**  
> 告別 BetterTouchTool 龐雜臃腫的資源佔用與發熱卡頓，Tactile 採用純 Swift 6 與驅動級 C 打造，輕巧省電、閒置 CPU **嚴格 0.0%**。搭載 120Hz ProMotion 零堆積配置觸控引擎、字元軌跡辨識（畫 C 複製 / 畫 V 貼上 / 畫 W 關閉分頁）、致敬 Jitouch 的經典單指駐留滑動、Magic Mouse 雙指輕點模擬物理中鍵與原生 AppKit 智慧視窗貼齊。原生支援 macOS 14 Sonoma、macOS 15 Sequoia、macOS 26 Tahoe 及更新版本。

---

## 🎬 動態效果展示

<p align="center">
  <img src="images/tactile_demo.gif" alt="Tactile Demo" width="90%">
</p>

> 🎥 影片展示：可直接播放倉庫內高畫質展示影片 [`videos/tactile_demo.mp4`](videos/tactile_demo.mp4)。

---

## 📊 核心對比：Tactile vs. BetterTouchTool vs. Jitouch vs. Swish

| 核心指標 / 功能特性 | Tactile (妙觸) 🪄 | BetterTouchTool (BTT) | Jitouch (原版) | Swish |
| :--- | :---: | :---: | :---: | :---: |
| **觸控板多指手勢** | ✅ 120Hz ProMotion 極速響應 | ✅ 功能繁多但設定繁瑣 | ⚠️ 現代 macOS 已失效 | ⚠️ 僅支援雙指捏合與滑動 |
| **字元軌跡與字母繪製** | ✅ 即時流光辨識 ($V, W, C, T$ 等) | ❌ 僅支援複雜腳本映射 | ⚠️ 無法於 Apple Silicon 執行 | ❌ 不支援 |
| **Jitouch 經典單指駐留** | ✅ 原生 Swift 6 驅動級重構 | ⚠️ 模擬繁複且延遲偏高 | ✅ 經典原創互動 | ❌ 不支援 |
| **巧控滑鼠物理中鍵** | ✅ 雙指輕點立即模擬中鍵 | ⚠️ 背景常駐進程較重 | ❌ 不支援 | ❌ 不支援 |
| **記憶體佔用** | ⚡ **極低 (&lt; 50 MB)** | ❌ 150 MB – 450 MB | ⚠️ 系統偏好設定面板 (已失效) | ⚡ 約 30 MB |
| **閒置背景 CPU** | ⚡ **嚴格 0.0%** (螢幕休眠即停) | ❌ 1.5% – 5.0% 頻繁喚醒 | ⚠️ 已淘汰架構 | ⚡ &lt; 0.5% |
| **Apple Silicon 原生** | ✅ Universal 2 原生雙架構 | ✅ 支援 | ❌ 僅舊版 Intel 架構 | ✅ 支援 |
| **現代 macOS 支援** | ✅ macOS 14.0+ 現代 API | ✅ 支援 | ❌ 受系統安全機制阻擋 | ✅ 支援 |
| **原生視窗智慧貼齊** | ✅ AppKit 毫秒級原生 HUD | ⚠️ 視窗引擎龐大 | ❌ 不支援 | ✅ 僅觸控滑動貼齊 |

---

## 🌟 核心亮點與技術特性

- **⚡️ 零堆積配置觸控熱路徑**：在 120Hz ProMotion 觸控回呼中採用堆疊緩衝與純標量時間計算，常駐記憶體極低。
- **⏱ 微秒級極速響應**：直通 macOS 驅動層 `kCGHIDEventTap` 派發快捷鍵與滑鼠事件，消除數十毫秒延遲感。
- **✍️ 字元繪製與直線度防誤觸**：在觸控板或右鍵拖曳繪製字母（`T`、`W`、`B`、`F`、`Q`、`O`、`S`、`C`、`V`、`Z`、`L`、`N`、`X`、`P` 與自訂符號）或方向筆畫，並透過直線度過濾徹底防止斜線誤判。
- **🔋 智慧低功耗省電模式**：監聽螢幕休眠自動掛起硬體輪詢，喚醒毫秒級恢復，閒置 CPU 消耗 0.0%。
- **🖱 巧控滑鼠 Pro 手勢套件**：支援中指固定 + 食指近/遠點切換分頁、滑動關閉/重新整理、三指調度中心及雙指輕點中鍵。
- **🎛 場景模式與分應用獨立設定 (Pro)**：內建日常、辦公、開發、影音四大場景預設，並支援依前景應用自動切換獨立手勢。
- **🌐 完整 8 國語言在地化支援**：原生支援 **English、简体中文、繁體中文、日本語、한국어、Deutsch、Français、Español**，語系資源按需載入、不佔多餘記憶體。
- **🪟 原生視窗快速平鋪**：透過 macOS 輔助使用 API 實現最大化、半螢幕貼齊與置中還原。

---

## 📦 下載與安裝指引

### 🍺 方式一：Homebrew 一鍵安裝 (推薦)

```bash
brew install --cask jorchford/tactile/tactile
```

或先加入 Tap 再安裝：

```bash
brew tap jorchford/tactile
brew install --cask tactile
```

### 📥 方式二：預編譯簽名安裝包 (手動下載)

前往 **[GitHub Releases](https://github.com/jorchford/tactile/releases)**、**[Gitee 鏡像發行版](https://gitee.com/jorchford/tactile/releases)** 或 **[NeedAI 官網](https://app.needai.top/app/tactile)** 下載已簽名並通過 Apple 公證的最新版通用壓縮檔：

- **Universal 2 通用版 (推薦，適用 Apple Silicon M 系列與 Intel)**：[downloads/Tactile-Universal.zip](downloads/Tactile-Universal.zip)
- **Apple Silicon 原生版 (arm64)**：[downloads/Tactile-AppleSilicon.zip](downloads/Tactile-AppleSilicon.zip)
- **Intel 原生版 (x86_64)**：[downloads/Tactile-Intel.zip](downloads/Tactile-Intel.zip)

### 安裝步驟
1. 下載並解壓縮適合您 Mac 的 `.zip` 檔案。
2. 將 `Tactile.app` 拖入 `/Applications`（應用程式）資料夾。
3. 啟動 Tactile 後依系統提示授予 **輔助使用 (Accessibility)** 權限，即可暢享 120Hz 多點觸控手勢。

---

## 🙏 致敬與特別感謝 Jitouch 應用

> 💖 **特別感謝經典應用 [Jitouch](https://www.jitouch.com/)！**  
> Tactile (妙觸) 的誕生、設計理念與交互靈感，深受 macOS 平台上極具開創性的傳奇多點觸控應用 **Jitouch** 的啟發與滋養。正是 Jitouch 為全球無數 Mac 進階用戶定義了直覺、流暢且充滿巧思的觸控板交互體驗。

在此謹向 **Jitouch 應用** 及其原作者致上最誠摯的感謝與最高敬意，感謝其開創了單指駐留輕點（One-Fix Tap）、單指駐留滑動（One-Fix Slide）與字元筆畫手勢等經典設計：
- 🌐 **官方網站**：[https://www.jitouch.com/](https://www.jitouch.com/)

### 現代化重構聲明
隨著 Mac 從 Intel 遷移至 Apple Silicon（M 系列晶片）以及現代 macOS 在系統安全與隱私權限架構上的重大變革，早期 Jitouch 依賴的系統偏好設定面板已無法在現代系統上運作。為讓這套經典互動理念得以延續：
- **100% Swift 6 從零重寫**：以現代 **Swift 6.0** 與原生 SwiftUI / AppKit 全面重寫所有手勢偵測演算法，完全擺脫過時的系統偏好設定面板與舊式 Objective-C 相依性。
- **現代驅動級效能**：直連 `kCGHIDEventTap` 實現微秒級派發與 120Hz ProMotion 零堆積配置處理。
- **Apple Silicon 原生與全語系支援**：支援 macOS 14 Sonoma、macOS 15 Sequoia、macOS 26 Tahoe 與完整 8 國語言界面。

---

## ⚖️ 授權與發佈說明

- **核心免費**：核心觸控板手勢、字元繪製、方向筆畫與即時 HUD 候選預測永久免費使用。
- **專有核心**：底層 120Hz 觸控引擎與商業授權功能採用淨室工程標準獨立開發，本公開倉庫僅用於發佈官方簽名二進位套件與多語言說明文件，不公開 Swift/C 原始碼。

<p align="center">
  Crafted with ❤️ for Mac Power Users. Elevate your gestures with Tactile.
</p>
