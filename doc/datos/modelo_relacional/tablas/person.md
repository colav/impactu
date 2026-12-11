# Tabla `person`

Personas (investigadores y autores): una fila por persona.

- **Entidad:** [Personas](../er_person.md)
- **Registros en la versión vigente:** 1.713.144
- **Clave:** `person_id`

## Columnas

| Columna | Tipo | Admite vacío | Descripción | Publicación |
|---|---|---|---|---|
| `person_id` | texto | no | Identificador ImpactU de la persona. Es la llave para unir con las tablas relacionadas. | Sí |
| `full_name` | texto | no | Nombre completo. | Sí |
| `first_names` | texto | no | Nombres de pila. | Sí |
| `last_names` | texto | no | Apellidos. | Sí |
| `initials` | texto | sí | Iniciales del nombre. | Sí |
| `aliases` | lista de valores | no | Otros nombres con los que se conoce. | Sí |
| `sex` | texto | sí | Sexo, tal como lo informa la fuente pública. Puede estar vacío. | Sí |
| `h_index` | número entero | sí | Índice H. | Sí |
| `h5_index` | número entero | sí | Índice H calculado con los últimos cinco años. | Sí |
| `products_count` | número entero | sí | Número de productos de ImpactU de la persona. | Sí |
| `citations_count_openalex` | número entero | sí | Número de citas según OpenAlex. | Sí |
| `citations_count_scholar` | número entero | sí | Número de citas según Google Scholar. | Sí |
| `primary_topic_id` | texto | sí | Identificador del tópico principal de la clasificación temática. Sirve para unir con el tema Tópicos. | Sí |
| `primary_topic_score` | número decimal | sí | Puntaje (entre 0 y 1) de la relación con el tópico principal. | Sí |
| `data_sources` | lista de valores | no | Fuentes de datos que aportaron información a este registro. | Sí |
| `updated_at` | fecha y hora | sí | Fecha y hora de la última actualización del registro en ImpactU. | Sí |

## Relaciones

- `primary_topic_id` une con `topic_id` de [`topics`](topics.md).

Tablas que se unen a esta:

- [`person_affiliations`](person_affiliations.md)
- [`person_degrees`](person_degrees.md)
- [`person_external_ids`](person_external_ids.md)
- [`person_rankings`](person_rankings.md)
- [`person_subjects`](person_subjects.md)
- [`person_topics`](person_topics.md)

## Qué se publica

- En los nombres de persona se omiten los números de seis o más dígitos.

[Volver a las tablas](README.md) · [Entidades](../er_general.md)
