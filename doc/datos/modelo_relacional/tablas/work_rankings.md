# Tabla `work_rankings`

Clasificaciones del producto (por ejemplo la categoría de la revista en el momento de la medición).

- **Entidad:** [Productos](../er_works.md)
- **Registros en la versión vigente:** 6.016.900
- **Clave:** `work_id`

## Columnas

| Columna | Tipo | Admite vacío | Descripción | Publicación |
|---|---|---|---|---|
| `work_id` | texto | no | Identificador ImpactU del registro de «Productos» al que pertenece la fila. Une con `work_id` de la tabla `works`. | Sí |
| `source` | texto | no | Sistema de clasificación. | Sí |
| `rank` | texto | sí | Clasificación o categoría obtenida, según la fuente indicada. | Sí |
| `level` | número entero | sí | Nivel de la clasificación. | Sí |
| `date` | fecha | sí | Fecha de la clasificación. | Sí |

## Relaciones

- `work_id` une con `work_id` de [`works`](works.md) (muchas filas de esta tabla por cada registro de la principal).

[Volver a las tablas](README.md) · [Entidades](../er_general.md)
