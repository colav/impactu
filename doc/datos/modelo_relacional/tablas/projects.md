# Tabla `projects`

Proyectos de investigación: una fila por proyecto.

- **Entidad:** [Proyectos](../er_projects.md)
- **Registros en la versión vigente:** 651.168
- **Clave:** `project_id`

## Columnas

| Columna | Tipo | Admite vacío | Descripción | Publicación |
|---|---|---|---|---|
| `project_id` | texto | no | Identificador ImpactU del proyecto. Es la llave para unir con las tablas relacionadas. | Sí |
| `abstract` | texto | sí | Texto del resumen. | Sí |
| `date_init` | fecha | sí | Fecha de inicio. | Sí |
| `date_end` | fecha | sí | Fecha de fin. | Sí |
| `year_init` | número entero | sí | Año de inicio. | Sí |
| `year_end` | número entero | sí | Año de fin. | Sí |
| `author_count` | número entero | no | Número de participantes registrados. | Sí |
| `primary_topic_id` | texto | sí | Identificador del tópico principal de la clasificación temática. Sirve para unir con el tema Tópicos. | Sí |
| `primary_topic_score` | número decimal | sí | Puntaje (entre 0 y 1) de la relación con el tópico principal. | Sí |
| `data_sources` | lista de valores | no | Fuentes de datos que aportaron información a este registro. | Sí |
| `updated_at` | fecha y hora | sí | Fecha y hora de la última actualización del registro en ImpactU. | Sí |

## Relaciones

- `primary_topic_id` une con `topic_id` de [`topics`](topics.md).

Tablas que se unen a esta:

- [`project_author_affiliations`](project_author_affiliations.md)
- [`project_authors`](project_authors.md)
- [`project_external_ids`](project_external_ids.md)
- [`project_external_urls`](project_external_urls.md)
- [`project_groups`](project_groups.md)
- [`project_rankings`](project_rankings.md)
- [`project_titles`](project_titles.md)
- [`project_topics`](project_topics.md)
- [`project_types`](project_types.md)

[Volver a las tablas](README.md) · [Entidades](../er_general.md)
