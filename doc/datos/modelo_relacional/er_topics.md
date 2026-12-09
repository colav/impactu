# Modelo de Tópicos y materias

Clasificaciones de referencia: jerarquía de tópicos y materias.

Tabla principal: [`topics`](tablas/topics.md), con clave `topic_id`. Las demás tablas (2) guardan las listas del registro: se unen por esa clave.

```mermaid
erDiagram
    subjects {
        string subject_id PK
        string name
        string lang
        int level
        string description
        string description_lang
        list external_urls
        list data_sources
        datetime updated_at
    }
    topics {
        string topic_id PK
        string name
        string subfield_id
        string subfield_name
        string field_id
        string field_name
        string domain_id
        string domain_name
    }
    subject_external_ids {
        string subject_id PK
        string source
        string id
    }
    subject_external_ids }o--o| subjects : "subject_id"
```

Convenciones: `PK` es la clave; `FK` es una columna que une con otra tabla; `||--o{` significa «uno a muchos». Las tablas de otras entidades que aparecen solo con su clave se describen en su propia página.

## Tablas

| Tabla | Qué contiene |
|---|---|
| [`subjects`](tablas/subjects.md) | Materias de referencia (vocabulario de clasificación). Tabla de referencia sin datos personales. |
| [`topics`](tablas/topics.md) | Jerarquía de tópicos: dominio, campo, subcampo y tópico. |
| [`subject_external_ids`](tablas/subject_external_ids.md) | Identificadores de la materia en otros sistemas. |

[Modelo general](er_general.md) · [Inicio del modelo](README.md)
