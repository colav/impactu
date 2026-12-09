# Tabla `event_titles`

Títulos del evento.

- **Entidad:** [Eventos (participaciones)](../er_events.md)
- **Registros en la versión vigente:** 306.155
- **Clave:** `event_id`

## Columnas

| Columna | Tipo | Admite vacío | Descripción | Publicación |
|---|---|---|---|---|
| `event_id` | texto | no | Identificador ImpactU del registro de «Eventos (participaciones)» al que pertenece la fila. Une con `event_id` de la tabla `events`. | Sí |
| `title` | texto | no | Título del evento. | Sí |
| `lang` | texto | no | Idioma del texto, con el código de dos letras (es, en, pt…). | Sí |
| `source` | texto | no | Fuente de datos de la que viene este registro (por ejemplo OpenAlex, Minciencias o ORCID). | Sí |

## Relaciones

- `event_id` une con `event_id` de [`events`](events.md) (muchas filas de esta tabla por cada registro de la principal).

[Volver a las tablas](README.md) · [Entidades](../er_general.md)
