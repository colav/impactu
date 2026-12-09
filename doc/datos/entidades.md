# Entidades y cómo se relacionan

Los datos de ImpactU se organizan en **ocho entidades**. Cada una tiene su propia tabla en el visor y una **clave**: un identificador de ImpactU que no cambia entre descargas de la misma versión y que sirve para unir tablas.

| Entidad (tema en el visor) | Qué es una fila | Clave |
|---|---|---|
| Productos | Un producto de investigación (artículo, libro, capítulo, tesis…) | `work_id` |
| Personas | Un investigador o autor | `person_id` |
| Instituciones y grupos | Una universidad, empresa, facultad, departamento o grupo de investigación | `affiliation_id` |
| Fuentes | Una revista, repositorio u otro medio de publicación | `source_id` |
| Proyectos | Un proyecto de investigación | `project_id` |
| Patentes | Una patente o solicitud de patente | `patent_id` |
| Eventos (participaciones) | La participación de **una persona** en un evento: un mismo evento aparece una vez por participante | `event_id` |
| Tópicos | Un tópico de la clasificación temática (dominio, campo, subcampo, tópico) | `topic_id` |

## Cómo se relacionan

```mermaid
flowchart LR
    P[Productos<br/>work_id] -- autores · person_id --> E[Personas<br/>person_id]
    P -- afiliaciones de los autores · affiliation_id --> A[Instituciones y grupos<br/>affiliation_id]
    P -- publicado en · source_id --> F[Fuentes<br/>source_id]
    P -- tópicos · topic_id --> T[Tópicos<br/>topic_id]
    E -- afiliaciones · affiliation_id --> A
    E -- tópicos · topic_id --> T
    Y[Proyectos<br/>project_id] -- participantes · person_id --> E
    Y -- grupos · group_id = affiliation_id --> A
    Y -- tópicos · topic_id --> T
    N[Patentes<br/>patent_id] -- inventores · person_id --> E
    N -- grupos · group_id = affiliation_id --> A
    N -- tópicos · topic_id --> T
    V[Eventos<br/>event_id] -- participantes · person_id --> E
    V -- grupos · group_id = affiliation_id --> A
    A -- relaciones · related_id --> A
```

Cómo leerlo: una flecha significa que una tabla relacionada de la entidad de origen trae la clave de la entidad de destino. Por ejemplo, la tabla de autores de un producto trae `person_id`, y con ese valor se llega a la fila de esa persona en Personas.

## Reglas para unir tablas

- **Una fila principal, varias filas relacionadas.** Un producto tiene varios autores, varios tópicos y varios tipos. En las tablas relacionadas, la clave del producto (`work_id`) se repite en cada fila. Lo mismo ocurre con las demás entidades.
- **Las claves se llaman igual en las dos tablas** y se unen por igualdad exacta. Excepciones: `group_id` (grupo de investigación) se une con `affiliation_id` de Instituciones y grupos, y `related_id` (institución relacionada) también.
- **El orden importa en las listas de personas.** En autores, inventores y participantes, la columna `position` indica el lugar de cada persona. La tabla de afiliaciones de los autores usa la misma `position`: para saber a qué autor pertenece una afiliación se une por (`work_id`, `position`).
- **Un valor vacío en una clave es normal.** Algunos autores no se pudieron identificar y su `person_id` queda vacío; algunos productos no tienen afiliaciones. Vea [las limitaciones](fuentes_y_limitaciones.md).
- **Eventos son participaciones.** Dos filas con títulos iguales pueden ser el mismo evento con dos participantes. Para contar eventos distintos, no cuente filas.

Las columnas de cada archivo descargable están en el [diccionario](diccionario/README.md). Para ver **todas las tablas** del modelo y sus relaciones, con diagramas, vea el [modelo relacional completo](modelo_relacional/README.md).
