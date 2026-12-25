<div align="center">

<img src="./.github/banner.svg" alt="MXS-Remastered-Rodri Banner" width="100%" />

<br />
<br />

![Architecture](https://img.shields.io/badge/Architecture-Win32%20(x86)-111827?style=for-the-badge&labelColor=e11d48)
![Target](https://img.shields.io/badge/Target-MX%20Simulator%202017%20Snapshot-111827?style=for-the-badge&labelColor=1f2937)
![Pipeline](https://img.shields.io/badge/Pipeline-OpenGL%201.x%20%E2%86%92%20GLSL%20150-111827?style=for-the-badge&labelColor=1f2937)
![Base](https://img.shields.io/badge/Base-Voaks%2FMXS--Remastered%20v1.8-111827?style=for-the-badge&labelColor=1f2937)
![Release](https://img.shields.io/badge/Version-v2.0%20Win32-111827?style=for-the-badge&labelColor=e11d48)
![License](https://img.shields.io/badge/License-MIT-111827?style=for-the-badge&labelColor=1f2937)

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

</div>

---

<a id="english"></a>

# English

<p align="center">
  <a href="#en-overview">Overview</a> &nbsp;&middot;&nbsp;
  <a href="#en-features">Features</a> &nbsp;&middot;&nbsp;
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

**MXS-Remastered-Rodri** is a **32-bit (`Win32`)** compatibility port based on the open-source MIT-licensed release of [Voaks/MXS-Remastered](https://github.com/Voaks/MXS-Remastered) (**v1.8**), re-engineered at the OpenGL call level to run natively on the classic **MX Simulator 2017 Snapshot (`mx-2017-01-08-1331.exe`)**, and extended with independent clean-room **v2.0 Win32** features inspired by public release notes (no closed-source code copied).

While the upstream project targets modern 64-bit MX Simulator builds using OpenGL 3.x+ shader pipelines, this edition implements a full compatibility bridge between the 2017 engine (OpenGL 1.x fixed-function stack + `GL_ARB_shader_objects` + `Display Lists`) and the modern `GLSL 150` post-processing, weather, shadow-map, jersey animation, air-trick, and dynamic first-person camera pipeline — without modifying any original game executable or `.saf` archive.

<a id="en-features"></a>
## Key Features

| Module | Stock MX Simulator 2017 | MXS-Remastered-Rodri (v2.0 Win32) |
| :--- | :--- | :--- |
| **Lighting & Sky** | Static track lighting | Dynamic time of day (`00:00` to `24:00`), `Natural lighting` (warm sun + cool sky bounce), softened sun rays, bloom, and dusk guards |
| **Shadows & Perf** | No dynamic shadow maps | Real-time `2048x2048` shadow maps, AO, 1st-person body shadow, `Auto shadow distance`, `Skip tiny shadows`, and `Far shadow throttle` |
| **Dynamic Weather** | No ground weather effects | Rain with soaked dirt, reflective puddles, wet sheen (`PaintWet`), smooth `BroadNormal` snow (no berm triangle facets), frost rim & rut melt |
| **Terrain & Wheels** | Flat surface without persistent marks | World-locked `Realistic dirt` (deeper clods & crevice AO), persistent dual-wheel ruts, mud/snow tire buildup, and dynamic roost |
| **Model Look (GLSL 1.10)** | Flat stock shading | `RiderBikeDetail`, `SunLighting`, `Reflections`, and `BikeSharpness` ported via `u_mx_look` / `u_mx_lup` |
| **Jersey Physics** | Static rider jersey | `JerseyFlow` wind rippling/creases and `Untucked jersey` over 2017 DisplayLists with hip-bone carry and thigh collision |
| **Air Tricks & Rider** | Stock rider pose only | **14 air tricks** (`Superman` w/ 3 styles, `Nac-nac`, `No-hander`, `Heelclicker`, `Seat grab`, `Can-can`, `Lazyboy`, `Cliffhanger`, `Cordova`, `One-foot`, `Leg swag`, `Taunt`, `Fender grab`, `Middle finger`), `Whip`/`Corner` steeze, `Female rider` (slim + flowing hair), `Rider size` (`80%-120%`), optional `Crash ragdoll` (OFF by default), and `Tear-off` w/ procedural sound |
| **Camera & Controls** | Rigid stock camera | `HorizonLock` / `PitchLock`, inertial smoothing, `HideOwnBody`, `ArmFade`, 3P `Side offset` + quick snap-to-center, `Read the controller` switch, and **PS5 DualSense / PS4** mapping |
| **HUD, Radar & Skins** | Stock HUD only | `LapTimer`, `Speedometer`, `Standings`, `GamerTags`, `RacingFlags`, `Proximity radar` & `Track map numbers` (P1 gold), `Trick indicator`, `FPS counter`, fixed 2017 HUD hiding, and skin switcher (applies on rejoin) |
| **Engine Sound Packs** | Stock 2017 soundtables | 5 bundled engine packs (`125 2T`, `250 2T`, `250F 4T`, `450F 4T`, and `450F 4T Clear`) toggleable in-game |
| **Live Overlay** | Manual config file editing | Bilingual menu (**English / Espanol**) via <kbd>E</kbd>, 5 switchable presets, `Export Logs`, and live saving |

<a id="en-architecture"></a>
## Proxy Architecture

`opengl32.dll` acts as a transparent proxy in front of the system library (`SysWOW64\opengl32.dll`). It hooks only the required rendering boundaries of the 2017 pipeline and forwards all 368 remaining OpenGL exports directly with minimal overhead.

```mermaid
flowchart LR
    A["mx-2017-01-08-1331.exe<br/>(Win32 / OpenGL 1.x + ARB)"] --> B["opengl32.dll Proxy<br/>(368 exports / 41 hooks)"]
    B --> C["Camera & State Tracker<br/>glDepthFunc / glDepthTest / glLightfv"]
    B --> D["ARB & Display List Bridge<br/>u_mx_mud / u_mx_wet / u_mx_snow"]
    C --> E["First-Person Camera<br/>Scaled skybox leveling + horizon lock"]
    C --> F["Terrain & HUD Detection<br/>Exact cut before 2D HUD"]
    D --> G["PostFX GLSL 150<br/>Shadows, Weather, Puddles, Snow & Ruts"]
    E --> H["Final Frame Output"]
    F --> G
    G --> H
```

<a id="en-port"></a>
## 2017 Snapshot Compatibility Fixes

<details>
<summary><strong>View technical breakdown of all 2017 Snapshot adaptations (click to expand)</strong></summary>

<br />

1. **Native `Win32` (`x86`) build:** 32-bit indirect jump stubs (`368` exports) compatible with `mx-2017-01-08-1331.exe`.
2. **Deterministic terrain and HUD boundary detection (`glDepthFunc`):** the 2017 snapshot draws terrain with `GL_ALWAYS`, switches to `GL_LEQUAL` for 3D scenery/riders, and returns to `GL_ALWAYS` for HUD while keeping `glFrustum`. Tracking those transitions closes the terrain pass at the exact call and prevents HUD darkening or camera tilt.
3. **Menu and loading screen protection:** tracks `GL_DEPTH_TEST`, `glLightfv`, and active shader programs so settings menus and loading screens (`Loading decals.`) are never misclassified as 3D cameras.
4. **Scaled skybox leveling (`glScalef`):** decomposes uniform rotation matrices (`2886.75x`) on the 2017 skybox to eliminate diagonal horizon tears when `HorizonLock` is active.
5. **`float32` precision on large-coordinate tracks:** relative tolerance in `SameMat4` prevents losing the terrain mask (snow, puddles, and tire ruts) on tracks located beyond `2048` ft from the world origin.
6. **`GL_ARB_shader_objects` and `GL_EXT_framebuffer_object` compatibility:** isolates secondary offscreen FBO passes, saves/restores ARB program handles and `GL_DEPTH_FUNC` around `postfx`, and adds ARB fallbacks to `FlushShadowCasters`.
7. **2017 `GLSL 1.10` tire snow and wet sheen:** injects `u_mx_mud`, `u_mx_wet`, and `u_mx_snow` safely into the original 2017 bike/rider fragment shaders.
8. **`Display Lists` and 3rd-to-1st-person transition:** records compiled geometry bounds for wheel/shadow tracking and resets mismatched chassis-vs-fork wheel offsets cleanly without losing calibrated wheels on custom bikes.
9. **Outdoor `skyring` filter in stadium detection:** ignores distant horizon meshes wider than `600 m` so outdoor tracks never falsely disable hill/tree shadows.
10. **v1.8 fixed-function `program 0` stray texture unit guard:** `mx-2017` leaves `GL_TEXTURE_2D` enabled on units `1` and `2` (`nmap`/`smap`) when switching to `program 0`. Disabling them while `program == 0` and restoring them on shader programs fixes missing trees, flaggers, minimap, pit board, tachometer dial, `FPS` text, and `Esc` menu on NVIDIA GPUs (e.g., RTX 4050).
11. **v1.8 `JerseyFlow` and `Untucked jersey` (`GLSL 1.10` + `DisplayList`):** keeps rider varyings within the 32-float `GLSL 1.10` cap (`u_mx_flwv` uniform), captures compact `(pos, uv, tris)` from 2017 `DisplayLists` via `CompiledListMesh`, and smoothly blends the untucked hem with the left/right hip bones (`u_mx_flk.x` / `u_mx_flk.z`) plus thigh-capsule collision.
12. **v1.8 air-trick helmet tracking (`Superman`, `Nac-nac`, `Tear-off`):** enables `TrickHelmet()` and `OwnHelmetDraw()` for rigid `DisplayLists` using fixed-function `gl_ModelViewMatrix` (`OverrideFixedModelview`), eliminating the floating helmet bug.
13. **v1.8 ARB uniform resolvers and `u_mx_look` port:** switches `PaintWet`, `PaintModelLook`, `RaiseGroundAmbient`, `NoteGroundLight`, `ReadHeightsForTilled`, `FillTerrain`, `SetArmFade`, `SetFingers`, and `ShadowPassFlag` to lazy `ARB` resolvers (because `mx-2017` never calls core `glUniform*`), and injects `u_mx_look` / `u_mx_lup` into the 2017 bike/rider fragment shader.
14. **Missing `DrawDone()` in `Hook_glCallList`:** prevents leaking `g_cullRestore`, `g_untuckUnitRestore`, `g_trickDraw`, `g_fingersOn`, and `g_panDrawOn` after DisplayList draws.
15. **v2.0 — 2017 fixed-function HUD hiding (`FixedHudPartAt` / `Hook_glEnd` / `ResetHudColorMask`):** hides the stock 2017 speedometer and pit board cleanly via color-mask gating inside `Hook_glBegin`/`Hook_glEnd` (and `Hook_wglSwapLayerBuffers`) without stalling the GPU pipeline with `glGetBooleanv`.
16. **v2.0 — smooth snow (`BroadNormal`) & world-locked `Realistic dirt`:** shares the terrain's smooth broad normal across snow, leaves, rain, and sunlight to eliminate triangular facets on berms, and clamps parallax UV shifts on steep crests while keeping dirt mottling strictly locked to world coordinates.
17. **v2.0 — full IK & state safety audit:** adds lower-bound `>= 1e-3` clamps across all 24 arm/leg/auxiliary IK solvers in `tricks.cpp` to eliminate division-by-zero / `NaN` bones, guards `RadarRange` against corrupt INI values, and resets pose/hair/ragdoll state cleanly in `TrickForget()`.
18. **v2.0 — verified with automated test suite:** `test_2017_compat`, `test_jersey_2017`, `test_untuck_2017`, `test_visual_all`, `test_v2_features` (15/15 checks across all 13 tricks, `MiddleFinger`, `CrashRagdoll`, `HairChain`, `ScaleRider`, `FemaleSlim`, zero-length IK), and `test_v2_shaders` (5/5 GLSL 1.50 programs compiled & linked on Intel UHD).

</details>

### Known Limitations on 2017 Snapshot

- **Skins switcher (`BIKE` / `GEAR` / `HELMET` / `WHEELS`):** edits your setup through `/writesetup` and `/readsetup`, so just like MX Simulator's own menu, **new skins appear once you rejoin the track** (and must match your selected bike's `.jm` model).
- **In-game `LapTimer` & `Speedometer`:** require `record=Yes` in MX Simulator's `config` file.
- **Bike/rider dirt (`u_mx_body`):** not yet injected into the 2017 `GLSL 1.10` rider shader due to the 32-varying-float limit (`30/32` used with `JerseyFlow`).

<a id="en-install"></a>
## Installation

All files required by the game are isolated inside the `Instalar/` folder so there is zero guesswork about what to copy.

```text
MXS-Remastered-Rodri/
├── Instalar/                           <-- Copy ALL contents into your MX Simulator folder
│   ├── opengl32.dll
│   ├── MXS_REMASTERED.ini
│   ├── MXS_REMASTERED_patch_notes.txt
│   └── MXS_REMASTERED_sounds/
├── .github/                            <-- README visual assets (do not copy)
├── LICENSE
└── README.md
```

### Contents of `Instalar/`

| File / Folder | Purpose |
| :--- | :--- |
| `Instalar/opengl32.dll` | 32-bit OpenGL proxy providing shaders, weather, shadows, and first-person camera |
| `Instalar/MXS_REMASTERED.ini` | Clean default configuration, editable live in-game |
| `Instalar/MXS_REMASTERED_patch_notes.txt` | In-game changelog displayed inside the overlay |
| `Instalar/MXS_REMASTERED_sounds/` | Bundled engine sound packs (`125 2T`, `250 2T`, `250F 4T`, `450F 4T`, `450F 4T Clear`) |

<details>
<summary><strong>View included engine sound packs inside <code>Instalar/MXS_REMASTERED_sounds/</code> (click to expand)</strong></summary>

<br />

| `.pack` File | Stock Soundtable Replaced |
| :--- | :--- |
| `MXS_REMASTERED_engine_default125.pack` | `125` two-stroke (`default125`) |
| `MXS_REMASTERED_engine_default250.pack` | `250` two-stroke (`default250`) |
| `MXS_REMASTERED_engine_default250f.pack` | `250F` four-stroke (`default250f`) |
| `MXS_REMASTERED_engine_default450f.pack` | `450F` four-stroke (`default450f`) |
| `MXS_REMASTERED_engine_default450f_clear.pack` | `450F` four-stroke clear (`default450f`) |

</details>

### Step-by-Step Setup

1. Download this repository via the green **Code** -> **Download ZIP** button and extract it.
2. Close **MX Simulator** completely if it is running.
3. Open the `Instalar/` folder, select **everything** inside (<kbd>Ctrl</kbd> + <kbd>A</kbd>), and copy it into your main MX Simulator installation directory (next to `mx-2017-01-08-1331.exe`).
4. Launch the game normally from `mx-2017-01-08-1331.exe`.
5. Once on track, press <kbd>E</kbd> to open the **MXS Remastered** menu:
   - Tune lighting, shadows, and post-processing under **GRAPHICS**.
   - Enable rain/puddles or snow under **WEATHER**.
   - Enable the dynamic helmet cam under **FIRST PERSON** (or toggle directly with <kbd>F8</kbd>).
   - Toggle custom engine audio under **SOUNDS** (the mod automatically installs the `.saf` pack on next launch).
   - Click **SAVE** inside the panel to keep your settings across sessions.

> **One-time wheel calibration tip:** on your first ride, switch to 3rd person and ride straight for ~5 seconds so the mod learns both wheel offsets and stores them automatically in `MXS_REMASTERED.ini`. After that, dual-wheel ruts and rear-wheel shadows work immediately in 1st person as well.

### Uninstallation

Delete `opengl32.dll`, the `MXS_REMASTERED_sounds/` folder, and any `MXS_REMASTERED.*` files from your MX Simulator folder to restore the stock game completely. No stock game files are modified.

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

## Troubleshooting

<details>
<summary><strong>Common issues and quick diagnostics (click to expand)</strong></summary>

<br />

- **The menu does not open with `E`:** make sure `opengl32.dll` is in the exact same folder as `mx-2017-01-08-1331.exe` (32-bit `x86` build). On startup, `MXS_REMASTERED.log` should appear in that folder.
- **Rain or snow does not appear on the ground:** press <kbd>E</kbd> -> `GRAPHICS` -> confirm `Shaders` is checked, then go to `WEATHER` and select `RAIN` or `SNOW`.
- **Resetting learned bike calibration:** close the game, delete the `[Learned]` section inside `MXS_REMASTERED.ini`, and ride 5 seconds in 3rd person.
- **Game installed under `Program Files`:** if the install folder is write-protected by Windows, the mod automatically stores settings and logs in your user data folder.

</details>

<a id="en-integrity"></a>
## Integrity & Verification

Verify that `Instalar/opengl32.dll` matches the official release hash before running:

```powershell
Get-FileHash -Algorithm SHA256 .\Instalar\opengl32.dll
```

| File | Architecture | SHA-256 |
| :--- | :--- | :--- |
| `Instalar/opengl32.dll` | `Win32 (x86)` | `E5BC59CC26FA2519C4F2A6591446F3A609B9673D50CA9C01BC1514E20A44DED1` |

<a id="en-credits"></a>
## Credits & License

- **Original upstream project:** [Voaks/MXS-Remastered](https://github.com/Voaks/MXS-Remastered) by **Voaks**, based solely on the open-source MIT-licensed release ([LICENSE](./LICENSE)) prior to the license change. Post-v1.8 features in this repository are independent clean-room implementations inspired by public release notes; no closed-source binary code was copied or extracted.
- **32-bit port, 2017 Snapshot compatibility engineering, new features, fixes, and packaging:** adapted and signed by **[Rodri (RodriA45)](https://github.com/RodriA45)**.

---

<a id="espanol"></a>

# Espanol

<p align="center">
  <a href="#es-resumen">Resumen</a> &nbsp;&middot;&nbsp;
  <a href="#es-caracteristicas">Caracteristicas</a> &nbsp;&middot;&nbsp;
  <a href="#es-adaptacion">Adaptacion 2017</a> &nbsp;&middot;&nbsp;
  <a href="#es-instalacion">Instalacion</a> &nbsp;&middot;&nbsp;
  <a href="#es-controles">Controles</a> &nbsp;&middot;&nbsp;
  <a href="#es-problemas">Problemas</a> &nbsp;&middot;&nbsp;
  <a href="#es-integridad">Integridad</a> &nbsp;&middot;&nbsp;
  <a href="#es-creditos">Creditos</a> &nbsp;&middot;&nbsp;
  <a href="#english"><strong>Back to English</strong></a>
</p>

<a id="es-resumen"></a>
## Resumen

**MXS-Remastered-Rodri** es una adaptacion compilada en **32 bits (`Win32`)** basada en la version open-source bajo licencia MIT de [Voaks/MXS-Remastered](https://github.com/Voaks/MXS-Remastered) (**v1.8**), reconfigurada y corregida a nivel de llamadas OpenGL para funcionar de forma nativa sobre el ejecutable clasico **MX Simulator 2017 Snapshot (`mx-2017-01-08-1331.exe`)**, y ampliada con funciones propias **v2.0 Win32** implementadas desde cero (sin copiar codigo cerrado).

El proyecto original esta pensado para versiones modernas de 64 bits con pipeline de shaders OpenGL 3.x+. Esta edicion incorpora un puente completo entre el motor antiguo de 2017 (OpenGL 1.x de funcion fija + `GL_ARB_shader_objects` + `Display Lists`) y el motor moderno de postprocesado `GLSL 150`, manteniendo el juego intacto y sin modificar ejecutables ni archivos `.saf`.

<a id="es-caracteristicas"></a>
## Caracteristicas Principales

| Modulo | MX Simulator 2017 Original | MXS-Remastered-Rodri (v2.0 Win32) |
| :--- | :--- | :--- |
| **Iluminacion y Cielo** | Luz estatica fija de pista | Hora del dia dinamica (`00:00` a `24:00`), `Natural lighting` (sol calido + cielo frio), rayos solares suavizados, bloom y protecciones de atardecer |
| **Sombras y Rendimiento** | Sin shadow map dinamico | Shadow map `2048x2048` en tiempo real, AO, sombra del torso en 1ra persona, `Auto shadow distance`, `Skip tiny shadows` y `Far shadow throttle` |
| **Clima Dinamico** | Sin clima en terreno | Lluvia con suelo mojado, charcos reflectantes, brillo mojado (`PaintWet`), nieve suavizada con `BroadNormal` (sin triangulos en peraltes), borde de escarcha y huella |
| **Terreno y Ruedas** | Superficie plana sin marcas persistentes | `Realistic dirt` renovado en espacio mundo (terrones y AO mas profundos sin deslizar), roderas persistentes, barro/nieve en cubiertas y `roost` dinamico |
| **Aspecto de Modelos (GLSL 1.10)** | Sombreado basico de 2017 | `RiderBikeDetail`, `SunLighting`, `Reflections` y `BikeSharpness` porteados mediante `u_mx_look` / `u_mx_lup` |
| **Fisica de Remera** | Remera estatica | `JerseyFlow` (movimiento/pliegues con el viento) y `Untucked jersey` sobre `DisplayLists` de 2017 con seguimiento de caderas y colision con muslos |
| **Trucos Aereos y Piloto** | Pose estatica original | **14 trucos aereos** (`Superman` con 3 estilos, `Nac-nac`, `No-hander`, `Heelclicker`, `Seat grab`, `Can-can`, `Lazyboy`, `Cliffhanger`, `Cordova`, `One-foot`, `Leg swag`, `Taunt`, `Fender grab`, `Middle finger`), postura en `Whip`/`Curvas`, `Female rider` (silueta + pelo dinamico), `Rider size` (`80%-120%`), `Crash ragdoll` opcional (apagado por defecto) y `Tear-off` con sonido |
| **Camara y Mandos** | Camara rigida vinculada al juego | `HorizonLock` / `PitchLock`, inercia, `HideOwnBody`, `ArmFade`, `Side offset` en 3ra persona con tecla de centrado rapido, interruptor `Read the controller` y soporte **PS5 DualSense / PS4** |
| **HUD, Radar y Skins** | HUD stock basico | `LapTimer`, `Speedometer`, `Standings`, `GamerTags`, `RacingFlags`, `Radar de proximidad` y `Numeros en minimapa` (1ro dorado), `Indicador de truco`, `Contador de FPS`, ocultado de HUD 2017 y selector de skins (aplica al re-entrar a pista) |
| **Sonidos de Motor** | Tablas de audio stock de 2017 | 5 packs de sonido incluidos (`125 2T`, `250 2T`, `250F 4T`, `450F 4T` y `450F 4T Clear`) activables desde el menu |
| **Interfaz en Vivo** | Edicion manual de archivos | Menu bilingue (**English / Espanol**) con tecla <kbd>E</kbd>, 5 presets intercambiables, `Exportar Logs` y guardado instantaneo |

<a id="es-adaptacion"></a>
## Adaptacion para Snapshot 2017

<details>
<summary><strong>Ver desglose tecnico de las correcciones implementadas (clic para desplegar)</strong></summary>

<br />

1. **Compilacion nativa `Win32` (`x86`):** stubs de salto indirecto de 32 bits (`368` exportaciones compatibles con `mx-2017-01-08-1331.exe`).
2. **Deteccion deterministica de terreno y HUD (`glDepthFunc`):** la snapshot 2017 dibuja terreno con `GL_ALWAYS`, cambia a `GL_LEQUAL` para la escena 3D y vuelve a `GL_ALWAYS` para el HUD manteniendo `glFrustum`. Al rastrear esas transiciones, el pase de terreno cierra en el punto exacto y el HUD nunca se oscurece ni se inclina.
3. **Proteccion de menus y pantallas de carga:** seguimiento de `GL_DEPTH_TEST`, `glLightfv` y shader activo para evitar que los menus de configuracion o pantallas de carga (`Loading decals.`) sean interpretados como camara 3D.
4. **Nivelado de cielo escalado (`glScalef`):** descomposicion uniforme de la matriz de rotacion del skybox (`2886.75x`) para eliminar cortes diagonales en el horizonte al activar `HorizonLock`.
5. **Precision `float32` en pistas de coordenadas grandes:** tolerancia relativa en `SameMat4` para evitar la perdida de la mascara de terreno (nieve, charcos y huellas) cuando la pista supera `2048` pies desde el origen.
6. **Compatibilidad con `GL_ARB_shader_objects` y `GL_EXT_framebuffer_object`:** aislamiento de pases FBO secundarios, respaldo/restauracion de programas ARB y `GL_DEPTH_FUNC` en `postfx`, y fallbacks ARB en el lote de sombras (`FlushShadowCasters`).
7. **Nieve y humedad en cubiertas 2017 (`GLSL 1.10`):** inyeccion segura de `u_mx_mud`, `u_mx_wet` y `u_mx_snow` sobre los shaders de moto/piloto originales de 2017.
8. **Rastreo de `Display Lists` y transicion 3ra a 1ra persona:** captura de geometria compilada para ruedas/sombras y reinicio inteligente de offsets al cambiar de pieza anclada sin perder la rueda trasera en motos personalizadas.
9. **Filtro de `skyring` exterior en deteccion de estadios:** evita que anillos de horizonte mayores a `600 m` desactiven sombras de arboles y lomas en pistas al aire libre.
10. **v1.8 — limpieza de unidades de textura `1` y `2` en `program 0`:** `mx-2017` deja `GL_TEXTURE_2D` activado en las unidades `1` y `2` (`nmap`/`smap`) al volver a `program 0`. Desactivarlas mientras `program == 0` y restaurarlas al usar shaders corrige la desaparicion de arboles, banderillero, minimapa, pit board, tacometro, `FPS` y menu `Esc` en GPUs NVIDIA (ej. RTX 4050).
11. **v1.8 — `JerseyFlow` y `Untucked jersey` (`GLSL 1.10` + `DisplayList`):** mantiene los varyings dentro del limite de 32 floats de `GLSL 1.10` (`u_mx_flwv` como uniform), captura geometria `(pos, uv, tris)` de `DisplayLists` (`CompiledListMesh`) y mezcla suavemente el borde inferior con los huesos de las caderas (`u_mx_flk.x` / `u_mx_flk.z`) mas colision con muslos.
12. **v1.8 — seguimiento de casco en trucos (`Superman`, `Nac-nac`, `Tear-off`):** habilita `TrickHelmet()` y `OwnHelmetDraw()` para `DisplayLists` rigidos con `gl_ModelViewMatrix` (`OverrideFixedModelview`), corrigiendo el casco flotando.
13. **v1.8 — resolvers `ARB` y port de `u_mx_look`:** pasa `PaintWet`, `PaintModelLook`, `RaiseGroundAmbient`, `NoteGroundLight`, `ReadHeightsForTilled`, `FillTerrain`, `SetArmFade`, `SetFingers` y `ShadowPassFlag` a resolvers `ARB` lazy (porque `mx-2017` no llama funciones core `glUniform*`), e inyecta `u_mx_look` / `u_mx_lup` en el fragment shader 1.10 de motos/pilotos.
14. **Fix de `DrawDone()` en `Hook_glCallList`:** evita filtrar estados entre draws de `DisplayList`.
15. **v2.0 — ocultado de HUD fixed-function 2017 (`FixedHudPartAt` / `Hook_glEnd` / `ResetHudColorMask`):** oculta el velocimetro y el pit board de 2017 mediante mascara de color dentro de `Hook_glBegin`/`Hook_glEnd` (y `Hook_wglSwapLayerBuffers`) sin bloquear el pipeline con `glGetBooleanv`.
16. **v2.0 — nieve suave (`BroadNormal`) y `Realistic dirt` fijado al mundo:** reutiliza la normal suavizada del terreno en nieve, hojas, lluvia y luz solar para eliminar triangulos marcados en los peraltes, y acota el parallax en crestas manteniendo el moteado anclado a coordenadas del mundo.
17. **v2.0 — auditoria de seguridad IK y estado:** piso minimo `>= 1e-3` en los 24 resolvedores IK de `tricks.cpp` para evitar divisiones por cero / `NaN`, proteccion en `RadarRange` y reinicio completo de estado en `TrickForget()`.
18. **v2.0 — suite de pruebas automaticas:** verificados `test_2017_compat`, `test_jersey_2017`, `test_untuck_2017`, `test_visual_all`, `test_v2_features` (15/15 controles en los 13 trucos, `MiddleFinger`, `CrashRagdoll`, `HairChain`, `ScaleRider`, `FemaleSlim` e IK degenerado) y `test_v2_shaders` (5/5 shaders GLSL 1.50 compilados y enlazados en Intel UHD).

</details>

### Limitaciones conocidas en Snapshot 2017

- **Selector de skins (`BIKE` / `GEAR` / `HELMET` / `WHEELS`):** modifica la configuracion mediante `/writesetup` y `/readsetup`; igual que en el menu original del juego, **el skin nuevo se aplica al salir y volver a entrar a la pista (rejoin)** y debe coincidir con el modelo `.jm` de tu moto.
- **`LapTimer` y `Speedometer`:** requieren `record=Yes` en el archivo `config` de MX Simulator.
- **Suciedad en moto/piloto (`u_mx_body`):** aun no inyectada en el shader `GLSL 1.10` del piloto debido al limite de 32 floats de varyings (`30/32` ocupados con `JerseyFlow`).

<a id="es-instalacion"></a>
## Instalacion

Todos los archivos que necesitas para el juego estan agrupados dentro de la carpeta `Instalar/` para evitar confusiones con la documentacion del repositorio.

```text
MXS-Remastered-Rodri/
├── Instalar/                           <-- Copiar TODO el contenido a la carpeta del juego
│   ├── opengl32.dll
│   ├── MXS_REMASTERED.ini
│   ├── MXS_REMASTERED_patch_notes.txt
│   └── MXS_REMASTERED_sounds/
├── .github/                            <-- Recursos visuales de este README (no copiar)
├── LICENSE
└── README.md
```

### Pasos de instalacion

1. Descarga el repositorio desde el boton verde **Code** -> **Download ZIP** y descomprimilo.
2. Cerra completamente **MX Simulator** si se encuentra en ejecucion.
3. Abri la carpeta `Instalar/`, selecciona **todo** su contenido (<kbd>Ctrl</kbd> + <kbd>A</kbd>) y copialo en la carpeta principal de MX Simulator (donde esta `mx-2017-01-08-1331.exe`).
4. Inicia el juego normalmente desde `mx-2017-01-08-1331.exe`.
5. Una vez en pista, presiona <kbd>E</kbd> para abrir el panel de **MXS Remastered**:
   - Activa o ajusta graficos en la pestana **GRAPHICS**.
   - Activa lluvia o nieve en la pestana **WEATHER**.
   - Activa la camara dinamica en **FIRST PERSON** (o directamente con <kbd>F8</kbd>).
   - Activa los packs de sonido de motor en la pestana **SOUNDS** (el mod instala automaticamente el `.saf` correspondiente al reiniciar el juego).
   - Presiona **SAVE** dentro del menu para conservar tus cambios.

> **Recomendacion de calibracion (una sola vez):** al iniciar en pista, circula unos 5 segundos en linea recta en tercera persona para que el mod aprenda la posicion exacta de ambas ruedas y la guarde automaticamente en `MXS_REMASTERED.ini`. A partir de ese momento, las huellas y sombras funcionaran al instante tambien en primera persona.

### Desinstalacion

Para volver al juego completamente original, basta con eliminar `opengl32.dll`, la carpeta `MXS_REMASTERED_sounds/` y los archivos `MXS_REMASTERED.*` de la carpeta de MX Simulator. Ningun archivo original del juego es modificado.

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

<a id="es-problemas"></a>
## Resolucion de Problemas

<details>
<summary><strong>Preguntas frecuentes y diagnostico rapido (clic para desplegar)</strong></summary>

<br />

- **El juego no abre o no muestra el menu con `E`:** verifica que `opengl32.dll` este en la misma carpeta que `mx-2017-01-08-1331.exe` y que estes usando el ejecutable de 32 bits (`x86`). Al iniciar debe generarse `MXS_REMASTERED.log` en esa misma carpeta.
- **Al cambiar a lluvia o nieve no se ve el efecto:** entra al menu con <kbd>E</kbd> -> `GRAPHICS` -> confirma que `Shaders` este activado, y luego en `WEATHER` selecciona `RAIN` o `SNOW`.
- **Quiero restablecer la calibracion de la moto:** cierra el juego, borra la seccion `[Learned]` dentro de `MXS_REMASTERED.ini` y vuelve a rodar 5 segundos en tercera persona.
- **Errores de escritura en `Program Files`:** si el juego esta instalado en una carpeta protegida por Windows, el mod guarda automaticamente configuracion y logs en tu carpeta de usuario.

</details>

<a id="es-integridad"></a>
## Integridad y Firma

```powershell
Get-FileHash -Algorithm SHA256 .\Instalar\opengl32.dll
```

| Archivo | Arquitectura | SHA-256 |
| :--- | :--- | :--- |
| `Instalar/opengl32.dll` | `Win32 (x86)` | `E5BC59CC26FA2519C4F2A6591446F3A609B9673D50CA9C01BC1514E20A44DED1` |

<a id="es-creditos"></a>
## Creditos y Licencia

- **Proyecto base original:** [Voaks/MXS-Remastered](https://github.com/Voaks/MXS-Remastered) por **Voaks**, basado unicamente en la version open-source bajo [Licencia MIT](./LICENSE) previa al cambio de licencia. Las funciones posteriores a v1.8 de este repositorio son implementaciones propias desde cero inspiradas en las notas publicas; no se copio ni extrajo codigo cerrado.
- **Portabilidad 32-bit, ingenieria de compatibilidad Snapshot 2017, nuevas funciones, correcciones y empaquetado:** adaptado y firmado por **[Rodri (RodriA45)](https://github.com/RodriA45)**.

<div align="right">
  <sub>MXS-Remastered-Rodri &mdash; Adapted &amp; signed by <a href="https://github.com/RodriA45"><strong>RodriA45</strong></a></sub>
</div>
