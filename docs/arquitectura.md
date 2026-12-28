# Arquitectura

Dos apps que operan sobre **la misma config de ARCropolis en la SD**:

- **Gestor PC** (`pc/` + el gestor personal de Andrés `gestor_mods.py`): Python + Tkinter, Windows.
- **App Switch** (`source/`): C++ + SDL2, homebrew `.nro`. Archivos: `main.cpp`, `core.hpp`, `red.hpp`.

```mermaid
flowchart TD
    SD["SD de la Switch\nultimate/arcropolis/config/..."]
    PC["Gestor PC\n(Python / Tkinter)"]
    NRO["App Switch\n(.nro / C++ / SDL2)"]
    GB["GameBanana\n(descarga de mods)"]
    PC -->|lee y escribe| SD
    NRO -->|lee y escribe| SD
    GB -->|mods| PC
    GB -->|mods| NRO
    SD -->|presets = hashes| JUEGO["Smash + ARCropolis"]
```

## Modelo de datos de ARCropolis (en la SD)

Config por cuenta de consola: `ultimate/arcropolis/config/<usuario>/<prof>/`

- `workspace` — nombre del workspace activo (texto plano).
- `workspace_list` — JSON: nombre de workspace → archivo de preset.
- Archivos de preset — JSON con un array de **hashes** de mods.
- `mod_cache`, `conflicts.json`.
- `_respaldos_gestor/` — respaldos que hace el gestor antes de escribir.

Los mods viven en `ultimate/mods/<nombre_del_mod>/` con estructura LayeredFS
(`fighter/<pj>/model/body/cNN/...`, `ui/replace/chara/...`, `sound/...`, a veces `config.json` y `plugin.nro`).

### Hash de un mod (confirmado)

```
ruta = ("sd:/ultimate/mods/" + nombre).encode("utf-8")
hash_mod(nombre) = (len(ruta) << 32) | zlib.crc32(ruta)
```

Hashea la **ruta completa**, no solo el nombre. Un preset es la lista de estos hashes.

## Gestor PC — pestañas

- **Perfiles** — lista de mods del workspace, marcar/desmarcar, choques en rojo.
- **Personajes** — grilla C00–C07 por luchador, choques, slots libres. (Pendiente: rediseño tipo HUD.)
- **Copiar del PC** — trae mods de la base del PC a la SD. (Pendiente: dedupe por contenido + orden por fecha.)
- **Limpieza** — huérfanos, plugins problemáticos.
- **Guardar** — resumen de validación (activos, peso, choques, huérfanos) + guardar con teclado (Ctrl+S, Ctrl+Tab).
- **Diagnóstico**.
- Botón **⚙ Perfiles** — nombra cada consola/cuenta; se guarda en `umc_config.json`.

## App Switch — pantallas y controles

- Pantallas: Personajes (grilla), Mods, Escenarios, Perfiles (workspaces), Cambio de slot, GameBanana, Changelog, **Ayuda (overlay "?")**.
- Cuentas de consola: se cambian con **L/R**; nombre editable con el **✎** (se guarda en `sd:/switch/UltimateModChanger/perfiles.txt`).
- Funciones: cambio de skin de slot con selector visual + barra de progreso, favoritos (StickL), buscar (StickR), random (Y), filtro (X), modo online/nextendo, sacar plugins a `_REVISAR_Y_BORRAR`, scroll suave (lista de mods).

## Build / CI

- `build.yml` → compila el `.nro` (contenedor devkitPro). El job `publicar` commitea `dist/UltimateModChanger.nro` cuando corre en `main`.
- `build-windows.yml` → el `.exe` es el Python (`pc/mod_changer_portable.py`) empaquetado con PyInstaller.
- `release.yml` → manual; sube lo que haya en `dist/` a un release.
- Versión en `Makefile` → `APP_VERSION` (actual: 3.1.4).
