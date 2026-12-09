# Tabla `patent_applicants`

Solicitantes de la patente (personas u organizaciones que la solicitan).

- **Entidad:** [Patentes](../er_patents.md)
- **Registros en la versión vigente:** 6.544
- **Clave:** `patent_id`, `position` (en conjunto)

## Columnas

| Columna | Tipo | Admite vacío | Descripción | Publicación |
|---|---|---|---|---|
| `patent_id` | texto | no | Identificador ImpactU del registro de «Patentes» al que pertenece la fila. Une con `patent_id` de la tabla `patents`. | Sí |
| `position` | número entero | no | Lugar del solicitante en la lista. | Sí |
| `applicant_id` | texto | sí | Identificador del solicitante, cuando existe. | Sí |
| `name` | texto | sí | Nombre del solicitante. | Sí |
| `source` | texto | no | Fuente de datos de la que viene este registro (por ejemplo OpenAlex, Minciencias o ORCID). | Sí |
| `types` | lista de valores | no | Tipos del solicitante (por ejemplo persona u organización). | Sí |

## Relaciones

- `patent_id` une con `patent_id` de [`patents`](patents.md) (muchas filas de esta tabla por cada registro de la principal).
- `applicant_id` une con `affiliation_id` de [`affiliations`](affiliations.md).

[Volver a las tablas](README.md) · [Entidades](../er_general.md)
