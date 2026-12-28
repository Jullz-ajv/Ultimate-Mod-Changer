# Bóveda del proyecto — Ultimate Mod Changer

Esta carpeta es la **base de conocimiento** del proyecto, pensada para abrirse como *vault* en Obsidian y mantenerse sincronizada por git (plugin **Obsidian Git**). Es la fuente única de verdad que comparten Andrés, GitHub y Claude.

## Cómo conectarla (Claude + GitHub + Obsidian)

1. **GitHub ↔ Claude**: ya conectado. Claude lee y actualiza estos `.md` cuando avanzamos en la app.
2. **Obsidian ↔ GitHub** (sin cuenta nueva, sin clave):
   - En Obsidian: *Open folder as vault* → elegí la carpeta del repo clonado (o solo `docs/`).
   - Instalá el plugin de comunidad **Obsidian Git** → te hace *pull/push* automático contra este repo.
   - Resultado: lo que Claude escribe aparece en tu Obsidian, y lo que anotás vos vuelve al repo y lo ve Claude.
3. **Diagramas**: en **Mermaid** (Obsidian y GitHub lo renderizan nativo).

> No se necesita cuenta de Obsidian ni Obsidian Sync. El puente es git.

## Índice

- [[arquitectura]] — cómo está construido el gestor PC y la app Switch, + modelo de datos de ARCropolis.
- [[roadmap]] — qué está hecho y qué falta (estado vivo).
- [[decisiones]] — decisiones de diseño y por qué.
- [[flujos]] — diagramas de los flujos clave (guardar/activar, cambio de slot).
