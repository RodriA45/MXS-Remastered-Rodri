<div align="center">

<img src="./.github/banner.svg" alt="MXS-Remastered-Rodri Banner" width="100%" />

<br />
<br />

![Architecture](https://img.shields.io/badge/Architecture-Win32%20(x86)-111827?style=for-the-badge&labelColor=e11d48)
![Target](https://img.shields.io/badge/Target-MX%20Simulator%202017%20Snapshot-111827?style=for-the-badge&labelColor=1f2937)
![Pipeline](https://img.shields.io/badge/Pipeline-OpenGL%201.x%20%E2%86%92%20GLSL%20150-111827?style=for-the-badge&labelColor=1f2937)
![Base](https://img.shields.io/badge/Base-Voaks%2FMXS--Remastered%20testing%20(b095896)-111827?style=for-the-badge&labelColor=1f2937)
![Release](https://img.shields.io/badge/Version-v2.9.16%20Win32-111827?style=for-the-badge&labelColor=e11d48)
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
      <img src="./.github/v29_garage_home.jpg" alt="3D Garage & Modern Menu running live on MX Simulator 2017 Snapshot" width="100%" /><br />
      <sub><strong>3D Garage &amp; Modern Menu</strong> running live on <code>mx-2017-01-08-1331</code></sub>
    </td>
    <td align="center" width="50%">
      <img src="./.github/v29_garage_wardrobe.jpg" alt="3D Wardrobe & Gear Selector in Garage" width="100%" /><br />
      <sub><strong>3D Wardrobe</strong> — bikes, graphics, wheels, gear, boots &amp; helmets</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="./.github/v29_trick_preview.jpg" alt="Live Animated Kiss of Death Trick Preview in Experimental Tab" width="100%" /><br />
      <sub><strong>Live Animated Trick Previews</strong> on hover (<code>Kiss of Death</code>, bilingual EN / ES)</sub>
    </td>
    <td align="center" width="50%">
      <img src="./.github/v29_menu_spanish_presets.jpg" alt="100% Spanish Menu with real accents, Quick Graphics Presets and OpenGL RT" width="100%" /><br />
      <sub><strong>100% Bilingual Menu (EN / ES)</strong>, <strong>Quick Graphics Presets</strong> &amp; <strong>OpenGL RT</strong></sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="./.github/v29_track_browser.jpg" alt="Server-Browser-style Single-Player Track Browser in Spanish with top-down track photo" width="100%" /><br />
      <sub><strong>Single-Player Track Browser</strong> — search, favorites, PB ghosts &amp; live track photos</sub>
    </td>
    <td align="center" width="50%">
      <img src="./.github/v29_rtx_xray_bones.jpg" alt="Official 3D Hall of Meat X-Ray Broken Bones HUD and v2.9.16 Win32 Rodri Edition" width="100%" /><br />
      <sub><strong>Official 3D Hall of Meat X-Ray HUD</strong> &amp; <strong>v2.9.16 Win32</strong> Natural Lighting</sub>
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

**MXS-Remastered-Rodri (v2.9.16 Win32)** is a **32-bit (`Win32`)** port of [Voaks/MXS-Remastered](https://github.com/Voaks/MXS-Remastered) (`testing` branch `b095896`, ported with explicit permission from **Voaks**, keeping full credit and 100% free), engineered at the OpenGL call level to run natively on the classic **MX Simulator 2017 Snapshot (`mx-2017-01-08-1331.exe`)**, and enhanced with Rodri Edition extras.

While the upstream project targets modern 64-bit MX Simulator builds using OpenGL 3.x+ shader pipelines, this edition bridges the 2017 fixed-function + `GL_ARB_shader_objects` + `Display List` engine directly into the full modern `GLSL 150` rendering, 3D Garage, Modern Menu, 3D Trick Editor, physics crash ragdoll, official Hall of Meat 3D X-Ray, weather, shadow-map, custom music player, Best Lap Ghost, and dynamic first-person camera pipeline — without modifying any stock game file or `.saf` archive.

<a id="en-features"></a>
## Key Features (v2.9.16 Win32)

| Module | Stock MX Simulator 2017 | MXS-Remastered-Rodri (v2.9.16 Win32) |
| :--- | :--- | :--- |
| **Ray Tracing (OpenGL RT 32-bit — Optional)** | Static flat lighting | **32-bit OpenGL Ray Tracing (`GRAPHICS > RAY TRACING`, OFF by default)** built with 2017 async heightmap (`rt::WorldHeights`), `LOW / MEDIUM / HIGH / ULTRA`, 6 camera looks (`NATURAL / CAMERA / FILM / PUNCHY / VIVID / SOFT`), `Bounced light`, `Reflections`, `Dirt relief`, `Light in the air`, `Cloud shade`, and `Ray tracing on / off` hotkey |
| **Official Hall of Meat X-Ray (NEW)** | No crash injury telemetry | **Voaks's Official 3D X-Ray Broken Bones Counter (`EXPERIMENTAL > Broken bones counter` + `Bone crack sound`)**: real 3D skeleton injury tracking, sampled bone crack audio, draggable/resizable HUD card, hospital bill, crash verdict, and persistent worst-crash records |
| **3D Garage, Boots & Recursive `.saf`** | Classic 2D menus only | Full **3D Garage** (auto bike wheel leveling, combined **RIDE** & **DYNO**, **GARAGE > BOOTS** colorway customizer for Fox 360 & Tech 10, **Wardrobe** incl. live 2017 capture & `.png.scram`), **Recursive `.saf` subfolder scanner (`game_packs`)**, **Modern Server Browser (`MULTIPLAYER`)**, **3D Track Loading Screen**, and auto-filtering of `(2018)` bikes on 2017 |
| **Single-Player Track Browser** | Paginated text-only `Choose Track` list | **Server-Browser-style Single-Player Track Browser** over `Choose Track` with instant search, persistent Favorites (`MXS_REMASTERED_tracks.txt`), `ALL / FAVORITES / BEST LAP / SAF PACKS` filters, top-down shaded track photo preview with `INSTALLED` badge, elevation & Best Ghost PB stats, `CLASSIC LIST` fallback, plus a **Live Track Preview Card** on `New Race`, `Time Trial` & `Points Series` |
| **Custom Music Player** | Silent main menu | Drop your own `.mp3` / `.wav` / `.m4a` / `.aac` / `.wma` / `.flac` songs into `MXS_REMASTERED_music\` with top-right **Prev / Mute / Vol - / Vol + / Next** bar (falls back to built-in track when empty) |
| **Best Lap Ghost (Real 3D Skinned)** | No lap ghost | Automatic per-track 30 Hz PB recorder (`MXS_REMASTERED_ghosts\`) rendering your **real live 3D bike, spinning wheels, rider & helmet with your actual skins**, smoothly fading from `90%` down to **0% invisible as you get close (`7.5 m -> 2.2 m`)**, plus a **wide luminous racing-line ribbon** (`GAMEPLAY > RACE`) and **Ghost Camera Shield** (native translucent ghosts never hijack `CrashCamera`) |
| **Animated Previews, 1P Tricks & Whip Lock** | Text-only descriptions | Hovering any trick in `E > EXPERIMENTAL` displays a **live animated vector bike + rider preview** + **2017-calibrated `First-person tricks` (`BETA`)** (live arm reveal, skybox-locked rotation & framing for Superman, Heel Clicker, Seat Grab, Taunt, Nac-Nac & Kiss of Death) + smooth **`Whip Lock`** (no `KeepFrontInView` conflict) and reliable **3rd-person `Hill tilt`** |
| **3D Trick Editor, Whip Look & Pro Leg Swag** | Stock rider pose only | Official **Interactive 3D Trick Editor**, **My Tricks** (5 slots), redesigned **`Kiss of Death` & vertical `Stand-Up`**, **2017 Trick Neck Bend (`u_mx_nck`)** (zero detached neck in Seat Grab/Taunt/Look Back), smooth **`Whip landing look`** (4 Hz damped yaw & anatomical limits), **trick helmet shield**, **`Auto leg swag: PRO WHIP`** (Roczen/Deegan counter-balance swap) + **`Leg swag side` (`AUTO / LEFT / RIGHT`)**, **Rider Position Editor**, **Rider steeze** (+ **`Air only`**), **Female rider**, **Jersey & pants flow**, **Untucked jersey**, **Shifting foot**, **Clutch & brakes**, **Walk back**, **One foot down** (gate IK fix), **Goggle tear-off** |
| **Physics, Damage, Roost & Ragdoll** | Static plastics & stock falls | **Full `Bike damage` on 2017 (`WHOLE RACE / TILL BACK ON / ALWAYS BROKEN`)** with **exact 3-mesh `fork_upper` island split** (clean front fender/number plate break with zero 1st-person polygon shards), **exact 2-mesh helmet visor split** (entire visor flies off leaving a 100% solid helmet), **flying 3D plastic debris**, **instant `Repair bike` controller button & keyboard key**, **Official `Brake tap roost`** (360° tire ring), **Realistic `Water spray`**, **`Moving chain`**, realistic tuned **`Fender flex & slap`**, **`Chain slap`** audio, **zero Lap-1 micro-stutter**, and **Crash Ragdoll** with **`Stand up & grab bike`**, **anti-catapult caps**, and **double-layer anti-void floor** |
| **Lighting, Shadows & Weather** | Static track light, no weather | Dynamic time of day (`00:00`–`24:00`), `Natural lighting`, `Stadium lights`, `Headlight`, real-time shadow maps (`2048`/`4096`/`8192`), smooth berm shading, **zero-flicker water ponds** (`ftransform()` depth invariance + shadow-acne fix), AO, `Tilled dirt`, `Realistic dirt`, `Rain` + puddles + water sheets, smooth `Snow`, and `Autumn` with steep-berm leaf slope fix |
| **HUD, Camera, Radar & Replays** | Stock HUD only | **2017 `glFrustum` 1st-person FOV & adaptive `KeepFrontInView` zoom**, **live transparent in-race `Graphics/Sound Setup`** (preview camera sliders over the live track!), `LapTimer`, `Speedometer`, `Standings` (TV skins & popups), `Radar`, **calibrated live 3D `Dab indicator`** (1st & 3rd person + corner-dab immunity), **2017 `Track map numbers`**, `GamerTags`, `RacingFlags`, **FPS Counter**, and **fully working 2017/Spanish `Replay controls`** (`VK_PAUSE` scancode `0x45`, US ANSI key fix, **`EXIT` / `SALIR`** button, timeline, free cam keyframes, green screen, GoPro mounts, 3rd-person lock, panning & wheel blur) |
| **100% Bilingual UI & Presets** | Manual config editing | **100% Full Spanish / English UI (`OTHER > Menu language`)** covering **every screen** (Settings overlay, **3D Garage & Boots Customizer**, **Modern Menu / Ride / Dyno**, **Track & Server Browsers**, **Hall of Meat**, **3D Loading Screen**, **Trick & Position Editors**, **Replay Bar**, and **HUD**) with real `Ñ`/accents + 1-click **Quick Graphics Presets** (`LOW / MEDIUM / HIGH / ULTRA`), 5 switchable presets, shareable codes, and `Export Logs` |

<a id="en-music-ghost"></a>
## Custom Music Folder & Best Lap Ghost

- **Custom Menu Music (`MXS_REMASTERED_music\`):** On first launch, the mod automatically creates a folder called `MXS_REMASTERED_music\` next to `mx-2017-01-08-1331.exe` (with a `LEEME_MUSICA.txt` guide). Drop any `.mp3`, `.wav`, `.m4a`, `.aac`, `.wma`, or `.flac` files inside — they are decoded natively via Windows Media Foundation, shuffled automatically, and controlled from the top-right menu bar (`<` `MUTE/VOL` `-` `+` `>`). No copyrighted tracks are bundled.
- **Best Lap Ghost (`MXS_REMASTERED_ghosts\`):** Enable `Best lap ghost` (and optional `Ghost racing line`) under `E > GAMEPLAY > RACE`. Complete one clean lap on any track and your personal best is saved automatically to `MXS_REMASTERED_ghosts\<track>.ghost` and replayed as your **real 3D bike, spinning wheels, rider & helmet with your actual skins**, smoothly fading from `90%` to `0%` invisible whenever you ride close (`7.5 m -> 2.2 m`) so it never blocks your vision.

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
8. **v2.9 2017 Snapshot Engine Breakthroughs:** exact 2-mesh helmet visor & 3-mesh `fork_upper` (`baseList` / `plateList` / `fenderList`) `DisplayList` splitting (`BuildSplitDisplayList()`), fragment-shader `mx_dcut` discard across diffuse + `envmat` gloss (`prog=12`), bit-identical `ftransform()` depth invariance for zero-flicker water ponds, `u_mx_nck` trick neck bend in GLSL 1.10, `Hook_glFrustum` true 2017 FOV + adaptive zoom, `VK_PAUSE` AT scancode `0x45` + regional Spanish keyboard OEM mapping for Replay Controls, and verified **115 FPS** median on RTX 4050 (`0` shader errors, `0` missing uniforms).

</details>

<a id="en-install"></a>
## Installation

All files required by the game are isolated inside `Instalar/` (or download the ready-to-extract `MXS-Remastered-Rodri-v2.9-win32.zip` from **Releases**).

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

1. Download **`MXS-Remastered-Rodri-v2.9-win32.zip`** from the [Releases](https://github.com/RodriA45/MXS-Remastered-Rodri/releases) page (or copy the contents of `Instalar/`).
2. Close **MX Simulator** completely if it is running.
3. Extract `opengl32.dll`, `MXS_REMASTERED.ini`, and `MXS_REMASTERED_patch_notes.txt` directly into your MX Simulator folder (next to `mx-2017-01-08-1331.exe`).
4. Launch the game normally from `mx-2017-01-08-1331.exe`.
5. Press <kbd>E</kbd> anytime to open the **MXS Remastered** menu:
   - Pick **LOW / MEDIUM / HIGH / ULTRA** in **GRAPHICS** for instant tuning.
   - Switch between **ENGLISH / ESPAÑOL** in **OTHER > Menu language** (100% full Spanish translation across the entire UI: Settings, Garage, Boots Customizer, Modern Menu, Track/Server Browsers, Trick Editor, Hall of Meat, Loading Screen & HUD).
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

Verify that `opengl32.dll` matches the official v2.9.16 Win32 release hash before running:

```powershell
Get-FileHash -Algorithm SHA256 .\Instalar\opengl32.dll
```

| File | Architecture | SHA-256 |
| :--- | :--- | :--- |
| `Instalar/opengl32.dll` | `Win32 (x86)` | `D779914E5A41FE686EC006D7850D46E2C4189D9AD903430028099984674EBEBC` |
| `MXS-Remastered-Rodri-v2.9-win32.zip` | `Win32 (x86)` | `1556738CD21AFC94E18DB27749870E93291B2798E7BD37CA4871495D2493A78B` |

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

**MXS-Remastered-Rodri (v2.9.16 Win32)** es el port compilado en **32 bits (`Win32`)** de [Voaks/MXS-Remastered](https://github.com/Voaks/MXS-Remastered) (rama `testing` `b095896`, porteado con permiso explicito de **Voaks**, manteniendo todos los creditos y 100% gratis), adaptado a nivel de llamadas OpenGL para correr de forma nativa en **MX Simulator 2017 Snapshot (`mx-2017-01-08-1331.exe`)** y ampliado con funciones exclusivas de la Rodri Edition.

Conecta el motor clasico de 2017 (`OpenGL 1.x` + `GL_ARB_shader_objects` + `Display Lists`) con todo el pipeline moderno `GLSL 150`: **Garaje 3D**, **Menu Moderno**, **DYNO**, **Editor de Trucos 3D**, **Hall of Meat oficial**, **Pantalla de Carga 3D**, **Reproductor de Musica Propia**, **Fantasma de Mejor Vuelta**, **Vistas Previas Animadas de Trucos**, **Fisica Experimental** y **Menu Bilingue (Espanol / Ingles)**, sin modificar ningun archivo original del juego.

<a id="es-caracteristicas"></a>
## Novedades y Caracteristicas (v2.9.16 Win32)

| Modulo | MX Simulator 2017 Original | MXS-Remastered-Rodri (v2.9.16 Win32) |
| :--- | :--- | :--- |
| **Ray Tracing (OpenGL RT 32-bit — Opcional)** | Iluminacion plana fija | **Motor Ray Tracing OpenGL de 32 bits (`GRÁFICOS > RAY TRACING`, apagado por defecto)** con puente de heightmap 2017 (`rt::WorldHeights`), calidades `BAJO / MEDIO / ALTO / ULTRA`, 6 estilos (`NATURAL / CAMERA / FILM / PUNCHY / VIVID / SOFT`), luz de rebote, reflejos, relieve de tierra, luz en el aire y sombra de nubes |
| **Hall of Meat Oficial 3D (NUEVO)** | Sin indicador de impactos | **Contador oficial de huesos rotos de Voaks (`EXPERIMENTAL > Contador de huesos rotos` + `Sonido de fracturas`)**: esqueleto 3D de rayos X real, audio real sampleado de fracturas, tarjeta arrastrable/redimensionable, factura de hospital, veredicto y records guardados |
| **Garaje 3D, Botas y `.saf` Recursivos** | Menus 2D clasicos | **Garaje 3D** completo (nivelado automatico de moto en caballete, pestanas **RIDE** y **DYNO**, **`GARAGE > BOOTS`** para Fox 360 y Tech 10, **Wardrobe** con captura en vivo 2017 y `.png.scram`), **escaneo recursivo de `.saf` en subcarpetas (`game_packs`)**, **Explorador de Servidores moderno**, **Pantalla de Carga 3D** y filtro de motos `(2018)` |
| **Explorador de Pistas Un Jugador** | Lista paginada solo texto (`Choose Track`) | **Tabla moderna identica a Servidores** para elegir pistas en un jugador (`Choose Track`): buscador instantaneo, Favoritas guardadas (`MXS_REMASTERED_tracks.txt`), filtros `ALL / FAVORITES / BEST LAP / SAF PACKS`, **foto aerea de cada pista** con insignia `INSTALLED`, elevacion, record de Fantasma, boton `CLASSIC LIST` y **tarjeta de vista previa en vivo** en `New Race`, `Time Trial` y `Points Series` |
| **Reproductor de Musica** | Menu sin musica | Carpeta automatica `MXS_REMASTERED_music\` para tus propios `.mp3` / `.wav` / `.m4a` / `.aac` / `.wma` / `.flac` con barra superior (`Anterior / Mute / Vol - / Vol + / Siguiente` + titulo) |
| **Modo Fantasma 3D Real + Blindaje** | Sin fantasma de vuelta | **Fantasma de mejor vuelta (`Fantasma de mejor vuelta`)** con **tu moto 3D real, ruedas girando, piloto y casco con tus skins reales**, que se vuelve **transparente hasta 0% invisible al acercarte (`7.5 m -> 2.2 m`)** + **cinta luminosa (`Linea del fantasma`)** + **blindaje de camara con Ghost** |
| **Vistas Previas, 1P Tricks y Whip Lock** | Solo texto | Al pasar el cursor por cualquier truco en `E > EXPERIMENTAL` se muestra una **mini-animacion vectorial en vivo** + **`Trucos en 1ra persona` (`BETA`)** calibrados para 2017 (brazos visibles, cielo sincronizado y encuadre por truco) + **`Bloqueo en whips`** fluido (sin conflicto con `KeepFrontInView`) e **`Inclinacion en subidas`** estable en 3ra persona |
| **Editor 3D, Mirada en Whips y Pro Leg Swag** | Pose estatica original | **Editor de Trucos 3D**, **Mis Trucos** (5 slots), **`Kiss of Death` y `Stand-Up` redisenados**, **cuello articulado en trucos para 2017 (`u_mx_nck`)** (cero cuello salido en Seat Grab / Taunt / Look Back), **`Mirar aterrizaje en whips`** suave (yaw filtrado 4 Hz), **proteccion de casco en trucos**, **`Leg swag automatico: PRO WHIP`** (contrapeso estilo Roczen/Deegan) + **`Lado de Leg swag` (`AUTO / IZQ / DER`)**, **Editor de Posicion**, **Steeze** (+ **`Solo en el aire`**), **Piloto mujer**, **Camiseta y pantalon al viento**, **Camiseta por fuera**, **Pie al pasar cambios**, **Embrague y frenos**, **Caminar en reversa**, **Un pie abajo** (sin pierna levantada en largada) y **Tear-off** |
| **Fisica, Danos, Roost y Ragdoll** | Plasticos rigidos y caidas stock | **`Daños y visera rompible` completo en 2017 (`TODA LA CARRERA / HASTA VOLVER / SIEMPRE ROTA`)** con **corte exacto en 3 mallas de `fork_upper`** (guardabarros y careta vuelan sin poligonos rotos en 1ra persona), **corte exacto en 2 mallas de visera** (vuela entera dejando el casco 100% solido sin hueco), **escombros 3D voladores**, **nuevo `Botón / Tecla reparar moto`** al instante, **`Roost circular (Brake tap)` oficial**, **Spray de agua realista**, **`Cadena animada`**, **`Flexion de guardabarros`** realista y calibrada, **`Golpe de cadena`**, **cero micro-cortes en la primera vuelta** y **Ragdoll** con **`Levantarse y buscar moto`**, **tope anti-catapulta** y **doble piso anti-caida bajo el mapa** |
| **Iluminacion, Sombras y Clima** | Luz fija, sin clima | Hora dinamica (`00:00`–`24:00`), `Iluminacion natural`, `Luces de estadio`, `Faro delantero`, sombras en tiempo real (`2048`/`4096`/`8192`), suavizado de peraltes, **charcos y lagos sin parpadeo** (`ftransform()` + fix de auto-sombra), AO, `Tierra rastrillada`, `Tierra realista`, `Lluvia` con charcos y laminas de agua, `Nieve` suavizada y `Otono` con arreglo en laderas |
| **HUD, Camara, Radar y Repeticiones** | HUD basico | **FOV real en 1ra persona 2017 (`glFrustum`) + zoom adaptativo**, **menu `Gráficos y Sonido` transparente en carrera** (ves la pista y la camara en vivo al mover los sliders!), `Cronometro`, `Velocimetro`, `Tabla de posiciones`, `Radar`, **Indicador sentado/parado 3D calibrado** (1ra y 3ra persona + inmunidad al sacar la pierna en curvas), **`Numeros en minimapa` 2017**, `Nombres`, `Banderas`, **Contador de FPS** y **`Controles de repeticion` 100% funcionales en 2017 y teclados en español** (Pausa, Rebobinar, Adelantar, Velocidad, boton **`SALIR`** directo en la barra, GoPro, bloqueo 3ra persona, desenfoque de paneo y ruedas) |
| **Menu Bilingue 100% Español y Presets** | Edicion manual de archivos | Traduccion **100% completa a ESPAÑOL / ENGLISH** (`OTROS > Idioma del menú`) en **toda la interfaz** (Menu Moderno, **Garaje 3D y Personalizador de Botas**, **Explorador de Pistas y Servidores**, **Hall of Meat / Huesos Rotos**, **Pantalla de Carga 3D**, **Editor de Trucos/Posicion**, **Barra de Repeticion**, **HUD**, etiquetas y explicaciones laterales) con **`Ñ` y tildes reales**, **Presets rapidos de graficos** en 1 clic (`BAJO / MEDIO / ALTO / ULTRA`), 5 presets guardables, codigos compartibles y `Exportar Logs` |

<a id="es-musica-fantasma"></a>
## Como usar la Musica Propia y el Modo Fantasma

- **Musica Propia (`MXS_REMASTERED_music\`):** Al iniciar el juego se crea automaticamente la carpeta `MXS_REMASTERED_music\` junto a `mx-2017-01-08-1331.exe` (con el archivo `LEEME_MUSICA.txt`). Pega adentro tus canciones favoritas de rock nacional, rock en ingles o lo que quieras en formato `.mp3`, `.wav`, `.m4a`, `.aac`, `.wma` o `.flac`. Se reproducen en orden aleatorio y podes pausar/mutear, subir/bajar volumen o cambiar de tema desde la barra superior derecha del menu. *(No se incluyen canciones con derechos de autor en el repositorio).*
- **Fantasma de Mejor Vuelta (`MXS_REMASTERED_ghosts\`):** Activa `Fantasma de mejor vuelta` en `E > JUGABILIDAD > CARRERA`. Al completar una vuelta limpia en cualquier pista, tu mejor vuelta se guarda sola en `MXS_REMASTERED_ghosts\` y se reproduce con **tu moto 3D real, ruedas girando, piloto y casco con tus skins reales**, desvaneciendose suavemente hasta **0% invisible cuando te acercas (`7.5 m -> 2.2 m`)** para no taparte nunca la vista.

<a id="es-instalacion"></a>
## Instalacion

1. Descarga **`MXS-Remastered-Rodri-v2.9-win32.zip`** desde la seccion [Releases](https://github.com/RodriA45/MXS-Remastered-Rodri/releases) (o copia el contenido de `Instalar/`).
2. Cerra completamente **MX Simulator**.
3. Copia `opengl32.dll`, `MXS_REMASTERED.ini` y `MXS_REMASTERED_patch_notes.txt` directamente en la carpeta donde esta `mx-2017-01-08-1331.exe`.
4. Inicia el juego normalmente desde `mx-2017-01-08-1331.exe`.
5. Presiona <kbd>E</kbd> para abrir el menu de **MXS Remastered**:
   - Cambia el idioma a **ESPAÑOL** en **OTROS > Menu language** (traduce al 100% todo el mod: ajustes, garaje 3D, botas, explorador de pistas/servidores, Hall of Meat, carga 3D, editor de trucos y HUD).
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
| `Instalar/opengl32.dll` | `Win32 (x86)` | `D779914E5A41FE686EC006D7850D46E2C4189D9AD903430028099984674EBEBC` |
| `MXS-Remastered-Rodri-v2.9-win32.zip` | `Win32 (x86)` | `1556738CD21AFC94E18DB27749870E93291B2798E7BD37CA4871495D2493A78B` |

<a id="es-creditos"></a>
## Creditos y Licencia

- **Proyecto original y creador:** [Voaks/MXS-Remastered](https://github.com/Voaks/MXS-Remastered) por **Voaks**. Este port para Win32 / Snapshot 2017 se realizo con **permiso explicito de Voaks**, otorgando todos los creditos al autor original y manteniendolo 100% gratuito (solo binarios compilados en `Instalar/`, sin redistribuir codigo fuente cerrado).
- **Portabilidad 32-bit, ingenieria de compatibilidad Snapshot 2017, reproductor de musica propia, fantasma de mejor vuelta, vistas previas animadas, menu bilingue, presets y empaquetado:** **[Rodri (RodriA45)](https://github.com/RodriA45)**.

<div align="right">
  <sub>MXS-Remastered-Rodri v2.9.16 Win32 &mdash; Adapted &amp; signed by <a href="https://github.com/RodriA45"><strong>RodriA45</strong></a></sub>
</div>
