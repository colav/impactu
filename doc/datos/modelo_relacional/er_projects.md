# Modelo de Proyectos

Proyectos de investigación.

Tabla principal: [`projects`](tablas/projects.md), con clave `project_id`. Las demás tablas (9) guardan las listas del registro: se unen por esa clave.

```mermaid
erDiagram
    projects {
        string project_id PK
        string abstract
        date date_init
        date date_end
        int year_init
        int year_end
        int author_count
        string primary_topic_id FK
        float primary_topic_score
        list data_sources
        datetime updated_at
    }
    project_author_affiliations {
        string project_id PK
        int position PK
        string person_id FK
        string affiliation_id FK
        string affiliation_name
    }
    project_authors {
        string project_id PK
        int position PK
        string person_id FK
        string full_name
        string role
    }
    project_external_ids {
        string project_id PK
        string source
        string id
    }
    project_external_urls {
        string project_id PK
        string source
        string url
    }
    project_groups {
        string project_id PK
        string group_id FK
    }
    project_rankings {
        string project_id PK
        string source
        string rank
        int level
        date date
    }
    project_titles {
        string project_id PK
        string title
        string lang
        string source
    }
    project_topics {
        string project_id PK
        string topic_id FK
        float score
        boolean is_primary
    }
    project_types {
        string project_id PK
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
    projects ||--o{ project_author_affiliations : "project_id"
    projects ||--o{ project_authors : "project_id"
    projects ||--o{ project_external_ids : "project_id"
    projects ||--o{ project_external_urls : "project_id"
    projects ||--o{ project_groups : "project_id"
    projects ||--o{ project_rankings : "project_id"
    projects ||--o{ project_titles : "project_id"
    projects ||--o{ project_topics : "project_id"
    projects ||--o{ project_types : "project_id"
    project_author_affiliations }o--o| affiliations : "affiliation_id"
    project_author_affiliations }o--o| person : "person_id"
    project_authors }o--o| person : "person_id"
    project_groups }o--o| affiliations : "group_id"
    project_topics }o--o| topics : "topic_id"
    projects }o--o| topics : "primary_topic_id"
```

Convenciones: `PK` es la clave; `FK` es una columna que une con otra tabla; `||--o{` significa «uno a muchos». Las tablas de otras entidades que aparecen solo con su clave se describen en su propia página.

## Tablas

| Tabla | Qué contiene |
|---|---|
| [`projects`](tablas/projects.md) | Proyectos de investigación: una fila por proyecto. |
| [`project_author_affiliations`](tablas/project_author_affiliations.md) | Instituciones o grupos de cada participante del proyecto. |
| [`project_authors`](tablas/project_authors.md) | Participantes de cada proyecto. |
| [`project_external_ids`](tablas/project_external_ids.md) | Identificadores del proyecto en otros sistemas (por ejemplo, código institucional). Solo salen las fuentes públicas. |
| [`project_external_urls`](tablas/project_external_urls.md) | Enlaces del proyecto. |
| [`project_groups`](tablas/project_groups.md) | Grupos de investigación a los que pertenece el proyecto. |
| [`project_rankings`](tablas/project_rankings.md) | Clasificaciones del proyecto. |
| [`project_titles`](tablas/project_titles.md) | Títulos del proyecto. |
| [`project_topics`](tablas/project_topics.md) | Tópicos con los que se clasifica el proyecto. |
| [`project_types`](tablas/project_types.md) | Tipo de proyecto según cada clasificación. |

[Modelo general](er_general.md) · [Inicio del modelo](README.md)
