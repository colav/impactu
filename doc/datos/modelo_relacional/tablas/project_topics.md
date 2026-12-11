# Tabla `project_topics`

Tópicos con los que se clasifica el proyecto.

- **Entidad:** [Proyectos](../er_projects.md)
- **Registros en la versión vigente:** 862.386
- **Clave:** `project_id`

## Columnas

| Columna | Tipo | Admite vacío | Descripción | Publicación |
|---|---|---|---|---|
| `project_id` | texto | no | Identificador ImpactU del registro de «Proyectos» al que pertenece la fila. Une con `project_id` de la tabla `projects`. | Sí |
| `topic_id` | texto | no | Identificador del tópico. Sirve para unir con el tema Tópicos. | Sí |
| `score` | número decimal | sí | Puntaje de relación con el tópico, entre 0 y 1. Mientras más alto, más fuerte la relación. | Sí |
| `is_primary` | sí/no (true/false) | no | Indica si es el tópico principal (true) o uno secundario (false). | Sí |

## Relaciones

- `project_id` une con `project_id` de [`projects`](projects.md) (muchas filas de esta tabla por cada registro de la principal).
- `topic_id` une con `topic_id` de [`topics`](topics.md).

[Volver a las tablas](README.md) · [Entidades](../er_general.md)
