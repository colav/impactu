# Modelo de Instituciones y grupos

Instituciones, facultades, departamentos y grupos de investigación.

Tabla principal: [`affiliations`](tablas/affiliations.md), con clave `affiliation_id`. Las demás tablas (9) guardan las listas del registro: se unen por esa clave.

```mermaid
erDiagram
    affiliations {
        string affiliation_id PK
        string name
        int year_established
        string status
        string status_source
        list abbreviations
        list aliases
        int h_index
        int h5_index
        int products_count
        int citations_count_openalex
        int citations_count_scholar
        list data_sources
        datetime updated_at
    }
    affiliation_addresses {
        string affiliation_id PK
        string city
        string city_code
        string state
        string state_code
        string country
        string country_code
        string postcode
        float lat
        float lng
    }
    affiliation_descriptions {
        string affiliation_id PK
        string source
        string field
        string text
    }
    affiliation_external_ids {
        string affiliation_id PK
        string source
        string id
    }
    affiliation_external_urls {
        string affiliation_id PK
        string source
        string url
    }
    affiliation_names {
        string affiliation_id PK
        string name
        string lang
        string source
    }
    affiliation_rankings {
        string affiliation_id PK
        string source
        string rank
        int rank_order
        date date
        date from_date
        date to_date
        boolean status
        string accreditation_resolution
    }
    affiliation_relations {
        string affiliation_id PK
        string related_id FK
        string related_name
    }
    affiliation_subjects {
        string affiliation_id PK
        string scheme
        string subject_id FK
        string name
        int level
    }
    affiliation_types {
        string affiliation_id PK
        string source
        string type
    }
    subjects {
        string subject_id PK
    }
    affiliations ||--o{ affiliation_addresses : "affiliation_id"
    affiliations ||--o{ affiliation_descriptions : "affiliation_id"
    affiliations ||--o{ affiliation_external_ids : "affiliation_id"
    affiliations ||--o{ affiliation_external_urls : "affiliation_id"
    affiliations ||--o{ affiliation_names : "affiliation_id"
    affiliations ||--o{ affiliation_rankings : "affiliation_id"
    affiliations ||--o{ affiliation_relations : "affiliation_id"
    affiliations ||--o{ affiliation_subjects : "affiliation_id"
    affiliations ||--o{ affiliation_types : "affiliation_id"
    affiliation_relations }o--o| affiliations : "related_id"
    affiliation_subjects }o--o| subjects : "subject_id"
```

Convenciones: `PK` es la clave; `FK` es una columna que une con otra tabla; `||--o{` significa «uno a muchos». Las tablas de otras entidades que aparecen solo con su clave se describen en su propia página.

## Tablas

| Tabla | Qué contiene |
|---|---|
| [`affiliations`](tablas/affiliations.md) | Instituciones, grupos de investigación, facultades y departamentos: una fila por unidad. |
| [`affiliation_addresses`](tablas/affiliation_addresses.md) | Ubicación de la institución. Una institución puede tener más de una dirección. |
| [`affiliation_descriptions`](tablas/affiliation_descriptions.md) | Descripciones de la institución o del grupo (por ejemplo visión, objetivos o plan de trabajo). |
| [`affiliation_external_ids`](tablas/affiliation_external_ids.md) | Identificadores de la institución en otros sistemas (por ejemplo ROR o código de grupo). Solo salen los identificadores públicos. |
| [`affiliation_external_urls`](tablas/affiliation_external_urls.md) | Enlaces de la institución (por ejemplo su página web). |
| [`affiliation_names`](tablas/affiliation_names.md) | Nombres de la institución en distintos idiomas y fuentes. |
| [`affiliation_rankings`](tablas/affiliation_rankings.md) | Clasificaciones o reconocimientos de la institución o del grupo, con su vigencia. |
| [`affiliation_relations`](tablas/affiliation_relations.md) | Relaciones entre instituciones (por ejemplo, una facultad que pertenece a una universidad). |
| [`affiliation_subjects`](tablas/affiliation_subjects.md) | Materias con las que se clasifica la institución o el grupo. |
| [`affiliation_types`](tablas/affiliation_types.md) | Tipo de institución según cada clasificación. |

[Modelo general](er_general.md) · [Inicio del modelo](README.md)
