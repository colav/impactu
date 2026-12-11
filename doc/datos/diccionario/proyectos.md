# Proyectos

Proyectos de investigación. Cada fila es un proyecto.

Cada archivo se identifica con la clave `project_id`. Las columnas de la tabla de abajo llevan el mismo nombre que verá en el archivo CSV.

## Archivos de descarga

| Archivo | Qué contiene |
|---|---|
| `impactu_proyectos_<filtros>_<fecha>.csv` | Una fila por registro de «Proyectos». |
| `impactu_proyectos_project_titles_<filtros>_<fecha>.csv` | Títulos del proyecto. Se une con el archivo principal por `project_id`. |
| `impactu_proyectos_project_authors_<filtros>_<fecha>.csv` | Participantes de cada proyecto. Se une con el archivo principal por `project_id`. |
| `impactu_proyectos_project_types_<filtros>_<fecha>.csv` | Tipo de proyecto según cada clasificación. Se une con el archivo principal por `project_id`. |
| `impactu_proyectos_project_groups_<filtros>_<fecha>.csv` | Grupos de investigación a los que pertenece el proyecto. Se une con el archivo principal por `project_id`. |
| `impactu_proyectos_project_external_ids_<filtros>_<fecha>.csv` | Identificadores del proyecto en otros sistemas (por ejemplo, código institucional). Solo salen las fuentes públicas. Se une con el archivo principal por `project_id`. |
| `impactu_proyectos_project_external_urls_<filtros>_<fecha>.csv` | Enlaces del proyecto. Se une con el archivo principal por `project_id`. |
| `impactu_proyectos_project_topics_<filtros>_<fecha>.csv` | Tópicos con los que se clasifica el proyecto. Se une con el archivo principal por `project_id`. |

`<filtros>` y `<fecha>` los pone el visor: los filtros que usó y la fecha de corte de los datos.

## Archivo principal: `impactu_proyectos_<filtros>_<fecha>.csv`

| Columna | Etiqueta en el visor | Tipo | Descripción | Ejemplo |
|---|---|---|---|---|
| `project_id` | ID ImpactU | identificador | Identificador ImpactU del proyecto. Es la llave para unir con las tablas relacionadas. |  |
| `title` | Título | texto | Título del registro; la descarga lo incluye siempre. |  |
| `year_init` | Año de inicio | número entero | Año de inicio. | `12` |
| `year_end` | Año de fin | número entero | Año de fin. | `12` |
| `date_init` | Fecha de inicio | fecha | Fecha de inicio. | `2020-05-17` |
| `date_end` | Fecha de fin | fecha | Fecha de fin. | `2020-05-17` |
| `author_count` | Número de participantes | número entero | Número de participantes registrados. | `12` |
| `abstract` | Resumen | texto | Texto del resumen. |  |
| `primary_topic_id` | Tópico principal | identificador | Identificador del tópico principal de la clasificación temática. Sirve para unir con el tema Tópicos. |  |
| `data_sources` | Fuentes de datos | lista de valores | Fuentes de datos que aportaron información a este registro. | `(varios valores)` |
| `primary_topic_score` | Puntaje del tópico principal | número decimal | Puntaje (entre 0 y 1) de la relación con el tópico principal. | `0.85` |

## Tabla relacionada: `impactu_proyectos_project_titles_<filtros>_<fecha>.csv`

Títulos del proyecto.

| Columna | Etiqueta en el visor | Tipo | Descripción | Ejemplo |
|---|---|---|---|---|
| `project_id` | ID ImpactU | identificador | Identificador ImpactU del registro de «Proyectos» al que pertenece la fila. Une con la columna project_id del archivo principal. |  |
| `title` | Título | texto | Título del proyecto. |  |
| `lang` | Idioma | texto | Idioma del texto, con el código de dos letras (es, en, pt…). | `es` |
| `source` | Fuente | texto | Fuente de datos de la que viene este registro (por ejemplo OpenAlex, Minciencias o ORCID). |  |

## Tabla relacionada: `impactu_proyectos_project_authors_<filtros>_<fecha>.csv`

Participantes de cada proyecto.

| Columna | Etiqueta en el visor | Tipo | Descripción | Ejemplo |
|---|---|---|---|---|
| `project_id` | ID ImpactU | identificador | Identificador ImpactU del registro de «Proyectos» al que pertenece la fila. Une con la columna project_id del archivo principal. |  |
| `position` | Orden | número entero | Lugar de la persona en la lista de participantes. | `1` |
| `full_name` | Autor | texto | Nombre del participante. |  |
| `person_id` | ID de la persona | identificador | Identificador ImpactU de la persona. Sirve para unir con el tema Personas. |  |
| `role` | Rol | texto | Papel de la persona (por ejemplo autor, inventor o participante), si la fuente lo informa. |  |

## Tabla relacionada: `impactu_proyectos_project_types_<filtros>_<fecha>.csv`

Tipo de proyecto según cada clasificación.

| Columna | Etiqueta en el visor | Tipo | Descripción | Ejemplo |
|---|---|---|---|---|
| `project_id` | ID ImpactU | identificador | Identificador ImpactU del registro de «Proyectos» al que pertenece la fila. Une con la columna project_id del archivo principal. |  |
| `source` | Clasificación | texto | Clasificación que asigna el tipo. |  |
| `type` | Tipo | texto | Tipo de proyecto. |  |
| `level` | Nivel | número entero | Nivel dentro de la jerarquía de la clasificación (0 es el más general). | `1` |
| `parent` | Grupo del tipo | texto | Tipo superior dentro de la jerarquía de la clasificación. |  |
| `code` | Código del tipo | texto | Código del tipo en la clasificación. |  |
| `class` | Clase del tipo | texto | Clase o grupo del tipo en la clasificación. |  |

## Tabla relacionada: `impactu_proyectos_project_groups_<filtros>_<fecha>.csv`

Grupos de investigación a los que pertenece el proyecto.

| Columna | Etiqueta en el visor | Tipo | Descripción | Ejemplo |
|---|---|---|---|---|
| `project_id` | ID ImpactU | identificador | Identificador ImpactU del registro de «Proyectos» al que pertenece la fila. Une con la columna project_id del archivo principal. |  |
| `group_id` | ID del grupo | identificador | Identificador ImpactU del grupo de investigación. Sirve para unir con el tema Instituciones y grupos. |  |
| `name` | Grupo | texto | Nombre del grupo de investigación. |  |

## Tabla relacionada: `impactu_proyectos_project_external_ids_<filtros>_<fecha>.csv`

Identificadores del proyecto en otros sistemas (por ejemplo, código institucional). Solo salen las fuentes públicas.

| Columna | Etiqueta en el visor | Tipo | Descripción | Ejemplo |
|---|---|---|---|---|
| `project_id` | ID ImpactU | identificador | Identificador ImpactU del registro de «Proyectos» al que pertenece la fila. Une con la columna project_id del archivo principal. |  |
| `source` | Fuente | texto | Sistema que asigna el identificador. |  |
| `id` | Identificador | identificador | Identificador del proyecto en ese sistema. |  |

## Tabla relacionada: `impactu_proyectos_project_external_urls_<filtros>_<fecha>.csv`

Enlaces del proyecto.

| Columna | Etiqueta en el visor | Tipo | Descripción | Ejemplo |
|---|---|---|---|---|
| `project_id` | ID ImpactU | identificador | Identificador ImpactU del registro de «Proyectos» al que pertenece la fila. Une con la columna project_id del archivo principal. |  |
| `source` | Fuente | texto | Origen del enlace. |  |
| `url` | Enlace | texto | Dirección web. |  |

## Tabla relacionada: `impactu_proyectos_project_topics_<filtros>_<fecha>.csv`

Tópicos con los que se clasifica el proyecto.

| Columna | Etiqueta en el visor | Tipo | Descripción | Ejemplo |
|---|---|---|---|---|
| `project_id` | ID ImpactU | identificador | Identificador ImpactU del registro de «Proyectos» al que pertenece la fila. Une con la columna project_id del archivo principal. |  |
| `topic_id` | Tópico (ID) | identificador | Identificador del tópico. Sirve para unir con el tema Tópicos. |  |
| `score` | Puntaje | número decimal | Puntaje de relación con el tópico, entre 0 y 1. Mientras más alto, más fuerte la relación. | `0.85` |
| `is_primary` | Principal | sí/no (true/false) | Indica si es el tópico principal (true) o uno secundario (false). | `true` |
| `name` | Tópico | texto | Nombre del tópico. |  |
| `field_name` | Campo | texto | Campo al que pertenece el tópico. |  |
| `domain_name` | Dominio | texto | Dominio (nivel más general) al que pertenece el tópico. |  |

Los ejemplos son inventados, solo muestran la forma del dato.

[Volver al diccionario](README.md) · [Guía de descargas](../guia_descargas.md)
