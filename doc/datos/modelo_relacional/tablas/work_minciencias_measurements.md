# Tabla `work_minciencias_measurements`

Resultados de la medición de grupos e investigadores de Minciencias para el producto: convocatoria, tipología y categoría.

- **Entidad:** [Productos](../er_works.md)
- **Registros en la versión vigente:** 2.180.957
- **Clave:** `work_id`

## Columnas

| Columna | Tipo | Admite vacío | Descripción | Publicación |
|---|---|---|---|---|
| `work_id` | texto | no | Identificador ImpactU del registro de «Productos» al que pertenece la fila. Une con `work_id` de la tabla `works`. | Sí |
| `product_id` | texto | sí | Código del producto en Minciencias. | Sí |
| `owner_id` | texto | sí | Identificador de quien reporta el producto en la medición. | Sí |
| `group_id` | texto | sí | Identificador ImpactU del grupo de investigación. Sirve para unir con el tema Instituciones y grupos. | Sí |
| `convocatoria_id` | texto | sí | Código de la convocatoria de medición. | Sí |
| `convocatoria` | texto | sí | Nombre de la convocatoria de medición. | Sí |
| `convocatoria_date` | fecha | sí | Fecha de la convocatoria. | Sí |
| `presentation_year` | número entero | sí | Año en que se presentó el producto. | Sí |
| `presentation_date` | fecha | sí | Fecha en que se presentó el producto. | Sí |
| `product_class` | texto | sí | Clase del producto en el modelo de medición. | Sí |
| `typology` | texto | sí | Tipología del producto en el modelo de medición. | Sí |
| `category` | texto | sí | Categoría obtenida en la medición. | Sí |
| `measurement_type` | texto | sí | Tipo de medición. | Sí |
| `type_code` | texto | sí | Código del tipo de producto. | Sí |
| `reported_title` | texto | sí | Título con el que se reportó el producto. | Sí |

## Relaciones

- `work_id` une con `work_id` de [`works`](works.md) (muchas filas de esta tabla por cada registro de la principal).
- `group_id` une con `affiliation_id` de [`affiliations`](affiliations.md).

[Volver a las tablas](README.md) · [Entidades](../er_general.md)
