# Tabla `affiliation_addresses`

Ubicación de la institución. Una institución puede tener más de una dirección.

- **Entidad:** [Instituciones y grupos](../er_affiliations.md)
- **Registros en la versión vigente:** 60.671
- **Clave:** `affiliation_id`

## Columnas

| Columna | Tipo | Admite vacío | Descripción | Publicación |
|---|---|---|---|---|
| `affiliation_id` | texto | no | Identificador ImpactU de la institución o el grupo. Sirve para unir con el tema Instituciones y grupos. | Sí |
| `city` | texto | sí | Ciudad. | Sí |
| `city_code` | texto | sí | Código de la ciudad. | Sí |
| `state` | texto | sí | Departamento, estado o provincia. | Sí |
| `state_code` | texto | sí | Código del departamento, estado o provincia. | Sí |
| `country` | texto | sí | País. | Sí |
| `country_code` | texto | sí | Código de dos letras del país. | Sí |
| `postcode` | texto | sí | Código postal. | Sí |
| `lat` | número decimal | sí | Latitud, en grados decimales. | Sí |
| `lng` | número decimal | sí | Longitud, en grados decimales. | Sí |

## Relaciones

- `affiliation_id` une con `affiliation_id` de [`affiliations`](affiliations.md) (muchas filas de esta tabla por cada registro de la principal).

[Volver a las tablas](README.md) · [Entidades](../er_general.md)
