# Tabla `topics`

Jerarquía de tópicos: dominio, campo, subcampo y tópico.

- **Entidad:** [Tópicos y materias](../er_topics.md)
- **Registros en la versión vigente:** 4.413
- **Clave:** `topic_id`

## Columnas

| Columna | Tipo | Admite vacío | Descripción | Publicación |
|---|---|---|---|---|
| `topic_id` | texto | no | Identificador del tópico. Es la llave para unir con las tablas de tópicos de productos, personas, proyectos y patentes. | Sí |
| `name` | texto | sí | Nombre del tópico. | Sí |
| `subfield_id` | texto | sí | Identificador del subcampo. | Sí |
| `subfield_name` | texto | sí | Subcampo al que pertenece el tópico. | Sí |
| `field_id` | texto | sí | Identificador del campo. | Sí |
| `field_name` | texto | sí | Campo al que pertenece el tópico. | Sí |
| `domain_id` | texto | sí | Identificador del dominio. | Sí |
| `domain_name` | texto | sí | Dominio al que pertenece el tópico. | Sí |

## Tablas que se unen a esta

- [`patent_topics`](patent_topics.md)
- [`patents`](patents.md)
- [`person`](person.md)
- [`person_topics`](person_topics.md)
- [`project_topics`](project_topics.md)
- [`projects`](projects.md)
- [`source_topics`](source_topics.md)
- [`work_topics`](work_topics.md)
- [`works`](works.md)

[Volver a las tablas](README.md) · [Entidades](../er_general.md)
