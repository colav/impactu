# Tabla `person_topics`

Tópicos en los que trabaja la persona.

- **Entidad:** [Personas](../er_person.md)
- **Registros en la versión vigente:** 1.011.460
- **Clave:** `person_id`

## Columnas

| Columna | Tipo | Admite vacío | Descripción | Publicación |
|---|---|---|---|---|
| `person_id` | texto | no | Identificador ImpactU de la persona. Sirve para unir con el tema Personas. | Sí |
| `topic_id` | texto | no | Identificador del tópico. Sirve para unir con el tema Tópicos. | Sí |
| `score` | número decimal | sí | Puntaje de relación con el tópico, entre 0 y 1. Mientras más alto, más fuerte la relación. | Sí |
| `is_primary` | sí/no (true/false) | no | Indica si es el tópico principal (true) o uno secundario (false). | Sí |

## Relaciones

- `person_id` une con `person_id` de [`person`](person.md) (muchas filas de esta tabla por cada registro de la principal).
- `topic_id` une con `topic_id` de [`topics`](topics.md).

[Volver a las tablas](README.md) · [Entidades](../er_general.md)
