# Tabla `source_topics`

Tópicos de los productos que publica la fuente.

- **Entidad:** [Fuentes](../er_sources.md)
- **Registros en la versión vigente:** 646.168
- **Clave:** `source_id`

## Columnas

| Columna | Tipo | Admite vacío | Descripción | Publicación |
|---|---|---|---|---|
| `source_id` | texto | no | Identificador ImpactU del registro de «Fuentes» al que pertenece la fila. Une con `source_id` de la tabla `sources`. | Sí |
| `topic_id` | texto | no | Identificador del tópico. Sirve para unir con el tema Tópicos. | Sí |
| `score` | número decimal | sí | Puntaje de relación con el tópico, entre 0 y 1. Mientras más alto, más fuerte la relación. | Sí |
| `works_count` | número entero | sí | Número de productos de la fuente en ese tópico. | Sí |
| `kind` | texto | no | Clase de relación entre la fuente y el tópico. | Sí |

## Relaciones

- `source_id` une con `source_id` de [`sources`](sources.md) (muchas filas de esta tabla por cada registro de la principal).
- `topic_id` une con `topic_id` de [`topics`](topics.md).

[Volver a las tablas](README.md) · [Entidades](../er_general.md)
