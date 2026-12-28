# Decisiones de diseño

- **Copia de slot sincrónica**: hacerla en hilos causaba acceso concurrente a la SD → pantalla negra. Se dejó sincrónica con barra de progreso por archivo.
- **Nunca borrar archivos**: todo lo que se "saca" va a `_REVISAR_Y_BORRAR` (en la SD) o `_respaldos_gestor/` (presets). Reversible.
- **No tocar plugins del sistema** (ssbu_online_deluxe, ssbusync, TrainingModpack, skyline/ARCropolis). Solo se tocan plugins de mods problemáticos, y moviéndolos.
- **Nombres de perfil = etiqueta local**, no se renombra la carpeta real de ARCropolis (eso rompería la cuenta). PC los guarda en `umc_config.json`; Switch en `perfiles.txt` en la SD. Hoy son independientes.
- **Resolver choque desactiva, no borra**: deja 1 skin activa y desmarca el resto (se pueden reactivar). En la pantalla de personaje, X cicla cuál queda.
- **Versionado**: no moverse de versión por cada arreglo; reusar/reescribir. Release público solo tras probar en consola.
- **Switch sin compilar localmente**: no hay devkitPro en el entorno de Claude; la compilación la hace CI (`build.yml`). El binario real solo queda en `dist/` cuando el build corre en `main`.

## Notas técnicas sueltas
- `hash_mod` hashea la ruta completa `sd:/ultimate/mods/<nombre>` (ver [[arquitectura]]).
- ARCropolis **auto-activa** carpetas de mod nuevas en el preset activo (causa de que se acumulen mods).
- Crash de arranque del juego = casi siempre un `plugin.nro` de un mod incompatible, no la cantidad de mods.
