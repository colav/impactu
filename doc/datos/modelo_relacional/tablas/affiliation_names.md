# Tabla `affiliation_names`

Nombres de la institución en distintos idiomas y fuentes.

- **Entidad:** [Instituciones y grupos](../er_affiliations.md)
- **Registros en la versión vigente:** 455.421
- **Clave:** `affiliation_id`

## Columnas

| Columna | Tipo | Admite vacío | Descripción | Publicación |
|---|---|---|---|---|
| `affiliation_id` | texto | no | Identificador ImpactU de la institución o el grupo. Sirve para unir con el tema Instituciones y grupos. | Sí |
| `name` | texto | no | Nombre de la institución en ese idioma y fuente. | Sí |
| `lang` | texto | no | Idioma del texto, con el código de dos letras (es, en, pt…). | Sí |
| `source` | texto | no | Fuente de datos de la que viene este registro (por ejemplo OpenAlex, Minciencias o ORCID). | Sí |

## Relaciones

- `affiliation_id` une con `affiliation_id` de [`affiliations`](affiliations.md) (muchas filas de esta tabla por cada registro de la principal).

[Volver a las tablas](README.md) · [Entidades](../er_general.md)
