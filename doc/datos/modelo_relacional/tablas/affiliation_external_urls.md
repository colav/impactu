# Tabla `affiliation_external_urls`

Enlaces de la institución (por ejemplo su página web).

- **Entidad:** [Instituciones y grupos](../er_affiliations.md)
- **Registros en la versión vigente:** 243.202
- **Clave:** `affiliation_id`

## Columnas

| Columna | Tipo | Admite vacío | Descripción | Publicación |
|---|---|---|---|---|
| `affiliation_id` | texto | no | Identificador ImpactU de la institución o el grupo. Sirve para unir con el tema Instituciones y grupos. | Sí |
| `source` | texto | no | Origen del enlace. | Sí |
| `url` | texto | no | Dirección web. | Sí |

## Relaciones

- `affiliation_id` une con `affiliation_id` de [`affiliations`](affiliations.md) (muchas filas de esta tabla por cada registro de la principal).

[Volver a las tablas](README.md) · [Entidades](../er_general.md)
