# Tabla `work_titles`

Títulos del producto (un producto puede tener varios, por idioma o fuente).

- **Entidad:** [Productos](../er_works.md)
- **Registros en la versión vigente:** 4.675.005
- **Clave:** `work_id`

## Columnas

| Columna | Tipo | Admite vacío | Descripción | Publicación |
|---|---|---|---|---|
| `work_id` | texto | no | Identificador ImpactU del registro de «Productos» al que pertenece la fila. Une con `work_id` de la tabla `works`. | Sí |
| `title` | texto | no | Título del producto. | Sí |
| `lang` | texto | no | Idioma del texto, con el código de dos letras (es, en, pt…). | Sí |
| `source` | texto | no | Fuente de datos de la que viene este registro (por ejemplo OpenAlex, Minciencias o ORCID). | Sí |

## Relaciones

- `work_id` une con `work_id` de [`works`](works.md) (muchas filas de esta tabla por cada registro de la principal).

[Volver a las tablas](README.md) · [Entidades](../er_general.md)
