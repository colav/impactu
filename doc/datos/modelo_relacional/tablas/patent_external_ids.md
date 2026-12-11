# Tabla `patent_external_ids`

Identificadores de la patente en otros sistemas. Solo salen las fuentes públicas.

- **Entidad:** [Patentes](../er_patents.md)
- **Registros en la versión vigente:** 21.773
- **Clave:** `patent_id`

## Columnas

| Columna | Tipo | Admite vacío | Descripción | Publicación |
|---|---|---|---|---|
| `patent_id` | texto | no | Identificador ImpactU del registro de «Patentes» al que pertenece la fila. Une con `patent_id` de la tabla `patents`. | Sí |
| `source` | texto | no | Sistema que asigna el identificador. | Sí |
| `id` | texto | no | Identificador de la patente en ese sistema. | Sí |
| `id_parts` | mapa de claves y valores | no | Partes internas del identificador. No se publica; use la columna «Identificador». | **No se publica** |

## Relaciones

- `patent_id` une con `patent_id` de [`patents`](patents.md) (muchas filas de esta tabla por cada registro de la principal).

## Qué se publica

- Solo se publican las filas cuya fuente es: `lens`, `scienti`, `minciencias`.
- Las columnas marcadas «No se publica» no están en las descargas completas.

[Volver a las tablas](README.md) · [Entidades](../er_general.md)
