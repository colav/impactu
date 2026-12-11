# Tabla `project_rankings`

Clasificaciones del proyecto.

- **Entidad:** [Proyectos](../er_projects.md)
- **Registros en la versión vigente:** 576.051
- **Clave:** `project_id`

## Columnas

| Columna | Tipo | Admite vacío | Descripción | Publicación |
|---|---|---|---|---|
| `project_id` | texto | no | Identificador ImpactU del registro de «Proyectos» al que pertenece la fila. Une con `project_id` de la tabla `projects`. | Sí |
| `source` | texto | no | Sistema de clasificación. | Sí |
| `rank` | texto | sí | Clasificación o categoría obtenida, según la fuente indicada. | Sí |
| `level` | número entero | sí | Nivel de la clasificación. | Sí |
| `date` | fecha | sí | Fecha de la clasificación. | Sí |

## Relaciones

- `project_id` une con `project_id` de [`projects`](projects.md) (muchas filas de esta tabla por cada registro de la principal).

[Volver a las tablas](README.md) · [Entidades](../er_general.md)
