<p align="center">
  <img src="Extras/T02.png" alt="Fapybara Banner" width="800">
</p>

<h1 align="center">Fapybara Browser</h1>

<p align="center">
  <strong>A modern, minimalist, and privacy-focused web browser built on top of Firefox 164.0.</strong><br>
  <em>Um navegador moderno, minimalista e focado em privacidade, construído sobre o Firefox 164.0.</em>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Platform-Linux%20%7C%20Windows-blue?style=flat-square" alt="Platform Linux and Windows">
  <img src="https://img.shields.io/badge/Base-Firefox%20164.0-orange?style=flat-square" alt="Base Firefox 164.0">
  <img src="https://img.shields.io/badge/Telemetry-Disabled-red?style=flat-square" alt="Telemetry Disabled">
  <img src="https://img.shields.io/badge/License-MPL%202.0-brightgreen?style=flat-square" alt="License MPL 2.0">
</p>

<p align="center">
  <a href="#english">English</a> •
  <a href="#português">Português</a>
</p>

<p align="center">
  <a href="https://neuronal.ia.br/downloads/fapybara-1.0.0.en-US.win64.installer.exe">
    <img src="https://img.shields.io/badge/Download-Windows%2064--bit-brightgreen?style=for-the-badge&logo=windows" alt="Download Windows">
  </a>
</p>

---

<span id="english"></span>
## English Version

**Fapybara** is an independent fork of **Mozilla Firefox (`164.0`)** focused on visual customization, vertical tabs, and telemetry-free browsing for **Linux** (including **Arch Linux** `PKGBUILD`) and **Windows x86_64**.

### Key Features

* **Native Theme Mixer**: Built-in sidebar panel (`Theme Mixer`) with an interactive up-to-3-point gradient canvas, custom color picker, and gradient angle control (`0°–360°`). Powered directly by Firefox's native `LightweightThemeManager` so official and Mozilla Add-ons Store (AMO) themes continue to work without conflict.
* **Configurable Corner Radius**: Independent `0px–24px` border-radius control for the browser viewport and sidebar outside fullscreen mode.
* **Vertical Tabs & Modern Sidebar**: Enabled out of the box with vertical tabs and sidebar revamp enabled by default.
* **Telemetry Stripped**: Telemetry, health reporting, Pocket, and Mozilla experiments/studies disabled by default via custom branding preferences.
* **Multi-Platform Builds**: Ready for Linux (`.tar.xz` + Arch Linux `.pkg.tar.zst` via `archpkg/PKGBUILD`) and Windows x86_64 cross-compilation.

### Source Code & MPL-2.0 Compliance

In accordance with the **Mozilla Public License Version 2.0** (`LICENSE.md`), this repository provides the complete patch and build configurations needed to reproduce Fapybara `164.0` from upstream Firefox source code:

* **Upstream Repository**: `https://github.com/mozilla-firefox/firefox.git`
* **Upstream Base Commit**: `0a075ccfdfa4e4d4f560655bb036dc4d8493a990`
* **Fapybara Patch**: [`patches/fapybara-164.0.patch`](patches/fapybara-164.0.patch)
* **Build Configs & Arch Packaging**: [`config/`](config/) and [`archpkg/`](archpkg/)

### How to Build from Source

#### 1. Clone Upstream Firefox & Apply the Patch
```bash
git clone https://github.com/mozilla-firefox/firefox.git fapybara-source
cd fapybara-source
git checkout 0a075ccfdfa4e4d4f560655bb036dc4d8493a990
git apply /path/to/fapybara-public/patches/fapybara-164.0.patch
```

#### 2. Configure & Compile (Linux)
```bash
cp /path/to/fapybara-public/config/mozconfig.linux mozconfig
./mach bootstrap --application-choice=browser
MOZCONFIG="$PWD/mozconfig" ./mach build
MOZCONFIG="$PWD/mozconfig" ./mach package
```

#### 3. Package for Arch Linux (Optional)
Copy the generated `obj-x86_64-pc-linux-gnu/dist/fapybara-164.0.en-US.linux-x86_64.tar.xz` next to [`archpkg/PKGBUILD`](archpkg/PKGBUILD) and run:
```bash
makepkg -Cfc
sudo pacman -U fapybara-164.0-1-x86_64.pkg.tar.zst
```

#### 4. Cross-Compile for Windows (x86_64)
Use [`config/mozconfig.windows`](config/mozconfig.windows) with your Windows MSVC sysroot (`WINSYSROOT`):
```bash
cp /path/to/fapybara-public/config/mozconfig.windows mozconfig.windows
MOZCONFIG="$PWD/mozconfig.windows" ./mach build
MOZCONFIG="$PWD/mozconfig.windows" ./mach package
```

---

<span id="português"></span>
## Versão em Português

O **Fapybara** é um fork independente do **Mozilla Firefox (`164.0`)** focado em personalização visual, abas verticais e privacidade sem telemetria, com builds para **Linux** (incluindo `PKGBUILD` para **Arch Linux**) e **Windows x86_64**.

### Principais Recursos

* **Theme Mixer Nativo**: Painel integrado na barra lateral com canvas interativo de até 3 pontos de gradiente, seletor de cores livre e ajuste de ângulo (`0°–360°`). Construído sobre o `LightweightThemeManager` nativo do Firefox para conviver em harmonia com temas oficiais e da loja de extensões (AMO), sem bloqueios.
* **Cantos Arredondados Configuráveis**: Controle independente de raio de borda (`0px–24px`) para a área de navegação e barra lateral fora do modo tela cheia.
* **Abas Verticais Nativas**: Barra lateral moderna e abas verticais habilitadas por padrão.
* **Privacidade Endurecida**: Telemetria, relatórios de integridade, estudos da Mozilla e Pocket desativados por padrão nas preferências de branding.
* **Suporte Multiplataforma**: Empacotamento pronto para Linux (`.tar.xz` e pacote Arch Linux `.pkg.tar.zst` via `archpkg/PKGBUILD`) e compilação cruzada para Windows x86_64.

### Código-Fonte e Licença (MPL-2.0)

Em conformidade com a **Mozilla Public License Version 2.0** (`LICENSE.md`), este repositório disponibiliza o patch completo e os arquivos de configuração necessários para reconstruir o Fapybara `164.0` a partir do código oficial do Firefox:

* **Repositório Base**: `https://github.com/mozilla-firefox/firefox.git`
* **Commit Base do Firefox**: `0a075ccfdfa4e4d4f560655bb036dc4d8493a990`
* **Patch do Fapybara**: [`patches/fapybara-164.0.patch`](patches/fapybara-164.0.patch)
* **Configurações e Empacotamento Arch**: [`config/`](config/) e [`archpkg/`](archpkg/)

### Como Compilar a Partir do Código-Fonte

#### 1. Clonar o Firefox Base e Aplicar o Patch
```bash
git clone https://github.com/mozilla-firefox/firefox.git fapybara-source
cd fapybara-source
git checkout 0a075ccfdfa4e4d4f560655bb036dc4d8493a990
git apply /caminho/para/fapybara-public/patches/fapybara-164.0.patch
```

#### 2. Configurar e Compilar (Linux)
```bash
cp /caminho/para/fapybara-public/config/mozconfig.linux mozconfig
./mach bootstrap --application-choice=browser
MOZCONFIG="$PWD/mozconfig" ./mach build
MOZCONFIG="$PWD/mozconfig" ./mach package
```

#### 3. Gerar Pacote do Arch Linux (Opcional)
Copie o arquivo gerado `obj-x86_64-pc-linux-gnu/dist/fapybara-164.0.en-US.linux-x86_64.tar.xz` para a pasta de [`archpkg/PKGBUILD`](archpkg/PKGBUILD) e execute:
```bash
makepkg -Cfc
sudo pacman -U fapybara-164.0-1-x86_64.pkg.tar.zst
```

#### 4. Cross-Compile para Windows (x86_64)
Utilize [`config/mozconfig.windows`](config/mozconfig.windows) com o seu sysroot MSVC configurado em `WINSYSROOT`:
```bash
cp /caminho/para/fapybara-public/config/mozconfig.windows mozconfig.windows
MOZCONFIG="$PWD/mozconfig.windows" ./mach build
MOZCONFIG="$PWD/mozconfig.windows" ./mach package
```
