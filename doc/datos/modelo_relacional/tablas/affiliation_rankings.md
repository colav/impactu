# Tabla `affiliation_rankings`

Clasificaciones o reconocimientos de la institución o del grupo, con su vigencia.

- **Entidad:** [Instituciones y grupos](../er_affiliations.md)
- **Registros en la versión vigente:** 67.746
- **Clave:** `affiliation_id`

## Columnas

| Columna | Tipo | Admite vacío | Descripción | Publicación |
|---|---|---|---|---|
| `affiliation_id` | texto | no | Identificador ImpactU de la institución o el grupo. Sirve para unir con el tema Instituciones y grupos. | Sí |
| `source` | texto | no | Sistema de clasificación. | Sí |
| `rank` | texto | sí | Clasificación o categoría obtenida, según la fuente indicada. | Sí |
| `rank_order` | número entero | sí | Número para ordenar las categorías de la clasificación (menor es mejor). | Sí |
| `date` | fecha | sí | Fecha de la clasificación. | Sí |
| `from_date` | fecha | sí | Inicio del período de vigencia. | Sí |
| `to_date` | fecha | sí | Fin del período de vigencia. | Sí |
| `status` | sí/no (true/false) | sí | Indica si la clasificación está vigente. | Sí |
| `accreditation_resolution` | texto | sí | Acto o resolución que acredita la clasificación. | Sí |

## Relaciones

- `affiliation_id` une con `affiliation_id` de [`affiliations`](affiliations.md) (muchas filas de esta tabla por cada registro de la principal).

[Volver a las tablas](README.md) · [Entidades](../er_general.md)
