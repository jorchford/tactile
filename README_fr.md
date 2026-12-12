# Tactile (妙触) 🪄

<p align="center">
  <img src="images/AppIcon.png" alt="Tactile Icon" width="128" height="128">
</p>

<p align="center">
  <strong>Le moteur de gestes 120 Hz ultra-léger pour Trackpad et Magic Mouse sur macOS</strong><br>
  <em>L’alternative moderne et ultra-rapide à BetterTouchTool (BTT) &amp; Jitouch · Gestes de lettres · Glissement à un doigt fixe · Clic central Magic Mouse · 0 % CPU au repos</em>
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
  <a href="README_de.md">Deutsch</a> |
  <strong>Français</strong> |
  <a href="README_es.md">Español</a>
</p>

> ⚡ **Libérez tout le potentiel de votre Trackpad MacBook, Magic Trackpad et Magic Mouse.**  
> Tactile est un moteur de gestes multitouch ultra-sobre en mémoire avec **0,0 % d’utilisation CPU au repos**, écrit en Swift 6 pur et en C au niveau pilote. Il combine réactivité 120 Hz ProMotion sans allocation sur le tas, dessin de caractères en temps réel (`C` copier, `V` coller, `W` fermer l’onglet), gestes à un doigt fixe inspirés de Jitouch, clic central par toucher à deux doigts sur Magic Mouse et ancrage natif des fenêtres sur macOS 14 Sonoma, 15 Sequoia et 26 Tahoe+.

---

## 🎬 Démonstration

<p align="center">
  <img src="images/tactile_demo.gif" alt="Tactile Live Demo" width="90%">
</p>

> 🎥 **Vidéo HD** : Une démonstration haute définition complète est incluse dans [`videos/tactile_demo.mp4`](videos/tactile_demo.mp4).

---

## 📊 Comparatif : Tactile vs BetterTouchTool vs Jitouch vs Swish

| Fonctionnalité / Métrique | Tactile (妙触) 🪄 | BetterTouchTool (BTT) | Jitouch (Ancien) | Swish |
| :--- | :---: | :---: | :---: | :---: |
| **Gestes Trackpad multitouch** | ✅ 120 Hz ProMotion | ✅ Configuration complexe | ⚠️ Cassé sur macOS récent | ⚠️ Pincer/Balayer uniquement |
| **Dessin de lettres &amp; traits** | ✅ Temps réel ($V, W, C, T$, etc.) | ❌ Scripts complexes | ⚠️ Inactif sur Apple Silicon | ❌ Non pris en charge |
| **Glissement One-Fix (Jitouch)** | ✅ Natif Swift 6 + C | ⚠️ Difficile à émuler | ✅ Pionnier original | ❌ Non pris en charge |
| **Clic central Magic Mouse** | ✅ Toucher à 2 doigts intégré | ⚠️ Démon lourd | ❌ Non pris en charge | ❌ Non pris en charge |
| **Empreinte mémoire active** | ⚡ **Ultra-faible (&lt; 50 Mo)** | ❌ 150 Mo – 450 Mo | ⚠️ Panneau Réglages obsolète | ⚡ ~30 Mo |
| **CPU au repos** | ⚡ **0,0 %** (suspendu en veille) | ❌ 1,5 % – 5,0 % | ⚠️ Démon obsolète | ⚡ &lt; 0,5 % |
| **Apple Silicon (M1–M4)** | ✅ 100 % natif Universal 2 | ✅ Pris en charge | ❌ Intel uniquement | ✅ Pris en charge |
| **macOS moderne (14.0+)** | ✅ API modernes Sonoma–Tahoe+ | ✅ Pris en charge | ❌ Bloqué par le système | ✅ Pris en charge |
| **Ancrage natif de fenêtres** | ✅ HUD AppKit sans latence | ⚠️ Moteur lourd | ❌ Non pris en charge | ✅ Par balayage uniquement |

---

## 🌟 Points forts & Performances

- **⚡️ Chemin tactile sans allocation** : mise en mémoire tampon sur la pile dans les rappels ProMotion 120 Hz pour maintenir une consommation mémoire minimale.
- **⏱ Latence à la microseconde** : injection directe via `kCGHIDEventTap`, sans les 30 à 50 ms de latence des outils à scripts.
- **✍️ Dessin de caractères en direct &amp; filtre de rectitude** : tracez des lettres (`T, W, B, F, Q, O, S, C, V, Z, L, N, X, P` ou des symboles personnalisés) et des traits directionnels tout en bloquant les faux positifs diagonaux.
- **🔋 Mode basse consommation intelligent** : suspend la capture tactile dès la mise en veille de l’écran (`0,0 %` CPU au repos).
- **🖱 Suite Magic Mouse Pro** : moteur de gestes dédié aux Magic Mouse 1 &amp; 2 (navigation d’onglets, fermeture par glissement, Mission Control à 3 doigts, clic central à 2 doigts).
- **🎛 Préréglages de scènes &amp; profils par app (Pro)** : 4 scènes prêtes à l’emploi et bascule instantanée selon l’application au premier plan.
- **🌐 Traduction complète en 8 langues** : **Français, English, 简体中文, 繁體中文, 日本語, 한국어, Deutsch, Español**, chargées à la demande.

---

## 📦 Téléchargement & Installation

### 🍺 Option 1 : Homebrew Cask (Recommandé)

```bash
brew install --cask jorchford/tactile/tactile
```

Ou en ajoutant d’abord le Tap :

```bash
brew tap jorchford/tactile
brew install --cask tactile
```

### 📥 Option 2 : Binaires signés et notariés

Disponibles sur **[GitHub Releases](https://github.com/jorchford/tactile/releases)**, **[Gitee](https://gitee.com/jorchford/tactile/releases)** et le **[site officiel](https://app.needai.top/app/tactile)** :

- **Universal 2 (Recommandé — Apple Silicon &amp; Intel)** : [downloads/Tactile-Universal.zip](downloads/Tactile-Universal.zip)
- **Apple Silicon natif (arm64)** : [downloads/Tactile-AppleSilicon.zip](downloads/Tactile-AppleSilicon.zip)
- **Intel natif (x86_64)** : [downloads/Tactile-Intel.zip](downloads/Tactile-Intel.zip)

### Guide rapide
1. Téléchargez et décompressez l’archive `.zip` adaptée à votre Mac.
2. Glissez `Tactile.app` dans `/Applications`.
3. Accordez l’autorisation **Accessibilité** au premier lancement.

---

## 🙏 Remerciements & Hommage particulier à Jitouch

> 💖 **Un immense merci à l’application légendaire [Jitouch](https://www.jitouch.com/) !**  
> Tactile puise ses racines et son inspiration dans **Jitouch**, l’utilitaire multitouch pionnier sur macOS qui a montré à toute une génération d’utilisateurs Mac à quel point les gestes au trackpad peuvent être naturels et efficaces.

Nous exprimons toute notre gratitude à l’application **Jitouch** et à ses créateurs d’origine pour avoir inventé des interactions cultes comme le **One-Fix Tap**, le **One-Fix Slide** et le **dessin de caractères** :
- 🌐 **Site officiel** : [https://www.jitouch.com/](https://www.jitouch.com/)

### Réécriture moderne en Swift 6
Avec la transition d’Intel vers Apple Silicon et le renforcement des architectures de sécurité de macOS, l’ancien panneau de préférences de Jitouch n’est plus compatible avec les versions récentes du système. Pour faire vivre cet héritage sur les Mac modernes :
- **Réécrit à 100 % en Swift 6.0** en architecture SwiftUI / AppKit pure, sans code Objective-C obsolète.
- **Performances 120 Hz au niveau pilote** via `kCGHIDEventTap` et zéro allocation mémoire dans le chemin critique, compatible macOS 14 Sonoma jusqu’à macOS 26 Tahoe+.

---

## ⚖️ Licence & Distribution

- **Fonctions de base gratuites à vie** : les gestes trackpad principaux, le dessin de lettres/traits et le HUD temps réel sont gratuits sans limite.
- **Moteur propriétaire** : ce dépôt public est exclusivement dédié à la distribution des binaires signés et à la documentation multilingue (le code source reste privé).

<p align="center">
  Crafted with ❤️ for Mac Power Users. Elevate your gestures with Tactile.
</p>
