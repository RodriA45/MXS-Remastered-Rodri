<div align="center">

<img src="./.github/banner.svg" alt="MXS-Remastered-Rodri Banner" width="100%" />

<br />
<br />

![Architecture](https://img.shields.io/badge/Architecture-Win32%20(x86)-111827?style=for-the-badge&labelColor=e11d48)
![Target](https://img.shields.io/badge/Target-MX%20Simulator%202017%20Snapshot-111827?style=for-the-badge&labelColor=1f2937)
![Pipeline](https://img.shields.io/badge/Pipeline-OpenGL%201.x%20%E2%86%92%20GLSL%20150-111827?style=for-the-badge&labelColor=1f2937)
![Base](https://img.shields.io/badge/Base-Voaks%2FMXS--Remastered%20testing%20(85bc352)-111827?style=for-the-badge&labelColor=1f2937)
![Release](https://img.shields.io/badge/Version-v2.7%20Win32-111827?style=for-the-badge&labelColor=e11d48)
![License](https://img.shields.io/badge/Free%20Port-Credited%20%26%20Authorized-111827?style=for-the-badge&labelColor=1f2937)

<br />

<p>
  <a href="#english"><img src="https://img.shields.io/badge/LANGUAGE-ENGLISH-e11d48?style=for-the-badge&labelColor=0f172a" alt="Read in English" /></a>
  &nbsp;
  <a href="#espanol"><img src="https://img.shields.io/badge/IDIOMA-ESPA%C3%91OL-334155?style=for-the-badge&labelColor=0f172a" alt="Leer en Espanol" /></a>
</p>

<br />

<img src="./.github/comparison.jpg" alt="MX Simulator 2017 Original vs Remastered Comparison" width="100%" />
<br />
<sub>Left: Stock MX Simulator 2017. Right: MXS-Remastered-Rodri with dynamic time of day, directional shadows, detailed dirt texture, and persistent tire ruts.</sub>

<br /><br />

<table>
  <tr>
    <td align="center" width="50%">
      <img src="./.github/garage_home.jpg" alt="3D Garage & Modern Menu running live on MX Simulator 2017 Snapshot" width="100%" /><br />
      <sub><strong>3D Garage &amp; Modern Menu</strong> running live on <code>mx-2017-01-08-1331</code></sub>
    </td>
    <td align="center" width="50%">
      <img src="./.github/garage_wardrobe.jpg" alt="3D Wardrobe & Gear Selector in Garage" width="100%" /><br />
      <sub><strong>3D Wardrobe</strong> — bikes, graphics, wheels, gear &amp; helmets</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="./.github/trick_preview.jpg" alt="Animated Trick Hover Preview in Experimental Tab" width="100%" /><br />
      <sub><strong>Live Animated Trick Previews</strong> on hover (responsive for any window size)</sub>
    </td>
    <td align="center" width="50%">
      <img src="./.github/menu_spanish_presets.jpg" alt="Bilingual Spanish Menu and Quick Graphics Presets" width="100%" /><br />
      <sub><strong>Bilingual Menu (EN / ES)</strong> &amp; 1-click <strong>Quick Graphics Presets</strong></sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="./.github/track_browser.jpg" alt="Server-Browser-style Single-Player Track Browser with top-down track photo" width="100%" /><br />
      <sub><strong>Single-Player Track Browser</strong> — search, favorites, PB ghosts &amp; live track photos</sub>
    </td>
    <td align="center" width="50%">
      <img src="./.github/rtx_xray_bones.jpg" alt="Unlocked RTX Beta lighting and Skate 3 style X-Ray Broken Bones HUD" width="100%" /><br />
      <sub><strong>RTX (Beta) Unlocked</strong> &amp; <strong>Skate 3 X-Ray Broken Bones HUD</strong> (optional toggles)</sub>
    </td>
  </tr>
</table>

</div>

---

<a id="english"></a>

# English

<p align="center">
  <a href="#en-overview">Overview</a> &nbsp;&middot;&nbsp;
  <a href="#en-features">Features</a> &nbsp;&middot;&nbsp;
  <a href="#en-music-ghost">Music &amp; Ghost</a> &nbsp;&middot;&nbsp;
  <a href="#en-architecture">Architecture</a> &nbsp;&middot;&nbsp;
  <a href="#en-port">2017 Snapshot Fixes</a> &nbsp;&middot;&nbsp;
  <a href="#en-install">Installation</a> &nbsp;&middot;&nbsp;
  <a href="#en-controls">Controls</a> &nbsp;&middot;&nbsp;
  <a href="#en-integrity">Integrity</a> &nbsp;&middot;&nbsp;
  <a href="#en-credits">Credits</a> &nbsp;&middot;&nbsp;
  <a href="#espanol"><strong>Ver en Espanol</strong></a>
</p>

<a id="en-overview"></a>
## Overview

**MXS-Remastered-Rodri (v2.7 Win32)** is a **32-bit (`Win32`)** port of [Voaks/MXS-Remastered](https://github.com/Voaks/MXS-Remastered) (`testing` branch `85bc352`, ported with explicit permission from **Voaks**, keeping full credit and 100% free), engineered at the OpenGL call level to run natively on the classic **MX Simulator 2017 Snapshot (`mx-2017-01-08-1331.exe`)**, and enhanced with Rodri Edition extras.

While the upstream project targets modern 64-bit MX Simulator builds using OpenGL 3.x+ shader pipelines, this edition bridges the 2017 fixed-function + `GL_ARB_shader_objects` + `Display List` engine directly into the full modern `GLSL 150` rendering, 3D Garage, Modern Menu, 3D Trick Editor, physics crash ragdoll, weather, shadow-map, custom music player, Best Lap Ghost, and dynamic first-person camera pipeline — without modifying any stock game file or `.saf` archive.

<a id="en-features"></a>
## Key Features (v2.7 Win32)

| Module | Stock MX Simulator 2017 | MXS-Remastered-Rodri (v2.7 Win32) |
| :--- | :--- | :--- |
| **RTX Ray Tracing (BETA)** | Static flat lighting | **Unlocked GPU Ray Tracing (`GRAPHICS > RTX`, OFF by default)** with **async 2017 CPU-to-GPU heightmap bridge (`R32F`)**: smooth analytical berm normals (no sawtooth triangles), tuned atmospheric haze, ray-traced hill shadows, multi-bounce dirt GI (`Bounce light`), glossy plastic/ground `Reflections`, `Realistic dirt`, and `LOW / MEDIUM / HIGH / ULTRA` quality presets |
| **Skate 3 X-Ray Broken Bones** | No crash injury telemetry | **Optional Skate 3 "Hall of Meat" X-Ray HUD (`EXPERIMENTAL > Broken bones (X-Ray)`, OFF by default)**: real-time 12-zone impact tracking (works with Ragdoll **ON or OFF**), animated X-ray skeleton with amber sprains & flashing crimson fractures, live `$` medical bill, peak km/h & G-force, and procedural **Bone crunch sound** slider |
| **3D Garage, Boots & Servers** | Classic 2D menus only | Full **3D Garage** (combined **RIDE** & **DYNO** tabs, **GARAGE > BOOTS** part-by-part colorway customizer for Fox 360 & Tech 10, **Wardrobe** incl. live 2017 bike/helmet/gear capture & `.png.scram`), **Modern Server Browser (`MULTIPLAYER`)** with ping & track links, **3D Track Loading Screen**, and auto-filtering of unsupported `(2018)` bikes on 2017 |
| **Single-Player Track Browser** | Paginated text-only `Choose Track` list | **Server-Browser-style Single-Player Track Browser** over `Choose Track` with instant search, persistent Favorites (`MXS_REMASTERED_tracks.txt`), `ALL / FAVORITES / BEST LAP / SAF PACKS` filters, top-down shaded track photo preview with `INSTALLED` badge, elevation & Best Ghost PB stats, `CLASSIC LIST` fallback, plus a **Live Track Preview Card** on `New Race`, `Time Trial` & `Points Series` |
| **Custom Music Player** | Silent main menu | Drop your own `.mp3` / `.wav` / `.m4a` / `.aac` / `.wma` / `.flac` songs into `MXS_REMASTERED_music\` with top-right **Prev / Mute / Vol - / Vol + / Next** bar (falls back to built-in track when empty) |
| **Best Lap Ghost (Upgraded)** | No lap ghost | Automatic per-track 30 Hz PB recorder (`MXS_REMASTERED_ghosts\`) + **solid shaded 3D holographic motocross bike & rider** + **wide luminous racing-line ribbon** (`GAMEPLAY > RACE`) |
| **Animated Trick Previews** | Text-only descriptions | Hovering any trick in `E > EXPERIMENTAL` displays a **live animated vector bike + rider preview** inside the responsive help card (adapts automatically on small/windowed screens) |
| **3D Trick Editor & Rider** | Stock rider pose only | Official **Interactive 3D Trick Editor**, **My Tricks** (up to 5 custom tricks), **`Kiss of Death / Vertical Stand-Up` trick** (opens with vertical FMX handstand on `ALTERNATE`), **Rider Position Editor**, **Rider steeze** (+ **`Air only`** sub-toggle), **Female rider** + dynamic hair, **Rider size** (`80%-120%`), **Back arch**, **Jersey flow** (+ boosted **`Pants wind flow`**), **Untucked jersey**, **Shifting foot & sound**, **Clutch & brakes**, **Walk when backing up**, **One foot down**, **Goggle tear-off** + dirt, and **blip-free animation stability** |
| **Physics & Damage** | Static plastics & stock falls | **Full `Bike damage` on 2017** (clean shader cleanup preventing invisible/warped parts, plastics, bars, breakable visor, **bent rims, broken shocks & detached rolling wheels**), **`Air tire spin roost`** (mid-air circular tangential dirt/dust/water ring on brake-tap -> clutch-dump / panic rev), **`Moving chain`** (animated chain links), **`Auto leg swag`**, standalone **`Fender flex & slap`**, **`Chain slap`** audio (`SOUNDS`), and **Physics Crash Ragdoll** with custom **`Stand up & grab bike`** toggle (all crash ragdoll options **OFF by default**) |
| **Lighting, Shadows & Weather** | Static track light, no weather | Dynamic time of day (`00:00`–`24:00`), `Natural lighting`, `Stadium lights`, `Headlight`, real-time shadow maps (`2048`/`4096`/`8192`), smooth berm shading, AO, `Tilled dirt`, `Realistic dirt`, `Rain` + puddles, smooth `Snow`, and `Autumn` with steep-berm leaf slope fix |
| **HUD, Radar & Replays** | Stock HUD only | `LapTimer`, `Speedometer`, `Standings` (TV skins & popups), `Radar`, **live 3D `Dab indicator`** (syncs sitting/standing posture directly from rider skeleton), **2017 `Track map numbers`**, `GamerTags`, `RacingFlags`, **FPS Counter**, and **2017 `Replay controls`** (works on saved demos even with Record Demo OFF, timeline, free cam keyframes, green screen, GoPro mounts, 3rd-person lock, panning & wheel blur) |
| **Live Overlay & Presets** | Manual config editing | **Full Bilingual Menu (`ENGLISH` / `ESPAÑOL` with real `Ñ`/accents + 100% translated hover tooltips)** via <kbd>E</kbd>, 1-click **Quick Graphics Presets** (`LOW / MEDIUM / HIGH / ULTRA`), 5 switchable presets, shareable preset codes, and `Export Logs` |

<a id="en-music-ghost"></a>
## Custom Music Folder & Best Lap Ghost

- **Custom Menu Music (`MXS_REMASTERED_music\`):** On first launch, the mod automatically creates a folder called `MXS_REMASTERED_music\` next to `mx-2017-01-08-1331.exe` (with a `LEEME_MUSICA.txt` guide). Drop any `.mp3`, `.wav`, `.m4a`, `.aac`, `.wma`, or `.flac` files inside — they are decoded natively via Windows Media Foundation, shuffled automatically, and controlled from the top-right menu bar (`<` `MUTE/VOL` `-` `+` `>`). No copyrighted tracks are bundled.
- **Best Lap Ghost (`MXS_REMASTERED_ghosts\`):** Enable `Best lap ghost` (and optional `Ghost racing line`) under `E > GAMEPLAY > RACE`. Complete one clean lap on any track and your personal best is saved automatically to `MXS_REMASTERED_ghosts\<track>.ghost` and replayed as a translucent cyan 3D ghost that smoothly fades if you ride right through it.

<a id="en-architecture"></a>
## Proxy Architecture

`opengl32.dll` acts as a transparent proxy in front of the system library (`SysWOW64\opengl32.dll`). It hooks only the required rendering boundaries of the 2017 pipeline and forwards all 368 OpenGL exports directly with minimal overhead.

```mermaid
flowchart LR
    A["mx-2017-01-08-1331.exe<br/>(Win32 / OpenGL 1.x + ARB)"] --> B["opengl32.dll Proxy<br/>(368 exports / Win32)"]
    B --> C["Camera, Garage & UI Bridge<br/>glDepthFunc / DisplayLists / 2D Menu Capture"]
    B --> D["ARB & GLSL 1.10 Shader Bridge<br/>u_mx_mud / u_mx_wet / u_mx_flq / u_mx_fnd / u_mx_vlo"]
    C --> E["3D Garage, Modern Menu & 3D Loading Screen<br/>+ Custom WMF Music Player"]
    C --> F["First-Person Camera & 3D Trick/Ragdoll Engine"]
    D --> G["PostFX GLSL 150<br/>Shadows, Weather, Autumn Fix, Ghost & Ruts"]
    E --> H["Final Frame Output + Bilingual Overlay"]
    F --> G
    G --> H
```

<a id="en-port"></a>
## 2017 Snapshot Compatibility Fixes

<details>
<summary><strong>View technical breakdown of all 2017 Snapshot adaptations (click to expand)</strong></summary>

<br />

1. **Native `Win32` (`x86`) build:** 32-bit indirect jump stubs (`368` exports) built with Zig targeting `x86-windows-gnu`, compatible with `mx-2017-01-08-1331.exe`.
2. **2017 3D Garage & Wardrobe DisplayList capture (`CompiledListFullMesh`):** captures full positions, normals, UVs, tangents, bone weights/indices, and indices from 2017 compiled DisplayLists (including `.png.scram` encrypted textures via live unit-0 diffuse fallback) so bikes, wheels, helmets, and gear appear cleanly in the 3D Garage and thumbnails.
3. **Fork lower & front brake disc guard alignment + 2017 bike filter:** aligns `from_files.cpp` wheel/fork anchors and scans the running `mx-2017` PE binary (`bikes::Available`) to filter out unsupported `(2018)` bikes automatically.
4. **2017 Rigid Shader Bridge (`kRigidFlexVisor2017`):** injects `Fender flex & slap` and `Breakable helmet visor` (`visor.h` + `DisplayList` mesh reading) directly into 2017 rigid `GLSL 1.10` vertex shaders with zero extra varyings.
5. **2017 Skinned Rider Shader Bridge (`GLSL 1.10` 32-varying-float cap):** packs `Jersey flow`, `Pants wind flow` (`u_mx_flq.z`), `Untucked jersey` with thigh collision, `u_mx_look`, `u_mx_mud`, `u_mx_wet`, and `u_mx_snow` via lazy `GL_ARB_shader_objects` resolvers.
6. **Deterministic terrain/HUD boundary detection (`glDepthFunc` `GL_ALWAYS` -> `GL_LEQUAL` -> `GL_ALWAYS`), scaled skybox leveling (`2886.75x`), `float32` large-coordinate tolerance (`> 2048 ft`), outdoor `skyring` guard, and `program 0` stray texture unit guard.**
7. **Autumn leaves steep-berm fix (`slopeKeep`):** smoothly fades planar XZ ground leaves on steep berm faces (`smoothstep(0.50, 0.80, dot(nb, u_up))`) so leaves never stretch vertically.
8. **Automated verification (5/5 test suites, 0 failures):** `test_v24_features` (8/8 checks: Ghost save/load/interpolate/trail, 2017 visor peak detection, GLSL 1.10 rigid fender/visor + GLSL 1.50 autumn shader compile), `test_2017_compat` (20/20), `test_jersey_2017`, `test_untuck_2017` (`glGetError=0x0`), and `test_visual_all` (14/14 real `mx-2017-01-08-1331.exe` shaders).

</details>

<a id="en-install"></a>
## Installation

All files required by the game are isolated inside `Instalar/` (or download the ready-to-extract `MXS-Remastered-Rodri-Win32.zip` from **Releases**).

```text
MXS-Remastered-Rodri/
├── Instalar/                           <-- Copy into your MX Simulator folder
│   ├── opengl32.dll
│   ├── MXS_REMASTERED.ini
│   ├── MXS_REMASTERED_patch_notes.txt
│   └── MXS_REMASTERED_sounds/          (optional engine sound packs)
├── .github/                            <-- README visual assets (do not copy)
├── LICENSE
└── README.md
```

### Step-by-Step Setup

1. Download **`MXS-Remastered-Rodri-Win32.zip`** from the [Releases](https://github.com/RodriA45/MXS-Remastered-Rodri/releases) page (or copy the contents of `Instalar/`).
2. Close **MX Simulator** completely if it is running.
3. Extract `opengl32.dll`, `MXS_REMASTERED.ini`, and `MXS_REMASTERED_patch_notes.txt` directly into your MX Simulator folder (next to `mx-2017-01-08-1331.exe`).
4. Launch the game normally from `mx-2017-01-08-1331.exe`.
5. Press <kbd>E</kbd> anytime to open the **MXS Remastered** menu:
   - Pick **LOW / MEDIUM / HIGH / ULTRA** in **GRAPHICS** for instant tuning.
   - Switch between **ENGLISH / ESPAÑOL** in **OTHER > Menu language** (all labels & hover tooltips translated).
   - Hover tricks in **EXPERIMENTAL** to watch their live animated previews.
   - Enable **Best lap ghost** in **GAMEPLAY > RACE**.
   - Drop your favorite `.mp3` / `.wav` songs in `MXS_REMASTERED_music\` for custom garage music!
   - Click **SAVE** to keep your changes.

> **First-ride tip:** ride once in 3rd person for a few seconds so the mod calibrates your wheels and captures your live bike, gear, and helmet models for the **3D Garage** stand!

### Uninstallation

Delete `opengl32.dll` and any `MXS_REMASTERED*` files/folders from your MX Simulator directory to restore the stock game completely. No original game files are ever modified.

<a id="en-controls"></a>
## In-Game Controls

| Key | Action |
| :--- | :--- |
| <kbd>E</kbd> | Open or close the live settings overlay |
| <kbd>F7</kbd> | Toggle shaders on/off live (instant before/after comparison) |
| <kbd>F8</kbd> | Toggle first-person camera mod on/off |
| <kbd>F9</kbd> | Reload `MXS_REMASTERED.ini` without restarting |
| <kbd>F10</kbd> | Dump one frame diagnostic log to `MXS_REMASTERED.log` |
| <kbd>F11</kbd> | Record camera telemetry trace (`MXS_REMASTERED_trace.csv`) |

<a id="en-integrity"></a>
## Integrity & Verification

Verify that `opengl32.dll` matches the official v2.7 Win32 release hash before running:

```powershell
Get-FileHash -Algorithm SHA256 .\Instalar\opengl32.dll
```

| File | Architecture | SHA-256 |
| :--- | :--- | :--- |
| `Instalar/opengl32.dll` | `Win32 (x86)` | `24C2BDE7E987B4CBCDA2C2DEB37F8EA70AABD22E21C5EBAAAD56B506BF3F95C2` |
| `MXS-Remastered-Rodri-Win32.zip` | `Win32 (x86)` | `F56A384A094C65BB8FD8324917B991748AA7AB4D5D31BF96455FBCB5F413FDAB` |

<a id="en-credits"></a>
## Credits & License

- **Original project & creator:** [Voaks/MXS-Remastered](https://github.com/Voaks/MXS-Remastered) by **Voaks**. This Win32 / 2017 Snapshot port was built with **explicit permission from Voaks**, with full credit to the original author, distributed 100% free (compiled binaries only — upstream source code is not redistributed here).
- **32-bit port, 2017 Snapshot compatibility engineering, custom music player, Best Lap Ghost, animated trick previews, bilingual menu, presets, and packaging:** **[Rodri (RodriA45)](https://github.com/RodriA45)**.

---

<a id="espanol"></a>

# Espanol

<p align="center">
  <a href="#es-resumen">Resumen</a> &nbsp;&middot;&nbsp;
  <a href="#es-caracteristicas">Caracteristicas</a> &nbsp;&middot;&nbsp;
  <a href="#es-musica-fantasma">Musica y Fantasma</a> &nbsp;&middot;&nbsp;
  <a href="#es-instalacion">Instalacion</a> &nbsp;&middot;&nbsp;
  <a href="#es-controles">Controles</a> &nbsp;&middot;&nbsp;
  <a href="#es-integridad">Integridad</a> &nbsp;&middot;&nbsp;
  <a href="#es-creditos">Creditos</a> &nbsp;&middot;&nbsp;
  <a href="#english"><strong>Back to English</strong></a>
</p>

<a id="es-resumen"></a>
## Resumen

**MXS-Remastered-Rodri (v2.7 Win32)** es el port compilado en **32 bits (`Win32`)** de [Voaks/MXS-Remastered](https://github.com/Voaks/MXS-Remastered) (rama `testing` `85bc352`, porteado con permiso explicito de **Voaks**, manteniendo todos los creditos y 100% gratis), adaptado a nivel de llamadas OpenGL para correr de forma nativa en **MX Simulator 2017 Snapshot (`mx-2017-01-08-1331.exe`)** y ampliado con funciones exclusivas de la Rodri Edition.

Conecta el motor clasico de 2017 (`OpenGL 1.x` + `GL_ARB_shader_objects` + `Display Lists`) con todo el pipeline moderno `GLSL 150`: **Garaje 3D**, **Menu Moderno**, **DYNO**, **Editor de Trucos 3D**, **Pantalla de Carga 3D**, **Reproductor de Musica Propia**, **Fantasma de Mejor Vuelta**, **Vistas Previas Animadas de Trucos**, **Fisica Experimental** y **Menu Bilingue (Espanol / Ingles)**, sin modificar ningun archivo original del juego.

<a id="es-caracteristicas"></a>
## Novedades y Caracteristicas (v2.7 Win32)

| Modulo | MX Simulator 2017 Original | MXS-Remastered-Rodri (v2.7 Win32) |
| :--- | :--- | :--- |
| **Ray Tracing RTX (BETA)** | Iluminacion plana fija | **Motor RTX desbloqueado (`GRAFICOS > Ray Tracing (RTX)`, desactivado por defecto)** con **puente asincrono de heightmap 2017 a GPU (`R32F`)**: normales suaves en peraltes (sin serrucho), neblina atmosférica calibrada, sombras de colinas por trazado de rayos, luz de rebote (`GI`), reflejos en plasticos/tierra, tierra realista y calidades `LOW / MEDIUM / HIGH / ULTRA` |
| **Huesos Rotos Rayos X tipo Skate 3** | Sin indicador de impactos | **HUD opcional de Rayos X tipo Skate 3 (`EXPERIMENTAL > Huesos rotos (Rayos X)`, desactivado por defecto)**: detecta impactos reales en 12 zonas (funciona con Ragdoll **activado o desactivado**), esqueleto animado con esguinces ambar y fracturas en rojo parpadeante, factura medica `$`, km/h y fuerzas G pico, mas **Sonido de fracturas** regulable |
| **Garaje 3D, Botas y Servidores** | Menus 2D clasicos | **Garaje 3D** completo (pestanas **RIDE** y **DYNO** combinadas, personalizador de colores de botas **`GARAGE > BOOTS`** para Fox 360 y Tech 10, **Wardrobe** con captura en vivo 2017 de moto/casco/ropa y `.png.scram`), **Explorador de Servidores moderno (`MULTIPLAYER`)**, **Pantalla de Carga 3D** y filtro automatico de motos `(2018)` |
| **Explorador de Pistas Un Jugador** | Lista paginada solo texto (`Choose Track`) | **Tabla moderna identica a Servidores** para elegir pistas en un jugador (`Choose Track`): buscador instantaneo, Favoritas guardadas (`MXS_REMASTERED_tracks.txt`), filtros `ALL / FAVORITES / BEST LAP / SAF PACKS`, **foto aerea de cada pista** con insignia `INSTALLED`, elevacion, record de Fantasma, boton `CLASSIC LIST` y **tarjeta de vista previa en vivo** en `New Race`, `Time Trial` y `Points Series` |
| **Reproductor de Musica** | Menu sin musica | Carpeta automatica `MXS_REMASTERED_music\` para tus propios `.mp3` / `.wav` / `.m4a` / `.aac` / `.wma` / `.flac` con barra superior (`Anterior / Mute / Vol - / Vol + / Siguiente` + titulo) |
| **Modo Fantasma (Mejorado)** | Sin fantasma de vuelta | **Fantasma de mejor vuelta (`Best lap ghost`)** automatico por pista (`MXS_REMASTERED_ghosts\`) con **moto y piloto 3D holograficos solidos sombreados** + **cinta luminosa ancha de trayectoria (`Linea del fantasma`)** |
| **Vistas Previas de Trucos** | Solo texto | Al pasar el cursor por cualquier truco en `E > EXPERIMENTAL` se muestra una **mini-animacion vectorial en vivo** de la moto y el piloto (adaptable automaticamente a ventanas chicas) |
| **Editor de Trucos 3D y Piloto** | Pose estatica original | **Editor de Trucos 3D interactivo**, **Mis Trucos** (hasta 5 trucos propios), **truco `Kiss of Death / Stand-Up Vertical`** (arranca con vertical FMX en `ALTERNATE`), **Editor de Posicion del Piloto**, **Steeze** (+ sub-opcion **`Solo en el aire`**), **Piloto mujer** con pelo dinamico, **Tamano del piloto**, **Arco de espalda**, **Camiseta al viento** (+ **`Pantalon al viento`** reforzado), **Camiseta por fuera**, **Pie al pasar cambios**, **Embrague y frenos**, **Caminar en reversa**, **Un pie abajo al frenar**, **Tear-off** y **proteccion anti-tirones de animacion** |
| **Fisica, Danos y Caidas** | Plasticos rigidos y caidas stock | **`Bike damage` completo en 2017** (limpieza de shader evitando motos invisibles o piezas deformadas, plasticos, manillar, visera rompible, **llantas dobladas, amortiguadores rotos y ruedas que se salen**), **`Roost circular en el aire`** (anillo tangencial de tierra/polvo/agua al hacer brake tap -> clutch dump / panic rev en saltos), **`Cadena animada`** (`Moving chain`), **`Leg swag automatico`**, **`Flexion de guardabarros`** independiente, sonido **`Golpe de cadena`** (`SONIDOS`) y **Ragdoll fisico en caidas** con interruptor **`Levantarse y buscar moto`** (todo ragdoll **desactivado por defecto**) |
| **Iluminacion, Sombras y Clima** | Luz fija, sin clima | Hora dinamica (`00:00`–`24:00`), `Iluminacion natural`, `Luces de estadio`, `Faro delantero`, sombras en tiempo real (`2048`/`4096`/`8192`), suavizado de peraltes, AO, `Tierra rastrillada`, `Tierra realista`, `Lluvia` con charcos, `Nieve` suavizada y `Otono` con arreglo de hojas estiradas en laderas |
| **HUD, Radar y Repeticiones** | HUD basico | `Cronometro`, `Velocimetro`, `Tabla de posiciones`, `Radar de proximidad`, **Indicador sentado/parado sincronizado con el esqueleto 3D**, **`Numeros en minimapa` en 2017**, `Nombres`, `Banderas`, **Contador de FPS**, y **`Controles de repeticion` 2017** (activos en demos guardados aunque Record Demo este OFF, linea de tiempo, camara libre, GoPro, bloqueo 3ra persona, desenfoque de paneo y ruedas) |
| **Menu Bilingue y Presets** | Edicion manual de archivos | Menu completo en **ESPAÑOL / ENGLISH** (`OTROS > Idioma del menú`) con **`Ñ`/tildes reales y 100% de las explicaciones laterales traducidas**, **Presets rapidos de graficos** en 1 clic (`BAJO / MEDIO / ALTO / ULTRA`), 5 presets guardables, codigos compartibles y `Exportar Logs` |

<a id="es-musica-fantasma"></a>
## Como usar la Musica Propia y el Modo Fantasma

- **Musica Propia (`MXS_REMASTERED_music\`):** Al iniciar el juego se crea automaticamente la carpeta `MXS_REMASTERED_music\` junto a `mx-2017-01-08-1331.exe` (con el archivo `LEEME_MUSICA.txt`). Pega adentro tus canciones favoritas de rock nacional, rock en ingles o lo que quieras en formato `.mp3`, `.wav`, `.m4a`, `.aac`, `.wma` o `.flac`. Se reproducen en orden aleatorio y podes pausar/mutear, subir/bajar volumen o cambiar de tema desde la barra superior derecha del menu. *(No se incluyen canciones con derechos de autor en el repositorio).*
- **Fantasma de Mejor Vuelta (`MXS_REMASTERED_ghosts\`):** Activa `Fantasma de mejor vuelta` en `E > JUGABILIDAD > CARRERA`. Al completar una vuelta limpia en cualquier pista, tu mejor vuelta se guarda sola en `MXS_REMASTERED_ghosts\` y aparece como un fantasma 3D translucido con su linea de trayectoria para que compitas contra tu propio record.

<a id="es-instalacion"></a>
## Instalacion

1. Descarga **`MXS-Remastered-Rodri-Win32.zip`** desde la seccion [Releases](https://github.com/RodriA45/MXS-Remastered-Rodri/releases) (o copia el contenido de `Instalar/`).
2. Cerra completamente **MX Simulator**.
3. Copia `opengl32.dll`, `MXS_REMASTERED.ini` y `MXS_REMASTERED_patch_notes.txt` directamente en la carpeta donde esta `mx-2017-01-08-1331.exe`.
4. Inicia el juego normalmente desde `mx-2017-01-08-1331.exe`.
5. Presiona <kbd>E</kbd> para abrir el menu de **MXS Remastered**:
   - Cambia el idioma a **ESPAÑOL** en **OTROS > Menu language** (todos los nombres y explicaciones al pasar el mouse están traducidos).
   - Elegi un preset rapido (**BAJO / MEDIO / ALTO / ULTRA**) en **GRAFICOS**.
   - Pasa el mouse por los trucos en **EXPERIMENTAL** para ver la animacion en vivo.
   - Presiona **GUARDAR** para conservar tu configuracion.

> **Tip del primer arranque:** da una vuelta corta en tercera persona para que el mod calibre tus ruedas y capture tu moto, casco y equipo reales para mostrarlos en el **Garaje 3D**.

### Desinstalacion

Elimina `opengl32.dll` y los archivos/carpetas `MXS_REMASTERED*` de tu carpeta de MX Simulator para dejar el juego 100% original.

<a id="es-controles"></a>
## Controles en Juego

| Tecla | Accion |
| :--- | :--- |
| <kbd>E</kbd> | Abrir o cerrar el menu de configuracion en tiempo real |
| <kbd>F7</kbd> | Activar o desactivar shaders en vivo (comparacion instantanea) |
| <kbd>F8</kbd> | Activar o desactivar el mod de camara en primera persona |
| <kbd>F9</kbd> | Recargar `MXS_REMASTERED.ini` sin reiniciar el juego |
| <kbd>F10</kbd> | Volcar diagnostico de un frame en `MXS_REMASTERED.log` |
| <kbd>F11</kbd> | Grabar traza de telemetria de camara (`MXS_REMASTERED_trace.csv`) |

<a id="es-integridad"></a>
## Integridad y Firma

```powershell
Get-FileHash -Algorithm SHA256 .\Instalar\opengl32.dll
```

| Archivo | Arquitectura | SHA-256 |
| :--- | :--- | :--- |
| `Instalar/opengl32.dll` | `Win32 (x86)` | `24C2BDE7E987B4CBCDA2C2DEB37F8EA70AABD22E21C5EBAAAD56B506BF3F95C2` |
| `MXS-Remastered-Rodri-Win32.zip` | `Win32 (x86)` | `F56A384A094C65BB8FD8324917B991748AA7AB4D5D31BF96455FBCB5F413FDAB` |

<a id="es-creditos"></a>
## Creditos y Licencia

- **Proyecto original y creador:** [Voaks/MXS-Remastered](https://github.com/Voaks/MXS-Remastered) por **Voaks**. Este port para Win32 / Snapshot 2017 se realizo con **permiso explicito de Voaks**, otorgando todos los creditos al autor original y manteniendolo 100% gratuito (solo binarios compilados en `Instalar/`, sin redistribuir codigo fuente cerrado).
- **Portabilidad 32-bit, ingenieria de compatibilidad Snapshot 2017, reproductor de musica propia, fantasma de mejor vuelta, vistas previas animadas, menu bilingue, presets y empaquetado:** **[Rodri (RodriA45)](https://github.com/RodriA45)**.

<div align="right">
  <sub>MXS-Remastered-Rodri v2.7 Win32 &mdash; Adapted &amp; signed by <a href="https://github.com/RodriA45"><strong>RodriA45</strong></a></sub>
</div>
