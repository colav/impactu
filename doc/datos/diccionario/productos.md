# Productos

Artículos, libros, capítulos, tesis y otros productos de investigación. Cada fila es un producto.

Cada archivo se identifica con la clave `work_id`. Las columnas de la tabla de abajo llevan el mismo nombre que verá en el archivo CSV.

## Archivos de descarga

| Archivo | Qué contiene |
|---|---|
| `impactu_productos_<filtros>_<fecha>.csv` | Una fila por registro de «Productos». |
| `impactu_productos_work_titles_<filtros>_<fecha>.csv` | Títulos del producto (un producto puede tener varios, por idioma o fuente). Se une con el archivo principal por `work_id`. |
| `impactu_productos_work_authors_<filtros>_<fecha>.csv` | Autores de cada producto, en el orden en que aparecen. Una fila por producto y autor. Se une con el archivo principal por `work_id`. |
| `impactu_productos_work_author_affiliations_<filtros>_<fecha>.csv` | Instituciones o grupos de cada autor en cada producto. Una fila por producto, autor e institución; un autor puede tener varias. Se une con el archivo principal por `work_id`. |
| `impactu_productos_work_types_<filtros>_<fecha>.csv` | Tipo de producto según cada clasificación (por ejemplo artículo, libro o capítulo). Se une con el archivo principal por `work_id`. |
| `impactu_productos_work_topics_<filtros>_<fecha>.csv` | Tópicos con los que se clasifica cada producto. Se une con el archivo principal por `work_id`. |
| `impactu_productos_work_external_ids_<filtros>_<fecha>.csv` | Identificadores del producto en otros sistemas (DOI, identificador de OpenAlex, entre otros). Se une con el archivo principal por `work_id`. |

`<filtros>` y `<fecha>` los pone el visor: los filtros que usó y la fecha de corte de los datos.

## Archivo principal: `impactu_productos_<filtros>_<fecha>.csv`

| Columna | Etiqueta en el visor | Tipo | Descripción | Ejemplo |
|---|---|---|---|---|
| `work_id` | ID ImpactU | identificador | Identificador ImpactU del producto. Es la llave para unir con las tablas relacionadas (autores, tópicos, tipos…). |  |
| `title` | Título | texto | Título del registro; la descarga lo incluye siempre. |  |
| `year_published` | Año de publicación | número entero | Año de publicación. | `2020` |
| `date_published` | Fecha de publicación | fecha | Fecha de publicación, cuando la fuente la informa completa. | `2020-05-17` |
| `doi` | DOI | texto | DOI del producto (identificador internacional de objetos digitales). | `10.0000/ejemplo.2020.001` |
| `source_name` | Revista o fuente | texto | Nombre de la revista o fuente donde se publicó. | `Revista de Ejemplo` |
| `source_id` | ID de la revista o fuente | identificador | Identificador ImpactU de la revista o fuente. Sirve para unir con el tema Fuentes. |  |
| `publisher_name` | Editorial | texto | Nombre de la editorial. |  |
| `volume` | Volumen | texto | Volumen de la revista. |  |
| `issue` | Número | texto | Número de la revista. |  |
| `pages` | Páginas | texto | Páginas, por ejemplo «45-60». | `45-60` |
| `book_title` | Título del libro | texto | Título del libro, para capítulos. |  |
| `is_open_access` | ¿Acceso abierto? | sí/no (true/false) | Indica si está disponible en acceso abierto. | `true` |
| `impactu_type` | Tipo de producto | texto | Tipo de producto según la clasificación de ImpactU (por ejemplo artículo de revista, libro o tesis de posgrado). Queda vacío cuando el producto no tiene tipo. |  |
| `oa_status` | Tipo de acceso abierto | texto | Ruta de acceso abierto: dorado, verde, híbrido, bronce, diamante o cerrado; «Desconocido» si no se pudo determinar. En el archivo sale con estos nombres en español. |  |
| `oa_url` | Enlace de acceso abierto | texto | Enlace donde se puede leer el producto en acceso abierto. |  |
| `author_count` | Número de autores | número entero | Número de autores registrados. | `12` |
| `citations_count_openalex` | Citas (OpenAlex) | número entero | Número de citas según OpenAlex. | `12` |
| `citations_count_scholar` | Citas (Google Scholar) | número entero | Número de citas según Google Scholar. | `12` |
| `references_count` | Referencias | número entero | Número de referencias bibliográficas que cita el producto. | `12` |
| `is_thesis` | Es tesis | sí/no (true/false) | Indica si el producto es una tesis. Solo lo informan algunos repositorios; para clasificar por tipo use «Tipo de producto». Ya no es un filtro del visor. | `true` |
| `apc_paid_value_usd` | APC pagado (USD) | número decimal | Valor pagado por cargos de procesamiento de artículo (APC), en dólares. | `0.85` |
| `primary_topic_id` | Tópico principal | identificador | Identificador del tópico principal de la clasificación temática. Sirve para unir con el tema Tópicos. |  |
| `keywords` | Palabras clave | lista de valores | Palabras clave. | `(varios valores)` |
| `data_sources` | Fuentes de datos | lista de valores | Fuentes de datos que aportaron información a este registro. | `(varios valores)` |
| `start_page` | Página inicial | texto | Página inicial. |  |
| `end_page` | Página final | texto | Página final. |  |
| `publication_place` | Lugar de publicación | texto | Lugar de publicación. |  |
| `dissemination_medium` | Medio de divulgación | texto | Medio de divulgación (por ejemplo impreso o electrónico). |  |
| `oa_status_source` | Fuente del tipo de acceso abierto | texto | Fuente que informa el tipo de acceso abierto. |  |
| `has_repository_fulltext` | ¿Texto completo en repositorio? | sí/no (true/false) | Indica si hay texto completo disponible en un repositorio. | `true` |
| `apc_list_value` | Costo de publicación de lista (APC) | número decimal | Valor de lista del cargo por procesamiento de artículo (APC), en la moneda original. | `0.85` |
| `apc_list_currency` | Moneda del costo de lista | texto | Moneda del valor de lista del APC. |  |
| `apc_list_value_usd` | Costo de publicación de lista (USD) | número decimal | Valor de lista del APC, en dólares. | `0.85` |
| `apc_paid_value` | Costo de publicación pagado (APC) | número decimal | Valor pagado del APC, en la moneda original. | `0.85` |
| `apc_paid_currency` | Moneda del costo pagado | texto | Moneda del valor pagado del APC. |  |
| `primary_topic_score` | Puntaje del tópico principal | número decimal | Puntaje (entre 0 y 1) de la relación con el tópico principal. | `0.85` |

## Tabla relacionada: `impactu_productos_work_titles_<filtros>_<fecha>.csv`

Títulos del producto (un producto puede tener varios, por idioma o fuente).

| Columna | Etiqueta en el visor | Tipo | Descripción | Ejemplo |
|---|---|---|---|---|
| `work_id` | ID ImpactU | identificador | Identificador ImpactU del registro de «Productos» al que pertenece la fila. Une con la columna work_id del archivo principal. |  |
| `title` | Título | texto | Título del producto. | `Un estudio de ejemplo sobre un tema` |
| `lang` | Idioma | texto | Idioma del texto, con el código de dos letras (es, en, pt…). | `es` |
| `source` | Fuente | texto | Fuente de datos de la que viene este registro (por ejemplo OpenAlex, Minciencias o ORCID). |  |

## Tabla relacionada: `impactu_productos_work_authors_<filtros>_<fecha>.csv`

Autores de cada producto, en el orden en que aparecen. Una fila por producto y autor.

| Columna | Etiqueta en el visor | Tipo | Descripción | Ejemplo |
|---|---|---|---|---|
| `work_id` | ID ImpactU | identificador | Identificador ImpactU del registro de «Productos» al que pertenece la fila. Une con la columna work_id del archivo principal. |  |
| `position` | Orden | número entero | Lugar del autor en la lista de autores del producto. 1 es el primero. | `1` |
| `full_name` | Autor | texto | Nombre del autor tal como aparece en el producto. | `María Pérez Ejemplo` |
| `person_id` | ID de la persona | identificador | Identificador ImpactU del autor. Sirve para unir con el tema Personas. Puede estar vacío si el autor no se pudo identificar. |  |
| `role` | Rol | texto | Papel de la persona (por ejemplo autor, inventor o participante), si la fuente lo informa. |  |

## Tabla relacionada: `impactu_productos_work_author_affiliations_<filtros>_<fecha>.csv`

Instituciones o grupos de cada autor en cada producto. Una fila por producto, autor e institución; un autor puede tener varias.

| Columna | Etiqueta en el visor | Tipo | Descripción | Ejemplo |
|---|---|---|---|---|
| `work_id` | ID ImpactU | identificador | Identificador ImpactU del registro de «Productos» al que pertenece la fila. Une con la columna work_id del archivo principal. |  |
| `position` | Orden del autor | número entero | Lugar del autor en la lista de autores del producto. Une esta fila con la misma posición en «autores». | `1` |
| `person_id` | ID de la persona | identificador | Identificador ImpactU de la persona. Sirve para unir con el tema Personas. |  |
| `affiliation_id` | ID de la afiliación | identificador | Identificador ImpactU de la institución o el grupo. Sirve para unir con el tema Instituciones y grupos. |  |
| `affiliation_name` | Afiliación | texto | Nombre de la institución o el grupo, tal como aparece en el producto. |  |

## Tabla relacionada: `impactu_productos_work_types_<filtros>_<fecha>.csv`

Tipo de producto según cada clasificación (por ejemplo artículo, libro o capítulo).

| Columna | Etiqueta en el visor | Tipo | Descripción | Ejemplo |
|---|---|---|---|---|
| `work_id` | ID ImpactU | identificador | Identificador ImpactU del registro de «Productos» al que pertenece la fila. Une con la columna work_id del archivo principal. |  |
| `source` | Clasificación | texto | Clasificación que asigna el tipo (por ejemplo OpenAlex o Minciencias). |  |
| `type` | Tipo | texto | Tipo de producto en esa clasificación. | `article` |
| `level` | Nivel | número entero | Nivel dentro de la jerarquía de la clasificación (0 es el más general). | `1` |
| `parent` | Grupo del tipo | texto | Tipo superior dentro de la jerarquía de la clasificación. |  |
| `code` | Código del tipo | texto | Código del tipo en la clasificación. |  |
| `class` | Clase del tipo | texto | Clase o grupo del tipo en la clasificación. |  |

## Tabla relacionada: `impactu_productos_work_topics_<filtros>_<fecha>.csv`

Tópicos con los que se clasifica cada producto.

| Columna | Etiqueta en el visor | Tipo | Descripción | Ejemplo |
|---|---|---|---|---|
| `work_id` | ID ImpactU | identificador | Identificador ImpactU del registro de «Productos» al que pertenece la fila. Une con la columna work_id del archivo principal. |  |
| `topic_id` | Tópico (ID) | identificador | Identificador del tópico. Sirve para unir con el tema Tópicos. |  |
| `score` | Puntaje | número decimal | Puntaje de relación con el tópico, entre 0 y 1. Mientras más alto, más fuerte la relación. | `0.85` |
| `is_primary` | Principal | sí/no (true/false) | Indica si es el tópico principal (true) o uno secundario (false). | `true` |
| `name` | Tópico | texto | Nombre del tópico. |  |
| `field_name` | Campo | texto | Campo al que pertenece el tópico. |  |
| `domain_name` | Dominio | texto | Dominio (nivel más general) al que pertenece el tópico. |  |

## Tabla relacionada: `impactu_productos_work_external_ids_<filtros>_<fecha>.csv`

Identificadores del producto en otros sistemas (DOI, identificador de OpenAlex, entre otros).

| Columna | Etiqueta en el visor | Tipo | Descripción | Ejemplo |
|---|---|---|---|---|
| `work_id` | ID ImpactU | identificador | Identificador ImpactU del registro de «Productos» al que pertenece la fila. Une con la columna work_id del archivo principal. |  |
| `source` | Fuente | texto | Sistema que asigna el identificador. |  |
| `id` | Identificador | texto | Identificador del producto en ese sistema. |  |

## Columnas que solo sirven para filtrar

Se pueden usar en los filtros del visor, pero no salen como columnas del archivo principal.

| Columna | Etiqueta en el visor | Tipo | Descripción | Ejemplo |
|---|---|---|---|---|
| `affiliation_id` | Institución, facultad, departamento o grupo | identificador | Filtro: productos con al menos un autor en esa institución, facultad, departamento o grupo (por defecto incluye sus dependencias). No aparece como columna en la descarga. |  |
| `state` | Departamento o estado de la institución de un autor | texto | Filtro: departamento o estado de la institución de algún autor. No aparece como columna en la descarga. |  |
| `city` | Ciudad de la institución de un autor | texto | Filtro: ciudad de la institución de algún autor. No aparece como columna en la descarga. |  |

Los ejemplos son inventados, solo muestran la forma del dato.

[Volver al diccionario](README.md) · [Guía de descargas](../guia_descargas.md)
