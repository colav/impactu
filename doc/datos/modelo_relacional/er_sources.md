# Modelo de Fuentes

Revistas, repositorios y otros medios de publicación.

Tabla principal: [`sources`](tablas/sources.md), con clave `source_id`. Las demás tablas (8) guardan las listas del registro: se unen por esa clave.

```mermaid
erDiagram
    sources {
        string source_id PK
        string name
        string publisher_id
        string publisher_name
        string publisher_country_code
        string oa_status
        string oa_status_source
        boolean is_open_access
        boolean is_diamond
        int open_access_start_year
        float apc_usd
        float apc_charges
        string apc_currency
        int publication_time_weeks
        boolean plagiarism_detection
        boolean copyright_author_retains
        string copyright_url
        boolean has_waiver
        string waiver_url
        string scimago_best_quartile
        int products_count
        int works_count
        int global_products_count
        int global_citations_count
        int citations_count_openalex
        list keywords
        list languages
        list review_processes
        list abbreviations
        list data_sources
        datetime updated_at
    }
    source_external_ids {
        string source_id PK
        string source
        string id
    }
    source_external_urls {
        string source_id PK
        string source
        string url
    }
    source_licenses {
        string source_id PK
        string type
        string url
        boolean by
        boolean nc
        boolean nd
        boolean sa
    }
    source_names {
        string source_id PK
        string name
        string lang
        string source
    }
    source_rankings {
        string source_id PK
        string source
        string category_name
        string rank
        int rank_order
        date from_date
        date to_date
        string issn
    }
    source_subjects {
        string source_id PK
        string scheme
        string subject_id FK
        string name
        int level
    }
    source_topics {
        string source_id PK
        string topic_id FK
        float score
        int works_count
        string kind
    }
    source_types {
        string source_id PK
        string source
        string type
    }
    subjects {
        string subject_id PK
    }
    topics {
        string topic_id PK
    }
    sources ||--o{ source_external_ids : "source_id"
    sources ||--o{ source_external_urls : "source_id"
    sources ||--o{ source_licenses : "source_id"
    sources ||--o{ source_names : "source_id"
    sources ||--o{ source_rankings : "source_id"
    sources ||--o{ source_subjects : "source_id"
    sources ||--o{ source_topics : "source_id"
    sources ||--o{ source_types : "source_id"
    source_subjects }o--o| subjects : "subject_id"
    source_topics }o--o| topics : "topic_id"
```

Convenciones: `PK` es la clave; `FK` es una columna que une con otra tabla; `||--o{` significa «uno a muchos». Las tablas de otras entidades que aparecen solo con su clave se describen en su propia página.

## Tablas

| Tabla | Qué contiene |
|---|---|
| [`sources`](tablas/sources.md) | Revistas, repositorios y demás fuentes de publicación: una fila por fuente. |
| [`source_external_ids`](tablas/source_external_ids.md) | Identificadores de la fuente en otros sistemas (por ejemplo ISSN). |
| [`source_external_urls`](tablas/source_external_urls.md) | Enlaces de la fuente (por ejemplo su sitio web). |
| [`source_licenses`](tablas/source_licenses.md) | Licencias con las que la fuente publica sus contenidos. |
| [`source_names`](tablas/source_names.md) | Nombres de la fuente en distintos idiomas y fuentes. |
| [`source_rankings`](tablas/source_rankings.md) | Clasificaciones de la fuente en índices como Scimago o Publindex, por categoría y período. |
| [`source_subjects`](tablas/source_subjects.md) | Materias con las que se clasifica la fuente. |
| [`source_topics`](tablas/source_topics.md) | Tópicos de los productos que publica la fuente. |
| [`source_types`](tablas/source_types.md) | Tipo de fuente (revista, repositorio, libro…). |

[Modelo general](er_general.md) · [Inicio del modelo](README.md)
