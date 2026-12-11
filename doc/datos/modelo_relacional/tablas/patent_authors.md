# Tabla `patent_authors`

Inventores de cada patente.

- **Entidad:** [Patentes](../er_patents.md)
- **Registros en la versión vigente:** 6.113
- **Clave:** `patent_id`, `position` (en conjunto)

## Columnas

| Columna | Tipo | Admite vacío | Descripción | Publicación |
|---|---|---|---|---|
| `patent_id` | texto | no | Identificador ImpactU del registro de «Patentes» al que pertenece la fila. Une con `patent_id` de la tabla `patents`. | Sí |
| `position` | número entero | no | Lugar del inventor en la lista. | Sí |
| `person_id` | texto | no | Identificador ImpactU de la persona. Sirve para unir con el tema Personas. | Sí |
| `full_name` | texto | no | Nombre del inventor. | Sí |
| `role` | texto | sí | Papel de la persona (por ejemplo autor, inventor o participante), si la fuente lo informa. | Sí |

## Relaciones

- `patent_id` une con `patent_id` de [`patents`](patents.md) (muchas filas de esta tabla por cada registro de la principal).
- `person_id` une con `person_id` de [`person`](person.md).

## Qué se publica

- En los nombres de persona se omiten los números de seis o más dígitos.

[Volver a las tablas](README.md) · [Entidades](../er_general.md)
