# Modelo de Eventos (participaciones)

Participaciones de personas en eventos; un evento aparece una vez por participante.

Tabla principal: [`events`](tablas/events.md), con clave `event_id`. Las demás tablas (7) guardan las listas del registro: se unen por esa clave.

```mermaid
erDiagram
    events {
        string event_id PK
        string abstract
        int author_count
        list data_sources
        datetime updated_at
    }
    event_author_affiliations {
        string event_id PK
        int position PK
        string person_id FK
        string affiliation_id FK
        string affiliation_name
    }
    event_authors {
        string event_id PK
        int position PK
        string person_id FK
        string full_name
        string role
    }
    event_external_ids {
        string event_id PK
        string source
        string id
    }
    event_groups {
        string event_id PK
        string group_id FK
    }
    event_rankings {
        string event_id PK
        string source
        string rank
        int level
        date date
    }
    event_titles {
        string event_id PK
        string title
        string lang
        string source
    }
    event_types {
        string event_id PK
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
    events ||--o{ event_author_affiliations : "event_id"
    events ||--o{ event_authors : "event_id"
    events ||--o{ event_external_ids : "event_id"
    events ||--o{ event_groups : "event_id"
    events ||--o{ event_rankings : "event_id"
    events ||--o{ event_titles : "event_id"
    events ||--o{ event_types : "event_id"
    event_author_affiliations }o--o| affiliations : "affiliation_id"
    event_author_affiliations }o--o| person : "person_id"
    event_authors }o--o| person : "person_id"
    event_groups }o--o| affiliations : "group_id"
```

Convenciones: `PK` es la clave; `FK` es una columna que une con otra tabla; `||--o{` significa «uno a muchos». Las tablas de otras entidades que aparecen solo con su clave se describen en su propia página.

## Tablas

| Tabla | Qué contiene |
|---|---|
| [`events`](tablas/events.md) | Participaciones de investigadores en eventos: cada fila es una persona en un evento. |
| [`event_author_affiliations`](tablas/event_author_affiliations.md) | Instituciones o grupos de cada participante. |
| [`event_authors`](tablas/event_authors.md) | Participantes del evento. |
| [`event_external_ids`](tablas/event_external_ids.md) | Identificadores del evento en otros sistemas. Solo salen las fuentes públicas. |
| [`event_groups`](tablas/event_groups.md) | Grupos de investigación a los que se asocia el evento. |
| [`event_rankings`](tablas/event_rankings.md) | Clasificaciones del evento. |
| [`event_titles`](tablas/event_titles.md) | Títulos del evento. |
| [`event_types`](tablas/event_types.md) | Tipo de evento según cada clasificación. |

[Modelo general](er_general.md) · [Inicio del modelo](README.md)
