# Tabla `patent_types`

Tipo de patente según cada clasificación.

- **Entidad:** [Patentes](../er_patents.md)
- **Registros en la versión vigente:** 19.643
- **Clave:** `patent_id`

## Columnas

| Columna | Tipo | Admite vacío | Descripción | Publicación |
|---|---|---|---|---|
| `patent_id` | texto | no | Identificador ImpactU del registro de «Patentes» al que pertenece la fila. Une con `patent_id` de la tabla `patents`. | Sí |
| `source` | texto | no | Clasificación que asigna el tipo. | Sí |
| `type` | texto | no | Tipo de patente. | Sí |
| `level` | número entero | sí | Nivel dentro de la jerarquía de la clasificación (0 es el más general). | Sí |
| `parent` | texto | sí | Tipo superior dentro de la jerarquía de la clasificación. | Sí |
| `code` | texto | sí | Código del tipo en la clasificación. | Sí |
| `class` | texto | sí | Clase o grupo del tipo en la clasificación. | Sí |

## Relaciones

- `patent_id` une con `patent_id` de [`patents`](patents.md) (muchas filas de esta tabla por cada registro de la principal).

[Volver a las tablas](README.md) · [Entidades](../er_general.md)
