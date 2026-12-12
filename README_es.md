# Tactile (妙触) 🪄

<p align="center">
  <img src="images/AppIcon.png" alt="Tactile Icon" width="128" height="128">
</p>

<p align="center">
  <strong>El motor de gestos a 120 Hz ultraligero para Trackpad y Magic Mouse en macOS</strong><br>
  <em>La alternativa moderna y ultrarrápida a BetterTouchTool (BTT) y Jitouch · Dibujo de letras · Deslizamiento con dedo fijo · Clic central en Magic Mouse · 0 % CPU en reposo</em>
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
  <a href="README_fr.md">Français</a> |
  <strong>Español</strong>
</p>

> ⚡ **Convierte el Trackpad de tu MacBook, Magic Trackpad y Magic Mouse en una herramienta de máxima productividad.**  
> Tactile es un motor de gestos multitáctiles de bajísimo consumo de memoria y **0,0 % de CPU en reposo**, programado en Swift 6 puro y C a nivel de controlador. Ofrece respuesta ProMotion de 120 Hz sin asignaciones en el heap, dibujo de caracteres (`C` copiar, `V` pegar, `W` cerrar pestaña), deslizamiento clásico One-Fix estilo Jitouch, clic central físico en Magic Mouse y ajuste nativo de ventanas para macOS 14 Sonoma, macOS 15 Sequoia y macOS 26 Tahoe+.

---

## 🎬 Demostración

<p align="center">
  <img src="images/tactile_demo.gif" alt="Tactile Live Demo" width="90%">
</p>

> 🎥 **Vídeo HD**: También puedes ver la demostración en alta definición en [`videos/tactile_demo.mp4`](videos/tactile_demo.mp4).

---

## 📊 Comparativa: Tactile vs. BetterTouchTool vs. Jitouch vs. Swish

| Función / Métrica | Tactile (妙触) 🪄 | BetterTouchTool (BTT) | Jitouch (Clásico) | Swish |
| :--- | :---: | :---: | :---: | :---: |
| **Gestos multitáctiles** | ✅ 120 Hz ProMotion | ✅ Configuración compleja | ⚠️ Roto en macOS modernos | ⚠️ Solo pellizco/deslizamiento |
| **Dibujo de letras y trazos** | ✅ Tiempo real ($V, W, C, T$, etc.) | ❌ Solo con scripts complejos | ⚠️ No funciona en Apple Silicon | ❌ No compatible |
| **Deslizamiento One-Fix (Jitouch)** | ✅ Nativo en Swift 6 + C | ⚠️ Difícil de imitar | ✅ Pionero original | ❌ No compatible |
| **Clic central en Magic Mouse** | ✅ Toque con 2 dedos integrado | ⚠️ Demonio pesado | ❌ No compatible | ❌ No compatible |
| **Uso de memoria activa** | ⚡ **Ultrabajo (&lt; 50 MB)** | ❌ 150 MB – 450 MB | ⚠️ Panel de Preferencias obsoleto | ⚡ ~30 MB |
| **CPU en reposo** | ⚡ **0,0 %** (pausa al apagar pantalla) | ❌ 1,5 % – 5,0 % | ⚠️ Demonio obsoleto | ⚡ &lt; 0,5 % |
| **Apple Silicon (M1–M4)** | ✅ 100 % nativo Universal 2 | ✅ Compatible | ❌ Solo legado Intel | ✅ Compatible |
| **macOS modernos (14.0+)** | ✅ APIs modernas Sonoma–Tahoe+ | ✅ Compatible | ❌ Incompatible | ✅ Compatible |
| **Ajuste nativo de ventanas** | ✅ HUD AppKit sin latencia | ⚠️ Motor de ventanas pesado | ❌ No compatible | ✅ Solo por gestos |

---

## 🌟 Características destacadas

- **⚡️ Ruta táctil sin asignaciones**: búfer en pila dentro de los callbacks de 120 Hz ProMotion para mantener el consumo de memoria al mínimo.
- **⏱ Latencia de microsegundos**: envío directo mediante `kCGHIDEventTap`, eliminando el retardo habitual de herramientas basadas en scripts.
- **✍️ Dibujo de caracteres en vivo y filtro de rectitud**: traza letras (`T, W, B, F, Q, O, S, C, V, Z, L, N, X, P` o símbolos personalizados) y gestos direccionales evitando falsos positivos en diagonales.
- **🔋 Ahorro inteligente de energía**: suspende el muestreo táctil automáticamente cuando la pantalla entra en reposo (`0,0 %` CPU).
- **🖱 Suite Magic Mouse Pro**: gestos de superficie dedicados para Magic Mouse 1 y 2 (cambio de pestañas, cerrar/recargar, Mission Control con 3 dedos, clic central con 2 dedos).
- **🎛 Escenas predefinidas y perfiles por app (Pro)**: 4 escenas integradas y cambio automático instantáneo según la aplicación activa.
- **🌐 Localización completa en 8 idiomas**: **Español, English, 简体中文, 繁體中文, 日本語, 한국어, Deutsch, Français**, cargados bajo demanda.

---

## 📦 Descarga e instalación

### 🍺 Opción 1: Homebrew Cask (Recomendado)

```bash
brew install --cask jorchford/tactile/tactile
```

O añadiendo primero el Tap:

```bash
brew tap jorchford/tactile
brew install --cask tactile
```

### 📥 Opción 2: Binarios firmados y notarizados

Disponibles en **[GitHub Releases](https://github.com/jorchford/tactile/releases)**, **[Gitee](https://gitee.com/jorchford/tactile/releases)** o en el **[sitio web oficial](https://app.needai.top/app/tactile)**:

- **Universal 2 (Recomendado — Apple Silicon e Intel)**: [downloads/Tactile-Universal.zip](downloads/Tactile-Universal.zip)
- **Apple Silicon nativo (arm64)**: [downloads/Tactile-AppleSilicon.zip](downloads/Tactile-AppleSilicon.zip)
- **Intel nativo (x86_64)**: [downloads/Tactile-Intel.zip](downloads/Tactile-Intel.zip)

### Pasos de instalación
1. Descarga y descomprime el archivo `.zip` correspondiente a tu Mac.
2. Arrastra `Tactile.app` a tu carpeta `/Applications` (Aplicaciones).
3. Abre Tactile y concede el permiso de **Accesibilidad** cuando el sistema lo solicite.

---

## 🙏 Agradecimientos y reconocimiento especial a Jitouch

> 💖 **¡Nuestro más sincero agradecimiento a la legendaria aplicación [Jitouch](https://www.jitouch.com/)!**  
> Tactile nace inspirado en la genialidad de **Jitouch**, la pionera utilidad multitáctil para macOS que enseñó a generaciones de usuarios avanzados de Mac lo naturales y fluidos que pueden ser los gestos en el trackpad.

Queremos expresar nuestra profunda gratitud a la aplicación **Jitouch** y a sus creadores originales por haber dado vida a gestos icónicos como **One-Fix Tap**, **One-Fix Slide** y el **dibujo de caracteres**:
- 🌐 **Sitio web oficial**: [https://www.jitouch.com/](https://www.jitouch.com/)

### Reescritura moderna para los Mac actuales
Con la transición de Intel a Apple Silicon y la evolución de la arquitectura de seguridad de macOS, el antiguo panel de Preferencias del Sistema de Jitouch dejó de funcionar en los sistemas actuales. Para mantener vivo ese espíritu:
- **Reescrito al 100 % desde cero en Swift 6.0** sobre SwiftUI / AppKit nativo, eliminando dependencias heredadas de Objective-C.
- **Rendimiento a nivel de controlador (120 Hz)** con `kCGHIDEventTap` y cero asignaciones en el heap, totalmente compatible desde macOS 14 Sonoma hasta macOS 26 Tahoe+.

---

## ⚖️ Licencia y distribución

- **Funciones esenciales gratuitas para siempre**: los gestos principales de trackpad, el dibujo de letras/trazos y el HUD en tiempo real son completamente gratuitos.
- **Motor propietario**: este repositorio público se utiliza exclusivamente para distribuir binarios oficiales firmados y documentación multilingüe (el código fuente permanece privado).

<p align="center">
  Crafted with ❤️ for Mac Power Users. Elevate your gestures with Tactile.
</p>
