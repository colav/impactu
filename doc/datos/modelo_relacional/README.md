# Modelo relacional de ImpactU

Los datos públicos de ImpactU están organizados como un **modelo relacional**: varias tablas, cada una con filas y columnas, que se unen entre sí por claves. Esta carpeta describe todas las tablas públicas y sus columnas. Sirve para:

- **Consultar** los datos con herramientas de análisis (hojas de cálculo, Power BI, R, Python, DuckDB) sabiendo qué trae cada tabla y cómo unirlas.
- **Entender las descargas**: los archivos que baja del visor y los archivos completos de cada tabla siguen este modelo.
- **Construir sus propios análisis** sin reconstruir las relaciones a mano.

## Qué hay aquí

| Documento | Contenido |
|---|---|
| [Modelo general](er_general.md) | Las ocho entidades con sus tablas y cómo se conectan entre sí |
| Un diagrama por entidad | [Productos](er_works.md) · [Personas](er_person.md) · [Instituciones y grupos](er_affiliations.md) · [Fuentes](er_sources.md) · [Proyectos](er_projects.md) · [Patentes](er_patents.md) · [Eventos](er_events.md) · [Tópicos y materias](er_topics.md), con columnas y tipos |
| [Tablas](tablas/README.md) | Una página por tabla: columnas, tipo, si admite vacío, descripción y si se publica |

## Cómo está organizado

- **Una tabla por entidad.** La tabla principal tiene una fila por registro: `works` (productos), `person` (personas), `affiliations` (instituciones y grupos), `sources` (fuentes), `projects` (proyectos), `patents` (patentes), `events` (participaciones en eventos) y `topics` (tópicos).
- **Una tabla por cada lista de la entidad.** Lo que un registro tiene en varias unidades (autores, títulos, tópicos, identificadores…) va en una tabla propia, con el nombre `<entidad>_<lista>`: por ejemplo `work_authors` (autores de cada producto) o `person_topics` (tópicos de cada persona).
- **Una clave por entidad**, llamada `<entidad>_id`: `work_id`, `person_id`, `affiliation_id`, `source_id`, `project_id`, `patent_id`, `event_id`, `topic_id`. Las tablas de lista traen la clave de su entidad en la primera columna, y así se unen con la principal.
- **`position` indica el orden** en las listas de personas (autores, inventores, participantes): 1 es el primero. La tabla de afiliaciones de esas personas usa la misma posición.
- **Las claves de otras entidades** (`person_id` en autores, `affiliation_id` en afiliaciones, `topic_id` en tópicos…) permiten saltar de una entidad a otra. `group_id` y `related_id` también son identificadores de Instituciones y grupos.
- **Columnas vacías son normales**: «Admite vacío» indica si una columna puede venir sin valor.

## Qué se publica y qué no

Se publican todas las tablas y columnas del modelo, salvo las siguientes exclusiones, señaladas en cada página con «No se publica» (sin mostrar valores):

- `id_parts` (partes internas de los identificadores externos).
- Identificadores externos de fuentes que no se han revisado como públicas: cada tabla `*_external_ids` explica qué fuentes salen. Por ejemplo, de las patentes no sale el número de registro.
- NIT de personas naturales, porque equivale a su cédula.
- Números de seis o más dígitos dentro de los nombres de persona.

Las tablas `subjects` y `subject_external_ids` son de referencia (vocabulario de materias) y no contienen datos personales. Más detalle en [Fuentes, cobertura y limitaciones](../fuentes_y_limitaciones.md).

## Cómo unir tablas: ejemplo

Para listar los autores de los productos de un año: tome `works` filtrado por `year_published`, únala con `work_authors` por `work_id` y, para ver los datos de cada autor, con `person` por `person_id`. La [guía de descargas](../guia_descargas.md) muestra el paso a paso en Excel y Power BI.

[Volver al inicio de la documentación](../README.md)
