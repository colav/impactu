# Tabla `project_external_ids`

Identificadores del proyecto en otros sistemas (por ejemplo, código institucional). Solo salen las fuentes públicas.

- **Entidad:** [Proyectos](../er_projects.md)
- **Registros en la versión vigente:** 1.274.625
- **Clave:** `project_id`

## Columnas

| Columna | Tipo | Admite vacío | Descripción | Publicación |
|---|---|---|---|---|
| `project_id` | texto | no | Identificador ImpactU del registro de «Proyectos» al que pertenece la fila. Une con `project_id` de la tabla `projects`. | Sí |
| `source` | texto | no | Sistema que asigna el identificador. | Sí |
| `id` | texto | no | Identificador del proyecto en ese sistema. | Sí |
| `id_parts` | mapa de claves y valores | no | Partes internas del identificador. No se publica; use la columna «Identificador». | **No se publica** |

## Relaciones

- `project_id` une con `project_id` de [`projects`](projects.md) (muchas filas de esta tabla por cada registro de la principal).

## Qué se publica

- Solo se publican las filas cuya fuente es: `codigo`, `scienti`, `minciencias`.
- Las columnas marcadas «No se publica» no están en las descargas completas.

[Volver a las tablas](README.md) · [Entidades](../er_general.md)
