# Tabla `source_subjects`

Materias con las que se clasifica la fuente.

- **Entidad:** [Fuentes](../er_sources.md)
- **Registros en la versión vigente:** 223.920
- **Clave:** `source_id`

## Columnas

| Columna | Tipo | Admite vacío | Descripción | Publicación |
|---|---|---|---|---|
| `source_id` | texto | no | Identificador ImpactU del registro de «Fuentes» al que pertenece la fila. Une con `source_id` de la tabla `sources`. | Sí |
| `scheme` | texto | no | Esquema o vocabulario de materias al que pertenece la materia. | Sí |
| `subject_id` | texto | no | Identificador de la materia. Une con la tabla de materias. | Sí |
| `name` | texto | sí | Nombre de la materia. | Sí |
| `level` | número entero | sí | Nivel dentro de la jerarquía de la clasificación (0 es el más general). | Sí |

## Relaciones

- `source_id` une con `source_id` de [`sources`](sources.md) (muchas filas de esta tabla por cada registro de la principal).
- `subject_id` une con `subject_id` de [`subjects`](subjects.md).

[Volver a las tablas](README.md) · [Entidades](../er_general.md)
