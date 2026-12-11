# Eventos (participaciones)

Participaciones de investigadores en eventos científicos. Cada fila es la participación de una persona en un evento, de modo que un mismo evento aparece una vez por cada participante registrado.

Cada archivo se identifica con la clave `event_id`. Las columnas de la tabla de abajo llevan el mismo nombre que verá en el archivo CSV.

## Archivos de descarga

| Archivo | Qué contiene |
|---|---|
| `impactu_eventos_<filtros>_<fecha>.csv` | Una fila por registro de «Eventos (participaciones)». |
| `impactu_eventos_event_titles_<filtros>_<fecha>.csv` | Títulos del evento. Se une con el archivo principal por `event_id`. |
| `impactu_eventos_event_authors_<filtros>_<fecha>.csv` | Participantes del evento. Se une con el archivo principal por `event_id`. |
| `impactu_eventos_event_author_affiliations_<filtros>_<fecha>.csv` | Instituciones o grupos de cada participante. Se une con el archivo principal por `event_id`. |
| `impactu_eventos_event_types_<filtros>_<fecha>.csv` | Tipo de evento según cada clasificación. Se une con el archivo principal por `event_id`. |
| `impactu_eventos_event_groups_<filtros>_<fecha>.csv` | Grupos de investigación a los que se asocia el evento. Se une con el archivo principal por `event_id`. |
| `impactu_eventos_event_external_ids_<filtros>_<fecha>.csv` | Identificadores del evento en otros sistemas. Solo salen las fuentes públicas. Se une con el archivo principal por `event_id`. |

`<filtros>` y `<fecha>` los pone el visor: los filtros que usó y la fecha de corte de los datos.

## Archivo principal: `impactu_eventos_<filtros>_<fecha>.csv`

| Columna | Etiqueta en el visor | Tipo | Descripción | Ejemplo |
|---|---|---|---|---|
| `event_id` | ID ImpactU | identificador | Identificador ImpactU de la participación en el evento. Es la llave para unir con las tablas relacionadas. Un mismo evento aparece con una fila por participante. |  |
| `title` | Título | texto | Título del registro; la descarga lo incluye siempre. |  |
| `author_count` | Número de participantes | número entero | Número de participantes registrados. | `12` |
| `abstract` | Resumen | texto | Texto del resumen. |  |
| `data_sources` | Fuentes de datos | lista de valores | Fuentes de datos que aportaron información a este registro. | `(varios valores)` |

## Tabla relacionada: `impactu_eventos_event_titles_<filtros>_<fecha>.csv`

Títulos del evento.

| Columna | Etiqueta en el visor | Tipo | Descripción | Ejemplo |
|---|---|---|---|---|
| `event_id` | ID ImpactU | identificador | Identificador ImpactU del registro de «Eventos (participaciones)» al que pertenece la fila. Une con la columna event_id del archivo principal. |  |
| `title` | Título | texto | Título del evento. |  |
| `lang` | Idioma | texto | Idioma del texto, con el código de dos letras (es, en, pt…). | `es` |
| `source` | Fuente | texto | Fuente de datos de la que viene este registro (por ejemplo OpenAlex, Minciencias o ORCID). |  |

## Tabla relacionada: `impactu_eventos_event_authors_<filtros>_<fecha>.csv`

Participantes del evento.

| Columna | Etiqueta en el visor | Tipo | Descripción | Ejemplo |
|---|---|---|---|---|
| `event_id` | ID ImpactU | identificador | Identificador ImpactU del registro de «Eventos (participaciones)» al que pertenece la fila. Une con la columna event_id del archivo principal. |  |
| `position` | Orden | número entero | Lugar de la persona en la lista de participantes. | `1` |
| `full_name` | Participante | texto | Nombre del participante. |  |
| `person_id` | ID de la persona | identificador | Identificador ImpactU de la persona. Sirve para unir con el tema Personas. |  |
| `role` | Rol | texto | Papel de la persona (por ejemplo autor, inventor o participante), si la fuente lo informa. |  |

## Tabla relacionada: `impactu_eventos_event_author_affiliations_<filtros>_<fecha>.csv`

Instituciones o grupos de cada participante.

| Columna | Etiqueta en el visor | Tipo | Descripción | Ejemplo |
|---|---|---|---|---|
| `event_id` | ID ImpactU | identificador | Identificador ImpactU del registro de «Eventos (participaciones)» al que pertenece la fila. Une con la columna event_id del archivo principal. |  |
| `position` | Orden | número entero | Lugar del participante en la lista. Une esta fila con la misma posición en «participantes». | `1` |
| `affiliation_name` | Afiliación | texto | Nombre de la institución o el grupo, tal como lo informa la fuente. |  |
| `affiliation_id` | ID de la afiliación | identificador | Identificador ImpactU de la institución o el grupo. Sirve para unir con el tema Instituciones y grupos. |  |
| `person_id` | ID ImpactU de la persona | identificador | Identificador ImpactU de la persona. Sirve para unir con el tema Personas. |  |

## Tabla relacionada: `impactu_eventos_event_types_<filtros>_<fecha>.csv`

Tipo de evento según cada clasificación.

| Columna | Etiqueta en el visor | Tipo | Descripción | Ejemplo |
|---|---|---|---|---|
| `event_id` | ID ImpactU | identificador | Identificador ImpactU del registro de «Eventos (participaciones)» al que pertenece la fila. Une con la columna event_id del archivo principal. |  |
| `source` | Clasificación | texto | Clasificación que asigna el tipo. |  |
| `type` | Tipo | texto | Tipo de evento (por ejemplo congreso o seminario). |  |
| `level` | Nivel | número entero | Nivel dentro de la jerarquía de la clasificación (0 es el más general). | `1` |
| `parent` | Grupo del tipo | texto | Tipo superior dentro de la jerarquía de la clasificación. |  |
| `code` | Código del tipo | texto | Código del tipo en la clasificación. |  |
| `class` | Clase del tipo | texto | Clase o grupo del tipo en la clasificación. |  |

## Tabla relacionada: `impactu_eventos_event_groups_<filtros>_<fecha>.csv`

Grupos de investigación a los que se asocia el evento.

| Columna | Etiqueta en el visor | Tipo | Descripción | Ejemplo |
|---|---|---|---|---|
| `event_id` | ID ImpactU | identificador | Identificador ImpactU del registro de «Eventos (participaciones)» al que pertenece la fila. Une con la columna event_id del archivo principal. |  |
| `group_id` | ID del grupo | identificador | Identificador ImpactU del grupo de investigación. Sirve para unir con el tema Instituciones y grupos. |  |
| `name` | Grupo | texto | Nombre del grupo de investigación. |  |

## Tabla relacionada: `impactu_eventos_event_external_ids_<filtros>_<fecha>.csv`

Identificadores del evento en otros sistemas. Solo salen las fuentes públicas.

| Columna | Etiqueta en el visor | Tipo | Descripción | Ejemplo |
|---|---|---|---|---|
| `event_id` | ID ImpactU | identificador | Identificador ImpactU del registro de «Eventos (participaciones)» al que pertenece la fila. Une con la columna event_id del archivo principal. |  |
| `source` | Fuente | texto | Sistema que asigna el identificador. |  |
| `id` | Identificador | identificador | Identificador del evento en ese sistema. |  |

## Columnas que solo sirven para filtrar

Se pueden usar en los filtros del visor, pero no salen como columnas del archivo principal.

| Columna | Etiqueta en el visor | Tipo | Descripción | Ejemplo |
|---|---|---|---|---|
| `type` | Tipo de evento | texto | Filtro: tipo de evento. No aparece como columna en la descarga; use la tabla «tipos». |  |
| `affiliation_id` | Institución, facultad, departamento o grupo | identificador | Filtro: participaciones con esa institución o grupo. No aparece como columna en la descarga. |  |
| `group_id` | Grupo de investigación | identificador | Filtro: participaciones asociadas a ese grupo. No aparece como columna en la descarga. |  |

Los ejemplos son inventados, solo muestran la forma del dato.

[Volver al diccionario](README.md) · [Guía de descargas](../guia_descargas.md)
