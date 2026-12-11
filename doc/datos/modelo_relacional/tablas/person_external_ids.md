# Tabla `person_external_ids`

Identificadores de la persona en otros sistemas (por ejemplo ORCID, OpenAlex o CvLAC). Solo salen las fuentes de identificadores públicos.

- **Entidad:** [Personas](../er_person.md)
- **Registros en la versión vigente:** 3.308.167
- **Clave:** `person_id`

## Columnas

| Columna | Tipo | Admite vacío | Descripción | Publicación |
|---|---|---|---|---|
| `person_id` | texto | no | Identificador ImpactU de la persona. Sirve para unir con el tema Personas. | Sí |
| `source` | texto | no | Sistema que asigna el identificador. | Sí |
| `id` | texto | no | Identificador de la persona en ese sistema. | Sí |
| `id_parts` | mapa de claves y valores | no | Partes internas del identificador. No se publica; use la columna «Identificador». | **No se publica** |

## Relaciones

- `person_id` une con `person_id` de [`person`](person.md) (muchas filas de esta tabla por cada registro de la principal).

## Qué se publica

- Solo se publican las filas cuya fuente es: `openalex`, `orcid`, `scienti`, `scholar`, `linkedin`, `researchgate`, `scopus`.
- Las columnas marcadas «No se publica» no están en las descargas completas.

[Volver a las tablas](README.md) · [Entidades](../er_general.md)
