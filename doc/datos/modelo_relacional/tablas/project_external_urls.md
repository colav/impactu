# Tabla `project_external_urls`

Enlaces del proyecto.

- **Entidad:** [Proyectos](../er_projects.md)
- **Registros en la versión vigente:** 1.000.449
- **Clave:** `project_id`

## Columnas

| Columna | Tipo | Admite vacío | Descripción | Publicación |
|---|---|---|---|---|
| `project_id` | texto | no | Identificador ImpactU del registro de «Proyectos» al que pertenece la fila. Une con `project_id` de la tabla `projects`. | Sí |
| `source` | texto | no | Origen del enlace. | Sí |
| `url` | texto | no | Dirección web. | Sí |

## Relaciones

- `project_id` une con `project_id` de [`projects`](projects.md) (muchas filas de esta tabla por cada registro de la principal).

[Volver a las tablas](README.md) · [Entidades](../er_general.md)
