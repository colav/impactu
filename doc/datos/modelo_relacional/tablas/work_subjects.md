# Tabla `work_subjects`

Materias con las que se clasifica el producto.

- **Entidad:** [Productos](../er_works.md)
- **Registros en la versión vigente:** 11.322.152
- **Clave:** `work_id`

## Columnas

| Columna | Tipo | Admite vacío | Descripción | Publicación |
|---|---|---|---|---|
| `work_id` | texto | no | Identificador ImpactU del registro de «Productos» al que pertenece la fila. Une con `work_id` de la tabla `works`. | Sí |
| `scheme` | texto | no | Esquema o vocabulario de materias al que pertenece la materia. | Sí |
| `subject_id` | texto | no | Identificador de la materia. Une con la tabla de materias. | Sí |
| `name` | texto | sí | Nombre de la materia. | Sí |
| `level` | número entero | sí | Nivel dentro de la jerarquía de la clasificación (0 es el más general). | Sí |

## Relaciones

- `work_id` une con `work_id` de [`works`](works.md) (muchas filas de esta tabla por cada registro de la principal).
- `subject_id` une con `subject_id` de [`subjects`](subjects.md).

[Volver a las tablas](README.md) · [Entidades](../er_general.md)
