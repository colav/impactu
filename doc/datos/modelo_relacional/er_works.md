# Modelo de Productos

Productos de investigación (artículos, libros, capítulos, tesis…).

Tabla principal: [`works`](tablas/works.md), con clave `work_id`. Las demás tablas (15) guardan las listas del registro: se unen por esa clave.

```mermaid
erDiagram
    works {
        string work_id PK
        string doi
        int year_published
        date date_published
        string source_id FK
        string source_name
        string volume
        string issue
        string start_page
        string end_page
        string pages
        string book_title
        string publication_place
        string publisher_name
        string dissemination_medium
        boolean is_open_access
        string oa_status
        string oa_status_source
        string oa_url
        boolean has_repository_fulltext
        float apc_list_value
        string apc_list_currency
        float apc_list_value_usd
        float apc_paid_value
        string apc_paid_currency
        float apc_paid_value_usd
        int author_count
        int references_count
        int citations_count_openalex
        int citations_count_scholar
        string primary_topic_id FK
        float primary_topic_score
        boolean is_thesis
        list keywords
        list data_sources
        datetime updated_at
        string impactu_type
    }
    work_abstracts {
        string work_id PK
        string abstract_inverted_index
        string lang
        string source
    }
    work_author_affiliations {
        string work_id PK
        int position PK
        string person_id FK
        string affiliation_id FK
        string affiliation_name
    }
    work_authors {
        string work_id PK
        int position PK
        string person_id FK
        string full_name
        string role
    }
    work_citations_by_year {
        string work_id PK
        int year PK
        int cited_by_count
    }
    work_external_ids {
        string work_id PK
        string source
        string id
    }
    work_external_urls {
        string work_id PK
        string source
        string url
        string repository_url
        string repository_affiliation_id FK
    }
    work_groups {
        string work_id PK
        string group_id FK
    }
    work_minciencias_measurements {
        string work_id PK
        string product_id
        string owner_id
        string group_id FK
        string convocatoria_id
        string convocatoria
        date convocatoria_date
        int presentation_year
        date presentation_date
        string product_class
        string typology
        string category
        string measurement_type
        string type_code
        string reported_title
    }
    work_rankings {
        string work_id PK
        string source
        string rank
        int level
        date date
    }
    work_references {
        string work_id PK
        string referenced_id FK
        string source
    }
    work_rights {
        string work_id PK
        string source
        string rights
    }
    work_subjects {
        string work_id PK
        string scheme
        string subject_id FK
        string name
        int level
    }
    work_titles {
        string work_id PK
        string title
        string lang
        string source
    }
    work_topics {
        string work_id PK
        string topic_id FK
        float score
        boolean is_primary
    }
    work_types {
        string work_id PK
        string source
        string type
        int level
        string parent
        string code
        string class
    }
    affiliations {
        string affiliation_id PK
    }
    person {
        string person_id PK
    }
    sources {
        string source_id PK
    }
    subjects {
        string subject_id PK
    }
    topics {
        string topic_id PK
    }
    works ||--o{ work_abstracts : "work_id"
    works ||--o{ work_author_affiliations : "work_id"
    works ||--o{ work_authors : "work_id"
    works ||--o{ work_citations_by_year : "work_id"
    works ||--o{ work_external_ids : "work_id"
    works ||--o{ work_external_urls : "work_id"
    works ||--o{ work_groups : "work_id"
    works ||--o{ work_minciencias_measurements : "work_id"
    works ||--o{ work_rankings : "work_id"
    works ||--o{ work_references : "work_id"
    works ||--o{ work_rights : "work_id"
    works ||--o{ work_subjects : "work_id"
    works ||--o{ work_titles : "work_id"
    works ||--o{ work_topics : "work_id"
    works ||--o{ work_types : "work_id"
    work_author_affiliations }o--o| affiliations : "affiliation_id"
    work_author_affiliations }o--o| person : "person_id"
    work_authors }o--o| person : "person_id"
    work_external_urls }o--o| affiliations : "repository_affiliation_id"
    work_groups }o--o| affiliations : "group_id"
    work_minciencias_measurements }o--o| affiliations : "group_id"
    work_references }o--o| works : "referenced_id"
    work_subjects }o--o| subjects : "subject_id"
    work_topics }o--o| topics : "topic_id"
    works }o--o| sources : "source_id"
    works }o--o| topics : "primary_topic_id"
```

Convenciones: `PK` es la clave; `FK` es una columna que une con otra tabla; `||--o{` significa «uno a muchos». Las tablas de otras entidades que aparecen solo con su clave se describen en su propia página.

## Tablas

| Tabla | Qué contiene |
|---|---|
| [`works`](tablas/works.md) | Productos de investigación: una fila por producto. |
| [`work_abstracts`](tablas/work_abstracts.md) | Resumen del producto, cuando existe. |
| [`work_author_affiliations`](tablas/work_author_affiliations.md) | Instituciones o grupos de cada autor en cada producto. Una fila por producto, autor e institución; un autor puede tener varias. |
| [`work_authors`](tablas/work_authors.md) | Autores de cada producto, en el orden en que aparecen. Una fila por producto y autor. |
| [`work_citations_by_year`](tablas/work_citations_by_year.md) | Citas que recibe el producto en cada año. |
| [`work_external_ids`](tablas/work_external_ids.md) | Identificadores del producto en otros sistemas (DOI, identificador de OpenAlex, entre otros). |
| [`work_external_urls`](tablas/work_external_urls.md) | Enlaces del producto (página en la fuente, repositorio, texto completo). |
| [`work_groups`](tablas/work_groups.md) | Grupos de investigación a los que se asocia el producto. |
| [`work_minciencias_measurements`](tablas/work_minciencias_measurements.md) | Resultados de la medición de grupos e investigadores de Minciencias para el producto: convocatoria, tipología y categoría. |
| [`work_rankings`](tablas/work_rankings.md) | Clasificaciones del producto (por ejemplo la categoría de la revista en el momento de la medición). |
| [`work_references`](tablas/work_references.md) | Referencias bibliográficas que cita el producto. |
| [`work_rights`](tablas/work_rights.md) | Derechos o licencia de uso del producto. |
| [`work_subjects`](tablas/work_subjects.md) | Materias con las que se clasifica el producto. |
| [`work_titles`](tablas/work_titles.md) | Títulos del producto (un producto puede tener varios, por idioma o fuente). |
| [`work_topics`](tablas/work_topics.md) | Tópicos con los que se clasifica cada producto. |
| [`work_types`](tablas/work_types.md) | Tipo de producto según cada clasificación (por ejemplo artículo, libro o capítulo). |

[Modelo general](er_general.md) · [Inicio del modelo](README.md)
