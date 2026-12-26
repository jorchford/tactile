# Tactile (妙触) 🪄

<p align="center">
  <img src="images/AppIcon.png" alt="Tactile Icon" width="128" height="128">
</p>

<p align="center">
  <strong>Mac 트랙패드 및 Magic Mouse를 위한 120Hz 초경량 제스처 엔진</strong><br>
  <em>BetterTouchTool (BTT) · Jitouch의 현대적 초경량 대안 · 문자 제스처 그리기 · 원픽스 슬라이드 · Magic Mouse 가운데 클릭 · 유휴 CPU 0%</em>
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
  <a href="README_ja.md">日本語</a> |
  <strong>한국어</strong> |
  <a href="README_de.md">Deutsch</a> |
  <a href="README_fr.md">Français</a> |
  <a href="README_es.md">Español</a>
</p>

> ⚡ **MacBook 트랙패드, Magic Trackpad, Magic Mouse의 생산성을 극대화하세요.**  
> Tactile은 순수 Swift 6와 드라이버 수준 C로 구축된 초저메모리·유휴 CPU **0.0%** 멀티터치 제스처 엔진입니다. 120Hz ProMotion 제로 할당 터치 경로, 실시간 문자 그리기(`C` 복사, `V` 붙여넣기, `W` 탭 닫기 등), Jitouch 스타일 원픽스 슬라이드, Magic Mouse 물리 가운데 클릭 및 네이티브 창 스냅을 제공하며 macOS 14 Sonoma, macOS 15 Sequoia, macOS 26 Tahoe 이상을 완벽히 지원합니다.

---

## 🎬 라이브 데모

<p align="center">
  <img src="images/tactile_demo.gif" alt="Tactile Live Demo" width="90%">
</p>

> 🎥 **HD 동영상**: 저장소 내 고화질 시연 영상 [`videos/tactile_demo.mp4`](videos/tactile_demo.mp4)도 함께 제공됩니다.

---

## 📊 핵심 비교: Tactile vs. BetterTouchTool vs. Jitouch vs. Swish

| 기능 / 지표 | Tactile (妙触) 🪄 | BetterTouchTool (BTT) | Jitouch (구버전) | Swish |
| :--- | :---: | :---: | :---: | :---: |
| **트랙패드 멀티터치 제스처** | ✅ 120Hz ProMotion 즉시 반응 | ✅ 기능은 많으나 설정이 복잡 | ⚠️ 최신 macOS에서 작동 불가 | ⚠️ 핀치/스와이프만 지원 |
| **문자·스트로크 그리기** | ✅ 실시간 인식 ($V, W, C, T$ 등) | ❌ 복잡한 스크립트 필요 | ⚠️ Apple Silicon 미지원 | ❌ 미지원 |
| **Jitouch 원픽스 슬라이드** | ✅ 네이티브 Swift 6 + C 재구현 | ⚠️ 모방이 까다로움 | ✅ 원조 개척자 | ❌ 미지원 |
| **Magic Mouse 가운데 클릭** | ✅ 두 손가락 탭 기본 내장 | ⚠️ 무거운 상주 데몬 필요 | ❌ 미지원 | ❌ 미지원 |
| **상주 메모리 점유율** | ⚡ **초경량 (&lt; 50 MB)** | ❌ 150 MB – 450 MB | ⚠️ 환경설정 패널 방식 (중단) | ⚡ 약 30 MB |
| **유휴 백그라운드 CPU** | ⚡ **0.0%** (화면 절전 시 중지) | ❌ 1.5% – 5.0% 잦은 깨어남 | ⚠️ 구형 데몬 | ⚡ &lt; 0.5% |
| **Apple Silicon (M1–M4)** | ✅ 100% 네이티브 Universal 2 | ✅ 지원 | ❌ Intel 구형 전용 | ✅ 지원 |
| **최신 macOS 지원** | ✅ macOS 14.0+ 모던 API | ✅ 지원 | ❌ 시스템 보안 정책 차단 | ✅ 지원 |
| **네이티브 창 스냅** | ✅ 제로 지연 AppKit HUD | ⚠️ 무거운 창 엔진 | ❌ 미지원 | ✅ 스와이프 스냅 전용 |

---

## 🌟 주요 기능 및 성능

- **⚡️ 제로 할당 터치 핫패스**: 120Hz ProMotion 콜백 내에서 힙 할당 없는 스택 버퍼링으로 메모리와 배터리를 극한으로 아낍니다.
- **⏱ 마이크로초 단위 응답**: macOS 드라이버 계층 `kCGHIDEventTap`으로 직접 키 입력 및 마우스 이벤트를 전달합니다.
- **✍️ 실시간 문자 그리기 & 직선 오인식 방지**: 트랙패드 또는 마우스 오른쪽 드래그로 알파벳(`T, W, B, F, Q, O, S, C, V, Z, L, N, X, P` 및 사용자 지정 기호)과 방향 제스처를 실행하며, 직선도 검사로 대각선 오작동을 차단합니다.
- **🔋 지능형 저전력 절전**: 디스플레이 절전 시 하드웨어 폴링을 자동 중단하고 화면이 켜지면 즉시 복귀합니다.
- **🖱 Magic Mouse Pro**: Magic Mouse 1/2 전용 표면 제스처(탭 전환, 슬라이드 닫기/새로고침, 3손가락 Mission Control, 두 손가락 가운데 클릭)를 독립 지원합니다.
- **🎛 장면 프리셋 & 앱별 프로필 (Pro)**: 일상·오피스·개발·미디어 4종 프리셋 및 실행 중인 앱에 맞춘 자동 제스처 전환을 지원합니다.
- **🌐 8개 언어 완전 현지화**: **한국어, English, 简体中文, 繁體中文, 日本語, Deutsch, Français, Español**을 네이티브로 지원합니다.

---

## 📦 다운로드 및 설치

### 🍺 방법 1: Homebrew Cask (권장)

```bash
brew install --cask jorchford/tactile/tactile
```

또는 Tap 추가 후 설치:

```bash
brew tap jorchford/tactile
brew install --cask tactile
```

### 📥 방법 2: 공증된 바이너리 수동 다운로드

**[GitHub Releases](https://github.com/jorchford/tactile/releases)**, **[Gitee 미러](https://gitee.com/jorchford/tactile/releases)** 또는 **[공식 웹사이트](https://app.needai.top/app/tactile)**에서 최신 아카이브를 다운로드할 수 있습니다:

- **Universal 2 (권장 — Apple Silicon 및 Intel Mac 모두 호환)**: [downloads/Tactile-Universal.zip](downloads/Tactile-Universal.zip)
- **Apple Silicon 전용 (arm64)**: [downloads/Tactile-AppleSilicon.zip](downloads/Tactile-AppleSilicon.zip)
- **Intel 전용 (x86_64)**: [downloads/Tactile-Intel.zip](downloads/Tactile-Intel.zip)

### 설치 방법
1. 사용 중인 Mac에 맞는 `.zip` 파일의 압축을 풉니다.
2. `Tactile.app`을 `/Applications`(응용 프로그램) 폴더로 드래그합니다.
3. 실행 시 안내에 따라 **손쉬운 사용(Accessibility)** 권한을 허용하면 즉시 사용할 수 있습니다.

---

## 🙏 감사의 글 · Jitouch 앱에 대한 특별한 감사

> 💖 **전설적인 앱 [Jitouch](https://www.jitouch.com/)에 깊은 감사를 표합니다!**  
> Tactile의 탄생과 인터랙션 철학은 수많은 Mac 파워 유저에게 직관적이고 우아한 트랙패드 제스처를 처음 선사했던 선구적인 앱 **Jitouch**로부터 큰 영감을 받았습니다.

**원픽스 탭(One-Fix Tap)**, **원픽스 슬라이드(One-Fix Slide)**, 그리고 **문자 제스처 그리기** 같은 상징적인 인터랙션을 개척한 Jitouch 앱과 원작자들에게 진심 어린 감사와 존경을 보냅니다:
- 🌐 **공식 웹사이트**: [https://www.jitouch.com/](https://www.jitouch.com/)

### 최신 macOS를 위한 전면 재구현 안내
Intel에서 Apple Silicon(M 시리즈)으로의 전환과 macOS 보안·권한 구조의 현대화로 인해 기존 Jitouch 시스템 환경설정 패널은 더 이상 최신 macOS에서 동작하지 않습니다. 그 소중한 사용자 경험을 현대의 Mac에서 이어가기 위해:
- **Swift 6.0 기반 100% 바닥부터 재작성**: 구형 Objective-C 및 환경설정 패널 의존성을 완전히 제거하고 SwiftUI / AppKit으로 모든 제스처 엔진을 새로 개발했습니다.
- **드라이버 수준 120Hz 성능**: `kCGHIDEventTap`과 제로 할당 파이프라인으로 ProMotion 디스플레이 환경에서도 지연 없는 반응성을 제공합니다.

---

## ⚖️ 라이선스 및 배포 안내

- **핵심 제스처 영구 무료**: 기본 트랙패드 제스처, 문자·방향 그리기, 실시간 HUD 예측은 모든 사용자에게 무료로 제공됩니다.
- **독점 상용 코어**: 핵심 엔진은 클린룸 기준으로 자체 개발되었으며, 본 공개 저장소는 서명된 바이너리 배포와 다국어 문서만을 제공합니다(소스 코드는 비공개).

<p align="center">
  Crafted with ❤️ for Mac Power Users. Elevate your gestures with Tactile.
</p>
