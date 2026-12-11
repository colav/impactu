# Fuentes (revistas y otras)

Revistas, repositorios y demás fuentes donde se publican los productos. Cada fila es una fuente.

Cada archivo se identifica con la clave `source_id`. Las columnas de la tabla de abajo llevan el mismo nombre que verá en el archivo CSV.

## Archivos de descarga

| Archivo | Qué contiene |
|---|---|
| `impactu_fuentes_<filtros>_<fecha>.csv` | Una fila por registro de «Fuentes (revistas y otras)». |
| `impactu_fuentes_source_names_<filtros>_<fecha>.csv` | Nombres de la fuente en distintos idiomas y fuentes. Se une con el archivo principal por `source_id`. |
| `impactu_fuentes_source_external_ids_<filtros>_<fecha>.csv` | Identificadores de la fuente en otros sistemas (por ejemplo ISSN). Se une con el archivo principal por `source_id`. |
| `impactu_fuentes_source_types_<filtros>_<fecha>.csv` | Tipo de fuente (revista, repositorio, libro…). Se une con el archivo principal por `source_id`. |
| `impactu_fuentes_source_licenses_<filtros>_<fecha>.csv` | Licencias con las que la fuente publica sus contenidos. Se une con el archivo principal por `source_id`. |
| `impactu_fuentes_source_rankings_<filtros>_<fecha>.csv` | Clasificaciones de la fuente en índices como Scimago o Publindex, por categoría y período. Se une con el archivo principal por `source_id`. |
| `impactu_fuentes_source_external_urls_<filtros>_<fecha>.csv` | Enlaces de la fuente (por ejemplo su sitio web). Se une con el archivo principal por `source_id`. |

`<filtros>` y `<fecha>` los pone el visor: los filtros que usó y la fecha de corte de los datos.

## Archivo principal: `impactu_fuentes_<filtros>_<fecha>.csv`

| Columna | Etiqueta en el visor | Tipo | Descripción | Ejemplo |
|---|---|---|---|---|
| `source_id` | ID ImpactU | identificador | Identificador ImpactU de la fuente. Es la llave para unir con las tablas relacionadas y con «Productos». |  |
| `title` | Título | texto | Título del registro; la descarga lo incluye siempre. |  |
| `name` | Nombre | texto | Nombre de la revista o fuente. | `Revista de Ejemplo` |
| `publisher_name` | Editorial | texto | Nombre de la editorial. | `Editorial de Ejemplo` |
| `publisher_country_code` | País de la editorial | texto | País de la editorial, con el código de dos letras. |  |
| `is_open_access` | Acceso abierto | sí/no (true/false) | Indica si está disponible en acceso abierto. | `true` |
| `oa_status` | Tipo de acceso abierto | texto | Tipo de acceso abierto (por ejemplo oro, verde, híbrido o cerrado). |  |
| `is_diamond` | Diamante | sí/no (true/false) | Indica si es de acceso abierto «diamante» (sin costo para autores ni lectores). | `true` |
| `scimago_best_quartile` | Mejor cuartil Scimago | texto | Mejor cuartil de la fuente en Scimago (Q1 es el más alto). | `Q2` |
| `apc_usd` | APC (USD) | número decimal | Cargo por procesamiento de artículo (APC) en dólares. | `0.85` |
| `has_waiver` | Tiene exención de APC | sí/no (true/false) | Indica si ofrece exención del APC. | `true` |
| `products_count` | Productos en ImpactU | número entero | Número de productos de ImpactU publicados en la fuente. | `12` |
| `citations_count_openalex` | Citas (OpenAlex) | número entero | Número de citas según OpenAlex. | `12` |
| `open_access_start_year` | Año de inicio del acceso abierto | número entero | Año desde el que la fuente es de acceso abierto. | `12` |
| `publication_time_weeks` | Semanas hasta publicación | número entero | Semanas que tarda la fuente en publicar un artículo, según lo que informa. | `12` |
| `languages` | Idiomas | lista de valores | Idiomas en los que publica. | `(varios valores)` |
| `keywords` | Palabras clave | lista de valores | Palabras clave. | `(varios valores)` |
| `data_sources` | Fuentes de datos | lista de valores | Fuentes de datos que aportaron información a este registro. | `(varios valores)` |
| `publisher_id` | ID de la editorial | identificador | Identificador de la editorial. |  |
| `oa_status_source` | Fuente del tipo de acceso abierto | texto | Fuente que informa el tipo de acceso abierto. |  |
| `apc_charges` | Costo de publicación (APC) | número decimal | Cargo por procesamiento de artículo (APC), en la moneda original. | `0.85` |
| `apc_currency` | Moneda del costo de publicación | texto | Moneda del cargo APC. |  |
| `plagiarism_detection` | ¿Detección de plagio? | sí/no (true/false) | Indica si la fuente usa detección de plagio. | `true` |
| `copyright_author_retains` | ¿El autor conserva los derechos? | sí/no (true/false) | Indica si el autor conserva los derechos de autor. | `true` |
| `copyright_url` | Enlace de derechos de autor | texto | Enlace a la política de derechos de autor. |  |
| `waiver_url` | Enlace de exención | texto | Enlace a la política de exención del APC. |  |
| `works_count` | Productos registrados en la fuente | número entero | Número de productos de la fuente según la fuente de datos. | `12` |
| `global_products_count` | Productos en el mundo | número entero | Número total de productos de la fuente en todo el mundo, no solo en ImpactU. | `12` |
| `global_citations_count` | Citas en el mundo | número entero | Número total de citas de la fuente en todo el mundo. | `12` |
| `review_processes` | Procesos de revisión | lista de valores | Procesos de revisión que declara la fuente (por ejemplo revisión por pares). | `(varios valores)` |
| `abbreviations` | Abreviaturas | lista de valores | Abreviaturas o siglas. | `(varios valores)` |

## Tabla relacionada: `impactu_fuentes_source_names_<filtros>_<fecha>.csv`

Nombres de la fuente en distintos idiomas y fuentes.

| Columna | Etiqueta en el visor | Tipo | Descripción | Ejemplo |
|---|---|---|---|---|
| `source_id` | ID ImpactU | identificador | Identificador ImpactU del registro de «Fuentes (revistas y otras)» al que pertenece la fila. Une con la columna source_id del archivo principal. |  |
| `name` | Nombre | texto | Nombre de la fuente. |  |
| `lang` | Idioma | texto | Idioma del texto, con el código de dos letras (es, en, pt…). | `es` |
| `source` | Fuente | texto | Fuente de datos de la que viene este registro (por ejemplo OpenAlex, Minciencias o ORCID). |  |

## Tabla relacionada: `impactu_fuentes_source_external_ids_<filtros>_<fecha>.csv`

Identificadores de la fuente en otros sistemas (por ejemplo ISSN).

| Columna | Etiqueta en el visor | Tipo | Descripción | Ejemplo |
|---|---|---|---|---|
| `source_id` | ID ImpactU | identificador | Identificador ImpactU del registro de «Fuentes (revistas y otras)» al que pertenece la fila. Une con la columna source_id del archivo principal. |  |
| `source` | Fuente | texto | Sistema que asigna el identificador. |  |
| `id` | Identificador | identificador | Identificador de la fuente en ese sistema. | `0000-0000` |

## Tabla relacionada: `impactu_fuentes_source_types_<filtros>_<fecha>.csv`

Tipo de fuente (revista, repositorio, libro…).

| Columna | Etiqueta en el visor | Tipo | Descripción | Ejemplo |
|---|---|---|---|---|
| `source_id` | ID ImpactU | identificador | Identificador ImpactU del registro de «Fuentes (revistas y otras)» al que pertenece la fila. Une con la columna source_id del archivo principal. |  |
| `source` | Clasificación | texto | Clasificación que asigna el tipo. |  |
| `type` | Tipo | texto | Tipo de fuente. |  |

## Tabla relacionada: `impactu_fuentes_source_licenses_<filtros>_<fecha>.csv`

Licencias con las que la fuente publica sus contenidos.

| Columna | Etiqueta en el visor | Tipo | Descripción | Ejemplo |
|---|---|---|---|---|
| `source_id` | ID ImpactU | identificador | Identificador ImpactU del registro de «Fuentes (revistas y otras)» al que pertenece la fila. Une con la columna source_id del archivo principal. |  |
| `type` | Licencia | texto | Licencia (por ejemplo CC BY). |  |
| `url` | Enlace | texto | Enlace al texto de la licencia. |  |
| `by` | Atribución (BY) | sí/no (true/false) | La licencia exige atribución (BY). | `true` |
| `nc` | No comercial (NC) | sí/no (true/false) | La licencia no permite uso comercial (NC). | `true` |
| `nd` | Sin derivadas (ND) | sí/no (true/false) | La licencia no permite obras derivadas (ND). | `true` |
| `sa` | Compartir igual (SA) | sí/no (true/false) | La licencia exige compartir igual (SA). | `true` |

## Tabla relacionada: `impactu_fuentes_source_rankings_<filtros>_<fecha>.csv`

Clasificaciones de la fuente en índices como Scimago o Publindex, por categoría y período.

| Columna | Etiqueta en el visor | Tipo | Descripción | Ejemplo |
|---|---|---|---|---|
| `source_id` | ID ImpactU | identificador | Identificador ImpactU del registro de «Fuentes (revistas y otras)» al que pertenece la fila. Une con la columna source_id del archivo principal. |  |
| `source` | Índice | texto | Índice o sistema de clasificación. |  |
| `category_name` | Categoría | texto | Categoría temática o del índice en la que se clasifica la fuente. |  |
| `rank` | Clasificación | texto | Posición o categoría que obtiene la fuente (por ejemplo Q1 o A1). |  |
| `from_date` | Desde | fecha | Inicio del período de vigencia. | `2020-05-17` |
| `to_date` | Hasta | fecha | Fin del período de vigencia. | `2020-05-17` |
| `rank_order` | Orden en la clasificación | número entero | Número para ordenar las categorías de la clasificación (menor es mejor). | `12` |
| `issn` | ISSN | texto | ISSN con el que se hizo la clasificación. |  |

## Tabla relacionada: `impactu_fuentes_source_external_urls_<filtros>_<fecha>.csv`

Enlaces de la fuente (por ejemplo su sitio web).

| Columna | Etiqueta en el visor | Tipo | Descripción | Ejemplo |
|---|---|---|---|---|
| `source_id` | ID ImpactU | identificador | Identificador ImpactU del registro de «Fuentes (revistas y otras)» al que pertenece la fila. Une con la columna source_id del archivo principal. |  |
| `source` | Fuente | texto | Origen del enlace. |  |
| `url` | Enlace | texto | Dirección web. |  |

Los ejemplos son inventados, solo muestran la forma del dato.

[Volver al diccionario](README.md) · [Guía de descargas](../guia_descargas.md)
