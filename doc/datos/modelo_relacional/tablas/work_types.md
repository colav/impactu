# Tabla `work_types`

Tipo de producto según cada clasificación (por ejemplo artículo, libro o capítulo).

- **Entidad:** [Productos](../er_works.md)
- **Registros en la versión vigente:** 14.345.251
- **Clave:** `work_id`

## Columnas

| Columna | Tipo | Admite vacío | Descripción | Publicación |
|---|---|---|---|---|
| `work_id` | texto | no | Identificador ImpactU del registro de «Productos» al que pertenece la fila. Une con `work_id` de la tabla `works`. | Sí |
| `source` | texto | no | Clasificación que asigna el tipo (por ejemplo OpenAlex o Minciencias). | Sí |
| `type` | texto | no | Tipo de producto en esa clasificación. | Sí |
| `level` | número entero | sí | Nivel dentro de la jerarquía de la clasificación (0 es el más general). | Sí |
| `parent` | texto | sí | Tipo superior dentro de la jerarquía de la clasificación. | Sí |
| `code` | texto | sí | Código del tipo en la clasificación. | Sí |
| `class` | texto | sí | Clase o grupo del tipo en la clasificación. | Sí |

## Relaciones

- `work_id` une con `work_id` de [`works`](works.md) (muchas filas de esta tabla por cada registro de la principal).

[Volver a las tablas](README.md) · [Entidades](../er_general.md)
