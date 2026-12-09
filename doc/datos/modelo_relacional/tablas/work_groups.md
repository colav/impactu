# Tabla `work_groups`

Grupos de investigación a los que se asocia el producto.

- **Entidad:** [Productos](../er_works.md)
- **Registros en la versión vigente:** 1.443.272
- **Clave:** `work_id`

## Columnas

| Columna | Tipo | Admite vacío | Descripción | Publicación |
|---|---|---|---|---|
| `work_id` | texto | no | Identificador ImpactU del registro de «Productos» al que pertenece la fila. Une con `work_id` de la tabla `works`. | Sí |
| `group_id` | texto | no | Identificador ImpactU del grupo de investigación. | Sí |

## Relaciones

- `work_id` une con `work_id` de [`works`](works.md) (muchas filas de esta tabla por cada registro de la principal).
- `group_id` une con `affiliation_id` de [`affiliations`](affiliations.md).

[Volver a las tablas](README.md) · [Entidades](../er_general.md)
