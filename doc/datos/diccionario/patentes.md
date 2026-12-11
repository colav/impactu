# Patentes

Patentes y solicitudes de patente. Cada fila es una patente.

Cada archivo se identifica con la clave `patent_id`. Las columnas de la tabla de abajo llevan el mismo nombre que verá en el archivo CSV.

## Archivos de descarga

| Archivo | Qué contiene |
|---|---|
| `impactu_patentes_<filtros>_<fecha>.csv` | Una fila por registro de «Patentes». |
| `impactu_patentes_patent_titles_<filtros>_<fecha>.csv` | Títulos de la patente. Se une con el archivo principal por `patent_id`. |
| `impactu_patentes_patent_authors_<filtros>_<fecha>.csv` | Inventores de cada patente. Se une con el archivo principal por `patent_id`. |
| `impactu_patentes_patent_applicants_<filtros>_<fecha>.csv` | Solicitantes de la patente (personas u organizaciones que la solicitan). Se une con el archivo principal por `patent_id`. |
| `impactu_patentes_patent_types_<filtros>_<fecha>.csv` | Tipo de patente según cada clasificación. Se une con el archivo principal por `patent_id`. |
| `impactu_patentes_patent_groups_<filtros>_<fecha>.csv` | Grupos de investigación a los que se asocia la patente. Se une con el archivo principal por `patent_id`. |
| `impactu_patentes_patent_external_ids_<filtros>_<fecha>.csv` | Identificadores de la patente en otros sistemas. Solo salen las fuentes públicas. Se une con el archivo principal por `patent_id`. |
| `impactu_patentes_patent_external_urls_<filtros>_<fecha>.csv` | Enlaces de la patente. Se une con el archivo principal por `patent_id`. |
| `impactu_patentes_patent_topics_<filtros>_<fecha>.csv` | Tópicos con los que se clasifica la patente. Se une con el archivo principal por `patent_id`. |

`<filtros>` y `<fecha>` los pone el visor: los filtros que usó y la fecha de corte de los datos.

## Archivo principal: `impactu_patentes_<filtros>_<fecha>.csv`

| Columna | Etiqueta en el visor | Tipo | Descripción | Ejemplo |
|---|---|---|---|---|
| `patent_id` | ID ImpactU | identificador | Identificador ImpactU de la patente. Es la llave para unir con las tablas relacionadas. |  |
| `title` | Título | texto | Título del registro; la descarga lo incluye siempre. |  |
| `jurisdiction` | Jurisdicción | texto | Oficina o país donde se tramita la patente. |  |
| `year_filed` | Año de solicitud | número entero | Año de la solicitud. | `12` |
| `year_published` | Año de publicación | número entero | Año de publicación. | `12` |
| `date_filed` | Fecha de solicitud | fecha | Fecha de la solicitud. | `2020-05-17` |
| `date_published` | Fecha de publicación | fecha | Fecha de publicación. | `2020-05-17` |
| `author_count` | Número de inventores | número entero | Número de inventores registrados. | `12` |
| `primary_topic_id` | Tópico principal | identificador | Identificador del tópico principal de la clasificación temática. Sirve para unir con el tema Tópicos. |  |
| `data_sources` | Fuentes de datos | lista de valores | Fuentes de datos que aportaron información a este registro. | `(varios valores)` |
| `primary_topic_score` | Puntaje del tópico principal | número decimal | Puntaje (entre 0 y 1) de la relación con el tópico principal. | `0.85` |

## Tabla relacionada: `impactu_patentes_patent_titles_<filtros>_<fecha>.csv`

Títulos de la patente.

| Columna | Etiqueta en el visor | Tipo | Descripción | Ejemplo |
|---|---|---|---|---|
| `patent_id` | ID ImpactU | identificador | Identificador ImpactU del registro de «Patentes» al que pertenece la fila. Une con la columna patent_id del archivo principal. |  |
| `title` | Título | texto | Título de la patente. |  |
| `lang` | Idioma | texto | Idioma del texto, con el código de dos letras (es, en, pt…). | `es` |
| `source` | Fuente | texto | Fuente de datos de la que viene este registro (por ejemplo OpenAlex, Minciencias o ORCID). |  |

## Tabla relacionada: `impactu_patentes_patent_authors_<filtros>_<fecha>.csv`

Inventores de cada patente.

| Columna | Etiqueta en el visor | Tipo | Descripción | Ejemplo |
|---|---|---|---|---|
| `patent_id` | ID ImpactU | identificador | Identificador ImpactU del registro de «Patentes» al que pertenece la fila. Une con la columna patent_id del archivo principal. |  |
| `position` | Orden | número entero | Lugar del inventor en la lista. | `1` |
| `full_name` | Autor | texto | Nombre del inventor. |  |
| `person_id` | ID de la persona | identificador | Identificador ImpactU de la persona. Sirve para unir con el tema Personas. |  |
| `role` | Rol | texto | Papel de la persona (por ejemplo autor, inventor o participante), si la fuente lo informa. |  |

## Tabla relacionada: `impactu_patentes_patent_applicants_<filtros>_<fecha>.csv`

Solicitantes de la patente (personas u organizaciones que la solicitan).

| Columna | Etiqueta en el visor | Tipo | Descripción | Ejemplo |
|---|---|---|---|---|
| `patent_id` | ID ImpactU | identificador | Identificador ImpactU del registro de «Patentes» al que pertenece la fila. Une con la columna patent_id del archivo principal. |  |
| `position` | Orden | número entero | Lugar del solicitante en la lista. | `1` |
| `name` | Solicitante | texto | Nombre del solicitante. |  |
| `applicant_id` | ID | identificador | Identificador del solicitante, cuando existe. |  |
| `source` | Fuente | texto | Fuente de datos de la que viene este registro (por ejemplo OpenAlex, Minciencias o ORCID). |  |
| `types` | Tipos de solicitante | lista de valores | Tipos del solicitante (por ejemplo persona u organización). | `(varios valores)` |

## Tabla relacionada: `impactu_patentes_patent_types_<filtros>_<fecha>.csv`

Tipo de patente según cada clasificación.

| Columna | Etiqueta en el visor | Tipo | Descripción | Ejemplo |
|---|---|---|---|---|
| `patent_id` | ID ImpactU | identificador | Identificador ImpactU del registro de «Patentes» al que pertenece la fila. Une con la columna patent_id del archivo principal. |  |
| `source` | Clasificación | texto | Clasificación que asigna el tipo. |  |
| `type` | Tipo | texto | Tipo de patente. |  |
| `level` | Nivel | número entero | Nivel dentro de la jerarquía de la clasificación (0 es el más general). | `1` |
| `parent` | Grupo del tipo | texto | Tipo superior dentro de la jerarquía de la clasificación. |  |
| `code` | Código del tipo | texto | Código del tipo en la clasificación. |  |
| `class` | Clase del tipo | texto | Clase o grupo del tipo en la clasificación. |  |

## Tabla relacionada: `impactu_patentes_patent_groups_<filtros>_<fecha>.csv`

Grupos de investigación a los que se asocia la patente.

| Columna | Etiqueta en el visor | Tipo | Descripción | Ejemplo |
|---|---|---|---|---|
| `patent_id` | ID ImpactU | identificador | Identificador ImpactU del registro de «Patentes» al que pertenece la fila. Une con la columna patent_id del archivo principal. |  |
| `group_id` | ID del grupo | identificador | Identificador ImpactU del grupo de investigación. Sirve para unir con el tema Instituciones y grupos. |  |
| `name` | Grupo | texto | Nombre del grupo de investigación. |  |

## Tabla relacionada: `impactu_patentes_patent_external_ids_<filtros>_<fecha>.csv`

Identificadores de la patente en otros sistemas. Solo salen las fuentes públicas.

| Columna | Etiqueta en el visor | Tipo | Descripción | Ejemplo |
|---|---|---|---|---|
| `patent_id` | ID ImpactU | identificador | Identificador ImpactU del registro de «Patentes» al que pertenece la fila. Une con la columna patent_id del archivo principal. |  |
| `source` | Fuente | texto | Sistema que asigna el identificador. |  |
| `id` | Identificador | identificador | Identificador de la patente en ese sistema. |  |

## Tabla relacionada: `impactu_patentes_patent_external_urls_<filtros>_<fecha>.csv`

Enlaces de la patente.

| Columna | Etiqueta en el visor | Tipo | Descripción | Ejemplo |
|---|---|---|---|---|
| `patent_id` | ID ImpactU | identificador | Identificador ImpactU del registro de «Patentes» al que pertenece la fila. Une con la columna patent_id del archivo principal. |  |
| `source` | Fuente | texto | Origen del enlace. |  |
| `url` | Enlace | texto | Dirección web. |  |

## Tabla relacionada: `impactu_patentes_patent_topics_<filtros>_<fecha>.csv`

Tópicos con los que se clasifica la patente.

| Columna | Etiqueta en el visor | Tipo | Descripción | Ejemplo |
|---|---|---|---|---|
| `patent_id` | ID ImpactU | identificador | Identificador ImpactU del registro de «Patentes» al que pertenece la fila. Une con la columna patent_id del archivo principal. |  |
| `topic_id` | Tópico (ID) | identificador | Identificador del tópico. Sirve para unir con el tema Tópicos. |  |
| `score` | Puntaje | número decimal | Puntaje de relación con el tópico, entre 0 y 1. Mientras más alto, más fuerte la relación. | `0.85` |
| `is_primary` | Principal | sí/no (true/false) | Indica si es el tópico principal (true) o uno secundario (false). | `true` |
| `name` | Tópico | texto | Nombre del tópico. |  |
| `field_name` | Campo | texto | Campo al que pertenece el tópico. |  |
| `domain_name` | Dominio | texto | Dominio (nivel más general) al que pertenece el tópico. |  |

Los ejemplos son inventados, solo muestran la forma del dato.

[Volver al diccionario](README.md) · [Guía de descargas](../guia_descargas.md)
