# Tabla `source_rankings`

Clasificaciones de la fuente en índices como Scimago o Publindex, por categoría y período.

- **Entidad:** [Fuentes](../er_sources.md)
- **Registros en la versión vigente:** 4.269.194
- **Clave:** `source_id`

## Columnas

| Columna | Tipo | Admite vacío | Descripción | Publicación |
|---|---|---|---|---|
| `source_id` | texto | no | Identificador ImpactU del registro de «Fuentes» al que pertenece la fila. Une con `source_id` de la tabla `sources`. | Sí |
| `source` | texto | no | Índice o sistema de clasificación. | Sí |
| `category_name` | texto | sí | Categoría temática o del índice en la que se clasifica la fuente. | Sí |
| `rank` | texto | sí | Posición o categoría que obtiene la fuente (por ejemplo Q1 o A1). | Sí |
| `rank_order` | número entero | sí | Número para ordenar las categorías de la clasificación (menor es mejor). | Sí |
| `from_date` | fecha | sí | Inicio del período de vigencia. | Sí |
| `to_date` | fecha | sí | Fin del período de vigencia. | Sí |
| `issn` | texto | sí | ISSN con el que se hizo la clasificación. | Sí |

## Relaciones

- `source_id` une con `source_id` de [`sources`](sources.md) (muchas filas de esta tabla por cada registro de la principal).

[Volver a las tablas](README.md) · [Entidades](../er_general.md)
