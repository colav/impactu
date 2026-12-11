# Tabla `source_external_ids`

Identificadores de la fuente en otros sistemas (por ejemplo ISSN).

- **Entidad:** [Fuentes](../er_sources.md)
- **Registros en la versión vigente:** 925.945
- **Clave:** `source_id`

## Columnas

| Columna | Tipo | Admite vacío | Descripción | Publicación |
|---|---|---|---|---|
| `source_id` | texto | no | Identificador ImpactU del registro de «Fuentes» al que pertenece la fila. Une con `source_id` de la tabla `sources`. | Sí |
| `source` | texto | no | Sistema que asigna el identificador. | Sí |
| `id` | texto | no | Identificador de la fuente en ese sistema. | Sí |

## Relaciones

- `source_id` une con `source_id` de [`sources`](sources.md) (muchas filas de esta tabla por cada registro de la principal).

## Qué se publica

- Solo se publican identificadores de fuentes revisadas como públicas; la lista está en la descarga completa.

[Volver a las tablas](README.md) · [Entidades](../er_general.md)
