# Tabla `work_topics`

Tópicos con los que se clasifica cada producto.

- **Entidad:** [Productos](../er_works.md)
- **Registros en la versión vigente:** 4.325.851
- **Clave:** `work_id`

## Columnas

| Columna | Tipo | Admite vacío | Descripción | Publicación |
|---|---|---|---|---|
| `work_id` | texto | no | Identificador ImpactU del registro de «Productos» al que pertenece la fila. Une con `work_id` de la tabla `works`. | Sí |
| `topic_id` | texto | no | Identificador del tópico. Sirve para unir con el tema Tópicos. | Sí |
| `score` | número decimal | sí | Puntaje de relación con el tópico, entre 0 y 1. Mientras más alto, más fuerte la relación. | Sí |
| `is_primary` | sí/no (true/false) | no | Indica si es el tópico principal (true) o uno secundario (false). | Sí |

## Relaciones

- `work_id` une con `work_id` de [`works`](works.md) (muchas filas de esta tabla por cada registro de la principal).
- `topic_id` une con `topic_id` de [`topics`](topics.md).

[Volver a las tablas](README.md) · [Entidades](../er_general.md)
