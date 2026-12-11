# Tabla `event_authors`

Participantes del evento.

- **Entidad:** [Eventos (participaciones)](../er_events.md)
- **Registros en la versión vigente:** 305.636
- **Clave:** `event_id`, `position` (en conjunto)

## Columnas

| Columna | Tipo | Admite vacío | Descripción | Publicación |
|---|---|---|---|---|
| `event_id` | texto | no | Identificador ImpactU del registro de «Eventos (participaciones)» al que pertenece la fila. Une con `event_id` de la tabla `events`. | Sí |
| `position` | número entero | no | Lugar de la persona en la lista de participantes. | Sí |
| `person_id` | texto | no | Identificador ImpactU de la persona. Sirve para unir con el tema Personas. | Sí |
| `full_name` | texto | no | Nombre del participante. | Sí |
| `role` | texto | sí | Papel de la persona (por ejemplo autor, inventor o participante), si la fuente lo informa. | Sí |

## Relaciones

- `event_id` une con `event_id` de [`events`](events.md) (muchas filas de esta tabla por cada registro de la principal).
- `person_id` une con `person_id` de [`person`](person.md).

## Qué se publica

- En los nombres de persona se omiten los números de seis o más dígitos.

[Volver a las tablas](README.md) · [Entidades](../er_general.md)
