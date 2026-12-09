# Tabla `work_external_urls`

Enlaces del producto (página en la fuente, repositorio, texto completo).

- **Entidad:** [Productos](../er_works.md)
- **Registros en la versión vigente:** 4.102.972
- **Clave:** `work_id`

## Columnas

| Columna | Tipo | Admite vacío | Descripción | Publicación |
|---|---|---|---|---|
| `work_id` | texto | no | Identificador ImpactU del registro de «Productos» al que pertenece la fila. Une con `work_id` de la tabla `works`. | Sí |
| `source` | texto | no | Origen del enlace. | Sí |
| `url` | texto | no | Dirección web. | Sí |
| `repository_url` | texto | sí | Enlace del repositorio donde está el producto, si aplica. | Sí |
| `repository_affiliation_id` | texto | sí | Institución a la que pertenece el repositorio. Une con Instituciones y grupos. | Sí |

## Relaciones

- `work_id` une con `work_id` de [`works`](works.md) (muchas filas de esta tabla por cada registro de la principal).
- `repository_affiliation_id` une con `affiliation_id` de [`affiliations`](affiliations.md).

[Volver a las tablas](README.md) · [Entidades](../er_general.md)
