# Tabla `subjects`

Materias de referencia (vocabulario de clasificación). Tabla de referencia sin datos personales.

- **Entidad:** [Tópicos y materias](../er_topics.md)
- **Registros en la versión vigente:** 65.026
- **Clave:** `subject_id`

## Columnas

| Columna | Tipo | Admite vacío | Descripción | Publicación |
|---|---|---|---|---|
| `subject_id` | texto | no | Identificador de la materia. Es la llave para unir con las tablas de materias. | Sí |
| `name` | texto | sí | Nombre de la materia. | Sí |
| `lang` | texto | sí | Idioma del nombre. | Sí |
| `level` | número entero | sí | Nivel dentro de la jerarquía de materias. | Sí |
| `description` | texto | sí | Descripción de la materia. | Sí |
| `description_lang` | texto | sí | Idioma de la descripción. | Sí |
| `external_urls` | lista de valores | no | Enlaces con más información sobre la materia. | Sí |
| `data_sources` | lista de valores | no | Fuentes de datos que aportaron información a este registro. | Sí |
| `updated_at` | fecha y hora | sí | Fecha y hora de la última actualización del registro en ImpactU. | Sí |

## Tablas que se unen a esta

- [`affiliation_subjects`](affiliation_subjects.md)
- [`person_subjects`](person_subjects.md)
- [`source_subjects`](source_subjects.md)
- [`subject_external_ids`](subject_external_ids.md)
- [`work_subjects`](work_subjects.md)

[Volver a las tablas](README.md) · [Entidades](../er_general.md)
