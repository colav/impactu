# Tabla `event_groups`

Grupos de investigación a los que se asocia el evento.

- **Entidad:** [Eventos (participaciones)](../er_events.md)
- **Registros en la versión vigente:** 306.155
- **Clave:** `event_id`

## Columnas

| Columna | Tipo | Admite vacío | Descripción | Publicación |
|---|---|---|---|---|
| `event_id` | texto | no | Identificador ImpactU del registro de «Eventos (participaciones)» al que pertenece la fila. Une con `event_id` de la tabla `events`. | Sí |
| `group_id` | texto | no | Identificador ImpactU del grupo de investigación. Sirve para unir con el tema Instituciones y grupos. | Sí |

## Relaciones

- `event_id` une con `event_id` de [`events`](events.md) (muchas filas de esta tabla por cada registro de la principal).
- `group_id` une con `affiliation_id` de [`affiliations`](affiliations.md).

[Volver a las tablas](README.md) · [Entidades](../er_general.md)
