# Tabla `source_licenses`

Licencias con las que la fuente publica sus contenidos.

- **Entidad:** [Fuentes](../er_sources.md)
- **Registros en la versión vigente:** 27.300
- **Clave:** `source_id`

## Columnas

| Columna | Tipo | Admite vacío | Descripción | Publicación |
|---|---|---|---|---|
| `source_id` | texto | no | Identificador ImpactU del registro de «Fuentes» al que pertenece la fila. Une con `source_id` de la tabla `sources`. | Sí |
| `type` | texto | sí | Licencia (por ejemplo CC BY). | Sí |
| `url` | texto | sí | Enlace al texto de la licencia. | Sí |
| `by` | sí/no (true/false) | sí | La licencia exige atribución (BY). | Sí |
| `nc` | sí/no (true/false) | sí | La licencia no permite uso comercial (NC). | Sí |
| `nd` | sí/no (true/false) | sí | La licencia no permite obras derivadas (ND). | Sí |
| `sa` | sí/no (true/false) | sí | La licencia exige compartir igual (SA). | Sí |

## Relaciones

- `source_id` une con `source_id` de [`sources`](sources.md) (muchas filas de esta tabla por cada registro de la principal).

[Volver a las tablas](README.md) · [Entidades](../er_general.md)
