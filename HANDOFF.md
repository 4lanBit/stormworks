# HANDOFF — StormPad + Optimización Stormworks (Ryzen 3 3200G)

Actualizado: **2026-12-23**

---

## 1. Rutas exactas en el PC de casa
- **Proyecto StormPad:**
  `D:\JUEGOS\STORMWORKS\Stormworks-Build-And-Rescue-AnkerGames\mando\PROYECTO STORMWORKS`
- **Juego Stormworks:**
  `D:\JUEGOS\STORMWORKS\Stormworks-Build-And-Rescue-AnkerGames\stormworks\stormworks64.exe`
- **Addons de Stormworks (`sw_pad_bridge` instalado):**
  `%APPDATA%\Stormworks\data\missions\sw_pad_bridge\` (`playlist.xml`, `script.lua`, `README_INSTALL.txt`)
- **Extensión de Playnite instalada por consola:**
  `C:\Users\alang\AppData\Roaming\Playnite\Extensions\StormPadAutoLaunch\` (`extension.yaml`, `StormPadAutoLaunch.psm1`, `launcher_path.txt`)
- **Misiones originales del juego (solo lectura / copiar para optimizar):**
  `D:\JUEGOS\STORMWORKS\Stormworks-Build-And-Rescue-AnkerGames\stormworks\rom\data\missions\`
- **Saves / Config / Benchmarks de Stormworks:**
  `%APPDATA%\Stormworks\` (`graphics_config.xml`, `saves\autosave\scene.xml`, `benchmark_23-12-2026_21-27-39.txt`)

> **Nota de divergencia entre PCs:** En el PC de casa existe además el simulador web integrado **`/pad` y `/pad_state` (Test 26)** dentro de `src\state\HttpBridge.cpp` y `src\main.cpp`. **No sobrescribir** esos archivos con copias del PC de oficina sin fusionar primero.

---

## 2. Estado actual de StormPad (VERIFICADO EN VIVO)
Compilado en el PC de casa: `build\StormPad.exe` (`3090.7 KB`), **26/26 PASS** en `--self-test`.

- **Los 4 modos probados y funcionando en vivo en Stormworks:**
  - `ON_FOOT` / Cabina (caminar `W`, mira, precisión `LT` + punto central, radial `Slot 1–6`).
  - `VEHICLE` (cambio automático vía `/state`, ciclo `TIERRA/MAR ↔ AVION ↔ HELICOPTERO`, barra de *Throttle Hold* + reset `L3`, radial `Tecla 1–6`).
  - `WORKBENCH_CURSOR` (cursor virtual, freno `LT` 25%, scroll).
  - `WORKBENCH_3D` (retícula centrada, cámara `RMB` + recentrado, rotar `J/K/L`, hotbar `LB/RB`, flujo inventario `Y`/`B`, radial 6 herramientas).
- **Correcciones y automatización aplicadas en el PC de casa:**
  - `kRadialOpenSec` subido de `0.18f` a **`0.28f`** (`kViewTapMaxSec = 0.32f`) en `src\input\ActionMapper.cpp`.
  - Permisos de Administrador (UIPI): `stormworks64.exe` corre elevado como Admin; `SendInput` requiere que `StormPad.exe` también corra elevado.
  - `WindowMonitor::IsProcessRunning` + flag **`--exit-with-game`** añadidos.
  - `launch_with_game.ps1` (`-NoGame -ExitWithGame`) + extensión Playnite `StormPadAutoLaunch` instalados (engancha `OnGameStarting` para abrir StormPad elevado junto con Steam/Playnite y cerrarlo automáticamente al cerrar `stormworks64.exe`).
  - **Solo falta reiniciar Playnite** (o *Menú → Extensiones → Recargar scripts*) para activarla.
  - *(Nota: en el PC de casa falta comprobar que el bloque de regresión `tap150` y `IsProcessElevated()` estén solo en el PC de oficina si se quiere igualar).*

### Pendientes de StormPad (cuando tengas el mando Xbox real)
1. **Calibrar `radial_tools_norm_xy` en `config\config.json`:** en resolución **`1280x720`**, tomar 1 captura del Workbench para ajustar al píxel `[x, y]` de `blocks`, `erase`, `paint`, `logic`, `select`, `symmetry`.
2. **Probar `RT` (colocar), `LT` (macro borrar `X -> LMB -> X`) y `L3` (`F`)** apuntando directamente a un bloque en el Workbench con el mando físico.
3. **Activar `StormPad Bridge`** en *Configure Addons* de cada partida donde quieras cambio automático a `VEHICLE` (no estaba activo en `autosave`).
4. **Afinar sensibilidades/deadzones** en `config\config.json` (y opcionalmente instalar `ViGEmBus` + `HidHide` para ejes analógicos puros en vehículos).
5. **Optimizar CPU propio de `StormPad.exe`** (bajar de ~`0.9%` a `< 0.1%`):
   - En `XInputReader`: cuando no hay mando conectado, escanear puertos `0..3` solo cada `1.0 s` en vez de `125 Hz`.
   - En `WindowMonitor`: cachear el nombre del proceso por `HWND` en vez de llamar `OpenProcess` `125 veces/s`.

---

## 3. Diagnóstico real de rendimiento (Ryzen 3 3200G + 16 GB RAM Dual-Channel + Vega 8)

### Hardware y config actual (`graphics_config.xml`)
- **CPU:** AMD Ryzen 3 3200G (4 núcleos / 4 hilos)
- **RAM:** 16 GB en **Dual-Channel**
- **GPU:** AMD Radeon Vega 8 (`OpenGL 4.6`, driver **`24.9.1`**)
- **Config:** `1280x720`, `Windowed`, `AA=0`, `SSAO=0`, `Shadows=0`, `LightVolume=0`, `tree_quality="1"`, `monitor_quality="1"`, `View Distance: 8000 m`, `VSync: Enabled`.

### Hallazgo 1 — Doble proceso `stormworks64.exe`
Durante el muestreo aparecieron **2 instancias simultáneas**:
- PID `18048`: `60.1%` CPU, `2662 MB` RAM (juego real).
- PID `18972`: `23.4%` CPU, `203 MB` RAM (proceso fantasma comiéndose ~1 núcleo entero).
- Procesos secundarios menores detectados: `LEDKeeper2` (`0.5%`), `EpicGamesLauncher` (`0.6%`), `msedgewebview2` (`0.2%`).

### Hallazgo 2 — Benchmark integrado (`benchmark_23-12-2026_21-27-39.txt`, escena fija de estrés)
| Hilo | FPS avg | CPU active avg | Utilización avg | Estado |
| :--- | :---: | :---: | :---: | :--- |
| **Ocean** | 32 | `2.1 ms` | `7%` | Sobra |
| **Render** | 42 | `6.5 ms` | `27%` | Sobra para 60 FPS |
| **Physics** | 32 | `9.7 ms` | `31%` | Sobra para 60 TPS |
| **Logic** | **32** | **`30.6 ms`** | **`98% – 100%`** | **ÚNICO cuello de botella** |

*Conclusión:* el 3200G puede mover Render, Physics y Ocean a 60; el freno total a ~32 TPS es el hilo **`Logic`** (1 núcleo al `100%`, incluye fluidos, mecánica, microcontroladores Lua, NPCs y addons).

### Hallazgo 3 — `autosave\scene.xml` sobrecargado
- Tamaño: **`5.94 MB`**
- **`873` vehículos (`<vehicle>`)**
- **`3,398` objetos/NPCs (`<object>`)** (incluyendo muchos NPCs `"Doctor"`)
- Addons activos: `default_cargo`, `default_dock_bollards`, `default_fish_survey`, `default_forest_fire_missions`, `default_landmarks`, `default_mission_locations`, `default_natural_disasters`, `default_oil_survey`, `default_railroad_signals`, `default_resource_storage`, `default_resource_trading`, `dlc_zombies`.

### Hallazgo 4 — Cómo funciona `default_cargo\script.lua` (`538` líneas, `19 KB`)
- En `onCreate()` (líneas `149–159`), spawnea entre el **50% y 100% de los contenedores de TODOS los terminales del mapa entero** desde el inicio.
- `onTick()` revisa cada 60 ticks (`check_timer > 60`) y `refillCargo()` mantiene todos los puertos llenos.

---

## 4. Plan exacto para la próxima sesión

### Prioridad 1 — Crear addon **`StormCargo Lite`** (virtualización / congelar y despertar)
Sin tocar los archivos originales de `rom\data\missions\default_cargo\`:
1. Leer líneas `201–310` de `rom\data\missions\default_cargo\script.lua` para preservar 100% la lógica de entregas y pagos.
2. Copiar a `%APPDATA%\Stormworks\data\missions\storm_cargo_lite\` (renombrando el addon en `playlist.xml`).
3. Modificar para:
   - **0 contenedores spawneados al crear el mundo** (solo guardar terminales/slots en `g_savedata`).
   - Al acercarse el jugador a `< 1000 m` de un terminal: spawnear sus contenedores reales.
   - Al alejarse a `> 1600 m`: despawnear solo los contenedores intactos (`< 25 m` de su `spawn_transform`); **nunca** despawnear contenedores recogidos / en transporte.
   - Añadir comandos `?cargo_stats` y `?cargo_clean` para diagnosticar/limpiar.
4. En partidas nuevas: desactivar `default_cargo` y activar **`StormCargo Lite`** (+ desactivar los addons pesados que no se usen: `dlc_zombies`, `default_railroad_signals`, `default_dock_bollards`, `default_oil_survey`, `default_fish_survey`, etc.).

### Prioridad 2 — Optimización rápida de Stormworks y `StormPad.exe`
1. En Stormworks: bajar `View Distance` de `8000 m` a `2500–3500 m`, `Shadow Resolution: Low`, `tree_quality="0"`, `monitor_quality="0"`, y medir `Logic (ms)` con **`F1`** en la partida real (sin vehículo vs. con vehículo principal).
2. Probar también separar física de render levantando `server64.exe` local (`127.0.0.1`) si se desea exprimir aún más los 4 hilos.
3. Optimizar `XInputReader` (1 Hz cuando desconectado) y `WindowMonitor` (cachear nombre de proceso por `HWND`) en `StormPad.exe`.
4. Verificar `StormPadAutoLaunch` en Playnite al abrir y cerrar Stormworks.

### Prioridad 3 — Calibración final con el mando Xbox físico
1. Captura del Workbench (`1280x720`) → fijar `radial_tools_norm_xy` exactos en `config\config.json`.
2. Probar `RT`/`LT`/`L3` en el Workbench y ajustar sensibilidades.

---

## 5. Prompt listo para retomar en la próxima sesión

```text
Estoy continuando el proyecto StormPad + Optimización de Stormworks (Ryzen 3 3200G) en:
D:\JUEGOS\STORMWORKS\Stormworks-Build-And-Rescue-AnkerGames\mando\PROYECTO STORMWORKS

Lee primero HANDOFF.md.
StormPad ya pasa 26/26 en --self-test (con simulador web /pad), funciona en vivo en los 4 modos
y ya tiene --exit-with-game, ajuste kRadialOpenSec=0.28f y extensión de Playnite instalada.
El diagnóstico confirmó que el único cuello es el hilo Logic (30.6 ms / 98-100%) y autosave tiene
873 vehículos y 3398 objetos.
Quiero seguir con:
1) Crear el addon StormCargo Lite (congelar/despertar contenedores por distancia sin romper pagos).
2) Optimizar el uso de CPU de StormPad.exe (XInput 1Hz cuando desconectado + cache HWND).
3) Verificar Playnite auto-launch/auto-exit y calibrar los 6 iconos del menú radial a 1280x720.
```
