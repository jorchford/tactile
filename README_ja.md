# Tactile (妙触) 🪄

<p align="center">
  <img src="images/AppIcon.png" alt="Tactile Icon" width="128" height="128">
</p>

<p align="center">
  <strong>Mac トラックパッド＆Magic Mouse のための 120Hz 超軽量ジェスチャーエンジン</strong><br>
  <em>BetterTouchTool (BTT) / Jitouch のモダンな超軽量代替アプリ · 文字ジェスチャー · ワンフィックス操作 · Magic Mouse 中クリック · アイドル時 CPU 0%</em>
</p>

<p align="center">
  <a href="https://github.com/jorchford/tactile/releases"><img src="https://img.shields.io/github/v/release/jorchford/tactile?color=blue&label=Release" alt="Release"></a>
  <a href="https://gitee.com/jorchford/tactile"><img src="https://img.shields.io/badge/Gitee-Mirror-C71D23?logo=gitee&logoColor=white" alt="Gitee"></a>
  <a href="https://developer.apple.com/macos/"><img src="https://img.shields.io/badge/macOS-14.0%2B%20(Sonoma%20--%20Tahoe)-success" alt="macOS Version"></a>
  <a href="https://developer.apple.com/swift/"><img src="https://img.shields.io/badge/Swift-6.0-orange" alt="Swift 6"></a>
  <a href="https://github.com/jorchford/tactile/blob/master/LICENSE"><img src="https://img.shields.io/badge/License-Proprietary-lightgrey" alt="License"></a>
  <a href="https://app.needai.top/app/tactile"><img src="https://img.shields.io/badge/Website-Tactile-blueviolet" alt="Website"></a>
</p>

<p align="center">
  <a href="README.md">English</a> |
  <a href="README_zh.md">简体中文</a> |
  <a href="README_zh-Hant.md">繁體中文</a> |
  <strong>日本語</strong> |
  <a href="README_ko.md">한국어</a> |
  <a href="README_de.md">Deutsch</a> |
  <a href="README_fr.md">Français</a> |
  <a href="README_es.md">Español</a>
</p>

> ⚡ **MacBook トラックパッド、Magic Trackpad、Magic Mouse の操作性を限界まで引き出します。**  
> Tactile は純粋な Swift 6 とドライバーレベルの C で構築された超省メモリ・アイドル時 CPU **0.0%** のマルチタッチジェスチャーエンジンです。120Hz ProMotion 対応のゼロアロケーション処理、文字・ストローク描画（`C` でコピー、`V` でペースト、`W` でタブを閉じる等）、Jitouch 由来のワンフィックススライド、Magic Mouse の2本指中クリック、ネイティブウィンドウタイリングを備え、macOS 14 Sonoma、macOS 15 Sequoia、macOS 26 Tahoe 以降に完全対応しています。

---

## 🎬 デモ＆操作イメージ

<p align="center">
  <img src="images/tactile_demo.gif" alt="Tactile Live Demo" width="90%">
</p>

> 🎥 **HD動画**：リポジトリ内の高画質デモ動画 [`videos/tactile_demo.mp4`](videos/tactile_demo.mp4) もご覧いただけます。

---

## 📊 機能比較：Tactile vs. BetterTouchTool vs. Jitouch vs. Swish

| 機能・指標 | Tactile (妙触) 🪄 | BetterTouchTool (BTT) | Jitouch (旧版) | Swish |
| :--- | :---: | :---: | :---: | :---: |
| **トラックパッドジェスチャー** | ✅ 120Hz ProMotion マルチタッチ | ✅ 高機能だが設定が複雑 | ⚠️ 現代の macOS では動作不可 | ⚠️ ピンチ／スワイプのみ |
| **文字・ストローク描画** | ✅ リアルタイム認識 ($V, W, C, T$ 等) | ❌ スクリプト設定が複雑 | ⚠️ Apple Silicon 非対応 | ❌ 非対応 |
| **Jitouch ワンフィックス操作** | ✅ ネイティブ Swift 6 + C 再実装 | ⚠️ 再現が困難 | ✅ 元祖パイオニア | ❌ 非対応 |
| **Magic Mouse 物理中クリック** | ✅ 2本指タップを標準搭載 | ⚠️ 重い常駐デーモンが必要 | ❌ 非対応 | ❌ 非対応 |
| **常駐メモリ消費量** | ⚡ **超軽量 (&lt; 50 MB)** | ❌ 150 MB – 450 MB | ⚠️ システム環境設定パネル (廃止) | ⚡ 約 30 MB |
| **アイドル時 CPU 使用率** | ⚡ **0.0%** (画面スリープ時停止) | ❌ 1.5% – 5.0% | ⚠️ 非推奨デーモン | ⚡ &lt; 0.5% |
| **Apple Silicon (M1–M4)** | ✅ 100% ネイティブ Universal 2 | ✅ 対応 | ❌ Intel 旧バイナリのみ | ✅ 対応 |
| **現代の macOS 対応** | ✅ macOS 14.0+ モダン API | ✅ 対応 | ❌ 非互換 | ✅ 対応 |
| **ネイティブウィンドウ整列** | ✅ ゼロ遅延 AppKit HUD | ⚠️ 重量級エンジン | ❌ 非対応 | ✅ スワイプ整列のみ |

---

## 🌟 主な特長とパフォーマンス

- **⚡️ ゼロアロケーションタッチパス**：120Hz ProMotion コールバック内でヒープ確保を行わないスタックバッファ処理により、低メモリ・低消費電力を実現。
- **⏱ マイクロ秒レベルの低遅延**：macOS ドライバー層の `kCGHIDEventTap` を通じて直接イベントを送出し、スクリプトツール特有の遅延を解消。
- **✍️ リアルタイム文字描画＆直線誤判定ガード**：トラックパッドやマウス右ドラッグで文字（`T`, `W`, `B`, `F`, `Q`, `O`, `S`, `C`, `V`, `Z`, `L`, `N`, `X`, `P` やカスタム記号）や方向ストロークを描画してアクションを実行。
- **🔋 インテリジェント省電力モード**：ディスプレイのスリープを検知してタッチポーリングを自動停止し、復帰と同時に即座に再開。
- **🖱 Magic Mouse Pro スイート**：Magic Mouse 1 & 2 専用の表面ジェスチャーエンジン（タブ切り替え、スライド閉じる／更新、3本指ミッションコントロール、2本指タップ中クリック）。
- **🎛 シーンプリセット＆アプリ別プロファイル (Pro)**：日常・オフィス・開発・メディアの 4 シーンに加え、最前面のアプリごとにジェスチャーを自動切り替え。
- **🌐 8 言語フルローカライズ対応**：**日本語、English、简体中文、繁體中文、한국어、Deutsch、Français、Español** にネイティブ対応し、必要時のみオンデマンドで読み込みます。

---

## 📦 ダウンロードとインストール

### 🍺 方法 1：Homebrew（推奨）

```bash
brew install --cask jorchford/tactile/tactile
```

または Tap を追加してインストール：

```bash
brew tap jorchford/tactile
brew install --cask tactile
```

### 📥 方法 2：署名済みビルドの手動ダウンロード

**[GitHub Releases](https://github.com/jorchford/tactile/releases)**、**[Gitee ミラー](https://gitee.com/jorchford/tactile/releases)**、または **[公式サイト (NeedAI)](https://app.needai.top/app/tactile)** から公証済みアーカイブを取得できます：

- **Universal 2 バイナリ（推奨：Apple Silicon ＆ Intel 両対応）**：[downloads/Tactile-Universal.zip](downloads/Tactile-Universal.zip)
- **Apple Silicon 専用ビルド（arm64）**：[downloads/Tactile-AppleSilicon.zip](downloads/Tactile-AppleSilicon.zip)
- **Intel 専用ビルド（x86_64）**：[downloads/Tactile-Intel.zip](downloads/Tactile-Intel.zip)

### セットアップ手順
1. お使いの Mac に合う `.zip` ファイルをダウンロードして解凍します。
2. `Tactile.app` を `/Applications`（アプリケーション）フォルダへドラッグします。
3. 起動時の案内で **アクセシビリティ** 権限を許可すれば、すぐに 120Hz マルチタッチジェスチャーを利用できます。

---

## 🙏 謝辞・Jitouch への特別な感謝

> 💖 **伝説的な名作アプリ [Jitouch](https://www.jitouch.com/) に心より感謝いたします！**  
> Tactile の開発思想とジェスチャー体験は、長年にわたり多くの Mac ユーザーにトラックパッド操作の心地よさと革新性を教えてくれた先駆的アプリ **Jitouch** から深いインスピレーションを受けています。

**ワンフィックスタップ（One-Fix Tap）**、**ワンフィックススライド（One-Fix Slide）**、そして直感的な **文字ストローク描画** という素晴らしい操作体系を切り拓いた Jitouch アプリおよびオリジナル開発者の皆様に、最大の感謝と敬意を表します：
- 🌐 **公式サイト**：[https://www.jitouch.com/](https://www.jitouch.com/)

### モダン環境に向けたフルリライトについて
Intel Mac から Apple Silicon（M シリーズ）への移行と、macOS のセキュリティ・権限アーキテクチャの刷新により、オリジナルの Jitouch システム環境設定パネルは最新の macOS で動作できなくなりました。その愛された操作感を現代の Mac に蘇らせるため：
- **Swift 6.0 による 100% ゼロからの再実装**：旧 Objective-C コードや廃止された環境設定ペイン依存を排除し、現代の SwiftUI / AppKit で全面的に書き直しました。
- **ドライバーレベルの 120Hz パフォーマンス**：`kCGHIDEventTap` とゼロアロケーション処理により、ProMotion ディスプレイにふさわしい応答性を実現しています。
- **Apple Silicon ネイティブ ＆ 8 言語対応**：macOS 14 Sonoma、macOS 15 Sequoia、macOS 26 Tahoe 以降で安定動作します。

---

## ⚖️ ライセンスと配布について

- **基本機能は永久無料**：コアのトラックパッドジェスチャー、文字・方向ストローク認識、リアルタイム HUD 予測はどなたでも無料でご利用いただけます。
- **プロプライエタリエンジン**：中核エンジンはクリーンルーム設計で独自開発されており、公開リポジトリでは署名済みバイナリと多言語ドキュメントのみを配布しています（ソースコードは非公開です）。

<p align="center">
  Crafted with ❤️ for Mac Power Users. Elevate your gestures with Tactile.
</p>
