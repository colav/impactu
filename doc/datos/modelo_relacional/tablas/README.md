# Tablas del modelo relacional

Una página por tabla, agrupadas por entidad. La tabla principal de cada entidad tiene una fila por registro; las demás tienen varias filas por registro.

## Productos

| Tabla | Qué contiene |
|---|---|
| [`works`](works.md) | Productos de investigación: una fila por producto. |
| [`work_abstracts`](work_abstracts.md) | Resumen del producto, cuando existe. |
| [`work_author_affiliations`](work_author_affiliations.md) | Instituciones o grupos de cada autor en cada producto. Una fila por producto, autor e institución; un autor puede tener varias. |
| [`work_authors`](work_authors.md) | Autores de cada producto, en el orden en que aparecen. Una fila por producto y autor. |
| [`work_citations_by_year`](work_citations_by_year.md) | Citas que recibe el producto en cada año. |
| [`work_external_ids`](work_external_ids.md) | Identificadores del producto en otros sistemas (DOI, identificador de OpenAlex, entre otros). |
| [`work_external_urls`](work_external_urls.md) | Enlaces del producto (página en la fuente, repositorio, texto completo). |
| [`work_groups`](work_groups.md) | Grupos de investigación a los que se asocia el producto. |
| [`work_minciencias_measurements`](work_minciencias_measurements.md) | Resultados de la medición de grupos e investigadores de Minciencias para el producto: convocatoria, tipología y categoría. |
| [`work_rankings`](work_rankings.md) | Clasificaciones del producto (por ejemplo la categoría de la revista en el momento de la medición). |
| [`work_references`](work_references.md) | Referencias bibliográficas que cita el producto. |
| [`work_rights`](work_rights.md) | Derechos o licencia de uso del producto. |
| [`work_subjects`](work_subjects.md) | Materias con las que se clasifica el producto. |
| [`work_titles`](work_titles.md) | Títulos del producto (un producto puede tener varios, por idioma o fuente). |
| [`work_topics`](work_topics.md) | Tópicos con los que se clasifica cada producto. |
| [`work_types`](work_types.md) | Tipo de producto según cada clasificación (por ejemplo artículo, libro o capítulo). |

## Personas

| Tabla | Qué contiene |
|---|---|
| [`person`](person.md) | Personas (investigadores y autores): una fila por persona. |
| [`person_affiliations`](person_affiliations.md) | Instituciones y grupos en los que ha estado la persona, con cargo y fechas. |
| [`person_degrees`](person_degrees.md) | Formación académica de la persona. |
| [`person_external_ids`](person_external_ids.md) | Identificadores de la persona en otros sistemas (por ejemplo ORCID, OpenAlex o CvLAC). Solo salen las fuentes de identificadores públicos. |
| [`person_rankings`](person_rankings.md) | Clasificaciones de la persona (por ejemplo la categoría de investigador de Minciencias). |
| [`person_subjects`](person_subjects.md) | Materias con las que se clasifica a la persona. |
| [`person_topics`](person_topics.md) | Tópicos en los que trabaja la persona. |

## Instituciones y grupos

| Tabla | Qué contiene |
|---|---|
| [`affiliations`](affiliations.md) | Instituciones, grupos de investigación, facultades y departamentos: una fila por unidad. |
| [`affiliation_addresses`](affiliation_addresses.md) | Ubicación de la institución. Una institución puede tener más de una dirección. |
| [`affiliation_descriptions`](affiliation_descriptions.md) | Descripciones de la institución o del grupo (por ejemplo visión, objetivos o plan de trabajo). |
| [`affiliation_external_ids`](affiliation_external_ids.md) | Identificadores de la institución en otros sistemas (por ejemplo ROR o código de grupo). Solo salen los identificadores públicos. |
| [`affiliation_external_urls`](affiliation_external_urls.md) | Enlaces de la institución (por ejemplo su página web). |
| [`affiliation_names`](affiliation_names.md) | Nombres de la institución en distintos idiomas y fuentes. |
| [`affiliation_rankings`](affiliation_rankings.md) | Clasificaciones o reconocimientos de la institución o del grupo, con su vigencia. |
| [`affiliation_relations`](affiliation_relations.md) | Relaciones entre instituciones (por ejemplo, una facultad que pertenece a una universidad). |
| [`affiliation_subjects`](affiliation_subjects.md) | Materias con las que se clasifica la institución o el grupo. |
| [`affiliation_types`](affiliation_types.md) | Tipo de institución según cada clasificación. |

## Fuentes

| Tabla | Qué contiene |
|---|---|
| [`sources`](sources.md) | Revistas, repositorios y demás fuentes de publicación: una fila por fuente. |
| [`source_external_ids`](source_external_ids.md) | Identificadores de la fuente en otros sistemas (por ejemplo ISSN). |
| [`source_external_urls`](source_external_urls.md) | Enlaces de la fuente (por ejemplo su sitio web). |
| [`source_licenses`](source_licenses.md) | Licencias con las que la fuente publica sus contenidos. |
| [`source_names`](source_names.md) | Nombres de la fuente en distintos idiomas y fuentes. |
| [`source_rankings`](source_rankings.md) | Clasificaciones de la fuente en índices como Scimago o Publindex, por categoría y período. |
| [`source_subjects`](source_subjects.md) | Materias con las que se clasifica la fuente. |
| [`source_topics`](source_topics.md) | Tópicos de los productos que publica la fuente. |
| [`source_types`](source_types.md) | Tipo de fuente (revista, repositorio, libro…). |

## Proyectos

| Tabla | Qué contiene |
|---|---|
| [`projects`](projects.md) | Proyectos de investigación: una fila por proyecto. |
| [`project_author_affiliations`](project_author_affiliations.md) | Instituciones o grupos de cada participante del proyecto. |
| [`project_authors`](project_authors.md) | Participantes de cada proyecto. |
| [`project_external_ids`](project_external_ids.md) | Identificadores del proyecto en otros sistemas (por ejemplo, código institucional). Solo salen las fuentes públicas. |
| [`project_external_urls`](project_external_urls.md) | Enlaces del proyecto. |
| [`project_groups`](project_groups.md) | Grupos de investigación a los que pertenece el proyecto. |
| [`project_rankings`](project_rankings.md) | Clasificaciones del proyecto. |
| [`project_titles`](project_titles.md) | Títulos del proyecto. |
| [`project_topics`](project_topics.md) | Tópicos con los que se clasifica el proyecto. |
| [`project_types`](project_types.md) | Tipo de proyecto según cada clasificación. |

## Patentes

| Tabla | Qué contiene |
|---|---|
| [`patents`](patents.md) | Patentes y solicitudes de patente: una fila por patente. |
| [`patent_abstracts`](patent_abstracts.md) | Resumen de la patente. |
| [`patent_applicants`](patent_applicants.md) | Solicitantes de la patente (personas u organizaciones que la solicitan). |
| [`patent_author_affiliations`](patent_author_affiliations.md) | Instituciones o grupos de cada inventor. |
| [`patent_authors`](patent_authors.md) | Inventores de cada patente. |
| [`patent_external_ids`](patent_external_ids.md) | Identificadores de la patente en otros sistemas. Solo salen las fuentes públicas. |
| [`patent_external_urls`](patent_external_urls.md) | Enlaces de la patente. |
| [`patent_groups`](patent_groups.md) | Grupos de investigación a los que se asocia la patente. |
| [`patent_rankings`](patent_rankings.md) | Clasificaciones de la patente. |
| [`patent_titles`](patent_titles.md) | Títulos de la patente. |
| [`patent_topics`](patent_topics.md) | Tópicos con los que se clasifica la patente. |
| [`patent_types`](patent_types.md) | Tipo de patente según cada clasificación. |

## Eventos (participaciones)

| Tabla | Qué contiene |
|---|---|
| [`events`](events.md) | Participaciones de investigadores en eventos: cada fila es una persona en un evento. |
| [`event_author_affiliations`](event_author_affiliations.md) | Instituciones o grupos de cada participante. |
| [`event_authors`](event_authors.md) | Participantes del evento. |
| [`event_external_ids`](event_external_ids.md) | Identificadores del evento en otros sistemas. Solo salen las fuentes públicas. |
| [`event_groups`](event_groups.md) | Grupos de investigación a los que se asocia el evento. |
| [`event_rankings`](event_rankings.md) | Clasificaciones del evento. |
| [`event_titles`](event_titles.md) | Títulos del evento. |
| [`event_types`](event_types.md) | Tipo de evento según cada clasificación. |

## Tópicos y materias

| Tabla | Qué contiene |
|---|---|
| [`subjects`](subjects.md) | Materias de referencia (vocabulario de clasificación). Tabla de referencia sin datos personales. |
| [`topics`](topics.md) | Jerarquía de tópicos: dominio, campo, subcampo y tópico. |
| [`subject_external_ids`](subject_external_ids.md) | Identificadores de la materia en otros sistemas. |
