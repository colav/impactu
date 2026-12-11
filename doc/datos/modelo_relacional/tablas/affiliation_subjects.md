# Tabla `affiliation_subjects`

Materias con las que se clasifica la institución o el grupo.

- **Entidad:** [Instituciones y grupos](../er_affiliations.md)
- **Registros en la versión vigente:** 70.030
- **Clave:** `affiliation_id`

## Columnas

| Columna | Tipo | Admite vacío | Descripción | Publicación |
|---|---|---|---|---|
| `affiliation_id` | texto | no | Identificador ImpactU de la institución o el grupo. Sirve para unir con el tema Instituciones y grupos. | Sí |
| `scheme` | texto | no | Esquema o vocabulario de materias al que pertenece la materia. | Sí |
| `subject_id` | texto | no | Identificador de la materia. Une con la tabla de materias. | Sí |
| `name` | texto | sí | Nombre de la materia. | Sí |
| `level` | número entero | sí | Nivel dentro de la jerarquía de la clasificación (0 es el más general). | Sí |

## Relaciones

- `affiliation_id` une con `affiliation_id` de [`affiliations`](affiliations.md) (muchas filas de esta tabla por cada registro de la principal).
- `subject_id` une con `subject_id` de [`subjects`](subjects.md).

[Volver a las tablas](README.md) · [Entidades](../er_general.md)
