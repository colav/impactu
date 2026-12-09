# Tabla `patent_external_urls`

Enlaces de la patente.

- **Entidad:** [Patentes](../er_patents.md)
- **Registros en la versión vigente:** 10.944
- **Clave:** `patent_id`

## Columnas

| Columna | Tipo | Admite vacío | Descripción | Publicación |
|---|---|---|---|---|
| `patent_id` | texto | no | Identificador ImpactU del registro de «Patentes» al que pertenece la fila. Une con `patent_id` de la tabla `patents`. | Sí |
| `source` | texto | no | Origen del enlace. | Sí |
| `url` | texto | no | Dirección web. | Sí |

## Relaciones

- `patent_id` une con `patent_id` de [`patents`](patents.md) (muchas filas de esta tabla por cada registro de la principal).

[Volver a las tablas](README.md) · [Entidades](../er_general.md)
