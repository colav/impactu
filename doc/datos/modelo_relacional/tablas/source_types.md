# Tabla `source_types`

Tipo de fuente (revista, repositorio, libro…).

- **Entidad:** [Fuentes](../er_sources.md)
- **Registros en la versión vigente:** 484.253
- **Clave:** `source_id`

## Columnas

| Columna | Tipo | Admite vacío | Descripción | Publicación |
|---|---|---|---|---|
| `source_id` | texto | no | Identificador ImpactU del registro de «Fuentes» al que pertenece la fila. Une con `source_id` de la tabla `sources`. | Sí |
| `source` | texto | no | Clasificación que asigna el tipo. | Sí |
| `type` | texto | no | Tipo de fuente. | Sí |

## Relaciones

- `source_id` une con `source_id` de [`sources`](sources.md) (muchas filas de esta tabla por cada registro de la principal).

[Volver a las tablas](README.md) · [Entidades](../er_general.md)
