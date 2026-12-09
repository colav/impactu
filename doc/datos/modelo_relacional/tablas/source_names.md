# Tabla `source_names`

Nombres de la fuente en distintos idiomas y fuentes.

- **Entidad:** [Fuentes](../er_sources.md)
- **Registros en la versión vigente:** 453.159
- **Clave:** `source_id`

## Columnas

| Columna | Tipo | Admite vacío | Descripción | Publicación |
|---|---|---|---|---|
| `source_id` | texto | no | Identificador ImpactU del registro de «Fuentes» al que pertenece la fila. Une con `source_id` de la tabla `sources`. | Sí |
| `name` | texto | no | Nombre de la fuente. | Sí |
| `lang` | texto | no | Idioma del texto, con el código de dos letras (es, en, pt…). | Sí |
| `source` | texto | no | Fuente de datos de la que viene este registro (por ejemplo OpenAlex, Minciencias o ORCID). | Sí |

## Relaciones

- `source_id` une con `source_id` de [`sources`](sources.md) (muchas filas de esta tabla por cada registro de la principal).

[Volver a las tablas](README.md) · [Entidades](../er_general.md)
