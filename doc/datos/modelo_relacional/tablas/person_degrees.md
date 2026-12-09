# Tabla `person_degrees`

Formación académica de la persona.

- **Entidad:** [Personas](../er_person.md)
- **Registros en la versión vigente:** 808.082
- **Clave:** `person_id`

## Columnas

| Columna | Tipo | Admite vacío | Descripción | Publicación |
|---|---|---|---|---|
| `person_id` | texto | no | Identificador ImpactU de la persona. Sirve para unir con el tema Personas. | Sí |
| `degree` | texto | no | Título o nivel de formación. | Sí |
| `date` | fecha | sí | Fecha de obtención. | Sí |
| `source` | texto | no | Fuente de la que viene el dato. | Sí |

## Relaciones

- `person_id` une con `person_id` de [`person`](person.md) (muchas filas de esta tabla por cada registro de la principal).

[Volver a las tablas](README.md) · [Entidades](../er_general.md)
