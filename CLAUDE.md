# CLAUDE.md

Guía corta para sesiones de Claude en Lore. Responde a Bruno en español. El README tiene los
diagramas completos; aquí sólo lo que hace falta para trabajar sin releer todo el repo.

## Antes de leer código: graphify

Bruno corre [graphify](https://github.com/safishamsi/graphify) en su Mac. Si existe
`graphify-out/` en la raíz:

1. Lee `graphify-out/GRAPH_REPORT.md` (nodos centrales y conexiones) antes de abrir archivos.
2. Usa `/graphify query "..."`, `/graphify path "A" "B"` o `/graphify explain "Clase"` para
   ubicar lo que necesitas, y abre sólo esos archivos.
3. Si el grafo parece viejo (falta un archivo que sí existe), dilo y sigue con `grep`; Bruno lo
   regenera con `/graphify . --update`.

`graphify-out/` no se versiona; en una sesión en la nube no va a estar.

## Arquitectura

- `Lore/` es el motor (StaticLib, `namespace Lore`). `Sandbox/` es el juego/app de pruebas.
  `Tests/` es `MazeTests`, consola sin ventana ni GPU (`LORE_HEADLESS`).
- `Lore/src/Lore/Core/JobSystem.*`: pool de hilos, `Submit`/`JobHandle`, `ParallelFor`.
- `Lore/src/Lore/Scene/`: `Scene` (ciclo `OnLoad` en un hilo, sólo CPU; `OnAttach` en el hilo
  principal crea recursos GPU), `SceneManager` (es un `Layer`; `SetScene` / `LoadAsync`),
  `LoadingScene` (barra de progreso), `LoadContext` (progreso y cancelación).
- `Lore/src/Lore/ProcGen/Maze/`: `Grid`/`Grid3D`, `Cell`/`Cell3D`, BinaryTree, Sidewinder,
  Wilsons. Con semilla (`Maze::Random`): misma semilla, mismo laberinto.
- `Lore/src/Lore/World/`: `VoxelGrid` (grid denso; `CastToVoxels` convierte el laberinto en
  cueva con espeleotemas), `SVO` (`SVOBuilder` de abajo hacia arriba, paralelo),
  `VoxelRenderer` (ray marcher del SVO en compute), `VoxelShaderTypes.h` (struct `FrameData`
  compartido entre C++ y GLSL).
- `Lore/src/Lore/Renderer/`: interfaces; `Platform/OpenGL` (Windows) y `Platform/Metal`
  (Mac, `.mm`) las implementan. `Platform/Windows` y `Platform/Mac` son ventana e input (GLFW).
- `Sandbox/src/Scenes/`: `MazeScene` (genera y dibuja), `MazeScene_ImGui.cpp` (paneles),
  `SandboxSession` (lo que sobrevive entre escenas: renderer, cámara, valores de UI).
- El cuello de botella de generación es `VoxelGrid::CastToVoxels` (~9 s en Debug para un
  laberinto 20³), no el SVO.

## Compilar y correr

macOS (ARM64, Metal; Apple dejó OpenGL en 4.1, sin compute):

```bash
./Scripts/Macos/Main/Bootstrap.sh     # premake -> Makefile (sólo la primera vez)
make config=debug -j8                  # también: MazeTests
./Sandbox/bin/Debug-macosx-AARCH64/Sandbox/Sandbox   # siempre desde la raíz del repo
```

- Después de mover o renombrar archivos fuente: `rm -rf bin-int Sandbox/bin-int Lore/bin-int`
  (los `.d` viejos apuntan a rutas que ya no existen).
- El render scale por defecto es 0.5 en Retina (puntos/píxeles).

Windows (OpenGL 4.6 compat, GLSL 460): `WindowsSetupPremake.bat`, luego
`WindowsSetupProject.bat`, abrir la solución en Visual Studio; `Sandbox` es el startup project.

Pruebas sin GPU (lo mismo que corre CI en `.github/workflows/tests.yml`, con ASan y TSan):

```bash
git submodule update --init Lore/vendor/spdlog Lore/vendor/glm
g++ -std=c++20 -O1 -pthread -DLORE_HEADLESS -ITests/src -ILore/src \
    -ILore/vendor/spdlog/include -ILore/vendor/glm \
    Tests/src/*.cpp Lore/src/Lore/Log.cpp Lore/src/Lore/Core/JobSystem.cpp \
    Lore/src/Lore/ProcGen/Maze/Base/*.cpp Lore/src/Lore/ProcGen/Maze/Algorithms/*.cpp \
    Lore/src/Lore/World/SVO.cpp Lore/src/Lore/World/VoxelGrid.cpp \
    -o maze-tests && ./maze-tests
```

En una sesión en la nube (Linux, sin GPU) sólo compilan las pruebas y los shaders; el Sandbox
se prueba en la Mac de Bruno.

## Shaders (una sola fuente, SPIR-V)

- Se escriben en GLSL 460 en `Sandbox/src/Shaders/src/` (hoy `VoxelTrace.comp`).
- `python3 Scripts/CompileShaders.py [--force] [--check]` genera en `Sandbox/src/Shaders/bin/`:
  `.gl.spv` (OpenGL con `GL_ARB_gl_spirv`), `.gl.glsl` (respaldo) y `.metal` (spirv-cross).
  Premake lo llama antes de compilar el Sandbox. Herramientas: `brew install glslang
  spirv-cross` (Mac), Vulkan SDK (Windows), `apt install glslang-tools spirv-cross` (Linux).
- Los generados se versionan. No los edites a mano; edita la fuente y recompila.
- Los datos por frame van en el UBO `FrameData` (`Lore/World/VoxelShaderTypes.h`). Si cambias
  el struct, cambia sólo ese header: lo incluyen C++ y el shader.
- **No pases el SPIR-V de Metal por `spirv-opt -O`.** Se probó y el ray marcher quedó ~45%
  más lento en Metal (commit 82c9871). Los shaders `Main.*` del blit siguen escritos a mano en
  `Shaders/OpenGL` y `Shaders/Metal`.

## Medir rendimiento

- `LORE_LOG_FPS=1` registra el FPS promedio cada 2 s. En Mac, `LORE_NO_VSYNC=1` quita el tope
  de vsync.
- La pantalla principal de Bruno es externa a 60 Hz y la GPU baja de frecuencia a 60 FPS:
  compara medianas sólo de muestras rápidas (FPS > 100), con `LORE_NO_VSYNC=1`.

## Convenciones

- Tabs (ancho 4), LF, UTF-8 (`.editorconfig`). Miembros con `m_`, estáticos con `s_`.
- Logs con `LR_CORE_*` (motor) y `LR_*` (cliente); asserts con `LR_CORE_ASSERT` / `LR_ASSERT`.
- Comentarios y mensajes de commit en español.
- Rama por defecto: `grade-project`. Una rama por tarea; Bruno trabaja en su checkout de
  `/Users/brunovitte/dev/Lore` sin worktrees extra.
- En la Mac de Bruno, `git push` por SSH se cuelga; usa HTTPS.
