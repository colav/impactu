# Tabla `works`

Productos de investigación: una fila por producto.

- **Entidad:** [Productos](../er_works.md)
- **Registros en la versión vigente:** 3.184.119
- **Clave:** `work_id`

## Columnas

| Columna | Tipo | Admite vacío | Descripción | Publicación |
|---|---|---|---|---|
| `work_id` | texto | no | Identificador ImpactU del producto. Es la llave para unir con las tablas relacionadas (autores, tópicos, tipos…). | Sí |
| `doi` | texto | sí | DOI del producto (identificador internacional de objetos digitales). | Sí |
| `year_published` | número entero | sí | Año de publicación. | Sí |
| `date_published` | fecha | sí | Fecha de publicación, cuando la fuente la informa completa. | Sí |
| `source_id` | texto | sí | Identificador ImpactU de la revista o fuente. Sirve para unir con el tema Fuentes. | Sí |
| `source_name` | texto | sí | Nombre de la revista o fuente donde se publicó. | Sí |
| `volume` | texto | sí | Volumen de la revista. | Sí |
| `issue` | texto | sí | Número de la revista. | Sí |
| `start_page` | texto | sí | Página inicial. | Sí |
| `end_page` | texto | sí | Página final. | Sí |
| `pages` | texto | sí | Páginas, por ejemplo «45-60». | Sí |
| `book_title` | texto | sí | Título del libro, para capítulos. | Sí |
| `publication_place` | texto | sí | Lugar de publicación. | Sí |
| `publisher_name` | texto | sí | Nombre de la editorial. | Sí |
| `dissemination_medium` | texto | sí | Medio de divulgación (por ejemplo impreso o electrónico). | Sí |
| `is_open_access` | sí/no (true/false) | sí | Indica si está disponible en acceso abierto. | Sí |
| `oa_status` | texto | sí | Ruta de acceso abierto: dorado, verde, híbrido, bronce, diamante o cerrado; «Desconocido» si no se pudo determinar. En el archivo sale con estos nombres en español. | Sí |
| `oa_status_source` | texto | sí | Fuente que informa el tipo de acceso abierto. | Sí |
| `oa_url` | texto | sí | Enlace donde se puede leer el producto en acceso abierto. | Sí |
| `has_repository_fulltext` | sí/no (true/false) | sí | Indica si hay texto completo disponible en un repositorio. | Sí |
| `apc_list_value` | número decimal | sí | Valor de lista del cargo por procesamiento de artículo (APC), en la moneda original. | Sí |
| `apc_list_currency` | texto | sí | Moneda del valor de lista del APC. | Sí |
| `apc_list_value_usd` | número decimal | sí | Valor de lista del APC, en dólares. | Sí |
| `apc_paid_value` | número decimal | sí | Valor pagado del APC, en la moneda original. | Sí |
| `apc_paid_currency` | texto | sí | Moneda del valor pagado del APC. | Sí |
| `apc_paid_value_usd` | número decimal | sí | Valor pagado por cargos de procesamiento de artículo (APC), en dólares. | Sí |
| `author_count` | número entero | no | Número de autores registrados. | Sí |
| `references_count` | número entero | sí | Número de referencias bibliográficas que cita el producto. | Sí |
| `citations_count_openalex` | número entero | sí | Número de citas según OpenAlex. | Sí |
| `citations_count_scholar` | número entero | sí | Número de citas según Google Scholar. | Sí |
| `primary_topic_id` | texto | sí | Identificador del tópico principal de la clasificación temática. Sirve para unir con el tema Tópicos. | Sí |
| `primary_topic_score` | número decimal | sí | Puntaje (entre 0 y 1) de la relación con el tópico principal. | Sí |
| `is_thesis` | sí/no (true/false) | sí | Indica si el producto es una tesis. Solo lo informan algunos repositorios; para clasificar por tipo use «Tipo de producto». Ya no es un filtro del visor. | Sí |
| `keywords` | lista de valores | no | Palabras clave. | Sí |
| `impactu_type` | texto | sí | Tipo de producto según la clasificación de ImpactU (por ejemplo artículo de revista, libro o tesis de posgrado). Queda vacío cuando el producto no tiene tipo. | Sí |
| `data_sources` | lista de valores | no | Fuentes de datos que aportaron información a este registro. | Sí |
| `updated_at` | fecha y hora | sí | Fecha y hora de la última actualización del registro en ImpactU. | Sí |

## Relaciones

- `source_id` une con `source_id` de [`sources`](sources.md).
- `primary_topic_id` une con `topic_id` de [`topics`](topics.md).

Tablas que se unen a esta:

- [`work_abstracts`](work_abstracts.md)
- [`work_author_affiliations`](work_author_affiliations.md)
- [`work_authors`](work_authors.md)
- [`work_citations_by_year`](work_citations_by_year.md)
- [`work_external_ids`](work_external_ids.md)
- [`work_external_urls`](work_external_urls.md)
- [`work_groups`](work_groups.md)
- [`work_minciencias_measurements`](work_minciencias_measurements.md)
- [`work_rankings`](work_rankings.md)
- [`work_references`](work_references.md)
- [`work_rights`](work_rights.md)
- [`work_subjects`](work_subjects.md)
- [`work_titles`](work_titles.md)
- [`work_topics`](work_topics.md)
- [`work_types`](work_types.md)

[Volver a las tablas](README.md) · [Entidades](../er_general.md)
