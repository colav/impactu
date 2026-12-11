# Tabla `patent_rankings`

Clasificaciones de la patente.

- **Entidad:** [Patentes](../er_patents.md)
- **Registros en la versión vigente:** 14.738
- **Clave:** `patent_id`

## Columnas

| Columna | Tipo | Admite vacío | Descripción | Publicación |
|---|---|---|---|---|
| `patent_id` | texto | no | Identificador ImpactU del registro de «Patentes» al que pertenece la fila. Une con `patent_id` de la tabla `patents`. | Sí |
| `source` | texto | no | Sistema de clasificación. | Sí |
| `rank` | texto | sí | Clasificación o categoría obtenida, según la fuente indicada. | Sí |
| `level` | número entero | sí | Nivel de la clasificación. | Sí |
| `date` | fecha | sí | Fecha de la clasificación. | Sí |

## Relaciones

- `patent_id` une con `patent_id` de [`patents`](patents.md) (muchas filas de esta tabla por cada registro de la principal).

[Volver a las tablas](README.md) · [Entidades](../er_general.md)
