# Tabla `event_author_affiliations`

Instituciones o grupos de cada participante.

- **Entidad:** [Eventos (participaciones)](../er_events.md)
- **Registros en la versión vigente:** 665.840
- **Clave:** `event_id`, `position` (en conjunto)

## Columnas

| Columna | Tipo | Admite vacío | Descripción | Publicación |
|---|---|---|---|---|
| `event_id` | texto | no | Identificador ImpactU del registro de «Eventos (participaciones)» al que pertenece la fila. Une con `event_id` de la tabla `events`. | Sí |
| `position` | número entero | no | Lugar del participante en la lista. Une esta fila con la misma posición en «participantes». | Sí |
| `person_id` | texto | no | Identificador ImpactU de la persona. Sirve para unir con el tema Personas. | Sí |
| `affiliation_id` | texto | no | Identificador ImpactU de la institución o el grupo. Sirve para unir con el tema Instituciones y grupos. | Sí |
| `affiliation_name` | texto | sí | Nombre de la institución o el grupo, tal como lo informa la fuente. | Sí |

## Relaciones

- `event_id` une con `event_id` de [`events`](events.md) (muchas filas de esta tabla por cada registro de la principal).
- `person_id` une con `person_id` de [`person`](person.md).
- `affiliation_id` une con `affiliation_id` de [`affiliations`](affiliations.md).

[Volver a las tablas](README.md) · [Entidades](../er_general.md)
