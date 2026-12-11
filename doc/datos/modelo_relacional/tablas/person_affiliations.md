# Tabla `person_affiliations`

Instituciones y grupos en los que ha estado la persona, con cargo y fechas.

- **Entidad:** [Personas](../er_person.md)
- **Registros en la versión vigente:** 2.028.310
- **Clave:** `person_id`

## Columnas

| Columna | Tipo | Admite vacío | Descripción | Publicación |
|---|---|---|---|---|
| `person_id` | texto | no | Identificador ImpactU de la persona. Sirve para unir con el tema Personas. | Sí |
| `affiliation_id` | texto | no | Identificador ImpactU de la institución o el grupo. Sirve para unir con el tema Instituciones y grupos. | Sí |
| `affiliation_name` | texto | sí | Nombre de la institución o el grupo, tal como lo informa la fuente. | Sí |
| `position` | texto | sí | Cargo o vínculo que tiene o tuvo la persona en la institución. | Sí |
| `start_date` | fecha | sí | Fecha de inicio del vínculo. | Sí |
| `end_date` | fecha | sí | Fecha de fin del vínculo. Vacía si sigue vigente o no se conoce. | Sí |
| `years` | lista de valores | no | Años en los que la persona estuvo vinculada a la institución. | Sí |

## Relaciones

- `person_id` une con `person_id` de [`person`](person.md) (muchas filas de esta tabla por cada registro de la principal).
- `affiliation_id` une con `affiliation_id` de [`affiliations`](affiliations.md).

[Volver a las tablas](README.md) · [Entidades](../er_general.md)
