# Tabla `patent_abstracts`

Resumen de la patente.

- **Entidad:** [Patentes](../er_patents.md)
- **Registros en la versión vigente:** 3.094
- **Clave:** `patent_id`

## Columnas

| Columna | Tipo | Admite vacío | Descripción | Publicación |
|---|---|---|---|---|
| `patent_id` | texto | no | Identificador ImpactU del registro de «Patentes» al que pertenece la fila. Une con `patent_id` de la tabla `patents`. | Sí |
| `abstract_inverted_index` | texto | no | Resumen en forma de índice invertido: para cada palabra, las posiciones donde aparece. El visor lo muestra reconstruido como texto. | Sí |
| `lang` | texto | no | Idioma del texto, con el código de dos letras (es, en, pt…). | Sí |
| `source` | texto | no | Fuente de datos de la que viene este registro (por ejemplo OpenAlex, Minciencias o ORCID). | Sí |

## Relaciones

- `patent_id` une con `patent_id` de [`patents`](patents.md) (muchas filas de esta tabla por cada registro de la principal).

[Volver a las tablas](README.md) · [Entidades](../er_general.md)
