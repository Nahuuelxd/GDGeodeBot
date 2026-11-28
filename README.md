# GDGeodeBot (Fase 1: Geode Mod Bridge)

**GDGeodeBot** es un mod nativo de **Geode SDK (C++)** para **Geometry Dash** que actúa como puente directo entre el motor del juego y un agente externo de IA (sin capturas de pantalla, sin OpenCV y sin simulación de teclas de Windows).

> **Estado actual (Fase 1):** Bridge verificable con estado del jugador, detección de modos/gravedad/velocidad/objetos cercanos, detección de muerte/reinicio/completado, interfaz de diagnóstico (`DebugOverlay`) e inyección directa de `PRESS` / `RELEASE` vía TCP localhost. El agente RL se implementará en una fase posterior.

---

## Versión objetivo

- **Geode SDK:** `v6.0.0`
- **Geometry Dash:** `2.2091` (Windows / macOS / Android / iOS)
- **Ubicación centralizada de versión:** `mod.json` y `src/compat/GdVersionConfig.hpp`

*(Si juegas en otra versión como `2.2074` o `2.208`, ajusta `mod.json` y revisa las notas en `docs/architecture.md`.)*

---

## Estructura del proyecto

```text
GDGeodeBot/
├── CMakeLists.txt
├── mod.json
├── LICENSE
├── README.md
├── docs/
│   └── architecture.md
├── tools/
│   └── test_bridge.py
└── src/
    ├── main.cpp
    ├── BotEngine.hpp / .cpp
    ├── compat/
    │   ├── GdVersionConfig.hpp
    │   └── GeodeAdapter.hpp
    ├── game/
    │   ├── PlayerState.hpp / .cpp
    │   └── GameState.hpp / .cpp
    ├── hooks/
    │   ├── PlayLayerHooks.cpp
    │   ├── GJBaseGameLayerHooks.cpp
    │   └── KeyboardHooks.cpp
    ├── objects/
    │   ├── GameObjectData.hpp
    │   ├── ObjectDetector.hpp / .cpp
    │   ...
    ├── input/
    │   ├── InputController.hpp / .cpp
    ├── bridge/
    │   ├── BridgeServer.hpp / .cpp
    └── debug/
        ├── DebugOverlay.hpp / .cpp
```

---

## Guía paso a paso (Windows)

### 1. Instalar Geometry Dash y Geode en el juego

1. Asegúrate de tener **Geometry Dash** instalado (por ejemplo en Steam).
2. Descarga el instalador oficial de Geode desde: [https://geode-sdk.org/install](https://geode-sdk.org/install)
3. Ejecuta el instalador y selecciona tu carpeta de Geometry Dash (`GeometryDash.exe`).
4. Abre Geometry Dash una vez para comprobar que aparece el botón de **Geode** en el menú principal. Ciérralo después.

---

### 2. Instalar herramientas de desarrollo

Necesitas estas 4 herramientas en Windows:

1. **Visual Studio 2022 (o Build Tools for Visual Studio 2022)**
   - Descarga desde [visualstudio.microsoft.com](https://visualstudio.microsoft.com/downloads/).
   - En el instalador marca la carga de trabajo: **Desarrollo para el escritorio con C++** (*Desktop development with C++*).
2. **CMake** (versión 3.21 o superior)
   - Descarga desde [cmake.org/download](https://cmake.org/download/).
   - Durante la instalación marca **"Add CMake to the system PATH"**.
3. **Git**
   - Descarga desde [git-scm.com](https://git-scm.com/).
4. **Geode CLI**
   - Descarga la última versión para Windows desde [github.com/geode-sdk/cli/releases](https://github.com/geode-sdk/cli/releases) (archivo `.msi` o `.exe`).
   - Instálalo y abre una nueva terminal (**PowerShell** o **CMD**).

Comprueba que todo quedó instalado ejecutando:

```powershell
cmake --version
git --version
geode --version
```

---

### 3. Instalar el Geode SDK y configurar el perfil

En PowerShell, ejecuta los comandos oficiales de Geode CLI:

```powershell
# 1. Descarga e instala el Geode SDK (por ejemplo en C:\GeodeSDK)
geode sdk install

# 2. Configura la ruta de tu Geometry Dash para poder instalar mods automáticamente
geode profile add default "C:\Program Files (x86)\Steam\steamapps\common\Geometry Dash\GeometryDash.exe"
```

*(Si tu Geometry Dash está en otra carpeta o disco, cambia esa ruta.)*

Comprueba que la variable de entorno `GEODE_SDK` quedó configurada:

```powershell
echo $env:GEODE_SDK
```

*(Si aparece vacío, cierra y vuelve a abrir PowerShell. Si sigue vacío, ejecuta `geode sdk set-version v6.0.0` o define `$env:GEODE_SDK` apuntando a la carpeta donde se instaló el SDK.)*

---

### 4. Compilar el mod (`GDGeodeBot.geode`)

Entra en la carpeta `GDGeodeBot` desde PowerShell y ejecuta:

```powershell
cd ruta\a\GDGeodeBot
geode build
```

Este comando configura CMake, descarga/usa los bindings de Geode, compila el C++ y empaqueta automáticamente el mod.

#### ¿Dónde aparece el archivo `.geode`?

Al terminar la compilación, el paquete generado aparece en la carpeta `build\` dentro de `GDGeodeBot`:

```text
GDGeodeBot\build\gdgeodebot.bridge.geode
```

Además, si configuraste tu perfil con `geode profile add`, `geode build` **copia automáticamente** ese `.geode` dentro de la carpeta de mods de Geometry Dash (`...\Geometry Dash\geode\mods\`).

#### Instalación manual (si prefieres copiarlo tú mismo)

1. Abre la carpeta de Geometry Dash (`...\Steam\steamapps\common\Geometry Dash\`).
2. Entra en `geode\mods\`.
3. Copia allí `gdgeodebot.bridge.geode`.

---

### 5. Comprobar dentro de Geometry Dash

1. Abre **Geometry Dash**.
2. Entra en el menú de **Geode** (botón inferior en el menú principal) y confirma que **GDGeodeBot** aparece en la lista de mods instalados y activados.
3. Entra en cualquier nivel (por ejemplo **Stereo Madness**).
4. Verás el **Debug Overlay** en la esquina superior izquierda.

#### Controles de teclado dentro de un nivel

| Tecla | Acción |
|---|---|
| **F3** | Mostrar / ocultar el **Debug Overlay** |
| **F4** | Activar / desactivar el control de entrada del bot (`Bot(F4): ON / OFF`) |
| **F5** | Desconectar inmediatamente cualquier cliente externo y liberar el input |

#### Lista de verificación de Fase 1

Dentro del nivel, comprueba en el Debug Overlay:
1. `Player X` y `Player Y` cambian al moverse el jugador.
2. `Vel X` y `Vel Y` cambian al caer o saltar.
3. `Ground` cambia entre `YES` y `NO` al saltar.
4. `Mode` cambia al entrar en portales (Cube, Ship, Ball, UFO, Wave, Robot, Spider, Swing).
5. `Gravity` cambia entre `NORMAL` e `INVERTED`.
6. `Speed` cambia según la velocidad (`SLOW`, `NORMAL`, `FAST`, `FASTER`, `FASTEST`).
7. `Nearby` muestra la cantidad de objetos cercanos detectados delante del jugador.
8. Al morir o reiniciar el nivel, `Deaths` y `Resets` aumentan.

---

### 6. Probar la comunicación externa (`PRESS` y `RELEASE`)

El mod abre un servidor local TCP en `127.0.0.1:49231` usando JSON línea por línea (**NDJSON**).

Con Geometry Dash abierto dentro de un nivel:

1. En una terminal, ejecuta el script de prueba incluido (requiere Python 3):

```powershell
python tools/test_bridge.py
```

2. Verás llegar en tiempo real las líneas `[STATE]` y `[EVENT]`.
3. Para permitir que el script envíe saltos al juego, escribe:

```text
> on
```
*(o pulsa **F4** dentro de Geometry Dash; el overlay mostrará `Bot(F4): ON`).*

4. Ahora prueba a enviar órdenes directas sin tocar el teclado del juego:
   - `tap` → envía `PRESS`, espera 120 ms y envía `RELEASE` (el cubo debe saltar).
   - `p` → mantiene `PRESS` (útil para Ship o mantener salto).
   - `r` → envía `RELEASE`.
   - `q` → libera el botón y desconecta limpiamente.

Si cierras el script bruscamente (`Ctrl+C`) o pulsas **F5**, el mod detecta la desconexión (o el timeout del watchdog de 500 ms) y **libera el input automáticamente** sin bloquear Geometry Dash.

---

## Cómo conectar un agente de IA / RL en la Fase 2

El puente es totalmente independiente del lenguaje del futuro agente (Python, PyTorch, Stable-Baselines3, etc.):

1. Conecta un socket TCP a `127.0.0.1:49231`.
2. Lee líneas JSON (`\n`):
   - Recibirás mensajes `"type": "state"` con posición, velocidades, modo, gravedad, velocidad, tamaño, dual, progreso y `nearby_objects`.
   - Recibirás mensajes `"type": "event"` inmediatos al morir (`death`), reiniciar (`reset`), cambiar de modo/gravedad o completar (`level_complete`).
3. Envía una línea JSON por decisión:
   - `{"action": "press"}`
   - `{"action": "hold"}`
   - `{"action": "release"}`
4. Si necesitas distinguir más objetos por `m_objectID` o `raw_object_type`, puedes añadir un archivo `object_catalog.json` en la carpeta de configuración del mod (`geode/config/gdgeodebot.bridge/object_catalog.json`). Consulta `docs/architecture.md` para ver todos los detalles.
