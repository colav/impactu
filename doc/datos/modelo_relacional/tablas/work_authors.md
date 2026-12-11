# Tabla `work_authors`

Autores de cada producto, en el orden en que aparecen. Una fila por producto y autor.

- **Entidad:** [Productos](../er_works.md)
- **Registros en la versión vigente:** 17.268.667
- **Clave:** `work_id`, `position` (en conjunto)

## Columnas

| Columna | Tipo | Admite vacío | Descripción | Publicación |
|---|---|---|---|---|
| `work_id` | texto | no | Identificador ImpactU del registro de «Productos» al que pertenece la fila. Une con `work_id` de la tabla `works`. | Sí |
| `position` | número entero | no | Lugar del autor en la lista de autores del producto. 1 es el primero. | Sí |
| `person_id` | texto | no | Identificador ImpactU del autor. Sirve para unir con el tema Personas. Puede estar vacío si el autor no se pudo identificar. | Sí |
| `full_name` | texto | no | Nombre del autor tal como aparece en el producto. | Sí |
| `role` | texto | sí | Papel de la persona (por ejemplo autor, inventor o participante), si la fuente lo informa. | Sí |

## Relaciones

- `work_id` une con `work_id` de [`works`](works.md) (muchas filas de esta tabla por cada registro de la principal).
- `person_id` une con `person_id` de [`person`](person.md).

## Qué se publica

- En los nombres de persona se omiten los números de seis o más dígitos.

[Volver a las tablas](README.md) · [Entidades](../er_general.md)
