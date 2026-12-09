# Tabla `affiliation_descriptions`

Descripciones de la institución o del grupo (por ejemplo visión, objetivos o plan de trabajo).

- **Entidad:** [Instituciones y grupos](../er_affiliations.md)
- **Registros en la versión vigente:** 37.094
- **Clave:** `affiliation_id`

## Columnas

| Columna | Tipo | Admite vacío | Descripción | Publicación |
|---|---|---|---|---|
| `affiliation_id` | texto | no | Identificador ImpactU de la institución o el grupo. Sirve para unir con el tema Instituciones y grupos. | Sí |
| `source` | texto | no | Fuente de datos de la que viene este registro (por ejemplo OpenAlex, Minciencias o ORCID). | Sí |
| `field` | texto | no | Apartado de la descripción (por ejemplo visión u objetivos). | Sí |
| `text` | texto | no | Texto de la descripción. | Sí |

## Relaciones

- `affiliation_id` une con `affiliation_id` de [`affiliations`](affiliations.md) (muchas filas de esta tabla por cada registro de la principal).

[Volver a las tablas](README.md) · [Entidades](../er_general.md)
