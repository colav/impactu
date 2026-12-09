# Tabla `event_types`

Tipo de evento según cada clasificación.

- **Entidad:** [Eventos (participaciones)](../er_events.md)
- **Registros en la versión vigente:** 612.310
- **Clave:** `event_id`

## Columnas

| Columna | Tipo | Admite vacío | Descripción | Publicación |
|---|---|---|---|---|
| `event_id` | texto | no | Identificador ImpactU del registro de «Eventos (participaciones)» al que pertenece la fila. Une con `event_id` de la tabla `events`. | Sí |
| `source` | texto | no | Clasificación que asigna el tipo. | Sí |
| `type` | texto | no | Tipo de evento (por ejemplo congreso o seminario). | Sí |
| `level` | número entero | sí | Nivel dentro de la jerarquía de la clasificación (0 es el más general). | Sí |
| `parent` | texto | sí | Tipo superior dentro de la jerarquía de la clasificación. | Sí |
| `code` | texto | sí | Código del tipo en la clasificación. | Sí |
| `class` | texto | sí | Clase o grupo del tipo en la clasificación. | Sí |

## Relaciones

- `event_id` une con `event_id` de [`events`](events.md) (muchas filas de esta tabla por cada registro de la principal).

[Volver a las tablas](README.md) · [Entidades](../er_general.md)
