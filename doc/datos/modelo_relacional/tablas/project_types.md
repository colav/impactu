# Tabla `project_types`

Tipo de proyecto según cada clasificación.

- **Entidad:** [Proyectos](../er_projects.md)
- **Registros en la versión vigente:** 1.532.108
- **Clave:** `project_id`

## Columnas

| Columna | Tipo | Admite vacío | Descripción | Publicación |
|---|---|---|---|---|
| `project_id` | texto | no | Identificador ImpactU del registro de «Proyectos» al que pertenece la fila. Une con `project_id` de la tabla `projects`. | Sí |
| `source` | texto | no | Clasificación que asigna el tipo. | Sí |
| `type` | texto | no | Tipo de proyecto. | Sí |
| `level` | número entero | sí | Nivel dentro de la jerarquía de la clasificación (0 es el más general). | Sí |
| `parent` | texto | sí | Tipo superior dentro de la jerarquía de la clasificación. | Sí |
| `code` | texto | sí | Código del tipo en la clasificación. | Sí |
| `class` | texto | sí | Clase o grupo del tipo en la clasificación. | Sí |

## Relaciones

- `project_id` une con `project_id` de [`projects`](projects.md) (muchas filas de esta tabla por cada registro de la principal).

[Volver a las tablas](README.md) · [Entidades](../er_general.md)
