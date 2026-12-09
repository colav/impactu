# Tabla `person_rankings`

Clasificaciones de la persona (por ejemplo la categoría de investigador de Minciencias).

- **Entidad:** [Personas](../er_person.md)
- **Registros en la versión vigente:** 242.863
- **Clave:** `person_id`

## Columnas

| Columna | Tipo | Admite vacío | Descripción | Publicación |
|---|---|---|---|---|
| `person_id` | texto | no | Identificador ImpactU de la persona. Sirve para unir con el tema Personas. | Sí |
| `source` | texto | no | Sistema de clasificación. | Sí |
| `rank` | texto | sí | Clasificación o categoría obtenida, según la fuente indicada. | Sí |
| `rank_code` | texto | sí | Código de la categoría. | Sí |
| `rank_order` | número entero | sí | Número para ordenar las categorías de la clasificación (menor es mejor). | Sí |
| `date` | fecha | sí | Fecha de la clasificación. | Sí |

## Relaciones

- `person_id` une con `person_id` de [`person`](person.md) (muchas filas de esta tabla por cada registro de la principal).

[Volver a las tablas](README.md) · [Entidades](../er_general.md)
