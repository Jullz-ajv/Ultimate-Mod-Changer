Este repositorio está conectado entre Claude, GitHub y Obsidian.

- Claude edita el código y los docs desde la nube y los sube a GitHub (main).
- Obsidian (plugin Git) hace pull automático al abrir y commit-and-sync cada 10 min.
- El auto-sync de Obsidian solo cubre la carpeta docs/ (glob docs/**): tus notas y diagramas se sincronizan solos; el código sigue pasando por tu aprobación vía Claude.

Flujo rápido: editás un doc acá -> se sube solo a GitHub -> Claude lo ve en la nube.

Setup verificado el 28-12-2026: sync automática funcionando.