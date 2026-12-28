# Flujos

## Guardar y activar un perfil (Switch)

```mermaid
flowchart TD
    A["Marcar / desmarcar mods"] --> B{"¿Hay cambios?"}
    B -->|sí, botón + brilla| C["Guardar (+)"]
    C --> D["Respaldo del preset\n(_respaldos_gestor)"]
    D --> E["Escribe el preset\n= hashes de los mods marcados"]
    E --> F{"¿Activar este workspace?"}
    F -->|sí| G["Reescribe 'workspace'"]
    G --> H["Abrir Smash\n(carga el set al reabrir)"]
    B -->|no| Z["Nada que guardar"]
```

## Cambiar una skin de slot (Switch)

```mermaid
flowchart TD
    A["Elegir skin"] --> B["Elegir slot destino\nC00–C07 (selector visual)"]
    B --> C["Copia sincrónica\ncon barra de progreso"]
    C --> D["Activa la copia\ny desactiva el original"]
    D --> E["Guardar"]
```

## Resolver choque en un slot (Switch, pantalla de personaje)

```mermaid
flowchart LR
    A["Slot con choque (rojo)"] --> B["X: deja 1 skin activa\ny desactiva las otras"]
    B --> C["X otra vez:\ncicla cuál queda"]
    C --> D["Reversible:\nse pueden reactivar"]
```

> El input del electric de Kazuya **no** vive acá 😄 — eso es tema de manos, no de la app.
