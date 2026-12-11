# Tabla `patent_groups`

Grupos de investigación a los que se asocia la patente.

- **Entidad:** [Patentes](../er_patents.md)
- **Registros en la versión vigente:** 4.611
- **Clave:** `patent_id`

## Columnas

| Columna | Tipo | Admite vacío | Descripción | Publicación |
|---|---|---|---|---|
| `patent_id` | texto | no | Identificador ImpactU del registro de «Patentes» al que pertenece la fila. Une con `patent_id` de la tabla `patents`. | Sí |
| `group_id` | texto | no | Identificador ImpactU del grupo de investigación. Sirve para unir con el tema Instituciones y grupos. | Sí |

## Relaciones

- `patent_id` une con `patent_id` de [`patents`](patents.md) (muchas filas de esta tabla por cada registro de la principal).
- `group_id` une con `affiliation_id` de [`affiliations`](affiliations.md).

[Volver a las tablas](README.md) · [Entidades](../er_general.md)
