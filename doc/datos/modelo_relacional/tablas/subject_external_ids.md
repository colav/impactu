# Tabla `subject_external_ids`

Identificadores de la materia en otros sistemas.

- **Entidad:** [Tópicos y materias](../er_topics.md)
- **Registros en la versión vigente:** 195.078
- **Clave:** `subject_id`

## Columnas

| Columna | Tipo | Admite vacío | Descripción | Publicación |
|---|---|---|---|---|
| `subject_id` | texto | no | Identificador de la materia. Une con la tabla de materias. | Sí |
| `source` | texto | no | Sistema que asigna el identificador. | Sí |
| `id` | texto | no | Identificador de la materia en ese sistema. | Sí |

## Relaciones

- `subject_id` une con `subject_id` de [`subjects`](subjects.md).

## Qué se publica

- Solo se publican identificadores de fuentes revisadas como públicas; la lista está en la descarga completa.

[Volver a las tablas](README.md) · [Entidades](../er_general.md)
