# Tabla `project_titles`

Títulos del proyecto.

- **Entidad:** [Proyectos](../er_projects.md)
- **Registros en la versión vigente:** 666.168
- **Clave:** `project_id`

## Columnas

| Columna | Tipo | Admite vacío | Descripción | Publicación |
|---|---|---|---|---|
| `project_id` | texto | no | Identificador ImpactU del registro de «Proyectos» al que pertenece la fila. Une con `project_id` de la tabla `projects`. | Sí |
| `title` | texto | no | Título del proyecto. | Sí |
| `lang` | texto | no | Idioma del texto, con el código de dos letras (es, en, pt…). | Sí |
| `source` | texto | no | Fuente de datos de la que viene este registro (por ejemplo OpenAlex, Minciencias o ORCID). | Sí |

## Relaciones

- `project_id` une con `project_id` de [`projects`](projects.md) (muchas filas de esta tabla por cada registro de la principal).

[Volver a las tablas](README.md) · [Entidades](../er_general.md)
