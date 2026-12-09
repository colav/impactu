# Tabla `work_references`

Referencias bibliográficas que cita el producto.

- **Entidad:** [Productos](../er_works.md)
- **Registros en la versión vigente:** 16.021.701
- **Clave:** `work_id`

## Columnas

| Columna | Tipo | Admite vacío | Descripción | Publicación |
|---|---|---|---|---|
| `work_id` | texto | no | Identificador ImpactU del registro de «Productos» al que pertenece la fila. Une con `work_id` de la tabla `works`. | Sí |
| `referenced_id` | texto | no | Identificador del producto citado. Cuando el producto citado está en ImpactU, une con Productos. | Sí |
| `source` | texto | no | Fuente de la que viene la referencia. | Sí |

## Relaciones

- `work_id` une con `work_id` de [`works`](works.md) (muchas filas de esta tabla por cada registro de la principal).
- `referenced_id` une con `work_id` de [`works`](works.md).

[Volver a las tablas](README.md) · [Entidades](../er_general.md)
