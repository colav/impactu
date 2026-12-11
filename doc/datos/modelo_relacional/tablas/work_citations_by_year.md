# Tabla `work_citations_by_year`

Citas que recibe el producto en cada año.

- **Entidad:** [Productos](../er_works.md)
- **Registros en la versión vigente:** 2.057.736
- **Clave:** `work_id`, `year` (en conjunto)

## Columnas

| Columna | Tipo | Admite vacío | Descripción | Publicación |
|---|---|---|---|---|
| `work_id` | texto | no | Identificador ImpactU del registro de «Productos» al que pertenece la fila. Une con `work_id` de la tabla `works`. | Sí |
| `year` | número entero | no | Año en que se recibieron las citas. | Sí |
| `cited_by_count` | número entero | no | Número de citas recibidas ese año. | Sí |

## Relaciones

- `work_id` une con `work_id` de [`works`](works.md) (muchas filas de esta tabla por cada registro de la principal).

[Volver a las tablas](README.md) · [Entidades](../er_general.md)
