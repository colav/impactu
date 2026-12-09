# Modelo de Personas

Investigadores y autores.

Tabla principal: [`person`](tablas/person.md), con clave `person_id`. Las demás tablas (6) guardan las listas del registro: se unen por esa clave.

```mermaid
erDiagram
    person {
        string person_id PK
        string full_name
        string first_names
        string last_names
        string initials
        list aliases
        string sex
        int h_index
        int h5_index
        int products_count
        int citations_count_openalex
        int citations_count_scholar
        string primary_topic_id FK
        float primary_topic_score
        list data_sources
        datetime updated_at
    }
    person_affiliations {
        string person_id PK
        string affiliation_id FK
        string affiliation_name
        string position
        date start_date
        date end_date
        list years
    }
    person_degrees {
        string person_id PK
        string degree
        date date
        string source
    }
    person_external_ids {
        string person_id PK
        string source
        string id
    }
    person_rankings {
        string person_id PK
        string source
        string rank
        string rank_code
        int rank_order
        date date
    }
    person_subjects {
        string person_id PK
        string scheme
        string subject_id FK
        string name
        int level
    }
    person_topics {
        string person_id PK
        string topic_id FK
        float score
        boolean is_primary
    }
    affiliations {
        string affiliation_id PK
    }
    subjects {
        string subject_id PK
    }
    topics {
        string topic_id PK
    }
    person ||--o{ person_affiliations : "person_id"
    person ||--o{ person_degrees : "person_id"
    person ||--o{ person_external_ids : "person_id"
    person ||--o{ person_rankings : "person_id"
    person ||--o{ person_subjects : "person_id"
    person ||--o{ person_topics : "person_id"
    person }o--o| topics : "primary_topic_id"
    person_affiliations }o--o| affiliations : "affiliation_id"
    person_subjects }o--o| subjects : "subject_id"
    person_topics }o--o| topics : "topic_id"
```

Convenciones: `PK` es la clave; `FK` es una columna que une con otra tabla; `||--o{` significa «uno a muchos». Las tablas de otras entidades que aparecen solo con su clave se describen en su propia página.

## Tablas

| Tabla | Qué contiene |
|---|---|
| [`person`](tablas/person.md) | Personas (investigadores y autores): una fila por persona. |
| [`person_affiliations`](tablas/person_affiliations.md) | Instituciones y grupos en los que ha estado la persona, con cargo y fechas. |
| [`person_degrees`](tablas/person_degrees.md) | Formación académica de la persona. |
| [`person_external_ids`](tablas/person_external_ids.md) | Identificadores de la persona en otros sistemas (por ejemplo ORCID, OpenAlex o CvLAC). Solo salen las fuentes de identificadores públicos. |
| [`person_rankings`](tablas/person_rankings.md) | Clasificaciones de la persona (por ejemplo la categoría de investigador de Minciencias). |
| [`person_subjects`](tablas/person_subjects.md) | Materias con las que se clasifica a la persona. |
| [`person_topics`](tablas/person_topics.md) | Tópicos en los que trabaja la persona. |

[Modelo general](er_general.md) · [Inicio del modelo](README.md)
