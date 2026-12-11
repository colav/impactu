# Instituciones y grupos

Instituciones, grupos de investigación, facultades y departamentos. Cada fila es una institución o un grupo.

Cada archivo se identifica con la clave `affiliation_id`. Las columnas de la tabla de abajo llevan el mismo nombre que verá en el archivo CSV.

## Archivos de descarga

| Archivo | Qué contiene |
|---|---|
| `impactu_afiliaciones_<filtros>_<fecha>.csv` | Una fila por registro de «Instituciones y grupos». |
| `impactu_afiliaciones_affiliation_names_<filtros>_<fecha>.csv` | Nombres de la institución en distintos idiomas y fuentes. Se une con el archivo principal por `affiliation_id`. |
| `impactu_afiliaciones_affiliation_types_<filtros>_<fecha>.csv` | Tipo de institución según cada clasificación. Se une con el archivo principal por `affiliation_id`. |
| `impactu_afiliaciones_affiliation_addresses_<filtros>_<fecha>.csv` | Ubicación de la institución. Una institución puede tener más de una dirección. Se une con el archivo principal por `affiliation_id`. |
| `impactu_afiliaciones_affiliation_relations_<filtros>_<fecha>.csv` | Relaciones entre instituciones (por ejemplo, una facultad que pertenece a una universidad). Se une con el archivo principal por `affiliation_id`. |
| `impactu_afiliaciones_affiliation_external_ids_<filtros>_<fecha>.csv` | Identificadores de la institución en otros sistemas (por ejemplo ROR o código de grupo). Solo salen los identificadores públicos. Se une con el archivo principal por `affiliation_id`. |
| `impactu_afiliaciones_affiliation_external_urls_<filtros>_<fecha>.csv` | Enlaces de la institución (por ejemplo su página web). Se une con el archivo principal por `affiliation_id`. |

`<filtros>` y `<fecha>` los pone el visor: los filtros que usó y la fecha de corte de los datos.

## Archivo principal: `impactu_afiliaciones_<filtros>_<fecha>.csv`

| Columna | Etiqueta en el visor | Tipo | Descripción | Ejemplo |
|---|---|---|---|---|
| `affiliation_id` | ID ImpactU | identificador | Identificador ImpactU de la institución o el grupo. Es la llave para unir con las tablas relacionadas. |  |
| `title` | Título | texto | Título del registro; la descarga lo incluye siempre. |  |
| `name` | Nombre | texto | Nombre principal. | `Universidad de Ejemplo` |
| `year_established` | Año de fundación | número entero | Año de fundación. | `12` |
| `status` | Estado | texto | Estado de la institución (por ejemplo activa). |  |
| `products_count` | Productos | número entero | Número de productos de ImpactU asociados. | `12` |
| `citations_count_openalex` | Citas (OpenAlex) | número entero | Número de citas según OpenAlex. | `12` |
| `citations_count_scholar` | Citas (Google Scholar) | número entero | Número de citas según Google Scholar. | `12` |
| `h_index` | Índice H | número entero | Índice H. | `12` |
| `h5_index` | Índice H5 | número entero | Índice H calculado con los últimos cinco años. | `12` |
| `abbreviations` | Siglas | lista de valores | Siglas con las que se conoce. | `(varios valores)` |
| `data_sources` | Fuentes de datos | lista de valores | Fuentes de datos que aportaron información a este registro. | `(varios valores)` |
| `status_source` | Fuente del estado | texto | Fuente que informa el estado. |  |
| `aliases` | Alias | lista de valores | Otros nombres con los que se conoce. | `(varios valores)` |

## Tabla relacionada: `impactu_afiliaciones_affiliation_names_<filtros>_<fecha>.csv`

Nombres de la institución en distintos idiomas y fuentes.

| Columna | Etiqueta en el visor | Tipo | Descripción | Ejemplo |
|---|---|---|---|---|
| `affiliation_id` | ID ImpactU | identificador | Identificador ImpactU de la institución o el grupo. Sirve para unir con el tema Instituciones y grupos. Une con la columna affiliation_id del archivo principal. |  |
| `name` | Nombre | texto | Nombre de la institución en ese idioma y fuente. |  |
| `lang` | Idioma | texto | Idioma del texto, con el código de dos letras (es, en, pt…). | `es` |
| `source` | Fuente | texto | Fuente de datos de la que viene este registro (por ejemplo OpenAlex, Minciencias o ORCID). |  |

## Tabla relacionada: `impactu_afiliaciones_affiliation_types_<filtros>_<fecha>.csv`

Tipo de institución según cada clasificación.

| Columna | Etiqueta en el visor | Tipo | Descripción | Ejemplo |
|---|---|---|---|---|
| `affiliation_id` | ID ImpactU | identificador | Identificador ImpactU de la institución o el grupo. Sirve para unir con el tema Instituciones y grupos. Une con la columna affiliation_id del archivo principal. |  |
| `source` | Clasificación | texto | Clasificación que asigna el tipo. |  |
| `type` | Tipo | texto | Tipo de institución (por ejemplo educación, empresa o grupo de investigación). |  |

## Tabla relacionada: `impactu_afiliaciones_affiliation_addresses_<filtros>_<fecha>.csv`

Ubicación de la institución. Una institución puede tener más de una dirección.

| Columna | Etiqueta en el visor | Tipo | Descripción | Ejemplo |
|---|---|---|---|---|
| `affiliation_id` | ID ImpactU | identificador | Identificador ImpactU de la institución o el grupo. Sirve para unir con el tema Instituciones y grupos. Une con la columna affiliation_id del archivo principal. |  |
| `city` | Ciudad | texto | Ciudad. | `Ciudad de Ejemplo` |
| `state` | Departamento o estado | texto | Departamento, estado o provincia. |  |
| `country` | País | texto | País. |  |
| `country_code` | Código de país | texto | Código de dos letras del país. | `CO` |
| `city_code` | Código de la ciudad | texto | Código de la ciudad. |  |
| `state_code` | Código del departamento o estado | texto | Código del departamento, estado o provincia. |  |
| `lat` | Latitud | número decimal | Latitud, en grados decimales. | `0.85` |
| `lng` | Longitud | número decimal | Longitud, en grados decimales. | `0.85` |

## Tabla relacionada: `impactu_afiliaciones_affiliation_relations_<filtros>_<fecha>.csv`

Relaciones entre instituciones (por ejemplo, una facultad que pertenece a una universidad).

| Columna | Etiqueta en el visor | Tipo | Descripción | Ejemplo |
|---|---|---|---|---|
| `affiliation_id` | ID ImpactU | identificador | Identificador ImpactU de la institución o el grupo. Sirve para unir con el tema Instituciones y grupos. Une con la columna affiliation_id del archivo principal. |  |
| `related_name` | Relacionada con | texto | Nombre de la institución relacionada. |  |
| `related_id` | ID | identificador | Identificador ImpactU de la institución relacionada. |  |

## Tabla relacionada: `impactu_afiliaciones_affiliation_external_ids_<filtros>_<fecha>.csv`

Identificadores de la institución en otros sistemas (por ejemplo ROR o código de grupo). Solo salen los identificadores públicos.

| Columna | Etiqueta en el visor | Tipo | Descripción | Ejemplo |
|---|---|---|---|---|
| `affiliation_id` | ID ImpactU | identificador | Identificador ImpactU de la institución o el grupo. Sirve para unir con el tema Instituciones y grupos. Une con la columna affiliation_id del archivo principal. |  |
| `source` | Fuente | texto | Sistema que asigna el identificador. |  |
| `id` | Identificador | identificador | Identificador de la institución en ese sistema. |  |

## Tabla relacionada: `impactu_afiliaciones_affiliation_external_urls_<filtros>_<fecha>.csv`

Enlaces de la institución (por ejemplo su página web).

| Columna | Etiqueta en el visor | Tipo | Descripción | Ejemplo |
|---|---|---|---|---|
| `affiliation_id` | ID ImpactU | identificador | Identificador ImpactU de la institución o el grupo. Sirve para unir con el tema Instituciones y grupos. Une con la columna affiliation_id del archivo principal. |  |
| `source` | Fuente | texto | Origen del enlace. |  |
| `url` | Enlace | texto | Dirección web. |  |

## Columnas que solo sirven para filtrar

Se pueden usar en los filtros del visor, pero no salen como columnas del archivo principal.

| Columna | Etiqueta en el visor | Tipo | Descripción | Ejemplo |
|---|---|---|---|---|
| `type` | Tipo | texto | Filtro: tipo de institución (por ejemplo educación o grupo de investigación). No aparece como columna en la descarga; use la tabla «tipos». |  |
| `country_code` | País | texto | Filtro: país, con el código de dos letras. No aparece como columna en la descarga. |  |
| `state` | Departamento o estado | texto | Filtro: departamento o estado. No aparece como columna en la descarga; use la tabla «ubicación». |  |
| `city` | Ciudad | texto | Filtro: ciudad. No aparece como columna en la descarga; use la tabla «ubicación». |  |

Los ejemplos son inventados, solo muestran la forma del dato.

[Volver al diccionario](README.md) · [Guía de descargas](../guia_descargas.md)
