# Personas

Investigadores y autores. Cada fila es una persona, con sus indicadores de producción y citas.

Cada archivo se identifica con la clave `person_id`. Las columnas de la tabla de abajo llevan el mismo nombre que verá en el archivo CSV.

## Archivos de descarga

| Archivo | Qué contiene |
|---|---|
| `impactu_personas_<filtros>_<fecha>.csv` | Una fila por registro de «Personas». |
| `impactu_personas_person_affiliations_<filtros>_<fecha>.csv` | Instituciones y grupos en los que ha estado la persona, con cargo y fechas. Se une con el archivo principal por `person_id`. |
| `impactu_personas_person_degrees_<filtros>_<fecha>.csv` | Formación académica de la persona. Se une con el archivo principal por `person_id`. |
| `impactu_personas_person_external_ids_<filtros>_<fecha>.csv` | Identificadores de la persona en otros sistemas (por ejemplo ORCID, OpenAlex o CvLAC). Solo salen las fuentes de identificadores públicos. Se une con el archivo principal por `person_id`. |
| `impactu_personas_person_topics_<filtros>_<fecha>.csv` | Tópicos en los que trabaja la persona. Se une con el archivo principal por `person_id`. |

`<filtros>` y `<fecha>` los pone el visor: los filtros que usó y la fecha de corte de los datos.

## Archivo principal: `impactu_personas_<filtros>_<fecha>.csv`

| Columna | Etiqueta en el visor | Tipo | Descripción | Ejemplo |
|---|---|---|---|---|
| `person_id` | ID ImpactU | identificador | Identificador ImpactU de la persona. Es la llave para unir con las tablas relacionadas. |  |
| `title` | Título | texto | Título del registro; la descarga lo incluye siempre. |  |
| `full_name` | Nombre | texto | Nombre completo. | `María Pérez Ejemplo` |
| `first_names` | Nombres | texto | Nombres de pila. | `María` |
| `last_names` | Apellidos | texto | Apellidos. | `Pérez Ejemplo` |
| `sex` | Sexo | texto | Sexo, tal como lo informa la fuente pública. Puede estar vacío. | `F` |
| `products_count` | Productos | número entero | Número de productos de ImpactU de la persona. | `12` |
| `citations_count_openalex` | Citas (OpenAlex) | número entero | Número de citas según OpenAlex. | `12` |
| `citations_count_scholar` | Citas (Google Scholar) | número entero | Número de citas según Google Scholar. | `12` |
| `h_index` | Índice H | número entero | Índice H. | `12` |
| `h5_index` | Índice H5 | número entero | Índice H calculado con los últimos cinco años. | `12` |
| `primary_topic_id` | Tópico principal | identificador | Identificador del tópico principal de la clasificación temática. Sirve para unir con el tema Tópicos. |  |
| `data_sources` | Fuentes de datos | lista de valores | Fuentes de datos que aportaron información a este registro. | `(varios valores)` |
| `initials` | Iniciales | texto | Iniciales del nombre. |  |
| `primary_topic_score` | Puntaje del tópico principal | número decimal | Puntaje (entre 0 y 1) de la relación con el tópico principal. | `0.85` |

## Tabla relacionada: `impactu_personas_person_affiliations_<filtros>_<fecha>.csv`

Instituciones y grupos en los que ha estado la persona, con cargo y fechas.

| Columna | Etiqueta en el visor | Tipo | Descripción | Ejemplo |
|---|---|---|---|---|
| `person_id` | ID ImpactU | identificador | Identificador ImpactU de la persona. Sirve para unir con el tema Personas. Une con la columna person_id del archivo principal. |  |
| `affiliation_name` | Afiliación | texto | Nombre de la institución o el grupo, tal como lo informa la fuente. |  |
| `affiliation_id` | ID de la afiliación | identificador | Identificador ImpactU de la institución o el grupo. Sirve para unir con el tema Instituciones y grupos. |  |
| `position` | Cargo | texto | Cargo o vínculo que tiene o tuvo la persona en la institución. | `1` |
| `start_date` | Desde | fecha | Fecha de inicio del vínculo. | `2020-05-17` |
| `end_date` | Hasta | fecha | Fecha de fin del vínculo. Vacía si sigue vigente o no se conoce. | `2020-05-17` |
| `years` | Años con la afiliación | lista de valores | Años en los que la persona estuvo vinculada a la institución. | `(varios valores)` |

## Tabla relacionada: `impactu_personas_person_degrees_<filtros>_<fecha>.csv`

Formación académica de la persona.

| Columna | Etiqueta en el visor | Tipo | Descripción | Ejemplo |
|---|---|---|---|---|
| `person_id` | ID ImpactU | identificador | Identificador ImpactU de la persona. Sirve para unir con el tema Personas. Une con la columna person_id del archivo principal. |  |
| `degree` | Título o nivel | texto | Título o nivel de formación. |  |
| `date` | Fecha | fecha | Fecha de obtención. | `2020-05-17` |
| `source` | Fuente | texto | Fuente de la que viene el dato. |  |

## Tabla relacionada: `impactu_personas_person_external_ids_<filtros>_<fecha>.csv`

Identificadores de la persona en otros sistemas (por ejemplo ORCID, OpenAlex o CvLAC). Solo salen las fuentes de identificadores públicos.

| Columna | Etiqueta en el visor | Tipo | Descripción | Ejemplo |
|---|---|---|---|---|
| `person_id` | ID ImpactU | identificador | Identificador ImpactU de la persona. Sirve para unir con el tema Personas. Une con la columna person_id del archivo principal. |  |
| `source` | Fuente | texto | Sistema que asigna el identificador. |  |
| `id` | Identificador | identificador | Identificador de la persona en ese sistema. | `0000-0000-0000-0000` |

## Tabla relacionada: `impactu_personas_person_topics_<filtros>_<fecha>.csv`

Tópicos en los que trabaja la persona.

| Columna | Etiqueta en el visor | Tipo | Descripción | Ejemplo |
|---|---|---|---|---|
| `person_id` | ID ImpactU | identificador | Identificador ImpactU de la persona. Sirve para unir con el tema Personas. Une con la columna person_id del archivo principal. |  |
| `topic_id` | Tópico (ID) | identificador | Identificador del tópico. Sirve para unir con el tema Tópicos. |  |
| `score` | Puntaje | número decimal | Puntaje de relación con el tópico, entre 0 y 1. Mientras más alto, más fuerte la relación. | `0.85` |
| `is_primary` | Principal | sí/no (true/false) | Indica si es el tópico principal (true) o uno secundario (false). | `true` |
| `name` | Tópico | texto | Nombre del tópico. |  |
| `field_name` | Campo | texto | Campo al que pertenece el tópico. |  |
| `domain_name` | Dominio | texto | Dominio (nivel más general) al que pertenece el tópico. |  |

## Columnas que solo sirven para filtrar

Se pueden usar en los filtros del visor, pero no salen como columnas del archivo principal.

| Columna | Etiqueta en el visor | Tipo | Descripción | Ejemplo |
|---|---|---|---|---|
| `affiliation_id` | Institución, facultad, departamento o grupo | identificador | Filtro: personas con esa institución o grupo entre sus afiliaciones. No aparece como columna en la descarga. |  |
| `state` | Departamento o estado de una afiliación | texto | Filtro: departamento o estado de alguna de sus afiliaciones. No aparece como columna en la descarga. |  |
| `city` | Ciudad de una afiliación | texto | Filtro: ciudad de alguna de sus afiliaciones. No aparece como columna en la descarga. |  |

Los ejemplos son inventados, solo muestran la forma del dato.

[Volver al diccionario](README.md) · [Guía de descargas](../guia_descargas.md)
