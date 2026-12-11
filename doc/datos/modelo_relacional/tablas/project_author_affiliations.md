# Tabla `project_author_affiliations`

Instituciones o grupos de cada participante del proyecto.

- **Entidad:** [Proyectos](../er_projects.md)
- **Registros en la versión vigente:** 22.290
- **Clave:** `project_id`, `position` (en conjunto)

## Columnas

| Columna | Tipo | Admite vacío | Descripción | Publicación |
|---|---|---|---|---|
| `project_id` | texto | no | Identificador ImpactU del registro de «Proyectos» al que pertenece la fila. Une con `project_id` de la tabla `projects`. | Sí |
| `position` | número entero | no | Lugar del participante en la lista. Une con «participantes». | Sí |
| `person_id` | texto | no | Identificador ImpactU de la persona. Sirve para unir con el tema Personas. | Sí |
| `affiliation_id` | texto | no | Identificador ImpactU de la institución o el grupo. Sirve para unir con el tema Instituciones y grupos. | Sí |
| `affiliation_name` | texto | sí | Nombre de la institución, tal como aparece en el proyecto. | Sí |

## Relaciones

- `project_id` une con `project_id` de [`projects`](projects.md) (muchas filas de esta tabla por cada registro de la principal).
- `person_id` une con `person_id` de [`person`](person.md).
- `affiliation_id` une con `affiliation_id` de [`affiliations`](affiliations.md).

[Volver a las tablas](README.md) · [Entidades](../er_general.md)
