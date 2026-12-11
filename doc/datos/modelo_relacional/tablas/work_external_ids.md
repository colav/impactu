# Tabla `work_external_ids`

Identificadores del producto en otros sistemas (DOI, identificador de OpenAlex, entre otros).

- **Entidad:** [Productos](../er_works.md)
- **Registros en la versión vigente:** 9.767.913
- **Clave:** `work_id`

## Columnas

| Columna | Tipo | Admite vacío | Descripción | Publicación |
|---|---|---|---|---|
| `work_id` | texto | no | Identificador ImpactU del registro de «Productos» al que pertenece la fila. Une con `work_id` de la tabla `works`. | Sí |
| `source` | texto | no | Sistema que asigna el identificador. | Sí |
| `id` | texto | no | Identificador del producto en ese sistema. | Sí |
| `id_parts` | mapa de claves y valores | no | Partes internas del identificador. No se publica; use la columna «Identificador». | **No se publica** |

## Relaciones

- `work_id` une con `work_id` de [`works`](works.md) (muchas filas de esta tabla por cada registro de la principal).

## Qué se publica

- Solo se publican las filas cuya fuente es: `openalex`, `doi`, `mag`, `pmid`, `issn`, `isbn`, `ismn`, `dspace`, `scholar`, `minciencias`, `scienti`.
- Las columnas marcadas «No se publica» no están en las descargas completas.

[Volver a las tablas](README.md) · [Entidades](../er_general.md)
