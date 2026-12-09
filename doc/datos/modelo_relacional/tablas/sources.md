# Tabla `sources`

Revistas, repositorios y demás fuentes de publicación: una fila por fuente.

- **Entidad:** [Fuentes](../er_sources.md)
- **Registros en la versión vigente:** 361.603
- **Clave:** `source_id`

## Columnas

| Columna | Tipo | Admite vacío | Descripción | Publicación |
|---|---|---|---|---|
| `source_id` | texto | no | Identificador ImpactU de la fuente. Es la llave para unir con las tablas relacionadas y con «Productos». | Sí |
| `name` | texto | sí | Nombre de la revista o fuente. | Sí |
| `publisher_id` | texto | sí | Identificador de la editorial. | Sí |
| `publisher_name` | texto | sí | Nombre de la editorial. | Sí |
| `publisher_country_code` | texto | sí | País de la editorial, con el código de dos letras. | Sí |
| `oa_status` | texto | sí | Tipo de acceso abierto (por ejemplo oro, verde, híbrido o cerrado). | Sí |
| `oa_status_source` | texto | sí | Fuente que informa el tipo de acceso abierto. | Sí |
| `is_open_access` | sí/no (true/false) | sí | Indica si está disponible en acceso abierto. | Sí |
| `is_diamond` | sí/no (true/false) | sí | Indica si es de acceso abierto «diamante» (sin costo para autores ni lectores). | Sí |
| `open_access_start_year` | número entero | sí | Año desde el que la fuente es de acceso abierto. | Sí |
| `apc_usd` | número decimal | sí | Cargo por procesamiento de artículo (APC) en dólares. | Sí |
| `apc_charges` | número decimal | sí | Cargo por procesamiento de artículo (APC), en la moneda original. | Sí |
| `apc_currency` | texto | sí | Moneda del cargo APC. | Sí |
| `publication_time_weeks` | número entero | sí | Semanas que tarda la fuente en publicar un artículo, según lo que informa. | Sí |
| `plagiarism_detection` | sí/no (true/false) | sí | Indica si la fuente usa detección de plagio. | Sí |
| `copyright_author_retains` | sí/no (true/false) | sí | Indica si el autor conserva los derechos de autor. | Sí |
| `copyright_url` | texto | sí | Enlace a la política de derechos de autor. | Sí |
| `has_waiver` | sí/no (true/false) | sí | Indica si ofrece exención del APC. | Sí |
| `waiver_url` | texto | sí | Enlace a la política de exención del APC. | Sí |
| `scimago_best_quartile` | texto | sí | Mejor cuartil de la fuente en Scimago (Q1 es el más alto). | Sí |
| `products_count` | número entero | sí | Número de productos de ImpactU publicados en la fuente. | Sí |
| `works_count` | número entero | sí | Número de productos de la fuente según la fuente de datos. | Sí |
| `global_products_count` | número entero | sí | Número total de productos de la fuente en todo el mundo, no solo en ImpactU. | Sí |
| `global_citations_count` | número entero | sí | Número total de citas de la fuente en todo el mundo. | Sí |
| `citations_count_openalex` | número entero | sí | Número de citas según OpenAlex. | Sí |
| `keywords` | lista de valores | no | Palabras clave. | Sí |
| `languages` | lista de valores | no | Idiomas en los que publica. | Sí |
| `review_processes` | lista de valores | no | Procesos de revisión que declara la fuente (por ejemplo revisión por pares). | Sí |
| `abbreviations` | lista de valores | no | Abreviaturas o siglas. | Sí |
| `data_sources` | lista de valores | no | Fuentes de datos que aportaron información a este registro. | Sí |
| `updated_at` | fecha y hora | sí | Fecha y hora de la última actualización del registro en ImpactU. | Sí |

## Tablas que se unen a esta

- [`source_external_ids`](source_external_ids.md)
- [`source_external_urls`](source_external_urls.md)
- [`source_licenses`](source_licenses.md)
- [`source_names`](source_names.md)
- [`source_rankings`](source_rankings.md)
- [`source_subjects`](source_subjects.md)
- [`source_topics`](source_topics.md)
- [`source_types`](source_types.md)

[Volver a las tablas](README.md) · [Entidades](../er_general.md)
