# Roadmap (estado vivo)

## Hecho — v3.1.4 (en `main`, sin release público todavía)

**Switch**
- Cambio de skin de slot con **selector visual C00–C07** + **barra de progreso** en tiempo real (base 3.1.3).
- Copia **sincrónica** (arregla el crash de pantalla negra al cambiar de slot).
- **Renombrar perfiles** desde la consola (✎ en la cabecera) → `sd:/switch/UltimateModChanger/perfiles.txt`.
- **Scroll suave** con D-pad en la lista de mods.
- **Caché de medidas de texto** (rendimiento).
- **Barra de copia** pulida (reflejo + % más legible).
- Mensaje al **guardar/abrir Smash** sin leerse como fracaso.
- **Elegir skin del slot**: X cicla cuál skin queda cuando hay choque (reversible, solo desactiva).
- **Ayuda en pantalla**: botón "?" con todos los controles.

**PC (gestor)**
- Pestaña **Guardar** con resumen de validación + atajos de teclado (Ctrl+S, Ctrl+Tab).
- Renombrar perfiles ya existía (botón ⚙ Perfiles).

## Pendiente

**PC (gestor)**
- "Copiar a Base": **dedupe por contenido** (detectar el mismo mod con otro nombre) + **orden por fecha**.
- **Favoritos + notas** por mod (JSON al lado del gestor).
- **Rediseño HUD** de la pestaña Personajes (tipo Switch: entrar a un personaje y ver C00–C07 en grande).
- Dropdown de activar-al-instalar (quedó pendiente de aplicar).

**Switch**
- Extender el **scroll suave** a la grilla de personajes y demás listas.
- **Lanzar el juego** de forma confiable (o dejar el mensaje positivo si no se puede).
- Vista de **conflicto por archivo** (qué mod gana cada archivo).
- (Opcional) Favoritos/fijar — pedido como idea.

**Integración**
- (Opcional) **Sincronizar nombres de perfil** PC ↔ Switch.
- Bóveda `docs/` en Obsidian (esto).

## Reglas del proyecto (no romper)
- No crear versión nueva por cada arreglo: reusar la misma versión, repo limpio.
- No subir/publicar al repo sin aprobación; mockup/demo primero (sobre todo Switch).
- Nunca tocar plugins del sistema; nunca borrar (mover a `_REVISAR_Y_BORRAR`).
- Logo original siempre.
