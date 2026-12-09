# Tabla `patents`

Patentes y solicitudes de patente: una fila por patente.

- **Entidad:** [Patentes](../er_patents.md)
- **Registros en la versión vigente:** 7.756
- **Clave:** `patent_id`

## Columnas

| Columna | Tipo | Admite vacío | Descripción | Publicación |
|---|---|---|---|---|
| `patent_id` | texto | no | Identificador ImpactU de la patente. Es la llave para unir con las tablas relacionadas. | Sí |
| `jurisdiction` | texto | sí | Oficina o país donde se tramita la patente. | Sí |
| `date_filed` | fecha | sí | Fecha de la solicitud. | Sí |
| `year_filed` | número entero | sí | Año de la solicitud. | Sí |
| `date_published` | fecha | sí | Fecha de publicación. | Sí |
| `year_published` | número entero | sí | Año de publicación. | Sí |
| `author_count` | número entero | no | Número de inventores registrados. | Sí |
| `primary_topic_id` | texto | sí | Identificador del tópico principal de la clasificación temática. Sirve para unir con el tema Tópicos. | Sí |
| `primary_topic_score` | número decimal | sí | Puntaje (entre 0 y 1) de la relación con el tópico principal. | Sí |
| `data_sources` | lista de valores | no | Fuentes de datos que aportaron información a este registro. | Sí |
| `updated_at` | fecha y hora | sí | Fecha y hora de la última actualización del registro en ImpactU. | Sí |

## Relaciones

- `primary_topic_id` une con `topic_id` de [`topics`](topics.md).

Tablas que se unen a esta:

- [`patent_abstracts`](patent_abstracts.md)
- [`patent_applicants`](patent_applicants.md)
- [`patent_author_affiliations`](patent_author_affiliations.md)
- [`patent_authors`](patent_authors.md)
- [`patent_external_ids`](patent_external_ids.md)
- [`patent_external_urls`](patent_external_urls.md)
- [`patent_groups`](patent_groups.md)
- [`patent_rankings`](patent_rankings.md)
- [`patent_titles`](patent_titles.md)
- [`patent_topics`](patent_topics.md)
- [`patent_types`](patent_types.md)

[Volver a las tablas](README.md) · [Entidades](../er_general.md)
