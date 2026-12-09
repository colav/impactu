# Tabla `events`

Participaciones de investigadores en eventos: cada fila es una persona en un evento.

- **Entidad:** [Eventos (participaciones)](../er_events.md)
- **Registros en la versión vigente:** 306.155
- **Clave:** `event_id`

## Columnas

| Columna | Tipo | Admite vacío | Descripción | Publicación |
|---|---|---|---|---|
| `event_id` | texto | no | Identificador ImpactU de la participación en el evento. Es la llave para unir con las tablas relacionadas. Un mismo evento aparece con una fila por participante. | Sí |
| `abstract` | texto | sí | Texto del resumen. | Sí |
| `author_count` | número entero | no | Número de participantes registrados. | Sí |
| `data_sources` | lista de valores | no | Fuentes de datos que aportaron información a este registro. | Sí |
| `updated_at` | fecha y hora | sí | Fecha y hora de la última actualización del registro en ImpactU. | Sí |

## Tablas que se unen a esta

- [`event_author_affiliations`](event_author_affiliations.md)
- [`event_authors`](event_authors.md)
- [`event_external_ids`](event_external_ids.md)
- [`event_groups`](event_groups.md)
- [`event_rankings`](event_rankings.md)
- [`event_titles`](event_titles.md)
- [`event_types`](event_types.md)

[Volver a las tablas](README.md) · [Entidades](../er_general.md)
