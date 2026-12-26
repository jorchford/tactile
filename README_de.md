# Tactile (妙触) 🪄

<p align="center">
  <img src="images/AppIcon.png" alt="Tactile Icon" width="128" height="128">
</p>

<p align="center">
  <strong>Die ultimative 120-Hz-Gesten-Engine für Mac Trackpad &amp; Magic Mouse</strong><br>
  <em>Die moderne, federleichte Alternative zu BetterTouchTool (BTT) &amp; Jitouch · Zeichen-Gesten · One-Fix-Wischen · Magic-Mouse-Mittelklick · 0 % CPU im Leerlauf</em>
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
  <a href="README_ko.md">한국어</a> |
  <strong>Deutsch</strong> |
  <a href="README_fr.md">Français</a> |
  <a href="README_es.md">Español</a>
</p>

> ⚡ **Verwandeln Sie Ihr MacBook Trackpad, Magic Trackpad und Ihre Magic Mouse in ein Produktivitäts-Kraftwerk.**  
> Tactile ist eine extrem speichersparende Multitouch-Gesten-Engine mit **0,0 % CPU-Last im Leerlauf**, geschrieben in reinem Swift 6 und treibernahem C. Mit 120-Hz-ProMotion-Reaktionszeit ohne Heap-Allokationen, Buchstaben-Zeichnung (`C` zum Kopieren, `V` zum Einfügen, `W` zum Tab-Schließen), klassischem Jitouch-One-Fix-Wischen, physischem Magic-Mouse-Mittelklick und nativem Window-Snapping für macOS 14 Sonoma, macOS 15 Sequoia und macOS 26 Tahoe+.

---

## 🎬 Live-Demo

<p align="center">
  <img src="images/tactile_demo.gif" alt="Tactile Live Demo" width="90%">
</p>

> 🎥 **HD-Video**: Eine hochauflösende Videodemonstration liegt im Repository unter [`videos/tactile_demo.mp4`](videos/tactile_demo.mp4).

---

## 📊 Funktionsvergleich: Tactile vs. BetterTouchTool vs. Jitouch vs. Swish

| Funktion / Kennzahl | Tactile (妙触) 🪄 | BetterTouchTool (BTT) | Jitouch (Legacy) | Swish |
| :--- | :---: | :---: | :---: | :---: |
| **Trackpad-Gesten** | ✅ 120 Hz ProMotion Multitouch | ✅ Komplexe Konfiguration | ⚠️ Auf aktuellem macOS defekt | ⚠️ Nur Pinch/Swipe |
| **Buchstaben- & Strich-Gesten** | ✅ Echtzeit ($V, W, C, T$ usw.) | ❌ Nur komplexe Skripte | ⚠️ Auf Apple Silicon defekt | ❌ Nicht unterstützt |
| **Jitouch One-Fix-Sliding** | ✅ Nativ in Swift 6 + C | ⚠️ Schwer nachzubilden | ✅ Ursprünglicher Pionier | ❌ Nicht unterstützt |
| **Magic-Mouse-Mittelklick** | ✅ Integrierter Zwei-Finger-Tipp | ⚠️ Schwerer Hintergrunddienst | ❌ Nicht unterstützt | ❌ Nicht unterstützt |
| **Speicherverbrauch** | ⚡ **Ultra-niedrig (&lt; 50 MB)** | ❌ 150 MB – 450 MB | ⚠️ Systemeinstellungen-Pane (tot) | ⚡ ~30 MB |
| **CPU im Leerlauf** | ⚡ **0,0 %** (Hardware-entprellt) | ❌ 1,5 % – 5,0 % | ⚠️ Veralteter Daemon | ⚡ &lt; 0,5 % |
| **Apple Silicon (M1–M4)** | ✅ 100 % nativ Universal 2 | ✅ Unterstützt | ❌ Nur veraltetes Intel | ✅ Unterstützt |
| **Modernes macOS** | ✅ macOS 14.0+ moderne APIs | ✅ Unterstützt | ❌ Inkompatibel | ✅ Unterstützt |
| **Natives Window-Snapping** | ✅ Verzögerungsfreies AppKit HUD | ⚠️ Schwere Fenster-Engine | ❌ Nicht unterstützt | ✅ Nur Wisch-Gesten |

---

## 🌟 Highlights & Leistung

- **⚡️ Zero-Alloc-Touch-Pfad**: Stack-allozierte Frame-Pufferung innerhalb der 120-Hz-ProMotion-Callbacks sorgt für minimalen RAM-Verbrauch und maximale Akkulaufzeit.
- **⏱ Mikrosekunden-Latenz**: Sendet Eingaben direkt über `kCGHIDEventTap` ohne die typische Verzögerung skriptbasierter Tools.
- **✍️ Echtzeit-Buchstabenerkennung & Geradheits-Filter**: Zeichnen Sie Buchstaben (`T, W, B, F, Q, O, S, C, V, Z, L, N, X, P` sowie eigene Symbole) oder Richtungsstriche per Trackpad oder Rechtsklick-Ziehen.
- **🔋 Intelligenter Stromsparmodus**: Pausiert das Touch-Polling automatisch im Ruhezustand des Bildschirms (`0,0 %` Leerlauf-CPU).
- **🖱 Magic Mouse Pro Suite**: Unabhängige Oberflächengesten für Magic Mouse 1 & 2 (Tab-Wechsel, Wischen zum Schließen/Aktualisieren, 3-Finger Mission Control, Zwei-Finger-Mittelklick).
- **🎛 Szenen-Presets & App-spezifische Profile (Pro)**: Vier integrierte Szenarien (Alltag, Büro, Entwicklung, Medien) sowie automatische Umschaltung pro aktiver App.
- **🌐 Vollständige Lokalisierung in 8 Sprachen**: **Deutsch, English, 简体中文, 繁體中文, 日本語, 한국어, Français, Español** werden nativ und speichereffizient bei Bedarf geladen.

---

## 📦 Download & Installation

### 🍺 Option 1: Homebrew Cask (Empfohlen)

```bash
brew install --cask jorchford/tactile/tactile
```

Oder zuerst das Tap hinzufügen:

```bash
brew tap jorchford/tactile
brew install --cask tactile
```

### 📥 Option 2: Signierte & beglaubigte Pakete (Manuell)

Über **[GitHub Releases](https://github.com/jorchford/tactile/releases)**, den **[Gitee Mirror](https://gitee.com/jorchford/tactile/releases)** oder die **[offizielle Website](https://app.needai.top/app/tactile)**:

- **Universal 2 (Empfohlen — Apple Silicon & Intel)**: [downloads/Tactile-Universal.zip](downloads/Tactile-Universal.zip)
- **Apple Silicon Build (arm64)**: [downloads/Tactile-AppleSilicon.zip](downloads/Tactile-AppleSilicon.zip)
- **Intel Build (x86_64)**: [downloads/Tactile-Intel.zip](downloads/Tactile-Intel.zip)

### Einrichtung
1. Laden Sie das passende `.zip`-Archiv herunter und entpacken Sie es.
2. Ziehen Sie `Tactile.app` in Ihren Ordner `/Applications` (Programme).
3. Erteilen Sie beim Start die Berechtigung für **Bedienungshilfen (Accessibility)** – fertig.

---

## 🙏 Danksagung & Besonderer Dank an Jitouch

> 💖 **Ein ganz besonderer Dank geht an die legendäre App [Jitouch](https://www.jitouch.com/)!**  
> Tactile entstand aus tiefer Wertschätzung und Inspiration für **Jitouch**, das bahnbrechende Multitouch-Werkzeug, das Generationen von Mac-Power-Usern gezeigt hat, wie mühelos sich Trackpad-Gesten anfühlen können.

Wir sprechen der App **Jitouch** und ihren ursprünglichen Entwicklern unseren aufrichtigsten Dank und größten Respekt für wegweisende Konzepte wie **One-Fix Tap**, **One-Fix Slide** und **Zeichen-Gesten** aus:
- 🌐 **Offizielle Website**: [https://www.jitouch.com/](https://www.jitouch.com/)

### Moderne Neuimplementierung
Mit dem Wechsel von Intel zu Apple Silicon und verschärften macOS-Sicherheitsarchitekturen wurde das frühere Systemeinstellungs-Modul von Jitouch auf modernen Macs unbrauchbar. Um diese beliebten Ideen fortzuführen:
- **100 % von Grund auf in Swift 6.0 neu geschrieben**: Vollständige Clean-Room-Neuimplementierung mit SwiftUI / AppKit ohne alte Objective-C-Abhängigkeiten.
- **Treibernahe 120-Hz-Leistung**: Direkte Nutzung von `kCGHIDEventTap` und Zero-Allocation-Touch-Verarbeitung für macOS 14 Sonoma bis macOS 26 Tahoe+.

---

## ⚖️ Lizenz & Vertriebshinweis

- **Kostenlose Basisfunktionen**: Zentrale Trackpad-Gesten, Buchstaben- & Richtungserkennung sowie das Live-HUD bleiben dauerhaft kostenlos.
- **Proprietäre Engine**: Dieses öffentliche Repository dient ausschließlich als Download-, Release- und Dokumentationszentrum für signierte Binärpakete (der Quellcode wird nicht veröffentlicht).

<p align="center">
  Crafted with ❤️ for Mac Power Users. Elevate your gestures with Tactile.
</p>
