# Modelo de Patentes

Patentes y solicitudes de patente.

Tabla principal: [`patents`](tablas/patents.md), con clave `patent_id`. Las demás tablas (11) guardan las listas del registro: se unen por esa clave.

```mermaid
erDiagram
    patents {
        string patent_id PK
        string jurisdiction
        date date_filed
        int year_filed
        date date_published
        int year_published
        int author_count
        string primary_topic_id FK
        float primary_topic_score
        list data_sources
        datetime updated_at
    }
    patent_abstracts {
        string patent_id PK
        string abstract_inverted_index
        string lang
        string source
    }
    patent_applicants {
        string patent_id PK
        int position PK
        string applicant_id FK
        string name
        string source
        list types
    }
    patent_author_affiliations {
        string patent_id PK
        int position PK
        string person_id FK
        string affiliation_id FK
        string affiliation_name
    }
    patent_authors {
        string patent_id PK
        int position PK
        string person_id FK
        string full_name
        string role
    }
    patent_external_ids {
        string patent_id PK
        string source
        string id
    }
    patent_external_urls {
        string patent_id PK
        string source
        string url
    }
    patent_groups {
        string patent_id PK
        string group_id FK
    }
    patent_rankings {
        string patent_id PK
        string source
        string rank
        int level
        date date
    }
    patent_titles {
        string patent_id PK
        string title
        string lang
        string source
    }
    patent_topics {
        string patent_id PK
        string topic_id FK
        float score
        boolean is_primary
    }
    patent_types {
        string patent_id PK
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
    topics {
        string topic_id PK
    }
    patents ||--o{ patent_abstracts : "patent_id"
    patents ||--o{ patent_applicants : "patent_id"
    patents ||--o{ patent_author_affiliations : "patent_id"
    patents ||--o{ patent_authors : "patent_id"
    patents ||--o{ patent_external_ids : "patent_id"
    patents ||--o{ patent_external_urls : "patent_id"
    patents ||--o{ patent_groups : "patent_id"
    patents ||--o{ patent_rankings : "patent_id"
    patents ||--o{ patent_titles : "patent_id"
    patents ||--o{ patent_topics : "patent_id"
    patents ||--o{ patent_types : "patent_id"
    patent_applicants }o--o| affiliations : "applicant_id"
    patent_author_affiliations }o--o| affiliations : "affiliation_id"
    patent_author_affiliations }o--o| person : "person_id"
    patent_authors }o--o| person : "person_id"
    patent_groups }o--o| affiliations : "group_id"
    patent_topics }o--o| topics : "topic_id"
    patents }o--o| topics : "primary_topic_id"
```

Convenciones: `PK` es la clave; `FK` es una columna que une con otra tabla; `||--o{` significa «uno a muchos». Las tablas de otras entidades que aparecen solo con su clave se describen en su propia página.

## Tablas

| Tabla | Qué contiene |
|---|---|
| [`patents`](tablas/patents.md) | Patentes y solicitudes de patente: una fila por patente. |
| [`patent_abstracts`](tablas/patent_abstracts.md) | Resumen de la patente. |
| [`patent_applicants`](tablas/patent_applicants.md) | Solicitantes de la patente (personas u organizaciones que la solicitan). |
| [`patent_author_affiliations`](tablas/patent_author_affiliations.md) | Instituciones o grupos de cada inventor. |
| [`patent_authors`](tablas/patent_authors.md) | Inventores de cada patente. |
| [`patent_external_ids`](tablas/patent_external_ids.md) | Identificadores de la patente en otros sistemas. Solo salen las fuentes públicas. |
| [`patent_external_urls`](tablas/patent_external_urls.md) | Enlaces de la patente. |
| [`patent_groups`](tablas/patent_groups.md) | Grupos de investigación a los que se asocia la patente. |
| [`patent_rankings`](tablas/patent_rankings.md) | Clasificaciones de la patente. |
| [`patent_titles`](tablas/patent_titles.md) | Títulos de la patente. |
| [`patent_topics`](tablas/patent_topics.md) | Tópicos con los que se clasifica la patente. |
| [`patent_types`](tablas/patent_types.md) | Tipo de patente según cada clasificación. |

[Modelo general](er_general.md) · [Inicio del modelo](README.md)
