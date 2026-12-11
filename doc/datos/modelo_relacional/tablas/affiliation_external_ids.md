# Tabla `affiliation_external_ids`

Identificadores de la institución en otros sistemas (por ejemplo ROR o código de grupo). Solo salen los identificadores públicos.

- **Entidad:** [Instituciones y grupos](../er_affiliations.md)
- **Registros en la versión vigente:** 226.290
- **Clave:** `affiliation_id`

## Columnas

| Columna | Tipo | Admite vacío | Descripción | Publicación |
|---|---|---|---|---|
| `affiliation_id` | texto | no | Identificador ImpactU de la institución o el grupo. Sirve para unir con el tema Instituciones y grupos. | Sí |
| `source` | texto | no | Sistema que asigna el identificador. | Sí |
| `id` | texto | no | Identificador de la institución en ese sistema. | Sí |

## Relaciones

- `affiliation_id` une con `affiliation_id` de [`affiliations`](affiliations.md) (muchas filas de esta tabla por cada registro de la principal).

## Qué se publica

- De la fuente `nit` solo se publican los identificadores con forma de persona jurídica (nueve dígitos que empiezan por 8 o por 9); los demás se ocultan porque el NIT de una persona natural es su cédula.
- Solo se publican identificadores de fuentes revisadas como públicas; la lista está en la descarga completa.

[Volver a las tablas](README.md) · [Entidades](../er_general.md)
