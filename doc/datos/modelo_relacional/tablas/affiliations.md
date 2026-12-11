# Tabla `affiliations`

Instituciones, grupos de investigación, facultades y departamentos: una fila por unidad.

- **Entidad:** [Instituciones y grupos](../er_affiliations.md)
- **Registros en la versión vigente:** 58.588
- **Clave:** `affiliation_id`

## Columnas

| Columna | Tipo | Admite vacío | Descripción | Publicación |
|---|---|---|---|---|
| `affiliation_id` | texto | no | Identificador ImpactU de la institución o el grupo. Es la llave para unir con las tablas relacionadas. | Sí |
| `name` | texto | sí | Nombre principal. | Sí |
| `year_established` | número entero | sí | Año de fundación. | Sí |
| `status` | texto | sí | Estado de la institución (por ejemplo activa). | Sí |
| `status_source` | texto | sí | Fuente que informa el estado. | Sí |
| `abbreviations` | lista de valores | no | Siglas con las que se conoce. | Sí |
| `aliases` | lista de valores | no | Otros nombres con los que se conoce. | Sí |
| `h_index` | número entero | sí | Índice H. | Sí |
| `h5_index` | número entero | sí | Índice H calculado con los últimos cinco años. | Sí |
| `products_count` | número entero | sí | Número de productos de ImpactU asociados. | Sí |
| `citations_count_openalex` | número entero | sí | Número de citas según OpenAlex. | Sí |
| `citations_count_scholar` | número entero | sí | Número de citas según Google Scholar. | Sí |
| `data_sources` | lista de valores | no | Fuentes de datos que aportaron información a este registro. | Sí |
| `updated_at` | fecha y hora | sí | Fecha y hora de la última actualización del registro en ImpactU. | Sí |

## Tablas que se unen a esta

- [`affiliation_addresses`](affiliation_addresses.md)
- [`affiliation_descriptions`](affiliation_descriptions.md)
- [`affiliation_external_ids`](affiliation_external_ids.md)
- [`affiliation_external_urls`](affiliation_external_urls.md)
- [`affiliation_names`](affiliation_names.md)
- [`affiliation_rankings`](affiliation_rankings.md)
- [`affiliation_relations`](affiliation_relations.md)
- [`affiliation_subjects`](affiliation_subjects.md)
- [`affiliation_types`](affiliation_types.md)

[Volver a las tablas](README.md) · [Entidades](../er_general.md)
