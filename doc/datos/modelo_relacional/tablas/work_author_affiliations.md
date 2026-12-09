# Tabla `work_author_affiliations`

Instituciones o grupos de cada autor en cada producto. Una fila por producto, autor e institución; un autor puede tener varias.

- **Entidad:** [Productos](../er_works.md)
- **Registros en la versión vigente:** 17.927.100
- **Clave:** `work_id`, `position` (en conjunto)

## Columnas

| Columna | Tipo | Admite vacío | Descripción | Publicación |
|---|---|---|---|---|
| `work_id` | texto | no | Identificador ImpactU del registro de «Productos» al que pertenece la fila. Une con `work_id` de la tabla `works`. | Sí |
| `position` | número entero | no | Lugar del autor en la lista de autores del producto. Une esta fila con la misma posición en «autores». | Sí |
| `person_id` | texto | no | Identificador ImpactU de la persona. Sirve para unir con el tema Personas. | Sí |
| `affiliation_id` | texto | no | Identificador ImpactU de la institución o el grupo. Sirve para unir con el tema Instituciones y grupos. | Sí |
| `affiliation_name` | texto | sí | Nombre de la institución o el grupo, tal como aparece en el producto. | Sí |

## Relaciones

- `work_id` une con `work_id` de [`works`](works.md) (muchas filas de esta tabla por cada registro de la principal).
- `person_id` une con `person_id` de [`person`](person.md).
- `affiliation_id` une con `affiliation_id` de [`affiliations`](affiliations.md).

[Volver a las tablas](README.md) · [Entidades](../er_general.md)
