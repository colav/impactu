# Tabla `person_subjects`

Materias con las que se clasifica a la persona.

- **Entidad:** [Personas](../er_person.md)
- **Registros en la versión vigente:** 94.379
- **Clave:** `person_id`

## Columnas

| Columna | Tipo | Admite vacío | Descripción | Publicación |
|---|---|---|---|---|
| `person_id` | texto | no | Identificador ImpactU de la persona. Sirve para unir con el tema Personas. | Sí |
| `scheme` | texto | no | Esquema o vocabulario de materias al que pertenece la materia. | Sí |
| `subject_id` | texto | no | Identificador de la materia. Une con la tabla de materias. | Sí |
| `name` | texto | sí | Nombre de la materia. | Sí |
| `level` | número entero | sí | Nivel dentro de la jerarquía de la clasificación (0 es el más general). | Sí |

## Relaciones

- `person_id` une con `person_id` de [`person`](person.md) (muchas filas de esta tabla por cada registro de la principal).
- `subject_id` une con `subject_id` de [`subjects`](subjects.md).

[Volver a las tablas](README.md) · [Entidades](../er_general.md)
