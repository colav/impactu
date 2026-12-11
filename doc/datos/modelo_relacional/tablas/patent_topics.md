# Tabla `patent_topics`

Tópicos con los que se clasifica la patente.

- **Entidad:** [Patentes](../er_patents.md)
- **Registros en la versión vigente:** 7.917
- **Clave:** `patent_id`

## Columnas

| Columna | Tipo | Admite vacío | Descripción | Publicación |
|---|---|---|---|---|
| `patent_id` | texto | no | Identificador ImpactU del registro de «Patentes» al que pertenece la fila. Une con `patent_id` de la tabla `patents`. | Sí |
| `topic_id` | texto | no | Identificador del tópico. Sirve para unir con el tema Tópicos. | Sí |
| `score` | número decimal | sí | Puntaje de relación con el tópico, entre 0 y 1. Mientras más alto, más fuerte la relación. | Sí |
| `is_primary` | sí/no (true/false) | no | Indica si es el tópico principal (true) o uno secundario (false). | Sí |

## Relaciones

- `patent_id` une con `patent_id` de [`patents`](patents.md) (muchas filas de esta tabla por cada registro de la principal).
- `topic_id` une con `topic_id` de [`topics`](topics.md).

[Volver a las tablas](README.md) · [Entidades](../er_general.md)
